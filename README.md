# Ambra TIDAL

TIDAL for [Ambra Server](https://github.com/tetrumdev/ambra-server), as a provider plugin. Built on [tidlers](https://crates.io/crates/tidlers).

## Install

On the server's computer, or from Settings in the AMBRA app:

```sh
ambra providers install tidal
ambra login tidal
```

You need your own TIDAL subscription. AMBRA isn't affiliated with TIDAL.

## Develop

```sh
cargo test
cargo build --release
```

The server runs an unpacked plugin from any folder that holds `plugin.json`, the icon and the executable: `AMBRA_PLUGIN_PATH=/that/folder ambra serve`. The protocol is the `ambra-provider-api` crate in ambra-server, pinned by commit in `Cargo.toml`; the workflow in `.github` is pinned to the same one. The workspace script in [ambra](https://github.com/tetrumdev/ambra#development) sets all five repositories up together.

A `v` tag matching `plugin.json` and `Cargo.toml` builds, signs and publishes a release. Servers accept only releases signed with this repository's key.

## History and license

Extracted from [tetrumdev/ambra](https://github.com/tetrumdev/ambra) with its history: commits keep their authors, dates and messages. Tags named `ambra-v…` mark what shipped inside those AMBRA releases. GPL-3.0; see [LICENSE](LICENSE).
