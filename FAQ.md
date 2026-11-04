# FAQ

**Do we all need the mod?**
Yes. Every player - host and guests - installs it, and everyone must run the **exact same version**. See [Installation](Installation) and [Version Compatibility](Version-Compatibility).

**Do I need to port forward or rent a server?**
No. Connections go over Steam P2P via friend invites. The host just needs to stay connected.

**How many players?**
2 to 8 (host + up to 7 guests). Default cap is 8, configurable via `MaxPlayers` in `BepInEx/config/com.sailwindcoop.mod.cfg`.

**Can we each sail our own boat?**
Not yet. The crew shares the host's boat; multiple crewed boats in one session is a known future feature.

**Will co-op mess up my solo save?**
A guest never writes the host's world into their own save slot - co-op progress goes to a separate session save. That said, this is alpha: **back up your saves anyway.**

**Do guests keep their money/items from their solo save?**
No. Guests join with a clean slate and share the crew's host-authoritative wallet. Your solo save is untouched and waiting when you go back to it.

**Why can I still walk around with the pause menu open?**
The world can't pause in co-op (time is shared), so the pause menu doesn't freeze anything - that's why it says "(online)".

**Does it work on Linux / Steam Deck?**
Yes, with one launch option: `WINEDLLOVERRIDES="winhttp=n,b" %command%`. See [Installation](Installation).

**Which game version does it need?**
Sailwind **v0.40**, on every machine. A game update can break the mod until a new mod release.

**Is it compatible with other mods?**
Maybe. It patches many game systems with Harmony and may conflict with mods touching the same systems. If you use other BepInEx mods, use the manual install so you don't overwrite your setup.

**Something broke - what do you need from me?**
Press `F8` at session start on every machine, then after the bug grab `BepInEx/LogOutput.log` and `BepInEx/SailwindCoop-verbose.log` from both the host and the affected player. Full steps in [Troubleshooting](Troubleshooting).

**Who made this?**
This fork builds on [Pillumz/sailwind-coop](https://github.com/Pillumz/sailwind-coop) (MIT), which created the co-op networking foundation. See the [README](https://github.com/DiamondMiner99/sailwind-coop#credits--license) for full credits.
