# Leither and MiMei Technical Foundation

**Maintained by:** `cfa532/Leither`, in the fork-owned `cfa532-docs/` collection.
**Moved:** 2026-10-16 from LifeAlbum; the old path contains only a relocation notice.

**Status:** Application-independent technical reference
**Leither CLI reviewed:** V0.24.02, API contract version 1; commit, pin and node-Files behavior rechecked on V0.24.23 (2026-09-16, section 5.6) and on V0.24.27 (2026-09-19, section 5.7); public node variables (`GetVar`/`/getvar`) verified on V0.24.64 (2026-10-20, section 9.8); rights model and Files read/write enforcement from the maintainers' V0.24.73 guide (2026-11-10, section 8.1, not runtime-verified here); username/password and key sign-in from clients verified on V0.24.47 and V0.24.73 (2026-11-11, section 8.2); one-call-at-a-time MApp execution and the `/entry` writer verified on V0.24.74 (2026-11-16, section 9.2)
**Maintainers' source review:** V0.24.74, private root revision `a3ce96e8`
([2026-11-16 reply](../integrations/tweet/LEITHER_STRUCTURAL_ANSWERS_2026-11-16.md)).
**Maintainers' chat statements:** Leither developers' group chat, 2026-09-01 to
2026-12-01, read from a generated digest on 2026-12-02 (sections 5.6, 5.7, 7, 8.1,
8.3, 9.2–9.4, 9.8 and 11.1; source described in section 13.2). Not runtime-verified here.
**Online documentation reviewed:** `vzhan.cn/#doc.html`, August 2026
**Source repository reviewed:** [3and4/Leither](https://github.com/3and4/Leither), originally August 2026; documentation index, README, historical changelog and key-authentication guide refreshed on 2026-10-16 at commit `90362aef401c4d7ff53eb3573443f031f0be880f`
**CLI inspection refreshed:** gen8 `/home/pi/demo/Leither`, V0.24.63, amd64, API 1, 2026-10-16; all 159 help entries inspected recursively (section 12.1). Earlier runtime observations retain their own version and date.
**Reference implementation reviewed:** TweetBackendApp JavaScript and Go MApps, plus TweetWeb's browser RPC client
**Purpose:** Explain Leither, MiMei, storage types, versioning, distribution, identity, and the boundary between applications and a Leither node.

**Related canonical documents:** [runtime issue evidence](RUNTIME_ISSUES.md),
[Tweet data and synchronization contract](../integrations/tweet/DATA_AND_SYNC_CONTRACT.md),
[TweetWeb connection notes](../integrations/tweet/WEB_CONNECTION.md), and
[historical LifeDrive key-auth review](../integrations/lifedrive/KEY_AUTH_REVIEW.zh-CN.md).

## 1. Executive Summary

Leither is a lightweight data-and-application container that combines stable data identities, versioned storage, application hosting, identity and permissions, and IPFS-compatible distribution.

The central storage unit is a **MiMei**. A MiMei has a stable external identifier, while each committed version points to immutable content. This gives applications a permanent object address without losing the integrity and deduplication benefits of content addressing.

MiMei supports two principal data types:

- **File type:** A versioned file or directory tree backed by content-addressed data.
- **Database type:** A versioned key-value database with richer data operations.

File type is the production-ready choice for applications that prioritize durable, portable, file-oriented storage. The database type provides richer operations but introduces substantially greater implementation and recovery complexity. Each application should choose its storage model according to its requirements and the maturity of the relevant Leither subsystem.

## 2. Leither System Model

A Leither installation can play several roles at once:

- **Container:** Holds MiMei data and Leither applications.
- **Storage node:** Persists immutable blocks, mutable File-type MiMei trees, versions, and local replicas.
- **Serving node:** Makes selected MiMei data available to authorized clients.
- **Provider:** Announces that it can supply the data for a MiMei or IPFS object.
- **Network participant:** Discovers peers and providers through DHT and IPFS-compatible protocols.
- **Identity endpoint:** Exposes the developing node/user key, certificate, passport, session, and rights model.
- **Application endpoint:** Hosts front-end assets and optional application logic.

Leither is therefore not simply an IPFS daemon. IPFS supplies content-addressed blocks and distributed retrieval, while MiMei supplies stable identity, mutable working state, versions, references, rights, applications, and publication semantics.

Leither exposes two related filesystem surfaces that must not be confused:

- The node-level **Files filesystem** is an IPFS-backed mutable filesystem addressed by ordinary root paths and operated through `Files*` calls.
- A **File-type MiMei filesystem** belongs to one stable `mid`, is opened at a selected version, and is operated through the returned MiMei/file handles and `MF*` calls.

The node-level Files filesystem can be used to assemble and flush a directory DAG before assigning its root CID to a File MiMei. It is a construction surface, not the identity or version boundary of the File MiMei itself.

## 3. MiMei Identity

### 3.1 Stable MiMei ID

Every MiMei has a stable identifier called a `mid`. The `mid` remains unchanged when the data changes. Applications use it to open, reference, synchronize, publish, and authorize the MiMei.

This differs from an IPFS CID:

| Identifier | Meaning | Changes when content changes? |
|---|---|---:|
| MiMei ID (`mid`) | Stable identity of a logical data object | No |
| MiMei version | Named immutable state of that object | New version is created |
| CID or Mac ID | Address of immutable content or a content tree | Yes |

The stable `mid` is the application-level identity. CIDs and Mac IDs are implementation-level content identities beneath it.

### 3.2 Unique and Deterministic Creation

`mimei create` defaults to `--mark "{{auto}}"`, which creates a new identity each time. A non-auto mark, together with the other creation parameters, can derive the same MiMei identity again.

Applications can use both modes deliberately:

- A deterministic mark identifies a singleton resource whose identity must be reproducible.
- An automatic mark creates an independent object whose identity must be unique.

The [V0.24.74 maintainer review](../integrations/tweet/LEITHER_STRUCTURAL_ANSWERS_2026-11-16.md)
identifies the deterministic namespace as `(uid, appid, ext, mark, tp)`. The
`uid` comes from the creation session. The legacy algorithm hashes
`uid + "\x06" + appid + "\x06" + ext + "\x06" + mark` with SHA-256, takes the
first 20 bytes and encodes them with the data-type byte `tp`. Object kind needs
its own `ext` or mark convention if kinds otherwise share those inputs.

`MMCreate` returns the existing ID when it encounters the same deterministic ID.
An application retry must still verify or complete content written under that
ID. Retrying under a different UID derives a different ID, and deriving the
same ID on two nodes does not merge their local writes. Strict DHT record
verification recomputes the ID and rejects a mismatch. This is a V0.24.74
protocol invariant outside the published API contract.

## 4. MiMei Versions

A MiMei exposes several version views:

- **`cur`:** Mutable working state. Writers make changes here.
- **`last`:** Most recently committed backup. Normal readers use this state.
- **`release`:** A selected stable version, useful for released applications or deliberately frozen data.
- **Numbered versions:** Immutable historical backups.

The normal write lifecycle is:

```text
open cur -> apply all related changes -> backup -> last advances
```

Backing up is the commit boundary. A successful file write does not by itself mean that normal readers or other nodes can see a complete new state.

Applications should batch one logical operation—such as content plus its metadata—into one `cur` mutation and one backup. File commands that automatically flush must be used carefully so that a multi-file operation does not accidentally create partially committed history.

`restore` copies a selected historical version back into `cur`; it does not erase history. `release` selects a stable version. `delver` removes selected retained versions when policy permits.

## 5. File-Type MiMei

### 5.1 Characteristics of File Type

File-type MiMei is suitable for production file-oriented storage because it offers:

- Ordinary files and directories with understandable recovery behavior.
- Immutable content-addressed backing.
- Efficient version reuse through Merkle-DAG structure.
- Direct compatibility with large media files.
- JSON as a portable, inspectable application-object format.
- Independence from a particular database implementation.
- Recovery and export using standard file-oriented tools.

Applications that choose File-type MiMei can still maintain disposable local databases or search indexes as acceleration layers, provided those caches can be rebuilt completely from authoritative files.

### 5.2 Two Filesystem Surfaces

The Leither repository makes the separation explicit:

| Surface | Identity and scope | Representative operations | Typical purpose |
|---|---|---|---|
| File-type MiMei filesystem | One `mid`, opened at `cur`, `last`, `release`, or a numbered version | `MMOpen`, `MFOpenByPath`, `MFOpenMacFile`, `MFReaddir`, `MFSetData`, `MFGetData`, `MFStat` | Authoritative versioned application data |
| Node Files filesystem | Node-local IPFS-backed mutable tree rooted at `/` | `FilesMkdir`, `FilesLs`, `FilesCopy`, `FilesMv`, `FilesRm`, `FilesStat`, `FilesFlush` | Staging, assembling, moving, and flushing an IPFS directory tree |
| Immutable IPFS/Mac content | Content ID rather than mutable path | `MFTemp2MacFile`, `MFTemp2Ipfs`, IPFS add/get operations | Immutable payload storage and reuse |

`MMOpen(sid, mid, ver)` returns an operational MiMei session (`mmsid`), not another MiMei ID. For File type, that session can represent the selected filesystem root. The repository's File-MiMei example opens a version and calls `MFReaddir(mmsid, -1)` directly to enumerate its root. A file below that root may be opened by path with `MFOpenByPath(sid, mmsid, path, flag)`, after which the returned file session is used for byte, object, size, type, and stat operations.

This produces the direct conceptual workflow:

```text
login -> MMCreate or resolve mid -> MMOpen(mid, "cur")
      -> open/mutate files and directories through the MiMei filesystem handle
      -> close resource handles -> MMBackup -> last advances
```

Older repository documentation also describes `FSFind`, `FSMkDir`, `FSStat`, `FSCopy`, and `FSRename` against a File-MiMei filesystem. Those calls are valuable architectural evidence, but they are absent from the repository's current Go `LApiStub`. Their exact availability, flags, signatures, and JavaScript names must therefore be confirmed against the installed runtime before an application depends on them.

The separate node-Files assembly workflow is:

```text
temporary file -> MFTemp2Files(node path)
               -> mutate with Files* -> FilesFlush(path) returns root CID
               -> MFSetCid(mid, root CID) assigns the completed tree to the File MiMei
```

This workflow is useful for large uploads and whole-tree assembly. It does not turn `/appDrive` or any other node path into the MiMei identity: the stable identity remains `mid`, and committed readers open a MiMei version.

#### `/.mm/<mid>`: the writable tree of a File MiMei in the Files namespace (experimental)

**Status: experimental.** Observed on gen8 (Leither V0.24.62, 2026-10-14) with the
CLI as the node's system user, then with a non-system session. It is not in the
Leither repository documentation reviewed here. Reads through it are not
access-controlled (see below); do not build application code on it.

The node Files root contains a `.mm` directory. It holds one subdirectory per
File-type MiMei on the node, named by `mid`. `/.mm/<mid>` is the MiMei's `cur`
tree, reachable through ordinary `Files*` calls:

- Its hash from `files stat` equals `mm://<mid>:cur` at every step of the test
  below, and differs from `mm://<mid>:last` whenever `cur` has uncommitted
  changes. When `cur` equals the latest commit, all three are the same.
- The directory does not exist until the first write: a newly created MiMei
  answers `file does not exist` for `/.mm/<mid>`, `mm://<mid>:cur` and
  `mm://<mid>:last`, and the first `files mkdir /.mm/<mid>/photos` creates it.
- Writes go to `cur` only. `last` does not appear, and does not move once it
  exists, until a commit.

Test on a throwaway MiMei (`mimei create -t file -e probe.test`):

| Step | `/.mm/<mid>` | `mm://<mid>:cur` | `mm://<mid>:last` |
|---|---|---|---|
| after create | does not exist | `file does not exist` | `ver[last] not find!` |
| `files mkdir /.mm/<mid>/photos` | new root | same | `ver[last] not find!` |
| `files cp ipfs/<cid> /.mm/<mid>/photos/a.txt` | new root | same | `ver[last] not find!` |
| `files flush /.mm/<mid>` (returns the root CID) | same | same | `ver[last] not find!` |
| `mimei setcid --mid <mid> <root CID>` | same | same | same (version 1) |
| `files mkdir /.mm/<mid>/docs`, flush | new root | same | unchanged |

After the second write the unchanged `photos` subtree kept its CID and only the
root changed, as expected for a Merkle tree. `FilesFlush` alone does not commit;
`mimei setcid` (`MFSetCid`) does, consistent with section 5.6.

Tested with a non-system session (2026-10-14, same node). The identity was a
fresh key, self-signed certificate and `CertFor=Self` passport, logged in with
`LoginWithPPT`, the way LifeDrive's identity service logs in a household user.
It had no grants unless stated. A control, a plain Files directory with
`files setright -u <uid> -d <dir> -r write`, accepted `mkdir`, `cp` and `rm` from
this identity, so the probe itself was sound.

| Case | Result |
|---|---|
| `FilesLs`/`FilesStat` on `/.mm/<mid>`, no grant | **Allowed**, for a MiMei with rights `72f6f04` and for a private MiMei created with rights `0`. A second private-MiMei probe listed `secret/a.txt` with its CID and size. |
| `FilesLs("/.mm")`, no grant | **Allowed**; returned every `mid` on the node (12). |
| `FilesLs`/`FilesStat` on `mm://<private mid>:last/…` and `:cur/…`, non-owner session | **Allowed**, same as `/.mm/<mid>`. (An earlier version of this row recorded `invalid mimei id`; that was a defect in the probe, which truncated the URL at its first colon.) |
| the same calls with **no login at all** (guest), also from the internet to gen8's public port | **Allowed** |
| `MMOpenUrl`/`MFGetData` on `mm://<private mid>:last/…` or on `/.mm/<mid>/…`, non-owner or guest | `1101: Permission denied` (contents are protected on this route) |
| `MFOpenTempFile` for a non-owner session (the first step of a MApp-style `MFTemp2Files` write) | `1101: Permission denied`; the maintainers' unchecked-`MFTemp2Files` claim could not be exercised |
| `FilesMkdir` under `/.mm/<mid>`, no grant | `5006: Insufficient permissions Run as administrator` |
| after `files setright -u <uid> -d /.mm/<mid> -r write` (also on `/.mm/<mid>/photos`) | still `5006`; `listrights` shows the grant but the write path ignores it |
| after `mimei setright --mid <mid> <uid> 0x07276704` | still `5006`; `getright` reads that uid back as `Read` only |
| after `mimei setright --mid <mid> <uid> 0x07` (read+write+execute) | **Allowed**: `mkdir`, `cp ipfs/<cid>`, `mv`, `rm`, `flush` all succeeded |
| after `mimei setright --mid <mid> <uid> 0` | `5006` again |

Consequences:

- Writes under `/.mm/<mid>` are governed by the MiMei's per-uid right, which needs
  the write bit. Directory-level `files setright` grants do not apply there. This
  matches "follow the MiMei author's permissions"; it is not the same mechanism
  LifeDrive uses for `/lifedrive-work/<user>`.
- A session's writes land in `cur`. After the non-system `flush`, `last` was
  unchanged (still `QmSTU…`); only the commit moves it. The test did not call
  `MFSetCid` from that session, so who may commit through it is untested.
- **Directory and metadata reads are not gated by the MiMei's rights, on any
  path form.** `FilesLs` and `FilesStat` answer for `/.mm/<mid>`, `mm://<mid>:cur/`
  and `mm://<mid>:last/` to a non-owner and to a caller with no login, including
  for a MiMei with rights `0`. gen8's public port answered an anonymous call from
  another machine, and an anonymous `FilesLs("/.mm")` returned every File MiMei id
  on the node (13). Names, sizes and CIDs of a private tree are therefore visible
  to anyone who can reach the node, with or without the `mid` (a `mid` is enough
  without `/.mm`). The byte route `MMOpenUrl` does enforce rights, but a CID
  obtained from the listing can be fetched with no session from
  `GET /ipfs/<cid>`: gen8's public port returned `200` for a CID with no login,
  and minipc's loopback port did the same for a household identity record
  (status and byte count only; the content was not read).
- **What that means for LifeDrive on minipc.** The identity MiMei is a File-type
  MiMei, and an anonymous `FilesStat("mm://<identity mid>:last/")` returned its
  hash and size (5,271 bytes); `/ipfs/<hash>` returned the same size. Anyone
  holding the identity `mid` could therefore read that user's identity record
  without a session. The `mid` is not secret in the current design (it is in the
  pairing payload and the profile reply). The legacy drive and backups MiMeis
  there are empty directories after the catalog migration, so they expose
  nothing. The Database-type catalog and user-root MiMeis answered `type is
  MiMei` and `not ipfs file id`, so they are **not** reachable through the Files
  RPC.
- This is Leither behavior, to be reported to its maintainers; the application
  cannot fix it. Until it is fixed, treat any File-type MiMei's names, sizes and
  CIDs, and the bytes behind its CIDs, as readable by anyone.

Leither maintainers' memo (2026-10-14, "files-mm-read-permission", measured on a
temporary V0.24.62 node) confirms and explains these results. Their 2026-11-10 guide
for V0.24.73 (section 8.1) supersedes its read-gate plan and its claim that an existing
MiMei's default table cannot be changed:

- Reads under `/.mm/<mid>` are not checked: `FilesLs`, `FilesStat` and `MFLs`
  take no rights decision, and a MApp reading `/.mm/<mid>/secret.txt` as an
  unauthorized user or a guest received the contents of a MiMei created with no
  Guest right. So content, not only names and CIDs, was readable.
- The data plane (`mm://<mid>:<ver>` read through `MMOpenUrl`/`MFGetData`) does
  check `DataRight_Read`: `1101: Permission denied` for a MiMei created with no
  Guest right. The leak is the Files-namespace path, not the MiMei.
