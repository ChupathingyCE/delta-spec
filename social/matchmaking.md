# Matchmaking

**Status: in use.** Chupathingy's network runs it for Halo 1 (since
2026-12-09), Halo 2 and Halo 3 (since 2026-12-25), one pool of servers per
title. Open for comment: timeouts may still change, and nothing here rates
players yet.

Pick a playlist, wait in its queue alone or with your party, and the network
puts a game together and sends everyone to a server. A network that runs
matchmaking keeps a pool of dedicated servers for it. Players without an
account can play too (guests); verified names still show for players who
have them.

This page covers what another client, server or network needs to take
part: the playlists, the requests a client makes, what a server is told,
the ticket a player shows, and the result a server sends back. How a
network groups players (thresholds, regions, later skill) is its own
choice.

## Playlists

A network publishes its matchmaking playlists. Each has:

| Field | What it is |
| --- | --- |
| `id` | short name: `team_slayer` |
| `name` | what players see: "Team Slayer" |
| `teams` | 2 for team games, 0 for free for all |
| `min_players`, `max_players` | a game starts with at least the first, fills up to the second |
| `largest_party` | the biggest party that may queue |
| `title` | the game it is for ([registry.md](../registry.md#titles)); none is Halo 1 |
| `category` | optional: `ranked` or `social`, shown to the game as it is |
| `needs` | optional: a map set every player must have (below) |
| `bots_after` | optional: seconds before a short match starts with bots (below; 25 unless it says, 0 never) |
| entries | map and game type pairs, weighted, that the network picks from. An entry may say its own `needs`, its `min_players` (players and bots together: an entry needing more is not picked for a smaller match) and `skip_after_veto` (kept for a veto, which isn't built yet) |

A game keeps at most 8 playlists of a title, and a match never holds more
than 16 players for now.

### Titles

Every playlist is one title's, and each title has its own list and its own
pool. A copy is shown and searches only its own title's playlists (the
`title` it says; a copy that says none is Halo 1's). A party searches only
when every member last said the playlist's title. No match mixes titles,
and a pool server is offered only the playlists it names.

### Map sets

A playlist or an entry may need a set of maps or files past the ones every
copy has. A copy says the sets it has (`has`, at most 8 short names, never
map names); a copy that never said is taken for the Xbox maps alone.

| Set | What it is |
| --- | --- |
| `xbox` | Halo 1: the Xbox's maps (every copy). Halo 2: the Xbox disc's files |
| `ce` | Halo 1: Custom Edition's stock multiplayer maps |
| `mcc` | Halo 2 and Halo 3: MCC's files |
| `xbox360` | Halo 3: the Xbox 360 disc's files |

An entry is played only when every player of the match has its set. A
search for a playlist none of whose entries the party can play is refused
(`needs_maps`), and a copy that says `has` is not shown a playlist it can't
play, so it doesn't push out one it can. A Halo 2 or Halo 3 copy has one
set of files, and a pool server that says its set (`files`) is given only
that set's playlists.

## The client

`GET /v1/match[?title=halo2][&has=xbox,ce]` answers `{"playlists": [{"id",
"name", "teams", "min_players", "max_players", "largest_party", "title",
"category"?, "needs"?, "searching"}], "ticket_key"}`. `searching` is a count of players searching that playlist,
never names. A network without matchmaking answers 404, and the client
shows no matchmaking.

`POST /v1/match`, signed in the way the network's party requests are (a
player key or a device token; a copy with no account is a guest), with
`{"action", "playlist"?, "players"?, "match"?, "title"?, "has"?,
"regions"?}`:

| Action | What it does |
| --- | --- |
| `""` | a poll: the client asks every 3 seconds while searching or matched |
| `search` | the party's leader (or a player alone) queues for `playlist` |
| `cancel` | the leader leaves the queue (also after players were grouped, as long as this machine wasn't shown `found`: the others go back in at the front). After this machine was shown `found`, any member's cancel is a dodge |
| `joined` | the client is in the server's game (`match`: its ID) |
| `failed` | the client could not reach the server (`match`), after it was shown `found`: kept with that player, and the match is called off and its players go back in the queue, at the front. A network may limit how often one player's `failed` calls a match off (Chupathingy's: twice an hour; past that it is only kept) |

`players` is how many players play on that machine (split screen, 1 to 4),
never the party's size: the network counts a party from its members. The
client sends it with each request.

A **dodge** is a cancel after the network showed that machine the game
found (`found` in an answer to it), and before the game is played. It is
kept with that player alone; their party goes idle and the others go back
in the queue at the front. A cancel before that is no dodge.

The network gives a match a server only while every machine in it keeps
asking (Chupathingy: each within 10 seconds), and calls off a grouped
match that no server took in a while (Chupathingy: 60 seconds), its players
back in the queue at the front with the time they had. Neither marks
anyone. A network limits requests and searches per address as it does
for its other requests, and keeps nothing of the address.

The answer has `state`:

- `idle`: not searching.
- `searching`, with `search: {"playlist", "seconds", "leader",
  "searching"}`, and `"server": "looking"` once players are grouped but no
  server is free yet.
- `found`, with `found: {"match", "playlist", "map", "game_type", "team",
  "join", "ticket", "expires"}`. `join` is the server's private invite
  (`halo://join/...`), `ticket` this machine's ticket as hex. The client
  joins through the invite and shows the server its ticket. `found` stays
  while the match is played, so a dropped player can come back: while the
  match is on and the player is in it, the network makes the ticket again
  on a poll before it runs out (Chupathingy: 40 seconds before its 120),
  and the client shows the server the newest.
- `no_game`: nothing was found in 10 minutes.

A refusal is `{"error", "reason"}`, `reason` one of `leader`, `party_size`,
`playlist`, `title`, `needs_maps`, `banned`, `standing`, `busy`, `bad`,
`off`.

### Bots

When too few search for a while (the playlist's `bots_after`), the network
starts the match with whoever is searching and asks the server for bots: at
most 3 for each player, the whole game never past the playlist's
`max_players`. Only a server whose status says `"bots": true` gets such a
match. Bots need no ticket, never take a reserved player's place, leave
with the player they came for, and are never in the result. A player who
searches after a match formed goes into the next one.

### Standing

A network may keep players with an open play or matchmaking ban out of the
queue (`banned`), and a playlist may say `"ranked": true` to take only
profiles in good standing (`standing`: a profile with a confirmed email,
two-step sign-in and no open ban). Social playlists stay open to guests.

A network may give older profiles time to add the email and two-step. On
Chupathingy's network, a profile made before 2026-12-31 (UTC) plays ranked
without them for 30 days, if it has no open ban; its standing says when
that ends (`grace_ends`).

## The server

A pool server is linked to its network over Delta Control
([control.md](../control.md)) and is on no list. **The network chooses its
pool**: its admins put a linked server in it. A server says it runs in
matchmaking mode, but that never puts it in the pool: a network leaves
alone a linked server in matchmaking mode that it didn't put there. Its
status adds `match:
{"state", "playlists", "files"?, "bots"?, "id"?, "invite"?, "arrived"?,
"refused"?, "result"?}`, `state` one of `idle`, `reserved`, `waiting`, `playing`,
`done`.

The network's answer adds `match: {"id", "playlist", "map", "game_type",
"teams", "min_players", "bots"?, "expires", "now", "ticket_key", "players":
[{"account", "slot", "team", "players", "kind"}]}` for an idle server,
`match_cancel` (an ID) to call off a match that hasn't started, and
`match_done` (an ID) once it has the result. `now` is the network's clock
(Unix seconds) when it answered: the server checks the tickets' times by
it, so a server whose clock is off still takes them (and says so in its
log). `kind` is `profile` or `guest`. Both are optional: without them, a
server checks by its own clock and treats every slot as a guest's.

- The server makes a fresh invite for each match and reports it in
  `invite`. Only the match's players are given it.
- It lets in only machines that show a good ticket, and puts their players
  on the ticket's team. A good ticket is always looked at first. A machine
  without one is dropped: within 10 seconds of joining while the match
  waits for its players, within 3 seconds while the game is played,
  within 5 seconds while it is full with reserved places still open (a
  match player may be waiting for that room), and at once when the game
  is full and machines without a ticket would push out a reserved player.
  A profile's slot takes only a machine whose first player is verified
  (Delta Peer's `identity`, a bound proof) as that account; the server
  waits well past Delta Peer's proof gap for it (Chupathingy: 30 seconds),
  and drops a machine still waiting for its proof once another machine
  takes the slot. A machine dropped before in this match for no ticket or
  no proof (showing none, not verified as its ticket's account, or
  verified as another) gets 2 seconds for a ticket and 12 for a proof when
  it comes back. A failed check or a taken slot is not held against it.
- The client sends its ticket at once, again every half second three
  times, then every 3 seconds, so a lost one comes again well inside the
  server's shortest wait.
- Each player's numbers are kept with the slot their machine was let in
  to, so two who quit, or one who quit and came back, are never counted
  for another account.
- It starts once every reserved machine is in, or after 45 seconds with at
  least `min_players`. With fewer, the match ends unplayed and its players
  go back in the queue.
- A server that stops polling for 15 seconds is taken as gone: the network
  calls off its match and puts its players back in the queue.

## The ticket

Shown by the client over Delta Peer: capability 29 `match_ticket`, message
43 MATCH_TICKET ([peer.md](../peer.md)). 128 bytes, little-endian:

| Offset | Size | Field |
| --- | --- | --- |
| 0 | 4 | magic `CMTK` |
| 4 | 1 | format, 1 |
| 5 | 1 | players on the machine, 1 to 4 |
| 6 | 1 | team: 0 red, 1 blue, 255 none |
| 7 | 1 | slot: the machine's place in the match, 0 to 15 |
| 8 | 4 | issued, Unix seconds |
| 12 | 4 | expires, Unix seconds |
| 16 | 16 | the match's ID |
| 32 | 8 | the server's ID |
| 40 | 16 | account: the player's account ID, or for a guest the copy's own ID |
| 56 | 8 | key ID: the first 8 bytes of SHA-256 of the ticket key |
| 64 | 64 | Ed25519 signature by the ticket key of `delta match ticket v1\n` and bytes 0 to 63 |

A server takes a ticket that verifies with the match's `ticket_key`, names
its current match and itself, has not expired (by the network's clock, 30
seconds to spare), and whose slot and account are on the reservation with
at least the machine's players. One machine holds a slot at a time; the
same account may come back into its slot, with the fresh ticket the
network gave it while the match is on (a ticket lives 120 seconds; a
player who drops longer than that comes back on a newer one).

A ticket is a bearer token for one place in one match. It says nothing
about a name: verified names come from Delta Peer's `identity`, which is
why a profile's slot also needs the machine verified as its account.

## The result

The server keeps the result in its status until `match_done`:

```json
{"id": "...", "completed": true, "seconds": 600, "team_scores": [50, 47],
 "players": [{"account": "...", "slot": 0, "team": 0, "score": 12,
              "kills": 12, "deaths": 7, "quit": false}]}
```

A player who never came is listed with `"arrived": false`, and with
`"no_show": true` only when the server waited the whole 45 seconds for
them, and never when their own place stayed open while the game was full
(and not crowded) for 15 seconds in all during that wait: that player may
have found no room, while the others who didn't come are still no-shows.
That is the only way a player is a no-show. A match called off
because a server went away marks nobody; one called off because a player
couldn't reach it marks only that player's `failed` (no dodge or no-show
for anyone).
`completed: false` comes with a `reason` (`no_players`). Networks keep
results with the players' accounts or guest IDs, the playlist, the teams,
scores, and quit, dodge, no-show and couldn't-reach flags, so skill
ratings can be worked out later. Nothing on
this page rates or ranks players yet.

## Privacy

No addresses anywhere: the network learns accounts and an invite, never
where a player or a server is. The queue shows counts, never strangers'
names.
