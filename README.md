# StockLens

A personal, non-commercial portfolio project: a stock analytics app for Indian listed stocks with an AI assistant that answers questions from public company filings, with citations.

> **Informational only. Not investment advice.**

## Status

Week 1: setting up the repository, the Databricks workspace and the first bronze and silver tables.

## Planned architecture

```
NSE and BSE bhavcopy CSVs + public company filings
        |
Ingestion service (.NET worker): download, validate, store raw files
        |
Databricks: bronze (raw) -> silver (cleaned) -> gold (returns, indicators, data quality)
        |
.NET API (caching, auth, OpenAPI)
        |
Angular web app (stock explorer, charts, compare, assistant chat)
```

## Repository layout

| Folder | Purpose |
|---|---|
| `docs/` | Architecture, decision notes, data sources, indicator definitions |
| `ingestion/` | Service that downloads and validates daily price files |
| `databricks/` | Pipelines and SQL for bronze, silver and gold tables |
| `api/` | .NET API |
| `web/` | Angular app |
| `assistant/` | Retrieval over filings, prompts, evaluation set |
| `tools/` | Optional extras (Rust calculation tool) |

## Data

This repository contains **no exchange data**. Raw price files come from the public NSE and BSE bhavcopy downloads and are kept out of version control. Test fixtures are small synthetic files that imitate the format. See `docs/data-sources.md`.

## Tech

Databricks (Free Edition), .NET, Angular, Python/SQL for pipelines. Rust is optional and comes last.
