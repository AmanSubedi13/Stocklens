# 001: Technology stack

Status: accepted (draft)

## Context

Personal portfolio project aimed at AI Forward Deployed Engineer roles. It should show data pipelines, API integration, a usable front end, an AI assistant with evaluation, and clear communication.

## Decision

- **Databricks (Free Edition)** for the data pipeline: bronze, silver, gold. Gives real Python and SQL pipeline practice.
- **.NET** for the API and the ingestion service, building on existing C# experience.
- **Angular** for the web front end.
- **Python or C# (to decide)** for the assistant.
- **Rust**: optional, last, only if it has a real job (fast calculations over price history).

## Consequences

- Databricks Free Edition has small compute and restricted outbound internet, so files are fetched outside Databricks and loaded in.
- The API caches results so the demo works even if Databricks is slow.
