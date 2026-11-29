# Roadmap

Direction, not promises - this is an alpha driven by live playtest findings, so ordering
shifts as sessions surface new issues. Updated 2026-11-29 (v0.7.0).

## Shipped since this page was last written

Everything here was on the roadmap and is now in a release. Full detail lives in the
[changelog](https://github.com/DiamondMiner99/sailwind-coop/blob/main/CHANGELOG.md).

- **Network version handshake** (v0.2.28) - a mismatched build is refused at join with a
  message on both screens saying which side needs to update, instead of desyncing silently.
- **Crew weight and heel** (v0.3.0) - crew mass now trims the boat, tied up or under way. It
  turned out never to have worked in any released version: the check matching a crewmate to a
  boat compared two different parts of the same ship.
- **Avatar pose pass** (v0.3.0) - crouch is a squat rather than a kneel, feet sit on the deck
  rather than above it, and the name tag follows the head.
- **A character screen** (v0.3.0) - not on this page before, but the largest single addition
  of the period.
- **Finding a session without an invite** (v0.3.0) - friends playing now, asking to come
  aboard, and a Friends button on the main menu.
- **A loading screen for joining** (v0.3.0).
- **Mooring rope sync** (v0.3.0) - carrying, throwing and hauling the length adjuster.
- **Guest hull physics** (v0.3.0) - the "one boat at two different heights" bug.
- **Mod compatibility gating** (v0.2.31 through v0.2.32, refined through v0.3.0) - Shipyard
  Expansion, HMS Leopard, Sail Collision Fix, NAND Tweaks, Deep Ports and Towable Boats are
  matched between crew, and a refusal now names the mod, the setting, the config section it
  lives in and whether changing it needs a restart.
- **At-sea sleep** (v0.2.35 through v0.2.37) - rest, audio and framerate.
- **Houses** (v0.5.0) - buying, shared ownership, stored items, doors and house sleep.
- **Thirteen more mods in co-op** (v0.7.0) - Better Storm, Better Fishing, Ship Shuffle, Terra Incognita, Shattered Seas, TimeScale, Alarm Clock, Sail Customization, Hanging Hammocks, Sailor's Keepsakes, Throwing Hooks, Sea Life and HelmVR.
- **Sailwind 0.41** (v0.6.1) - boat paint, floating items at sea, and dirt and cleaning on every boat surface are shared with the crew.
- **More mods in co-op** (v0.6.0) - Postal Expansion, Sail Damage, MusicMod, Viking Horn, HooksHangMore and FurstMate.
- **Anchors carried by a crewmate** (v0.6.0) - shown in their hands and set where they set it.
- **Sailwind 0.39 and 0.40** (v0.5.0) - including shared forage and tobacco packs.
- **Shared sea** (v0.5.0) - the same swell on every machine.
- **Items in sync on the way back into range** (v0.5.0) - boats and houses take their contents from the host with full state.
- **Weather sync** (v0.4.0) - fog, storm visuals and the active storm set follow the captain.
- **Market sync** (v0.4.0) - every port's supply, the exchange rates and the price book.
- **Held tools in crewmates' hands** (v0.4.0) - what a crewmate carries is held the way that item is held.
- **Crewmates working the ship** (v0.4.0) - both hands on the wheel, winches, the anchor winch, the bilge pump, sail pushers and mooring ropes, carried by a packet that says who is using what.
- **Sitting** (v0.4.0) - chairs, rails, crates, benches, spars and the floor, beds, and the seat of the pants smoking on a lit stove, seen by the whole crew.
- **An Invites screen** (v0.4.0) - every invite waiting for an answer, one per sender, with Join, Not now and Ignore.
- **The player model became its own mod** (v0.4.0) - bodies, the character screen, the parchment
  pause menu and Recover Boat live in
  [Sailwind Player Model](https://github.com/DiamondMiner99/sailwind-playermodel), which co-op
  bundles and depends on. It also carries color choices for skin, hair, cloth, trim, leather and
  metal, which now reach the crew.
- **Sails in sync on every boat** (v0.3.1) - surfaced by the 2026-08-06 playtest rather than
  this page. Rope and sail state now syncs for the whole fleet, not only the boat you stand
  on, and the captain's machine heals a drifted boat on a slow cycle and again the moment a
  crewmate boards it.

## Near term

- **Ship games** - dice and cards at the table, in the next release, along with Thunderstore and Nexus listings.
- **Recovery placement** - re-embark the crew on deck after a boat recovery instead of
  leaving players at the dock. Cause understood; needs a live session to validate.
- **The helm after a contested grab** - a crewmate who is refused the helm and then wins it
  can have an unresponsive wheel for up to a second. The host should clear the refusal when
  it grants the helm, rather than the guest inferring it from a timeout.
- **A refusal should return you to the menu, not close the game.** A join is refused after
  the co-op world has already loaded, so there is currently no clean point to return to.
- **Accepting an invite with the game closed** should launch and then join. Today it launches
  and stops.
- **A downed state** - a crewmate knocked off their feet is visibly on the deck rather than standing. Built with the Player Model mod and held back until a boat brushing a fallen body stops throwing it.
- **Eating and drinking animations** for crewmates. Food and water barrels already read
  correctly because the item is visibly raised; the mug does not.
- **HMS Leopard cannon fire** - audio, flash and smoke for the rest of the crew. Cosmetic only.
- **Mod integration envelope** (community suggestion) - reserve a packet type carrying
  `{plugin GUID, channel version, opaque payload}` plus a small runtime API so other mods can
  exchange messages over the co-op session without a co-op release per integration.
  Host-relayed with per-channel rate limits, channels advertised at the handshake so
  integrations degrade gracefully when a peer lacks the mod.
- **Ping in the debug overlay** (Shift+F8).

## Later / design-scale

- **Multiple crewed boats in one session** - the big one; the crew currently shares the
  host's boat.
- **Wallet / quartermaster design pass** - the shared wallet works, but a few guest spend
  paths still bypass host routing. Decide the long-term money model.
- **Host-authoritative item identity** - the deep refactor that retires the whole class of
  item id-aliasing bugs, and with it the held-item jitter that needs a holder-local pose.
- **One co-op world instead of one per host.** The hidden co-op save is currently keyed per
  host, so sailing with a different captain starts you somewhere else entirely.
- **Seed a fresh install's world** by silently running New Game, instead of refusing to join
  when there is no save to base a co-op world on.
- **Join snapshot chunking** - only needed if a very item-heavy world exceeds the ~1 MB join
  packet limit. A diagnostic will say when.
- **Charting kit presence** - show the drawing player's quill and open kit to observers. Map
  updates already sync live.

## Longer-horizon ideas

A large brainstorm of crew-gameplay ideas (stations and roles, multi-person tasks, navigator
as a real crew role, signalling, ship's ledger, and more) exists as an internal wishlist;
items graduate from there onto this page when they get scheduled.
