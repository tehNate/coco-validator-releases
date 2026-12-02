# Security

Report vulnerabilities through GitHub private vulnerability reporting.

- Release artifacts are checksum-pinned. Verify `SHA256SUMS` before use.
- Never commit seeds, keystores, `.env` files, SSH keys, API tokens, or
  personal information.
- Validator keys belong in a local keystore with mode 600, root ownership, and
  encrypted offline backups.
- Runtime upgrades need a written per-change approval, a second reviewer, a
  wasm hash, and a rollback build.
- Do not expose unsafe RPC on a validator.
