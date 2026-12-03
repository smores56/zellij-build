# zellij-build

Prebuilt Zellij binaries from one pinned upstream commit, until that commit is
in a release. It exists for `zellij remote` and the session manager's remote
machines pane ([zellij-org/zellij#6035](https://github.com/zellij-org/zellij/pull/6035)),
which landed after v0.46.1 and ships with 0.47.0. It also carries the small
patch series this pin needs.

`zellij.sha` is the pin. `patches/` is applied to that tree before compiling,
and `patches.version` is the version of that series. Pushing `zellij.sha`,
`patches/`, `patches.version` or the workflow builds
`x86_64-unknown-linux-musl`, `x86_64-unknown-linux-gnu` and
`aarch64-apple-darwin`, verifies each binary answers `zellij --help` with
`remote`, and publishes `zellij-<triple>.tar.gz` plus `.sha256sum` under the tag
`zellij-<sha7>-p<n>`: `<sha7>` is the first seven characters of the pin, `<n>`
is `patches.version`. Asset names match upstream's, so a consumer swaps a URL
and nothing else.

Release rule: published assets are immutable, never re-uploaded. A changed pin
changes `<sha7>`; a changed patch series must bump `patches.version`. Both
produce a new tag, and the workflow refuses to publish to a tag that already
exists. The pre-patch `zellij-<sha7>` release stays exactly as published.
The pristine line is frozen from here on: this workflow now publishes only the
patched line. If a future pin needs an unpatched build, use an upstream release
or dispatch the workflow from a commit before this file gained the patch step.

## The patch

`patches/0001-switch-session-to-attached-clients.patch` touches
`zellij-server/src/route.rs` and `zellij-server/src/lib.rs`. A CLI client has no
client identity of its own, so the server resolves its actions to the
last client that pressed a key; with no such client it falls back to the
ephemeral CLI connection, which drops `ServerToClientMsg::SwitchSession`. The
patch fans a `SwitchSession` / `SwitchSessionAndCloseCurrent` from a CLI client
out to every attached client when no client has typed yet. Every other action
and every non-CLI client keeps the old behaviour, so a stock, unpatched client
still attaches and works normally.

## Consumers

- dotfiles — the `github:smores56/zellij-build` backend in `global/config.toml`,
  locked in `global/mise.lock`.
- homelab-platform — `ZELLIJ_BUILD_TAG` in `lib/pins.env`, fetched by the server
  and laptop Containerfiles.

Delete this repository once 0.47.0 is released and carries its own fix; the
pristine release disappears with it.
