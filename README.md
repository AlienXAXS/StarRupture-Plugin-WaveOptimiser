# WaveOptimiser -- StarRupture Plugin

A [StarRupture](https://store.steampowered.com/app/1631270/StarRupture/) mod loader plugin.

**Target:** Game client and server

---

## What It Does

On large saves, StarRupture triggers heat waves that add tens of thousands of entities to the temperature system in a single synchronous call. This causes multi-second freezes (or an outright hang) while the game processes every entity before returning control to the player.

WaveOptimiser hooks `UCrMassEnviroWaveSubsystem::AddEntitiesToWave` and `RemoveEntitiesFromWave`, captures the incoming entity handles into an internal queue, and returns immediately. It then drains the queue in small configurable batches each tick, spreading the work across many frames so the game stays responsive.

For each entity added to a wave, the plugin directly injects heat into the entity's `FCrMassTemperatureFragment` and re-adds `FCrMassTemperatureUpdatingTag` via the Mass command buffer, so the temperature processor picks it up correctly on the next tick without relying on the original wave entry path.

---

## Configuration

Settings live in `Plugins\config\WaveOptimiser.ini`, created on first launch.

Turning WaveOptimiser off in its settings while wave work is still waiting finishes all of it at once (a short pause is possible), then wave calls go straight to the game.

---

## When a game update moved something

A game build the loader has no version object map rows for yet turns off the plugin's feature that needs them. The rest of the plugin keeps working:

- **Rupture heat batching** off: new wave calls go straight to the game and run as in the unmodified game.
- **Heat tools** off (Reset All Heat, heat under the cursor): the buttons are greyed out and sampling does not run.

---

## Installation

You can install and update WaveOptimiser from the mod loader's Browse list. To install by hand instead:

1. Download the latest release from the [Releases page](../../releases/latest):
   - **Client:** `WaveOptimiser_Plugin-Client-*.zip`
   - **Server:** `WaveOptimiser_Plugin-Server-*.zip`

2. Extract into your game's `Binaries\Win64\` folder. The ZIP contains a `Plugins\` folder -- it will sit alongside your existing `dwmapi.dll`.

3. After the first launch, edit `Plugins\config\WaveOptimiser.ini` and confirm `Enabled=true`.

> **Requires [StarRupture-ModLoader](https://github.com/StarRupture-ModLoader/StarRupture-ModLoader) v1.23.0 or later** to be installed first.

---

## Troubleshooting

Found a bug? [Report it on GitHub](https://github.com/StarRupture-ModLoader/StarRupture-Plugin-WaveOptimiser/issues) and attach your `ModLoader.log` (in `<game>\StarRupture\Binaries\Win64\ModLoader\Logs\`).

| Problem | Solution |
|---|---|
| Plugin not loading | Check `modloader.log` in `Binaries\Win64\` for errors. |
| Game updated, plugin broken | The plugin reads its game addresses from the loader's version object map. Update the loader, or wait for a plugin update if the map has no rows for the new build. |

---

## Building from Source

Requires Visual Studio 2022 and the [StarRupture-Plugin-SDK](https://github.com/StarRupture-ModLoader/StarRupture-Plugin-SDK).

Clone the repo, open the `.sln` file, and build one of the following configurations:

| Configuration | Output |
|---|---|
| `Client Release\|x64` | Client DLL |
| `Server Release\|x64` | Server DLL |

The output DLL will be placed in `build\<config>\Plugins\`.

---

## Disclaimer

Use at your own risk. The authors are not responsible for any damage caused by using this software.

## Credits

Original mod by [@AlienXAXS](https://github.com/AlienXAXS).

Maintained by [@msantoro12](https://github.com/msantoro12).
