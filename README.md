# mire-registry

Official package registry for the [Mire](https://github.com/mire-lang) language ecosystem.

Repository: https://github.com/mire-lang/libs

## Packages

| Package | Version(s) | Method | Description | Repository |
|---------|------------|--------|-------------|------------|
| mire | 2.1.0-beta (default), 1.2.4 | clone | Core library — vec, map, str, maybe, result, arr, std macros | https://github.com/mire-lang/mire-lib |
| kioto | 3.1.0 (default), 2.5.0 | clone | Standard library — core types, collections, I/O, networking, crypto | https://github.com/mire-lang/Kioto |
| sdl | 1.3.1 | clone | SDL2 + SDL3 bindings — video, rendering, audio, events | https://github.com/mire-lang/SDL |
| sqlite | 0.1.0 | clone | SQLite FFI bindings | https://github.com/mire-lang/sqlite |
| wasm | 0.3.0 | clone | WASI host primitives — `host` and `memory` | https://github.com/mire-lang/wasm |
| ilogical | 0.1.0 | clone | Logical data processing — values, JSON, TOML, binary, schemas, encoding, URLs, web types | https://github.com/mire-lang/ilogical |
| avenys | 4.4.44 | release | Mire compiler — compiler binary and runtime/PAL sources | https://github.com/mire-lang/Avenys-rust |
| owl | 1.6.12 | release | Package & project manager for Mire | https://github.com/mire-lang/owl |

Two install methods are supported by `owl install`:

- `method = "clone"` — owl git-clones the repo into `~/.owl/libs/<name>@<version>`
  (pinned by `ref` and `commit`).
- `method = "release"` — owl downloads the signed release asset from GitHub,
  verifies its SHA-256, and extracts it.

## Structure

```
libs/
  reg/
    registry.json        registry metadata (protocol, mirrors, key)
    registry.toml        MOR configuration and default symlinks
    index.toml           package index — sync database
    index.toml.sig       Ed25519 signature over index.toml
  README.md              this file
  LICENSE                license terms
  packages/              published tarballs (.tar.zst)
  docs/
    CREATING-LIBRARIES.md  guide for adding new packages
    KEY-ROTATION.md        signing key, fingerprints and re-signing steps
```

## Using the registry

```bash
# Add this registry to owl (trusts the registry signing key)
owl load -Lu https://github.com/mire-lang/libs

# Sync registries (fetches + verifies index.toml.sig)
owl load -Ls

# Install a package
owl install mire
owl install kioto
owl install sdl
```

The registry `reg/index.toml` is signed with the registry Ed25519 key; owl
verifies `reg/index.toml.sig` on every sync and refuses to use an unsigned or
invalid index.

The signing key was rotated on 2026-11-12 (serial 64) because the previous
private key was lost. The index is at serial 65 as of 2026-11-25. See [docs/KEY-ROTATION.md](docs/KEY-ROTATION.md) for the
current public key, its fingerprint and the re-signing procedure. Clients that
already trusted the retired key must re-add the registry once.

## Adding a package

1. Create a root-level repo with its own `owl.toml`
2. Add a `[[packages]]` entry to `reg/index.toml` (method `clone` or `release`)
3. For `method = "release"`: publish a tarball release on GitHub, set `asset` and `sha256`
4. Re-sign `reg/index.toml` and update `reg/registry.json` (`serial`, `packages`, `expires`) — see [docs/KEY-ROTATION.md](docs/KEY-ROTATION.md)
5. Open a PR to this repository

See [docs/CREATING-LIBRARIES.md](docs/CREATING-LIBRARIES.md) for the full guide.
