# Changelog

All notable changes to `geohash_olc` are documented in this file.

## [0.2.0] - 2026-12-31

### Performance
- **Single-Shot SSO ASCII String Construction (`types.blood`):**
  - Replaced byte-by-byte `str.push_byte` loops in `ascii_buf_to_str` with `std.bytes.to_str_ascii` (SWAR word-level ASCII validation + single-shot inline SSO `str` construction, zero heap allocations for `len <= 23`).
  - Simplified `Coord.is_valid` to rely on IEEE-754 range checks (`[-180, 180] x [-90, 90]`) which reject `NaN`/`±Inf` in 4 comparisons without redundant `is_finite()` bit checks.
- **Branchless SWAR Morton Neighbor Arithmetic & Suffix-Delta Formatting (`geohash.blood`):**
  - Replaced 8× `morton_deinterleave` + 8× `morton_interleave` in `neighbors` and `neighbor`/`neighbor_u64` with direct SWAR interleaved bit-arithmetic (`MORTON_EVEN_MASK`/`MORTON_ODD_MASK`) using compile-time `GEOHASH_{LAT,LON}_{MASK,STEP,SPAN}` lookup tables (zero deinterleave, zero re-interleave, branchless antimeridian ±180° wraparound).
  - Added `format_neighbor_delta` in `neighbors`: patches only the changed trailing Base32 character(s) (1-byte fast path with zero loops on ~75% of cells, exact branchless `(lz * 13) >> 6` prefix preservation otherwise).
  - Formatted directly from left-aligned 64-bit Morton integers (`full_morton_to_buf`, `parse_base32_full`) and added `@overflow(wrap)` across all bit-twiddling hot paths.
- **Single-Pass Fused OLC Decoder & Direct Integer Nearest Recovery (`olc.blood`):**
  - Fused validation and decoding in `olc_decode_bytes` into a single pass with specialized unrolled fast paths for 8-, 10-, and 11-digit unpadded codes, bit-shifts for 4×5 grid indexing, and `@overflow(wrap)` — eliminating 17 runtime overflow checks and redundant passes.
  - Optimized `olc_encode_integers_into_buf` with unsigned arithmetic, unrolled 4-pair output (`olc_write_4_pairs`), direct writes to `out` (removing the intermediate `work` copy), and skipping unused trailing grid/pair digits for lengths `<= 11`.
  - Added fast in-range bypasses in `olc_normalize_lon` (avoiding `rem_euclid`) and `olc_location_to_integers` (avoiding 64-bit modulo).
  - Rewrote `olc_recover_nearest` to operate directly on integer prefix cells `(pref_lat, pref_lon)` and suffix digits without intermediate ASCII re-encoding/re-decoding, preserving exact ±180° antimeridian and ±90° polar semantics.
  - Single-pass `olc_shorten` with zero-copy uppercase suffix fast path (`upper_code_suffix`).
- **Verification & Proofs:**
  - `261 proved, 0 checked` (`100.0% loop-proved` across all hot loops) verified via `blood profile --prove`.
  - `@budget(max_heap_allocs: 0)` proved across Geohash (`encode`, `decode`, `neighbor`, `neighbors`, `encode_u64`, `decode_u64`, `neighbor_u64`, `haversine_meters`) and OLC (`olc_is_valid`, `olc_is_short`, `olc_is_full`, `olc_encode`, `olc_decode`, `olc_shorten`, `olc_recover_nearest`).
  - **2.94× end-to-end VM BIR speedup** on the 1,800-record geospatial benchmark fixture (`25,212,122` → `8,575,824` net VM steps; `3.70×` library-only speedup; FNV-1a bit-exact `6840682748678261042`).
  - 100% API compatibility with `v0.1.0`, `caps: []`, `0 unsafe`, `0 lint findings`.

## [0.1.0] - 2026-12-30

