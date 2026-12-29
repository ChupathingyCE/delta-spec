# What's coming

Where Delta stands, part by part, and what comes next. Months are goals,
not promises. What a part does is on its own page; what changed is in
[CHANGELOG.md](CHANGELOG.md).

Every online area by title (Halo 1, Halo 2, Halo 3 and ODST), with what
the original games had: [online-features.md](online-features.md).

## Status

| Part | Status | Since or when |
| --- | --- | --- |
| Game list ([list.md](list.md)) | Shipped | Halo 1 from the start; Halo 2 and Halo 3 lists in 0.9.3 |
| Device identity and the issuer ([link.md](link.md#device-identity)) | Shipped | 0.9.1 |
| Delta Peer ([peer.md](peer.md)) | Shipped | capabilities up to 31 assigned by 0.9.3 |
| Friends, presence, invites, parties ([social/](social/README.md)) | Shipped | 0.9.1; Halo 2's menus in 0.9.3a |
| Profiles: one for every title ([link.md](link.md#profiles)) | Shipped | 0.9.3 |
| Profiles as site accounts with email and two-step sign-in | In testing | the new site, 2026-12-30 |
| Matchmaking ([social/matchmaking.md](social/matchmaking.md)) | Shipped | Halo 1 on 2026-12-09; Halo 2 and Halo 3 servers on 2026-12-25, their menus in 0.9.3a |
| Matchmaking on Xbox and Xbox 360 files | In testing | 0.9.3a |
| Stats: carnage reports, events, title results ([stats.md](stats.md), [title-results.md](title-results.md)) | Shipped | Halo 1 from the start; Halo 2 and Halo 3 results in 0.9.3a |
| Stats: per-title service records and boards | Planned | January |
| Nameplates (CPLT) | In testing | 0.9.3a |
| Grants (CGRT) | In testing | signed by the site; games read them in January |
| Server badges ([peer.md](peer.md#server-badges)) | Planned | built; no badge keys issued yet |
| Voice ([peer.md](peer.md#voice)) | Shipped | 0.9.1; Halo 2's GAME channel in 0.9.3a |
| Game files ([services.md](services.md#game-files)) | In testing | built; no set published yet |
| Service status ([services.md](services.md#service-status)) | Shipped | on Chupathingy's site since 2026-12-29 |
| Moderation: server bans and shared ban lists ([control.md](control.md)) | Shipped | Halo 1; Halo 2 and Halo 3 servers January-February |
| Network-wide bans and appeals | In testing | on Chupathingy's site since 2026-12-29: bans, appeals and standing; ranked matchmaking reads them |
| Federation: names, the node core, friends and presence between networks ([federation.md](federation.md)) | In testing | between two test networks on separate domains |
| Federation in games and play across networks | Planned | February-March |
| Donated matchmaking servers: an invite-only pilot on Chupathingy's network ([federation.md](federation.md#donated-servers-planned)) | Planned (pilot) | with the new site's launch |
| Donated matchmaking servers on every network | Planned | February-March |
| Referral rewards: your own invite link (Discord or Delta), and a reward once a friend who used it links a profile and plays a few online games | Planned | after the launch |
| Ranks and ratings | Planned | January-February, after per-title stats |
| Veto and lobby votes | Planned | January-February |
| File share, screenshots, achievements, heatmaps for Halo 2 and Halo 3 | Planned | January-February |
| Films and theater | Planned | February-March |

## Next

**January: the Delta upgrade.**

- A second capability word: the first one's 32 bits are taken.
- Stats in a per-title model (matches, players, events), with Halo 2 and
  Halo 3 service records, boards and heatmaps.
- Ranks: matchmade games only, each title by its own rules.
- Network-wide matchmaking bans, with play, matchmaking, voice and chat
  bans kept apart.
- Games reading grants (Halo 3's staff pieces, the Pro role).
- Halo 3's lobby as a party, Halo 3's messages and clans, Halo 1's colors on
  the profile.

**February-March: federation, donated servers, films.**

- Network marks and tabs in every title, and mixed-network games keyed on
  qualified IDs.
- Invites, parties and messages between networks, and games reading
  qualified names; cross-network lists and matchmaking.
- Reputation, the graduated steps, shared blocklists and node revocation.
- Donated matchmaking servers, and a guide for running your own node.

**Later.**

- File share and achievements.
- Join signaling version 5 (a proposal), once the second capability word
  gives it a number.

Halo 1's Legacy compatibility holds through all of it
([compatibility.md](compatibility.md#legacy-players-opence-44-45-46)).
