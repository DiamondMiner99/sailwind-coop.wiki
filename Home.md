# Sailwind Co-op Wiki

**Crew a single ship with your friends in [Sailwind](https://store.steampowered.com/app/1764530/Sailwind/).**

One hull, many hands: somebody on the helm, somebody trimming the sails, somebody hauling ropes and dropping anchor, somebody below deck cooking or fishing while the navigator plots the next leg. The host opens a lobby, friends join from a Steam invite, and everyone shares the same boat, the same world, and the same voyage.

> ### This is an early alpha. Back up your saves.
> The mod is under active development and has been played in real 2-5 player sessions, but it can still crash, freeze, or desync. Always copy your save folder before a session.
>
> **Every crew member must run the exact same mod version.** The network format changes between releases, so mismatched builds will fail or desync. See [Version Compatibility](Version-Compatibility).

## Getting started

1. **[Installation](Installation)** - install the mod (every player needs it, same version)
2. **[Playing a Session](Playing-a-Session)** - hosting, inviting, joining, leaving, controls, crew size
3. **[Troubleshooting](Troubleshooting)** - connection problems, crashes, and how to capture logs for a bug report

## Reference

- **[Version Compatibility](Version-Compatibility)** - which mod versions can play together (short answer: only identical ones)
- **[Known Issues](Known-Issues)** - honest current state: open bugs, by-design surprises, limitations
- **[FAQ](FAQ)** - quick answers to the most common questions
- **[Building from Source](Building-from-Source)** - for developers

## Quick facts

| | |
|---|---|
| Latest release | See the [Releases page](https://github.com/DiamondMiner99/sailwind-coop/releases) |
| Game version | Sailwind **v0.40.1** |
| Crew size | **2-8 players** (host + up to 7 guests, configurable) |
| Networking | Steam P2P via friend invites - no servers, no port forwarding |
| Architecture | Host-authoritative, star topology (guests connect to the host) |
| License | MIT |

## Credits

This is a fork of [Pillumz/sailwind-coop](https://github.com/Pillumz/sailwind-coop) (MIT), which built the Steam-P2P networking and state-sync foundation. This fork rebuilds the co-op UX, scales it to a full crew, and runs the ongoing stability campaign. Sailwind itself is by [Raw Lion Workshop](https://store.steampowered.com/app/1764530/Sailwind/) - buy the game, it's wonderful. Not affiliated with or endorsed by the developers of Sailwind.
