9th# LoaderVH

Thanks to FrodoTheChef for Testing and Insperation

**A playable Hyperion Loader for Borderlands: The Pre-Sequel.**

Created by **Ty-Gone** · Version **1.0.0** · Single-player

LoaderVH adds a fully playable Loader character with a Loader body, custom movement, voice, subtitles, skill trees, three action skills, augments and class mods. Jack's story dialogue is also replaced with Loader voice lines during the Doppelganger campaign, its side missions and *Claptastic Voyage*.

> LoaderVH does not contain game assets. On first launch, it builds the required files from your own copies of *Borderlands: The Pre-Sequel* and *Borderlands 3*.

## Features

- A playable Hyperion Loader on the character select screen
- Custom body, animations, armour, gear and first-person presentation
- Three selectable action skills: **Ragnarok**, **Full Metal Jacket** and **Ion Sentry**
- Custom skill trees, capstones, augments and class mods
- Loader voice lines and subtitles throughout the Jack campaign and DLC
- Oz kits are optional: the Loader does not need oxygen, suffocate or play the no-Oz-kit screen/audio effects
- Vacuum-only effects do not activate for the Loader
- Loader-specific save data and equipment handling
- Safe first-launch asset builder and command-based uninstall

## Requirements

- *Borderlands: The Pre-Sequel* on PC
- The [willow2-mod-manager Python SDK](https://github.com/bl-sdk/willow2-mod-manager)
- The [Command Extensions](https://bl-sdk.github.io/willow2-mod-db/mods/command-extensions) by apple1417
- The **Jack's Doppelganger** pack
- The **Claptastic Voyage** DLC
- A PC installation of *Borderlands 3* on Steam or Epic

The easiest way to meet the DLC requirements is with the Season Pass or *The Handsome Collection*.

## Installation

1. Download `LoaderVH.sdkmod` from the Releases page.
2. Put it in the game's `sdk_mods` folder:
   ```text
   BorderlandsPreSequel/sdk_mods/
   ```
3. Start the game. LoaderVH enables itself and builds the Loader's files from your installed games. This usually takes less than a minute.
4. Wait until the game displays:
   > **Loader's files are ready. Restart the game once.**
5. Quit and restart the game.
6. The Loader is now available on the character select screen.

LoaderVH appears in the Mods menu and can be enabled or disabled there.

## Finding Borderlands 3

LoaderVH searches for *Borderlands 3* automatically. If it cannot find the installation, open the console with `~` and run:

```text
Loader Game path <Borderlands 3 folder>
```

Example:

```text
Loader Game path D:\Games\Borderlands 3
```

The game will confirm the path. Restart it to run the asset builder again.

## Default keys

| Key | Action |
| --- | --- |
| `V` | Ragnarok Nova |
| `H` | Ragnarok Dash, while Ragnarok is active with the Afterburner augment |

You can change keybinds in the mod menu.

## Upgrading from an older Loader mod

Older LoaderBot, TPSOverhaul or early LoaderVH builds placed files in the game folder that this version does not own. LoaderVH intentionally refuses to overwrite them.

If you previously used an older Loader mod, remove its files before installing this version:

1. Quit the game.
2. Delete these old files if they exist in `WillowGame\CookedPCConsole\`:
   - `Hyperion_Startup_SF.upk`
   - `Hyperion_Loader_Streaming_SF.upk`
   - `CD_Loader_Skin_Default_SF.upk`
   - `UI_LD_LoaderPortraits_01_SF.upk`
   - `LoaderVH_Art_SF.upk`
   - `TPSOverhaul_LoaderArt_SF.upk`
   - `Hyperion_ClassModDonor01_SF.upk`
   - `Hyperion_ClassModDonor02_SF.upk`
   - `CharTextures_loadercm.tfc`
   - `CharTextures_loaderlg.tfc`
3. Delete these old files if present:
   - `WillowGame\CookedPCConsole\Audio\English(US)\LoaderVH_VO.bnk`
   - `WillowGame\CookedPCConsole\Audio\English(US)\LoaderBot_VO.bnk`
   - `WillowGame\Localization\INT\Ake_LoaderVH_VO.INT`
   - `WillowGame\Localization\INT\Ake_LoaderBot_VO.INT`
4. Delete the old `DLC\Loader` folder and any unpacked `sdk_mods\LoaderVH`, `sdk_mods\TPSOverhaul` or `sdk_mods\LoaderBot` folders.
5. In Steam, verify the game's files. Older versions changed `Quince_Startup_SF.upk`, which LoaderVH requires to be original.
6. Install `LoaderVH.sdkmod` and start the game.
7. Stay on the title screen while the builder runs. Do not load a Loader save until after the required restart.

The main-menu crash below can happen if an old Loader build is mixed with a Loader save:

```text
Cast of NULL to PlayerClassDefinition failed
```

Removing the old files and verifying the game fixes that problem.

## Console commands

| Command | Description |
| --- | --- |
| `Loader Game path <folder>` | Sets the *Borderlands 3* installation used by the asset builder. |
| `Loader remove` | Removes the game files created by LoaderVH. |

## Uninstallation

1. Load a character that is **not** the Loader.
2. Run `Loader remove` in the console.
3. Quit the game and launch it once more so locked files can be removed.
4. Delete `sdk_mods\LoaderVH.sdkmod`, the unpacked `sdk_mods\LoaderVH` folder if one exists, and `DLC\Loader`.

Loader saves may appear unloadable while LoaderVH is absent. They become loadable again after LoaderVH is reinstalled.

When Updating, Reinstalling or Uninstalling, either delete the save or change character before restarting, Loader being loaded in without the mod and its assets will crash your game.

To force a rebuild without uninstalling the mod, delete `DLC\Loader` and restart the game.

## How the generated files work

LoaderVH records every generated file and its checksum in `DLC\Loader\LoaderVH.json`. The `Loader remove` command only removes files owned by the mod; it never modifies the game's original files or configuration.

Generated files include custom startup packages, the Loader character package, skins, portraits, class-mod assets, textures, voice audio and subtitles.

## Multiplayer

LoaderVH is currently intended for **single-player only** and reports itself as incompatible with co-op.

## Disclaimer

This is an unofficial fan project and is not affiliated with Gearbox Software or 2K Games. *Borderlands: The Pre-Sequel* and *Borderlands 3* belong to their respective owners.

The mod does not distribute Gearbox game assets. Required model, animation, voice and texture data is generated locally from the user's own installed copies of the games.

## Credits

- **LoaderVH:** Ty-Gone
- **Python SDK / mod framework:** bl-sdk contributors
- **Command Extensions:** apple1417
- **Original game content:** Gearbox Software and 2K


For issues or support join my discord [![Discord](https://img.shields.io/badge/Discord-Join%20Server-5865F2?logo=discord&logoColor=white)](https://discord.gg/N3t8QEs7Zq)
