# Module map

Generated from the current .tg source tree for **tigr_ed25519**.

- Distribution/import identifiers: `ed25519_api, gf25519_and_points, sha512`; main import `tigr_ed25519` (not yet in `update.json`, added at the next release)

## Capabilities

Install with `daomai install tigr_ed25519`. Imports: `tigr_ed25519` (from the next release), `ed25519_api`, `gf25519_and_points`, `sha512`. Dependencies: `tigr_bytesutil`. Verified targets: Windows x64, native release build. See the [install commands and example](../README.md#install) and the [documentation](docs/README.md).

| Task | Public API | Source owner |
| --- | --- | --- |
| Derive a verification key, sign a message and verify an Ed25519 signature | `signing_key_from_bytes`, `SigningKey.sign`, `SigningKey.verifying_key`, `VerifyingKey.verify` | `tigr_ed25519/ed25519_impl/signatures.tg` |
| Derive keys, sign and verify using byte lists | `derive_public_key_bytes`, `sign_bytes`, `verify_bytes` | `tigr_ed25519/ed25519_impl/signatures.tg` |
| Compute SHA-512 hashes | `sha512` | `tigr_ed25519/ed25519_impl/hash/sha512.tg` |

A seed is exactly 32 bytes. The hex API accepts even-length lowercase hex and refuses anything else. `signing_key_generate` uses the Windows system generator and traps on Linux.

## Source ownership

- `tigr_ed25519/__init__.tg`
- `tigr_ed25519/ed25519_impl/signatures.tg`
- `tigr_ed25519/ed25519_impl/curve/points.tg`
- `ed25519_api.tg`
- `gf25519_and_points.tg`
- `sha512.tg`
- `tigr_ed25519/ed25519_impl/hash/sha512.tg`

## Public API

- `tigr_ed25519/ed25519_impl/curve/points.tg` — `car25519(o: Array[int, 16])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `gf_121665()`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `gf_add(a: Array[int, 16], b: Array[int, 16])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `gf_D()`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `gf_D2()`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `gf_I()`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `gf_mul(a: Array[int, 16], b: Array[int, 16])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `gf_one()`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `gf_select(p: Array[int, 16], q: Array[int, 16], b: int)`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `gf_sq(a: Array[int, 16])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `gf_sub(a: Array[int, 16], b: Array[int, 16])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `gf_X()`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `gf_Y()`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `gf_zero()`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `inv25519(i: Array[int, 16])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `neq25519(a: Array[int, 16], b: Array[int, 16])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `pack_point(p: Array[int, 64])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `pack25519(n: Array[int, 16])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `par25519(a: Array[int, 16])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `point_add(p: Array[int, 64], q: Array[int, 64])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `point_decompress_ok(p: list[int])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `point_get(p: Array[int, 64], coord: int)`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `point_make(x: Array[int, 16], y: Array[int, 16], z: Array[int, 16], t: Array[int, 16])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `point_select(p: Array[int, 64], q: Array[int, 64], b: int)`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `pow2_table(n: int)`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `pow2523(i: Array[int, 16])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `scalarbase(s: list[int])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `scalarmult(q: Array[int, 64], s: list[int])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `unpack25519(n: list[int])`
- `tigr_ed25519/ed25519_impl/curve/points.tg` — `unpackneg(p: list[int])`
- `tigr_ed25519/ed25519_impl/hash/sha512.tg` — `be_bytes_to_u64(data: list[int], offset: int)`
- `tigr_ed25519/ed25519_impl/hash/sha512.tg` — `big_sigma0(x: u64)`
- `tigr_ed25519/ed25519_impl/hash/sha512.tg` — `big_sigma1(x: u64)`
- `tigr_ed25519/ed25519_impl/hash/sha512.tg` — `ch(x: u64, y: u64, z: u64)`
- `tigr_ed25519/ed25519_impl/hash/sha512.tg` — `maj(x: u64, y: u64, z: u64)`
- `tigr_ed25519/ed25519_impl/hash/sha512.tg` — `sha512_h0()`
- `tigr_ed25519/ed25519_impl/hash/sha512.tg` — `sha512_k()`
- `tigr_ed25519/ed25519_impl/hash/sha512.tg` — `sha512_pad(message: list[int])`
- `tigr_ed25519/ed25519_impl/hash/sha512.tg` — `sha512_rotr(x: u64, n: int)`
- `tigr_ed25519/ed25519_impl/hash/sha512.tg` — `sha512(message: list[int])`
- `tigr_ed25519/ed25519_impl/hash/sha512.tg` — `small_sigma0(x: u64)`
- `tigr_ed25519/ed25519_impl/hash/sha512.tg` — `small_sigma1(x: u64)`
- `tigr_ed25519/ed25519_impl/hash/sha512.tg` — `u64_to_be_bytes(v: u64, out: list[int])`
- `tigr_ed25519/ed25519_impl/signatures.tg` — `clamp_scalar(d: list[int])`
- `tigr_ed25519/ed25519_impl/signatures.tg` — `concat_bytes(a: list[int], b: list[int])`
- `tigr_ed25519/ed25519_impl/signatures.tg` — `derive_public_key_bytes(seed: list[int])`
- `tigr_ed25519/ed25519_impl/signatures.tg` — `group_order_l()`
- `tigr_ed25519/ed25519_impl/signatures.tg` — `modL(x_in: list[int])`
- `tigr_ed25519/ed25519_impl/signatures.tg` — `reduce64(r: list[int])`
- `tigr_ed25519/ed25519_impl/signatures.tg` — `sign_bytes(seed: list[int], message: list[int])`
- `tigr_ed25519/ed25519_impl/signatures.tg` — `sign(self, message_hex: str)`
- `tigr_ed25519/ed25519_impl/signatures.tg` — `signing_key_from_bytes(seed_hex: str)`
- `tigr_ed25519/ed25519_impl/signatures.tg` — `signing_key_generate()`
- `tigr_ed25519/ed25519_impl/signatures.tg` — `slice_bytes(a: list[int], start: int, end: int)`
- `tigr_ed25519/ed25519_impl/signatures.tg` — `to_bytes(self)`
- `tigr_ed25519/ed25519_impl/signatures.tg` — `verify_bytes(pk: list[int], message: list[int], signature: list[int])`
- `tigr_ed25519/ed25519_impl/signatures.tg` — `verify(self, message_hex: str, signature_hex: str)`
- `tigr_ed25519/ed25519_impl/signatures.tg` — `verifying_key(self)`

## Dependencies

- `tigr_ed25519/__init__.tg` → `tigr_ed25519.ed25519_impl.signatures`
- `ed25519_api.tg` → `tigr_ed25519.ed25519_impl.signatures`
- `ed25519_api.tg` → `gf25519_and_points`
- `ed25519_api.tg` → `hexcodec`
- `ed25519_api.tg` → `sha512`
- `gf25519_and_points.tg` → `tigr_ed25519.ed25519_impl.curve.points`
- `sha512.tg` → `tigr_ed25519.ed25519_impl.hash.sha512`
- `tigr_ed25519/ed25519_impl/signatures.tg` → `gf25519_and_points`
- `tigr_ed25519/ed25519_impl/signatures.tg` → `hexcodec`
- `tigr_ed25519/ed25519_impl/signatures.tg` → `mem`
- `tigr_ed25519/ed25519_impl/signatures.tg` → `sha512`
