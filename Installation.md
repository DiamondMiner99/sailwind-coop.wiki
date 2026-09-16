# Installation

Every player - host and guests - installs the mod, and **everyone needs the same version** (see [Version Compatibility](Version-Compatibility)). Steam must be running: the mod uses Steam friend invites and Steam P2P networking.

## Quick install (recommended)

1. Download the latest **`SailwindCoop-vX.Y.Z.zip`** from the [Releases page](https://github.com/DiamondMiner99/sailwind-coop/releases).
2. Find your Sailwind folder: in Steam, right-click **Sailwind -> Manage -> Browse local files**.
3. **Extract the zip straight into that folder** (the one with `Sailwind.exe`), choosing **overwrite** if asked. You should now see `winhttp.dll` and a `BepInEx` folder sitting next to `Sailwind.exe`.
4. Launch the game. That's it - the bundle includes the BepInEx mod loader, so there's nothing else to install.

## Linux / Steam Deck

Set Sailwind's launch options (right-click Sailwind -> Properties -> Launch Options) to:

```
WINEDLLOVERRIDES="winhttp=n,b" %command%
```

Without this, Proton ignores the mod loader and the game launches vanilla.

## Manual install (if you already run other BepInEx mods)

Don't extract the bundle's `BepInEx` folder over your existing one. Just take the plugin:

1. Make sure you have [BepInEx 5.4.x (x64)](https://github.com/BepInEx/BepInEx/releases) installed and run once.
2. From the zip, copy BOTH plugin folders into your own `Sailwind/BepInEx/plugins/`:
   - **`BepInEx/plugins/SailwindCoop/`** (holds `SailwindCoop.dll` and `Facepunch.Steamworks.Win64.dll`)
   - **`BepInEx/plugins/SailwindPlayerModel/`** (holds `SailwindPlayerModel.dll`). Since v0.4.0 co-op does not load without it, and it must be the version shipped in the zip or newer.

Note: the mod patches many game systems with Harmony and may conflict with other mods that patch the same ones.

## Updating

**Re-extract the new zip and overwrite the old files, on every machine.** The network format changes between releases, so a stale build on one machine will break the session for everyone. There is no auto-update and (currently) no version handshake - a mismatch can desync silently.

## Verifying the install

- `winhttp.dll` sits next to `Sailwind.exe`.
- After launching once, `BepInEx/LogOutput.log` exists and mentions `SailwindCoop`.
- In game, press `Esc` - the pause menu should show **Host Co-op**.

## Uninstalling

Delete `BepInEx/plugins/SailwindCoop/` and `BepInEx/plugins/SailwindPlayerModel/`. To remove the loader too, delete `winhttp.dll`, `doorstop_config.ini`, and the `BepInEx` folder (this removes any other BepInEx mods as well). Your solo saves are untouched by the mod; a separate co-op session save may remain and can be ignored or deleted.
