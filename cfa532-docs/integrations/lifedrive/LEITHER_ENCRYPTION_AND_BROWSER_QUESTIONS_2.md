# Leither questions III, follow-up: what we measured

**Canonical home:** `cfa532/Leither/cfa532-docs/integrations/lifedrive/`
**Date:** 2026-12-09
**To:** Leither maintainers
**Status:** Draft for the email conversation; not yet sent.
**Replies to:** your draft reply of 2026-12-08 to
[Leither questions III](LEITHER_ENCRYPTION_AND_BROWSER_QUESTIONS.md), recorded in
[the reply record](LEITHER_ENCRYPTION_AND_BROWSER_ANSWERS_2026-12-08.md). Our full
measurements are in that record, under "Our measurements (2026-12-09)".

---

Thank you for the reply of 2026-12-08. We ran the tests you suggested in section 7. Two
of your statements held. One did not: we see no automatic block announcements. That is
the main question below.

## Security

### F1. We see no automatic block announcements

Section 1.0 of your reply says `Provide.Strategy = all` announces every block when it
is written to the blockstore. We cannot observe that.

`Leither --json ipfs findprovs <cid>` does find explicit announcements. After
`Leither ipfs provide <cid>` on a node, other nodes listed it as provider within
4 seconds. The same lookup found no automatic announcement:

| CID | Held by | Version | Providers found from another node |
|---|---|---|---|
| Random block, explicit `ipfs provide` | One node | V0.24.78 | 1 |
| Random blocks added 50 to 56 minutes earlier, `Provide` at its default | One node plus one or two V0.24.81/74 nodes that fetched them | Mixed | 0 |
| The current version of a published application MiMei, held for days | Three nodes | V0.24.74, V0.24.81 | 0 |

The repo config of the first node has `"Provide": {"DHT": {}}` and no `Reprovider`
section, as on homepi.

- (a) Is `provide=all` actually announcing blocks on V0.24.74 to V0.24.81? If it is,
  where do the records go that `ipfs findprovs` does not find them? For example, a
  different DHT, a different key, or a batch that runs later.
- (b) How can we observe a node's automatic announcements? For example, a statistic,
  a log line, or a lookup with a particular DHT id (`-d`).

This matters to us: whether every stored CID is listed in the DHT decides how exposed
LifeDrive's unencrypted content has been.

### F2. `Provide.Enabled=false` made no measurable difference

We set `Provide.Enabled=false` in one node's `ds/config` and restarted it. It started
normally. Explicit `mimei provide` and `mimei sync` still worked, and a connected peer
still fetched a newly added block in 0.6 s, which your reply predicted. Because no
automatic announcement was visible with `Provide` on either, we could not see what the
setting changed. We have restored the original config.

- Once F1 is answered: does `Provide.Enabled=false` stop anything else besides
  automatic block announcements? We would set it on standalone LifeDrive nodes only if
  it leaves `mimei sync` of the application and explicit `mimei provide` unchanged, as
  we observed.

### F3. AutoNAT is on at two nodes

Section 2.1(3) says `EnableAutoNATv2` is off by default. `getvar nat` shows
`autoNatV2:true` on two publicly reachable nodes (V0.24.81) and `false` on a node
behind NAT (V0.24.78) and on a cloud node (V0.24.74).

- Is AutoNAT v2 turned on automatically under some conditions, or did these two nodes
  get it from older settings? Does it change which addresses a node announces?

## What we confirmed

**Q1(b): a write through a MiMei handle is not a block until `MMBackup`.** Over RPC we
ran `MMOpen(cur)`, then `MFSetData` with 300 KB in 64 KiB chunks, then `MMClose`.
Nothing new appeared in the blockstore. The bytes sat in the plain working file
`mid/<mid>`. `MMBackup` then created the blocks.

**Q6: a node behind NAT serves the peers it dialled, and through them everyone.** We
used a V0.24.78 node with nothing forwarded (`reachability:private`).

- A node it had not connected to failed to fetch its block three times, at 90 to
  99 seconds each.
- A node it had dialled fetched the block at once.
- After that, the first node fetched the block from the second in 1.9 s.

As you expected, NAT gives no practical protection to content.

**MiMeis are announced only on request.** A private MiMei that was written and backed
up but never provided was not found by `mimei findprovs` from another node, even after
17 minutes. A provided one was found within seconds.

## Answers to your two questions

**Which call writes LifeDrive's upload scratch MiMei** (your 1.2 and 9). The household
identity service calls `MMOpen(sid, scratch, "cur")`, then `MFSetData` per chunk, then
`MMBackup` (`apps/lifedrive-identity/native_uploads.go`). That is the working-area
path, and the measurement above confirms it creates no blocks before `MMBackup`.

Two other paths are as you described:

- Uploads staged on the node's disk are added with `IpfsAdd` once the whole file has
  arrived.
- The legacy application-mode upload link and avatar upload use `MFOpenTempFile`,
  `MFSetData` and `MFTemp2Files` or `MFTemp2Ipfs`.

**Explicit announcements** (your 1.1). The identity service announces only the
LifeDrive application MiMei, with `Leither mimei provide --mid <app>` at startup. It
calls no `MiMeiPublish`, `MiMeiProvide`, `DhtProvide` or `IpfsProvide` on a user's
drive, catalog, identity, avatar or upload MiMeis, or on their content. LifeDrive's
design keeps each household node standalone: it publishes and provides nothing of a
user's.

## What we are not asking

These are settled and stay closed: filtering the block layer, encryption in Leither's
data plane, HTTPS on the Leither port, and a setting to stop serving connected peers.
LifeDrive will encrypt household content itself.

## Priority

1. F1: whether, and where, blocks are announced automatically.
2. F2: what `Provide.Enabled=false` changes.
3. F3: why AutoNAT is on at two nodes.
