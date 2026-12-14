# Signing and verifying

Import from `tigr_ed25519`. The older import `ed25519_api` exports the same names; release v0.1.7 has only `ed25519_api`.

## Formats

| Value | Size | Hex characters |
|---|---|---|
| Seed (the private key) | 32 bytes | 64 |
| Public key | 32 bytes | 64 |
| Signature (`R` followed by `S`) | 64 bytes | 128 |
| Message | any length | two per byte |

Hex must be lowercase and of even length. Anything else is refused; see [input handling](security.md#input-handling).

## Keys

| Function or method | Result |
|---|---|
| `signing_key_from_bytes(seed_hex: str)` | `SigningKey` for the given seed |
| `SigningKey(seed_hex: str)` | the same |
| `signing_key_generate()` | `SigningKey` with a new random seed, [Windows only](security.md#key-generation) |
| `SigningKey.to_bytes()` | the seed as hex |
| `SigningKey.verifying_key()` | `VerifyingKey` with the public key |
| `VerifyingKey(pk_hex: str)` | `VerifyingKey` for a public key you received |
| `VerifyingKey.to_bytes()` | the public key as hex |

Despite the names, `to_bytes` returns a hex `str`, not a byte list.

## Sign and verify

`SigningKey.sign(message_hex: str) -> str` returns the signature as hex. `VerifyingKey.verify(message_hex: str, signature_hex: str) -> bool` returns `False` for a bad signature or malformed hex; it does not raise. `sign` raises `ValueError` for malformed hex.

The sender and the receiver usually hold different things: the sender has the seed, the receiver has only the public key.

```tigr
from tigr_ed25519 import signing_key_from_bytes, VerifyingKey

def main() -> None:
    # A public test seed from RFC 8032. Never use it for real data.
    sk = signing_key_from_bytes("9d61b19deffd5a60ba844af492ec2cc44449c5697b326919703bac031cae7f60")
    pk_hex: str = sk.verifying_key().to_bytes()
    message_hex: str = "68656c6c6f"                # "hello"
    signature_hex: str = sk.sign(message_hex)

    receiver = VerifyingKey(pk_hex)
    print(str(receiver.verify(message_hex, signature_hex)))    # True
    print(str(receiver.verify("68656c6c70", signature_hex)))   # False

main()
```

## Byte lists

When you already have bytes as `list[int]` (0 to 255), skip the hex strings.

| Function | Result |
|---|---|
| `derive_public_key_bytes(seed: list[int])` | 32-byte public key |
| `sign_bytes(seed: list[int], message: list[int])` | 64-byte signature |
| `verify_bytes(pk: list[int], message: list[int], signature: list[int])` | `bool` |

```tigr
from tigr_ed25519 import derive_public_key_bytes, sign_bytes, verify_bytes

def main() -> None:
    # A fixed seed for the example only.
    seed: list[int] = []
    for i in range(32):
        seed.append(i)
    message: list[int] = [104, 101, 108, 108, 111]
    pk = derive_public_key_bytes(seed)
    signature = sign_bytes(seed, message)
    print(str(len(pk)) + " " + str(len(signature)))    # 32 64
    print(str(verify_bytes(pk, message, signature)))   # True

main()
```

## What verification rejects

`verify_bytes` (and so `VerifyingKey.verify`) returns `False` when:

- the signature is not 64 bytes or the public key is not 32 bytes;
- a value in any of the three lists is outside 0 to 255;
- `S`, the second half of the signature, is not less than the group order (RFC 8032 section 5.1.7), so `S + L` variants of a valid signature are refused;
- the public key does not decode to a curve point;
- the recomputed `R` differs from the first half of the signature.
