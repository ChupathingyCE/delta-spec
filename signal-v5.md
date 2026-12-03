# Join signaling, version 5

**Status: proposal.** Nothing here is required. Versions 3 and 4 are
unchanged, a machine uses version 5 only when both sides speak it, and no
client or host has to implement it.

This page is not a Delta feature. Internet play's join signaling (the JOIN
and ACCEPT messages a joiner and a host trade through public MQTT brokers
before their tunnel starts) is shared code that every fork of the game
inherited. Version 5 is an extension of that shared signaling, written down
here so any fork can implement it and stay compatible with the others. A
fork with no Delta at all can implement it: Delta List's capability bit is
only one of the ways a host can say it speaks version 5.

## What it changes

In versions 3 and 4, a JOIN and an ACCEPT carry each machine's addresses
(its LAN address, its public or forwarded address and its STUN-mapped
address and port) sealed only with a key every holder of the invite can
work out. The invites of public games are listed, so anyone can read them.

In version 5:

- the joiner's first JOIN (the hello) carries its public key and a nonce,
  and no addresses;
- the host's ACCEPT carries its addresses in a box that only the joiner
  can open (a key from their X25519 shared secret, the invite's token and
  the exchange so far);
- the joiner's addresses travel only in its second JOIN (the proof),
  boxed the same way for the host.

A holder of the invite who only watches the brokers learns the two
machines' public keys (new each run), their nonces, the messages' sizes
(fixed) and their timing. It learns no address.

What version 5 can't hide: a machine that joins (sends a hello from a key
of its own) gets the host's addresses in its own ACCEPT, as it must to
reach the host directly. A host learns a joiner's addresses once the joiner
proves its request. The brokers see the address each machine connects to
them from, as they always have. Version 5 is about other holders of an
invite reading what wasn't meant for them.

## The shared base (versions 3, 4 and 5)

Version 5 reuses everything around the messages, as versions 3 and 4 have
it on the wire today:

