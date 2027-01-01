# geohash_olc

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/geohash-olc/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/geohash-olc/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/geohash-olc@v0.2.0 --name geohash_olc`
> **Docs & Benchmarks:** [blood-libs.github.io/geohash-olc/](https://blood-libs.github.io/geohash-olc/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.187 ms | 0.856 ms | **Blood 4.58× faster** |
| WASM32 `Oz` gz | 12.1 KiB | 23.8 KiB | -49% |
| Native ELF / RSS | 172.1 KiB / 1940 KiB | 332.5 KiB / 2672 KiB | -48% ELF |
| LLVM Tests | 25/25 passed (0.85s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` geospatial spatial indexing library covering **Geohash** (Gustavo Niemeyer Base32 + `u64` Morton bit-interleaving), **Google Open Location Code / Plus Codes** (full base-20 pair + 4×5 grid spec, shortening, and nearest-code recovery), **Bing Maps Quadkey**, **Web Mercator (EPSG:3857) Slippy Map Tiles**, and **spherical Haversine distance**.

- **`caps: []` and `0 unsafe`** — 100% pure Blood using only `std`, zero host capabilities, zero C/FFI, and zero external dependencies.
- **Native LLVM & freestanding `wasm32-unknown-unknown`** — uses Blood's deterministic pure `std.f64` math so VM, native LLVM, and WASM32 agree bit-for-bit.
- **Performance-first zero-allocation hot paths** — `u64` magic-bits Morton spread/squash (`0x5555...`, `0x3333...`), 256-byte O(1) decode LUTs, exact integer-grid Geohash neighbors (zero FP drift), exact `i64` OLC encoding/decoding, stack-buffer encoders, and verified `@budget(max_heap_allocs: 0)` proofs across all three codecs.
- **100% official vector conformance** — ports all **766** official Google Open Location Code CSV test vectors (`validityTests.csv`, `shortCodeTests.csv`, `encoding.csv`, `decoding.csv`) plus `georust/geohash` core/neighbor/`testcases.csv` vectors, Bing Maps Quadkey & Slippy Map vectors, and `std.Tape` property/fuzz suites.

## Installation

```sh
blood pkg add github:Blood-Libs/geohash-olc@v0.2.0 --name geohash_olc
```

## Quick Start

### Geohash (Base32 & `u64` Morton)

```blood
let slo: geohash_olc.Coord = geohash_olc.Coord.new(-120.6623, 35.3003)

// Encode / decode (precision 1..=12; tuple is (Coord, lat_err, lon_err))
let hash: str = geohash_olc.encode(slo, 10u64)?
assert hash == "9q60y60rhs"

let (center, lat_err, lon_err) = geohash_olc.decode(hash)?
let bbox: geohash_olc.Rect = geohash_olc.decode_bbox(hash)?
assert bbox.contains(center)

// Zero-allocation u64 Morton and stack-buffer APIs
let h64: u64 = geohash_olc.encode_u64(slo, 10u64)?
let (c_u64, _, _) = geohash_olc.decode_u64(h64, 10u64)?
let buf: [u8; 12] = [0u8; 12]
let written: u64 = geohash_olc.encode_into_buf(slo, 12u64, mut buf)?

// 8-way neighbors (wraps ±180° antimeridian, clamps ±90° poles)
let north: str = geohash_olc.neighbor("9q60y60rhs", .N)?
assert north == "9q60y60rht"
let all_nb: geohash_olc.Neighbors = geohash_olc.neighbors("2hb")?
assert all_nb.w == "ruz" // crosses -180° -> +180°

// Bounding-box coverage
let cells: Vec<str> = geohash_olc.geohash_cover_bbox(bbox, 5u64)?
```

### Google Open Location Code (Plus Codes)

