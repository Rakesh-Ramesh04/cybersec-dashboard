# CyberSec Stock Monitor

Real-time cybersecurity equity tracking dashboard.

**Live Site:** https://rakesh-ramesh04.github.io/cybersec-dashboard/

**Repo:** https://github.com/Rakesh-Ramesh04/cybersec-dashboard

## Features

- 19 pure-play cybersecurity product companies, sorted by market cap
- Real-time quotes, open/high/low, market cap, P/E ratio, beta
- Color-coded cards with glowing borders (green = up, red = down, yellow = flat)
- Analyst consensus (Strong Buy through Strong Sell)
- 5 recent news stories per stock with links
- Quarterly revenue from SEC filings, YoY growth, next quarter projections
- 52-week range and EPS (actual vs estimate)
- ADR currency conversion (e.g., TMICY JPY -> USD via live forex rates)
- Search and sort (market cap, price, gainers/losers, name, symbol)
- Responsive design (desktop, tablet, mobile)
- Auto-refresh every 5 minutes

## Data Sources

- **Finnhub API** — quotes, company profiles, news, analyst recommendations, earnings, financial metrics, SEC filings
- **Exchange Rate API** — live forex rates for ADR currency conversion

## Deployment

Hosted on GitHub Pages with auto-deploy on push to `main`.

### To update the live site:

```bash
cd "/Users/rramesh-d7nxnrw4d0/Desktop/RR-Research/CyberSec Stocks"
git add index.html && git commit -m "update" && git push
```

### To run locally (fixes CORS when opening from file://):

```bash
./serve.sh         # defaults to port 8080
./serve.sh 3000    # custom port
```

## Stocks Tracked

PANW, CRWD, FTNT, NET, ZS, CSCO, CHKP, OKTA, AKAM, TMICY, S, RBRK, VRNS, QLYS, NTSK, SAIL, TENB, RPD, RDWR
