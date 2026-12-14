# Security and limits

This is a port of the public-domain TweetNaCl reference made for correctness. It has not been hardened or audited.

## Timing

The arithmetic is not constant-time. Scalar multiplication and field reduction branch on values derived from the secret key. Do not use it where an attacker can measure signing time or share the machine.

## Key generation

`signing_key_generate` draws the seed from the standard `random` module: a SplitMix64 generator seeded from the clock. It is predictable and is **not** a cryptographic random generator. Use it for tests only. For real keys, obtain 32 bytes from your operating system's secure random source and pass them as hex to `signing_key_from_bytes`.

## Input handling

The hex functions do not validate their input:

- a character outside `0-9` and `a-f`, **including uppercase `A-F`**, is read as zero, so you get a wrong key or signature without an error;
- a string of odd length stops the program with `trap: index out of range`;
- the seed length is not checked, so `sign`, `verifying_key` and the byte functions accept a seed that is not 32 bytes and compute a result from it.

Check length and alphabet yourself before passing in text from outside:

```tigr
def is_hex(text: str, length: int) -> bool:
    if len(text) != length:
        return False
    digits: str = "0123456789abcdef"
    for c in text:
        if c not in digits:
            return False
    return True

def main() -> None:
    print(str(is_hex("ab01", 4)))    # True
    print(str(is_hex("AB01", 4)))    # False

main()
```

## Tested platforms

The tests pass on Windows x64 and on Linux x64 (Debian under WSL). The release metadata (`update.json`) lists Windows x64 as the verified target. Other platforms have not been tested.
