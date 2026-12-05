# NASCAR 26 Garage

Garage is a Windows tool for finding, organizing, and installing offline NASCAR 26 mods. The ZIP includes the original Mod Manager 1.0.24 by Goldensloth1 for tracks, career swaps, and online/offline mode.

## Get started

1. Download the [latest beta ZIP](https://github.com/GalaxyFSRP1/N26-ModManagerV2/releases/tag/v0.0.1-beta.3) and extract the whole archive into a writable folder.
2. Install the .NET 8 Desktop Runtime for Windows x64 if Windows prompts for it.
3. Run **NASCAR26 Garage.exe**. Select **Open Original Manager** to launch the bundled copy, or **Original Manager Location** to point Garage at an existing copy.

## Manage mods

- **Catalog** searches available mods and filters by favorites, Steam build, downloads, or mods installed by Garage.
- **Local ZIP Library** imports ZIPs, searches by filename, and previews each package. Drag a package from the library onto the original manager for track and career workflows.
- **Install automatically** verifies and installs supported DLL mods. Close the game and original manager first. Use **Uninstall** in Garage to remove Garage-managed mods.
- **Diagnostics** copies the detected Steam build, manager availability, package count, and Garage-managed mods without including local paths.

## Tune offline AI

**AI Race Setup** configures AI Race Sim. Use **Smooth Practice** to try 98% pace for the AI driving your car, with adjustable camera, HUD, and grid settings. Opponent steering is controlled by the game and compatible mods. **Stability Workshop** configures the separate AI Stability Fix on supported game builds.

## Files and updates

| Folder | Contents |
| --- | --- |
| data | Garage preferences |
| mods | Downloaded and imported mod ZIPs |
| bin | Updater tools and the previous Garage executable |
| Original Mod Manager | Original app and its support files |

Garage checks [versions.json](versions.json) at startup. Once an update is verified, close Garage to install it and launch it again. Automatic updates replace the app executable. Use the full ZIP to refresh the bundled manager and documentation.

See the [changelog](changelog.txt) and the [original Mod Manager release](https://github.com/goldensloth1/NASCAR26-Mod-Manager/releases/tag/v1.0.24).
