# Pokémon Crystal

<img src="assets/boxart/crystal.png" alt="Pokémon Crystal boxart" width="200">

Initial **Windows and Linux preview builds powered by gbcllr**, with adaptive overworld presentation, native Game Boy Color graphics and the shared **GB/GBC recomp-ui**. The launcher provides boxart, input and audio settings; `Esc` opens settings and Mods during play. Adaptive **Fit to screen** is enabled for fresh profiles, while saved player choices are preserved. Battles and menus retain their original presentation.

Enhancements use gbcllr native mod packages, hooks and host services. The original cartridge is read-only and is never patched or rebuilt. This source repository starts directly on gbcllr; it has no earlier fork implementation or `legacy` branch.

## Screenshots

### Viewport sizes

#### Crystal

| Original | Landscape | Portrait |
| --- | --- | --- |
| ![Crystal — Original](docs/screenshots/crystal-normal.png) | ![Crystal — Landscape](docs/screenshots/crystal-landscape.png) | ![Crystal — Portrait](docs/screenshots/crystal-portrait.png) |

## Builds and current scope

Initial preview validation is complete for the delivered Windows/Linux builds. Comprehensive game-content, connected-play and sustained performance qualification remain ongoing. See the pinned engine’s `STATUS.md` for the accepted scope and limitations.

Use the current game archive from the project’s release channel when available. Preserve your profile when updating. ROMs, boot ROMs, generated cartridge code, compiled binaries and player saves are not included in this repository.

## Build from source

Requires CMake 3.24+, Ninja, Python 3.11+, GCC or Clang with GNU C extensions, SDL2 and OpenGL. Windows uses MinGW-w64 GCC/Clang; MSVC C is unsupported.

1. Obtain the separate gbcllr source checkout at `engine_revision` in [`games.json`](games.json), then initialize its pinned submodules with `git submodule update --init --recursive`. Supply its location as `GBCLLR_ROOT`; the engine is not vendored here.
2. Supply an original cartridge matching the SHA256 below. Select a matching CGB boot ROM in the graphical launcher, or pass `-DGBCLLR_BOOT_ROM=/path/to/cgb_boot.bin` when configuring.
3. Build into a separate directory for each variant, then open the generated `Play.cmd` (Windows) or `Play.sh` (Linux) beside `gbcllr-run`. These launch the shared graphical UI.

```sh
cmake -S . -B build-crystal -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGBCLLR_ROOT="/path/to/gbcllr" \
  -DGAME=crystal -DGBCLLR_ROM="/path/to/owned/game.gbc"
cmake --build build-crystal --parallel 1
ctest --test-dir build-crystal --output-on-failure --no-tests=error
```

The source defaults include the engine’s experimental linked-play UI. Additional compatible cartridge compilation uses `GBCLLR_ADDITIONAL_ROMS`; see the engine README for exact catalogue and peer-compatibility requirements. This does not imply general link-play qualification.

| Variant | Model | Original cartridge SHA256 |
| --- | --- | --- |
| `crystal` | CGB | `fdcc3c8c43813cf8731fc037d2a6d191bac75439c34b24ba1c27526e6acdc8a2` |

Native saves and settings use gbcllr’s per-cartridge user profile. Save states are specific to a build. Artwork attribution is in [assets/boxart/README.md](assets/boxart/README.md).
