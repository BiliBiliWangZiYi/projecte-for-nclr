# ProjectE for NCLR

Port of [ProjectE](https://github.com/sinkillerj/ProjectE) to the Horizon mod API, built for the pinned 6-patch SDK (`69ab572` + patches 0001-0006).

- Mod id: `projecte`
- Version: `0.1.0`
- License: `MIT` — the upstream license file is included verbatim in this repository.
- Credits: Original ProjectE by sinkillerj and contributors; ported to Horizon.
- Project logo: upstream CurseForge project image, used as `icon.png`.
- Data-pack note: the 6-patch client does not reliably run `register_load_conditions` before its
  world resource load, so the six `full_star_*` recipes (which require the unimplemented
  stored-EMC Klein star) are omitted and the `neoforge:conditions` blocks are removed from the
  normal gem/tome recipes. Those recipes load unconditionally instead of being left out.

Transmutation: EMC values, the philosopher's stone, condensers and collectors. A port of sinkillerj's ProjectE to the Horizon mod API.

## Build

Place this directory at `sdk-tree/mods/projecte/` in a Horizon SDK checkout, then:

```sh
cargo-horizon-mod build --wasm
```

The relative path dependency in `Cargo.toml` expects the SDK's `crates/horizon-mod-api`.
