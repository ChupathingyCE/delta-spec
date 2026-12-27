# Compatibility

What works where on Chupathingy's network with its 0.9.3a builds (out
2026-12-29; Halo 2's and Halo 3's Delta menus are new in it). Another implementation fills in its own column of
these tables. Status words: **Shipped** is in a release, **In testing** is
built and being tested, **Planned** is designed, not built.

## Delta features by title

| Feature | Halo 1 | Halo 2 | Halo 3 |
| --- | --- | --- | --- |
| Game list | yes, Legacy games included | yes, its own list | yes, its own list |
| One Delta profile, Delta Tag as the name | yes | yes (the gamertag) | yes (the gamertag) |
| Verified names in games | yes | yes, in the lobby | planned |
| Friends, invites, presence | yes | yes, in its own FRIENDS menu | yes, in the Delta Guide |
| Parties | yes | yes (the squad lobby is a party) | Delta Guide only; its lobby as a party is planned |
| Matchmaking | yes | yes | yes |
| Messages and clans | clans in the Delta Guide | yes, in its own menus | planned |
| Voice | team, proximity, everyone, party | GAME (Halo 2's own rules) and party | planned |
| Carnage reports and stats | yes | yes, with full title results | yes, with title results (Halo 3's own statistics later) |
| Looks kept on the profile | planned (colors) | yes | yes |
| Nameplates | | yes | Xbox 360 files only |
| Content check before a join | its maps, as always | yes | yes |
| Signed game files (news, tips) | built, nothing published yet | built, nothing published yet | built, nothing published yet |

## File sets

Halo 2 and Halo 3 play one set of files a copy, and their lists and
playlists keep each set apart ([social/matchmaking.md](social/matchmaking.md#map-sets)).

| Title | Set | Game list | Matchmaking |
| --- | --- | --- | --- |
| Halo 1 | `xbox` (the Xbox maps) | yes | yes |
| Halo 1 | `ce` (Custom Edition's stock maps) | yes | yes, for playlists that need them |
| Halo 1 | MCC's Halo 1 maps | yes | no |
| Halo 2 | `mcc` | yes | yes |
| Halo 2 | `xbox` (the Xbox disc) | yes | in testing (0.9.3a) |
| Halo 3 | `mcc` | yes | yes |
| Halo 3 | `xbox360` (the Xbox 360 disc) | yes | in testing (0.9.3a) |

## Legacy players (OpenCE 44, 45, 46)

Halo 1's Legacy compatibility is the one promise that never changes: a
Delta build plays with OpenCE's builds of network versions 44, 45 and 46,
both ways ([versioning.md](versioning.md#legacy-compatibility)). Halo 2 and
Halo 3 have their own protocols and no Legacy side.

| | A Legacy player on a Delta host | A Delta player on a Legacy host |
| --- | --- | --- |
| Join and play | yes | yes |
| Network version | the host announces 44; 45 and 46 joiners play | 44, 45 and 46 hosts |
| OpenCE's game types (SWAT, Hardcore, Gun Game, Infection) | yes, by their rules | yes, by their rules |
| 45's join features (enemy vehicle entry) | yes, when the host turns it on | yes, when the host turns it on |
| Game chat | yes | yes |
| Delta's extras (Delta chat, voice, verified names, marks, reports, lobby ready, team changes) | no: they see plain names and the game's own chat | no: none of them run there |
| Matchmaking | no: pool servers take only matched players | no |
| Server moderation (kicks, bans) | yes, the server's own | the host's own |
| MCC maps | 44 hosts; MCC map packages are declined, never sent | the Workshop instead of a package offer |
| Seeing each other's games | yes, in each other's lists | yes |

A Legacy player loses nothing by playing on a Delta host, and a machine
without Delta never sees a Delta byte.

## Other ports

Any port that speaks the game protocol plays with everyone; Delta is
optional on top ([ports.md](ports.md)). Consoles join with their platform
key, and hosts keep games to their limits ([peer.md](peer.md#platform-policy)).
