# Leither Read-Access Questions — keeping LifeDrive data private

**Canonical home:** `cfa532/Leither/cfa532-docs/integrations/lifedrive/`
**Date:** 2026-12-02
**To:** Leither maintainers
**Status:** Answered in part on 2026-12-03 (draft reply, Leither V0.24.80): see the
[maintainers' reply](LEITHER_READ_ACCESS_ANSWERS_2026-12-03.md). Questions 1, 5 (metadata)
and 6 are answered; 2 and 3 are declined for this round. Our own probes on V0.24.80
answer the rest of 1 and 4: every read of a private MiMei is refused. Follow-ups
are in [questions II](LEITHER_READ_ACCESS_QUESTIONS_2.md).
**Baseline:** the maintainers' rights guide for V0.24.73 (2026-11-10), summarized in
[technical foundation §8.1](../../reference/LEITHER_AND_MIMEI.md#81-rights-model-and-readwrite-enforcement-on-v02473-maintainers-guide-2026-11-10);
the read observations on V0.24.62 in
[§5.2](../../reference/LEITHER_AND_MIMEI.md#mmmid-the-writable-tree-of-a-file-mimei-in-the-files-namespace-experimental);
LifeAlbum `main` at `8c0eb09` (LifeDrive 0.7.100).
**Nature:** a static review of LifeDrive's source against the documented Leither
behavior. No new runtime probe was made for this memo; each question says which
observation it rests on.

---

## Summary

LifeDrive keeps each household member's data private through MiMei rights, and on
the routes Leither checks, that works:

- The identity service creates every private MiMei with the default table `0`
  (no group, no Guest right) and reads it back with `MMGetRight`
  (`apps/lifedrive-identity/runtime.go`, `storage_areas.go`, `catalog_runtime.go`).
- Before a user is enabled, it opens the drive and identity MiMeis with an empty
  session and requires `MFGetData` and `MFReaddir` both to return
  `1101:Permission denied` (`private_access.go`).
- Clients never hold a Leither session. Each request is a signed, encrypted
  envelope that the identity service verifies and maps to that user's own MiMeis;
  the MApp admits only the service's per-user sessions
  (`apps/lifedrive-server/household.go`).

What the application cannot close are the read routes Leither does not check.
Today they let anyone who can reach a node's public port list a private File
MiMei and then fetch its bytes:

1. `FilesLs`/`FilesStat`/`MFLs` take no rights decision, including on
   `mm://<mid>:<ver>/…`, and an anonymous `FilesLs("/.mm")` lists every File
   MiMei id on the node.
2. `GET /ipfs/<cid>` serves any CID the node holds without a session.

The questions below ask how those routes will be closed, and about three
neighbouring routes whose behavior we do not know.

## What LifeDrive keeps in which MiMei

| Object | Type, default right | Contents | Exposed by the unchecked routes? |
|---|---|---|---|
| Household catalog (`lifedrive.catalog/v1`) | Database, `0` | The file tree, one row per object with its CID; one `MMAddRef` per CID | Not through Files RPC (`type is MiMei`, §5.2). Database reads and the reference list: unknown, question 4 |
| Identity (`lifedrive.user-identity/v1`) | File, `0` | The user record as JSON: display name, bio, avatar CID, authority uid, every container MID including the catalog's, the administrator flag, and each device's public key, label, platform, sync folder and last-seen time | Yes. On 2026-10-14 an anonymous `FilesStat` returned its hash and `/ipfs/<hash>` returned its 5,271 bytes |
| Avatar | File, `0` | Profile picture | Yes, by its CID, which the identity record contains |
| Legacy backup containers (shared, per-device, retired devices) | File, `0` | Photos backed up before the catalog; the source keeps them "referenced and readable" until an operator reset | Yes, through listing and `/ipfs/`, where a node still has content in them (not checked per node) |
| Upload scratch | File, `0` | Uploads in progress | Yes, while they exist |
| Share copies (`lifedrive.share-content/v1`) | File, `0x07276704` (Guest Read) by design | One published copy per share link | Readable by design. Password, expiry and viewer limit are enforced only when `share_open` resolves the token. Anyone who enumerates `/.mm` can skip that step |

## Questions

### 1. Listing reads and the `/.mm` enumeration

The V0.24.73 guide lists `FilesLs`, `FilesStat`, `MFLs`, `INOpen`, `FilesCheck`
and `files ls/stat` as unchecked, and plans a read gate with no version. On
V0.24.62 these answered a caller with no login over gen8's public port for
`/.mm/<mid>`, `mm://<mid>:cur/` and `mm://<mid>:last/`, including for a MiMei with
rights `0`, and `FilesLs("/.mm")` returned every File MiMei id on the node.

- (a) Which version will ship the read gate?
- (b) Will it cover the `mm://<mid>:<ver>/…` forms, numbered versions included,
  and the listing of `/.mm` itself, not only paths below `/.mm/<mid>/`? Closing
  `/.mm/<mid>/…` alone leaves the same tree readable as `mm://<mid>:last/…`, and
  leaves every MiMei id enumerable.
- (c) Please confirm that an empty-session `FilesStat("mm://<share-mid>:last/<name>")`
  will still succeed on a MiMei whose Guest byte has Read. LifeDrive's share check
  depends on it (§5.2).

### 2. `GET /ipfs/<cid>` without a session

The HTTP route serves the bytes of any CID the node holds, with no session, on the
public port (gen8 returned `200` with no login on 2026-10-14). With question 1 open,
a listing becomes the content. With question 1 closed, a CID is still a permanent
read capability. When an owner revokes a share, LifeDrive deletes the share copy's
versions (`MMDelVers`), but the same CID remains in the owner's catalog, so
`/ipfs/<cid>` keeps serving it to every viewer who received the CID from
`share_open`.

- (a) Is anonymous `/ipfs/<cid>` intended behavior on the public port?
- (b) Could a node serve `/ipfs/` only on loopback, or only to a session whose
  uid may read some MiMei that references the CID? LifeDrive's identity service
  reads content through the loopback `/ipfs/` route and would keep working with
  either.
- (c) If other applications need public `/ipfs/`, could this be a per-node switch?

### 3. Blocks on the IPFS network

Does a node answer bitswap requests for any block it holds from any peer, and
announce pinned or referenced CIDs to the DHT? If so, closing the HTTP route does
not protect a CID that is already known. Is there a way to keep a private MiMei's
blocks on its node: not provided, and not served to peers that hold no right to a
MiMei that references them?

### 4. Database reads and metadata calls

Which of these check `DataRight_Read` for a guest or for a uid with no grant?

- `Hget`, `Hscan`, `Zrange` and the other reads on a database MiMei opened by a
  non-owner.
- `MMGetRef(sid, mid, ver)`. The catalog's reference list names every content CID
  of a user, so with question 2 open it is a complete index of their files.
- `GetVar` `mmversions` and `mmvernamed`, and `MiMeiShow`. Section 5.3 records
  that `mminfo` returns `1101` without rights.

### 5. Pulling a private MiMei from another node

LifeDrive does not publish or provide its users' MiMeis, but their ids are
enumerable (question 1). Can another node `MiMeiSync` such a MiMei from its node,
for example with `SourcePeer`, without a right to read it? Does the source node
check the requesting node's identity against the MiMei's rights before it serves
versions or blocks? If it does not, that node's operator can copy a private
MiMei and read it as the node system identity, which passes every gate. Does
"never published" mean "not reachable by sync"?

### 6. Rights and retained versions

Rights are stored per MiMei. Please confirm that a default-table change made with
`mimei setright --mid <mid> all <table>` governs reads of every retained numbered
version (`mm://<mid>:<n>/…`) as well as `last`, and that the 30-minute rights cache
is the only delay before it takes effect on the node that ran the command.

## What we would like, in priority order

1. The read gate's version and scope, covering `mm://` forms and the `/.mm`
   listing (question 1).
2. A way to stop serving `/ipfs/<cid>` anonymously on the public port
   (question 2).
3. Whether a remote node can sync a private MiMei it has no right to
   (question 5).
4. Bitswap and DHT behavior for private blocks (question 3).
5. The rights checks on database reads and metadata calls (question 4).
6. The confirmation on retained versions (question 6).

## Evidence appendix

| Question | Observed or read | Where |
|---|---|---|
| 1, 2 | Anonymous `FilesLs`/`FilesStat` on `/.mm/<mid>` and `mm://` forms; `FilesLs("/.mm")` listed 13 ids; `/ipfs/<cid>` `200` with no login | gen8 V0.24.62 and minipc, 2026-10-14; technical foundation §5.2 |
| 1 | Listing reads unchecked; read gate decided, no version | maintainers' V0.24.73 guide, §8.1 "What is checked on reads" |
| 1, 2 | Identity record readable anonymously, 5,271 bytes | minipc, 2026-10-14; §5.2 |
| 2 | Share revocation deletes share versions; the CID stays in the owner's catalog | LifeAlbum `apps/lifedrive-identity/shares.go` (`removeManagedShare`) |
| 4 | Catalog references every content CID with `MMAddRef` | `apps/lifedrive-identity/catalog.go` |
| 5 | User MiMeis never published; MIDs enumerable | LifeAlbum source (only the Android update MiMei calls `MiMeiPublish`); question 1 |
| — | Private-right setup check covers only `MFGetData` and `MFReaddir` | `apps/lifedrive-identity/private_access.go` |
