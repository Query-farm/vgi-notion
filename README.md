<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Notion Databases, Pages and Blocks in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-notion/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-notion/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-notion/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-notion?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/notion/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-notion</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A Notion workspace as SQL, read-only. Any Notion database becomes a typed table with
one column per property (title, status, select, people, relation, date, formula,
rollup, …), your `WHERE` clause becomes a Notion filter object, and only the
properties you select are downloaded. Page bodies come back as block rows or as one
Markdown / plain-text document, ready for export, search and RAG.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/notion/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'notion' AS notion (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-notion'
);

-- The search() result columns (binds only; create a notion secret and drop
-- LIMIT 0 for rows)
SELECT object, id, title, url, last_edited_time
FROM notion.main.search()
LIMIT 0;

-- The users table's columns (binds only; create a notion secret and drop
-- LIMIT 0 for rows)
SELECT id, type, name, email FROM notion.main.users LIMIT 0;

-- The ten most recently edited pages whose title mentions 'roadmap'
SELECT title, url, last_edited_time
FROM notion.main.search(query := 'roadmap')
WHERE object = 'page'
ORDER BY last_edited_time DESC
LIMIT 10;
```

## Documentation

- **[Orchard: Query Notion Databases, Pages and Blocks](https://query.farm/products/orchard/connectors/notion/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/notion/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (filter translation, property mapping, rendering, rate limiter)
make test-sql                  # test/sql/notion.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make lint-explain              # vgi-lint, executing examples against the replay server
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
