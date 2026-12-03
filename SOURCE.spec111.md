# Source provenance — spec 111 binary

- Live runtime: **CoCo Mainnet spec 111**
- Binary: `coco-node-spec111-linux-x86_64`
- Binary SHA-256: `56b1bd29fc37d39c9e85255ad72810e41c8410cc4121158ec48aeef78a364154`
- Runtime compact-compressed WASM SHA-256:
  `ca9fd206e2c6b849921df437ace19e84f13be641ecac399e2107f4e750c8b4e7`
- Runtime compact WASM SHA-256:
  `4565d91d7a5b05858e82a38c6cecb02279d299fcc3968c4a9ecd023327ed9f44`

## Source

- Public source: https://github.com/tehNate/coco-node/tree/main
- Public source commit at publication: `0880618`
- Build workspace: CoCo monorepo `coco-substrate`, commit `75c2263`
- Build: `cargo build --release`

The binary hash matches the live 204 validator binary, so it is the tested
artifact. The runtime, node, and pallet source files in the public tree match the
private build tree for logic (103/103 files before comment-only sanitization of
`node/src/chain_spec.rs`), including the GRANDPA authority-set hardfork support
in `node/src/service.rs`. The public tree is the source of record for this
binary; comment-only changes do not alter behavior.

## Chain spec

- The genesis runtime is spec 104; live head is spec 111 after on-chain runtime upgrades.
- `mainnet-spec.json` is generated from the live raw genesis with only the
  `bootNodes` field replaced by the two public bootnodes.
- Genesis hash:
  `0xb5fa1bef946096bd2cf814d3a284702583b248f4db8d8d1e13dc027239dd0e2f`
- Changing `bootNodes` does not change the genesis hash.
