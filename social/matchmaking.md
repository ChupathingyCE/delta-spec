# Matchmaking

**Status: proposal.** Built in Chupathingy behind flags, not released. Open
for comment: numbers, names and timeouts may change before it's adopted.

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
| entries | map and game type pairs, weighted, that the network picks from |

## The client

`GET /v1/match` answers `{"playlists": [{"id", "name", "teams",
"min_players", "max_players", "largest_party", "searching"}],
"ticket_key"}`. `searching` is a count of players searching that playlist,
never names. A network without matchmaking answers 404, and the client
shows no matchmaking.

`POST /v1/match`, signed in the way the network's party requests are (a
player key or a device token; a copy with no account is a guest), with
`{"action", "playlist"?, "players"?, "match"?}`:

| Action | What it does |
| --- | --- |
| `""` | a poll: the client asks every 3 seconds while searching or matched |
| `search` | the party's leader (or a player alone) queues for `playlist` |
| `cancel` | the leader leaves the queue. After a game was found, any member's cancel is a dodge |
| `joined` | the client is in the server's game (`match`: its ID) |
| `failed` | the client could not reach the server (`match`): the match is called off and its players go back in the queue, at the front |

`players` is how many players play on that machine (split screen, 1 to 4);
the client sends it with each request.

The answer has `state`:

- `idle`: not searching.
- `searching`, with `search: {"playlist", "seconds", "leader",
  "searching"}`, and `"server": "looking"` once players are grouped but no
  server is free yet.
- `found`, with `found: {"match", "playlist", "map", "game_type", "team",
  "join", "ticket", "expires"}`. `join` is the server's private invite
  (`halo://join/...`), `ticket` this machine's ticket as hex. The client
  joins through the invite and shows the server its ticket. `found` stays
  while the match is played, so a dropped player can come back.
- `no_game`: nothing was found in 10 minutes.

A refusal is `{"error", "reason"}`, `reason` one of `leader`, `party_size`,
`playlist`, `busy`, `off`.

## The server

A pool server is linked to its network over Delta Control
([control.md](../control.md)) and is on no list. Its status adds `match:
{"state", "playlists", "id"?, "invite"?, "arrived"?, "refused"?,
"result"?}`, `state` one of `idle`, `reserved`, `waiting`, `playing`,
`done`.

The network's answer adds `match: {"id", "playlist", "map", "game_type",
"teams", "min_players", "expires", "ticket_key", "players": [{"account",
"slot", "team", "players"}]}` for an idle server, `match_cancel` (an ID)
to call off a match that hasn't started, and `match_done` (an ID) once it
has the result.

- The server makes a fresh invite for each match and reports it in
  `invite`. Only the match's players are given it.
- It lets in only machines that show a good ticket within 20 seconds, and
  puts their players on the ticket's team.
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
its current match and itself, has not expired, and whose slot and account
are on the reservation with at least the machine's players. One machine
holds a slot at a time; the same account may come back into its slot.

A ticket is a bearer token for one place in one match. It says nothing
about a name: verified names come from Delta Peer's `identity`.

## The result

The server keeps the result in its status until `match_done`:

```json
{"id": "...", "completed": true, "seconds": 600, "team_scores": [50, 47],
 "players": [{"account": "...", "slot": 0, "team": 0, "score": 12,
              "kills": 12, "deaths": 7, "quit": false}]}
```

A player who never came is listed with `"arrived": false`. `completed:
false` comes with a `reason` (`no_players`). Networks keep results with
the players' accounts or guest IDs, the playlist, the teams, scores, and
quit and dodge flags, so skill ratings can be worked out later. Nothing in
this proposal rates or ranks players yet.

## Privacy

No addresses anywhere: the network learns accounts and an invite, never
where a player or a server is. The queue shows counts, never strangers'
names.
