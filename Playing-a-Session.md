# Playing a Session

Everything is menu-driven from the pause menu - there are no co-op hotkeys to memorize.

## Start a session

1. Everyone launches Sailwind (with the mod installed and Steam running). The **host** loads their world and boards their boat.
2. **Host:** press `Esc` -> **Host Co-op** to open a lobby, then **Invite Friend** and pick someone. Keep inviting to fill the crew (up to the configured cap).
3. **Crew:** accept the Steam invite. You can be at the title screen (your latest save auto-loads) or already in your own game; either way you're teleported onto the host's deck.

## End a session

Order matters a little, but the mod is built so nobody gets stranded:

- **Host:** `Esc` -> **Close Lobby** (or just quit). The host's game keeps running and saves normally.
- **Crew:** `Esc` -> **Leave Lobby** or **Quit Game**. A guest is returned to a warning and the game closes, by design, so a guest never lingers on the host's save. **Your own solo save is left untouched.**

## Controls

| Key | What it does |
|-----|--------------|
| `Esc` | Open the co-op pause menu (Host / Invite / Join / Close or Leave Lobby / Recover Boat / Settings) |
| `F8` | Toggle the mod's verbose logging + a small corner indicator (see [Troubleshooting](Troubleshooting)) |
| `Shift`+`F8` | Toggle the full on-screen debug overlay (while logging is on) |

## What guests can do

Guests are crew, not spectators: steer, push the boat and sails, haul ropes, drop anchor, trade, fish, cook, navigate, sleep, and run missions.

## How money and needs work

- **Food / water / sleep are per-player.** Eating only feeds the eater.
- **Money and the economy are shared and host-authoritative.** The wallet is one crew pool owned by the host; a guest's purchase is validated against it and rejected with a "Not enough money." notification if the crew can't afford it.

## Crew sleep

The crew sleeps together: everyone gets in a bed (or the crew rents **one** shared tavern room, charged once to the shared wallet), each player's sleep bar fills independently, and everyone auto-wakes once the whole crew is rested. Any player can click to interrupt.

## Crew size

Crews of **2 to 8 players** (host + up to 7 guests) are supported; 8 is the bundled default. Tune it with the `MaxPlayers` setting in `BepInEx/config/com.sailwindcoop.mod.cfg` after running the game once:

```ini
[Coop]
## Maximum crew on one shared boat, including the host. 8 (host + 7) is the recommended default.
MaxPlayers = 8
```

## Things that work differently from solo (by design)

- **The world does not pause in co-op.** The pause menu keeps the world running and you can still move with WASD while it's open - the tag reads "(online)" rather than "(paused)".
- The vanilla market/trade screen still freezes your movement (vanilla behavior; it only opens at a stationary port).
- Opening a menu on the **host** briefly pauses the shared in-game clock for everyone (cosmetic).
- **Recover Boat** is host-only; the host's recovery keeps guests connected and re-syncs them onto the recovered boat.

See [Known Issues](Known-Issues) for the full list of surprises and limitations.
