# Primitives

These are the building blocks of [signing](signing.md). Most programs do not need them. Everything here has the same [limits](security.md) as the rest of the package.

## sha512

`sha512(message: list[int]) -> list[int]` returns the 64-byte SHA-512 digest (FIPS 180-4).

```tigr
from sha512 import sha512
from hexcodec import bytes_to_hex

def main() -> None:
    print(bytes_to_hex(sha512([97, 98, 99])))    # ddaf35a1...

main()
```

The import also exports the parts of the algorithm: `sha512_pad`, `sha512_k`, `sha512_h0`, `sha512_rotr`, `ch`, `maj`, `big_sigma0`, `big_sigma1`, `small_sigma0`, `small_sigma1`, `be_bytes_to_u64` and `u64_to_be_bytes`.

## gf25519_and_points

A field element is an `Array[int, 16]` of 16-bit limbs modulo 2^255 - 19. A curve point is an `Array[int, 64]` holding the extended coordinates X, Y, Z and T, 16 limbs each.

| Group | Functions |
|---|---|
| Constants | `gf_zero`, `gf_one`, `gf_121665`, `gf_D`, `gf_D2`, `gf_I`, `gf_X`, `gf_Y` |
| Field arithmetic | `gf_add`, `gf_sub`, `gf_mul`, `gf_sq`, `inv25519`, `pow2523`, `car25519`, `gf_select` |
| Field encoding | `pack25519`, `unpack25519`, `neq25519`, `par25519` |
| Points | `point_add`, `scalarmult`, `scalarbase`, `point_make`, `point_get`, `point_select` |
| Point encoding | `pack_point`, `unpackneg`, `point_decompress_ok` |
| Helper | `pow2_table` |

`unpackneg` returns the **negated** point, as TweetNaCl does, and does not report a bad encoding: call `point_decompress_ok` first.

This program derives a public key step by step and compares it with `derive_public_key_bytes`:

```tigr
from sha512 import sha512
from gf25519_and_points import scalarbase, pack_point
from ed25519_api import clamp_scalar, derive_public_key_bytes

def main() -> None:
    seed: list[int] = []
    for i in range(32):
        seed.append(i)
    scalar = clamp_scalar(sha512(seed))
    public_key = pack_point(scalarbase(scalar))
    expected = derive_public_key_bytes(seed)
    same: bool = True
    for i in range(32):
        if public_key[i] != expected[i]:
            same = False
    print(str(same))    # True

main()
```

## Helpers in ed25519_api

Besides the [signing API](signing.md), `ed25519_api` exports:

| Function | Result |
|---|---|
| `clamp_scalar(d)` | copy of `d` with the Ed25519 scalar bits set |
| `group_order_l()` | the group order `L` as 32 little-endian bytes |
| `modL(x)` | a 64-entry base-256 accumulator reduced modulo `L`, 32 bytes |
| `reduce64(r)` | the same for a 64-byte hash |
| `concat_bytes(a, b)` | new list with `a` followed by `b` |
| `slice_bytes(a, start, end)` | new list with `a[start]` to `a[end - 1]` |

It also re-exports `sha512`, `point_add`, `scalarmult`, `scalarbase`, `pack_point`, `unpackneg`, `point_decompress_ok`, `hex_to_bytes` and `bytes_to_hex` from the modules it uses.
