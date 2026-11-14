# Known Issues & Limitations

Honest current state of the mod. This is **alpha**: it has had extensive code review but only limited live testing. **Back up your saves before playing.**

The authoritative copy of this list lives in the repo at [KNOWN-ISSUES.md](https://github.com/DiamondMiner99/sailwind-coop/blob/main/KNOWN-ISSUES.md); check it if this page looks stale.

## Testing status (read this first)

**Alpha, actively bug-fixed off live sessions.** The mod has been played in real 2-5 player sessions, and each release fixes what those sessions surfaced - but plenty of paths are still lightly tested. The newest fixes in any given release are usually unvalidated until the next session; treat everything as experimental and **report what you hit** (see [Troubleshooting](Troubleshooting)).

## Open / deferred

- **Guests losing rest, food and water about three times as fast as the host.** v0.6.0 makes the game's food-debt refill and its running and swimming costs independent of frame rate in co-op sessions, which is the likely cause. Not yet confirmed in a live session. Co-op still writes a `[NEEDS]` line to `BepInEx/LogOutput.log` every 30 seconds on every machine.
- **Randomized forage follows the host.** The host spawns it for the crew and only within 300 m of its own camera, so a guest alone on an island sees it only while the host is nearby.
- **Recovery placement ("recover-under-pier").** After a host boat recovery, the player may end up at the dock instead of re-embarked on the deck in some cases. The cause is understood but the fix needs a live v0.38 session to confirm.
- **Very large join snapshots.** A world with hundreds of items can produce a join packet that exceeds the ~1 MB Steam reliable-P2P limit, which would fail the join. The host log prints an `OVERSIZE` line if this happens. It hasn't been seen on a real save yet; if you hit it, report it.
- **Shared clock pauses while the host is in a menu.** The host broadcasts time, so the day/clock briefly pauses for everyone while the host is in a menu. Cosmetic for short visits.

## By design (may surprise you)

- **The world does not pause in co-op.** Time can't stop for a shared boat, so the pause menu keeps the world running and **you can still move with WASD** while it's open. The tag reads **"(online)"** rather than "(paused)".
- **The vanilla trade (market) screen still freezes your movement.** Vanilla behavior; it only ever opens at a stationary port, so it's left as-is.
- **Survival needs are per-player; money/economy is shared.** Food/water/sleep are independent; the wallet and world economy are shared and **host-authoritative** (a guest's purchase is validated against the host's wallet and rejected with a notification if the crew can't afford it).
- **One shared boat.** The crew sails one vessel together; multiple crewed boats in a single session are not supported yet.

## Compatibility

- **Everyone must run the same mod build AND the same Sailwind version.** The network format is not yet versioned, so a mismatch can desync silently. See [Version Compatibility](Version-Compatibility).
- **Targets Sailwind v0.40.1.** Game updates can break the Harmony hooks; a new game patch may need a mod update.
- **Heavy Harmony patching**: may conflict with other mods that patch the same systems.
- **No dedicated servers.** Co-op is host-authoritative over Steam P2P via friend invites only; the host must stay connected.

## Save safety

- A **guest never writes the host's world into their own save slot** (a separate co-op session save is used instead). Still - this is alpha; **back up your saves.**
