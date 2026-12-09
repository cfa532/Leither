# Leither questions III: encrypted content and browser access

**Canonical home:** `cfa532/Leither/cfa532-docs/integrations/lifedrive/`
**Date:** 2026-12-05; reordered 2026-12-07 to put security questions first, and Q6
added.
**To:** Leither maintainers
**Status:** Answered on 2026-12-08 in the maintainers' draft reply (Leither V0.24.81):
see the [reply record](LEITHER_ENCRYPTION_AND_BROWSER_ANSWERS_2026-12-08.md).
Database MiMei versions are not announced; any block is announced when written; nodes
behind NAT serve the peers they are connected to; there is no application-level GC,
key facility, browser authentication or streaming route, and none is promised. Their
two asks back (our scratch-MiMei write calls and any explicit announcement) are
answered in the record from LifeAlbum source.
**Baseline:** the [maintainers' reply of 2026-12-04](LEITHER_READ_ACCESS_ANSWERS_2026-12-04.md)
(Leither V0.24.81) and LifeAlbum's
`docs/LIFEDRIVE_CONTENT_ENCRYPTION_PROPOSAL.md`. The question numbers Q1 to Q6 match
the references in that proposal. They are identifiers, not the order of priority; the
sections below are in priority order.

---

## Where we stand

Thank you for the plain answer on 2026-12-04. We accept the model: a CID or macfile id
is a key to the content, and MiMei rights decide only which session may read through
a MiMei. LifeDrive will encrypt household content before it enters Leither.

The security questions come first: they decide how exposed LifeDrive users are today
and what the encryption must cover. The last question is about convenience. Encryption
makes browsers on nodes without a certificate unable to stream video, and we ask
whether Leither can help with that.

## What we are not asking

These are settled, and the conversation should not reopen them:

- **Filtering the block layer, or announcing only public roots.** Declined in the
  2026-12-04 reply, section 3(b).
- **Data-plane encryption in Leither.** Not planned (3(c)). LifeDrive does it.
- **Ordinary HTTPS on the Leither port.** Leither identifies nodes by key rather than
  by DNS name, so ordinary certificates do not fit it. Households often cannot open
  ports 80 or 443 either (on gen8 both are filtered in transit). We do not expect
  Leither to serve TLS on its port, and the questions below do not depend on it.

## Security

### Q1. Which private data becomes announced blocks

Under `provide=all`, are these turned into IPFS blocks that the node announces?

- (a) The versions of a Database MiMei after `MMBackup`, such as LifeDrive's catalog.
  The catalog holds file names, folder structure, sizes and CIDs.
- (b) The mutable `cur` of a File MiMei before any `MMBackup`, such as LifeDrive's
  upload-scratch MiMeis while chunks are being written.

The answers decide whether LifeDrive must encrypt catalog rows, and whether it can
keep writing upload chunks into a scratch MiMei.

### Q6. Nodes behind NAT

Most LifeDrive nodes sit behind a home router with nothing forwarded. Such a node still
joins the WAN DHT through its own outbound connections and, under `provide=all`,
announces its CIDs.

- (a) Can a peer that learned one of those CIDs fetch the blocks from such a node? For
  example: over a connection the node itself opened (bitswap answers in both
  directions), through hole punching, or through a relay.
- (b) Can another node's gateway answer `/ipfs/<cid>` by fetching from such a node?
- (c) Is there an existing setting that keeps a node out of the WAN DHT, or stops it
  serving blocks to WAN peers? What would a LifeDrive node lose with it, for example
  application updates or fetching shared content from other nodes?

The answer decides how exposed most LifeDrive users' existing, unencrypted content is
today, and so how urgent the migration is. We will also measure it ourselves: back up
a test file on a node with nothing forwarded, then request its CID from another node.

### Q2. Releasing content promptly

Your reply (section 4) says unreferenced blocks are collected only when GC runs above
the watermark (default 90% of `StorageMax`), and that `repo gc` forces it.

- (a) Can an application session release specific unreferenced CIDs at once? Or is
  `repo gc` system-only, and for the whole repository?
- (b) If an application cannot do it, would you consider an operation that deletes a
  given CID's blocks when no pin or MFS root reaches them?

LifeDrive needs this in two places:

- When an owner revokes a share, its encrypted copy should go soon.
- When existing plaintext content is migrated to ciphertext, the plaintext copy
  should not stay served until the disk is 90% full.

### Q5. Key facilities for applications

Leither identities are Ed25519 (`sodiumv2`) keys. Is there an intended way for an
application to encrypt for a Leither user, so that each application does not invent
its own key management? Two examples would be sealing data to a uid's public key, or
a per-user secret that the node holds.

LifeDrive would use it to keep a copy of each user's content key on that user's
devices, so the content survives loss of the node's state directory. It would also
use it to share content between users.

### Q4. Authenticating a node from a browser without HTTPS

LifeDrive's page already encrypts its own requests to the node's pinned key. The page
itself, though, arrives over plain HTTP, and the entry injector hardcodes `http://`
(`window.LeitherInject=function(h,L,d,w){var g="http://"+L+"/", …}`).

Is there an intended way for a browser to authenticate a Leither node, and to check
that the application's scripts it receives are the published ones? An example would be
a key-based check in the injector, similar to how nodes identify each other.

## Convenience

### Q3. A streaming route from the Leither port to a local application service

**What we have measured**

- Leither runs one call at a time per application. On gen8 on 2026-11-16, a `health`
  call waited 28.6 s behind a 688 MB download served by one LifeDrive entry.
- `Proxyget` returns the whole body as one string.
- So today a long or large stream cannot go through the application on the Leither
  port. LifeDrive serves decrypted streams from its local service on a second port
  (8443), but only on nodes that have their own certificate. Most nodes have none,
  and our rules allow no other public port.

**What we would like.** Leither forwards a path prefix on its own port to a loopback
port that an application registers. For example, `/svc/<app-id>/…` would go to
`127.0.0.1:4811`. The forwarding would need to:

- stream in both directions, without buffering the whole body;
- pass `Range` requests and `206` replies through unchanged;
- not occupy the application's single call slot.

The application would authorise each request itself, using a ticket in the path.
Nothing changes at the block layer, and the bytes cross the network over plain HTTP,
as `/ipfs/` reads do today.

**Questions**

- (a) Would you accept a forwarding route like this? Who would be allowed to register
  one: the node's system user only, or an application's author?
- (b) If not, what path do you recommend for a browser to receive a stream that an
  application produces, with byte ranges, from a node that has no certificate? An
  entry that returns a streamed response without holding the call slot would also
  serve.

On the home network LifeDrive may not need this: its own service can serve decrypted
streams to browsers from a listener bound to private addresses. Q3 matters for
browsers away from home.

## Priority

Security first:

1. Q1: which private data becomes announced blocks.
2. Q6: whether nodes behind NAT serve their blocks.
3. Q2: releasing content promptly.
4. Q5: key facilities.
5. Q4: browser authentication of a node.

Then convenience:

6. Q3: the streaming route.

## Sources

- Measurements and constraints: LifeAlbum `docs/LEPAN_DOWNLOAD_OPTIONS.md` (one call at
  a time per application, `Proxyget`, the 8443 exception, the LAN-only relay built and
  dropped on 2026-11-16), `docs/LIFEDRIVE_UNIVERSAL_APP_AND_HTTPS.md` (no TLS on the
  Leither port, the injector's hardcoded scheme, ports 80 and 443 filtered at gen8)
  and `docs/LEPAN_NODE_DOMAINS.md` (most nodes have nothing forwarded).
- Rules: LifeAlbum `AGENTS.md`, "Public file transfer rules".
- Design this informs: LifeAlbum `docs/LIFEDRIVE_CONTENT_ENCRYPTION_PROPOSAL.md`.
