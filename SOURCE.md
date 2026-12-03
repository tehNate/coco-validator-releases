# CoCo validator spec 112 (host bridge)

This release contains the **tested** spec 112 node binary and runtime WASM for
the user-hosted bridge release. It is **not** a mainnet upgrade approval.
Mainnet remains **spec 111** until the written approval, maintenance window,
and approved `setCode` are completed. The public runtime notes are in
[`tehNate/coco-node/docs/SPEC112.md`](https://github.com/tehNate/coco-node/blob/spec112/docs/SPEC112.md).

## Provenance

- Source: `tehNate/coco-node` branch `spec112` (commit `3082a9c` for the
  runtime/bridge source; docs and release scripts may be newer).
- Toolchain: Rust **1.88.0**, target `wasm32-unknown-unknown`.
- Rehearsal: spec 111 → 112 → 111 → 112 on the dev chain passed before this
  artifact was published.
- Bridge pallet tests: 16/16 passed in the public tree.

## Artifacts

| File | SHA-256 |
|---|---|
| `coco-node-spec112-linux-x86_64` | `e03a9edc7dc19b58c06f9795840f65dc3fb2321bda88c5343d210a2974b5a3c0` |
| `spec112.compact.compressed.wasm` | `3db312dd7aa6427db520468a07ac6feb250fcd70c68df63a7964276202db5966` |
| `spec111-rollback.wasm` | `ca9fd206e2c6b849921df437ace19e84f13be641ecac399e2107f4e750c8b4e7` |
| `mainnet-spec.json` | `d8e2644e5e693ff6e3dbbcfc1c3d47fab3e9b2710e3b71f6d11d9b227ec4a2e5` |

`SHA256SUMS` covers all four files. Verify before installing:

```bash
sha256sum -c SHA256SUMS
```

**Do not substitute a locally rebuilt WASM.** Substrate WASM embeds source
paths; a rebuild from a different checkout path or toolchain produces a
different hash. If you rebuild, re-run the full spec 111 → 112 → 111 → 112
rehearsal before using it.

## Install

Use the one-command installer from `tehNate/coco-validator`:

```bash
curl -fsSL https://raw.githubusercontent.com/tehNate/coco-validator/main/install-coco-validator.sh \
  -o /tmp/install-coco-validator.sh
sudo bash /tmp/install-coco-validator.sh --tag spec112-20261203 --profile full
```

The installer verifies the binary hash, installs the pinned chain spec and
systemd unit, and refuses to start a validator without Aura/GRANDPA keys. It
does not create or print keys.

## Current live chain

The spec 112 node binary can sync the live spec 111 chain. The on-chain WASM
remains authoritative until the upgrade. After the approved `setCode`, verify:

```bash
curl -fsS -H 'content-type: application/json' \
  -d '{"id":1,"jsonrpc":"2.0","method":"state_getRuntimeVersion","params":[]}' \
  http://127.0.0.1:9944
```

Expect `specVersion: 112`. To roll back, submit `setCode` with
`spec111-rollback.wasm` and restore the previous node binary if needed.

## License

AGPL-3.0 for the node/runtime; GPL-3.0 for the deployment toolkit.
