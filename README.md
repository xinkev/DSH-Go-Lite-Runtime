# DSH Go Lite runtime

The engine runtime the DSH Go Lite phone app runs inside PRoot: Ubuntu, Node.js and a patched
DeepSeek Harness, packed as layers the app downloads and installs. This repository is its
home — the build recipe, the engine patches, the optional layers and the publisher. The app
repository includes it as the `runtime/` submodule; the APK ships none of it.

This is not the app: no Flutter code, no UI, no APK. It only produces the runtime the app
installs.

## Source layout

| Path | What it is |
| --- | --- |
| `build-runtime.sh` | Build entry: Ubuntu base + Node.js + patched DSH, per ABI, on an x86_64 Linux host |
| `lib/` | Build recipe (`rtbuild.py`, `android_recipe.py`, input locks and hashes) |
| `patches/` | Engine patches and `pins.json` (each DSH version is pinned to a vetted patch set) |
| `bridge/dsh-go-bridge/` | App <-> engine HTTP bridge installed into the DSH tree |
| `direct/`, `boot/`, `media/`, `provider-discovery/`, `session-deletion/`, `tawcroot/` | Launch overlays and engine-side helpers |
| `ohos/` | HarmonyOS on-device engine: Node host, virtual processes, lifecycle, composition |
| `ios/` | iOS guest, host and image pieces (separate from the Android runtime) |
| `tests/` | Node and Python tests for the bridge, the patches and the build inputs |
| `tools/` | Benchmarks and fixtures used while tuning the runtime |
| `locks/` | Locked npm input trees per DSH version |
| `release/` | Publisher: release manifest, notes and upload |
| `out/` | Build output (not tracked); `out/<abi>/assets/runtime/` is what gets released |

## Building

```bash
RUNTIME_LAYERS=1 ./build-runtime.sh arm64-v8a   # about 10 minutes in an x86_64 Linux container
# -> out/arm64-v8a/assets/runtime/{manifest.json,base-*.tar.xz,engine-*.tar.xz,office-*.tar.xz}
```

`RUNTIME_PRUNE` drops optional npm modules the app does not use (default: `sherpa`, the
voice models). Office is split into its own optional layer. The build verifies every input
against the locks in `lib/` and `patches/pins.json`, and refuses an unvetted DSH version.

Check a host tree without a device:

```bash
./test-host.sh                     # end to end inside the staged tree
node --test tests/*.test.mjs       # bridge and patch tests
```

## Publishing

```bash
release/publish-release.sh --dry-run out/arm64-v8a/assets/runtime
release/publish-release.sh out/arm64-v8a/assets/runtime --latest
```

The publisher rewrites the build manifest into the release shape, verifies every file's
sha256 and byte size, writes `SHA256SUMS` and the release notes, and creates the tag with
`gh`. It stores no credentials and never commits or pushes.

## Releases

Only release assets and the scripts that publish them. Every release is a git tag whose name
is the runtime version, with these files attached:

| File | Required | Content |
| --- | --- | --- |
| `manifest.json` | yes | Release-shaped manifest the app fetches (see below) |
| `base-arm64-v8a.tar.xz` | yes | Ubuntu Base + Node.js + bundled Python + proot support files |
| `engine-arm64-v8a.tar.xz` | yes | DSH npm tree (without office), patches, dsh-go bridge, pnpm, launch overlay |
| `office-arm64-v8a.tar.xz` | no | `@deepseek-ai/libreoffice-kit-wasm` incl. `assets/soffice.wasm` + `soffice.data` |
| `SHA256SUMS` | yes | sha256 of every other attached file |

`manifest.json` here is **not** the build manifest in the dsh-Go checkout; it is rewritten by
`release-manifest.py` into the contract below.

Base and engine are two files but **one install unit**: two files make the download resumable
and let an engine-only update reuse an already installed base. The app installs both
all-or-nothing. Office is an optional third file, installed on top of that unit only when the
user asks for office support.

## Versioning

The runtime version is produced by `runtime/build-runtime.sh`:

```
r<major>-dsh<dsh>-node<node>-ubuntu<ubuntu>-<12-hex inputs sha>
r15-dsh0.2.2-rc.1-node24.22.1-ubuntu24.04.5-1a2b3c4d5e6f
```

- The tag is exactly `runtimeVersion`. Never reuse or republish a tag: the app caches by tag
  and verifies by sha256.
- `rNN` is the runtime major. Bump it only for a layout or contract change the app must branch
  on (archive layout, launch template, install paths). R15 is the current major.
- The inputs hash changes when any pinned input, the build recipe, the patch set, or
  `RUNTIME_PRUNE` changes, so a normal rebuild yields a new version.
- Publish in version order. `--latest` marks the release as the first-run default; do not use
  it for an out-of-order backfill.

## Release manifest

`release-manifest.py` writes this shape. Field names are the app contract.

