# tigr_ed25519 documentation

- [Signing and verifying](signing.md): keys, hex strings, byte lists, errors.
- [Security and limits](security.md): what is not protected, input handling, tested platforms.
- [Primitives](primitives.md): the `sha512` and `gf25519_and_points` imports and the helpers of `ed25519_api`.

The package depends on `tigr_bytesutil` for hex conversion; `daomai install tigr_ed25519` installs the version listed in the release metadata.

There is no X25519 key exchange in this package.