```blood
// Encode at standard (10), extra (11..=15), or padded (2, 4, 6, 8) precision
let code: str = geohash_olc.olc_encode(47.0000625, 8.0000625, 10u64)?
assert code == "8FVC2222+22"
assert geohash_olc.olc_is_valid(code) && geohash_olc.olc_is_full(code)

// Decode into CodeArea { south, west, north, east, center_lat, center_lon, code_len }
let area: geohash_olc.CodeArea = geohash_olc.olc_decode(code)?
assert area.code_len == 10u64

// Shorten relative to a nearby reference and recover the nearest full code
let short_c: str = geohash_olc.olc_shorten("9C3W9QCJ+2VX", 51.3701125, -1.217765625)?
assert short_c == "+2VX"
assert geohash_olc.olc_is_short(short_c)

let full_c: str = geohash_olc.olc_recover_nearest(short_c, 51.3701125, -1.217765625)?
assert full_c == "9C3W9QCJ+2VX"
```

### Bing Maps Quadkey & Web Mercator Slippy Map Tiles

```blood
// London at zoom 10 -> TileCoord { z: 10, x: 511, y: 340 }
let tile: geohash_olc.TileCoord = geohash_olc.lat_lon_to_tile(51.5074, -0.1278, 10u8)?
let qk: str = geohash_olc.tile_to_quadkey(tile)?
assert geohash_olc.quadkey_to_tile(qk)? == tile

// Direct Morton bit-interleaving Quadkey (Bing Maps canonical example)
let bing: geohash_olc.TileCoord = geohash_olc.TileCoord.new(3u8, 3u32, 5u32)?
assert geohash_olc.tile_to_quadkey(bing)? == "213"

// Hierarchy, neighbors, and bbox coverage
let parent: Option<geohash_olc.TileCoord> = geohash_olc.tile_parent(bing)?
let kids: [geohash_olc.TileCoord; 4] = geohash_olc.tile_children(bing)?
let nbs: Vec<geohash_olc.TileCoord> = geohash_olc.tile_neighbors(bing)?
let bb: geohash_olc.Rect = geohash_olc.tile_to_bbox(bing)?
let cover: Vec<geohash_olc.TileCoord> = geohash_olc.tiles_for_bbox(bb, 3u8)?

// Spherical Haversine distance in meters (antimeridian-safe)
let meters: f64 = geohash_olc.haversine_meters(
    geohash_olc.Coord.from_lat_lon(51.5074, -0.1278),
    geohash_olc.Coord.from_lat_lon(40.7128, -74.0060),
)
```

## Architecture

| File | Responsibility |
|---|---|
| `types.blood` | `Coord`, `Rect`, `Direction`, `Error` + `.format()`, `haversine_meters`, zero-alloc inline ASCII helpers |
| `geohash.blood` | Magic-bits `u64` Morton spread/squash, 256B Base32 LUT, `encode`/`decode`/`encode_u64`/`decode_u64`/`encode_into_buf`, exact integer-grid `neighbor`/`neighbors`, `geohash_cover_bbox` |
| `olc.blood` | Full Google OLC / Plus Codes spec: 256B case-insensitive base-20 LUT, `olc_is_valid`/`olc_is_short`/`olc_is_full`, `i64` `olc_encode`/`olc_decode`, `olc_shorten`, `olc_recover_nearest` |
| `tile.blood` | `TileCoord` (`z in 0..=29`), Web Mercator `lat_lon_to_tile`/`tile_to_bbox`, Morton-interleaved `tile_to_quadkey`/`quadkey_to_tile`, `tile_parent`/`tile_children`/`tile_neighbor`/`tile_neighbors`/`tiles_for_bbox` |

## Parity & Coverage Matrix

