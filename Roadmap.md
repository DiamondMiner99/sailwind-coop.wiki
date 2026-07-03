# Roadmap

Direction, not promises - this is an alpha driven by live playtest findings, so ordering
shifts as sessions surface new issues. Updated 2026-07-02.

## In progress

- **2026-07-02 evening playtest fix batch** - guest stuck in world-frame after unmoor,
  mooring-rope grab contention, cargo falling through the dock on the other player's
  screen, stall-purchase spawn position + cooked-food state, oakum purchases, shop
  inspection giving observers free items, kettle/liquid authority for guests, fishing sync
  (catches, hooks, line state), pipe sync, sleep-bar fill rate while underway.

## Near term

- **Network version handshake** - reject mismatched builds with a clear message instead of
  silent desyncs.
- **Mod integration envelope** (community suggestion) - reserve a packet type carrying
  `{plugin GUID, channel version, opaque payload}` plus a small runtime API
  (`RegisterModChannel`, `SendModReliable/Unreliable`) so other mods can exchange messages
  over the co-op session without new packet types or co-op releases per integration.
  Host-relayed with per-channel rate limits; channels advertised in the lobby handshake so
  integrations degrade gracefully when a peer lacks the mod. Ships together with the
  version handshake (same wire change); public API lands once a first real consumer
  validates the shape.
- **Avatar pose pass** - real crouch animation (instead of the body sinking into the deck)
  and whole-torso vertical look so you can tell where a crewmate is looking from a
  distance.
- **Recovery placement** - re-embark the crew on deck after a boat recovery instead of
  leaving players at the dock (cause understood, needs a live session to validate).
- **Ping in the debug overlay** (Shift+F8).

## Later / design-scale

- **Multiple crewed boats in one session** - the big one; currently the crew shares the
  host's boat.
- **Wallet / quartermaster design pass** - the shared wallet works but a few guest spend
  paths still bypass host routing; decide the long-term money model.
- **Crew weight & heel** - crew mass affecting boat trim as a deliberate feature.
- **Host-authoritative item identity** - the deep refactor that retires the whole class of
  item id-aliasing bugs.
- **Join snapshot chunking** - only needed if a very item-heavy world ever exceeds the
  ~1 MB join packet limit (a diagnostic will tell us).
- **Charting kit presence** - show the drawing player's quill/open-kit animation to
  observers (map updates already sync live).

## Longer-horizon ideas

A large brainstorm of crew-gameplay ideas (stations & roles, multi-person tasks, navigator
as a real crew role, signalling, ship's ledger, and more) exists as an internal wishlist;
items graduate from there onto this page when they get scheduled.
