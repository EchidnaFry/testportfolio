# Magnificent 7 Monitor

A dark-themed stock dashboard for Apple, Microsoft, Alphabet, Amazon, NVIDIA, Meta and Tesla, built as a **single HTML file**. No build step, no server, no installation.

## Features

- Current price, today's open, day high, day low and previous close
- Trend arrow compared with the opening price: green up, red down, yellow double arrow when flat
- Card glow in the same color as the arrow
- Company name, symbol and logo
- Analyst consensus: Buy, Hold and Sell stacked vertically
- 5 recent news stories per stock, with links
- Search to add other US stocks (up to 20 in total, remembered in your browser)
- Responsive layout for desktop, tablet and phone

## Getting started

1. Get a free API key at [finnhub.io/register](https://finnhub.io/register).
2. Open the app: `index.html` in a browser, or your GitHub Pages address.
3. Paste the key into the form and select **Save key**.

## Security

The key is **not** part of the source code. It is saved in your browser's local storage, separately on each device. Use **Change API key** at the bottom of the page to remove it.

- Do not commit your key to the repository.
- On a shared computer, remove the key when you are done.

## Settings

All settings are in the `CONFIG` object.

| Setting | Default | Meaning |
|---|---|---|
| `QUOTE_SECONDS` | 30 | Price refresh interval |
| `NEWS_MINUTES` | 10 | News refresh interval |
| `ANALYST_MINUTES` | 60 | Analyst ratings refresh interval |
| `MAX_CALLS_PER_MIN` | 55 | Client-side rate limit |
| `MAX_STOCKS` | 20 | Maximum number of cards |

## API

Data comes from the [Finnhub REST API](https://finnhub.io/docs/api):

| Endpoint | Used for |
|---|---|
| `/quote` | Prices |
| `/stock/profile2` | Name and logo |
| `/stock/recommendation` | Analyst ratings |
| `/company-news` | News |
| `/stock/market-status` | Market open or closed |
| `/search` | Stock search |

## Notes

- Outside US market hours the values come from the last session Finnhub reports. Each card shows the session date.
- Headlines that mention the company are preferred over other items tagged to the stock.
- Automatic refresh pauses while the browser tab is hidden.

## Built with

HTML, CSS, JavaScript and [Vue 3](https://vuejs.org/) (MIT license, embedded in the file).

## Disclaimer

For information only. This is not investment advice. Use of the data is subject to Finnhub's terms.
