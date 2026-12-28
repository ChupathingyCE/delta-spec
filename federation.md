# Federation

**Status: draft.** The name check (roots.json, the signed list of networks,
the offline check) and the node-to-node core (node certificates, signed
requests, remote players under local IDs) are built and tested in
[delta-server](https://github.com/ChupathingyCE/delta-server), and friends,
presence and bans have been tested over HTTPS between two test networks on
separate domains, each with its own roots and node certificate. No game
plays across networks yet. Parts marked **Planned** are designed, not built. Comments are
welcome on the issue tracker.

Delta is the name of the shared spec. Chupathingy is one implementation of
it, and the network its site runs is one network among others.

| Piece | Status |
| --- | --- |
| `handle:domain` names, roots.json, the signed list of networks, the offline check | built (delta-server), not served by a live network yet |
| Node certificates (CNOD), `node.json`, signed node requests | built; tested between two test networks |
| Remote players under local IDs | built and tested |
| Qualified IDs for clans, servers, games, files, bans, reports | designed; the rule applies to new data now |
| Network marks in games, network tabs in lists, mixed-network games | Planned |
| Friend requests and accepts, friends-only presence, bans kept per network | tested between two test networks |
| Invites, parties and messages between networks | Planned |
| Games reading qualified names; cross-network lists, matchmaking and play | Planned |
| Reputation, graduated steps, shared blocklists, probation | Planned |
| Node revocation list | Planned |
| Donated matchmaking servers, on any network | Planned, February-March |

## The idea

Today there is one network, Chupathingy's: its site issues the
certificates that prove a player's name ([link.md](link.md#device-identity)). That works, but
it means every port, fork or community that wants verified names, friends or
profiles has to rely on one project's servers.

Federation removes that. Like email, each community can run its own
network, and the networks work together:

- **Your network, your accounts.** A project runs its own site, its own
  sign-in and its own moderation. Nobody else gets access to its servers,
  its database or its players' data.
- **One player base.** A player from any network can join any game, and the
  game can check that player's name, whichever network issued it.
- **No live calls between networks.** Checking a name never contacts the
  other network. If a network goes down, its players keep playing; they
  only stop getting new certificates until it's back.
- **Optional for everyone.** A game, a port or a server that doesn't take
  part loses nothing. The legacy game protocol stays the common ground, as
  everywhere in the spec.

## Names

A name is a handle plus the network that issued it:

```
handle:domain
milenko:chupathingy.org
someone:example.org
```

- The handle follows today's rules (lowercase `a-z 0-9 _ -`, 3 to 20
  characters, [link.md](link.md)).
- The domain is the network's own: the one whose root keys signed the
  player's issuer certificate ([link.md](link.md#networks) has the rules
  for a domain).
- Two networks can each have a `milenko`. They're different players, and
  the domain keeps them apart. A player's account is the pair of the
  domain and the account ID, never the account ID alone.
- Typed in (to find or add a player), a name is read in any capitals, and
  a handle alone means the reader's own network.
