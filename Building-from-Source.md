# Building from Source

For developers who want to build the plugin themselves.

## Requirements

- .NET SDK (for `dotnet build`)
- [BepInEx 5.4](https://github.com/BepInEx/BepInEx/releases) installed in your Sailwind folder
- [Facepunch.Steamworks](https://github.com/Facepunch/Facepunch.Steamworks) extracted to `src/SailwindCoop/libs/`

## Build

```bash
dotnet build src/SailwindCoop/SailwindCoop.csproj -c Release \
  -p:GameDir="C:/Program Files (x86)/Steam/steamapps/common/Sailwind"
```

Point `GameDir` at your Sailwind install. Output: `src/SailwindCoop/bin/Release/net472/SailwindCoop.dll`.

On Linux, `src/build.fish` wraps the same build (set `SAILWIND_GAME_DIR` to your install); copy `src/deploy.fish.example` to `src/deploy.fish` for a local deploy helper.

## Project structure

```
src/SailwindCoop/
  Plugin.cs        # entry point + lifecycle
  Networking/      # Steam P2P, packet definitions/serialization, lobby/crew cap
  Sync/            # state-sync managers (boat, sleep, survival, trading, push, ...)
  Patches/         # Harmony patches for game hooks
  Player/          # remote + local player bodies
  UI/              # co-op menus + debug overlay
  Debug/           # verbose logging, profiling, debug mode (F8)
```

## Architecture in one paragraph

Host-authoritative, star topology: guests connect only to the host over Steam P2P, and the host validates and relays guest-to-guest actions. The host runs the boat physics and owns the wallet/economy; guests send inputs and receive state. Survival needs are per-player; nearly everything else (items, crates, missions, trading, weather, ocean, time, NPC boats, damage, shipyard) is synced from the host.

## Contributing

Bug reports with logs are the most valuable contribution right now - see [Troubleshooting](Troubleshooting). For code changes, open an issue or PR against [the repo](https://github.com/DiamondMiner99/sailwind-coop). All mod code is MIT.
