# Project Handoff: Advanced Charts Datafeed Tutorial

This document is a deep, file-by-file and function-by-function walkthrough of the
TradingView Advanced Charts datafeed tutorial. It is intended for an engineer
taking over development of the repo. Every implementation that ships in the
codebase is documented below: what it does, how it does it, why it is shaped
that way, and the contract it must honor for the chart to keep working.

---

## 1. Project Purpose & Architecture

The repo is a minimal, **static** web app that demonstrates how to feed market
data into the TradingView **Advanced Charts** library (formerly "Charting
Library"). It uses the free **CryptoCompare** API for both historical (REST)
and real-time (WebSocket) data.

The charting library itself ships as a private git submodule
(`charting_library_cloned_data`) — the tutorial code in `src/` is the only
thing this repo "owns".

### Data flow

```
                +--------------------------+
                |   index.html             |
                |   - loads charting lib   |
                |   - loads src/main.js    |
                +-----------+--------------+
                            |
                            v
                +--------------------------+
                |   src/main.js            |
                |   new TradingView.widget |
                |   datafeed: Datafeed     |
                +-----------+--------------+
                            |  calls Datafeed API methods
                            v
                +--------------------------+         REST
                |   src/datafeed.js        |  ----> CryptoCompare
                |   onReady / search /     |        min-api.cryptocompare.com
                |   resolveSymbol /        |
                |   getBars / subscribe    |        WebSocket
                |   / unsubscribe          |  ----> streamer.cryptocompare.com
                +-----+--------------+-----+
                      |              |
              helpers.js         streaming.js
              (REST + parsing)   (WebSocket + bar aggregation)
```

### File map

| File                          | Role                                                        |
|-------------------------------|-------------------------------------------------------------|
| `index.html`                  | Loads the chart library bundle and the entrypoint module    |
| `src/main.js`                 | Instantiates the widget; wires up post-ready event handlers |
| `src/datafeed.js`             | Implements the Datafeed API contract                        |
| `src/helpers.js`              | REST request helper + symbol-string format utilities        |
| `src/streaming.js`            | WebSocket client + real-time bar aggregation                |
| `charting_library_cloned_data`| Submodule containing TradingView's proprietary library      |

### How to run

1. `git submodule update --init --recursive` to populate
   `charting_library_cloned_data/` (requires repo access from TradingView).
2. Put your CryptoCompare API key in `src/helpers.js` (`apiKey` export).
3. `npx serve` from the repo root and open the printed URL.

---

## 2. `index.html` — entrypoint

```html
<script src="charting_library_cloned_data/charting_library/charting_library.js"></script>
<script type="module" src="src/main.js"></script>
<div id="tv_chart_container"></div>
```

Two scripts and one container div. Order matters: the library script defines
the global `TradingView` namespace that `main.js` immediately reads from. The
container div is what the widget mounts itself into.

`type="module"` on `main.js` is what lets the tutorial use native ES module
`import`s in `src/*.js`, no bundler required.

---

## 3. `src/main.js` — widget bootstrap

```js
import Datafeed from './datafeed.js';

window.tvWidget = new TradingView.widget({
    symbol: 'Bitfinex:BTC/USD',
    interval: '1D',
    fullscreen: true,
    container: 'tv_chart_container',
    datafeed: Datafeed,
    library_path: '../charting_library_cloned_data/charting_library/',
});

tvWidget.onChartReady(() => {
    console.log('Chart is ready');
    const chart = tvWidget.activeChart();
    chart.onIntervalChanged().subscribe(null, () => {
        tvWidget.resetCache();
        chart.resetData();
    });
});
window.frames[0].focus();
```

### What each option does

- `symbol` — the **ticker** string. Its shape (`Exchange:FROM/TO`) is the same
  format produced by `helpers.generateSymbol(...).full` and parsed by
  `parseFullSymbol`. The chart will issue a `resolveSymbol(symbol)` call as
  soon as it boots.
- `interval` — the default resolution. Must be one of the strings declared in
  `configurationData.supported_resolutions` (`'1', '5', '15', '60', '180',
  '1D', '1W', '1M'`).
- `fullscreen: true` — the widget takes 100% of the viewport. If you set
  `width`/`height` you'd remove this.
- `container: 'tv_chart_container'` — the ID of the mount node in
  `index.html`.
- `datafeed: Datafeed` — the object exported by `datafeed.js`. The library
  duck-types this; missing methods either disable features (search,
  marks, etc.) or throw.
- `library_path` — the URL prefix the library uses to fetch its own internal
  assets (CSS, workers, sub-bundles). The trailing slash is required.

### `onChartReady` and the interval-change handler

`onChartReady` fires once the chart has booted enough to expose
`activeChart()`. The handler subscribes to interval (resolution) changes and,
on every change, calls:

- `tvWidget.resetCache()` — clears the library's internal bar cache.
- `chart.resetData()` — forces the chart to re-request bars by calling
  `getBars` again from scratch.

**Why this matters:** when the user switches from `1D` to `1` (minute), the
data series is fundamentally different and CryptoCompare hits a different
endpoint (`histoday` vs `histominute`). Resetting forces a clean reload so
stale daily bars are not mixed with minute bars.

### `window.frames[0].focus()`

Gives keyboard focus to the chart iframe so shortcuts (Esc, arrow keys, etc.)
work without the user first clicking the chart. This is run once at startup,
synchronously after construction — even though the iframe isn't fully booted
yet, the focus call is enough.

---

## 4. `src/helpers.js` — REST + symbol utilities

Three exports. All three are used by both `datafeed.js` and `streaming.js`.

### 4.1 `apiKey`

```js
export const apiKey = "<api-key>";
```

A placeholder. Replace with your CryptoCompare key before running. It is
embedded both into REST URLs (`makeApiRequest`) and into the WebSocket URL
(`streaming.js`).

> Because this is a static client-side app, the key is exposed to the browser.
> For production, proxy through your own backend.

### 4.2 `makeApiRequest(path)`

```js
export async function makeApiRequest(path) {
    try {
        const url = new URL(`https://min-api.cryptocompare.com/${path}`);
        url.searchParams.append('api_key', apiKey);
        const response = await fetch(url.toString());
        return response.json();
    } catch (error) {
        throw new Error(`CryptoCompare request error: ${error.status}`);
    }
}
```

Thin wrapper around `fetch`:

1. Builds a `URL` against the CryptoCompare REST host.
2. Appends `api_key=...` as a query param.
3. Awaits `fetch`, then returns the parsed JSON body.
4. Re-throws any thrown error wrapped as `CryptoCompare request error: ...`.

Callers pass paths like `data/v3/all/exchanges` or
`data/v2/histoday?fsym=...`. The function does **not** check
`response.ok` — non-2xx responses still resolve to whatever JSON
CryptoCompare returns (typically `{ Response: "Error", Message: "..." }`),
and the caller (`getBars`) inspects `data.Response === 'Error'`.

### 4.3 `generateSymbol(exchange, fromSymbol, toSymbol)`

```js
const short = `${fromSymbol}/${toSymbol}`;
return { short, full: `${exchange}:${short}` };
```

Produces both the display string (`BTC/USD`) and the fully-qualified ticker
(`Bitfinex:BTC/USD`). The `full` form is what the library uses everywhere as
the symbol identity — store and compare against `full`, not `short`.

### 4.4 `parseFullSymbol(fullSymbol)`

```js
const match = fullSymbol.match(/^(\w+):(\w+)\/(\w+)$/);
if (!match) return null;
return { exchange: match[1], fromSymbol: match[2], toSymbol: match[3] };
```

Inverse of `generateSymbol`. Returns the three parts or `null`. The strict
regex means any symbol with non-word characters (`-`, `.`, etc.) would fail
to parse — callers (`getBars`, `subscribeOnStream`) assume the result is
non-null.

---

## 5. `src/datafeed.js` — the Datafeed API implementation

This is the heart of the tutorial. The TradingView library calls these
methods on a defined contract; each one is documented below with its
signature, side effects, and contract gotchas.

### 5.1 Module-level state

```js
const lastBarsCache = new Map();
```

Stores the **last historical bar** keyed by `symbolInfo.ticker`. It is
populated by `getBars` (on the first request only) and read by
`subscribeBars` so that the streaming layer can correctly extend the latest
bar instead of creating a duplicate.

```js
const configurationData = {
    supported_resolutions: ['1', '5', '15', '60', '180', '1D', '1W', '1M'],
    exchanges: [
        { value: 'Bitfinex', name: 'Bitfinex', desc: 'Bitfinex' },
        { value: 'Kraken',   name: 'Kraken',   desc: 'Kraken bitcoin exchange' },
    ],
    symbols_types: [{ name: 'crypto', value: 'crypto' }],
};
```

This object is returned from `onReady` and tells the library what the
datafeed supports:

- `supported_resolutions` — the chart's resolution dropdown is populated from
  this list.
- `exchanges` — used by the symbol-search UI as a filter dropdown. `value` is
  the canonical exchange ID (used for matching), `name` is the short label,
  `desc` the longer tooltip.
- `symbols_types` — the "Type" filter in the symbol search UI.

### 5.2 `getAllSymbols()` (private)

```js
async function getAllSymbols() {
    const data = await makeApiRequest('data/v3/all/exchanges');
    let allSymbols = [];
    for (const exchange of configurationData.exchanges) {
        if (data.Data[exchange.value]) {
            const pairs = data.Data[exchange.value].pairs;
            for (const leftPairPart of Object.keys(pairs)) {
                const symbols = pairs[leftPairPart].map(rightPairPart => {
                    const symbol = generateSymbol(exchange.value, leftPairPart, rightPairPart);
                    return {
                        symbol: symbol.short,
                        ticker: symbol.full,
                        description: symbol.short,
                        exchange: exchange.value,
                        type: 'crypto',
                    };
                });
                allSymbols = [...allSymbols, ...symbols];
            }
        }
    }
    return allSymbols;
}
```

Calls the CryptoCompare "all exchanges" endpoint and flattens the response
into a list of symbol records the rest of the file consumes.

- Iterates **only** the exchanges declared in `configurationData.exchanges`
  (Bitfinex + Kraken). All others are ignored.
- The CryptoCompare response is shaped:
  `data.Data[exchange].pairs = { BTC: ['USD', 'EUR', ...], ETH: [...], ... }`.
- For each `BTC -> [USD, EUR]` entry, it produces `BTC/USD`, `BTC/EUR`
  records.

**Performance note:** every call refetches the full exchange list. Both
`searchSymbols` and `resolveSymbol` invoke `getAllSymbols`, so a single
symbol resolution + search hits the API twice. For production, cache the
result.

### 5.3 `onReady(callback)`

```js
onReady: (callback) => {
    console.log('[onReady]: Method call');
    setTimeout(() => callback(configurationData));
},
```

The library calls this first. The contract requires the callback be invoked
**asynchronously** — that's what the `setTimeout(..., 0)` is for. Calling
`callback(configurationData)` synchronously would violate the API contract
and can cause the library to throw or behave oddly.

The callback's argument is the `DatafeedConfiguration` object described in
§5.1.

### 5.4 `searchSymbols(userInput, exchange, symbolType, onResultReadyCallback)`

```js
searchSymbols: async (userInput, exchange, symbolType, onResultReadyCallback) => {
    const symbols = await getAllSymbols();
    const newSymbols = symbols.filter(symbol => {
        const isExchangeValid = exchange === '' || symbol.exchange === exchange;
        const isFullSymbolContainsInput = symbol.ticker
            .toLowerCase()
            .indexOf(userInput.toLowerCase()) !== -1;
        return isExchangeValid && isFullSymbolContainsInput;
    });
    onResultReadyCallback(newSymbols);
},
```

Called when the user types in the symbol search dialog. The handler:

1. Loads every supported symbol (cached or refetched — see §5.2).
2. Filters by:
   - **Exchange** — only if the user picked one (`exchange !== ''`).
   - **Substring match** — case-insensitive `indexOf` against the full
     ticker.
3. Returns matches via `onResultReadyCallback`.

`symbolType` is accepted but not used; if you add multiple `symbols_types`
later, also filter on `symbol.type === symbolType`.

### 5.5 `resolveSymbol(symbolName, onSymbolResolvedCallback, onResolveErrorCallback, extension)`

```js
resolveSymbol: async (symbolName, onSymbolResolvedCallback, onResolveErrorCallback) => {
    const symbols = await getAllSymbols();
    const symbolItem = symbols.find(({ ticker }) => ticker === symbolName);
    if (!symbolItem) {
        onResolveErrorCallback("unknown_symbol");
        return;
    }
    const symbolInfo = {
        ticker: symbolItem.ticker,
        name: symbolItem.symbol,
        description: symbolItem.description,
        type: symbolItem.type,
        exchange: symbolItem.exchange,
        listed_exchange: symbolItem.exchange,
        session: '24x7',
        timezone: 'Etc/UTC',
        minmov: 1,
        pricescale: 10000,
        has_intraday: true,
        intraday_multipliers: ["1", "60"],
        has_daily: true,
        daily_multipliers: ["1"],
        visible_plots_set: "ohlcv",
        supported_resolutions: configurationData.supported_resolutions,
        volume_precision: 2,
        data_status: 'streaming',
    };
    onSymbolResolvedCallback(symbolInfo);
},
```

Resolves a ticker (e.g. `Bitfinex:BTC/USD`) into a full `SymbolInfo` object.
Library calls this once per symbol switch.

Important `SymbolInfo` fields:

- `ticker` — fully-qualified identifier; passed to all future `getBars` /
  `subscribeBars` calls as `symbolInfo.ticker`.
- `name` — short label shown in the legend.
- `session: '24x7'` — crypto trades all hours; the chart will not draw
  gaps for nights/weekends.
- `timezone: 'Etc/UTC'` — all bar timestamps in this datafeed are UTC.
- `minmov: 1` and `pricescale: 10000` — together they say "one tick is
  1/10000 of a unit", i.e. 4 decimal places of price precision.
- `has_intraday: true` + `intraday_multipliers: ["1", "60"]` — declares
  that 1-minute and 60-minute bars are available. The other intraday
  resolutions in `supported_resolutions` (`5`, `15`, `180`) are **built by
  the library** from the 1-minute / 60-minute base.
- `has_daily: true` + `daily_multipliers: ["1"]` — 1-day base resolution.
  Weekly/monthly bars (`1W`, `1M`) are aggregated client-side from daily.
- `visible_plots_set: "ohlcv"` — chart shows OHLC + Volume.
- `data_status: 'streaming'` — declares this feed supports real-time
  updates; the chart will then call `subscribeBars`.

If the symbol cannot be matched, `onResolveErrorCallback("unknown_symbol")`
is called — this triggers the "ghost icon" placeholder in the UI.

### 5.6 `getBars(symbolInfo, resolution, periodParams, onHistoryCallback, onErrorCallback)`

Historical bar loader. The library calls this once when the symbol resolves,
and again each time the user pans/zooms past the leftmost loaded bar.

```js
const { from, to, firstDataRequest } = periodParams;
const parsedSymbol = parseFullSymbol(symbolInfo.ticker);

