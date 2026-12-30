# Third-Party Notices and Attribution

This package (`geohash_olc`) is an independent, clean-room implementation of **Geohash**
(Gustavo Niemeyer Base32 + 64-bit Morton interleaving), **Google Open Location Code (Plus Codes)**,
**Bing Maps Quadkeys**, and **Web Mercator (EPSG:3857) Slippy Map Tiles** written in pure Blood
`v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external dependencies, compatible with native
LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream References Studied

### 1. `georust/geohash`
- **Repository:** <https://github.com/georust/geohash>
- **Commit studied:** `7d4c402de15bfa8f46de569344b0e1a652e23d15`
- **Original License:** Dual-licensed under Apache-2.0 OR MIT
- **Original Copyright:**
  - Copyright (c) 2016 Ning Sun and the GeoRust Developers

Morton magic-bits spread/squash quantization, 256-byte Base32 decode lookup table, error-bounds
math, neighbor test cases, and `tests/testcases.csv` verification vectors were studied from
`georust/geohash` and re-implemented idiomatically in pure Blood (adding exact integer-grid
neighbor lookup with polar clamping at ±90°, exact `+90°`/`+180°` quantization clamping, and
bounding-box coverage).

### 2. `google/open-location-code`
- **Repository:** <https://github.com/google/open-location-code>
- **Commit studied:** `448c1cb287d259c30c453474383a31467b632ac6`
- **Original License:** Apache-2.0
- **Original Copyright:**
  - Copyright 2014 Google Inc. All rights reserved.
  - Copyright 2015 Tamás Gulácsi. All rights reserved. (Go reference implementation)

The Open Location Code / Plus Codes base-20 pair + 4×5 grid specification, exact integer
encoding/decoding algorithms, shortening and nearest-code recovery rules, and all 766 official
test vectors from `test_data/` (`validityTests.csv`, `shortCodeTests.csv`, `encoding.csv`,
`decoding.csv`) were studied from `google/open-location-code` and re-implemented idiomatically
in pure Blood.

## Additional Public Specifications Implemented Clean-Room

- **Geohash** — Gustavo Niemeyer (2008), public-domain spatial geocoding system.
- **Bing Maps Tile System (Quadkey)** — Microsoft Bing Maps spatial quadtree addressing (`0..3` Morton interleaving).
- **Slippy Map Tilenames (EPSG:3857 / Web Mercator XYZ)** — OpenStreetMap standard spherical Mercator tile grid.
- **Haversine Formula** — spherical great-circle distance using the IUGG/GRS80 mean Earth radius (`6,371,008.8 m`).
