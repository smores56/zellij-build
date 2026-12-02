# zellij-build

Prebuilt Zellij binaries from one pinned upstream commit, until that commit is
in a release. It exists for `zellij remote` and the session manager's remote
machines pane ([zellij-org/zellij#6035](https://github.com/zellij-org/zellij/pull/6035)),
which landed after v0.46.1 and ships with 0.47.0.

`zellij.sha` is the pin. Pushing it builds `x86_64-unknown-linux-musl`,
`x86_64-unknown-linux-gnu` and `aarch64-apple-darwin`, verifies each binary
answers `zellij --help` with `remote`, and publishes
`zellij-<triple>.tar.gz` plus `.sha256sum` under the tag `zellij-<sha7>`.
Asset names match upstream's, so a consumer swaps a URL and nothing else.

Consumers:

- dotfiles — `github:smores56/zellij-build` in `global/config.toml`, locked in
  `global/mise.lock`.
- homelab-platform — `ZELLIJ_BUILD_TAG` in `lib/pins.env`, fetched by the
  server and laptop Containerfiles.

Bump: write the new commit to `zellij.sha`, push, wait for the release, then
move both consumers in the same window — a 0.47 client does not attach to a
0.46 server.

Delete this repository once 0.47.0 is released; nothing here is a patch.
