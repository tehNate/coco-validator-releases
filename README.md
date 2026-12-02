# coco-validator-releases

CoCo validator binaries, chain spec, and checksums.

## Spec 111 (live mainnet)

- Release: `spec111-20261202`
- Binary: `coco-node-spec111-linux-x86_64`
- Chain spec: `mainnet-spec.json` (mainnet genesis; syncs on-chain to spec 111, public bootnodes)
- Binary SHA-256: `56b1bd29fc37d39c9e85255ad72810e41c8410cc4121158ec48aeef78a364154`
- Chain spec SHA-256: `d8e2644e5e693ff6e3dbbcfc1c3d47fab3e9b2710e3b71f6d11d9b227ec4a2e5`
- Runtime: **spec 111**
- Source: [`tehNate/coco-node` `main`](https://github.com/tehNate/coco-node/tree/main)
  (runtime/chain-spec source; node service hotfix provenance is in `SOURCE.md`)
- License: **AGPL-3.0** (`LICENSE`)

The binary hash matches the live 204 validator binary
`/usr/local/bin/coco-node-hardfork`.

Verify before installing:

```bash
sha256sum -c SHA256SUMS
```

Then use the deployment toolkit:
[`tehNate/coco-validator`](https://github.com/tehNate/coco-validator).
The installer refuses an unverified binary.

## Historical spec 110

The previous `spec110-20261130` release is retained for rollback/history only.
It is **not** the live runtime.