let endpoint;
if (resolution === '1D')      endpoint = 'histoday';
else if (resolution === '60') endpoint = 'histohour';
else if (resolution === '1')  endpoint = 'histominute';
else { onErrorCallback(`Invalid resolution: ${resolution}`); return; }
```

#### Resolution → endpoint mapping

| Library asks for | We hit                          |
|------------------|---------------------------------|
| `'1D'`           | `data/v2/histoday`              |
| `'60'`           | `data/v2/histohour`             |
| `'1'`            | `data/v2/histominute`           |
| anything else    | `onErrorCallback`               |

The library never asks for `'5'`, `'15'`, `'180'`, `'1W'`, or `'1M'`
directly here, because `resolveSymbol` declares only `["1", "60"]` and
`["1"]` as base multipliers; the library will request the base and
aggregate on the client.

#### URL construction

```js
const urlParameters = {
    e: parsedSymbol.exchange,
    fsym: parsedSymbol.fromSymbol,
    tsym: parsedSymbol.toSymbol,
    toTs: to,
    limit: 2000,
};
const query = Object.keys(urlParameters)
    .map(name => `${name}=${encodeURIComponent(urlParameters[name])}`)
    .join('&');
```

CryptoCompare's hist endpoints take:
- `e` exchange,
- `fsym` / `tsym` from/to currency,
- `toTs` end timestamp (seconds),
- `limit` max bars (max 2000).

It is the caller's responsibility to paginate: if more bars are needed, the
library re-calls `getBars` with an earlier `to`.

#### Response handling

```js
const data = await makeApiRequest(`data/v2/${endpoint}?${query}`);
if ((data.Response && data.Response === 'Error')
    || !data.Data || !data.Data.Data
    || data.Data.Data.length === 0) {
    onHistoryCallback([], { noData: true });
    return;
}