- **What shows.** A game shows its own network's players as today, by
  name alone, and every other network's verified players with that
  network's mark beside the name ([Network marks](#network-marks)); their
  card and Add Friend show the full `Name:domain` (the handle in the
  player's own capitals, the domain in lowercase), so a familiar name never
  hides where it came from. A game's own network is the one its copy signs
  in to.
- Certificates issued before federation read as `chupathingy.org`, the
  network whose root keys signed them. No certificate changes.

## How a name is checked

Each network uses the same chain the spec already defines
([link.md](link.md#device-identity)), with its own keys:

1. **Root keys** (a primary and a recovery key), kept offline by the network.
   They sign the network's **issuer certificate** (CISS).
2. **The issuer** signs short-lived **device certificates** (CDEV, 7 days on
   desktops) that say "this device's key holds handle X on this network".
3. **A game or server** checks a certificate offline: the issuer certificate
   must be signed by a root key it trusts, and the device certificate by
   that issuer, inside its dates. At join, the device proves it holds its
   key by signing a challenge.

Federation adds one thing: **which networks' root keys to trust**, and so
which network a certificate belongs to. The formats are in
[link.md](link.md#networks):

- **Each network publishes its root keys** at
  `https://<domain>/.well-known/open-network/roots.json`, each key with a
  signature that proves the publisher holds it, for that domain.
- **Every game has a list of networks**: each one's domain and root keys.
  The list is a signed document, like the signed table of network versions
  ([versioning.md](versioning.md)), so it can be updated without a new
  release. It has its own signing keys (a primary and a recovery key),
  never the table's. A game gets it from its own network's site and ships with the
  copy it had at release.
- A network asks to be listed by publishing its roots.json and asking the
  list's publisher. Listing means "this network's names are checked",
  nothing more; it gives nobody any access to anyone's servers.
- A game, server or player may also add or remove networks locally (a
  setting), for private or test networks. The game's own network is never
  changed by a list or a setting.
- A game finds a certificate's network by the root key that signed its
  issuer certificate. No root key may belong to two networks.
- Short-lived certificates mean no network has to run an always-on check
  for others: a removed device simply can't renew. Each network publishes
  its own revocation list (CREV) for the rest of a certificate's life.
  Other networks' lists aren't checked in this version: the 7-day device
  certificate is the limit, so a revoked device of another network shows
  as verified until its certificate expires. Checking them is later.

## What each network runs

| Piece | What it does | Required? |
| --- | --- | --- |
| Root keys | sign the issuer certificate; kept offline | yes |
| roots.json | the root keys, published on the network's domain | yes |
| Issuer | signs device certificates and the revocation list | yes |
| Sign-in and profiles | accounts, linking a game copy, handles | yes |
| Game list | its games, in the Delta List format ([list.md](list.md)) | optional |
| List of networks | serves the signed list its games read | optional |
| Stats | reports and service records ([stats.md](stats.md)) | optional |
| Moderation | bans and reports for its own players and servers | its own choice |

A network can be as small as one site and one signer process.
[delta-server](https://github.com/ChupathingyCE/delta-server) (MIT) runs one
from a settings file: its own domain, roots.json, issuer and signer, with
a tool that makes root keys, issuer certificates and signed lists.

## Plain accounts

A network may also run accounts without certificates: IDs alone, with no
root keys and no issuer. Its players sign in, keep a profile and play as
usual. No game can check such a name, so it shows as a plain name, the
same as a player's game name ([Verified names](peer.md#verified-names)).
A name checked against a certificate is a level above it: the game shows
the verified mark beside it. A plain name never shows the mark, and one
that looks like a verified player's handle is masked as for anyone else.

A network can start with plain accounts and add certificates later. Its
players' names gain the mark once it does.

## Between networks

Account marks ([link.md](link.md#device-identity)) are each network's own: a
client draws only its home network's marks as its own and ignores another
network's (or shows them labeled with that network), so one network's
`developer` never reads as another's.

What works across networks once a game reads the list:

- Joining any game, with names checked as above.
- Seeing which network a player belongs to.
- Game lists: a game may read several networks' lists and show them together.

What would come later, network to network, only where both sides agree:

- Friends, invites and parties across networks.
- Shared ban lists: each network decides whose lists it reads, as servers
  already can with shared ban lists ([control.md](control.md)).

Bans, reports and moderation always stay with each network. One network
can't ban another network's player everywhere; a server owner decides who
plays on their server.

## For a port or fork

A port that only wants to play with everyone needs nothing here: the legacy
protocol and Delta Peer already work ([ports.md](ports.md)).

A port or fork that wants its own accounts and verified names:

1. Run an issuer and sign-in (the formats are in [link.md](link.md)).
2. Make root keys, publish them at your domain, and ask to be listed.
3. Your players' names then show and verify in every game that speaks the
   spec, as `handle:yourdomain`.

Today, before federation exists, a port can register an app and sign its
players in with Chupathingy's network ([clients.md](clients.md)).

## Nodes

A **network** is a domain. It owns its root keys (in its roots.json and the
signed list of networks). A **node** runs a network's services, and the
network's roots vouch for it with a node certificate. Players live on their
home node; other nodes keep them under local IDs of their own. Nodes call
each other with signed requests. Games check everything offline against
the list of networks, so play never waits on a call between networks.

Federation is closed by default: a node talks only to networks on the list,
plus local additions it chooses. Each network keeps its own root keys; the
list admits them, each scoped to its own domain. A list's maintainers can
also hold the roots for a community that asks them to.

### Node certificates (CNOD)

Format 1, 148 + D bytes, little-endian:

| Offset | Size | Field |
| --- | --- | --- |
| 0 | 4 | magic `CNOD` |
| 4 | 1 | format, 1 |
| 5 | 1 | domain length D, 4 to 63 |
| 6 | 1 | flags: 0x01 its issuer may sign device certificates |
| 7 | 1 | the network mark's glyph ([below](#network-marks)); 0 none |
| 8 | 4 | valid from, Unix seconds |
| 12 | 4 | valid until, at most 120 days later |
| 16 | 3 | the mark's color: red, green, blue |
| 19 | 1 | reserved, 0 |
| 20 | 32 | the node key: it signs the node's requests |
| 52 | 32 | the issuer key: it signs the domain's device certificates |
| 84 | D | the domain, lowercase |
| 84 + D | 64 | Ed25519 signature by a root key of `delta node cert v1\n` + the bytes before it |

- It is checked against **its own domain's** root keys alone. Roots are
  never pooled, so one network's keys can't vouch for another network's
  node.
- The node key and the issuer key must differ, and neither may be of small
  order. It must be inside its dates (with the device certificates' few
  minutes of grace) and last no more than 120 days.
- A domain for a node is 4 to 63 characters of lowercase labels (letters,
  digits, hyphens), two labels or more, the last not all digits, so a full
  name fits in 84 bytes. An unknown format is refused, unknown flags are
  ignored, an unknown glyph is refused.
- A node publishes it at `https://<domain>/.well-known/open-network/node.json`,
  beside roots.json: `{"domain", "cert" (hex), "services"?}`, where
  `services` is the base address of the node's services list. A network
  that runs its node on another host points there from this file.

### Signed requests

Every request from one node to another carries:

```
Delta-Node: <the sender's domain>
Delta-Date: <Unix seconds>
Delta-Nonce: <32 lowercase hex digits, used once>
Delta-Signature: <128 lowercase hex digits>
```

The signature is the sender's node key over `delta node request v1\n`
followed by these, one per line with no line feed after the last: the
method in capitals, the receiving domain, the path and query, the date,
the nonce, and the body's SHA-256 in lowercase hex.

The receiver checks that the sender's domain is on its list and that its
node certificate is good, that the request was signed for the receiver
itself (so it can't be passed on to a third node), that the date is within
300 seconds of its own clock, and that it hasn't seen the nonce from that
sender in that time. Only then does it believe the sender's domain, and
only from the certificate, never from the body. It fetches an unknown
sender's certificate at most once a minute, and only for listed domains.

### Remote players and qualified IDs

- A node keeps each remote player (their domain and their own ID) under a
  random local ID of its own making. Every store keyed on a player ID
  (friends, blocks, bans, reports, matchmaking records) takes them
  unchanged, and no remote node can pick an ID that lands on a local
  player.
- Anything else that crosses nodes is qualified the same way:
  `<id>:<domain>` for a clan, a server, a game, a file, a ban or a report,
  the domain being where it was made. Parse at the **first** colon: a
  local name or ID never has one, so a bare one is the home network's.
- Data from before federation needs no change: no domain means home.

### What crosses, what stays

| | Between nodes | Stays home |
| --- | --- | --- |
| Identity | names and certificates (offline); a profile card when asked | accounts, email, two-step, devices, sessions |
| Friends | requests and accepts, each side keeping its own row | blocks (a request to someone who blocks you is kept silently); declines are silent |
| Presence | asked by a friend's node, for that one viewer; the player's node decides each time | everything else |
| Invites, parties | events to the friend's node; a party belongs to its leader's node | |
| Messages | text between friends, filtered on both sides | reports of messages |
| Stats | a mixed game's lines go to each player's home network, signed | records, ranks and leaderboards: each network its own |
| Bans | nothing, unless a node subscribes to another's signed list | bans, appeals, the audit |

A stranger, an offline friend, someone who appears offline and a name that
isn't anyone's all get the same answer. A lookup never creates a remote
record. No address ever crosses nodes. Tested between two test
networks: names and certificates, friends, presence and bans staying
home. **Planned:** invites, parties, messages and stats across networks.

## In games (Planned)

### Network marks

- Your own network's players show exactly as today. A player from another
  network shows with that network's **mark**: one glyph cell beside the
  name (scoreboard, lobby, killfeed, chat, over-head names, carnage
  report), never characters of the name, so it fits every title's name
  limit. Their card and Add Friend show the full `handle:domain`.
- The mark comes from the network's node certificate: a glyph from a fixed
  set and a color. The glyphs, by number: 0 none, 1 delta, 2 circle,
  3 square, 4 diamond, 5 triangle, 6 star, 7 hex. Glyph 1, the Delta mark,
  belongs to `chupathingy.org` and its subdomains whoever signs. A list
  refuses a glyph and color too close to a listed network's.
- A network that isn't on the list gets the plain unverified mark.

### Lists and mixed games

- A game list may read several networks' lists, one tab each plus ALL,
  with the mark on every row. Matchmaking stays per network unless two
  networks agree to share pools.
- A mixed game is one game. Inside it a player is their qualified ID, never
  their display name: kills, scores, reports, mutes, bans and stats key on
  it, so two players called Church from two networks are two players.
- A Halo 1 game proves a joiner's network with the proof it already gets
  (the device certificate's issuer chains to a listed network's roots). A
  capability to carry the node certificate in ID_PROOF and ID_CARD, so
  every client can draw the mark from signed data, will take a number of
  the second capability word.
- Halo 1's Legacy wire doesn't change. Machines without Delta see plain
  names, as today.

## Networks that don't moderate (Planned)

Individual bans always come first. When one network's players keep getting
banned on a node's servers and that network doesn't act on its notices,
the node's staff can take a step, by hand or by a rule with thresholds
they set, logged and reversible with a reason:

1. **watch**: flagged for staff only;
2. **limit**: no matchmaking with that network's players;
3. **quarantine**: its players only on servers that opt in;
4. **defederate**: no friends, presence, invites, games or lists with it.

- **Reputation** comes from a node's own records: bans and reports against
  a network's players on its servers, repeat offenders, and how fast that
  network answers abuse notices (each listed network names an abuse
  contact). Only counts cross nodes, never addresses.
- **Sharing** is opt-in: a node may subscribe to another's signed
  blocklist or reputation feed, and may publish the networks it doesn't
  federate with, with reasons.
- **Probation.** A newly listed network has no matchmaking with others for
  30 days, and while it has had no network-level step.
- **Revocation.** A network that is malicious, not just lax, comes off the
  signed list, and its node certificate goes on a revoked list, so games
  stop trusting its names at the next list.
- Players affected see one plain line saying why. A network can appeal.

## Donated servers (Planned)

**Planned, February-March.** Anyone can donate a matchmaking server to
their home network, whichever network that is. Every network runs the
same steps for its own pool:

- **Opt-in.** Whoever runs the server turns it on and names the network's
  domain. A donated server belongs to exactly one network.
- **Approval.** That network checks the server against its requirements
  and its staff approve it.
- **Settings.** The network pushes the server's playlists and settings,
  signed by its keys.
- **Bans and moderation** are the network's, as on its own servers.
- **Results the donor can't fake.** The network issues the server a
  donated-server key under its roots, and can revoke it. A game's result
  counts only when the players' own signed reports agree with it.
- **A public roster** of the network's servers and who runs them, by name
  only. No address is ever on it.

Players from networks the home network trusts can be matched onto a
donated server, under the home network's rules. Donors get credit (an
opt-in name on the roster, a badge tier), never perks in a game.

**First, a pilot on Chupathingy's network**, planned with its new site's
launch. It's invite only: staff invite a host, the server passes the
automatic checks, and staff approve it. A pilot server serves
Chupathingy's network alone and, like every matchmaking server, is on no
list. Players see one line saying who donated it. Donating to other
networks, the players' signed reports and the public roster come after
the pilot.

## Order of work

1. Client IDs and scopes for apps (done).
2. Names, roots.json, the signed list of networks, the offline check
   (built in delta-server).
3. Node certificates, signed requests, remote players under local IDs,
   friends and presence between networks (built; tested between two test
   networks).
4. Qualified IDs in every new service's data, the network in Halo 2 and
   Halo 3's join record and in title results.
5. Network marks and tabs in every title; the list carrying each network's
   mark and abuse contact.
6. Invites, parties and messages between networks; games reading
   qualified names.
7. Reputation, the graduated steps, shared blocklists, node revocation.
8. Donated servers, and a guide for running your own node.