| | |
| --- | --- |
| A machine's key | an X25519 key pair, new each run. Its key hash is the first 16 bytes of SHA-256 of the public key; its identifier is the hash's first 6 bytes with the first byte's low two bits set to `10` (`(b & 0xFC) \| 0x02`) |
| An invite | the host's key hash (16) and a token (16) |
| The seal key | HMAC-SHA256(key = token, `"seal"`) |
| The host's topic | `hceu/3/` and the first 16 bytes of HMAC-SHA256(key = token, `"host"` \| the host's identifier) in lower-case hexadecimal |
| The joiner's topic | the same with `"joiner"` and the joiner's identifier |
| Sealing | every message is published as a 12-byte random nonce, then ChaCha20-Poly1305 (RFC 8439) of the message with the seal key, no additional data |
| The pair base B | HMAC-SHA256(key = X25519(own secret, other's public), `"hceu/2"` \| joiner's public key \| host's public key). A shared secret of all zeros (a key of small order) is refused |
| Nonces | a joiner's nonce (8, random, new for each request); the host's nonce (8) for a request, which the host can make without keeping state (for example a keyed hash of the joiner's key, its nonce and a time period) |

JOINs go to the host's topic, ACCEPTs to the joiner's. A machine that
reads a message of a version it doesn't know drops it, which is why an
older machine never sees version 5.

## The messages

All three start with the message letter and the version byte, 5. Every
size is exact: a message of any other size is dropped. Integers and
addresses are in network byte order.

| Message | Bytes |
| --- | --- |
| HELLO, joiner to host (43) | `'J'`, 5, kind 0, joiner's public key (32), joiner's nonce (8) |
| ACCEPT, host to joiner (104) | `'A'`, 5, 0 (reserved), host's public key (32), joiner's nonce (8), host's nonce (8), box nonce (12), box (41) |
| PROOF, joiner to host (104) | `'J'`, 5, kind 1, joiner's public key (32), joiner's nonce (8), host's nonce (8), box nonce (12), box (41) |

The header is everything before the box nonce: 51 bytes in ACCEPT and
PROOF. The reserved byte is sent as 0; a reader drops an ACCEPT whose
reserved byte isn't 0, so that a later use of it is never misread. A
HELLO or PROOF of another kind is dropped.

**The box** is ChaCha20-Poly1305 with the message's key (below), the box
nonce (12, random for every message sent, as one key may box several
answers), and the header as additional data. Its plaintext is always 25
bytes, so its size says nothing about the addresses:

| Bytes | |
| --- | --- |
| 1 | count, 0 to 4 |
| 24 | four entries of an IPv4 address (4) and a UDP port (2); entries past the count are zeros |

A box with a count over 4 is dropped. Zero entries past the count are not
checked.

## The keys

With `|` for concatenation and every label in ASCII without a terminator:

```
salt  = HMAC-SHA256(key = token, "delta signal v5 salt")
PRK   = HMAC-SHA256(key = salt, B)                    (HKDF-Extract, RFC 5869)
th    = SHA-256("delta signal v5 transcript" | joiner's public key | host's public key
                | joiner's nonce | host's nonce)
OKM   = HKDF-Expand(PRK, info = "delta signal v5 keys" | th, L = 96)
k_accept = OKM[0..32]     the ACCEPT's box
k_proof  = OKM[32..64]    the PROOF's box
session  = OKM[64..96]    the session secret
```

The session secret takes the place of version 3's session secret wherever
an implementation derives its tunnel's keys from it, so the tunnel itself
is the same in every version.

Only the joiner and the host can work out B, so only they can make or
open a box. An ACCEPT that opens comes from the holder of the host's key
(whose hash is the invite's), and a PROOF that opens shows the joiner holds
the key it named, which is what version 3's tags did.

## The exchange

1. **The joiner** sends a HELLO through every broker, again every couple
   of seconds until it is answered.
2. **The host** answers a HELLO with an ACCEPT carrying its addresses, to
   the joiner's topic. It keeps nothing it needs from a HELLO: it gives the
   same host's nonce for a request within a period, and works out the keys
   again for the proof.
3. **The joiner** takes an ACCEPT only when its nonce is the joiner's
   current one, the host's public key hashes to the invite's key hash, and
   the box opens. The first ACCEPT it takes for a request fixes the host's
   key and nonce; later ones must match them. It then sends a PROOF with
   its own addresses, and repeats it until the tunnel reaches the host.
4. **The host** takes a PROOF only with a host's nonce it gave that
   request lately (within 60 seconds at most), when the box opens. It
   makes at most one session from one request (a joiner's key and nonce),
   so a copy of a PROOF sent again makes nothing new. A repeated PROOF of a
   request whose session lives may give that session new addresses, and is
   answered again.

**Replays.** An ACCEPT is bound to the joiner's nonce, which is new for
each request, and its box to the whole header. A PROOF is bound to a
host's nonce that expires, and its request is used once. A box made for one
version, invite, key pair or request opens under no other, since all of
them go into its key.

**Costs.** Answering a HELLO costs the host an X25519 operation, as a
version 3 request does, and anyone with the invite can send HELLOs from as
many keys as it likes. A host answers HELLOs under the same limits as
unproven version 3 and 4 requests (a request at most about once a second
through each broker, and a cap on answers and key work per second in all).

## Choosing a version

A host that speaks version 5 says so in one or more of these ways. None
needs Delta except the last:

| Where | How |
| --- | --- |
| The answer | an ACCEPT of version 5 that opens. Always available |
| The brokers' public listing | flag `0x40` in the listing's flags byte. Browsers that don't know the flag ignore it |
| Delta List | capability bit 29, `signal_v5`, in the announcement's `capabilities` (list only: never in a HELLO or WELCOME of Delta Peer) |

**A host** that speaks version 5 answers HELLOs and keeps answering
versions 3 and 4 as before. It records the version a session was made in
and ignores a JOIN of another version for that request. A HELLO that
hasn't been proven must never change how the host treats a version 3 or 4
JOIN in the same key: public keys can be read off the brokers, so anyone
could otherwise lock an older joiner out by sending HELLOs in its key.

**A joiner** that speaks version 5 decides by what it knows of the host:

- **The host says it speaks version 5** (its listing's flag, its Delta
  List bit, or an ACCEPT of version 5 that opened earlier in the run): the
  joiner sends HELLO and PROOF only, never a version 3 or 4 JOIN to that
  host. Nothing then makes it fall back.
- **The host is known not to** (a listing or list entry without the flag
  or bit, from a source that would carry it): versions 3 and 4 exactly as
  before.
- **Nothing is known** (a pasted invite or link): the joiner sends HELLOs
  first. If no ACCEPT of version 5 has opened after about 2 seconds of
  sending them, it may also send versions 3 and 4 as before, and keeps
  sending HELLOs. Whichever version it first takes an ACCEPT in is the
  join's; once it took a version 5 ACCEPT it ignores ACCEPTs of 3 and 4
  for that request, and once it proved in 3 or 4 it ignores version 5.

The fallback is the one place an attacker who can stop version 5 messages
(all of the brokers in the joiner's list) could push a join down to
version 4. A host advertising the flag or bit closes that for its listed
games; the fallback stays for pasted invites so that a joiner keeps
reaching hosts that don't speak version 5.

**Turning it off.** A network's signed policy can turn bit 29 off (the
per-capability switch, [versioning.md](versioning.md)). A machine with it
off neither advertises nor answers version 5, and joins every host by
versions 3 and 4. A fork without Delta can offer its own switch.

## Porting notes

- **The version number.** Versions 3 and 4 came from the original
  signaling; 5 is assigned in the registry ([registry.md](registry.md),
  "Signaling versions"). If a fork has used 5 for something else, say so
  on the pull request before building this.
- **What it needs:** SHA-256, HMAC-SHA256, X25519 and ChaCha20-Poly1305,
  which every implementation of versions 3 and 4 already has. HKDF is
  HMAC-SHA256 twice over (three blocks).
- **What it doesn't touch:** the topics, the outer seal, the brokers, the
  listing's layout (a flag bit only), the tunnel, PROBE, and versions 3 and
  4. A fork can add it as one small module plus a hook where JOINs and
  ACCEPTs are read and written.
- **Memory:** a host keeps one more byte per session (its version); a
  joiner keeps the invite's token and what it knows of the host.
- **Testing:** the vectors below, and a passive watcher that holds the
  invite: it must read no address from any message of a version 5 join.
- **Logging:** as with every address, don't log the boxes' contents.

## Test vectors

Inputs (hexadecimal):

```
VECTORS
```

## Open questions

- Version 5 boxes IPv4 addresses, as versions 3 and 4 carry them. A later
  kind could carry IPv6.
- Whether the brokers' listing flag `0x40` is free in every fork's listing.