let bars = [];
data.Data.Data.forEach(bar => {
    if (bar.time >= from && bar.time < to) {
        bars.push({
            time: bar.time * 1000,
            low: bar.low, high: bar.high,
            open: bar.open, close: bar.close,
            volume: bar.volumefrom,
        });
    }
});

if (firstDataRequest) {
    lastBarsCache.set(symbolInfo.ticker, { ...bars[bars.length - 1] });
}
onHistoryCallback(bars, { noData: false });
```

Key contract points:

- **Time unit conversion:** CryptoCompare returns `bar.time` in **seconds**.
  TradingView expects **milliseconds**. Hence `bar.time * 1000`.
- **Volume field:** uses `bar.volumefrom` (the base-asset volume, e.g. BTC),
  *not* `volumeto`.
- **Range filter:** the API returns bars up to `toTs` with `limit` count,
  which can extend past the requested `from`. The filter
  `bar.time >= from && bar.time < to` keeps only what the chart asked for.
- **`noData: true`:** must be signalled when the period has no bars,
  otherwise the chart keeps re-requesting earlier ranges.
- **`lastBarsCache` write:** only happens on `firstDataRequest`. That's the
  most-recent request (covering "now"); subsequent paginations are deeper in
  the past and should not overwrite the cache.

The error path catches network/parsing errors and forwards to
`onErrorCallback`.

### 5.7 `subscribeBars(symbolInfo, resolution, onRealtimeCallback, subscriberUID, onResetCacheNeededCallback)`

```js
subscribeBars: (symbolInfo, resolution, onRealtimeCallback, subscriberUID, onResetCacheNeededCallback) => {
    subscribeOnStream(
        symbolInfo,
        resolution,
        onRealtimeCallback,
        subscriberUID,
        onResetCacheNeededCallback,
        lastBarsCache.get(symbolInfo.ticker),
    );
},
```

Thin wrapper. The real work happens in `streaming.js`. The notable detail is
that this also hands the streaming layer the **last cached bar** so the
WebSocket handler can extend it correctly instead of creating a duplicate or
losing the open price.

### 5.8 `unsubscribeBars(subscriberUID)`

```js
unsubscribeBars: (subscriberUID) => {
    unsubscribeFromStream(subscriberUID);
},
```

Also a passthrough. `subscriberUID` is the same ID the library handed us in
`subscribeBars`; `streaming.js` uses it to find which channel/handler to
remove.

---

## 6. `src/streaming.js` — WebSocket streaming & bar building

This file is the most logic-dense in the repo. It opens a WebSocket to
CryptoCompare's streamer, parses incoming trades, and builds OHLCV bars
client-side from the trade stream.

### 6.1 Module state

```js
const socket = new WebSocket(
    'wss://streamer.cryptocompare.com/v2?api_key=' + apiKey
);
const channelToSubscription = new Map();
```

- **One socket per page.** Opened on module load.
- `channelToSubscription` maps a channel string (e.g.
  `0~Bitfinex~BTC~USD`) to a subscription record:
  ```js
  {
      subscriberUID,    // the ID first chart sub created the channel with
      resolution,       // currently desired bar resolution
      lastBar,          // the latest bar object we have for this channel
      handlers: [       // every chart subscription on this channel
          { id, callback },
          ...
      ],
  }
  ```
  This shape supports **multiple chart subscriptions per channel** — a major
  improvement called out in the README's "Enhanced streaming" note. Two
  chart widgets watching `Bitfinex:BTC/USD` at different resolutions still
  share one WebSocket channel.

### 6.2 Socket lifecycle listeners

```js
socket.addEventListener('open',  () => console.log('[socket] Connected'));
socket.addEventListener('close', (reason) => console.log('[socket] Disconnected:', reason));
socket.addEventListener('error', (error)  => console.log('[socket] Error:', error));
```

Logging only — no reconnect logic. **Producers note:** if the socket drops,
streaming silently stops. For production, add reconnect-with-backoff and
re-issue every `SubAdd` from `channelToSubscription` on reopen.

### 6.3 `getNextBarTime(barTime, resolution)`

```js
function getNextBarTime(barTime, resolution) {
    const date = new Date(barTime);
    const interval = parseInt(resolution);
    if (resolution === '1D') {
        date.setUTCDate(date.getUTCDate() + 1);
        date.setUTCHours(0, 0, 0, 0);
    } else if (!isNaN(interval)) { // '1' and '60' (minutes)
        date.setUTCMinutes(date.getUTCMinutes() + interval);
    }
    return date.getTime();
}
```

Given the start time of a bar and a resolution string, returns the start
time of the **next** bar.

- For `'1D'`: bump to the next UTC midnight.
- For numeric resolutions: add N minutes. This works for both `'1'` and
  `'60'` because the resolution is the bar width in minutes.
- Anything else falls through and returns `barTime` unchanged — but only
  `'1', '60', '1D'` ever reach this code (see §5.6 for why).

### 6.4 `message` event handler — the bar-builder

```js
socket.addEventListener('message', (event) => {
    const data = JSON.parse(event.data);
    const {
        TYPE: eventType,
        M: exchange, FSYM: fromSymbol, TSYM: toSymbol,
        TS: tradeTime,    // seconds
        P: tradePrice,
        Q: tradeVolume,
    } = data;

    if (parseInt(eventType) !== 0) return;  // Trade events only

    const channelString = `0~${exchange}~${fromSymbol}~${toSymbol}`;
    const subscriptionItem = channelToSubscription.get(channelString);
    if (subscriptionItem === undefined) return;

    const lastBar = subscriptionItem.lastBar;
    const nextBarTime = getNextBarTime(lastBar.time, subscriptionItem.resolution);

    let bar;
    if (tradeTime * 1000 >= nextBarTime) {
        // The trade falls into a new bar window — start a new bar.
        bar = {
            time: nextBarTime,
            open: tradePrice, high: tradePrice,
            low:  tradePrice, close: tradePrice,
            volume: tradeVolume,
        };
    } else {
        // Same bar window — extend OHLCV.
        bar = {
            ...lastBar,
            high:   Math.max(lastBar.high, tradePrice),
            low:    Math.min(lastBar.low,  tradePrice),
            close:  tradePrice,
            volume: (lastBar.volume || 0) + tradeVolume,
        };
    }
    subscriptionItem.lastBar = bar;
    subscriptionItem.handlers.forEach((handler) => handler.callback(bar));
});
```

Every WebSocket message is handled here. Walkthrough:

1. **Filter to trades only.** CryptoCompare emits many event types
   (`20` = welcome banner, `0` = trade, etc.). Only `TYPE === '0'` carries
   trade data.
2. **Lookup subscription.** If we don't have a subscription for that
   channel (e.g. orphan messages after unsubscribe), drop the event.
3. **Decide new bar vs. extend last bar.** Compare `tradeTime`
   (in ms, after `* 1000`) against `nextBarTime`:
   - **>=**: this trade belongs to the *next* bar. Open a fresh bar at
     `nextBarTime` with O=H=L=C=tradePrice and volume=tradeVolume.
   - **<**: extend the current bar — update high/low, set close to the
     latest tradePrice, accumulate volume.
4. **Persist `lastBar`** back on the subscription so the next trade builds
   on this updated state.
5. **Fan out to every chart handler** subscribed to the channel. Each
   handler is a TradingView `onRealtimeCallback`; calling it with the bar
   pushes the update to the chart in real time.

#### Why client-side bar building?

CryptoCompare's WebSocket stream is per-trade, not per-OHLC bar. Building
bars in the client lets us choose the bar window dynamically (`'1'`, `'60'`,
`'1D'`) without changing the subscription. The downside is that bars built
this way are based only on trades observed **after subscription** — they
extend the last historical bar from REST, which is why we cache and pass it
in (`lastBarsCache` in `datafeed.js`).

### 6.5 `subscribeOnStream(symbolInfo, resolution, onRealtimeCallback, subscriberUID, onResetCacheNeededCallback, lastBar)`

```js
if (!symbolInfo || !symbolInfo.ticker) {
    console.error('[subscribeBars]: Invalid symbolInfo:', symbolInfo);
    return;
}
const parsedSymbol = parseFullSymbol(symbolInfo.ticker);
const channelString = `0~${parsedSymbol.exchange}~${parsedSymbol.fromSymbol}~${parsedSymbol.toSymbol}`;

