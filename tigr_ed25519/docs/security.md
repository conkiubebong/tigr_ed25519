# Security and limits

This is a port of the public-domain TweetNaCl reference made for correctness. It has not been hardened or audited.

## Timing

The arithmetic is not constant-time. Scalar multiplication and field reduction branch on values derived from the secret key. Do not use it where an attacker can measure signing time or share the machine.

## Key generation

`signing_key_generate` takes the 32-byte seed from the Windows system generator (`BCryptGenRandom`). It raises `OSError` if that call fails; there is no fallback.

It does not work on Linux: the call stops the program with `trap: native DLL calls (@extern) are not supported on Linux`. There, take 32 bytes from `getrandom` and pass them to `signing_key_from_bytes`. This program builds for Linux only (`--target linux-x64`):

```tigr
import mem
from hexcodec import bytes_to_hex
from tigr_ed25519 import signing_key_from_bytes

@extern("C", dll="libc.so.6")
def getrandom(buffer: int, count: int, flags: u32) -> int:
    pass

def main() -> None:
    block: int = mem.alloc(32)
    if getrandom(block, 32, u32(0)) != 32:
        raise OSError("getrandom failed")
    seed: list[int] = []
    for i in range(32):
        seed.append(mem.read_u8(block + i))
    mem.free(block)
    key = signing_key_from_bytes(bytes_to_hex(seed))
    print(str(len(key.verifying_key().to_bytes())))     # 64

main()
```

**Release v0.1.7 and earlier are unsafe here.** Their `signing_key_generate` uses the standard `random` module, a generator seeded from the clock, so the private key can be guessed. Replace every key made with them. The fix is on `main` and not yet released.

## Input handling

| Input | What happens when it is malformed |
|---|---|
| Seed hex that is not 64 characters of `0-9`, `a-f` | `signing_key_from_bytes`, `SigningKey`, `sign` and `verifying_key` raise `ValueError` |
| Message hex with another character or an odd length | `SigningKey.sign` raises `ValueError` |
| Public key, message or signature hex | `VerifyingKey.verify` returns `False` |
| Seed list that is not 32 values of 0 to 255 | `derive_public_key_bytes` and `sign_bytes` raise `ValueError` |
| Message value outside 0 to 255 | `sign_bytes` raises `ValueError` |
| Key, message or signature value outside 0 to 255 | `verify_bytes` returns `False` |

Uppercase hex is refused; lowercase it first. Release v0.1.7 and earlier check none of this: they read unknown characters as zero, stop on odd lengths and accept a seed of any length.

`hex_to_bytes`, which `ed25519_api` re-exports from `tigr_bytesutil`, still does not validate its input.

## Tested platforms

The tests pass on Windows x64. On Linux x64 (Debian under WSL) all pass except `tests/test_keygen.tg`: [key generation](#key-generation) is Windows only. The release metadata (`update.json`) lists Windows x64 as the verified target. Other platforms have not been tested.