- Writes under `/.mm/<mid>` check the MiMei's `DataRight_Write`; `files setright`
  grants are not consulted there. This matches the table above.
- A per-user `setright` value contributes only its low byte (`0x07276704` becomes
  `0x04`, Read) plus the group slot defaults, which is why it read back as Read.
  The full table in `Right :072f6f04` is for `mimei create -r`: the low byte is the
  Guest slot, so `0x072f6f04` (the `mimei create` default) is Guest-readable and
  `0x072f6f00` is not.
- They list it as gap A and propose a read gate with `off`, `observe` and `enforce`
  modes (the `FilesGateMode` family), covering `FilesLs`, `FilesStat`, `MFLs` and
  `MMOpenUrl("files://…")`, judging `DataRight_Read` and failing closed when the
  subject is unknown. Not in V0.24.62.
- They also state that `MFTemp2Files` to a `/.mm/<mid>` path is unchecked when
  `FilesGateMode=off`, the default. This document has not tested that.

What LifeDrive needs from any such gate:

- Share verification, `FilesStat("", mm://<share>:last/<name>)` in
  `apps/lifedrive-identity/shares.go`, uses an empty session on a share MiMei
  created with `0x07276704` (Guest Read). "Fail closed on an unknown subject"
  must mean checking the Guest slot, not rejecting.
- The identity service reads drives and catalogs through `mm://<mid>:last` with
  the user's authority session, which authored the MiMei and always passes.
- The memo gates `/.mm/<mid>` paths, while LifeDrive uses `mm://` URLs with
  `FilesLs` and `FilesStat` everywhere. The tests above show those forms are
  equally ungated today, so a fix limited to `/.mm/<mid>` would leave the leak
  open. The gate has to cover `mm://<mid>:<ver>/…` as well, and must not reject
  the empty-session share check on a Guest-readable MiMei.
- The memo says `MMOpenUrl("files://…")` is not judged. In this test
  `MMOpenUrl` on `files:///.mm/<mid>/…` returned `1101` for a non-owner, so the
  byte route already refuses there; the unprotected route is the listing and
  `/ipfs/<cid>`, which a read gate on `FilesLs`/`FilesStat` alone does not
  close. Whether `/ipfs/<cid>` should require a session is a question for the
  maintainers.

