# Pokémon Crystal Recompiled

> [!WARNING]
> **Early preview — playtesters wanted**
>
> This game boots and appears to run well, but hasn’t been fully tested from start to finish.
>
> Build from source or [join RAID](https://discord.gg/Ad9BwSzctP) to request a playtest build.

Start a journey through Johto in Pokémon Crystal. Widen the window to see farther along a route or turn it upright to see more of the path ahead.

| Crystal at cartridge proportions | New Bark Town in landscape | New Bark Town in portrait |
|:---:|:---:|:---:|
| ![Crystal at cartridge proportions](docs/screenshots/crystal-normal.png) | ![New Bark Town in landscape](docs/screenshots/crystal-landscape.png) | ![New Bark Town in portrait](docs/screenshots/crystal-portrait.png) |

## Features

| Available | Feature | What it adds |
|:---:|---|---|
| ☑ | **Adaptive overworld** | Fit to screen expands the visible map in landscape and portrait windows. |
| ☑ | **Original battles** | Battles and menus keep their original framing. |
| ☑ | **Cartridge profiles** | Keep your progress, controls and display choices with each game. |

## Getting started

Build from source with your own game image. Use Git, Python 3.11 or later, CMake 3.24+, Ninja, MinGW-w64 GCC, SDL2 and OpenGL development files on Windows. Keep the recursive checkout clean and on the default branch. Put your cartridge files outside the checkout.

Clone with submodules, then replace the example paths with your own.

```sh
git clone --recurse-submodules https://github.com/mstan/PokemonCrystalRecomp.git
cd PokemonCrystalRecomp
python gbcllr/tools/title.py --manifest games.json --rom "crystal=../crystal.gbc" --build-dir ../build-crystal --quality optimized --jobs 8
```

Open **gbcllr-run.exe** in the build folder, select your cartridge and choose **Play**. No boot ROM is required.

### Which ROM?

Use Pokémon Crystal, English version 1.1. Compare your file with the SHA-256 in [games.json](games.json) or the table in Build details and references.

## Controls

Move with the arrow keys. **Z / X** act as A / B and **Enter / Right Shift** as Start / Select. **Esc** opens settings and Mods. Hold **Tab** for double speed. You can rebind controls in the launcher.

## Reporting problems

[Open an issue](https://github.com/mstan/PokemonCrystalRecomp/issues) with the commit you built, operating system, active mods and steps to reproduce the problem. Include where you were in the game, what you expected and what happened. Please leave game images and firmware out of attachments.

<details>
<summary>Build details and references</summary>

| Cartridge | SHA-256 |
|---|---|
| Pokémon Crystal | `fdcc3c8c43813cf8731fc037d2a6d191bac75439c34b24ba1c27526e6acdc8a2` |

Keep native saves in your cartridge profile. Save states are specific to the build that made them.

See the [cover art credits](assets/boxart/README.md).

</details>

## License

The [gbcllr engine](https://github.com/mstan/gbcllr) has its own license. Third-party components retain their own licenses. Game images and game data belong to their respective rights holders and are excluded from the source distribution.

---

<p align="center">
  <sub><b>R.A.I.D. — Retro AI Development</b> · a Discord for AI-assisted retro reverse-engineering, decomp &amp; recomp</sub>
</p>

<p align="center">
  <a href="https://discord.gg/Ad9BwSzctP"><img src=".github/raid-discord.png" alt="Join the Retro AI Development (R.A.I.D.) Discord" width="200"></a>
</p>
