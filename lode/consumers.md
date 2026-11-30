# For downstream package pullers

What an apt repository (or any automated puller) can rely on. Changing any of this is a breaking change
for them: say so in the CHANGELOG.

- Package `claude-usage-exporter`, `Architecture: all`, native version (no `-N` revision), Section `net`.
  Depends only on portable names (`python3`), so one .deb serves every Debian/Ubuntu release.
- Tag `vX.Y.Z` = package version `X.Y.Z`. Find the newest with
  `gh api repos/jfryman/claude-usage-exporter/releases/latest --jq .tag_name`. Releases stay drafts until
  `SHA256SUMS` is signed and `releases/latest` never returns drafts, so take only what it returns.
- Assets (stable names) under `https://github.com/jfryman/claude-usage-exporter/releases/download/v<ver>/`:
  `claude-usage-exporter_<ver>_all.deb`, `SHA256SUMS`, `SHA256SUMS.asc`.
- `SHA256SUMS.asc` is a detached ASCII-armored signature by `79C5A31806F1AAE42107BD44187A16A92C5675DF`
  (ed25519; public key at `https://github.com/pipthefox.gpg`). Check:
  `gpg --verify SHA256SUMS.asc SHA256SUMS && sha256sum --ignore-missing -c SHA256SUMS`, and that the
  fingerprint matches.
- Optional: `gh attestation verify claude-usage-exporter_<ver>_all.deb --repo jfryman/claude-usage-exporter`
  (build provenance from `release.yml` at the tag).
