# Delta services

Delta is one network for every game. Each online feature is one
**service**, and each game reaches it through a thin adapter of its own.
A player's one Delta profile is their account in every game: no game asks
for an account of its own.

Every record a service keeps or sends (a listed game, an invite, presence,
a party's go, a report, a playlist) carries the game's **title**
([registry.md](registry.md#titles)). A record that says no title is Halo
1's, so every older build and record keeps working as it did.

## The services

The numbers and keys are fixed. "Chupathingy's network" is where each one
stands on that network today; another node says its own at `/v1/services`.

| # | Key | Service | Chupathingy's network |
| --- | --- | --- | --- |
| 1 | `titles` | Titles: numbers, names, what each can do | live |
| 2 | `identity` | Identity: one profile, a 64-bit player ID, the Delta Tag as the gamertag, split-screen guests ([link.md](link.md)) | live |
| 3 | `sessions` | Sessions and the game list: a game's record (title, slots, privacy), its join link ([list.md](list.md)) | partial: matchmade sessions come with playlists |
| 4 | `content` | Content checks before a join | partial: Halo 2 and Halo 3 check the host's files; map sets per title are coming |
| 5 | `presence` | Presence: the title, what you're doing, the game if it can be joined ([social/presence.md](social/presence.md)) | live |
| 6 | `social` | Friends, requests, blocks, invites, parties ([social/](social/README.md)) | live |
| 7 | `config_files` | Game files: signed per title, language and version ([below](#game-files)) | partial: no set published yet |
| 8 | `playlists` | Playlists and matchmaking ([social/matchmaking.md](social/matchmaking.md)) | partial: live for Halo 1, Halo 2 and Halo 3 |
| 9 | `stats` | Stats and carnage reports ([stats.md](stats.md)) | partial: per-title records are coming |
| 10 | `ratings` | Ranks and ratings | planned |
| 11 | `bans` | Network-wide matchmaking bans, with reason texts | planned (servers keep their own bans) |
| 12 | `inbox` | Messages: friend requests, game invites, party invites and clan recruits in one list | partial: text only |
| 13 | `file_share` | File share: films, clips, screenshots, variants, Forge layouts | planned |
| 14 | `achievements` | Achievements as per-title badges | planned |

Not planned: arbitration (hosts report results), a separate NAT service
(the internet tunnel reaches every peer), host migration for dedicated
servers.

## The services list

A node says which services it runs at `GET /v1/services`:

```json
{"version": 1,
 "services": [{"number": 1, "key": "titles", "name": "Titles", "status": "live", "paths": []},
              {"number": 10, "key": "ratings", "name": "Ranks", "status": "planned",
               "paths": ["/v1/ratings"], "not_yet": "Ranks are coming."}]}
```

`number` and `key` are the table above; `status` is `live`, `partial` or
`planned`; `not_yet` is there only for a service that isn't live. A path
of a planned service (and anything under it) answers 501 with
`{"error": "<the not_yet line>", "reason": "not_yet", "service": "<key>"}`,
so a client can tell "not here yet" from a wrong path (404). `version`
changes only if the shape does; new members may be added, and readers
skip what they don't know.

## Service status

A network may say how its services are doing, for people rather than
games: a page at `/status` and the same data at `GET /status.json`.
Chupathingy's network has both built, checked once a minute, and puts
them up with its new site.

```json
{"version": 1, "updated": 1798416000, "overall": "normal",
 "days": ["2026-12-26", "2026-12-27"],
 "groups": [{"name": "Matchmaking", "state": "up", "uptime": [null, 99.9],
             "services": [{"name": "Halo 2 matchmaking", "state": "up", "uptime": [null, 99.9]}]}],
 "outages": [{"service": "Halo 2 matchmaking", "group": "Matchmaking",
              "start": 1798400000, "end": 1798400300, "minutes": 5}],
 "maintenance": [{"what": "Server updates", "start": 1798480000, "end": 1798487200, "state": "upcoming"}],
 "imported": [{"day": "2026-12-26", "source": "analytics"}]}
```

- Times are Unix seconds. `days` holds up to 90 of the network's own
  calendar days (Chupathingy's are US Eastern), oldest first, and every
  `uptime` row has one number per day: the percent of that day's checked
  minutes the service was up, or `null` for a day with no data.
- `state` is `up`, `down`, `maintenance` or `not watched`. A group takes
  its worst service's state. `overall` is `down` if any group is down,
  `maintenance` if any group or window is, else `normal`.
- An outage's `end` is `null` while it lasts. A maintenance window is
  `upcoming`, `ongoing` or `done`.
- `imported` names days whose numbers came from records kept before the
  checks began, and where from (`analytics`: Chupathingy's game list and
  game reports, before 2026-12-27). Other days are from the checks.
- Names are public names only. A status file never carries a host name,
  an address, a port or anything else about where a service runs.
- `version` changes only if the shape does. Readers skip members they
  don't know. Chupathingy's is cached for 30 seconds.

## Identity in Halo 2 and Halo 3

- **Player ID:** the first 8 bytes of the copy's public player ID, its top
  two bits clear: the same in every game and every run.
- **Gamertag:** the profile's Delta Tag, cut to the game's 15 characters, in
  characters its menus can draw. A copy with no profile shows its game
  profile's name.
- **Guests:** the other players on one machine. Guest 1 to 3 has the
  signed-in player's ID with its number in the top two bits, and keeps
  their own name.

## Content checks

A Halo 2 or Halo 3 host sends its map's identity in the game record's map
version: which files it has (the Xbox's, MCC's or the Xbox 360's) and a
digest of the map and of shared.map. A joining copy with other files is
told before the game starts, in one line ("This server uses MCC's Halo 2
files. Yours are the Xbox files."). A host that sends none is checked for
nothing, and older copies ignore it.

## Game files

News, tips, network settings, playlists and ban texts, per title and
language, the way a game gets the signed legacy table: one signed
document, checked against the network's keys, with a serial that only
goes up. Status: built in the game and on the site; no set has been
published yet, so a game uses its built-in defaults.

Per title and language, a manifest, its signature and its files:

    GET /v1/files/<title>/<language>/manifest.json
    GET /v1/files/<title>/<language>/manifest.json.sig
    GET /v1/files/<title>/<language>/<name>

`<title>` is the title key (`halo1`, `halo2`, `halo3`); `<language>` a
two-letter code, `en` always present (a copy asks for its own and falls
back to `en`). The manifest:

```json
{"version": 1, "title": "halo2", "language": "en", "serial": 42,
 "files": [{"kind": "motd", "name": "motd.txt", "size": 812,
            "sha256": "<64 lowercase hex digits>"}]}
```

- **Signature.** `manifest.json.sig` is the legacy table's `.sig` format:
  the Ed25519 signature as 128 lowercase hexadecimal digits and a line
  feed. The signed message is `chupathingy-game-files 1\n` followed by the
  manifest's exact bytes (a prefix of its own, as playlist map sets have,
  so a signature for one kind of document is never taken for another).
  The keys are the legacy table's: primary and recovery.
- **Serial and epochs.** `serial` is a whole number that goes up with
  every change; a copy keeps the last manifest it verified and takes a new
  one only with a higher serial. Its top byte is the epoch, with the
  table's rule ([versioning.md](versioning.md#epochs)): each key signs
  epochs up to its own last one, the primary key's 0 and the recovery
  key's 255; a manifest past its key's last epoch is dropped whole.
- **Names.** Each kind has one name: `motd` is `motd.txt` (the message of
  the day, first line its title), `tips` is `tips.txt` (a tip a line),
  `network` is `network.json` (network settings), `playlists` is
  `playlists.json`, `playlist_descriptions` is
  `playlist_descriptions.json`, `game_sets` is `game_sets.json`,
  `ban_texts` is `ban_texts.json` (reason number to text). A kind a copy
  doesn't know is skipped. The JSON kinds' contents are each title's own
  and are written down when that title's reader is built.
- **Text.** Every file and the manifest are UTF-8, lines ending in a line
  feed, no byte order mark.
- **Limits.** The manifest at most 16 KiB, at most 32 files, a file at
  most 256 KiB, a set (one title and language) at most 1 MiB in all.
  Anything past a limit is refused, not cut.
- **Checks.** The files themselves aren't signed: each is checked against
  its `size` and `sha256` in the verified manifest. Signatures and digests
  are checked over the bytes as fetched; nothing is parsed and written
  out again before it is checked.
- **Falling back.** A file missing or not matching, or no verified
  manifest at all: the copy uses the last verified files it has, else its
  built-in defaults. Nothing it can't verify is ever used.
- The per-player and per-machine standing files are not in the manifest:
  they need the player's sign-in and come with the bans service.

A node that doesn't serve these answers 501 at `/v1/files`, as above.

## On the wire

Everything here is additive. No Delta Peer message or capability bit is
added for titles or services: the title rides in fields older readers
already skip ([registry.md](registry.md#titles)). A Halo 1 request is
byte for byte what it was.
