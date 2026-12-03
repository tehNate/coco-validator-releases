# coco-validator-releases

CoCo validator binaries, runtime WASM, chain spec, and checksums.

## Latest: spec 112 (host bridge)

- Release: `spec112-20261203`
- Binary: `coco-node-spec112-linux-x86_64`
- Runtime WASM: `spec112.compact.compressed.wasm`
- Rollback WASM: `spec111-rollback.wasm`
- Chain spec: `mainnet-spec.json` (pinned mainnet genesis; syncs on-chain to spec 111/112)
- Binary SHA-256: `e03a9edc7dc19b58c06f9795840f65dc3fb2321bda88c5343d210a2974b5a3c0`
- Runtime WASM SHA-256: `3db312dd7aa6427db520468a07ac6feb250fcd70c68df63a7964276202db5966`
- Rollback WASM SHA-256: `ca9fd206e2c6b849921df437ace19e84f13be641ecac399e2107f4e750c8b4e7`
- Chain spec SHA-256: `d8e2644e5e693ff6e3dbbcfc1c3d47fab3e9b2710e3b71f6d11d9b227ec4a2e5`
- Runtime: **spec 112** (release candidate; **mainnet remains spec 111** until the approved `setCode`)
- Source: [`tehNate/coco-node` `spec112`](https://github.com/tehNate/coco-node/tree/spec112)
- License: **AGPL-3.0** (`LICENSE`)

Download the release assets into one directory, then verify:

```bash
sha256sum -c SHA256SUMS
```

The published WASM is the artifact that passed the spec 111 → 112 → 111 → 112
rehearsal. Substrate WASM embeds source paths; do not substitute a locally
rebuilt WASM without re-running the full rehearsal.

Install with the one-command installer:

```bash
curl -fsSL https://raw.githubusercontent.com/tehNate/coco-validator/main/install-coco-validator.sh \
  -o /tmp/install-coco-validator.sh
sudo bash /tmp/install-coco-validator.sh --tag spec112-20261203 --profile full
```

See [`SOURCE.md`](SOURCE.md) for provenance and [`tehNate/coco-validator`](https://github.com/tehNate/coco-validator)
for the deployment toolkit. The installer refuses an unverified binary and
never creates keys.

## Previous: spec 111 (live mainnet)

- Release: `spec111-20261202`
- Binary: `coco-node-spec111-linux-x86_64`
- Chain spec: `mainnet-spec.json`
- Binary SHA-256: `56b1bd29fc37d39c9e85255ad72810e41c8410cc4121158ec48aeef78a364154`
- Runtime: **spec 111**
- Source: [`tehNate/coco-node` `main`](https://github.com/tehNate/coco-node/tree/main)
- License: **AGPL-3.0** (`LICENSE`)

The spec 111 binary remains the live mainnet release until the spec 112
upgrade is approved and executed. Its provenance is in
[`SOURCE.spec111.md`](SOURCE.spec111.md).

## Historical spec 110

The previous `spec110-20261130` release is retained for rollback/history only.
It is **not** the live runtime.