```json
{
  "schema": 2,
  "runtimeVersion": "r15-dsh0.2.2-rc.1-node24.22.1-ubuntu24.04.5-1a2b3c4d5e6f",
  "tag": "r15-dsh0.2.2-rc.1-node24.22.1-ubuntu24.04.5-1a2b3c4d5e6f",
  "abi": "arm64-v8a",
  "installUnit": {
    "name": "dsh-runtime-arm64-v8a",
    "atomic": true,
    "requiredLayers": ["base", "engine"],
    "reuseInstalledBase": true,
    "totalBytes": 120000000
  },
  "totalBytes": 120000000,
  "layers": {
    "base": {"file": "base-arm64-v8a.tar.xz", "sha256": "…", "bytes": 50000000,
             "tarSha256": "…", "uncompressedBytes": 90000000, "role": "required"},
    "engine": {"file": "engine-arm64-v8a.tar.xz", "sha256": "…", "bytes": 70000000,
               "tarSha256": "…", "uncompressedBytes": 200000000, "role": "required"},
    "office": {"file": "office-arm64-v8a.tar.xz", "sha256": "…", "bytes": 45000000,
               "tarSha256": "…", "uncompressedBytes": 145000000, "role": "optional",
               "available": true, "installsInto": "/opt/dsh",
               "requires": ["base", "engine"],
               "paths": ["/opt/dsh/node_modules/@deepseek-ai/libreoffice-kit-wasm"]},
    "python": {"file": null, "sha256": null, "bytes": 0, "tarSha256": null,
               "uncompressedBytes": 0, "role": "optional", "available": false,
               "note": "not shipped yet"}
  },
  "baseCompatibility": {"schema": 1, "osRelease": {"…": "…"}, "python3Sha256": "…"},
  "upgrade": {"schema": 1, "baseId": "…", "paths": ["opt/dsh", "opt/node", "…"]},
  "components": {"dshVersion": "…", "nodeVersion": "…", "pnpmVersion": "…",
                 "ubuntuVersion": "…", "prootVersion": "…"},
  "prunedModules": [{"name": "sherpa", "packages": ["node_modules/sherpa-onnx-linux-arm64"], "bytes": 1}],
  "compatibility": {"minAppSchema": 2, "runtimeMajor": "r15", "note": "…"},
  "files": ["manifest.json", "base-arm64-v8a.tar.xz", "engine-arm64-v8a.tar.xz",
            "office-arm64-v8a.tar.xz", "SHA256SUMS"]
}
```

Rules:

- `totalBytes` is the size of required layers only; show one install action from it.
- `role: "required"` layers must all be fetched and verified before anything is installed.
  Today that is base + engine.
- Office is `role: "optional"`: fetch and install it only when the user enables office. It
  needs base + engine installed first, installs into the same DSH prefix, and replaces only
  the paths listed in `paths`. The engine archive does not contain the office package.
- An optional layer with `available: false` has no file; ignore it. `python` is only a
  placeholder today.
- `prunedModules` says which optional engine modules the build removed (`sherpa`; speech is
  not part of the product). Office is not pruned, it is split into its own layer.

## Compatibility rule

The app pins two constants:

- a minimum manifest schema (`2` today) — reject releases whose `schema` is lower;
- a runtime major (`r15` today) — reject releases with a different
  `compatibility.runtimeMajor`.

An app that accepts an older runtime major must implement that major's install layout
explicitly; do not guess from field presence.

Base reuse is keyed by `upgrade.baseId` / `baseCompatibility`: when an installed base has the
same `baseId`, an engine-only update may download and apply just the engine layer. Any other
change, or any doubt, reinstalls both required layers atomically.

## Expected app flow

1. Resolve the release (latest, or a pinned `runtimeVersion`), download `manifest.json`.
2. Check `schema` and `compatibility.runtimeMajor`; refuse with a stable error code otherwise.
3. If no runtime is installed: download `installUnit.requiredLayers` into a staging directory,
   verify each sha256 and byte size, then extract base then engine into the final rootfs.
   All-or-nothing; leave the previous runtime untouched on failure.
4. If a runtime is installed and `upgrade.baseId` matches: download only the engine layer,
   verify it, then apply it over the existing base.
5. Show one progress item for the install unit (`totalBytes`), plus per-layer progress.
6. If the user enables office, fetch `layers.office` only after base + engine are installed,
   verify it, and extract it over the DSH prefix. A failed office install must leave the
   runtime usable.
7. Keep user state outside `upgrade.paths`; those are the only paths an engine update replaces.

## Open contract points (not decided by this repo)

- Exact GitHub API vs. fixed `releases/latest/download/manifest.json` URL, and rate-limit
  fallback.
- Staging/install directory names on device and the rename strategy that makes the install
  atomic.
- Free-space check: `bytes` is compressed, `uncompressedBytes` is what the rootfs needs.
- Uninstalling or re-downloading an optional layer, and whether office can update without a
  runtime update.
- Error codes for schema/major mismatch, checksum mismatch, truncated download, and
  out-of-space.
- Provenance beyond `SHA256SUMS`: the sums come from the same release and are not signed.

## Licence

AGPL-3.0, the same as the DSH Go Lite app; see [LICENSE](LICENSE). DeepSeek Harness keeps its
own licence; this repository carries only the build recipe, the patches and the published
runtime files.
