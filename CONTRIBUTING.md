# Contributing New Map Hashes

## Hash Specification

Hashes are 16-character lowercase hex 64-bit `average_hash` values computed from `http://127.0.0.1:8111/map.img` (Rec.601 luma grayscale + `Lanczos3` resize to `8x8`, compatible with Python `imagehash.average_hash`).

## How to add a missing map

1. Capture the 16-char hex `average_hash` of `map.img` while loaded into the map (for example via `imagehash.average_hash(Image.open("map.img"))` or from `[RPC] Unknown map hash: <hex>` in ThunderStrike logs).
2. Add `"<hex>": "<Exact Map Name>"` to `maps.json`.
3. Check off the map in `README.md` if it is listed under **Missing Maps** and open a Pull Request.