| Feature | Upstream (`georust/geohash` + `google/open-location-code`) | `geohash_olc` (`v0.1.0`) | Notes |
|---|---|---|---|
| Geohash Base32 encode/decode (`1..=12`, NaN/Inf/range checks) | Yes (`georust/geohash`) | Yes | Includes exact `+90°`/`+180°` clamp (`"zzzzzzzzzzzz"`) |
| Geohash `u64` Morton fast path (`encode_u64`/`decode_u64`/`encode_into_buf`) | Internal only | Public API | Verified `@budget(max_heap_allocs: 0)` |
| Geohash 8-way neighbors (`neighbor`, `neighbors`, `neighbor_u64`) | Yes (wraps poles) | Yes (wraps ±180°, clamps ±90°) | Pure integer-grid arithmetic (zero FP drift) |
| Geohash `geohash_cover_bbox` / `geohash_cover_bbox_u64` | Not included | Built-in | Exact boundary handling + `DEFAULT_MAX_COVER_CELLS` guard |
| OLC `olc_encode` / `olc_encode_integers` (2..=15 + 4×5 grid) | Yes (`google/open-location-code`) | Yes | 302/302 exact integer parity; 13/302 (4.30% ≤ 5%) IEEE-754 boundary diffs matching upstream JS/Go/Rust |
| OLC `olc_decode` (`CodeArea`, >15 digit truncation) | Yes | Yes | 420/420 official `decoding.csv` vectors within `1e-10` |
| OLC `olc_is_valid` / `olc_is_short` / `olc_is_full` | Yes | Yes | 25/25 official `validityTests.csv` + out-of-range first-pair checks, zero-alloc |
| OLC `olc_shorten` & `olc_recover_nearest` | Yes | Yes | 19/19 official `shortCodeTests.csv`, antimeridian & pole safe; guards against trimming 8-digit codes to bare `"+"` |
| Bing Maps Quadkey (`tile_to_quadkey`, `quadkey_to_tile`, `tile_to_quadkey_buf`) | Separate crate | Built-in | Direct Morton bit-interleaving, `z in 0..=29`, zero-alloc buffer path |
| Web Mercator Slippy Tiles (`lat_lon_to_tile`, `tile_to_bbox`, hierarchy, `tiles_for_bbox`) | Separate crate | Built-in | Clamps `±85.05112878°`, wraps `x` across ±180°, bounds-checks `y` |
| `haversine_meters` | Separate crate | Built-in | IUGG mean Earth radius (`6,371,008.8 m`), antimeridian-safe |

### Behavioral Notes
- **`decode(hash)` tuple order:** Returns `(Coord, lat_err, lon_err)` (`y` error then `x` error). Use `decode_detail(hash) -> DecodedGeohash` when named fields (`coord`, `lat_err`, `lon_err`, `bbox`) are preferred.
- **Polar neighbor semantics:** Unlike `georust/geohash` (which wraps latitude across the poles so north of `+90°` jumps to `-90°`), `geohash_olc.neighbor` wraps longitude modulo `360°` across the ±180° antimeridian and clamps latitude at the ±90° poles.
- **Antimeridian-crossing bboxes:** `geohash_cover_bbox` and `tiles_for_bbox` require `min.x <= max.x && min.y <= max.y`; split antimeridian-crossing boxes into `[min_lon, 180]` and `[-180, max_lon]`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `geo` 0.30.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`6840682748678261042`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 46-geohash-olc Benchmark Workload (Geohash Encode/Decode/8-Neighbors + Open Location Code Encode/Decode/Shorten/Recover)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.187 ms/call | 0.856 ms/call | **Blood 4.58× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1940 KiB | 2672 KiB | -27% |
| **Native ELF binary** (stripped release) | 172.1 KiB | 332.5 KiB | -48% |
| **Release build time** (cold) | 1.9s | 10.4s | 5.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.238 ms/call | 1.403 ms/call | **Blood 5.90× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 41.5 KiB / **14.3 KiB** | 66.2 KiB / 26.5 KiB | -46% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 25.6 KiB / **12.1 KiB** | 50.5 KiB / 23.8 KiB | -49% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=25 executed=25 passed=25 failed=0 skipped=0 refused=0` (0.85s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 4.58× faster natively** (`0.187 ms` vs `0.856 ms`) and **Blood is 5.90× faster in WASM32** (-49% `Oz` gz), with `0 unsafe`, `caps: []`, -48% native ELF, and -27% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE.md](NOTICE.md) for upstream attribution and specification credits.
