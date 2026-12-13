# Architecture

Draft. Update as decisions are made.

## Flow

1. **Ingestion service** downloads NSE and BSE bhavcopy files, validates them and stores the raw files with a metadata record.
2. **Databricks** loads raw files into bronze, cleans them into silver, and builds gold tables (returns, moving averages, volatility, data-quality results).
3. **.NET API** serves gold data with caching and publishes OpenAPI.
4. **Angular app** shows stocks, charts, comparisons and the assistant chat.
5. **Assistant** answers questions from public filings with citations, tested on a fixed evaluation set.

## Layers

| Layer | Holds |
|---|---|
| Bronze | Raw files exactly as downloaded |
| Silver | Typed, de-duplicated daily prices per stock and date |
| Gold | Returns, indicators, comparison tables, data-quality results |

## Open questions

- Corporate actions (splits, bonuses): adjust prices or flag affected periods?
- Do the files carry an ISIN to match the same company across NSE and BSE?
- Where does the vector index live?
