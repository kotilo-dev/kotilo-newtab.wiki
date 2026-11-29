# Markets

The Markets card shows prices in your **base currency** (set under **⚙ Settings → Region and units → Currency**). It has up to five tabs.

| FX | Metals | Crypto |
|---|---|---|
| ![Exchange rates and converter](images/markets-fx.jpg) | ![Precious metals](images/markets-metals.jpg) | ![Cryptocurrencies](images/markets-crypto.jpg) |

## FX: exchange rates and converter

- Each row shows what one unit of a currency costs in your base currency, with the daily change.
- The **converter** at the bottom converts any amount between any two currencies.
- **↻** refreshes the prices.

Rates are daily, from the free, public-domain [currency-api](https://github.com/fawazahmed0/exchange-api).

## Metals and Crypto

- **Metals:** gold, silver, platinum and palladium, per troy ounce or per gram.
- **Crypto:** Bitcoin, Ethereum and other major coins, daily prices.

## Choosing what to watch

Open **⚙ Settings → Markets**. Each tab (FX, Metals, Crypto, Stocks, Funds) has its own list: add with **+ Add…**, remove with **✕**, and move up with **↑**.

## Stocks and ETFs (optional)

US stocks and ETFs need a free API key from [Finnhub](https://finnhub.io).

1. Sign up at finnhub.io and copy your API key.
2. Open **⚙ Settings → Markets → Stocks**, paste the key and press **Save**. The browser asks for permission to contact finnhub.io.
3. Search for a symbol (for example *AAPL*) and add it. A **Stocks** tab appears on the card.

![Stocks settings](images/settings-stocks.jpg)

The key is stored in your browser settings and sent only to Finnhub.

## Funds (optional)

**⚙ Settings → Markets → Funds** has regional fund sources. They are off by default. Currently there is one: Turkey (TEFAS). Turn it on and add a fund code (for example *TTE*).
