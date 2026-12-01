<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Decode & Generate QR Codes and Barcodes in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-barcode/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-barcode/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-barcode/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-barcode?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/barcode/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-barcode</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker (Rust, a compiled binary) that brings
**barcode and QR-code decoding and generation** to DuckDB / SQL over Apache
Arrow.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/barcode/">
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

ATTACH 'barcode' AS barcode (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-barcode'
);

-- Round-trip: encode text as a QR image, then decode it back to a string.
SELECT barcode.main.decode_barcode(
  barcode.main.generate_qr('hello world')
) AS decoded;

-- Detect the symbology of the first barcode/QR in a generated image.
SELECT barcode.main.barcode_format(
  barcode.main.generate_qr('hello world')
) AS format;

-- Encode a URL as a QR-code PNG image (returns a BLOB).
SELECT barcode.main.generate_qr('https://query.farm') AS qr_png;
```

## Documentation

- **[Orchard: Decode & Generate QR Codes and Barcodes](https://query.farm/products/orchard/connectors/barcode/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/barcode/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
