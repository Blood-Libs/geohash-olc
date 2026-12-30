# Changelog

All notable changes to `geohash_olc` are documented in this file.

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
