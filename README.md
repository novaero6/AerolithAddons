# Aerolith Addons

[.gg/aerolith](https://discord.gg/aerolith)

A Fabric client mod for **26.1.2, 26.2, and 26.3**: a module suite with a ClickGUI, HUD, ESP, and
PvP utilities. Mod id `aerolithaddons`, package root `gg.aerolith`.

The module registry, settings, config persistence, event bus, render batching,
and ClickGUI are built on a Fabric scaffold originally derived from
[Odin](https://github.com/odtheking/Odin) (see `THIRD_PARTY_NOTICES.md` for
attribution). Behavior runs against official Mojang mappings.

## Source layout

- `src/main/kotlin/gg/aerolith` — mod entry, module registry, settings, ClickGUI, features.
- `src/main/java/gg/aerolith/mixin` — Mojang-mapped behavior mixins and accessors.
- `src/main/resources` — Fabric metadata (`fabric.mod.json`, `aerolithaddons.mixins.json`) and assets under `assets/aerolithaddons`.

## Module categories

`Render`, `Hiders`, `Player`, `Camera`, `Cosmetic`, `PvP`, `QOL`, `Misc`.

- **Render** — `AerolithRender`, `AerolithXray`, `AerolithAnimations`, `AerolithHud`, `AerolithMobEsp`, `AerolithBlockSearch`
- **Hiders** — `AerolithHiders`
- **Player** — `AerolithNickHider`, `AerolithPlayerSize`
- **Camera** — `AerolithCamera`
- **Cosmetic** — `AerolithSkin`, `AerolithCape`, `AerolithConeHat`
- **PvP** — `AerolithAutoTotem`, `AerolithPlayerEsp`
- **Misc** — `AerolithDiscordPresence`, `AerolithLocalControl`, `AerolithCompatibility`

## Build

```bash
./gradlew :26.1.2:build :26.2:build :26.3:build
./gradlew :26.3:test       # run tests for one Minecraft target
./gradlew :26.3:runClient  # launch exactly one version-specific dev client
```

The built jar requires Fabric Loader, Fabric API, and Fabric Language Kotlin
(see `fabric.mod.json` for pinned versions).
Build outputs are under `versions/<minecraft>/build/libs/`; use the runtime JAR
matching your Minecraft version. Minecraft 26.1 is no longer built; its final public
build remains available in older GitHub releases.

## Licensing

Declared `BSD-3-Clause AND MIT`. See `LICENSE` and `THIRD_PARTY_NOTICES.md` for
upstream attribution (Odin scaffold and bundled libraries).
