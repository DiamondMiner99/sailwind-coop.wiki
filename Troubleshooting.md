# Troubleshooting & Bug Reports

## Capturing logs for a bug report (please do this)

Two log files matter, and we need them from **both** the host and the affected crewmate:

- `BepInEx/LogOutput.log` - the standard BepInEx log, always written.
- `BepInEx/SailwindCoop-verbose.log` - the mod's rich per-subsystem log. It is **only written while debug mode is on**: press **`F8`** at the start of the session on **every** machine (a small corner indicator confirms it).

When something goes wrong, grab both files from both machines before relaunching, note roughly what everyone was doing when it happened, and open an [issue](https://github.com/DiamondMiner99/sailwind-coop/issues) with the files attached.

## A crewmate can't see the host / connection issues

- Make sure everyone is on the **exact same mod build** - re-extract the release zip, overwriting, on every machine. This is the #1 cause of broken sessions; see [Version Compatibility](Version-Compatibility).
- Everyone must be on the same **Sailwind version** (v0.38).
- Check Steam shows you online (not invisible/away/offline). Steam friend invites and P2P require it.
- Have the host close and re-open the lobby, then re-invite.

## Game crashes on startup

- Confirm the loader installed: `winhttp.dll` should be next to `Sailwind.exe`.
- On Linux/Steam Deck, confirm the `WINEDLLOVERRIDES="winhttp=n,b" %command%` launch option is set (see [Installation](Installation)).
- Check `BepInEx/LogOutput.log` for the error.

## The pause menu has no co-op buttons

The mod didn't load. Verify the install ([Installation](Installation) -> "Verifying the install") and check `BepInEx/LogOutput.log`.

## Something desynced / looks wrong mid-voyage

- Check [Known Issues](Known-Issues) first - it lists current limitations, so you can tell a known rough edge from a fresh bug.
- If it's fresh: capture logs (above) and report it. Real session logs are what drive every release's fixes.

## A join fails or hangs

- Version mismatch is the usual cause (see above).
- On very item-heavy worlds, look for an `OVERSIZE` line in the **host's** log - that's a known limit (join snapshot larger than Steam's ~1 MB reliable-P2P packet cap). Report it if you hit it.

## My money / items look wrong after joining

The shared wallet is host-authoritative: after joining, your wallet is overwritten with the crew's shared wallet, and you join with a clean slate (full needs bars, empty pockets) rather than carrying items over from your solo save. That's by design. Your solo save itself is never modified.
