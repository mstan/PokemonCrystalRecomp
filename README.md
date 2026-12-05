# Pokémon Crystal

<img src="assets/boxart/crystal.png" alt="Pokémon Crystal boxart" width="200">

Built on the shared **gbcllr** engine, with adaptive overworld presentation, native Game Boy Color graphics and the shared **GB/GBC recomp-ui**. The launcher provides boxart, input and audio settings; `Esc` opens settings and Mods during play. Adaptive **Fit to screen** is enabled for fresh profiles, while saved player choices are preserved. Battles and menus retain their original presentation.

Enhancements use gbcllr native mod packages, hooks and host services. The original cartridge is read-only and is never patched or rebuilt. This source repository starts directly on gbcllr; it has no earlier fork implementation or `legacy` branch.

## Screenshots

These screenshots and earlier delivered-preview notes refer to historical builds.

### Viewport sizes

#### Crystal

| Original | Landscape | Portrait |
| --- | --- | --- |
| ![Crystal — Original](docs/screenshots/crystal-normal.png) | ![Crystal — Landscape](docs/screenshots/crystal-landscape.png) | ![Crystal — Portrait](docs/screenshots/crystal-portrait.png) |

## Builds and current scope

Earlier preview builds and their validation notes are historical; the current source has been built and checked on Windows only. Comprehensive game-content, connected-play and sustained performance qualification remain ongoing. The source pin records the engine used by this consumer; broader qualification remains separate.

No release has been published from this repository yet. Preserve your profile when updating. ROMs, boot ROMs, generated cartridge code, compiled binaries and player saves are not included in this repository.

## Build from source

Requires the engine's documented CMake, Ninja, Python, compiler and SDL dependencies. Initialize the pinned engine with `git submodule update --init --recursive`, then use its shared title builder and packager:

```sh
python gbcllr/tools/package_game.py --manifest games.json \
  --rom "crystal=/path/to/owned/crystal.gbc" \
  --build-dir build --review --jobs 3 --output preview
```

This produces a quick HLE app for the original cartridge. Select it in the launcher and choose Play; the app remembers it. No boot ROM is required. Startup, Mods, controls, generation and packaging come from the engine; this repository contains the title data and artwork.

Fresh profiles use Widescreen with Fit to screen. Existing aspect, mod and control choices and native saves stay in their per-cartridge profile. Linked play uses the existing shared engine path; general connected-play qualification remains separate.

| Variant | Model | Original cartridge SHA256 |
| --- | --- | --- |
| `crystal` | CGB | `fdcc3c8c43813cf8731fc037d2a6d191bac75439c34b24ba1c27526e6acdc8a2` |

Native saves and settings use gbcllr’s per-cartridge user profile. Save states are specific to a build. Artwork attribution is in [assets/boxart/README.md](assets/boxart/README.md).