### Added
- **Spatial Primitives & Utilities (`types.blood`):**
  - `@derive(Copy, Eq, Show)` value types `Coord { x, y }` (`lon`, `lat`), `Rect { min, max }`,
    `Direction` (`N, NE, E, SE, S, SW, W, NW`), unified `Error` enum with `.format()` diagnostics,
    and antimeridian-safe spherical `haversine_meters(a, b)` using the IUGG/GRS80 mean Earth radius.
- **Geohash Engine (`geohash.blood`):**
  - Gustavo Niemeyer Base32 (`0123456789bcdefghjkmnpqrstuvwxyz`) encoding and decoding for precision
    `1..=12`, rejecting NaN/Inf and out-of-range coordinates, with exact clamping at `+90°`/`+180°`.
  - Magic-bits 64-bit Morton interleaving (`morton_spread`, `morton_squash`, `morton_interleave`,
    `morton_deinterleave`), O(1) 256-byte reverse LUT, and zero-allocation integer/buffer APIs
    (`encode_u64`, `decode_u64`, `encode_u64_bits`, `decode_u64_bits`, `encode_into_buf`,
    `hash_str_to_u64`, `hash_bytes_to_u64`, `u64_to_hash_buf`).
  - Exact integer-grid 8-way neighbor lookups (`neighbor`, `neighbor_u64`, `neighbors`) wrapping
    cleanly across the ±180° antimeridian and clamping at the ±90° poles with zero floating-point drift.
  - Bounding-box coverage (`geohash_cover_bbox`, `geohash_cover_bbox_u64`,
    `geohash_cover_bbox_with_limit`) with exact boundary handling and cell-count safety ceiling.
- **Google Open Location Code / Plus Codes (`olc.blood`):**
  - Full specification compliance: base-20 alphabet (`23456789CFGHJMPQRVWX`), 256-byte case-insensitive
    decode LUT, separator `'+'` at position 8, `'0'` padding, pair encoding (`2..=10`), and 4×5 grid
    refinement (`11..=15`, clamping `> 15`).
  - Zero-allocation validators (`olc_is_valid`, `olc_is_short`, `olc_is_full` and byte-slice variants),
    exact `i64` coordinate conversion and encoding (`olc_location_to_integers`, `olc_encode_integers`,
    `olc_encode_into_buf`, `olc_encode`), exact `i64` decoding (`olc_decode`, `olc_decode_bytes`) into
    `CodeArea { south, west, north, east, center_lat, center_lon, code_len }`.
  - Reference-based shortening (`olc_shorten` with official `0.3 * resolution` margins for 8, 6, and
    4 leading characters) and nearest-code recovery (`olc_recover_nearest`) across ±180° and ±90°.
- **Bing Maps Quadkey & Web Mercator Slippy Map Tiles (`tile.blood`):**
  - `TileCoord { z, x, y }` (`z in 0..=29`), Web Mercator projection (`lat_lon_to_tile`,
    `tile_to_bbox` with `±85.05112878°` clamping), direct Morton-interleaved Quadkey conversion
    (`tile_to_quadkey`, `tile_to_quadkey_buf`, `quadkey_to_tile`, `quadkey_bytes_to_tile`,
    `tile_to_morton`, `morton_to_tile`), hierarchy (`tile_parent`, `tile_children`), directional and
    deduplicated neighbors (`tile_neighbor`, `tile_neighbors`), and bbox coverage (`tiles_for_bbox`).
- **Verification & Test Suite:**
  - 25 test suites porting all 766 official `google/open-location-code` CSV vectors (`validityTests.csv`,
    `shortCodeTests.csv`, `encoding.csv`, `decoding.csv`), `georust/geohash` core/neighbor/`testcases.csv`
    vectors, Bing Maps Quadkey & Slippy Map vectors, `@budget(max_heap_allocs: 0)` proofs across all
    hot paths, and 5 `std.Tape` property/fuzz suites.