**V0.24.80 (maintainers' reply, 2026-12-03):** the listing routes above are now
checked, `/ipfs/<cid>` stays anonymous by design, and blocks are served to any peer.
See section 8.1, "Read gate in V0.24.80" and "V0.24.81". The observations above remain the V0.24.62
record.

Not yet established:

- Whether a non-system session may commit (`MFSetCid`) a File MiMei it can write
  to through `/.mm/<mid>`.
- Whether this V0.24.62 read behavior was present on earlier releases.

Gen8 also has a root directory named `mm:` whose children are `<mid>:cur`
entries with hashes that differ from `/.mm/<mid>`. It exists for only the three
MiMeis that had a live `cur` tree. Its purpose is unknown; it appears to be an
internal cache of opened `mm://…:cur` trees.

The probe MiMeis `R8F75nZSJitgtGwPn952zk2bLye` (mark `claude-mm-probe-20261014`,
rights `72f6f04`), `xLAtmWH4DgvO4rBKFXoYEzPgQI7` (mark
`claude-mm-probe-private-20261014`, rights `0`) and `JSj2uUxGAe0e8BcVVqLn3Q9cmLg`
(mark `claude-mm-probe-share-20261014`, rights `0x07276704`, authored by a
throwaway identity whose key was deleted) remain on gen8; the CLI has no
command to delete a MiMei. The test identities, grants and probe binaries were
removed from gen8 and minipc.

#### Retaining a received IPFS file

The Leither repository's `lapi/lapi.go` pin interface and `Install.md` entry for
V0.18.36 document `IpfsPinAdd(sid string, r bool, ps string) error`. The path is
one string, not a variadic argument list. LifeDrive calls
`IpfsPinAdd(recipientSID, true, "/ipfs/" + cid)` on the recipient's paired node.
Unlike the Files calls, the pin path keeps its leading slash: on V0.24.23
`ipfs pin add ipfs/<cid>` fails with `invalid path "/ipfs/ipfs/<cid>"`.
Recursive pinning retains the complete DAG. The phone does not download and
re-upload the original to save it on that node.

A CID already present in a received link needs no sender lookup. For a share
token, resolve the sender's password/expiry gate first; then use `content_id`
or `FilesStat("", "mm://<share-mid>:last/<name>").Hash`. Do not substitute the
private drive MID or send the recipient's session to the sender.

To make a pinned item available to LifeDrive's existing Files context menu,
attach `ipfs/<cid>` (no leading slash, see the CLI table below) to the
recipient's Files tree with `FilesCopy`, flush the
tree, and commit with `MFSetCid`. This adds a reference to existing content, not
a second upload. Verify the committed `last` reference before reporting that
the item was saved in Files. An attachment failure can leave a valid pin;
report that partial result and allow a retry. Do not unpin it during rollback,
because other users or files on the same node may retain that CID.

This pin adapter was compiled against the documented RPC signature; live-node
pin permissions and availability still require deployment verification. See
[LifeDrive shared links](https://github.com/cfa532/LifeAlbum/blob/0876ac5a20e0b4f9225e63febe9426f8694795d9/docs/LIFEDRIVE_SHARED_LINKS.md) for the link and client contract.

### 5.3 File Operations

The installed CLI exposes the main file lifecycle through the `mimei` and `files` command families:

| Purpose | Representative CLI | Corresponding API responsibility |
|---|---|---|
| Create container | `mimei create --data-type file` | Create a File-type MiMei |
| Add local content | `mimei add --mid <mid> <path>` | Import a file or directory |
| Create directory | `mimei mkdir <path>` | Create a directory in the MiMei tree |
| Copy/link content | `mimei cp <source> <dest>` | Copy within the tree or attach an IPFS path |
| Replace root data | `mimei setdata --mid <mid> <filename>` | Set File-type content and commit metadata |
| Point to content | `mimei setcid --mid <mid> <cidpath>` | Set MiMei content from an existing CID path |
| Read/list | `mimei get`, `mimei ls` | Read files and enumerate directories |
| Commit | `mimei backup --mid <mid>` | Advance `last` from `cur` |
| Inspect | `mimei show --mid <mid>` | Read versions, rights, and state |

The node-level `files` family supplies mutable-filesystem operations such as `cp`, `mkdir`, `mv`, `rm`, `flush`, `ls`, and `stat`. Large or resumable uploads can use temporary-file APIs before attaching the completed immutable object to a File MiMei, either directly as a Mac/IPFS file or indirectly through a flushed Files tree.

The corresponding JavaScript MApp pattern verified against the installed API is:

| Purpose | JavaScript `lapi` operation | Contract |
|---|---|---|
| Create a File MiMei | `MMCreate(sid, appId, ext, mark, 1, right)` | Data type `1` is File; a non-auto mark deterministically resolves the same MiMei |
| Open writable state | `MMOpen(sid, mid, "cur")` | Returns the writable MiMei session used by operations on that MiMei |
| Open committed state | `MMOpen(sid, mid, "last")` | Opens the latest committed File MiMei version |
| Open a File-MiMei path | `MMOpenUrl(sid, "mm://<mid>:<ver>/<path>")` | Opens a file or directory from an ordinary File MiMei using its explicit versioned URL |
| Open a path from a MiMei handle | `MFOpenByPath(sid, mmsid, path, flag)` | Returns a resource session below an already opened File-MiMei root; flags require runtime confirmation |
| Enumerate an opened directory | `MFReaddir(fileSid, count)` | Lists directory entries; the repository example uses `-1` to request all entries |
| Write JSON-compatible data | `MFSetObject(fileSid, value)` | Stores structured application objects without Database calls |
| Read JSON-compatible data | `MFGetObject(fileSid)` | Reads a structured object from the selected MiMei version |
| Write bytes | `MFSetData(fileSid, bytes, offset)` | Supports bounded or resumable binary writes |
| Read bytes | `MFGetData(fileSid, start, count)` | Supports bounded range reads; `-1` may be used where the installed API permits read-to-end |
| Inspect size | `MFGetSize(fileSid)` | Completion should compare actual and declared byte sizes |
| Create staging file | `MFOpenTempFile(sid)` | Creates an upload staging handle outside the committed visible tree |
| Attach staged content | `MFTemp2Files(tempSid, "/appDrive/<path>")` | Places a completed temporary upload in the writable Files directory tree |
| Mutate directories | `FilesMkdir`, `FilesMv`, `FilesRm`, `FilesCopy` | Operate on ordinary paths under the writable `/appDrive` tree |
| Flush the tree | `FilesFlush(sid, "/appDrive")` | Returns the CID of the completed directory tree |
| Assign a flushed root | `MFSetCid(sid, mid, rootCid)` | Installed-runtime path for assigning a completed Files-tree CID to the File MiMei; returned version semantics must follow that runtime |
| Close a handle | `MMClose(handle)` or the installed file-close equivalent | Every successful or failed path must release opened handles |
| Snapshot/commit | `MMBackup(session, mid, memo, ...options)` | Creates a new immutable version and advances `last`; verify whether the installed binding expects an authenticated session or opened MiMei session |

The session contract deserves explicit verification. The repository API document names the first `MMBackup` argument `sid`, while its runnable database-backup example passes the `mmsid` returned by `MMOpen`. Existing JavaScript applications may use an author session obtained from `BELoginAsAuthor()`. This is API-version drift, not a semantic difference in what backup means. Adapters must probe or pin the installed signature rather than infer the required session type from the parameter name.

`MMBackup` and `MFSetCid` must likewise not be called blindly as two mandatory commits for one mutation. `MMBackup` is the general MiMei snapshot operation. `MFSetCid` is the installed File-MiMei path used to assign a completed root CID and may itself return the resulting version. The application adapter must follow the installed runtime's verified commit contract and expose one logical commit to callers.

#### Diagnosing a missing local File MiMei version

The [V0.24.74 maintainer review](../integrations/tweet/LEITHER_STRUCTURAL_ANSWERS_2026-11-16.md)
describes separate checks for metadata, versions and access:

| Check | What it establishes |
|---|---|
| `GetVar(sid, "mminfo", mid)` | Code `30000` (`No MiMei mid[…]`) means local metadata is absent. Code `1101` means the caller has no effective rights to read the metadata. |
| `GetVar(sid, "mmversions", mid)` and `GetVar(sid, "mmvernamed", mid, "last")` | Inspect local version records and resolve a local alias. Exclude `cur` from the version keys because it records update time. |
| `MMOpen(sid, mid, "last")` | For File MiMei with local metadata, the untyped `OpenMM ver is empty` error means the requested alias has no local version entry. DB MiMei handles an empty resolved version differently. |
| `MMGetRight(sid, mid, "self")` and the actual data read | Inspect the caller's rights. A successful open can still be followed by `1101:Permission denied` from `MFGetData` or `MFReaddir`. |
| `MiMeiShow(sid, dhts, mid)` | Look for a published record on the network. A miss or network failure leaves network existence unknown. |

Use a committed selector such as `last` or `release` for a read probe. Opening
`cur` can create an empty local file, and an empty selector can return a separate
version-lookup error. Version metadata describes the local version table. The
read itself confirms that the payload is usable.

### 5.4 Handle Ownership and Cleanup

Leither uses several handle types with different scopes:

- `sid`: authenticated API session.
- `mid`: stable MiMei identity.
- `mmsid`: opened MiMei/version session returned by `MMOpen`.
- `fsid`: opened file, directory, or temporary-file resource session.
- CID/Mac ID: immutable content identity, not a session.

A new MiMei has no `last` until the first commit. Inspect `GetVar(sid, "mmversions", mid)` before resolving `last` during initial creation; use `cur` while initializing. Check private data access through the MiMei Hprose APIs and rights, not by interpreting an application-asset `/mm/` HTTP response as a permission result.

Code must not substitute one kind for another merely because each is represented as a string. Opened MiMei and resource sessions must be closed on every success and failure path. Repository documentation names `MFClose` for file resources, while the current Go stub and examples expose `MMClose` for opened handles; the installed binding decides which close operation is callable.

### 5.5 File Paths as Relationships

File-oriented applications may represent parent-child relationships through directory nesting. For a cloud drive, the directory tree is the authoritative relationship graph and human-visible file names may be the stored path names, just as in a regular filesystem. Server entries must normalize paths, reject traversal and path separators in individual names, and define explicit conflict behavior.

### 5.6 Commit Cost and Node-Files Behavior Verified on V0.24.23

Observed on minipc (Leither V0.24.23, linux/amd64) on 2026-09-16, plus points
confirmed by the Leither maintainers the same day. Applications that commit large
File-type trees should read this before choosing a partition or commit policy.
The LifeDrive design that follows from it is in
[LifeDrive Backup Storage Plan](https://github.com/cfa532/LifeAlbum/blob/0876ac5a20e0b4f9225e63febe9426f8694795d9/docs/LIFEDRIVE_BACKUP_STORAGE_PLAN.md).

#### Commit pins the whole tree

`MFSetCid(sid, mid, rootCid)` records the version through
`backupWithFileId -> backupModifyInfo -> addRef`, and `addRef` runs
`IpfsPinAdd(recursive=true)` on the new root. The pin walks every block under the
root, not only the new ones:

| Tree committed | Blocks pinned | Pin duration |
|---|---|---|
| Small scratch tree | 13 | 31 ms |
| LifeDrive backup drive | 12,210 | 51.037 s |

Commit cost is therefore proportional to the size of the whole MiMei and grows
with every file added. Restructuring a tree into deeper directories inside one
MiMei does not help: the recursive pin still visits every block. Only a separate
MiMei is a separate pin root. A caller whose RPC deadline is shorter than the pin
sees a timeout while the commit still lands, so the result is ambiguous; retrying
pins the whole tree again.

#### References, pins and garbage collection (maintainer-confirmed)

- `MMAddRef` pins the referenced IPFS content; `MMDelRef` unpins it. `MMAddRef`
  is cheap and synchronous for content already on the node.
- Content referenced from a remote node is fetched over time; Leither handles
  that synchronization, and local path access waits for it.
- Garbage collection, which runs when disk space is low, removes only IPFS blocks
  with no remaining reference. It never removes ordinary files on disk.
- A reference to another MiMei is its MiMei ID, which does not change when that
  MiMei commits. Committing a child costs its parent nothing, and a
  references-only commit of the parent is cheap.
- Synchronization transfers only the committed `last` version, never `cur`.

Further maintainer statements in the group chat (2026-09-16 to 2026-10-13, no
version given; section 13.2):

- Content added with `ipfs add` (`IpfsAdd`) and not pinned can be removed by GC
  when space runs low. Inside a MiMei, retention is the reference: a reference
  pins its content, and content whose references are all gone is unpinned. An
  application that adds a reference when it publishes an object and deletes it
  when the object is deleted needs no separate pin, which is the rule the Tweet
  backend follows ([reference invariants](../integrations/tweet/DATA_AND_SYNC_CONTRACT.md#backend-reference-invariants)).
- Content in the node Files tree is never collected and needs no pin. For data
  used only on the local node, the maintainer recommends Files.
- Files is a Unix-like filesystem built on IPFS. Every write produces a new tree
  root; a backup turns a root into a read-only IPFS id.
- GC takes a long time on a large repository (measured on V0.24.76 below). The
  maintainer said on 2026-10-13 that the earlier slowness, leaks and memory use in
  Files had been fixed, and that a node then processed over 50 GB of data a day.

A report from the same chat, not reproduced here: pinning a received 300 MB file
took about half a day; `ipfs pin add` with the recursive flag failed at once and
succeeded without it; adding the same CID as a Tweet reference then failed with
`pin: promise channel was closed`.

#### GC scheduling and cancellation (V0.24.76, 2026-11-23)

Installed-help and runtime observations on gen8, Linux/amd64, API 1:

```bash
./Leither repo config --json
./Leither repo gc
./Leither repo gcstat --json
```

Run these from the directory of the running node, as its existing Leither
account. Discover the current process directory and verify the node identity;
do not select an old installation by a historical mount path.

`repo config` exposes `StorageMax`, `StorageGCWatermark` and `GCPeriod`. Its
installed help says periodic automatic GC runs only when
`RepoSize > StorageMax × StorageGCWatermark / 100`; this is a repository-size
watermark, not the host filesystem's available space. A periodic check below
that watermark does not force collection. The installed command reports that
configuration changes require a node restart to take effect.

An unconditional daily midnight run is a Leither node-maintenance policy. The
node operator can schedule the manual `repo gc` command with the operating
system's scheduler, with an explicit timezone and at most one active run per
node. Applications hosted by Leither should not each install their own GC job.
The command `date && sleep 17h && date && ./Leither repo gc && date` is a delayed
one-off run; it does not repeat daily. Setting `GCPeriod` to a day also does not
establish a midnight schedule or bypass the storage watermark.

The observed manual run spent hours scanning referenced DAGs on a FUSE-backed
block store. Goroutine snapshots showed the collector in Kubo's
`gc.ColoredSet`/`gc.Descendants`, while `IpfsPinAdd` calls waited for the
block-store pin lock. No reclaimed-space result was established during that
scan. A night-time start does not guarantee completion before the day begins.

`repo gcstat` reports the last manual collection's terminal state. The response
`{"recorded":false}` was returned while collection was active, so it is not a
progress indicator or proof that no GC is running. The installed CLI exposed no
GC-cancel command. Interrupting its client with SIGINT left the node-side
collector active; a controlled Leither service restart stopped that collector
and cleared queued pin operations. Such a restart affects every application
hosted by the node and is not part of ordinary application upgrades.

#### Choosing a commit path for File-type MiMei

| Operation on a type-1 MiMei | Result on V0.24.23 |
|---|---|
| `FilesFlush(tree)` then `MFSetCid(mid, rootCid)` | Commits the directory tree; pins the whole tree (above) |
| `MMBackup(mid)` after writing `cur` | Snapshots `cur` as bytes. `last` becomes a bytes node, not a directory (`FilesLs mm://<mid>:last/photos` fails with `LookupBySegment called on a bytes node`) |
| `MMOpen(mid, "cur")` then `MFReaddir` | `not a directory` |
| `MFOpenByPath(sid, mid, "/photos/a.txt", O_RDWR\|O_CREATE)` | Server panic in `mmfs.(*MTreeFS).OpenFileForFind` (`MTreeNode2WebDav.go:281`), returned as an RPC error |
| `MFOpenByPath(…, flag 0)` then `MFSetData` | Returns a handle; the write fails (`fullName=/photos/a.txt left=`) |

TweetBackendApp reached the same conclusion: commit File MiMeis with
`FilesFlush` + `MFSetCid` and never call `MMBackup` after `MFSetCid`. The
Leither file-operations guide (2026-09) calls `MFSetCid` the correct way to point
a MiMei version at an existing CID ("path C"), and uses `MMBackup` for database
and Mac-file MiMei.

`MFOpenTempFile` is refused for an ordinary user session (`1101: Permission
denied`); it needs the node's `mimei` service grant
(`lpki grantservice --target-nodes=<uid> --service=mimei -k <hostkey>`).

#### CLI `mimei` file commands

| Command | Observed |
|---|---|
| `mimei mkdir mm/<mid>/photos` | Creates the directory and flushes it to `last` (default `--flush=true`) |
| `mimei mkdir --flush=false` on a new MiMei | Succeeds but creates no `last`; later `mimei cp` fails with `ver[last] not find!` |
| `mimei backup --mid <mid>` after a flushed mkdir | `ver[cur] is not exist` |
| `mimei add --mid <mid> <file>` | Replaces the MiMei root with that file; later copies fail with `root can't be a file` |
| `mimei cp /ipfs/<cid> mm/<mid>/…` or `files cp /ipfs/<cid> …` after CLI `ipfs add` | `cannot get node from path /ipfs/<cid>: file does not exist`, because a leading slash names a path in the node's Files tree |
| `files cp ipfs/<cid> /path` (also `ipfs://<cid>` or a bare CID) | `filesCp ok` immediately after the add, including an 80 MB file |
| `mimei cp mm://<other-mid>:last mm/<mid>/…` | Hung 219 s without output; the server-side `MFCopy` continued after the client was killed |

`mimei cp` calls `MFCopy(src, dest, flush, overwrite)`, which opens the target
MiMei's `last` tree and writes the destination path into it. Leither's own help
for `files cp` documents adding local content as `ipfs add --pin=false <file>`
followed by `files cp /ipfs/<CID> <mfs path>`, a lazy copy that references only
the root; on V0.24.23 the source must be written `ipfs/<CID>`.

#### `IpfsAdd` and the session message queue

`IpfsAdd(sid, localPath)` (and CLI `ipfs add`) returns after the content is
stored; the log shows `AsyncIpfsAdd` and then `node2Ipfs2 cid=…` before the
call returns. It sends progress messages to the calling session. The CLI pulls
them. A service session that never calls `PullMsg(sid, timeout)` fills its
10-message queue, after which each send waits 3 s (`[DIAG] sendmsg-timeout`),
so a 104 KB add took 9 s. Draining with `PullMsg` restored sub-second adds.
Over hprose, declare the result as a map: an interface result that comes back
empty panics the Go client (`reflect: … returned zero Value`).

Adding files this way leaves their blocks unpinned, so the next `MFSetCid`
pins them as part of the whole tree: 19,616 blocks took 3 m 31 s.

#### Node Files tree performance

- `FilesStat` on a directory walks its subtree to total the size. On the
  12,210-block drive, `FilesStat("mm://<mid>:last/")` did not return within 45 s.
  Existence checks should list the parent with `FilesLs` instead.
- `FilesLs("mm://<mid>:last/")` returned in about 350 ms.
- Later the same day every node-Files listing hung: `files ls /`,
  `/lifedrive-work` and `/tweet-file-work` exceeded 60–120 s, while `mm://`
  listings still answered in 353 ms. Anything built on `FilesCopy`, `FilesFlush`
  or work-tree paths stalls node-wide in that state.
- `Leither.log` rotated a 270 MB file every 2–3 minutes during this period.

### 5.7 Improvements and Open Costs Rechecked on V0.24.27

Rechecked on minipc on 2026-09-19, after the node moved from V0.24.23
(2026-09-16) through V0.24.26 to V0.24.27 (installed 2026-09-19 15:06 CST).
Two behaviors improved; the commit cost that motivated LifeDrive's commit
policy did not. The LifeDrive consequences are recorded in
[LifeDrive Backup Storage Plan](https://github.com/cfa532/LifeAlbum/blob/0876ac5a20e0b4f9225e63febe9426f8694795d9/docs/LIFEDRIVE_BACKUP_STORAGE_PLAN.md).

#### `FilesRm` no longer requires a node-administrator session

V0.24.23 refused `FilesRm` for every session but the node administrator's,
even for a tree the calling household session had created under
`/lifedrive-work`. LifeDrive's identity service had to borrow a short-lived
local administrator passport solely to remove its own unpublished staging
trees. On V0.24.27 a household session creates a tree under `/lifedrive-work`
and recursively removes it with the same session: verified with a probe that
logged in through the household authority certificate, created
`/lifedrive-work/<probe>/nested`, and removed the tree in 1 ms. The
administrator passport workaround was removed from the identity service in
LifeDrive 0.7.37.

#### An identical, already-pinned root CID skips the pin

Since the 2026-09-18 upgrade, committing a root CID that is already
recursively pinned no longer re-walks the tree. The log records it directly:

```text
[p2p][I] IpfsPinAdd skipped 1/1 CIDs already recursive-pinned
[p2p][I] IpfsPinAdd done: 1/1 CIDs pinned OK dur=0s
```

A repeated or retried commit of an unchanged tree is therefore free, where
V0.24.23 re-pinned every block on every commit. Retries that previously
doubled the pin load now cost nothing.

#### A changed root still pins the whole tree

The skip compares root CIDs; it is not incremental pinning. A probe copied
the Mate 30 backup container's `last` (19,756 blocks) into a fresh MiMei and
committed:

| Commit | Root CID | Measured | Server log |
|---|---|---|---|
| First, identical to the already-pinned source root | unchanged | 3 ms | skip path |
| After adding one empty directory | changed | 3m44.5s | `pin add OK … blocks=19756 dur=3m44.534s` |
| After adding a second directory | changed | 2m26.4s | `pin add OK … blocks=19756 dur=2m26.404s` |

Small containers now show repeat commits of ~1,000-block trees at 128–164 ms
(first commit after idle ~7 s), consistent with a per-block walk rather than
a diff against the previous version. Commit cost therefore still grows with
the whole MiMei, LifeDrive's quiet-hours commit policy, per-device containers
and 3-minute commit deadline remain necessary, and incremental pinning (pin
only the new blocks of a changed root, or pin asynchronously) remains an
open request to the Leither team. The maintainer acknowledged the full-tree walk
on 2026-09-17 and said the optimization options would be examined; the group-chat
digest through 2026-12-01 records no release of incremental pinning.

### 5.8 Database MiMei Behaviour Verified on V0.24.27

Probed on minipc on 2026-09-19 with a throwaway identity and scratch type-`2`
MiMeis (`apps/lifedrive-identity/measure_catalog_test.go`, build tag `measure`).
These results decide how the LifeDrive household catalog commits
([Hybrid Storage](https://github.com/cfa532/LifeAlbum/blob/0876ac5a20e0b4f9225e63febe9426f8694795d9/docs/LIFEDRIVE_HYBRID_STORAGE.md)).

#### `MMBackup` cost follows the number of rows

One changed row, then `MMBackup`:

| Rows in the database | Backup time |
|---:|---:|
| 1,000 | 0.14 s |
| 10,000 | 1.6 s |
| 20,000 (60-byte values) | 1.4–1.6 s |
| 20,000 (600-byte values) | 1.5–1.7 s |
| 50,000 | 7.8 s |
| 100,000 | 28.4 s |

The cost tracks the row count, not the value bytes. `MMBackup` with nothing
changed returns the same version immediately. Commit many transactions and
back up once; never back up once per request.

#### One numbered version, a consistent snapshot

- Each `MMBackup` replaces the previous numbered version: `mmversions` read
  `["7","last"]`, then `["13","last"]`, then `["19","last"]`. There is no
  history of earlier database versions to retain or prune.
- A backup taken while other transactions commit is a point-in-time snapshot:
  over 9,000 concurrent transactions, `last` never held a row newer than the
  revision it recorded, and the commits were not blocked.
- `MMBackup` of a database that has never had a row written fails with
  `not exist`.

#### Transactions and reads

- `Begin`/`Hset`/`Commit` work per handle, at about 0.15–0.19 ms per `Hset`.
  `Rollback` discards the transaction's writes.
- `Hscan(handle, key, after, "", limit, false)` returns fields strictly after
  `after`, in order, at most `limit`; an absent hash returns an empty page.
- **`Hget` or `Get` of a missing field, and `MMOpen` of a missing numbered
  version, make the Go hprose binding panic** (`reflect: function created by
  MakeFunc using closure returned zero Value`) instead of returning an error.
  Read a database with `Hscan` only, and list versions with `mmversions`
  before opening one.
- Writes committed to `cur` and not yet backed up are visible to a new
  session.

#### References by CID

- `MMAddRef(sid, mid, cid)` accepts the node's own `Qm…` (CIDv0) identifiers,
  as `IpfsAdd` returns them. A `bafk…` CIDv1 and any `ipfs/<cid>` form are
  refused with `bad id`.
- References are counted per MiMei: two `MMAddRef` calls read back through
  `MMGetRef(sid, mid, "cur")` as count 2, and each `MMDelRef` removes one.
- A file imported with `IpfsAdd` and referenced this way stayed readable after
  its source file on disk was deleted.

#### Reading content by CID

- A household user session may **not** open `ipfs/<cid>` with `MMOpenUrl`
  (`1101 Permission denied`), nor a node Files-tree path; `/ipfs/<cid>` is
  `file does not exist`. `MFOpenMacFile` reads Leither's local `mac/` store,
  not IPFS content.
- `FilesStat` and `FilesCopy` do accept `ipfs/<cid>`.
- Leither's HTTP server serves `/ipfs/<cid>` with byte ranges (`206`) on the
  loopback upstream, without an RPC session.
- `MiMeiPublish` is refused for a non-author identity
  (`is not author, no publish rights`).

## 6. MiMei References

MiMei references connect one MiMei to another or retain referenced resources. They are separate from relationships inside one File-type MiMei tree.

Applications must maintain references explicitly because Leither cannot infer semantic relationships hidden inside application files. References are relevant when:

- A primary container points to a separately shareable File-type MiMei.
- One application references an independently stored object or collection.
- A container must retain an attached immutable resource.
- A provider must synchronize a direct child MiMei together with its parent.

Leither synchronization follows direct references, not an unlimited recursive object graph. Applications must therefore define their own traversal rules and use cross-MiMei references at intentional data boundaries.

## 7. Publication, Provision, and Synchronization

These operations have different meanings:

| Operation | Meaning |
|---|---|
| Backup | Commit `cur` as a new immutable version and advance `last` |
| Publish | Announce current MiMei information so the network can discover its state |
| Provide | Announce that this node can serve the MiMei's data |
| Find providers | Locate nodes that claim to serve a MiMei |
| Synchronize | Pull selected MiMei versions and data to the local node |
| Unprovide | Withdraw this node's provider announcement |
| Unpublish | Withdraw publication of the MiMei information |

#### Undocumented Variadic Options, and What `delref=false` Does

The installed `MMBackup` takes more parameters than the published spec shows.
`api/MiMei.md` documents `MMBackup(sid, mid, memo string) (ver string, err error)`,
but the live V0.24.02 signature is:

```text
MMBackup   func(sid, mid, memo string, opts ...string) (string, error)
MMAddRef   func(sid, mid string, fileids ...string) (int, error)
MMDelRef   func(sid, mid string, fileids ...string) (int, error)
```

TweetBackendApp's JavaScript entries pass `"delref=false"` into that tail on **all 39**
of their `MMBackup` calls, including pure additions. The Go port does the same on every
write path.

Probed on a live node, the option has **no observable effect**. Reading the reference
list back with `MMGetRef` after each arm, these four are indistinguishable:

| Option passed | Reference map after backup |
|---|---|
| none | unchanged |
| `delref=false` | unchanged |
| `delref=true` | unchanged |
| `zzz=nonsense` | unchanged |

Tested across a plain re-backup after a content change, and a full
`MMAddRef` → backup → `MMDelRef` → backup cycle. In every arm the added reference
survived a normal backup, and `MMDelRef` removed it regardless of the option.

The nonsense arm is the load-bearing control: **an unrecognised option is accepted
without error.** So an option being tolerated proves nothing about whether it is
implemented, and code that passes one cannot infer behaviour from the absence of a
failure. Do not read `delref=false` as a description of what backup does.

This was observed through `MMGetRef` on type-`2` (database) MiMei. An effect invisible
there — garbage collection of referenced object data, or different handling on
File-type MiMei — would not have shown up.

**The developer's account (2026-12-14, V0.24.86, `Backup.go:386-425`).** `MMBackup`
parses three options; unknown names are ignored silently:

| Option | Default | Effect |
|---|---|---|
| `rmlastver` | `true` | Deletes the previous `last` version, removing its references one by one. `false` skips the delete; old versions, their references and node MACs pile up |
| `delref` | `false` | `true` clears the **current** version's reference set. Do not pass it |
| `check` | `true` | Runs the full digest verification (about 25–30 s per catalog backup on gen8). `false` skips it and loses early checkfail detection; keep it |

`delref=true` as described there conflicts with the probe above, where the reference
survived. We have asked about this, and the question is open; see the
[reply record](../integrations/lifedrive/LEITHER_DATABASE_BACKUP_COST_ANSWERS_2026-12-14.md).
`delref=false`, as passed by TweetBackendApp and LifeDrive, is the default and harmless.
`MMBackup` holds the MiMei's write lock (`WithDataOpWLock`) for its whole run, so
writes to that MiMei wait for it.

A distributed application should not treat a write as fully replicated merely because backup succeeded. It can track separately:

1. Local commit success.
2. Publication success.
3. Required provider announcements.
4. Replica availability according to policy.

The normal distributed lifecycle is:

```text
mutate cur
   -> backup to last
   -> publish MiMei state
   -> provide from approved nodes
   -> verify providers and replica health
```

#### Source-directed synchronization on V0.24.74

The [2026-11-16 maintainer review](../integrations/tweet/LEITHER_STRUCTURAL_ANSWERS_2026-11-16.md)
identifies these `MiMeiSync` options:

| Option | Behavior |
|---|---|
| `SourcePeer` | Takes the source node's Leither ID. It bypasses provider discovery for the requested MiMei and still depends on reaching that node. |
| `WaitAllData` | Waits for referenced data as well. |
| `reclevel` | Sets the reference recursion depth, which defaults to two. |
| `WithoutIpfs` | Skips IPFS payloads. |
| `vers` | Parsed without effect in this revision. Verify the required version after synchronization. |

The bounded in-MApp call has a five-second wait budget. If it returns
`mapp call bounded: node is still working for this app`, the worker can continue
in the background. Recheck the required local version and read before retrying.
The platform's automatic no-provider retries are bounded at 1m, 5m, 15m, 30m,
1h and 2h. An explicit sync resets that retry state. These intervals describe
retry scheduling and give no guarantee that a replica will converge.

**Do not synchronize a MiMei this node already owns.** On V0.24.02, `SyncMiMei` panics
with a bounds error when the object exists but no *other* node provides it — the
provider list resolves to empty and is then indexed at `[0]`. The node reports it as a
recovered runtime error rather than a normal failure:

```text
SyncMiMei:(runtime.boundsError{x:0, y:0, signed:false, code:0x0})
  Leither/pnet.(*MiMei).getSyncInfo   dhtMiMei.go:495
```

Isolating cases: a MiMei with a genuine remote provider synchronizes cleanly; a
nonexistent MiMei is rejected earlier with a clean `30000:No MiMei mid[...]`; a MiMei
whose announced providers are all this node's own addresses panics. The node's own
background routines reach the same fault, so an application cannot avoid it entirely —
but it can avoid causing it by resolving the owning host first and skipping the
synchronize call when the owner is this node. That check is also correct on its own
terms: there is nothing to pull from yourself.

#### Sync results, version regressions and the writable copy (2026-09 to 2026-11)

Maintainer statements and node observations from the group chat (section 13.2).
Versions are given only where the chat gave them.

- **A sync no longer reports success without the new data (2026-09-02).** On
  2026-09-01, `mimei sync` on minipc printed `mimei sync ok` while `mimei show`
  still showed the old version; the version caught up later. The maintainer's fix:
  when no other provider exists and the network version is newer, `mimei sync`
  fails with `net version newer but no other provider found` and retries in the
  background. `mimei publish` on a node whose local copy is behind now synchronizes
  first, then publishes. Verifying a publishing node's data before republishing
  ([Tweet contract](../integrations/tweet/DATA_AND_SYNC_CONTRACT.md#publication-and-provider-roles))
  still applies.
- **A background sync could move a node backwards.** On 2026-10-08 gen8 held
  version 1416 of a MiMei and a background reference sync fetched 1396 from tahoe.
  The maintainer explained that the lookup of the source's version sometimes
  returns a lower one, and planned a check that versions only increase. On
  2026-10-13 tahoe showed a sequence regression after a recovery (network record
  2257, local 24). The chat records no release of the check; confirm the version
  after any sync.
- **A node can delete its own copy.** On 2026-10-10 the admin user's data
  disappeared from gen8. The maintainer's diagnosis: the network had not lost it
  (the only authoritative copy was on minipc); gen8's local copy had been removed
  by gen8's own sync path. The advice was to stop triggering sync retries on gen8.
  The fix was not recorded.
- **The backup database is synchronized; the writable version is not.** On
  2026-10-30 a node logged `BackupMDB lastBackupSeq1394 > lastUpdateSeq1384` and
  refused writes although `findprovs` showed every node at the same version. The
  maintainer: nodes synchronize the read-only backup database, so its sequence is
  current, while the writable current version on that node stays at the older
  number. This is the database-MiMei form of "synchronization transfers only
  `last`, never `cur`" (section 5.6). Write a MiMei on the node that owns it.

#### Single writer, many readers (maintainer guidance, 2026-10-30 and 2026-11-11)

The maintainer's rule for data that several users change: write each piece of data
on one node and read it from many. Many users writing one database cannot be kept
consistent in a distributed system (the CAP trade-off). Split a logical object
into original data with one owner, which only that owner writes (A's messages are
written only by A), and derive a merged view from the originals for queries and
display. The merged view never overwrites the original data. On 2026-11-11 the
maintainer said a platform design existed but needed substantial work and was
queued. The Tweet backend's owner-only writes follow this rule
([Tweet contract](../integrations/tweet/DATA_AND_SYNC_CONTRACT.md#caller-identity-and-account-control-debug-only-2026-11-11)).

#### Provider discovery and address announcement (2026-09 to 2026-10)

- On 2026-09-11 and 2026-09-14 a MiMei published from minipc returned
  `no provider found` from `findprovs` on another node; publishing again fixed it.
  The maintainer suspected a module left out in a large upgrade. The Tweet
  contract's guidance on this symptom is unchanged: investigate publication and
  discovery before adding `MiMeiProvide` calls.
- A node announces its public address only when at least four peers that reach it
  over IPv4 observe the same address. On 2026-09-18 a node with three such peers
  announced none; the maintainer called it an announcement condition, not a
  connectivity fault, which recovers within seconds once a fourth peer appears.
- V0.24.28 added the node's self-reported public address to the announced set. A
  V0.24.05 node behind NAT announced only temporary NAT ports (`<ip>:41163`); after
  upgrading to V0.24.28 or V0.24.29 it announces its configured port.
- The node setting `AddrsHidePrivate` hides LAN addresses from announcements so
  they do not crowd out the public address (compare
  [RUNTIME_ISSUES P13](RUNTIME_ISSUES.md#p13--provider-lists-hand-browsers-unreachable-private-addresses)).
- On 2026-10-10 minipc's port 8080 became unreachable from gen8, and port 8088
  worked. The maintainer said carriers have long blocked ports 80 and 8080. Choose
  another port for a node's public HTTP listener.

## 8. Identity, Sessions, and Rights

Leither identities are rooted in asymmetric keys. A node creates and retains a host key; its public-key digest identifies the node. The intended architecture uses certificates and passports for identity and delegated access, sessions for API use, and MiMei rights for authorization.

The upstream [key-authentication guide](https://github.com/3and4/Leither/blob/90362aef401c4d7ff53eb3573443f031f0be880f/doc/KEY_AUTH_GUIDE.md), dated 2026-09-06 and reviewed here on 2026-10-16, publishes a narrower supported contract: self-signed `CertFor=Self` passport login, the `IAuth` methods, key/certificate/passport CLI operations, and identity lookup with `GetVar(sid, "userid")`. It specifies Ed25519 with `sodiumv2` as the default for new keys. The same key derives the same user ID on different nodes, while authentication records remain node-local; synchronization of those records is not promised. `CertFor=Bind` and username/password login are outside that published contract.

The guide specifies a one-hour in-memory session lifetime and loss of sessions on node restart. Passport expiry is checked at login and does not shorten an already established session. These are upstream documented semantics, not a new runtime verification of every authentication path. In particular, they do not resolve the V0.24.62 Files-namespace and CID disclosure observations in section 5.2.

The installed CLI exposes `--key-file` on privileged operations such as `mimei publish` and `mimei setright`. Each user should have a distinct key; a shared node or application key would collapse user authority.

MiMei rights are stored per MiMei and recipient UID. The API shape is `MMSetRight(authorSID, mid, recipientUID, right)`, with `MMGetRight(sid, mid, uid)` available to retrieve the current value. The author SID identifies the authenticated authority making the change; the recipient UID is the stable identity receiving the permission. Consequently, the grant survives the expiry of the particular browser SID used by the recipient: a later authenticated SID is mapped back to the UID when File-MiMei data operations evaluate access. On MiniPC (2026-09-08), anonymous `MMOpen` returned a non-empty handle even with rights `0`, while `MFGetData` and `MFReaddir` both returned `1101:Permission denied`, through both loopback and public RPC. A successful open is not evidence of permission to read or list contents.

The `right` argument is not a Unix `rwx` mode. A per-uid grant is a *score* whose low byte is the explicit rights bits and whose second byte is the identity group; a MiMei's default table is one byte per group, with Guest in the low byte. The bit values, the groups and how the effective right is chosen are in section 8.1. (An earlier version of this paragraph described "Linux-style permission groups"; that was an inference and is superseded.) Software changing only part of an existing grant should read it with `MMGetRight`, update the intended bits, and then call `MMSetRight` with the resulting complete value.

Where the installed node's authorization behavior does not meet an application's requirements, applications may place a fail-closed compatibility authorization layer in front of Leither. Such a layer can enforce application rights and then execute an allowlisted operation with the owner's configured key, but this is application-level enforcement: a node administrator or anyone holding the owner key may bypass it. Applications must disclose that limitation and retain an adapter boundary for later native enforcement.

The private key file must remain outside distributed content, application repositories, logs, diagnostics, and client requests. It is an authority/signing credential, not a content-encryption key. Loss or compromise of the only owner key may cause loss or compromise of owner authority, so encrypted offline recovery and a tested future rotation procedure are required.

The CLI accepts common connection and identity options:

- `--node`: Target node URL, ID, or configured name.
- `--key-file`: Key used to authenticate or sign a request.
- `--ppt`: Passport file.
- `--dht-ids`: Selected DHT networks where supported.
- `--api-version`: Explicit API contract version.
- `--json`: Stable machine-readable command envelope.

Applications should use the corresponding APIs directly. The CLI remains valuable for administration, diagnostics, recovery, and reproducing an API operation manually.

### 8.1 Rights model and read/write enforcement on V0.24.73 (maintainers' guide, 2026-11-10)

**Source and status.** Leither maintainers' "Files and directory permission guide
(application developer edition)", dated 2026-11-10, written for V0.24.73 from its
source and behavior. It was received as a Markdown file and is summarized here; its
statements are maintainer claims, not runtime verification by this document. Check a
node's version first with `GetVar(sid, "ver")` or `/getvar?name=ver` (section 9.8).
Where it differs from the 2026-10-14 maintainers' memo summarized in section 5.2, this
guide supersedes it; the differences are listed at the end of this section.

Only two kinds of object carry rights: a **MiMei** (`mid`) and a **Files directory
object** (`ext=filedir`). Today a MiMei's read right is enforced on content reads and
can be tightened on an existing MiMei; a directory object's write right is enforced on
five Files RPCs; a directory object's **read right is stored but not enforced**. The
read gate has been decided but has no version or schedule.

#### Subjects

- A uid is the 27-character identity derived from a key. The same key is the same uid
  on every node; a new key is a new uid and loses every grant. Revoking one device of
  several sharing a key cannot be expressed in Leither.
- An empty session is **guest**. Guest has rights (the Guest byte of a MiMei's default
  table) but no uid and cannot write.
- The CLI run on a node with its default identity acts as the **node system identity**
  (host key), which passes the write gate unconditionally. Never use it to verify an
  ordinary user's rights.
- `Leither lpki id -i <key file>` prints a key's uid on its first line.

#### MiMei rights

| Item | Meaning |
|---|---|
| Author | The creator of the MiMei. The author always has every right; it cannot be removed. |
| Per-uid grant (`mm2user`) | `uid → score`. Low byte: explicit rights bits. Second byte: identity group. |
| Default table | The `right` given to `MMCreate`/`mimei create -r`: one byte per group. In use: Guest (byte 0), Owner (1), Manager (2), Member (3); bytes 4–7 are further groups. |
| Effective right | The explicit bits if they are non-zero; otherwise the default-table byte of the uid's group. Guest uses the Guest byte. |
| Change the default table of an **existing** MiMei | `mimei setright --mid <mid> all <table>` (second argument `all`, the mid itself, or empty means "whole table"). Needs Super; the author always passes. |
| Cache | Rights are cached for 30 minutes. A successful `mimei setright` invalidates the cache on the node that executed it. Propagation to other replicas is unverified. |
| Where to run | `mimei setright` is a local database operation: run it on a node that holds the MiMei, with the author's key or that node's system identity. On another node it reports that the MiMei does not exist. |

Rights bits: Execute `0x01`, Write `0x02`, Read `0x04`, Publish `0x08`,
Backup `0x10`, Manager `0x20`, Super `0x40`. Words accepted by `mimei setright`,
`files setright` and `mimei create -r`: `execute` (also `excute`), `write`, `read`,
`publish`, `backup`, `manager`, `super`, `operate` = `0x07`, `admin` = `0x60`,
`app` = `0x05`, `all` = `0x6F`, `none` = `0`. **Numbers are parsed as hexadecimal
with or without `0x`**: `10` means 16.

Groups (second byte of a score): `0` Guest, `1` Owner, `2` Manager, `3` Member,
`4`–`7` GroupN. A plain grant leaves the group at 0, so `files listrights` shows ordinary
members as `身份=Guest`; that echoes the group number and does **not** mean guest has
access. `score=0x300` means Member group with no explicit bits, so the Member byte of
the table applies; `mimei setright --mid <mid> <uid> 0x300` puts a uid in that group (the
maintainers call this form undocumented). `mimei getright --mid <mid> <uid>` also
accepts `guest` (the Guest byte), `all` (the default table) and `self` (the caller).

Default tables:

| Constant | Value | Guest byte | Use |
|---|---|---|---|
| `DataRight_Default_Group` | `0x072f6f00` | none | Private MiMei; the table of a new directory object |
| `DataRight_Default_Guest` | `0x072f6f04` | Read | MiMei readable anonymously; the `mimei create` default |
| `DataRight_Default_App` | `0x072f6f05` | Read + Execute | Read-only application data |

`0x07276704`/`0x07276705`, still used by LifeDrive, are the spelling before a
2026-09-24 correction. The Guest byte is the same (Read); they differ only in the Owner
and Manager bytes. New code should use `0x072f6fxx`. By the effective-right rule, a
table of `0` closes every group: only the author and uids with explicit grants have
access.

#### Making an anonymously readable MiMei private (no re-creation)

Grant first, then tighten; tightening first leaves a window in which intended readers
get `1101`.

```bash
Leither mimei show --mid <mid> -k <author key>                     # record the "Right" line for rollback
Leither mimei setright --mid <mid> <uid> read -k <author key>      # each reader
Leither mimei setright --mid <mid> <uid> operate -k <author key>   # each read/write member
Leither mimei setright --mid <mid> all 0x072f6f00 -k <author key>  # Guest byte -> 0
Leither mimei getright --mid <mid> guest                           # Effective Right: 0x00, Permissions: (none)
Leither mimei show --mid <mid> -k <author key>                     # Right line reads 72f6f00 (hex, no 0x)
```

Roll back with `mimei setright --mid <mid> all <recorded table>`. Removing a uid's
explicit grant (`… <uid> none`) returns it to its group default; it cannot block a
Guest-readable table. After tightening, guest and unauthorized content reads fail with
`1101`, but **names and directory structure remain listable** (see "What is checked on
reads"). Do not tighten a MiMei that backs a public share link: guest reading it is
what makes the link work. A share password only gates resolving the token, not a caller
who already holds `/mm/<mid>` of a Guest-readable MiMei.

#### Files directory objects

- A plain Files path such as `/family/photos` can be registered as a directory object.
  The object is itself a MiMei (`ext=filedir`) that carries rights only, no data. Its
  `mid` is derived deterministically from the node system identity, the normalized
  path, `filedir` and `MM_File`, so callers give only the path.
- Lookup starts at the target path and walks up to the **nearest registered ancestor**
  (itself, parent, …, `/`; depth limit 32). That one object decides; levels are **not
  merged**. A child object replaces its parent's member list for its subtree. There is
  no implicit object at `/`.
- A new object gets `0x072f6f00` (Guest none). If the object already existed,
  `files setright` does not overwrite its table; check it with
  `mimei getright --mid <dir-object mid> all` and tighten it with `mimei setright`.
- If the node changes its host key, every directory object stops matching and must be
  registered again.

```bash
Leither files setright -u <uid> -d /family/photos -r operate   # or write, read, none, 0x..
Leither files listrights -d /family/photos [--json|--raw]
```

`files setright` and `files listrights` **must run on the target node with its default
identity**. With `-k`/`-p` the object `mid` is derived from another identity, the gate
never finds it, and the command prints a `[warn]` ("dead object"). `files setright` is
idempotent. `listrights` is read-only; it names the deciding object and says when it is
an ancestor, and `--json` gives `default_right` (expect `0x72F6F00`). Never grant on
`/.mm/<mid>/…` with `files setright`: `.mm` writes check the data MiMei, so such a grant
is never consulted (section 5.2 measured this). Use `mimei setright` for MiMeis.

#### What is checked on writes

The Files write gate applies to five RPCs, `FilesMkdir`, `FilesRm`, `FilesMv`,
`FilesCopy` and `FilesFlush`, for each normalized target path:

1. Node system identity: allowed.
2. Empty or forged session: `5006`.
3. `/.temp/` and below: allowed (platform staging area).
4. `/.mm/<mid>/…`: the MiMei's `DataRight_Write`.
5. Other plain paths: allowed if the uid holds the `files` service (the old
   whole-namespace channel, which the maintainers have decided to retire from path
   decisions but which still works in V0.24.73); otherwise the nearest directory
   object's `DataRight_Write`; with neither, `5006` (`no-files-access` /
   `no-dir-object-right` in the log).

Outside this gate:

- WebDAV `/r/`, the only HTTP write surface, checks Write on the davroot MiMei and does
  not consult directory objects.
- `MFTemp2Files` (a MApp's temp-file-to-Files commit) is governed by a separate check,
  C3, whose default `off` means no check. A write path built on it is not protected by
  the Files gate.
- Node switch `FilesGateMode` in `SystemVars.json` changes only the plain-path branch:
  `off` (default) and `enforce` both reject, `observe` logs and allows. `off` does not
  turn the gate off. It is for platform rollout; applications must not depend on it.

#### What is checked on reads

| Read | Checked in V0.24.73 |
|---|---|
| `mm://<mid>:<ver>/…` content (`mimei get`, `MMOpenUrl` + `MFGetData`, `MFReaddir`) | Yes, `DataRight_Read`; `1101` when missing |
| HTTP `GET /mm/<mid>:<ver>/…`, `/mf/`, WebDAV `/r/` (davroot) | Yes, `DataRight_Read`; anonymous uses the Guest byte |
| `FilesLs`, `FilesStat`, `MFLs`, `INOpen`, `FilesCheck`, `files ls/stat` | No. `FilesLs` does not look at the session; `FilesStat`/`MFLs` resolve it but decide nothing, an empty session included |
| MApp `files://<plain path>` content | No per-directory check. The entry itself, when no `mid` is resolved, requires the system identity or the `mimei` service, otherwise `1101` |
| MApp `files://.mm/<mid>/…` | Resolves the `mid`; `MFGetData` then checks that MiMei's Read |
| MApp `files:///.mm/<mid>/…` (extra `/`, the documented example form) | Does not resolve the `mid`, so no MiMei check; only the entry requirement above |
| `FilesCopy`/`FilesMv` source | Read is checked only for a `.mm/<mid>` source copied or moved across areas; a rename in place is exempt; plain sources have no read right |

So today: anyone who can reach the node can list names and structure; a plain path's
content is readable by any identity that passes the `files://` entry requirement, with
no per-directory decision; a MiMei's content is readable according to its Guest byte
and per-uid grants. A directory object's `-r read` grant has **no consumer** today and
must not be described to users as read protection; a successful read proves nothing
about a grant. The maintainers have not verified whether ordinary user sessions hold
the `mimei` service by default. Using `mm://<mid>:last/…` as a `FilesCopy`/`FilesMv`
source may skip the read check (only `:cur` is normalized); this is unverified.

This table explains two section-5.2 observations. The `1101` measured on 2026-10-14
for `MMOpenUrl("files:///.mm/<mid>/…")` by a non-owner is the entry requirement, not a
MiMei read check. The anonymous `FilesLs`/`FilesStat` answers on `/.mm/<mid>` and on
`mm://` forms are the unchecked listing row.

#### Planned read gate (decided, not implemented, no version)

*As planned in the V0.24.73 guide. V0.24.80 shipped the `/.mm` and `mm://` part; the
reply does not say whether the plain-path and `/.user` rules below shipped. See "Read
gate in V0.24.80" below.*

- Scope: every plain path, not only `/.mm`. Order: system identity allowed; `/.temp/`
  allowed; `/.mm/<mid>/…` by that MiMei's `DataRight_Read`; `/.user/<uid>/…` by the
  nearest directory object and **denied when there is none**; other plain paths by the
  nearest directory object and **allowed when there is none**. A root object as an
  overall switch is possible later but not in this phase.
- Same semantics as writes (nearest object, no merging), cached, same commands
  (`files setright -r read`, `files listrights`).
- A switch of its own, not `FilesGateMode`; C3 for `MFTemp2Files` moves from
  `observe` to `enforce` in the same batch.
- Applications may register objects and read grants now; they take effect when the
  gate ships. Keep a version/capability check and do not claim read restriction
  before then.

Not expressible at all: different read rights for subdirectories inside one MiMei.
The unit is a MiMei or a plain directory object. The options are a separate MiMei per
independently granted directory (LifeDrive shares already do this), plain-path
directories once the read gate exists (losing MiMei versions), or a new platform
path-ACL mechanism.

#### Read gate in V0.24.80 (maintainers' reply, 2026-12-03)

The [maintainers' draft reply](../integrations/lifedrive/LEITHER_READ_ACCESS_ANSWERS_2026-12-03.md)
to LifeDrive's read-access questions reports these changes, released in V0.24.80 to
qxz, tx, minipc and homepi; gen8 followed by the evening of 2026-12-03, while AV1
still ran V0.24.74. The table gives the maintainers' description; our own probes
follow it.

| Route | V0.24.80 |
|---|---|
| `FilesLs`, `MFLs`, `FilesStat` on `/.mm/<mid>` and every `mm://<mid>:<ver>` form (`cur`, `last`, numbered) | Checked: subject (user or guest) × mid × Read. Denial `5006 Insufficient permissions` |
| `/.mm` itself | Judged as an ordinary directory object: listable where an object grants Read, system-only where there is none. Anonymous `FilesLs`/`MFLs`/`FilesStat("/.mm")` measured `5006` |
| `GetVar` `mmversions`, `mmvernamed`, `mimeiversions`, `mmrights`; `MiMeiShow`; `GetMiMeiStat`; `MMOpenUrl("files://…")` | Checked, `5006`. The `mmrights` check had been commented out |
| `IpfsPinLs`, `RepoLs` (list every CID) | System session only |
| `MFOpenMacFile` | The given mid must reference the file; one's own mid with another's file id is refused |
| `MMAddRef` | Refuses to register a file that already belongs to another mid unless the caller can read that mid. Whether "file" means a CID is not stated |
| Database record sync | Unchanged: always judged by the requesting node's identity |
| Guest-readable share MiMeis | Still readable, including an empty-session `FilesStat` on `mm://<share>:last/` |
| `GET /ipfs/<cid>` | **Not a rights route, by design.** A CID is the key; a leaked CID is not revoked |
| Bitswap and DHT | **Unchanged.** Bitswap answers any connected peer by CID; the provide strategy is `all`, so every stored CID, private ones included, is announced. Not changing this round (`#730`) |

Rights apply to every retained version of a MiMei. A rights change takes effect
immediately on the node that made it; 30 minutes is other nodes' cache TTL.

**Our probes on gen8, V0.24.80, 2026-12-03** (empty session, a household member's
drive, identity and catalog, all `0x00`) confirm the table and fill its gaps:

| Call | Result |
|---|---|
| `MMOpen` on a private File or Database MiMei | Succeeds; returns a handle |
| `MFGetData`, `MFReaddir` | `1101:Permission denied` (unchanged) |
| `FilesStat`/`FilesLs` on `mm://<mid>:last/`, `:cur/`, `:<n>/`, `/.mm/<mid>`, `/.mm`; `MFLs` | `5006` |
| `GetVar mminfo`; `MMGetRef` | `1101` |
| `Hscan`/`Hget` on a private database | `Forbidden operation! dbID=<mid> info.Right=0 r=4`, no numeric code |
| HTTP `GET /mm/<mid>:last/` | HTTP `500` |

So on V0.24.80 no read route we know of exposed a private MiMei's names, metadata or
contents, and denials came in four forms (`1101`, `5006`, the uncoded database
text, HTTP `500`). The exact probe list is in
[read-access questions II](../integrations/lifedrive/LEITHER_READ_ACCESS_QUESTIONS_2.md#what-we-measured-on-v02480).
V0.24.81 changed the denial forms and two of the rows above; see the next subsection.

#### V0.24.81: one denial code, ids as keys (maintainers' reply, 2026-12-04)

The [maintainers' reply to questions II](../integrations/lifedrive/LEITHER_READ_ACCESS_ANSWERS_2026-12-04.md)
describes V0.24.81, rolled out from 2026-12-04 to qxz, tx, gen8, minipc and homepi.
On 2026-12-04 gen8 and minipc reported `V0.24.81`; AV1 still reported `V0.24.74`.
Check a node with `GET /getvar?name=ver`; a node still on V0.24.80 behaves as in the
tables above.

| Route | V0.24.81 |
|---|---|
| Every read denial: content (`MFGetData`, `MFReaddir`), listings (`FilesLs`, `MFLs`, `FilesStat`), metadata (`GetVar` `mmversions`/`mmvernamed`/`mimeiversions`/`mmrights`/`mminfo`, `MiMeiShow`, `GetMiMeiStat`, `MMOpenUrl("files://.mm…")`), `MMGetRef`, database reads | `1101:Permission denied`. The database denial no longer carries `dbID`/rights; those go to the node log |
| HTTP `GET /mm/<mid>…` without Read | HTTP `403`, also without a session |
| Missing resource; real fault | `404`/missing; `500`, as before |
| `5006` | Only for operations that need an administrator right, such as the Files write gate |
| `MMAddRef(sid, target, ids…)` | Checks only `Write` on the target MiMei. The V0.24.80 ownership check is gone, so two users can reference the same CID |
| `MFOpenMacFile(sid, mid, fileid)` | No longer requires `mid` to reference `fileid`; a non-empty `mid` the caller can read suffices (data reads check Read on that `mid`). An empty `mid` is still refused |
| `/ipfs/<cid>`, bitswap, DHT | Unchanged. The DHT is Leither's own (`/ipfs/mimei/kad/1.0.0` WAN, `/ipfs/lan/kad/1.0.0` LAN), not the public IPFS DHT, but any publicly reachable Leither node may join it, and `provide=all` announces every stored CID |

Our anonymous probes on gen8 at V0.24.81 (the same private drive, identity and
catalog as above) returned `1101` for every read in the V0.24.80 probe table and
HTTP `403` for `/mm/`. `MMOpen` still returns a handle. We did not test `MMAddRef`
or `MFOpenMacFile`.

**The maintainers' model is now explicit: an id is the content.** A CID, and since
V0.24.81 a macfile id, opens the content for anyone who knows it, through `/ipfs/`,
bitswap or `MFOpenMacFile` with any readable mid (a Guest-readable share or tweet
is enough). MiMei rights decide which session may read through a MiMei; they are no
longer a boundary around the content itself. Leither will not filter the block layer
and does not plan data-plane encryption. An application that needs content to stay
unreadable without authorization must encrypt it before it enters Leither.

When content stops being served (same reply, section 4):

- Removing the last reference removes the CID's recursive pin, but blocks are deleted
  only when GC runs: `PeriodicGC` checks hourly and collects only above the watermark
  (default 90% of `StorageMax`). `repo gc` forces it.
- A CID still reachable from another pin or MFS root is kept and served.
- After GC, `/ipfs/<cid>` may still fetch it from another provider.
- A node that fetched a block through bitswap keeps it (pinned, or cached until its
  own GC) and serves it to other peers.
- Revoking a LifeDrive share removes the share copy's reference; the owner's catalog
  still references the CID, so it stays served. Revocation removes an access path,
  not the content.

#### What is announced, NAT, GC and keys (maintainers' draft reply, 2026-12-08)

From the [maintainers' draft reply to Leither questions III](../integrations/lifedrive/LEITHER_ENCRYPTION_AND_BROWSER_ANSWERS_2026-12-08.md),
about V0.24.81. These are source readings. We measured the parts on write paths and
NAT on 2026-12-09 on a V0.24.78 node behind NAT, and both held (see the record's
"Our measurements").

- **What is announced.** `Provide.Strategy = all`, the default when the repo config
  has no `Provide` section, announces every block when it is written to the
  blockstore: not at pin, backup or reprovide. Unreferenced blocks stay announced
  until GC removes them. The `Reprovider.Strategy = "roots"` line in `pnet/ipfs.go`
  is a leftover with no effect.
- **Database MiMeis are not blocks.** Their rows and backup versions live in the
  MiMei's own leveldb; a version id is a MAC digest; replication uses `MMSyncData`,
  gated by the mid's `DataRight_Read`. They are not announced, and not readable through
  bitswap or `/ipfs/`, unless an application announces a version explicitly with
  `MiMeiPublish`, `MiMeiProvide` or `DhtProvide`.
- **File MiMei writes.** Writing through a MiMei handle (`MMOpen` + `MFSetData`) goes to
  the MiMei's working area on disk (`mid/<mid>` under the Leither root); it becomes
  blocks, and is announced, at `MMBackup`. Measured: 300 KB written this way created no
  block until `MMBackup`. The CLI's `mimei setdata` writes and backs up in one step.
  Writing into MFS or `/.temp/` (`FilesWrite`, `MFOpenTempFile` + `MFTemp2*`) creates
  blocks, announced, as it is written.
- **Nodes behind NAT.** Announcements go out regardless. Peers already connected to
  the node, including nodes it dialled such as seeds, can fetch its blocks over that
  connection. Strangers usually cannot dial in: hole punching, relays, AutoNAT and
  port mapping are off by default (read them with `getvar?name=nat`). No setting keeps
  a node out of the WAN DHT or stops it serving connected peers; `DHTWanMode` client
  mode still announces and serves. Measured: a stranger could not fetch from a NAT node,
  but a node it had dialled fetched at once, and a stranger connected to that node then
  fetched the copy in under 2 s. NAT gives no practical protection to content.
- **No automatic block announcements visible** (measured 2026-12-09). `Leither --json
  ipfs findprovs <cid>` lists a node within seconds of an explicit `ipfs provide`. It
  listed no provider for blocks added up to an hour earlier, nor for the shared
  application's version held for days by three nodes. That contradicts the reply's
  `provide=all` statement.
- **MiMei announcements and `Provide.Enabled=false`** (measured 2026-12-09). A MiMei is
  announced only by an explicit `mimei provide`: one written and backed up but never
  provided is not found by `mimei findprovs` on another node. Setting
  `Provide.Enabled=false` in `ds/config` leaves explicit MiMei provides and `mimei sync`
  working, and does not stop a connected peer fetching a block whose CID it knows. Since
  no automatic block announcement was visible with it on, it made no measurable
  difference.
- **GC.** `RepoGC` and `IpfsPinRm` are for the node's system identity only (`1101`
  otherwise), and `repo gc` collects the whole repository. There is no per-CID release.
- **Keys.** Applications can sign (`Sign`, `SignPPT`) but Leither offers no
  encryption, sealing or per-user secret.
- **Browsers and streaming.** The Leither port has no TLS, and nothing lets a browser
  authenticate a node; an in-page check would arrive over the same plain HTTP. A node
  runs one call at a time per application (`entry.sem` of 1, not configurable),
  `Proxyget` returns a whole string, and there is no forwarding route or streaming
  entry.

#### Error codes

| Code | Meaning |
|---|---|
| `1101:Permission denied` | MiMei right missing (content read, MiMei write, `.mm` write). From V0.24.81 every read denial, listing, metadata and database reads included |
| `5006:Insufficient permissions Run as administrator` | Node-level right missing (Files write gate, node operations). On V0.24.80 only, also the read denial of the listing and metadata routes |
| HTTP `403` | From V0.24.81, `GET /mm/…` without Read (HTTP `500` on V0.24.80) |
| `2:session id is not safe!` | Invalid, forged or expired session (`ErrInvalidSid`); also an empty session used to write |
| `bad id <uid>` | The target uid is not 27 characters |

#### Changes from the 2026-10-14 memo

- Node switch `FilesPublic` was removed from the code on 2026-11-02.
- "The default table of an existing MiMei cannot be changed" is wrong:
  `mimei setright --mid <mid> all <table>` changes it.
- The planned read gate now covers every plain path, with special handling for `/.mm`
  and `/.user`, instead of only `/.mm/<mid>`. The memo's "fail closed on an unknown
  subject" now applies only under `/.user`; a MiMei path judges the Guest byte, which
  keeps LifeDrive's empty-session share check (section 5.2) working.
- `files listrights` and the read-gate status are new.

#### How the Files write gate was tightened (2026-09 to 2026-10)

The guide describes the result. The group chat (section 13.2) records the steps and
the grants that applications needed on the way:

| Date, version | Change or symptom | Resolution |
|---|---|---|
| 2026-09-18, V0.24.24 | `FilesRm` refused to the MApp author session ([P19](RUNTIME_ISSUES.md#p19--filesrm-is-refused-to-the-mapp-author-session)) | Maintainer: deletion was restricted too strictly, because part of a MiMei's data is written in the Files temporary area owned by the system user; relaxed. Section 5.7 verifies `FilesRm` for a household session on V0.24.27. |
| 2026-09-21 | Maintainer: `/.mm/<mid>/` is for ordinary users and applications, which should work inside their own areas | — |
| 2026-09-23, V0.24.30 | Rolled out at 12:49 with stricter Files writes. Eight minutes later minipc answered plain-path writes with `5006:Insufficient permissions Run as administrator`: it had `FilesPublic=false`, and the application's uid held the `mimei` service there but not `files`. | On that node: `./Leither lpki grantservice -t <uid> -s files -k hostkey.cfg` (step 5 of "What is checked on writes" above). |
| 2026-10-13, tahoe (macOS) | Posting a new tweet returned `5006` | `./Leither files setright -u <uid> -d /tweet-file-work -r write`, a directory-object grant. Maintainer: rights are being tightened step by step. |

The `files` grant is per node, while the need belongs to the application. The
maintainer agreed, promised a document, and described an application's data
regions, each of which can map to a Files directory so that its rights follow
from the mapping: the application's data for each ordinary user, the
application's data on this node, and the application's data across the network.
No such document or version was recorded by 2026-12-01.

#### LifeDrive mapping (checked against LifeAlbum source, 2026-11-11)

The guide's LePan case assumes one Guest-readable drive MiMei per user. In LifeAlbum
source that holds only for the legacy, non-household mode: the MApp creates the drive,
share, upload-scratch and QR-login MiMeis with `creationRight()`, which is
`driveRight = 0x07276704` without a household (`apps/lifedrive-server/common.go`,
`household.go`). With a household it is the household's `private_right`. The identity
service creates each user's drive, identity, backups, avatar, catalog and upload-scratch
MiMeis with its configured `private_right` (`config.example.json` has `0`, every group
closed) and verifies the value with `MMGetRight`. Its share-content MiMeis
(`apps/lifedrive-identity/shares.go`) are created with `0x07276704` on purpose, so share
links resolve without a session. The `private_right` configured on each node has not
been checked here.

For a household drive whose `private_right` has a zero Guest byte, the MiMei table is
therefore already closed, and what remains open is the unchecked listing row. Names, sizes and CIDs of a private File MiMei can be listed
by anyone reaching the node, and `/ipfs/<cid>` serves the bytes (section 5.2). The
planned read gate covers `/.mm/<mid>`; the guide does not say whether it also covers
`FilesLs`/`FilesStat` on `mm://<mid>:<ver>/…`, nor whether `/ipfs/<cid>` will require a
session. Those remain questions for the maintainers.

Open questions the maintainers list: per-user versus per-device uid granularity in the
identity service and the configured `private_right`; long-term public-share semantics
after tightening (Guest byte versus a future ticket/guest grant); the read gate's
version; and whether per-subdirectory rights in one tree would be split MiMeis or a
new platform path ACL.

LifeDrive asked about these reads in the
[read-access memo of 2026-12-02](../integrations/lifedrive/LEITHER_READ_ACCESS_QUESTIONS.md).
The [2026-12-03 reply](../integrations/lifedrive/LEITHER_READ_ACCESS_ANSWERS_2026-12-03.md)
closes the listing on V0.24.80 and keeps `/ipfs/<cid>` and bitswap open ("Read gate in
V0.24.80" above). The paragraph above describes V0.24.73. The follow-ups in
[read-access questions II](../integrations/lifedrive/LEITHER_READ_ACCESS_QUESTIONS_2.md)
were answered on 2026-12-04 ("V0.24.81" above): every read of a private MiMei is
denied, but CIDs and macfile ids open content for anyone who knows them, so
LifeDrive must encrypt content itself if it is to stay private.

### 8.2 Signing in from a client: username/password and key (verified 2026-11-11)

**Source and status.** Runtime probes made while adding caller identity to the Tweet
backend. Two nodes: a macOS node on **V0.24.47** (loopback) and gen8 on **V0.24.73,
linux/amd64** (public address). The probes used a Go client (hprose-golang v3.0.16
over `/ws/`) and the Tweet iOS app (Objective-C hprose over HTTP `/webapi/`). Each row
says where it was observed. The upstream key-authentication guide still places
username/password login outside its supported contract; this section records what the
binaries did, not a promise.

#### Username and password (`byname`)

| Call | Result | Observed on |
|---|---|---|
| `Register(name, pass, "")` with no session | Returns a 27-character uid. Anyone who can reach the node can call it. | V0.24.47, V0.24.73 |
| `Register` with a name the node already holds | `5022:name exist：<name>` | V0.24.47 |
| `Register` and `Login` with a 27-character name shaped like a mid, containing `-` and `_` | Accepted like any other name; names are case-sensitive, and the uid itself does not work as a name | V0.24.78, 2026-12-15 |
| `Login(name, pass)` | Returns `{Uid, Sid}`; the sid is 40 hex characters and `GetVar(sid, "userid")` returns the same uid | V0.24.47, V0.24.73 |
| `Login(name, pass, "byname")` | Same result as the two-argument form | V0.24.47 |
| `Login` with a wrong password | `1102:login info error` | V0.24.47 |
| `SetUserInfo(sid, {"newpass": new})` | Returns no error; afterwards the old password fails with `1102` and the new one signs in as the same uid | V0.24.47 |
| `SetUserInfo(nodeSid, {"userid": uid, "newpass": new})` from `lpki runscript` (node identity), resetting another user | Applies to that user about half the time and always returns `setUserinfoByMap k=[userid] …`; see [RUNTIME_ISSUES P20](RUNTIME_ISSUES.md#p20--setuserinfo-with-userid-sets-the-new-password-only-sometimes) | V0.24.47, 2026-12-01 |

The account exists only on the node that registered it, as the guide states for all
authentication records. An application that wants "sign in from anywhere" has to send
the user to that node. An application cannot stop `Register`: a MApp is not consulted.
What it can do is refuse to create its own account object for a Leither user it did
not expect.

#### Key sign-in from a phone

A node-issued identity lets a non-Go client sign in with `LoginWithPPT` without
implementing Go's gob encoding:

1. On the node: `lpki genkey`, `lpki gencert -k <key> -m "name=<name>"`,
   `lpki signppt -c <cert> -p 15 -m "CertFor=Self"`. Keep the passport's `SignerID`
   (the uid) and `SignerInfo` (the certificate, base64 of a gob), and the 32-byte seed
   from the key file's `Sk` (seed followed by public key).
2. On the client: build `Data = "CertFor=Self;EndTime=<t>;SignTime=<t>;"`, sign those
   bytes with Ed25519, and send
   `{Signature (standard base64), SignerID, SignerInfo, KeyType: "sodiumv2", Version: 1, Data}`
   as a JSON string to `LoginWithPPT`.

| Observation | Observed on |
|---|---|
| A passport minted this way, with the time fields in the **legacy** form `yyyyMMddHHmmssUTC`, is accepted and the returned uid equals `SignerID` | V0.24.47, V0.24.73 |
| `LoginWithPPT` is reachable over HTTP `/webapi/` as well as `/ws/`, on the same endpoint a client uses for `RunMApp` | V0.24.73 (iOS) |
| The Objective-C hprose client receives the `LoginReply` struct as a dictionary with keys `Sid` and `Uid` | V0.24.73 (iOS) |
| For a certificate made with `gencert -m "name=<name>"`, `SignerInfo` can be rebuilt byte-for-byte from the certificate signature, uid, public key and name, using the fixed gob prefixes in LifeDrive's installer. A QR code can therefore carry the seed and the 64-byte signature instead of the ~770-character certificate. | V0.24.47, V0.24.73 |

The reconstruction is checked, not assumed: `TweetBackendApp/tweet-owner.sh` compares
the rebuilt certificate with Leither's own and prints a compact code only when they are
equal. The layout is shared by LifeAlbum's installer and apps and by Tweet-iOS
(`OwnerIdentity`); a Leither release that changes the certificate encoding breaks the
compact form but not the full identity file.

#### Reading the caller's identity inside a MApp

- A client passes its login sid as an ordinary request parameter and the MApp calls
  `GetVar(thatSid, "userid")`. Verified in the Tweet Go MApp on V0.24.73 for both a
  `byname` session and a key session; LifeDrive's MApp does the same.
- Use a parameter name of your own. `sid` is also what one entry hands another and
  what the forwarding path removes before a cross-node `RunMApp`. Tweet uses
  `usersid` for the client credential, which is resolved on the issuing node.
- A 40-hex string the node never issued did not resolve to a uid. The probe could not
  tell whether `GetVar` returned an error or an empty value, because the MApp treats
  both as "Session invalid".
- The session is a bearer credential for as long as it lives (one hour, lost on
  restart). Redact it in request logs, as with a password.

### 8.3 Frozen author login and storage migration on V0.24.74

The [2026-11-16 maintainer review](../integrations/tweet/LEITHER_STRUCTURAL_ANSWERS_2026-11-16.md)
describes `BELoginAsAuthor` as frozen since 2026-09-03. Existing calls are
observed through `[BELA-CALL]`. External MApps count as external usage, and
removal is observation-driven with no fixed deadline or CI enforcement.
The freeze bars new dependencies on the API.

`BELoginAsApp` stores only `SessionKey_AppID`. `MMCreate` needs
`SessionKey_UserID`, and backup, release and reference operations resolve a
user session or the identity on an opened MiMei handle. With the required
rights granted to its app ID, an app can open and maintain an existing MiMei
using that handle. `BEOpenAppDataApp` opens the application's author-owned DB
data region. An application whose model creates one author-owned MiMei per
object still lacks a complete migration path. Creation needs an author identity,
and first publication needs author signing authority.

On 2026-11-16 the maintainer also corrected a claim that `BEOpenAppDataNode` no
longer works: it works, is still called in production, and opens the data region
of the node identity.

## 9. API Boundaries

There are three distinct integration surfaces:

1. **CLI:** Complete administrative surface with structured JSON for supported commands.
2. **External API/RPC:** Programmatic counterpart of CLI operations and the preferred integration when an application needs the full node capability set.
3. **In-container MApp API:** The runtime interface supplied to application code running inside Leither. JavaScript entries receive `request` and `args` and use built-in `lapi` operations.

The public repository adds two useful forms of evidence inside those boundaries:

- `lapi/stub.go` describes the currently exported Go RPC client surface and handle/result types.
- `example/rpc/` demonstrates intended call sequences, including authentication, opening a MiMei, operating on the returned session, backup, temporary files, the node Files filesystem, and read-back.

Neither is automatically the contract of a newer installed binary. Repository Markdown, generated/client stubs, runnable examples, JavaScript MApp bindings, CLI help, and the binary can evolve at different times. A missing function in the current Go stub does not prove that the installed CLI or JavaScript runtime lacks the capability; conversely, a function described in an older Markdown file is not callable evidence.

CLI automation should request `--json` where supported and parse the documented envelope rather than terminal prose:

```json
{"exit_code": 0, "data": {}, "error": null}
```

An application-level MApp response is a separate contract and may use its own versioned success/error envelope.

TweetBackendApp demonstrates the JavaScript MApp model: plain handler files use built-in APIs for author login, MiMei creation/opening, temporary binary files, file objects, backup, publication, provider routing, and calls to other application entries. Its database-oriented persistence is an application choice and should not be generalized to file-oriented products.

The currently exposed in-container Go interface is not evidence of the complete JavaScript `lapi` surface. The installed CLI operations have corresponding APIs, but an application must confirm the exact JavaScript function names and argument contracts against its installed Leither version before freezing its adapter.

A file-oriented server application can therefore run inside Leither as dependency-free JavaScript and call File-type MiMei APIs directly. External API/RPC and CLI JSON remain important for administration, diagnostics, recovery, and capabilities not intentionally exposed to foreground clients; they do not require a separate Go or Node.js product server.

### 9.1 MApp Runtime and Entry Routing

Leither supports Go and JavaScript MApps, but their entry structure differs:

- A JavaScript MApp uses one self-contained `.js` file per entry. The filename without `.js` is the entry name. The file evaluates an expression such as `((request, args) => { ... })(request, args)` and uses the injected `lapi` global.
- A Go MApp is one flat interpreted package with a `RunMApp` function and an internal dispatch table. In container mode, the routing layer may place the effective entry name in `Request["entry"]` even when the positional `Entry` argument is empty.

MApps run inside the Leither interpreter and are not independent Node.js or native server processes. Go MApps must stay within the exact standard-library, third-party-package, and `lapi` allowlist registered by the installed interpreter.

A JavaScript MApp has **no module loading of any kind**. `require` exists as a
function, but on V0.24.02 every call fails with `GoError: Invalid module` — sibling
files in the same application, Node built-ins such as `fs` and `path`, and third-party
packages alike. Verified by probe.

Two consequences for application structure:

- Every entry file must be wholly self-contained. Shared helpers cannot be imported and
  must be repeated in each file, or generated into it by a build step before upload.
  TweetBackendApp's JavaScript entries repeat their response-wrapping helpers in 65 of
  68 files for exactly this reason; it is a platform constraint, not an oversight.
- An entry that calls `require` is dead on arrival — it throws on that line every time.
  A JavaScript entry needing filesystem, archive, or subprocess work cannot be written;
  the capability has to come from `lapi` or move out of the MApp entirely.

A JavaScript entry file must also **invoke** itself. The file is evaluated as an
expression and must end with the call, or the entry returns nothing and the caller sees
HTTP 200 with an empty body:

```javascript
((request, args) => {
    // ...
    return result
})(request, args)     // the trailing call is required
```

Deployment automatically registers the HTTP execution route:

```text
GET /entry?aid=<application-id>&ver=<version>&entry=<entry-name>
```

The documented `/entry` parameters are:

| Parameter | Meaning |
|---|---|
| `aid` | Backed-up application ID |
| `ver` | Application version, normally `last` for clients and `cur` only during controlled development |
| `entry` | JavaScript filename or Go dispatch entry |
| `mid` | Optional MiMei data source selected by the application contract |
| `nid` | Optional remote node identifier for cross-node execution |

`/entry` is useful for simple GET-style calls, operational checks, and debugging. It is not the preferred transport for chunked binary application traffic.

In the [V0.24.74 source reviewed by the maintainers](../integrations/tweet/LEITHER_STRUCTURAL_ANSWERS_2026-11-16.md),
cross-node forwarding drops the request's `sid`. The receiving `RunMApp`
RPC has no session argument or context from which the receiving MApp can learn
the transport identity. The calling node uses its transport session to obtain
`nodeappcode`, a bearer credential scoped to a target app. A platform-provided
`fromnid` would require an RPC or request-authentication change. The decision
was still open on 2026-11-16.

### 9.2 Go MApp Interpreter Contract

The TweetBackendApp Go port supplies a tested model for Go applications hosted by Leither:

- The uploaded source is compiled by Leither's `ixgo` interpreter, not executed as a prebuilt native binary.
- The application is one flat package named `lapp`; subpackages are not part of the promised MApp format.
- The package exposes one `RunMApp` function and performs its own entry dispatch.
- `go.mod` is useful for local syntax and type checking but is not read when Leither builds the uploaded application.
- Runtime imports must use the exact paths registered by Leither, including `Leither/lapi`.
- In local CLI mode the entry may arrive in the positional `Entry` argument. In deployed/container mode, verified versions may place it in `Request["entry"]` while leaving `Entry` empty. A portable dispatcher checks both.
- Do not leave legacy JavaScript MApp files whose entry names overlap the Go
  dispatcher's entries. On V0.24.05, `darwin/arm64`, a Go LifeDrive package compiled
  and dispatched correctly after those previous JavaScript server entries were
  removed. Browser objects such as `lifedrive.js` have a distinct name and are
  loaded through the web bootstrap rather than invoked as server entries. Re-probe
  mixed Go/browser packages after a Leither upgrade.
- Clients should address a backed-up version such as `last`. A verified runtime served a stale compiled `cur` after source upload until application backup created a new version.
- `--local` is suitable for read-only and dispatch probes, but a verified runtime did not provide author identity there, causing `BELoginAsAuthor` writes to fail. Container-mode testing is required for authorized mutations.

#### Interpreter-Provided Go Packages

Leither exposes an allowlisted package environment rather than unrestricted module
download, **and the allowlist changes between versions — it has shrunk.** Several
packages listed by earlier revisions of this document no longer resolve.

Verified on **V0.24.02, linux/amd64**, by compiling a one-import probe MApp on the
installed node. An unavailable import fails at compile time with
`could not import <path> (not found package)`.

| Import path | V0.24.02 | Note |
|---|---|---|
| `errors` | available | proven in production |
| `fmt` | available | proven in production |
| `io` | available | proven in production |
| `os` | available | probe returned `os.PathSeparator` |
| `sort` | available | proven in production |
| `strconv` | available | proven in production |
| `strings` | available | proven in production |
| `time` | available | probe returned `time.Second` |
| `encoding/json` | available | full `Marshal`/`Unmarshal` round trip verified, map keys sorted |
| `Leither/lapi` | available | in-container Leither API |
| `bytes` | **not found** | listed as available by earlier revisions |
| `encoding/gob` | **not found** | listed as available by earlier revisions |
| `net/http` | **not found** | listed as available by earlier revisions |
| `crypto/sha256`, `crypto/ed25519` | **not found** | no in-app hashing or signature verification |
| `unicode/utf16` | **not found** | surrogate-pair handling must be written by hand |
| `github.com/shirou/gopsutil/*` | **not found** | `mem` tested |
| `github.com/hprose/hprose-golang/v3/*` | **not found** | `rpc/core` tested |

Two consequences follow from the absences rather than the presences:

- Missing direct imports do not imply missing Leither capabilities.
  `InitStubByUrl(stub, url)` is an exported Go stub helper, not the public HTTP
  API. It provides outbound Hprose RPC without importing `net/http` or Hprose
  into the MApp. The current helper
  converts HTTP URLs to WebSocket URLs and appends `/ws3/`; supply an origin,
  not an endpoint path. Cryptographic operations likewise require a supported
  wrapper when their direct imports are unavailable. On 2026-09-08, MiniPC
  successfully ran the interpreted LifeDrive Hprose stub against the loopback
  identity service and returned an encrypted authorization response. This
  verifies the wrapper, not direct Hprose package imports.
- `encoding/json` is available and sorts map keys, so a hand-written JSON encoder is
  not required for deterministic output.

Do not infer the package set from a successful local `go build`, and do not carry a
package list forward across a version upgrade. Re-probe against the installed binary.

Import availability is not sufficient proof of correct behavior. On the verified Go-MApp runtime, `init()` functions and package-level variable initializers did not run: variables silently retained their zero values. Consequently:

- Construct dispatch tables, maps, sentinels, and configuration inside functions or an explicit per-call initialization path.
- Do not depend on imported libraries whose correctness requires package initialization until their required operations pass an installed-runtime probe.
- Treat a successful local `go build` only as a syntax/type check, not as a runtime-compatibility test.

#### Reaching lapi Capabilities Not on the Published Interface

`lapi.GetLApi()` returns a value typed as the `lapi.LApi` interface, but the object
behind it is a `*frame.LApi` whose method set is **larger**. Several operations exist
on the concrete value, are absent from `lapi.LApi`, and are absent from
`github.com/3and4/Leither/lapi` at every published version, so an application written
against the published interface cannot see them and will conclude they do not exist.

Verified present on V0.24.02, with signatures read from the live node using
`fmt.Sprintf("%T", ...)`:

| Method | Signature |
|---|---|
| `MiMeiSync` | `func(sid, dhts, mid string, param map[string]string) error` |
| `MiMeiPublish` | `func(sid, dhts, mid string) ([]lapi.DhtReply, error)` |
| `MiMeiProvide` | `func(sid, dhts, mid string) ([]lapi.DhtReply, error)` |
| `MiMeiUnprovide` | `func(sid, dhts, mid string) ([]lapi.DhtReply, error)` |
| `MiMeiUnpublish` | `func(sid, dhts, mid string) ([]lapi.DhtReply, error)` |
| `MiMeiIsProvider` | `func(sid, mid string) (bool, error)` |
| `RunMApp` | `func(entry string, req map[string]string, args []any, opts ...string) (any, error)` |

The `dhts` argument selects which DHTs to act on; `""` means all, which is what the
JavaScript runtime passes.

Reach them by asserting the handle to a locally declared interface, one per operation:

```go
type mimeiSyncer interface {
	MiMeiSync(sid, dhts, mid string, param map[string]string) error
}

if s, ok := api.(mimeiSyncer); ok {
	err := s.MiMeiSync(sid, "", mid, param)
}
```

This keeps the application importing only `Leither/lapi`. The internal `Leither/api`
package also exposes them, but its `GetLApi()` hands back `*frame.LApi` directly, which
couples the application to a node-internal type for no benefit. An assertion also
degrades safely: on a build without the method the assertion fails and the caller can
report an unavailable capability instead of failing to compile.

`Ed25519Verify` is **not** reachable by any route tested. Applications that verify
signatures must treat that as unavailable rather than degrading to a well-formedness
check that reads like verification.

#### Interpreter Memory Cost Per Request

Each Go MApp request retains interpreter compilation state that is never released.
Measured on two independent nodes, same trivial entry, 30 sequential requests, with a
JavaScript MApp on the same node as control:

| Node | Go MApp | JavaScript MApp |
|---|---|---|
| Node A | +609 MB (20.3 MB/request) | +22.7 MB (0.76 MB/request) |
| Node B | +242 MB (8.1 MB/request) | +22.7 MB (0.76 MB/request) |

A heap profile of a node holding 610 MB is dominated by compilation, not application
data: `ixgo.(*function).regInstr`, `go/types.(*Checker).recordTypeAndValue`,
`go/ssa.createFunction`. Goroutine count stays low, so this is retention, not leaked
concurrency.

The operational consequence is severe and easy to misdiagnose. Past roughly 3 GB a node
still answers a plain HTTP probe in milliseconds while every application call takes
minutes, so port-level monitoring reports the node healthy while clients time out. One
node was measured answering `HEAD /` in 8 ms and a trivial `health` entry in 2 m 3.8 s.

V0.24.05 is materially better but does not yet prove the retention is gone. A
LifeDrive probe on `darwin/arm64` uploaded 128 MiB in eight 16 MiB `upload_write`
calls, then trashed and purged the test object. The complete 12-call sequence took
about 2.44 seconds and process RSS rose from 257,984 KiB to 300,800 KiB. That
42 MiB upper bound includes upload/IPFS buffers and was not separated with a heap
profile, so it cannot be labelled entirely as interpreter retention; it also did not
return immediately after the probe.

Use large bounded chunks to reduce invocation count, monitor the RSS of the process
that owns the listening socket, and remeasure after every Leither upgrade. Scheduled
restarts remain a prudent guard until a long-run V0.24.05 heap profile demonstrates
that compilation state is released.

#### One Call at a Time per Application, and the `/entry` Writer (verified on V0.24.74, 2026-11-16)

Measured on gen8, V0.24.74, with the LifeDrive Go MApp. A `GET /entry` call
streamed a 688 MB file into the entry's `io.Writer` in 29.6 s (about 23 MB/s).
A `health` call for the same application, sent 1 s after the stream started,
answered after 28.6 s, when the stream ended. That `health` entry makes no
outbound calls. The node therefore runs one call at a time for the application,
and a long call holds every other call for it until it returns. Short calls,
such as chunked uploads, alternate with each other. A client that sends a call
while another is running can also receive `app busy: another request is still
running for this app`, which the LifeDrive web client retries. An earlier probe
appeared not to block because its 75 KB response fit in the socket buffers.
Whether calls to a different application wait as well was not tested.

The maintainer described this limit in the group chat before it was measured
(2026-09-28 to 2026-10-26, no version given; section 13.2):

- An application version handles one request at a time, to avoid write
  conflicts; a long operation makes the requests behind it wait. Lifting the
  limit is a large structural change that also affects how backends are written.
- `another request is still running for this app` means that a later request did
  not get its turn within its wait budget.
- The proposed direction is an asynchronous, concurrent MApp: a resident
  application with request and reply queues, whose MApp object is created once
  instead of on every request. The maintainer thought that framework would be
  more flexible inside the MApp, which would make it the application author's
  work. No version was recorded.

The effect on clients was consistent: following three accounts in a row, the
third usually failed; of two consecutive reposts, one failed; and by 2026-11-11
two or more consecutive likes or bookmarks failed. On 2026-09-25 minipc's
`RunMApp` mutex had 124 waiters. A caller can retry `app busy` briefly, as
TweetBackendApp does for same-node peer mutations from a background job (three
attempts, 100–300 ms apart, in `comment_entries.go`); the lasting answer is fewer
writes per user action and the single-writer split in section 7.

The same node showed how the entry writer behaves:

- It cannot set headers. Leither sends `200`, `Transfer-Encoding: chunked` and
  no `Content-Length`. It sets `Content-Type` by sniffing the content, so
  LifeDrive's `index.html` came back as `text/html; charset=utf-8`. A
  `Range` cannot be answered, and an HTML payload renders in the node's origin.
- When an entry returns an error, Leither writes an HTML error page
  (`<html id="LeitherHtml"><title>Error</title>…`) into the response body.
  A stream that fails after writing bytes therefore ends with that page
  appended and no truncation signal.

Do not stream large or long-running responses through a MApp entry on a node
whose application serves other clients. Leither's own `/mm/<mid>:<ver>/<path>`
and `/ipfs/<cid>` routes serve bytes on the same port without the interpreter,
and `/ipfs/<cid>` answers byte ranges (section 5). LifeDrive withdrew its
streaming `household_download` entry the same day for this reason.

### 9.3 Browser Web-Application Bootstrap

Leither has two observed web-entry paths. The direct local form is:

```text
http://<node-ip>:<leither-port>/entry?aid=<application-id>&ver=last
```

A domain registered with `mimei setdomain` returns a provider-selecting bootstrap.
By contrast, Tahoe V0.24.05 returned the application's `index.html` directly for the
LAN URL, without defining `window.getParam()` and without rebasing external assets.
Neither form requires a node-root path route or an application-named URL directory,
but a web package that supports both forms must account for this difference.

The domain bootstrap performs this sequence:

```text
resolve the application MiMei and its providers
  -> expose aid, mid, version, provider address groups, and selected node
     through window.getParam()
  -> race the candidate provider addresses
  -> fetch the published application index from the first reachable provider
  -> inject that index into the bootstrap document
  -> rebase application link and script objects below
     http://<provider>/mm/<application-mid>:<version>/
  -> preload and execute the application scripts in document order
```

The observed bootstrap parameter block includes `aid`, `mid`, `ver`, `addrs`,
`ips`, `CurNode`, and `remote`. `addrs` preserves addresses grouped by provider;
`ips` is the flattened candidate list used by the bootstrap race; and `CurNode`
identifies the address that supplied the application page. Fields should be treated
as versioned bootstrap data: clients must validate their types and retain a safe
fallback for development outside Leither.

TweetWeb is the working packaging precedent. Its application MiMei contains
top-level objects such as:

```text
index.html
lifedrive.js (or another non-conflicting browser-script name)
inline CSS (or an external stylesheet with a distinct normalized short name)
hprose.js and other explicitly referenced browser dependencies
```

For a domain bootstrap, the built `index.html` can refer to these objects by bare
names rather than a node-root path or application-named subdirectory. Leither's
injector resolves the bare name against the `/mm/` base.
Vite 8 emits leading `./` paths for a relative base, so TweetWeb removes that prefix
in a post-build HTML transform. Other Leither web applications should do the same
unless the exact installed Leither version has been verified to accept `./` object
names.

A direct Tahoe `/entry` response does not perform that rewrite. A bare
`lifedrive.js` reference resolves to node-root `/lifedrive.js`, which returns 404;
the published object is available at
`/mm/<application-id>:<version>/lifedrive.js`. LifeDrive supports both entry paths
with a small inline loader in `index.html`: it prefers `window.getParam()` when a
domain bootstrap supplied it, otherwise reads `aid` and `ver` from the direct URL,
then constructs the `/mm/` module URL. This loader contains no deployment-specific
application ID or node address.

Asset naming is also version-sensitive. TweetWeb publishes `index_entry.js`, but
Tahoe V0.24.05 rejected packages containing `index.html` together with either
`index_entry.js` or `index.css` with `entry shortName[index] ... exist`: that runtime
derives the same short name from all three objects. LifeDrive therefore uses the
distinct top-level name `lifedrive.js` and embeds its CSS in `index.html`. Preserve
the bootstrap layout, but select browser object names that do not collide under the
target runtime's application-entry normalization.

After domain injection, application initialization reads `window.getParam()` rather
than hardcoding an application ID or node address. The application ID comes from
`aid` (with `mid` as a compatibility fallback), while the current RPC origin comes
from `ips[CurNode]`. In direct mode the same values come from the `/entry` URL and its
origin. Applications that support provider failover should retain and order the
remaining provider-grouped addresses instead of discarding them.

This browser bootstrap is separate from a MApp entry invocation. Supplying
`entry=<entry-name>` addresses server code; omitting `entry` loads the application's
web entry page.

Application links now need a `#` (reported on 2026-10-20; the version that
introduced it was not recorded). The maintainer declined to remove it: the
fragment is how a single-page application imitates an ordinary web path, and a
path without it takes another route that the MApp does not control. Build
in-application links as `…#/<path>`.

### 9.4 Browser RPC and Binary Arguments

Leither exposes Hprose RPC over HTTP and WebSocket endpoints:

```text
https://<node-or-gateway>/webapi/
wss://<node-or-gateway>/ws/
```

These public endpoints are distinct from the Go `lapi.InitStubByUrl` helper,
which currently forces WebSocket `/ws3/` and sets a 24-hour default timeout.
LifeDrive uses explicit 60-second method timeouts for its local household calls.
Its iOS and browser clients, and the identity service's calls back into Leither,
already use Hprose HTTP through `/webapi/`.

The network API documentation (`Leither/api/Net.md`, section 4) also documents
outbound HTTP operations:

```go
Proxyget(sid, url string) (string, error)
Proxypost(sid, url string, header map[string]string, postContent interface{}) (string, error)
```

Both names appear in MiniPC's public `/webapi/` method list. On 2026-09-08,
`Proxyget` with an empty SID targeting the loopback identity-service health
endpoint returned `5006:Insufficient permissions Run as administrator`.
Thus public method discovery does not imply anonymous access. The checked Go
`lapi.LApi` / `INetStub` declarations do not expose these methods directly;
their availability over public RPC does not establish availability through the
injected Go MApp interface. Do not replace the fixed local household connection
with an anonymous proxy call or give pairing clients administrator credentials.

A browser client creates an Hprose client with an explicit allowlist of node methods and invokes a MApp through:

```javascript
client.RunMApp(entryName, request, args)
```

The two call channels have distinct responsibilities:

- `request` is a JSON-compatible parameter map. It carries `aid`, `ver`, API version, IDs, offsets, declared sizes, media types, and authorization material defined by the application.
- `args` carries positional values that do not belong in query parameters, especially binary chunks. A JavaScript upload entry should normalize a received chunk with `new Uint8Array(args[0])` before calling `MFSetData`.

Every foreground call should explicitly send the backed-up application `aid` and normally use `ver: "last"`. Binary uploads should use bounded chunks, authoritative offsets returned by the server, an increased but finite RPC timeout, and a separate completion call. The completion entry—not the final chunk write—performs validation and the MiMei backup.

TweetBackendApp's `upload_ipfs` entry and TweetWeb upload client demonstrate the proven transport sequence:

```text
open or reuse upload handle
  -> RunMApp(upload entry, metadata including offset, [Uint8Array chunk])
  -> repeat with returned handle
  -> RunMApp(upload entry, finished=true)
  -> convert or attach completed data
```

A File-tree application may keep bytes in a temporary file, attach the completed file to its final path under a writable node Files directory, flush that directory, and assign the resulting root CID to the File MiMei. In the installed workflow, `MFSetCid` returns the assigned File-MiMei version exposed through `last`; no catalog is required for this boundary. This is the node-Files assembly route described in Section 5.2, not evidence that the node Files root and the File-MiMei filesystem are the same namespace.

**Cross-origin POST (reported 2026-09-06, version not recorded).** A browser
page served from another origin could not POST to the node. Leither answered the
`OPTIONS` preflight with an `Access-Control-Allow-Origin` header but named no
allowed methods or headers, so the browser blocked every POST. A request with
credentials also needs a specific origin, not `*`. The maintainer said the node
had mostly served GET until then. Whether a later version fixed the preflight was
not recorded; a cross-origin client should test it on the target node, and should
report a blocked call as a connection failure rather than falling back silently to
cached data.

### 9.5 Proven MApp Conventions from TweetBackendApp

TweetBackendApp is a useful behavioral reference for:

- Existing `BELoginAsAuthor()` use for author-owned creation or mutation. See
  section 8.3 for the freeze and the limits of the available migration paths.
- `MMCreate` with application ID, namespaced extension, deliberate mark, data type, and rights.
- `mm://<mid>:cur/...` paths for File-MiMei tree writes and `mm://<mid>:last/...` for committed reads.
- One backup after a successful logical mutation.
- Explicit application-version response envelopes so transport failure and application rejection remain distinguishable.
- Passing `aid` and `ver: "last"` when one entry calls another.
- Binary upload chunks in `args`, with offsets and session handles in `request`.
- Logging contextual entry and object identifiers without logging private keys or raw credentials.
- Closing handles on every exit path. The Go port improves on older JavaScript entries by making this invariant explicit.
- Reading node-local configuration with `os` (`os.Executable`, `os.Getwd`, `os.Stat`, `os.ReadFile`) from a file beside the Leither executable. Verified in the Go MApp on V0.24.73 (2026-11-11) in container mode, where the file was found and read; `runapp --local` compiled and ran the same lookup with no file present. LifeDrive's MApp reads its household file the same way. Only someone with access to the machine can write such a file, which makes it a usable statement of what the node's operator has decided.
- Returning stored records through one reader. A Go `int64` beyond 32 bits placed in a reply map (a millisecond timestamp from `time.Now().UnixMilli()`) reached the Objective-C hprose client as a **string**, while the same field read back from a stored JSON record (a `float64`) arrived as a number. A Go hprose client decoded both as numbers, so a Go probe does not reveal the difference. Observed on V0.24.73 (2026-11-11): Tweet's `login` reply failed to decode on iOS until it returned the account through `get_user_core_data` like every other entry.

Its Database calls—`Get`, `Set`, hashes, lists, and sorted sets—belong to its type-`2` MiMei model. They are not required by the MApp runtime and must not be copied into an application whose authoritative model is File type. A basic cloud drive can use ordinary directories and files directly; JSON is needed only for optional information the filesystem cannot represent.

### 9.6 Public Web Gateway Boundary

A public HTTPS application should not expose a private Leither node's entire `/webapi/` or `/ws/` surface merely to make one MApp reachable. It should use a restricted same-origin gateway that:

- Terminates public TLS.
- Proxies only the required RPC transport.
- Allows only `RunMApp` calls for an explicit application ID and entry allowlist.
- Rejects client-selected application IDs, node administration methods, arbitrary entry names, and raw key paths.
- Applies request-size, chunk-size, rate, timeout, and origin limits.
- Preserves application envelopes while separating gateway failures from MApp failures.
- Reaches the owner-controlled Leither node through a private or authenticated upstream route.

This pattern also avoids browser mixed-content and Private Network Access restrictions that arise when a public page attempts to call LAN, RFC6598, localhost, or private tailnet addresses directly. Private or Leither-hosted applications may still connect directly to a node when their browser origin and network policy permit it.

### 9.7 Leither Application Deployment Lifecycle

A Leither application has a source name and a backed-up application identity. Its basic deployment lifecycle is:

```text
application source directory
  -> lapp uploadapp <application-name>
  -> lapp backup -a <application-name>
  -> query appId with lapp showapp --json under the same identity
  -> mimei publish --mid <appId> under the same identity
```

The application directory name identifies the source supplied to `uploadapp`. The `appId` is determined by the publisher identity and application name and becomes publishable after backup; a different publisher using the same name addresses a different application. Because the backed-up application is published through the MiMei publication command, the authoritative `appId` queried after backup is supplied as the `--mid` value.

An operator script should preserve this ordering, stop on a failed upload or backup, query the application with the same publisher identity, validate its name, and publish only the returned `appId`. It must not embed a deployment-specific publication ID. Deployment credentials remain outside the application source and source-control repository.

Application backup and application publication are distinct from an application's own data lifecycle. For a file-oriented application, `lapp backup` packages the application, while `mimei backup --mid <data-mid>` commits a File-type data tree.

The [V0.24.74 maintainer review](../integrations/tweet/LEITHER_STRUCTURAL_ANSWERS_2026-11-16.md)
describes app loading from each serving node's local manifest. A node needs a
sync trigger to acquire a published version, and the platform gives no
convergence deadline. Advancing local `last` or `release` invalidates the
manifest cache for that alias without a restart. An explicit
`MiMeiSync` with `SourcePeer` can pull the app MiMei to each serving node.

`GetVar("ver")` is the node software version, and `Request["ver"]` is the
requested version selector. `appinfo` reports `last` and `release`, while
`mmvernamed` resolves the current local alias. That alias can advance after
an invocation has loaded its code. An app can report the build that handled
`health` by returning a build ID embedded in the app source.

### 9.8 Public Node Variables: `GetVar` and `/getvar` (verified on V0.24.64, 2026-10-20)

A node answers questions about itself through `GetVar(sid, name, args...)`, the call
documented for MiMei information in the upstream `api/MiMei.md` (section 1.8). Some
names need no session: pass an empty `sid` and the node answers anonymously, which is
how an application finds and recognises a node before it has any credentials. Two
transports carry the same variables, and they do **not** encode the answer the same way.

| Transport | Request | Encoding of the answer |
|---|---|---|
| Plain HTTP | `GET /getvar?name=<name>` | JSON, or a JSON string for a scalar |
| Hprose | `GetVar("", "<name>")` posted to `/webapi/` with `Content-Type: application/hprose` | Hprose value; a structured answer is a class definition followed by an object |

Verified on gen8 (V0.24.64, amd64) from a host on its LAN, through the node's HTTP port:

| Name | Answer | Notes |
|---|---|---|
| `hostid` | the node ID, for example `"ReyCUFHHZmk0N5w_wxUeEuoY5Xr"` | The same value over both transports. A client that has been given a route checks it by comparing this with the node ID it expects. |
| `ver` | the Leither version, for example `"V0.24.64"` | The LifeDrive installer reads this to find the running node. |
| `nodeinfo` | the node's name, version and tunnel state | See below. |

The answer is this Go structure (the maintainer's definition, supplied 2026-10-20;
the comments are translated from the Chinese originals):

```go
type NodeInfo struct {
	NodeName string // the node's name
	AppVer   string // the application's version
	Tunnel   bool   // whether the node supports tunnel
	// IpfsID   string // the IPFS ID, which carries the public key; commented out in the source
	//
	// Addresses are to be considered later.
}
```

`IpfsID` is commented out and addresses are explicitly deferred, so neither is returned
today and a client must not expect them. A node's addresses are still obtained with
`GetVar("", "ips", nodeID)`, listed below.

`nodeinfo` over plain HTTP:

```text
GET /getvar?name=nodeinfo
{"NodeName":"gen8","AppVer":"V0.24.64","Tunnel":false}
```

`nodeinfo` over Hprose, request and reply as bytes (`R` is a result, `c` a class
definition, `o` an object of that class):

```text
C s6"GetVar" a2{ e s8"nodeinfo" } z
Rc8"NodeInfo"3{s8"nodeName"s6"appVer"s6"tunnel"}o0{s4"gen8"s8"V0.24.64"f}z
```

- **Field names differ by transport.** The JSON uses `NodeName`, `AppVer` and `Tunnel`;
  the Hprose class names its fields `nodeName`, `appVer` and `tunnel`. A client written
  against one will find nothing under the other's names.
- **An Hprose client must read class definitions.** The reply is not a map. A reader that
  only understands maps, lists and scalars fails on the `c` tag. The browser library
  `hprose-html5` was run on the reply above on 2026-10-20 and returned
  `{nodeName: "gen8", appVer: "V0.24.64", tunnel: false}`. The LifeDrive iOS and Android
  readers handle class definitions and objects by their code, as maps keyed by the same
  lower-camel names; they were compiled but not run against `nodeinfo`.
- `NodeName` is the name given to the node, not its ID. An application should show the
  name where a person has to recognise their node, and keep the ID for routing, cache
  keys and links, since the name is not documented as unique or immutable.
- `Tunnel` says whether the node supports tunnel. gen8 reported `false`.
- `AppVer` is the application's version. On gen8 it equals the Leither version that `ver`
  returns (`V0.24.64`); the structure does not say whether the two can differ.
- Which Leither version introduced `nodeinfo` was not established, and an older node was
  not tried. Treat V0.24.64 as the earliest version known to support it.

Other names that LifeDrive calls, each with its use. They come from the upstream
documentation or from a running application and were **not** rechecked on this date:

| Name | Arguments | Use |
|---|---|---|
| `userid` | session ID | the user ID of a signed-in session (upstream key-authentication guide) |
| `mminfo` | MiMei ID | MiMei information (upstream `api/MiMei.md`, section 1.8) |
| `mmversions` | MiMei ID | the versions of a MiMei (section 4 above) |
| `ips` | node ID | the addresses a node advertises, used to reach it |
| `mmprovsips` | MiMei ID | the addresses of a MiMei's providers |

The maintainer gave two more lookups on 2026-10-17, not verified here:

```bash
curl 'http://<host>:<port>/getvar?name=nodeinfo&arg0=<nodeid>'   # another node's nodeinfo, including its name
```

and `nodeid2name`, which looks names up by node-ID prefix.

Applications that run inside the interpreter reach the same variables through the
`api` object (`c.api.GetVar(...)` in LifeDrive's Go MApp), which is the surface
section 9.2 describes.

## 10. Operational Model for File-Oriented Applications

A file-oriented cloud-drive application can preserve the following invariants:

- Every authoritative container is File type.
- The directory tree is the authoritative parent-child relationship.
- Canonical paths identify files and folders in the fundamental API.
- File bytes and directory mutations share one MiMei backup boundary.
- Normal reads use `last`, never partially written `cur`.
- Publish and provide status are observable separately from commit status.
- Cross-MiMei references are maintained at every partition boundary.
- All caches and indexes are reconstructable from files and JSON objects.

## 11. Failure and Recovery Principles

- A failed upload must remain outside the visible directory tree until complete.
- A failed backup leaves the prior `last` version authoritative.
- A failed publication does not invalidate the local commit, but it leaves replication pending.
- A missing provider triggers repair according to replica policy.
- Conflicting writes are preserved as explicit conflict objects rather than silently overwritten.
- Restore creates a new working state based on history; destructive history deletion is a separate policy decision.
- Removal from approved providers cannot erase a copy already taken by an uncontrolled peer. Sensitive content must be encrypted before distribution.

### 11.1 Node storage, memory and power: field reports (2026-09 to 2026-11)

Incidents on minipc, gen8 and tahoe, with the maintainer's diagnoses, from the
group chat (section 13.2). Many diagnoses were produced by the maintainer's
diagnostic agent and relayed; the chat does not say each was rechecked. Separate
a machine fault from a Leither fault before changing an application.

**The `db` directory is the node's index; back it up.** All index information
lives in `db` (the `db/mmdb` LevelDB); `ds` holds mainly file blocks. When `db` is
corrupt the node's data is lost, even though the blocks remain. On 2026-10-12 a
failed SSD corrupted minipc's `db`, Leither crash-looped (41 restarts in the log),
and the node was restored from a 2026-09-25 backup.

**Keep `db` on fast storage.** On 2026-09-25 minipc looked hung. The diagnosis:
Leither was not hung; a slow USB data disk had saturated the I/O queue. The USB
disk read 8.2 MB/s sequentially against 251 MB/s for the internal NVMe, and
`db/mmdb` held 576 `.ldb` files (average 23.6 MB, 12.7 GB in all). Moving `db` to
the NVMe, lowering the log level from Debug to Info and restarting once (16 minutes
down) took responses on that path from 30 s timeouts to 3–12 ms. A Debug log also
costs I/O; section 5.6 records a 270 MB log rotated every 2–3 minutes. In
October the same node's two USB disks dropped out in turn; one dropout aborted the
ext4 journal and stopped Leither's writes for 41 minutes.

**Power loss can zero LevelDB pages.** On 2026-11-09 posting with an attachment
failed with `checksum mismatch, want=0x0 got=0xb3084aa6 [file=296039.ldb]`. The
file had 19 consecutive 4 KiB pages (77,824 bytes) of zeros, written back during
recovery from a storage fault on 2026-11-01. The maintainer: after an abrupt power
loss, data still in the cache never reaches the disk and reads back as zeros; the
related write paths have since had `sync` added (version not recorded). Use a UPS or
a filesystem and disk that honor flushes for a node's `db`.

**Check the disks before blaming Leither.** After a CPU change on 2026-11-01, gen8's
Leither restarted repeatedly with `open db/mmdb/297322.log: input/output error`.
The read-only check found the node healthy again, rejected the guess that a
shutdown had corrupted the filesystem, and pointed to the SATA links disturbed by
the hardware work: five disks logged errors at once (`sdf` 159, `sdb` 16, `sde` 6,
`sdd` 4, `sda` 2) with a Medium Error count of 0.

**Memory.** On 2026-11-15 minipc (8 GB) ran out of memory and restarted. The
maintainer's short-term settings for the systemd unit and node:

```ini
MemoryMax=4.5G
MemoryHigh=4G
MemorySwapMax=512M
```

with a scheduled restart every 24–48 hours, the log level at Info, an alert at
3 GB, and `pprof` heap profiles compared over time. (The chat wrote `SwapMax`; the
systemd directive is `MemorySwapMax`.) On 2026-11-16 gen8's Leither used 13.6 GB,
90% of its memory, while the spinning disk holding Leither (`/mnt/6T2`) was 98–99%
busy. The heap on 2026-11-17 was almost entirely `ixgo` compilation output
(`regInstr` 318 MB, `go/types` 243 MB), the retention recorded as
[RUNTIME_ISSUES P17](RUNTIME_ISSUES.md#p17--every-go-mapp-request-leaks-megabytes-of-interpreter-compilation-state).

**Steady writes on an idle node.** On 2026-11-28 gen8 wrote about 370 KB/s with no
client activity. The rate was real, but the node was not idle: it was running
LifeDrive and chat-history backups, whose directory version replacement and LevelDB
write amplification on NTFS produced the writes. It was neither logging nor a leak.

## 12. Common Command Families

The command families below combine the original V0.24.02 review with the V0.24.63 inspection in section 12.1:

- `mimei`: Creation, file-tree mutation, versions, references, rights, publication, provision, synchronization, and inspection.
- `files`: Mutable IPFS filesystem operations.
- `ipfs`: Immutable content add/get, pinning, provider discovery, and announcements.
- `dag`: DAG-node retrieval and inspection; confirmed in V0.24.63 (section 12.1).
- `lpki`: Keys, certificates, passports, sessions, services, and application execution.
- `lapp`: Application upload, versioning, release, restoration, and domain binding.
- `getvar` and `stat`: Node identity, health, capacity, and resource information.
- `repo`: Repository size, local references, and garbage collection.
- `dht` and `swarm`: Routing, peer discovery, and connectivity.
- `route`: Path-prefix routing to MiMei applications.
- `user`: User information associated with the node.

A storage-oriented application can initially restrict its runtime dependency to `mimei`, file operations, per-user key-file authority, security-capability detection, node health, and provider discovery. Select identity and rights integration using the supported contract and observed enforcement boundaries in sections 5.2 and 8. Application hosting, generalized DHT operations, consensus, and credit can remain separate concerns.

### 12.1 Inspecting an IPFS file from the CLI (2026-10-16)

On gen8, recursive traversal of every `Available Commands` section from
`./Leither -h` inspected **159 help entries**, including parent commands, on
V0.24.63 (amd64, API 1). A subsequent direct read on the same version confirmed
that **`ipfs get` prints file contents when `-o` is omitted**.

To print the tweet's UTF-8 `core.json` directly:

```bash
./Leither ipfs get ipfs/QmXQ9LjYkvQYyASnAzRkA5kvv5Hw9kL5t6wEWEDAPAUZvv
```

This command returned the original JSON, including `kind: "tweet"`,
`schema: "tweet-file-v1"`, MID `JTILxNW0FFCdolNf4hvPsRjsWfP` and the Chinese
text in `value.content`, matching the user's HTTP retrieval of the same CID.
It requires neither curl nor a separate IPFS CLI, nor an output-file workaround.

**The path spelling matters in this installed version:** use `ipfs/<cid>` with
no leading slash for `ipfs get`. The following outcomes were observed for the
same file on gen8:

| Command | Observed output |
|---|---|
| `./Leither ipfs get ipfs/<cid>` | Prints the original file contents; exit 0 |
| `./Leither ipfs get /ipfs/<cid>` | `MFile2Local MMOpenUrl ... file does not exist`; exit 1 |
| `./Leither ipfs get ipfs://<cid>` | `invalid path ... unknown namespace: "ipfs:"`; exit 1 |
| `./Leither ipfs get <cid>` | Invalid path: not enough components |
| `./Leither dag get /ipfs/<cid>` | DAG JSON with encoded `Data` and `Links`, rather than the text file contents |

The HTTP route `/ipfs/<cid>` and the `dag get` argument retain their leading
slash; do not copy that spelling into `ipfs get`. The command-specific results
above do not define path rules for every Leither operation.

**Correction to the earlier inspection:** the `file does not exist` error came
from passing `/ipfs/<cid>` to `ipfs get`. It did not establish that the CID was
unavailable on gen8. The successful read with `ipfs/<cid>` supersedes that
conclusion. `dag get` was the wrong recommendation for printing a text file.

`dag get` remains useful for inspecting the underlying DAG representation. In
the user's output for this file, `Data["/"]["bytes"]` encodes a UnixFS structure
containing the JSON; it is not the decoded file payload. Larger UnixFS files
may also require following child links. Use `ipfs get` for assembled file bytes
instead of manually decoding DAG output.

For related operations, `mimei ls <mid-or-path>` lists directory entries, while
`ipfs get -h` and `mimei get -h` expose the optional `-o`/`--outfile` flag for a
local output file. The direct-print command above was verified without that flag;
`-o /dev/stdout` is unnecessary. The earlier help traversal found no separate
`cat` or `read` subcommand, which does not imply that `get` cannot print contents.

#### Listing a directory inside the same MiMei

Use a versioned MiMei path to list a directory below the root:

```bash
./Leither mimei ls JTILxNW0FFCdolNf4hvPsRjsWfP:last/comments
```

The user confirmed this shorter form on gen8 on 2026-10-16. It listed the same
three JSON files as the previously verified `mm://` form, with each entry's CID,
type, size and filename. It lists directory entries rather than file contents.

The general form is:

```bash
./Leither mimei ls <mid>:<version>/<directory-path>
```

The `mm://` prefix is optional for `mimei ls`; the explicit URL form also works:

```bash
./Leither mimei ls mm://<mid>:<version>/<directory-path>
```

`last` selects the latest committed version. Replace `comments` with another
directory path, or select a retained numbered version when historical contents
are required. To list this MiMei's root, the original listing command is:

```bash
./Leither mimei ls JTILxNW0FFCdolNf4hvPsRjsWfP
```

Read a listed text file by passing its CID to `ipfs get ipfs/<cid>` as shown
above. A MiMei directory path (with or without `mm://`) and an `ipfs/` content
path are different command inputs; preserve the spelling for each command.

When checking another installation, record its version and inspect the relevant
help before assuming that its path or output conventions match this version:

```bash
./Leither version
./Leither -h
./Leither ipfs get -h
./Leither mimei get -h
./Leither dag get -h
```

## 13. Verification Sources

### 13.1 Upstream documentation repository

The most complete relevant public repository found in the 2026-10-16 review is
[3and4/Leither](https://github.com/3and4/Leither). Use its documentation, RPC stubs
and examples together. This independently maintained reference lives in
`cfa532/Leither/cfa532-docs/`. At consolidation on 2026-10-16, the fork baseline
was `3381dad3c296fd54e9a19f1be78904adf040f2e9`, containing upstream
`90362aef401c4d7ff53eb3573443f031f0be880f` and its key-authentication guide.
The upstream source files remain at their existing paths; use the
[complete source index](../UPSTREAM_INDEX.md) to navigate them and the
[maintenance guide](../MAINTENANCE.md) when synchronizing the fork.

The following links pin the upstream snapshot to
`90362aef401c4d7ff53eb3573443f031f0be880f`:

| Source | Use |
|---|---|
| [README](https://github.com/3and4/Leither/blob/90362aef401c4d7ff53eb3573443f031f0be880f/README.md) | System overview, setup and introductory CLI/HTTP examples |
| [API index](https://github.com/3and4/Leither/blob/90362aef401c4d7ff53eb3573443f031f0be880f/api/Api.md) and [MiMei API](https://github.com/3and4/Leither/blob/90362aef401c4d7ff53eb3573443f031f0be880f/api/MiMei.md) | Interface families and storage operations; verify signatures against the deployed binding |
| [Architecture documents](https://github.com/3and4/Leither/tree/90362aef401c4d7ff53eb3573443f031f0be880f/doc) | MiMei, directories, PKI and system concepts |
| [Key-authentication guide](https://github.com/3and4/Leither/blob/90362aef401c4d7ff53eb3573443f031f0be880f/doc/KEY_AUTH_GUIDE.md) | Supported self-key login contract, wire shapes, session semantics and exclusions |
| [RPC stubs](https://github.com/3and4/Leither/tree/90362aef401c4d7ff53eb3573443f031f0be880f/lapi) and [examples](https://github.com/3and4/Leither/tree/90362aef401c4d7ff53eb3573443f031f0be880f/example) | Typed interfaces and intended call sequences |
| [Install.md](https://github.com/3and4/Leither/blob/90362aef401c4d7ff53eb3573443f031f0be880f/Install.md) | Historical installation notes and changelog; its listed V0.21.03 is not the current installed version or a complete CLI reference |

Documentation-index review does not mean every API or example was rerun. Preserve
the version/date attached to each earlier observation, and use installed recursive
help for the current CLI surface. The upstream tree reviewed here does not contain
`docs/skill-schema.md`, although the installed binary advertises a
`gen-skill-doc` command; do not link to that file as an existing upstream manual.

### 13.2 Runtime and application evidence

This reference was reconciled against:

- The current public Leither documentation at `http://vzhan.cn/#doc.html`, including CLI commands, MApp structure, `/entry`, and the public `lapi` categories.
- The `3and4/Leither` repository, especially `api/MiMei.md`, `lapi/stub.go`, and the `example/rpc/files`, `example/rpc/mfile`, and backup examples.
- The installed Leither `MiMei`, application, and API documentation for File-type constants and function signatures.
- TweetBackendApp's JavaScript entries for real `request`/`args`, `RunMApp`, author-session, version, backup, publication, and binary-upload behavior.
- TweetBackendApp's Go MApp, `go/README.md`, and live-node issue record for handle lifecycle, `cur`/`last` invariants, entry dispatch, registered imports, and interpreter constraints.
- Direct probes against an installed **V0.24.02, linux/amd64** node (2026-08-25) for the
  Go package allowlist, the `lapi` methods reachable only by type assertion and their
  signatures, per-request interpreter memory growth, the `SyncMiMei` empty-provider
  panic, and the absence of JavaScript module loading. Where this document and an
  earlier revision disagree, the probe result is the later evidence: the Go package
  allowlist in particular has **shrunk** between versions, so treat any package list —
  including this one — as version-pinned.
- Direct probes on **V0.24.47** (macOS, loopback) and **V0.24.73** (gen8) on 2026-11-11
  for `Register`, `Login`, `SetUserInfo`, client-minted passports with `LoginWithPPT`,
  and `GetVar(sid, "userid")` inside a Go MApp (section 8.2).
- TweetWeb's generated Leither bootstrap page and published top-level web objects for
  the `/entry` provider race, `window.getParam()` contract, `/mm/<mid>:<ver>/` asset
  rebasing, and ordered script injection.
- TweetWeb's browser client for the deployed `/webapi/` and `/ws/` Hprose transports, explicit API method lists, timeout handling, chunked binary calls, and public-gateway boundary.
- The Leither developers' group chat ("leither节点和应用"), 2026-09-01 to 2026-12-01,
  read on 2026-12-02 as a generated digest rather than the original messages. It
  carries the maintainer's statements and node incident reports cited in sections
  5.6, 5.7, 7, 8.1, 8.3, 9.2–9.4, 9.8 and 11.1. The digest says many conclusions
  were relayed from the maintainer's diagnostic agent and not all were rechecked, and
  it gives versions only occasionally. Treat these as maintainer claims at the
  lowest evidence rank below, and re-probe before relying on one.

When sources differ, use this evidence order:

1. Observed behavior and help from the installed Leither binary being deployed.
2. A successful round-trip through the installed API binding used by the application.
3. Working applications against the same Leither version.
4. Current repository stubs and runnable examples.
5. Repository and website Markdown documentation.

The lower-ranked sources remain valuable for architecture, intent, and discovering capabilities to verify. Existing applications and examples are behavioral evidence, not substitutes for version pinning and capability detection.

## 14. Reference Position

> Leither is a versioned data-and-application container and distributed serving platform. MiMei provides stable identity above immutable content, supports both File and database storage models, and combines versions, references, rights, publication, provision, and synchronization. Applications that use File-type MiMei can expose an ordinary directory tree directly and add JSON sidecars only when their product needs metadata beyond filesystem semantics.

This model is more complete than describing Leither as only an IPFS serving node.
