# Leither Read-Access Questions II — follow-ups after V0.24.80

**Canonical home:** `cfa532/Leither/cfa532-docs/integrations/lifedrive/`
**Date:** 2026-12-03
**To:** Leither maintainers
**Status:** Open; not yet sent.
**Baseline:** the [maintainers' draft reply of 2026-12-03](LEITHER_READ_ACCESS_ANSWERS_2026-12-03.md)
(Leither V0.24.80) to our [read-access questions of 2026-12-02](LEITHER_READ_ACCESS_QUESTIONS.md);
LifeAlbum `main` at `426d898`.
**Nature:** questions on the reply. We have not yet probed V0.24.80 ourselves.

---

## Thank you, and where we stand

V0.24.80 closes what we asked for first: the anonymous `/.mm` listing, the listing and
metadata routes on a private MiMei, the CID-listing RPCs, and the metadata bypass in
remote sync. The confirmation that retained versions share the MiMei's rights, and
that a change applies at once on its own node, is also what we needed.

Your draft says the original question list was not available and that Q4 was not
covered. It is attached to this message
([questions of 2026-12-02](LEITHER_READ_ACCESS_QUESTIONS.md)); question 2 below repeats
the part of Q4 still open.

## 1. Private CIDs announced to the DHT

The reply keeps `/ipfs/<cid>` anonymous because a CID is the key, and closes the
routes that list CIDs so that the key is hard to obtain. It also confirms that the
DHT provide strategy is `all`, so the node announces every CID it stores, including
those referenced only by a private MiMei, and that bitswap gives any block to any
peer that asks for its CID.

An announcement hands the CID to the DHT peers that store the provider record. Any
of them can then fetch the bytes through bitswap or `/ipfs/`. For LifeDrive this
means a household member's private photos are announced to the network one CID at a
time.

- (a) Is the DHT the public IPFS DHT, or a network of Leither nodes only?
- (b) Could the provide strategy skip blocks that are reachable only from MiMeis
  without a Guest Read right, or announce only published MiMeis' roots? That would
  not change bitswap or `/ipfs/`, and we expect it to cost far less than per-peer
  filtering.
- (c) If neither is planned, please say so plainly; LifeDrive would then encrypt
  content before it reaches Leither. Your reply mentions data-plane encryption as one
  option for `#730`: is that a direction you intend, and should we wait for it?

## 2. Database reads and `MMGetRef` (the open half of our Q4)

Which of these check `DataRight_Read` for a guest, or for a uid with no grant, on
V0.24.80?

- `Hget`, `Hscan`, `Zrange` and the other reads on a database MiMei opened by a
  non-owner. LifeDrive's catalog is a database MiMei with right `0`.
- `MMGetRef(sid, mid, ver)`. The catalog references every content CID of a user
  with `MMAddRef`, so its reference list is a complete index of their files. With
  `IpfsPinLs` and `RepoLs` closed, this would be the remaining way to list them.

Your point 6 says database record **sync** judges the requesting node; we are asking
about direct reads by a session.

## 3. `MMAddRef` and the same content in two users' MiMeis (`#731`)

V0.24.80 refuses to register "a file that already belongs to another mid" unless the
caller can read that mid.

- (a) Does "file" mean a CID, or Leither's internal file id?
- (b) If it is a CID: in a household, two members often back up the same photo. The
  identity service then calls `MMAddRef(sid, <member B's catalog>, <cid>)` with member
  B's session for a CID that member A's catalog already references, and B cannot read
  A's catalog. Is that call now refused? If so, with which code? The same applies
  to the avatar CID, which the identity MiMei references with `MMAddRef`.
- (c) Does the rule also apply to `MFSetCid`? LifeDrive commits each share copy with
  `MFSetCid` on a tree built from CIDs of the owner's drive.

## 4. Error code on content reads

The reply's denials are `5006 Insufficient permissions`. LifeDrive's household setup
proves a MiMei is private by opening it with an empty session and requiring exactly
`1101:Permission denied` from `MMOpen` (or from both `MFGetData` and `MFReaddir`).
Any other answer stops setup.

- On V0.24.80, do `MMOpen`, `MFGetData`, `MFReaddir` and HTTP `/mm/<mid>:<ver>/…`
  still answer `1101` for a guest on a MiMei with right `0`, or have they moved to
  `5006`?
- Is the code part of the contract we may test against, or should we treat both as
  "denied"?

## 5. Readings for a private MiMei on the `mm://` forms

Your post-release readings for a private MiMei cover `FilesLs("/.mm/<mid>")` and the
metadata calls. Could you add, for the same private MiMei and an empty session:
`FilesStat` and `FilesLs` on `mm://<mid>:last/`, `mm://<mid>:cur/` and
`mm://<mid>:<n>/` for a retained `n`, and `MFLs("/.mm/<mid>")`? LifeDrive uses the
`mm://` forms throughout, and our earlier evidence came from those forms. Please also
tell us when gen8 runs V0.24.80; we will then repeat our 2026-10-14 probes there.

## 6. When a CID stops being served

Because a CID is a permanent key, LifeDrive has to know when the bytes stop being
available:

- After the last MiMei reference to a CID is removed and GC runs, does the node stop
  answering `/ipfs/<cid>` and bitswap for it?
- Does a node that fetched a block through bitswap keep it after the fetch, and
  serve it to others?

LifeDrive deletes a share copy's versions when an owner revokes a share. The same CID
stays referenced by the owner's catalog, so it keeps being served; we want to
describe that limit to users accurately.

## Priority

1. DHT announcement of private CIDs (question 1).
2. `MMAddRef` across users (question 3): a refusal would break LifeDrive backups on
   V0.24.80.
3. The content-read error code (question 4): a change would stop household setup.
4. Database reads and `MMGetRef` (question 2).
5. Private-MiMei readings on the `mm://` forms (question 5).
6. When a CID stops being served (question 6).
