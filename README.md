# ProjectE for NCLR

Port of [ProjectE](https://github.com/sinkillerj/ProjectE) to the Horizon mod API, built for the pinned 6-patch SDK (`69ab572` + patches 0001-0006).

- Mod id: `projecte`
- Version: `0.1.2`
- License: `MIT` — the upstream license file is included verbatim in this repository.
- Credits: Original ProjectE by sinkillerj and contributors; ported to Horizon.
- Project logo: upstream CurseForge project image, used as `icon.png`.
- Data-pack note: the 6-patch client does not reliably run `register_load_conditions` before its
  world resource load, so no shipped file carries `neoforge:conditions`. Both branches therefore
  ship and load: `gem_*` / `tome` (a plain Klein Star Omega) and `full_star_*` (an Omega holding
  51,200,000 stored EMC in the `projecte:stored_emc` component, as upstream spells it). Stored EMC
  on stars is not implemented by this port yet, so the `full_star_*` recipes load and appear but
  only match once a star carries that component; `gem_*` / `tome` are the reachable path.

Transmutation: EMC values, the philosopher's stone, condensers and collectors. A port of sinkillerj's ProjectE to the Horizon mod API.

## Build

Place this directory at `sdk-tree/mods/projecte/` in a Horizon SDK checkout, then:

```sh
cargo-horizon-mod build --wasm
```

The relative path dependency in `Cargo.toml` expects the SDK's `crates/horizon-mod-api`.
