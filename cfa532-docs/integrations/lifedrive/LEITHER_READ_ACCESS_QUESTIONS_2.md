# Leither Read-Access Questions II — follow-ups after V0.24.80

**Canonical home:** `cfa532/Leither/cfa532-docs/integrations/lifedrive/`
**Date:** 2026-12-03
**To:** Leither maintainers
**Status:** Answered on 2026-12-04 (Leither V0.24.81): see the
[maintainers' reply](LEITHER_READ_ACCESS_ANSWERS_2026-12-04.md). Question 2 is resolved
(`MMAddRef` checks only `Write`) and question 3 is resolved (every read denial is `1101`,
HTTP `/mm/` answers `403`). Questions 1 and 4 are answered without a change: CIDs stay
keys to content, and LifeDrive must encrypt content itself. The probe results below
describe V0.24.80.
**Baseline:** the [maintainers' draft reply of 2026-12-03](LEITHER_READ_ACCESS_ANSWERS_2026-12-03.md)
(Leither V0.24.80) to our [read-access questions of 2026-12-02](LEITHER_READ_ACCESS_QUESTIONS.md);
LifeAlbum `lifedrive-v0.7.102`.
**Nature:** questions on the reply, plus our own anonymous read probes on gen8
(V0.24.80) on 2026-12-03 at about 14:49 UTC. The probes are listed below.

---

## Thank you, and where we stand

V0.24.80 closes what we asked for first: the anonymous `/.mm` listing, the listing and
metadata routes on a private MiMei, the CID-listing RPCs, and the metadata bypass in
remote sync. The confirmation that retained versions share the MiMei's rights, and
that a change applies at once on its own node, is also what we needed.

Your draft says the original question list was not available and that Q4 was not
covered. It is attached to this message
([questions of 2026-12-02](LEITHER_READ_ACCESS_QUESTIONS.md)). gen8 now runs V0.24.80,
so we measured the remaining read routes ourselves (next section); they answer our
original Q4 and the `mm://` part of Q1. Four questions remain.

## What we measured on V0.24.80

gen8, V0.24.80, public port, empty session (an anonymous caller), on one household
member's drive and identity (File MiMeis) and catalog (Database MiMei), all with
rights `0x00`. The drive has one committed version, `1`. Only error strings and
counts were recorded.

| Call | Result |
|---|---|
| `MMOpen(drive or identity, "last")` | Succeeds and returns a handle |
| `MFGetData`, `MFReaddir` on that handle | `1101:Permission denied` |
| `FilesStat`, `FilesLs` on `mm://<drive>:last/`, `:cur/` and `:1/` | `5006:Insufficient permissions Run as administrator` |
| `FilesStat`, `FilesLs` on `/.mm/<drive>` and on `/.mm` | `5006` |
| `MFLs` on `/.mm/<drive>` and `mm://<drive>:last/` | `5006` |
| `GetVar mminfo <drive>` | `1101:Permission denied` |
| `GetVar mmversions` (HTTP `getvar` on gen8's loopback port, no session), drive, identity and catalog | `5006` |
| `MMOpen(catalog, "last")` | Succeeds and returns a handle |
| `Hscan` (`objects`) and `Hget` (`meta`) on that handle | `Forbidden operation! dbID=<catalog> info.Right=0 r=4` (no numeric code) |
| `MMGetRef` on the catalog and on the identity, `last` | `1101:Permission denied` |
| HTTP `GET /mm/<drive or identity>:last/` | HTTP `500`, body `500 Internal Server Error` |

Every read we tried is refused. This settles what we asked in our Q1(b) for the
`mm://` forms, the half of our Q4 that your reply did not cover (database reads
and `MMGetRef`), and the error code LifeDrive's household setup depends on
(`MFGetData`/`MFReaddir` still answer `1101`).

## 1. Private CIDs announced to the DHT

The reply keeps `/ipfs/<cid>` anonymous because a CID is the key, and closes the
routes that list CIDs so that the key is hard to obtain. It also confirms that the
DHT provide strategy is `all`, so the node announces every CID it stores, including
those referenced only by a private MiMei, and that bitswap gives any block to any
peer that asks for its CID.

An announcement hands the CID to the DHT peers that store the provider record. Any
of them can then fetch the bytes through bitswap or `/ipfs/`. For LifeDrive this
means a household member's private photos are announced to the network one CID at a
time, although every read route above is closed.

- (a) Is the DHT the public IPFS DHT, or a network of Leither nodes only?
- (b) Could the provide strategy skip blocks that are reachable only from MiMeis
  without a Guest Read right, or announce only published MiMeis' roots? That would
  not change bitswap or `/ipfs/`, and we expect it to cost far less than per-peer
  filtering.
- (c) If neither is planned, please say so plainly; LifeDrive would then encrypt
  content before it reaches Leither. Your reply mentions data-plane encryption as one
  option for `#730`: is that a direction you intend, and should we wait for it?

## 2. `MMAddRef` and the same content in two users' MiMeis (`#731`)

V0.24.80 refuses to register "a file that already belongs to another mid" unless the
caller can read that mid.

- (a) Does "file" mean a CID, or Leither's internal file id?
- (b) If it is a CID: in a household, two members often back up the same photo. The
  identity service then calls `MMAddRef(sid, <member B's catalog>, <cid>)` with member
  B's session for a CID that member A's catalog already references, and B cannot read
  A's catalog (measured above: `1101`). Is that call now refused? If so, with which
  code? The same applies to the avatar CID, which the identity MiMei references with
  `MMAddRef`.
- (c) Does the rule also apply to `MFSetCid`? LifeDrive commits each share copy with
  `MFSetCid` on a tree built from CIDs of the owner's drive.

We have not tested this, because it needs writes as two different users.

## 3. Denial responses

The probes above produced four different answers for "no read right":

- `1101:Permission denied` for content reads, `mminfo` and `MMGetRef`;
- `5006:Insufficient permissions Run as administrator` for listing and metadata
  calls, although the caller is not missing an administrator right;
- an uncoded `Forbidden operation! … info.Right=0 r=4` for database reads;
- HTTP `500 Internal Server Error` for `/mm/`.

Questions:

- (a) Which of these may a client rely on to tell "denied" from "missing" or
  "failed"? LifeDrive's household setup requires `1101` from `MFGetData` and
  `MFReaddir`; is that safe to keep?
- (b) Could the database denial carry a numeric code, as the others do?
- (c) Could HTTP `/mm/` answer a denied read with `403` (or `401` without a
  session) rather than `500`? Today a client cannot tell a denial from a node fault.
- (d) Should the listing denials use their own text rather than "Run as
  administrator"?

## 4. When a CID stops being served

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
2. `MMAddRef` across users (question 2): a refusal would break LifeDrive backups on
   V0.24.80.
3. Denial responses (question 3).
4. When a CID stops being served (question 4).
