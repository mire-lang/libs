# Registry signing key

`reg/index.toml` is signed with an Ed25519 key and published together with
`reg/index.toml.sig`. `reg/registry.json` carries the matching public key, so
clients can verify the index without a separate key exchange.

## Current key

- Algorithm: Ed25519
- Public key, base64 SubjectPublicKeyInfo (`public-key` in `registry.json`):
  `MCowBQYDK2VwAyEABsAYY6MxBE8KLOIcEesufcufkCLJMiOyeLcayCq2QGk=`
- Public key, base64 raw 32-byte form (`public-key-raw` in `registry.json`):
  `BsAYY6MxBE8KLOIcEesufcufkCLJMiOyeLcayCq2QGk=`
- SHA-256 fingerprint of the DER public key:
  `12e6740a6f5a5bc8ecc976de78a53a7097d9373128bce7021598bd6b5f4c91fa`
- Introduced: 2026-11-12 (registry serial 64)

`owl reg sync` verifies `index.toml` in-process with Kioto's Ed25519 binding,
which takes the raw 32-byte key rather than a DER/PEM document. Both spellings
are published: `public-key` for tools that expect SubjectPublicKeyInfo, and
`public-key-raw` for the verifier.

### Private key location

The private key is **not** stored in this repository. It is kept next to the
working tree at:

```
<workspace>/mire-registry-signing-key.pem
```

Back it up somewhere safe. Losing it again requires another rotation.

## Rotation history

| Date | Serial | Public key fingerprint | Reason |
|------|--------|------------------------|--------|
| 2026-11-12 | 64 | `12e6740a…4c91fa` | Previous private key was lost; new key generated and the index re-signed. |
| before | ≤63 | `ab2dd8fe…1ab81d` | Original registry key. Retired. |

## Re-signing the index

After editing `reg/index.toml`, always re-sign it and bump `registry.json`:

```bash
KEY=../mire-registry-signing-key.pem

openssl pkeyutl -sign -inkey "$KEY" -rawin \
    -in reg/index.toml -out reg/index.toml.sig
openssl pkey -in "$KEY" -pubout -out /tmp/registry-pub.pem
openssl pkeyutl -verify -pubin -inkey /tmp/registry-pub.pem -rawin \
    -in reg/index.toml -sigfile reg/index.toml.sig

# Update serial, generated and expires in reg/registry.json as well.
```

`reg/registry.json` must be updated in the same commit: `serial` increases,
`generated` is the publish date, `expires` is 30 days later, and the version
lists must match the `[[packages]]` entries in `reg/index.toml`.

## Clients that trusted the old key

Trust is on first use. A client that already stored the retired key will reject
the new signature until the registry is added again:

```bash
owl reg remove mire
owl reg add https://github.com/mire-lang/libs
owl reg sync
```

Owl versions that do not verify signatures yet are unaffected, but they will
pick up the new key on the next `owl reg sync`.
