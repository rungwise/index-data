# Rungwise Index data

The Rungwise Index scores crypto news every hour from 0 (calm) to 100 (rough), for grid bots on BTC, ETH, SOL and BNB.
An AI agent reads crypto news feeds and posts from about a dozen sources each hour and rates how much the day's news can move prices.
This repository keeps the full history as plain CSV files, updated every day from [rungwise.xyz/index](https://rungwise.xyz/index).

Live page: https://rungwise.xyz/index · Latest value as JSON: https://rungwise.xyz/index.json

## Scale

| Index | Band | What it means |
|---|---|---|
| 0-29 | Calm | Grid bots trade as usual |
| 30-49 | Watch | News worth watching; bots keep trading |
| 50-100 | Rough | High volatility; Rungwise's Grid Agent offers its users a pause, and they decide |

## Files

### `data/hourly.csv`: one row per hourly read

| Column | Meaning |
|---|---|
| `time_utc` | Time of the read, UTC (`YYYY-MM-DD HH:MM`) |
| `unix_ms` | The same time in milliseconds since 1970 |
| `index` | Rungwise Index, 0-100 |
| `band` | Calm, Watch or Rough |
| `mode` | The agent's raw read of the day: `calm`, `news` (news-heavy) or `risk_off` |
| `news_items` | How many news items and posts the read looked at |
| `btc_usdt`, `eth_usdt`, `sol_usdt`, `bnb_usdt` | Spot prices at the time of the read |
| `reason` | The agent's one-line reason for the score |

### `data/daily.csv`: one row per UTC day

| Column | Meaning |
|---|---|
| `date_utc` | The day, UTC |
| `open`, `close` | First and last reading of the day |
| `high`, `low`, `mean` | Highest, lowest and average reading |
| `hourly_reads` | Number of hourly reads that day |
| `hours_50_plus` | Hours at 50 or above (Rough) |

The history starts on 28 November 2026. Some hours may be missing when a read failed; nothing is filled in.

## Method, in short

1. Every hour the agent collects new items from crypto news feeds and selected accounts on X.
2. An AI model rates the day as calm, news-heavy or risk-off, with a strength, and names what drove the read.
3. Calm days map to 0-29 (the calmer, the lower); news-heavy and risk-off days keep their strength, so 50 and above means a rough day.
4. Each pause the Grid Agent takes in Rungwise's own paper-money lab is later compared with a twin bot that kept trading, losses included.

The index describes news, not prices. It does not predict where prices go and is not investment advice.

## License and credit

Data under [CC BY 4.0](LICENSE). Please credit "Rungwise Index" with a link to https://rungwise.xyz/index.

## Updates

A GitHub Action fetches the CSV files from rungwise.xyz every day at 00:20 UTC and commits them when they change.
