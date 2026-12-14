# tigr-ed25519

Ed25519 (RFC 8032) key generation, signing and verification in pure Tigr. Seeds, keys, messages and signatures are lowercase hex strings; a byte-list API is also available.

**Not a hardened implementation:** it is not constant-time. `signing_key_generate` works on Windows only. Read [Security and limits](tigr_ed25519/docs/security.md) before using it.

**Release v0.1.7 and earlier:** `signing_key_generate` makes guessable private keys, and malformed hex is not rejected. Do not use keys generated with them. The fix is on `main` and not yet released.

## Install

```
daomai install tigr-ed25519
```

## Quick start

```tigr
from tigr_ed25519 import signing_key_from_bytes

def main() -> None:
    # A public test seed from RFC 8032. Never use it for real data.
    sk = signing_key_from_bytes("4ccd089b28ff96da9db6c346ec114e0f5b8a319f35aba624da8cf6ed4fb8a6fb")
    vk = sk.verifying_key()
    signature: str = sk.sign("72")                 # the message is the single byte 0x72
    print(vk.to_bytes())                           # 3d4017c3...
    print(str(vk.verify("72", signature)))         # True

main()
```

The `tigr_ed25519` import is newer than release v0.1.7. With v0.1.7, write `from ed25519_api import ...` instead; it has the same names.

## Imports

| Import | Gives | Page |
|---|---|---|
| `tigr_ed25519` | `SigningKey`, `VerifyingKey` and the byte-list functions | [Signing and verifying](tigr_ed25519/docs/signing.md) |
| `ed25519_api` | the same API plus its scalar and byte helpers | [Signing and verifying](tigr_ed25519/docs/signing.md) |
| `sha512` | SHA-512 | [Primitives](tigr_ed25519/docs/primitives.md#sha512) |
| `gf25519_and_points` | field and curve point arithmetic | [Primitives](tigr_ed25519/docs/primitives.md#gf25519_and_points) |

Full index: [tigr_ed25519/docs/README.md](tigr_ed25519/docs/README.md). Licence: [MIT](tigr_ed25519/LICENSE).
