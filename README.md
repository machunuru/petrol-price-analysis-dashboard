# Fuel Price Observatory — Petrol Price Analysis Dashboard (2014–2018)

Interactive educational analytics project with 240 **synthetic** records covering Bengaluru, Chennai, Delhi and Mumbai. The data is fictional; it is not actual historical petrol prices.

## Features
- Interactive city/year filters, monthly trends, annual comparisons and filtered CSV export.
- Average, minimum and maximum prices.
- Excel workbook with formula-based summaries, chart and filterable source table.
- Power BI reconstruction guide and DAX measures.

## Run locally
Download and extract [the complete project source](petrol-price-analysis-dashboard.zip). From the extracted `fuel-price-observatory` directory, with Node.js 20+:

```bash
npm ci
npm test
npm start
```

Open http://127.0.0.1:8080. Open `bi/petrol-analysis.xlsx` for Excel and see `bi/POWER_BI.md` for Power BI setup.

## Verification
| Check | Result |
|---|---:|
| Node automated tests | 8/8 passed |
| Excel formulas | 28 verified |
| Sample records | 240 |

Browser interaction and mobile layout were not runtime-verified because local browser navigation was blocked. No native Power BI .pbix report or live deployment is included. Source code is distributed as a ZIP archive; expanded files are not published yet. AI-assisted educational project with detailed setup and verification notes in the archive.
