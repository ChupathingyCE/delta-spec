# Changelog

## Unreleased

- Catch-up with Chupathingy 0.9.3a: test names and file paths that had
  moved, the ports page's floors, and the roadmap (service status is
  shipped; bans and appeals are in testing). Matchmaking's standing says
  how Chupathingy's network gives older profiles 30 days for ranked
  ([social/matchmaking.md](social/matchmaking.md#standing)).
- Donated servers start as an invite-only pilot on Chupathingy's network
  (Planned, with its new site's launch): staff invite, automatic checks,
  staff approval, a line naming the donor
  ([federation.md](federation.md#donated-servers-planned)). Roadmap:
  referral rewards are planned after the launch.
- Ports ([ports.md](ports.md#what-we-do-on-our-side-for-a-slow-console)):
  how long our hosts wait for a silent machine. A joiner's first frames
  after loading may be silent up to 3 minutes at a time, for at most 10
  minutes, until the host has heard it steadily for 10 seconds. Host
  behavior only; nothing on the wire changes.
- Service status ([services.md](services.md#service-status)): a network's
  `/status` page and `/status.json` (version 1): each service's state, 90
  days of uptime, outages and maintenance windows, and which days came
  from older records. Never hosts, addresses or ports.
- Accounts ([link.md](link.md#profiles)): profiles made before 2026-12-31
  (UTC) get 30 days from then to add a confirmed email and two-step
  sign-in, both on the same clock (it said 30 days for two-step and 90 for
  the email). After the 30 days the account pages need both, the email
  only where the server sends account mail.
- Donated servers (Planned, February-March): a server is donated to the
  home network of whoever runs it, whichever that is, and every network runs the
  same steps ([federation.md](federation.md#donated-servers-planned)).
- [online-features.md](online-features.md): every online area (play,
  social, stats and media, fair play, networks) in Halo 1, Halo 2, Halo 3
  and ODST, with what the original games had and what is an extra.
- Federation: friend requests and accepts, friends-only presence (a
  stranger and an unknown name get the same answer as offline) and bans
  kept per network have been tested over HTTPS between two test networks
  on separate domains, and a forged node request is refused
  ([federation.md](federation.md)).
Since 2026-12-09 the spec has followed Delta from Halo 1 to every title.
Matchmaking went live and is written down as it runs. Halo 2 and Halo 3
got title numbers, their own lists, playlists and full results, and their
looks and nameplates ride on the one profile. Halo 1 kept playing with
OpenCE's 44, 45 and 46. Federation gained the node-to-node core, and
everything still being designed is marked Planned. New pages:
[services.md](services.md), [title-results.md](title-results.md),
[compatibility.md](compatibility.md), [roadmap.md](roadmap.md).

- The README opens with what Delta is, what's new and the compatibility
  tables; compatibility.md has the full tables (features by title, file
  sets, Legacy play both ways) and roadmap.md each part's status and
  what's coming. security.md says what internet play's invites show of a
  player's address. social/comparison.md is gone: the spec describes
  Delta, and roadmap.md says what isn't built yet.
- Delta Peer catches up with 0.9.3 and 0.9.3a ([peer.md](peer.md)): voice's GAME
  channel (5, VOICE_CONFIG's 0x20), Halo 2's own voice rules applied by the
  host; the Xbox plays network co-op of up to 4 and hosts 8 in online games
  (registry.json's platform policy); Gun Game and Infection in the game
  modes layer; a client refuses Content Evolved's modded games before
  joining, with what they play; reports from unverified players of one
  address share one limit; a server line repeated within 2 seconds shows
  once; a player blocked on the profile is never played in voice; more
  look-alike folds in names (full-width letters, the circled a's, combining
  marks) and an admin can clear or move a look-alike mark.
- Federation is a draft now, with each piece's status
  ([federation.md](federation.md)). New: node certificates (CNOD, the
  network's roots vouching for a node key, an issuer key and the network's
  mark) at `/.well-known/open-network/node.json`, signed requests between
  nodes, remote players kept under local IDs, and qualified IDs for
  everything that crosses nodes. Planned: what crosses and what stays
  home, network marks and tabs in games, mixed-network games keyed on
  qualified IDs, the steps for networks that don't moderate (watch, limit,
  quarantine, defederate), opt-in blocklists, 30 days of probation, node
  revocation, and donated matchmaking servers.
- Profiles ([link.md](link.md#profiles)): one Delta profile for every
  title; on Chupathingy's network a profile is a site account, with a
  confirmed email and two-step sign-in from 2026-12-30; each title's look is
  kept on the profile (`POST /v1/game/appearance`). Account marks 0x02000000
  `tester` and 0x04000000 `lead` join `developer`. Nameplates (CPLT, the
  lobby bar behind a Halo 2 or Halo 3 player's name) ride with the
  certificate and show only from a bound proof. Grants (CGRT: a title's
  unlocks and the account's roles, such as the free Pro role) are a draft:
  the site signs them, no game reads them yet. A copy signs in to one
  account; one account per Halo profile is planned
  ([link.md](link.md#nameplates), [registry.md](registry.md#device-certificates)).
- Matchmaking is in use: Chupathingy's network runs it for Halo 1, Halo 2
  and Halo 3, a pool of servers per title
  ([social/matchmaking.md](social/matchmaking.md)). Playlists say their
  `title`, an optional `category` (ranked or social), the map set they
  `needs`, and `bots_after`; entries may say `needs`, `min_players` and
  `skip_after_veto`. A copy says the sets it has (`has`: `xbox`, `ce`,
  `mcc`, `xbox360`) and is shown only what it can play, at most 8 a title.
  A short match starts with bots (at most 3 a player) on servers that say
  they can add them, ranked playlists take profiles in good standing, and
  matches stay at 16 players for now. control.md gains the pool server's
  side ([control.md](control.md#matchmaking)).
- Title results ([title-results.md](title-results.md)): when a Halo 2 or
  Halo 3 game ends, its host sends `POST /v1/title_results`, one gzipped
  JSON document with the game, teams, machines, every player's statistics,
  medals, weapons and versus counts, and up to 4000 events with positions.
  It holds what the original games sent their stats services, minus
  hardware addresses and anything the services keep themselves. Version 1
  for both titles, in the registry's `title_results`.
- Services ([services.md](services.md)): the fourteen Delta services every
  title reaches (titles, identity, sessions, content, presence, social, game
  files, playlists, stats, ratings, bans, inbox, file share, achievements),
  `GET /v1/services` and the 501 a planned service's path answers, Halo 2's
  and Halo 3's player IDs, gamertags and guests, the content check before a
  join, and the signed game files' format (per title and language, a
  manifest with its own signing prefix, limits, falling back to the last
  verified set).
- Titles: which game a copy plays (1 Halo 1, 2 Halo 2, 3 Halo 3, then
  Stubbs, the Shadowrun prototype and ODST, hidden for now; 7 is reserved).
  One Delta profile plays every title, and each title keeps its own lists,
  games and stats; a record that says none is Halo 1's. A Halo 2 or Halo 3
  host says its title in LAN advertisement byte 16 and listing stamp byte
  7, and sets the closed bit on its network version, which every Halo
  build already reads as not joinable. A report's game may say its
  `title` ([registry.md](registry.md#titles), registry.json's `titles`,
  [peer.md](peer.md#the-advertisement), [stats.md](stats.md)).
- Legacy compatibility for OpenCE's network versions 45 and 46. Wire
  `chupa-45a` (0.9.3) offers the join features 45 added to hosts that read
  them, and its hosts always set the advertisement's flag 0x08, which now
  has that meaning beside the older GulchCE one. Version 46 (a roster
  preview, lobby status and lobby chat, all optional) is joined by the
  signed table's row for `chupa-45a`; hosts still announce 44. A signed
  table may now be up to 65,536 bytes with layout aliases, but is published
  at 16,384 or less while older builds play. versioning.md also writes down
  the frag and plasma grenade options (0x27, 0x28), the shorter wait for an
  unmarked machine (1.5 seconds), the hit line-of-sight rule while its check
  is rewritten, and how a client reads Content Evolved's hosts
  ([versioning.md](versioning.md), [registry.md](registry.md#wire-ids),
  registry.json, [peer.md](peer.md#mcc-games)).
- Capabilities 27 `grenade_counts` and 28 `biped_seats` are in use (desktop
  builds since 0.9.2c), and 29 `match_ticket` since matchmaking went live.
  New and in use since 0.9.3: 30 `script_rcon`, with messages 44
  SCRIPT_LINE and 45 SCRIPT_COMMAND (a server's Lua scripts and its players'
  scripts talking over rcon, as on Custom Edition), and 31 `shadowrun`, with
  messages 46 SHADOWRUN_STATE and 47 SHADOWRUN_REQUEST (the Shadowrun
  prototype's game type; the layout of its state is still a draft). Bit 31
  is the last of the capability word: a second word is planned. peer.md
  gains "Grenade counts" ([peer.md](peer.md#capability-registry),
  [registry.md](registry.md), registry.json).
- HELLO's local players: after the modes, a byte with the players the
  machine may play with (1 to 4: its first and each other controller that
  could join it by split screen), then 3 reserved bytes. A host waits for a
  late joiner's other players only when it says it has some; a HELLO
  without the field (0) is waited for as before. Older hosts read the
  fields they know ([peer.md](peer.md#late-joiners-other-players), the
  reference code and golden.h). Built in Chupathingy, not released yet.
- Proposal: matchmaking ([social/matchmaking.md](social/matchmaking.md)):
  playlists, the client's `/v1/match`, pool servers reserved over Delta
  Control, and capability 29 `match_ticket` with message 43 MATCH_TICKET
  (client to host), the network's signed ticket for a player's place in a
  match ([peer.md](peer.md#capability-registry), [registry.md](registry.md),
  registry.json). Built in Chupathingy, not released yet.
- Proposal: capability 28, `biped_seats`: OpenSauce's seats on bipeds,
  which the game's own seat messages name. No message of its own; a host
  lets units take a biped's seat only while every machine in its game has
  it ([peer.md](peer.md#biped-seats), [registry.md](registry.md),
  registry.json). Built in Chupathingy, not released yet.
- Proposal: capability 27, `grenade_counts`, and message 42,
  GRENADE_COUNTS (host to client): a unit's third and fourth grenade
  counts, for OpenSauce maps with four grenade types
  ([peer.md](peer.md#capability-registry), [registry.md](registry.md),
  registry.json). Built in Chupathingy, not released yet.
- Account marks: the device certificate's capabilities field keeps bits 0
  to 23 for capabilities, and its top byte holds marks the issuing network
  vouches for about the account. Mark 0x01000000 is `developer`. A mark
  grants nothing, a client draws only its home network's marks (from a
  bound proof that passed the verified names checks) and ignores another
  network's, and a certificate that carries one lasts 2 days (revoking the
  device is the fast path). Unknown marks are
  ignored, so format 1 stays ([link.md](link.md#device-identity),
  [registry.md](registry.md#device-certificates), registry.json's
  `device_account_marks`, peer.md's "What shows").
- The advertisement's flag 0x08 and byte 4 (the MCC network protocol, from
  GulchCE) are reserved: older GulchCE builds used them, and no current
  build sets them ([peer.md](peer.md#mcc-games),
  [registry.md](registry.md#lan-advertisement)).
- Project 3 is GulchCE (chester), for its hosts' layout 2 tags
  ([registry.md](registry.md#projects), registry.json's `projects`,
  `DREF_PROJECT_GULCHCE` in the reference code).
- Layout facts by network version: one section with everything a client
  handles differently for a host of each version from 11 to 45 (the game
  settings record's fixed fields, its size, options, local data and
  trailing bytes by version, the further options' bytes, the join request,
  the distributed header, unit state parts, messages added and dropped,
  and Content Evolved's row at 44), the same facts as data in
  `layouts.json`, and "Playing a range": how a client of another project
  uses them, the signed table and Delta's HELLO to join every host from 11
  to 45 ([versioning.md](versioning.md#layout-facts-by-network-version)).
  The signed table's 16 KB cap and its compact encoding are written down
  ([versioning.md](versioning.md#size-and-encoding)). The reference code
  gains `delta_layout.h` and `delta_layout.c` (MIT): the facts, a signed
  table's facts within the limits, and the record converted between any
  two layouts; `conformance.py` gains `layout`, `record` and `convert`.
- Hosts of other projects' code can host with Delta. The tag's layout 2
  names the host's project (a new registry table, Projects: 1 Chupathingy,
  which writes layout 1 alone; 2 Content Evolved) and that project's own
  version, in place of a wire. A client says HELLO to such a host and joins
  it by its network version alone, never by a wire; a reader of layout 1
  alone sees no tag and joins it by its number, as before. ports.md's
  missing "If you host games from your port" says what a port host writes,
  what it answers (WELCOME, ROSTER, LEGACY, BYE), the join mark it clears
  and waits on, the record it sends for each number, and what it never
  claims ([peer.md](peer.md#the-tag),
  [ports.md](ports.md#if-you-host-games-from-your-port),
  [registry.md](registry.md#projects), registry.json's `projects`).
  The reference client writes and reads it (`dref_advert_write_project`,
  `dref_advert_read`'s `project`), writes ROSTER (`dref_roster_write`) and
  reads nothing from a Content Evolved modded game's bytes (`modded`);
  `dref_join_mark_read` reads and clears the join mark on a host's side.
  `conformance.py advert` passes a valid layout 2 tag (and fails one
  beside the old layout's flag, major and wire ID), `check --host`
  checks what a port's host sends, and `listen --project` stands in for a
  port host.
- Listing stamp byte 2, `map_source`, is Content Evolved's: its map source
  ([registry.md](registry.md#listing-stamp)).

- Content Evolved's numbers, at Watanoge's request: a version word of
  0xFF00 to 0xFFFF in the advertisement is a Content Evolved modded game,
  whose 26 reserved bytes are all Content Evolved's; listing flag 64
  (`modded`) and stamp byte 1 (`mod_version`) are in use by it. The
  advertisement's stock layout is in the registry too, with the MCC
  network protocol's flag 0x08 and byte 4, which were missing
  ([peer.md](peer.md#the-advertisement), [registry.md](registry.md#lan-advertisement),
  registry.json's `advertisement`).
- `reference/loopback_host.sh --announce N` works with released servers:
  their local legacy table now has a row for the server's wire that
  announces N (joins 11 to 45), where an empty one left a 0.9.1a server at
  its built-in 41. `--wire` names the wire if the script can't read it
  from the server program ([ports.md](ports.md#testing-your-port)).
- Federation, proposal: a certificate's network is the one whose root key
  signed its issuer certificate, so no certificate changes and today's read
  as `chupathingy.org`; roots.json, the signed list of networks, local
  additions and removals, the offline check and what shows
  ([link.md](link.md#networks), [federation.md](federation.md)), with test
  vectors in [reference/federation_vectors.json](reference/federation_vectors.json).
- HOST_RULES flag 0x10, `air_turn_aim`: a shot fired while turned around in
  mid-air goes where the player aims (the "180 glitch" fixed), off by
  default ([peer.md](peer.md#host-rules), [registry.md](registry.md#host-rules-flags)).
- The internet listing's flags and 8-byte stamp, shared with OpenCE's
  builds, are in the registry ([registry.md](registry.md#internet-listing),
  registry.json's `internet_listing`), with how to ask for one. Flag 64
  and stamp byte 1 are reserved for Content Evolved, pending its pull
  request.
- [ports.md](ports.md#license) said the reference client was GPL-3.0; it
  is MIT, as reference/LICENSE says.
- [federation.md](federation.md#plain-accounts): a network may run plain
  accounts without certificates. Their names show as plain names;
  certificate-checked names are a level above, with the verified mark.
- [forge.md](forge.md): Forge layout files (`.hmv`, `HFRG`, versions 1 to
  7), byte by byte, with every check a reader makes, so any client can
  read and write them. Network Forge is noted; its wire format comes
  later.
- [ports.md](ports.md#version-rules-for-a-port) says louder that a Delta
  host sends the settings record of the older of its own number and the
  HELLO's, so HELLO can't raise it. In place of 0.9.1's example, how our
  hosts pick the number they announce: an MCC map's game, a pinned
  number, the signed table's row, or the built-in 41 (`chupa-41a`'s
  announce; 32 on a console) for a wire with no row. The built-in 41 is
  `chupa-41a`'s number, not the last release's row
  ([versioning.md](versioning.md#legacy-versions)).
- [list.md](list.md): hosts publish to the brokers and announce to the
  site, so the brokers alone show every public game and the site's list
  adds the extras. The whole announcement form, the withdrawal, the game
  list's first twelve fields, and how another client announces: its own
  `build` and `platform_key`, on change plus a 20-second keep-alive.
  The site's answers too: `ok <seconds>` and its refusals, withdrawal only
  from the announcing address, Bomb and co-op games only to clients that
  ask, and the name's limit.
- Platform numbers are per platform, not per project. Windows is Windows
  and Linux is Linux; a platform has its own number only where it has its
  own build (SteamOS, Legacy PC). A fork or
  another project uses its platform's number and tells itself apart by
  its build name and wire. The registry's For column is now First port. A web build gets a number like any other platform
  ([registry.md](registry.md#platforms), [ports.md](ports.md#the-short-version)).

## 2026-11-19

- Platform floors, which landed in Chupathingy after the spec moved here: the
  signed table's `platform_floors` ([versioning.md](versioning.md#platform-floors)),
  and a Platform floors section in [registry.md](registry.md#platform-floors)
  and registry.json (at most 64 rows, none signed yet).
- The game list's `family` values include `pack` (an Xbox map pack's map)
  and `mcc` (an MCC map) ([list.md](list.md)).
- The registry says which copy Chupathingy's `tools/test_delta_registry.py`
  checks: the game's own, kept in step with this one, not this
  repository's yet.

## 2026-11-17

- Delta is the name of the shared spec; Chupathingy is one implementation
  ([README.md](README.md), [federation.md](federation.md)). The name is
  open to change.
- The implementations table lists delta-server (a reference node, draft)
  and Chupathingy's Social.
- The **Chupathingy notes** paragraphs moved to Chupathingy's own
  documentation; notes about one implementation stay out of the spec pages
  ([CONTRIBUTING.md](CONTRIBUTING.md)).
- Removed a stale note in [social/platform.md](social/platform.md): the
  site lists `dreamcast` (22) now.
- The social pages' implementation notes (chat, clans, friends, invites,
  parties, presence, voice) moved out too. The game's went to Chupathingy's
  `docs/delta-implementation.md`; the site's went to the site's own docs.
  Two sentences that are about the spec stay as plain text: the legacy chat
  entries' source ([social/chat.md](social/chat.md)) and what "ranks" means
  ([social/clans.md](social/clans.md)).
- The registry belongs to this repository: numbers by pull request,
  approved by the spec's maintainers, never reused; `chupa-*` wire IDs stay
  Chupathingy's ([CONTRIBUTING.md](CONTRIBUTING.md#numbers)).
- `server_badge` (16): built, keys not issued. `mcc_maps` (24): a room-wide
  content gate plus HOST_NUMBER, with no map identity on the wire.
- Network versions 43 and 44 say who announces them; 44 is announced through
  the signed table (Chupathingy's built-in number is 32).
- The Dreamcast's (22) policy row in [peer.md](peer.md#platform-policy).
- New registry sections for numbers that were only in the pages or the code:
  platform policy, platform key flags, messages, map families, host rules
  flags, game modes, permissions, device certificate flags and
  capabilities, report reasons, moderation actions and labels. Platform
  statuses say "in use" rather than "ours".
- The reference client has `DREF_CAP_LOBBY_READY` (26).

## 2026-11-16

- The spec moved here from the `docs/delta/` folder of
  [ChupathingyCE/chupathingyce](https://github.com/ChupathingyCE/chupathingyce),
  with its history, back to its first page (`docs/network-versioning.md`,
  then `docs/delta.md`, 2026-10-05). It is given to the wider community
  under CC BY 4.0.
- The reference client moved here too, into [reference/](reference/), and
  is now MIT.
- Added the federation proposal ([federation.md](federation.md)).
- The example advertisement in [ports.md](ports.md) is 26 bytes, as
  `conformance.py` expects (it had one byte too many).
- Links into the game's repository are now full URLs, and notes about
  Chupathingy's own implementation are marked **Chupathingy notes**.
- Added [CONTRIBUTING.md](CONTRIBUTING.md) and [MAINTAINERS.md](MAINTAINERS.md).
- Added Delta Social ([social/](social/README.md), draft): friends,
  presence, invites, parties, party chat, chat, voice, clans, platforms and
  moderation.