const handler = { id: subscriberUID, callback: onRealtimeCallback };

let subscriptionItem = channelToSubscription.get(channelString);
if (subscriptionItem) {
    // Already subscribed: update resolution + lastBar, push new handler.
    subscriptionItem.resolution = resolution;
    subscriptionItem.lastBar = lastBar;
    subscriptionItem.handlers.push(handler);
    return;
}

// First subscriber to this channel — actually send SubAdd over the socket.
subscriptionItem = { subscriberUID, resolution, lastBar, handlers: [handler] };
channelToSubscription.set(channelString, subscriptionItem);

const subRequest = { action: 'SubAdd', subs: [channelString] };
if (socket.readyState === WebSocket.OPEN) {
    socket.send(JSON.stringify(subRequest));
}
```

Behaviors worth knowing:

- **Channel reuse.** If a subscription already exists for the
  `0~exchange~from~to` channel, we don't open a new one — we attach an
  additional handler. We *do* overwrite `resolution` and `lastBar`,
  which means **if two chart widgets watch the same pair at different
  resolutions, the most-recent subscriber wins** for bar windowing. That's
  consistent with how the library uses this in practice (one active widget,
  changing resolutions), but it's a sharp edge if you build a multi-widget
  UI.
- **`socket.send` is guarded by `readyState === OPEN`.** Before the socket
  opens, the very first `subscribeBars` call would otherwise throw. If the
  socket isn't open yet, the subscription is stored but no `SubAdd` is
  sent — and there is **no queue-and-flush-on-open**. In practice, the
  library's `resolveSymbol` → `getBars` → `subscribeBars` sequence is
  slow enough that the socket has opened by then, but if you ever see
  "subscribed but never get updates", that's the gap.
- **`onResetCacheNeededCallback` is accepted but unused.** It exists so the
  datafeed can tell the chart "my historical cache is stale, please reload"
  (e.g. after a stream gap). Currently unused — interval changes are
  handled by `main.js` instead.

### 6.6 `unsubscribeFromStream(subscriberUID)`

```js
for (const channelString of channelToSubscription.keys()) {
    const subscriptionItem = channelToSubscription.get(channelString);
    const handlerIndex = subscriptionItem.handlers.findIndex(
        (handler) => handler.id === subscriberUID
    );
    if (handlerIndex !== -1) {
        subscriptionItem.handlers.splice(handlerIndex, 1);
        if (subscriptionItem.handlers.length === 0) {
            const subRequest = { action: 'SubRemove', subs: [channelString] };
            socket.send(JSON.stringify(subRequest));
            channelToSubscription.delete(channelString);
            break;
        }
    }
}
```

- Scans every channel looking for a handler whose `id` matches the UID.
- Removes only that handler. If other handlers remain on the same channel,
  the WebSocket subscription stays open.
- Only when the **last** handler is removed does it send `SubRemove` and
  drop the channel from the map.
- The `break` after the first match exits the loop — subscriber UIDs are
  unique per chart subscription, so we're safe to stop after the first hit.
- Unlike `subscribeOnStream`, this does **not** check `socket.readyState`
  before `send`. If the socket is closed, the send throws. In practice
  unsubscribe is fired only after a successful subscribe, but production
  code should guard this too.

---

## 7. End-to-end interaction sequence

For a fresh page load with the default symbol:

1. `index.html` loads → charting library defines `TradingView` → `main.js`
   runs.
2. `main.js` calls `new TradingView.widget(...)` with `Datafeed`.
3. Library calls `Datafeed.onReady(cb)` → we async-call `cb(configurationData)`.
4. Library calls `Datafeed.resolveSymbol('Bitfinex:BTC/USD', ok, err)`.
5. `resolveSymbol` calls `getAllSymbols()` (REST: `data/v3/all/exchanges`),
   finds match, calls `ok(symbolInfo)`.
6. Library calls `Datafeed.getBars(symbolInfo, '1D', { from, to,
   firstDataRequest: true }, ok, err)`.
7. `getBars` hits `data/v2/histoday`, normalizes time → ms, fills
   `lastBarsCache[ticker] = last bar`, returns bars via `ok`.
8. Library calls `Datafeed.subscribeBars(symbolInfo, '1D', cb, UID, reset)`.
9. `subscribeBars` → `subscribeOnStream` → `SubAdd 0~Bitfinex~BTC~USD` over
   the WebSocket.
10. CryptoCompare streams trades. For each trade, the `message` handler
    either **extends** the cached `lastBar` (in-window) or **creates** a
    new bar (window rolled over) and calls every registered handler.
11. When user changes interval, `main.js` runs `resetCache + resetData`,
    library calls `unsubscribeBars` → `subscribeBars` afresh.

---

## 8. Conventions / gotchas to remember

- **Times:** CryptoCompare = seconds. TradingView = milliseconds. Multiply
  by 1000 going in, divide by 1000 going out (only happens in URL
  construction via `toTs`).
- **Symbol string format:** always `Exchange:FROM/TO`. Strict regex; no
  hyphens, dots, or spaces.
- **`onReady` must be async** (`setTimeout`).
- **`lastBarsCache` is keyed by `symbolInfo.ticker`**, not `name`.
- **`firstDataRequest` is the only time `getBars` writes the cache.**
  Pagination requests do not.
- **Resolution multipliers:** declared base resolutions are `1`, `60` (intraday)
  and `1D` (daily). All other resolutions in `supported_resolutions` are
  built by the library on the client.
- **WebSocket reconnect logic is missing.** Add it for production.
- **No backoff or retry on REST failures.** A 5xx returns `noData: true`
  via the error branch (`Response === 'Error'`). The chart then thinks the
  range is empty, not that the request failed.
- **API key is in client code.** Proxy through your backend in production.
- **`window.frames[0].focus()`** at the bottom of `main.js` will throw if
  there are zero frames at that moment (e.g. if you remove the chart's
  iframe-based render). Re-evaluate if you customize the embed.

---

## 9. Suggested next steps for a new owner

1. Cache the `getAllSymbols()` result (it currently refetches per call).
2. Add reconnect-with-backoff and re-`SubAdd` for the WebSocket.
3. Queue `SubAdd` messages when `socket.readyState !== OPEN` and flush on
   the `open` event so the first subscribe never silently drops.
4. Guard `socket.send` in `unsubscribeFromStream` the same way
   `subscribeOnStream` does.
5. Move `apiKey` server-side; have the client request a short-lived token.
6. Replace the placeholder `<api-key>` in `helpers.js` with a real key (or
   wire it up to an env loader) before any deployment.
7. Consider deduplicating `handler` callbacks if the library re-issues
   subscriptions with the same UID (currently we just append).
