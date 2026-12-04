# GuardianFX plugin registry

Signed plugin catalogue for [EchoCraft GuardianFX](https://github.com/SWS-Dewsigner/guardianfx).

A GuardianFX client reads `registry.json`, verifies `registry.json.sig` against the
release key baked into the core, then downloads a plugin and checks the bundle
digest in the signed entry before installing. Nothing here is installed
automatically and every permission is shown to the user first.

- Release key fingerprint: `SHA256:8d4786e091064a0a323a7f19d2bc5b2927012b6f428b7ec7065d3680fae16fb6`
- Public key: [`guardianfx/trust/guardianfx-release.pub.pem`](https://github.com/SWS-Dewsigner/guardianfx/blob/main/guardianfx/trust/guardianfx-release.pub.pem)
- Registry schema: 1 (`registry.json`)

## Use it

```bash
guardianfx registry refresh      # fetch and verify the signature
guardianfx registry catalog      # list plugins, versions and permissions
guardianfx registry install temp-audit --accept-permissions
guardianfx plugins list
```

Or open **Cloud → Remote plugin registry** in the GuardianFX UI and press Install.

## What is in the registry

| id | name | version | permissions |
| --- | --- | --- | --- |
| `finding-triage` | Finding Triage | 1.0.0 | none |
| `lan-patrol` | LAN Patrol Digest | 1.0.0 | none |
| `temp-audit` | Temp File Audit | 1.0.0 | `filesystem.read` |

`temp-audit` only measures the temp folder and reports the largest files. It
deletes nothing.

## Verification chain

1. `registry.json` is signed byte-for-byte with Ed25519 (`registry.json.sig`).
   The client refuses a registry whose signature does not verify.
2. Each entry names its exact `files` list and a `digest` over
   `path + sha256` of those files. The client re-computes the digest after
   download; a mismatch aborts the install and removes the staging folder.
3. The manifest is validated with the same rules as a local plugin, and it may
   not request a permission the signed registry did not advertise.
4. The installed folder keeps a `provenance.json` with the source repository,
   registry blob SHA, digest and key fingerprint.

## Publishing an update

From the core repository:

```bash
python tools/publish.py registry --plugins plugins --key /path/to/release.pem --out dist
```

Commit the regenerated `registry.json` and `registry.json.sig` together with the
plugin sources. The registry must be signed after the last edit: the signature
covers the exact bytes of `registry.json`.

The private key is never stored in this repository. Losing it means clients must
be shipped a new public key in a new core release.
