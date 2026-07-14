# Version Compatibility

## The rule

**Every crew member must run the exact same mod version, and the same Sailwind version (v0.38).**

Since v0.2.28 the mod version is checked at join: a mismatched joiner is refused with a message on both screens saying which side needs to update. (Older builds against each other still have no handshake and can fail to join or, worse, **desync silently**.) When in doubt, have everyone re-extract the latest release zip and overwrite.

## Wire-format changes by release

Releases marked "wire changed" altered the network format: a client on that version cannot play with a host on an older one (and vice versa). Even for releases that did not change the wire, running identical versions is the only supported configuration.

| Version | Date | Wire changed? | Highlights |
|---------|------|---------------|-----------|
| v0.2.32 | 2026-07-14 | **Yes - all players must update** (mooring now carries a dock-or-cleat target, plus four new packets; joins from other versions are refused with a clear message) | **[HMS Leopard](https://github.com/winterspices/HMSLeopard) compatibility**, plus its dependency stack: [Sail Collision Fix](https://github.com/NANDbrew/SailCollisionFix), [NAND Tweaks](https://github.com/NANDbrew/NANDTweaks), [Deep Ports](https://github.com/winterspices/Deep-Ports) and [Towable Boats](https://github.com/NANDbrew/TowableBoats). The Leopard is a real co-op ship: gunports and the flooding they drive, the deployable cutter (deploy / row / recover), and the bell all sync. Towed boats sync properly, the cutter under tow included. Doors and hatches now sync on EVERY boat, vanilla ones included (they never did before). **New rule: your whole crew must run the same gameplay mods** - a mismatch is refused at join and the message names the mod. NAND Tweaks is the exception: its cosmetic settings stay free per player, only its six simulation options must match (note its DEFAULTS are not vanilla, so "host has it, guest does not" IS refused). Deep Ports is checked by the CONTENT of its terrain bundle, not just its version, because a missing bundle fails silently. New config `Coop.AllowModMismatch` is the escape hatch. Also fixes a LIVE bug: with NAND Tweaks installed, a guest bailing water was never heard by the host |
| v0.2.31 | 2026-07-13 | Additive (new rig packet; the handshake refuses mixed versions anyway - everyone updates as usual) | **Shipyard Expansion compatibility.** Custom rigs (extra masts, resized / rotated / flipped / retextured sails) sync to the whole crew, at join and live while a player edits at a shipyard. **New rule: if ANYONE uses [Shipyard Expansion](https://www.nexusmods.com/sailwind/mods/64), EVERYONE must - same version, same Shipyard Expansion settings.** A mixed crew is refused at join instead of desyncing silently (a player without the mod cannot build the others' rigs at all). If nobody in your crew uses it, nothing changes for you |
| v0.2.30 | 2026-07-12 | No (no format change; the handshake refuses mixed versions anyway - everyone updates as usual) | Host no longer "loses" its mooring ropes when the crew loads in with a ship moored (ropes gone from poles AND on-ship storage, ship fighting between two positions until a client released) - phantom no-op unmoors from loading screens are no longer broadcast, a joining client's placeholder world can no longer send mooring events, and a detached rope can no longer be teleported to the middle of the ocean by a hanger reset |
| v0.2.29 | 2026-07-11 | Additive packets (the v0.2.28 handshake refuses mixed versions anyway - everyone updates as usual) | Touching the anchor no longer makes the ship spazz out (flip/vibrate/dive) on the other player's screen - the host is now the anchor authority; boat items/crate contents no longer permanently destroyed for the whole crew when one player sails past a boat's horizon, plus the "crate looks empty but a slot still works" desync; cargo transport hire synced for guests (host-routed, shared wallet, cart replayed on rejoin); NEW bed rest - awake in-bed players slowly regain sleep (to 60) with other vitals frozen |
| v0.2.28 | 2026-07-10 | **Yes - all players must update** (new shipyard packet + boat sync field; joins from other versions are now refused with a clear message) | Version handshake at join; second crewed boat stays position-synced (old ship no longer freezes/"rotates in place" after buying a new one); hung lamps clickable for the whole crew; rejoin no longer yanks a bought ship back to the shipyard dock; shipyard close no longer teleports/damages the ship; a crewmate's sail handling no longer silently stops syncing after sail changes |
| v0.2.27 | 2026-07-10 | No (compatible with v0.2.25/v0.2.26; each fix protects the machine that sees the bug) | Hotfix: violent lunge when a crewmate winches in someone else's anchor; moor rope vanishing on one machine only after long sessions; sails stuck looking furled for crew after a shipyard sail change |
| v0.2.26 | 2026-07-10 | No (compatible with v0.2.25; the fix protects updated machines) | Hotfix: anchor rope stretched endlessly toward a distant island for joining players (ship pivoting/drifting around the rope) - the guest's anchor was frozen at their own pre-join location and physically tethered the boat |
| v0.2.25 | 2026-07-10 | Additive (v0.2.24 can still join; crouch, persistence and most fixes need everyone updated) | MAJOR: crouch on avatars; guest inventory/vitals persist per host; join/admission overhaul (v0.2.23+ silently refused guests); guest sleep-warp crash fix; guest item-dupe fix + ghost self-clean; items float again (v0.38 vanilla regression); land pickup sync; mooring/lantern join sync |
| v0.2.24 | 2026-07-04 | No (v0.2.22+ can still join; the rope/anchor fixes only protect updated machines) | Crew-wide "sails let out on their own" fix (rope broadcast gating + controller deadzone); wheel visual desync; docking line stretched into the ocean; anchor drop/raise sync (was silently dead) |
| v0.2.23 | 2026-07-03 | No (v0.2.22 can still join, but the new syncs need everyone updated) | Lobby security fix (private, host-only admission); giant-item, sell-payment, stove-slot, ship-fling, phantom-fish, oakum-from-dock fixes; NEW: nailing, chip log, charting-kit and spending-feed sync |
| v0.2.22 | 2026-07-02 | **Yes - all players must update** | Evening playtest batch: embark self-heal, wave-timing slew, shop purchases in-hand + cooked state, oakum, inspection fix, kettle/liquids, fishing for crew, rope contention, dock fall-through, pipe/pocket items, shared dirt, vanilla sleep rates, join resilience, ping overlay |
| v0.2.21 | 2026-07-02 | No (compatible with v0.2.20) | Crate-on-deck can no longer sink a moored boat; no phantom copy of a carried item for joiners; drop-settle frame fix |
| v0.2.20 | 2026-07-02 | **Yes - all players must update** | Mission crates visible to late joiners; dropped items rest in the same spot for everyone |
| v0.2.19 | 2026-07-01 | **Yes - all players must update** | Guest sleep hard-freeze fix; real ocean/wave sync; join robustness; stall-buy validation; reliable quit-to-menu saves |
| v0.2.18 | 2026-06-30 | No | Guest dock-stall buying fixed; reliable join wallet sync |
| v0.2.17 | 2026-06-30 | No | Hotfix: remote players off the boat / in the water |
| v0.2.16 | 2026-06-30 | **Yes - all players must update** | Guest steering and dock push; anchor/trim sync; boat purchases and shipyard orders sync; NPC boat sync |
| v0.2.15 | 2026-06-30 | **Yes - all players must update** | Wrong-item-spawn fix; crew sleep deadlock fix; clean-slate joins |
| v0.2.14 | 2026-06-30 | No | Guest pass-out-under-way fix |
| v0.2.13 | 2026-06-29 | **Yes - all players must update** | Recovery crate/furniture fixes; under-dock join spawn; mooring flood fix |
| v0.2.10 - v0.2.12 | 2026-06-29 | No | Item/crate sync hardening |
| v0.2.1 - v0.2.9 | 2026-06-26..28 | Mixed early builds | Rapid-fire first-session fixes |
| v0.2.0-alpha | 2026-06-25 | Baseline | First crew (N-player) release |

See [CHANGELOG.md](https://github.com/DiamondMiner99/sailwind-coop/blob/main/CHANGELOG.md) for full details on every release.

## Game version

The mod targets **Sailwind v0.38**. Game updates can break the Harmony hooks, so a new Sailwind patch may need a mod update before co-op works again - check the [Releases page](https://github.com/DiamondMiner99/sailwind-coop/releases).
