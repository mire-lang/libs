# mire-registry

Official package registry for the [Mire](https://github.com/mire-lang) language ecosystem.

Repository: https://github.com/mire-lang/libs

## Packages

| Package | Version(s) | Method | Description | Repository |
|---------|------------|--------|-------------|------------|
| mire | 2.1.5-beta (default), 2.1.4-beta, 1.2.4 | clone | Core library — vec, map, str, maybe, result, arr, std macros | https://github.com/mire-lang/mire-lib |
| kioto | 3.1.1 (default), 3.1.0, 2.5.0 | clone | Standard library — core types, collections, I/O, networking, crypto | https://github.com/mire-lang/Kioto |
| sdl | 1.3.2 (default), 1.3.1 | clone | SDL2 + SDL3 bindings — video, rendering, audio, events | https://github.com/mire-lang/SDL |
| sqlite | 0.1.1 (default), 0.1.0 | clone | SQLite FFI bindings | https://github.com/mire-lang/sqlite |
| wasm | 0.3.2 (default), 0.3.1 | clone | WASI host primitives — `host` and `memory` | https://github.com/mire-lang/wasm-lib |
| ilogical | 0.1.1 (default), 0.1.0 | clone | Logical data processing — values, JSON, TOML, binary, schemas, encoding, URLs, web types | https://github.com/mire-lang/ilogical |
| avenys | 4.4.49 (default), 4.4.44 | clone (4.4.49), release (4.4.44) | Mire compiler — compiler binary and runtime sources | https://github.com/mire-lang/Avenys-rust |
| owl | 1.6.15 (default), 1.6.12 | clone (1.6.15), release (1.6.12) | Package & project manager for Mire | https://github.com/mire-lang/owl |

Two install methods are supported by `owl install`:

- `method = "clone"` — owl git-clones the repo into `~/.owl/libs/<name>@<version>`
  (pinned by `ref` and `commit`).
- `method = "release"` — owl downloads the signed release asset from GitHub,
  verifies its SHA-256, and extracts it.

The release asset of the migrated versions of the compiler and of the package
manager is not published yet, so their entries name the branch and the commit
that carry them. The published releases stay in the index as the versions
before the migration.

### The branches the packages are installed from

The entry names the branch that carries the code the entry describes. The
packages of the platform-layer migration are therefore installed from their
migration branches:

| Package | Version | Branch |
|---------|---------|--------|
| mire | 2.1.5-beta | `feature/pal-handle-table` |
| kioto | 3.1.1 | `Kioto-V3.0.0` |
| sdl | 1.3.2 | `pr/1.3.1` |
| sqlite | 0.1.1 | `release/v0.1.0` (pinned to the commit that links the package) |
| wasm | 0.3.2 | `latest` of `mire-lang/wasm-lib` |
| ilogical | 0.1.1 | `fix/platform-layer-in-mire` |
| avenys | 4.4.49 | `migrate/pal-to-mire` |
| owl | 1.6.15 | `fix/owl-dependency-resolve-segfault` |

The other branches carry the code from before the migration: the standard
library without the namespace rule for its platform categories, the standard
library of Kioto with its declarations of the C platform layer, the SQLite
package with its bridge, the WASM package in its earlier snapshot. A package
installed from one of those does not build against the migrated compiler.

The version that a branch carries is the version the package declares. The
SDL package is installed from `pr/1.3.1`, which declares 1.3.2; `master`
still declares 1.3.1 and the registry pins that older tree by commit.

The commit of an entry names the tree the entry describes. The packages of
the migration reach their runtime bindings by their canonical path — the
spelling that always names the module it means — so the commits named here
are the ones that carry that fix.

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
private key was lost. The index is at serial 77 as of 2026-12-07. See [docs/KEY-ROTATION.md](docs/KEY-ROTATION.md) for the
current public key, its fingerprint and the re-signing procedure. Clients that
already trusted the retired key must re-add the registry once.

## Adding a package

1. Create a root-level repo with its own `owl.toml`
2. Add a `[[packages]]` entry to `reg/index.toml` (method `clone` or `release`)
3. For `method = "release"`: publish a tarball release on GitHub, set `asset` and `sha256`
4. Re-sign `reg/index.toml` and update `reg/registry.json` (`serial`, `packages`, `expires`) — see [docs/KEY-ROTATION.md](docs/KEY-ROTATION.md)
5. Open a PR to this repository

See [docs/CREATING-LIBRARIES.md](docs/CREATING-LIBRARIES.md) for the full guide.
