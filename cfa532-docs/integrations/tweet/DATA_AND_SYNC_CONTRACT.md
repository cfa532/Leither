# Leither Data and Synchronization Contract

**Canonical home:** `cfa532/Leither/cfa532-docs/`
**Consolidated:** 2026-10-16 from [TweetBackendApp/docs/LEITHER_DATA_AND_SYNC_CONTRACT.md](https://github.com/cfa532/TweetBackendApp/blob/77071bcbf61357e8c685ee5c45c5742194a0dde3/docs/LEITHER_DATA_AND_SYNC_CONTRACT.md).

Canonical current contract for the Tweet backend and all three clients. This move changes its location only; all ownership, reference, publication, recovery and synchronization rules are preserved.

---

This document is the canonical cross-project contract for synchronization and object ownership in:

- `TweetBackendApp` — shared backend
- `Tweet-iOS` — iOS client
- `Tweet` — Android client
- `TweetWeb` — Web client

Read this document before changing object creation, references, node routing, synchronization, profile loading, detail loading, comments, replies, or the `get_*`, `resync_user`, and `refresh_tweet` APIs.

## Root and Access Nodes

An object's root node is its authoritative write location. An access node may hold and serve a synchronized copy.

New tweets are published on the author's root node and then propagate to nodes
that provide the author. A P2P network gives no deterministic upper bound for
that propagation, so an access node can already serve the current User while
still lacking one of that User's newly-published Tweets.

Once an access node is announced as a provider of the Tweet itself, Leither is
responsible for bringing that provider copy up to date and keeping it updated
from the root. This is an eventual guarantee rather than an immediate read
barrier: clients must not assume the first read after `MiMeiProvide` is already
current.

## Publication and Provider Roles

Anyone with the required publishing rights can publish or republish a MiMei,
provided the publishing node holds the latest version of its data. Publishing
is not restricted to the original author or the author's root node. This also
applies to File MiMeis.

TweetWeb can therefore be published from either gen8 or minipc. Before publishing,
verify that the chosen node's MiMei data is up to date; a local `last` version
label alone does not establish that it matches the latest version elsewhere.
Bring a stale publishing copy up to date before republishing it. (The Leither
maintainer said on 2026-09-02 that `mimei publish` now synchronizes a stale local
copy before publishing, and that `mimei sync` reports
`net version newer but no other provider found` instead of a false success; see
[technical foundation §7](../../reference/LEITHER_AND_MIMEI.md#sync-results-version-regressions-and-the-writable-copy-2026-09-to-2026-11).
Neither is verified here, so this verification step stays.)

Publishing increases the MiMei version number. Verify the new version after
publication; do not assume the pre-publication version remains current.

Providers serve copies of MiMei data, like CDN nodes. `MiMeiProvide` announces
that serving role; it does not itself grant publishing rights. A provider may
also republish when it has the required rights and the latest data.

Provider status has stronger synchronization meaning than merely finding the
object through another node. After a node successfully takes the provider role,
Leither owns propagation of subsequent root updates to that copy. Clients may
use explicit recovery APIs when they require an immediate refresh, but must not
continually re-sync a provider as a substitute for Leither's replication.

Do not prescribe `publish -> provide` as a mandatory publication sequence, or
treat an explicit `provide` call as the missing publication step merely because
remote discovery fails. If one node can find the MiMei but another reports
`no provider found`, investigate publication and cross-node discovery; that
observation alone does not establish that the publisher omitted a required
`MiMeiProvide` call.

## Object Ownership and Storage

### User

A user object is authoritative on the user's root node.

### Tweet

A tweet is stored on its own author's root node. When a tweet is created, its author user object must contain a Mimei reference to the tweet:

```text
User --reference--> Tweet
```

The tweet author's identity determines the tweet's storage node.

### Attachments and image previews (2026-11-20)

Attachment media files are Mimei children of their tweet (or comment): the backend
adds `MMAddRef(tweet, attachment.mid)` when the tweet is created, moves references
when `update_tweet` changes the attachment set, and drops them on deletion so the
files become collectable.

An image attachment larger than 200 KB may carry `previewMid`: a second uploaded
file of at most 200 KB (at most 1.5 megapixels, orientation applied, metadata such
as GPS removed; JPEG, or PNG when the image has transparency). A preview is a
child of the tweet exactly like the media it previews; the backend references,
moves and releases both together. Without that reference a preview would not
synchronize to serving nodes.

Readers: image feeds load `previewMid` when present; detail and fullscreen image
views load `mid`, the original. Attachments without `previewMid` (small images,
other media, older posts, writers that do not create previews) load `mid`
everywhere. Readers
that ignore the field keep working because they load the original.

Writers: iOS creates previews from 2026-11-20; Android and Web do not yet. Deploy
the backend that references `previewMid` before any client writes it.

**Video posters (2026-11-23, source contract):** `Video` and `hls_video`
attachments may also carry `previewMid`, referencing an uploaded JPEG poster
(at most 200 KiB, at most 1200 × 1200 pixels, orientation applied and metadata
removed). New iOS tweet/comment/edit video uploads create this optional file.
The video `mid` remains the playback object; poster readers use `previewMid`
only as an image, and must never substitute it for the video stream. Clients
that ignore video posters keep playing `mid` as before.

The shared Go backend's `mediaMids` already references and releases `mid` and
`previewMid` independently of attachment type, including creation, edits and
deletion. This extends the existing field's meaning without adding an API or
storage field. Nodes must already support the image-preview reference contract
above. The iOS upload queue saves the video/HLS job receipt before optional
poster work and retains `previewMid` when HLS processing replaces the job MID
with the playback CID. A poster failure does not invalidate the uploaded video;
previously uploaded videos are not backfilled.

### Comment and Reply

A comment is also a Tweet object, but its storage rule is different from a top-level tweet.

A comment is stored on the root node of its parent tweet/comment's author, regardless of who wrote the comment. The comment writer remains represented by `comment.authorId` inside the comment data.

The storage rule says where the object lives, not who may write it. The comment writer does not send a request to the parent author's node; a session is only valid on the node that issued it, and a guest's credential exists only on their own root. The writer calls `add_comment` on their own root node with their session, and that node asks the parent author's node to perform the write through `apply_comment`, a guarded peer entry. On a cross-node call it requires a node app code bound to the writer's root. A same-node call uses the local application-author session. Deletion splits the same way (`delete_comment` on the deleter's root, `remove_comment` on the parent author's node, only the comment's author, the parent's author or admin may delete; admin's root requires admin's verified session). `apply_comment` is where a parent author's comment policy — a tweet closed to comments, or open only to selected users — will be checked; no such setting exists yet.

Engagement follows the same rule (2026-11-14). `toggle_favorite`, `toggle_bookmark`, `retweet_added` and `retweet_removed` are called on the engaging user's own root with their session; the tweet author's node performs the tweet-side write through the guarded peer entries `apply_favorite`, `apply_bookmark` and `apply_retweet`, which also verify the tweet belongs to the named author. The follower side of a follow (`toggle_follower` on the followed user's node) is likewise restricted to the follower's node; `toggle_following` on the follower's root delegates to it. `health` advertises `engagementDelegation` for nodes that take this form; clients fall back to the old form on nodes without it.

When a comment is created, its parent object must contain a Mimei reference to the comment:

```text
Parent Tweet/Comment --reference--> Comment/Reply
```

For `add_comment`, these identities must not be confused:

```text
hostid         = parent author's root host ID
tweetauthorid  = parent author's user ID (legacy name)
comment.authorId = user who wrote the comment
tweetid        = parent tweet/comment ID
```

`tweetauthorid` is a legacy and misleading field name. It means the parent object's author ID, not the comment writer's ID.

Replies follow the same rule: a reply is stored on its parent comment author's root node and is directly referenced by that parent comment.

### Retrying a submission

The [V0.24.74 maintainer review](LEITHER_STRUCTURAL_ANSWERS_2026-11-16.md)
confirms that a submission retry can use the same `requestid` as its
`MMCreate` mark. The resulting ID is scoped by the creation session UID,
app ID, extension, mark and data type. Tweets and comments can share those
inputs, so the client's `<requestid>-quote` suffix gives the quote half a
distinct mark. Keep each retry on the same authoritative write node with the
same creation inputs. `MMCreate` may return an existing mid even when a
previous attempt only partially wrote its data. The submission path must
validate or complete the stored object.

## Caller Identity and Account Control (debug only, 2026-11-11)

**Status:** implemented on the `owner-only-writes` branches of TweetBackendApp and
Tweet-iOS and published to the debug app only (`twbe`). Release, Android
and Web do not use it. Nothing in this section changes where an object is stored;
it changes who may perform a write. Comments now flow through the writer's own
root node and a guarded peer entry on the parent author's node (see Comment and
Reply above); `health` advertises `commentDelegation` for nodes that take that
form, and clients fall back to the old form on nodes without it.

Every object is created and written under the application author's identity, so a
node cannot tell users apart by itself and the user id in a request is a claim. The
backend now checks that claim where it can:

- A client signs in to the node's own Leither login and passes the session as
  `usersid`. The node resolves it with `GetVar(usersid, "userid")`.
  `sid` is reserved for local entry calls, and Leither removes it when forwarding
  a cross-node request.
- A User records the Leither user id that controls it as `authUid`. A User created
  before this change has none until its user signs in once on its root node.
- **Owners** have access to the node's machine. `tweet-owner.sh` there issues a
  Leither key and lists its user id in `tweet.node.json` beside the Leither
  executable. `login` with only `usersid` signs the owner in and creates the User on
  the first call. A node can have several owners.
- **Guests** register a username and password with Leither on the User's root node.
  The User stores no password. The node's owners can refuse new guests
  (`tweet-owner.sh --guests deny`); `health` reports `guestRegistration`.
- A User created before sessions stores a password id. It serves once: `login` without
  a session checks it only while the User has no `authUid`, and signing in with a
  session removes it, also from a User bound earlier.
  Never add one to a bound User.
- Leither's names belong to the node, not to an app: the debug and release Users
  named `alice` on one root share one name there. When a User created before
  sessions is bound and its username is taken, clients register its User id as the
  name instead (2026-12-15). Sign-in tries the User id first, then the username.
  Register a name only after the node has accepted the password for that User, and
  never the id of a User being created: a name keeps the first password it is given,
  and the username may turn out to be someone else's.
- Entries that write the caller's own User or Tweets refuse a session that does not
  control the User named in the request. `TweetBackendApp/SERVER_API.md` lists them.

- **A private Tweet is read only by its author's session** (2026-12-17).
  Guests have no right to its MiMei (`MMSetRight`, guest byte 0). The right is set
  before the content is written, and the next publish carries it: a copy that another
  node already holds closes too, and a Tweet that was private from the start never
  gives its content to another node. Clients read their user's own Tweets from the
  root, where the session counts. A Tweet made public again reaches a node that
  closed its copy with `refresh_tweet` or a detail view.

Limits that matter to anyone changing synchronization or routing:

- **Enforced from 2026-12-23 on release**, and since 2026-12-16 on debug. A request
  without `usersid`, or for a User without `authUid`, is refused. Posts and comments
  signed by the User's agent key are accepted in place of a session; the backend
  verifies the signature itself (2026-12-18).
- **Changing the root leaves the User without a login.** `authUid` names a Leither user
  on the old root, and the new root has none for it. Not solved yet.
- **A session is valid only on the node that issued it**, and a guest's credential
  exists only on the root node. A client opens a session on the node it is about to
  write to; this is one more reason writes go to `hostIds[0]`.
- **Writes into another user's data are not covered**: none remain. Comments
  (2026-11-13), engagement — likes, bookmarks, retweet counts, the follower
  side — (2026-11-14) and messages (2026-11-14) are all covered: the acting
  user calls the entry on their own root with their session, and the other
  party's node performs its half through a guarded peer entry
  (`apply_comment`/`remove_comment`, `apply_favorite`/`apply_bookmark`,
  `apply_retweet`, `message_incoming`, and `toggle_follower` which is
  peer-only). The peer entries also re-derive the parent author from the tweet
  object itself, which the old entries never checked. With this, every write
  family in the application follows owner-only writes.
- **Node-to-node calls carry no user session, and the platform deletes `sid`
  before forwarding** (maintainers' reply, 2026-11-13). The peer entries
  identify their caller by the `nodeappcode` the platform injects on the
  target — minted there under the calling node's transport session — and
  admit it only when it names the expected delegating node: the acting user's
  own root. Same-node delegation carries the local author session instead,
  checked against the node-injected `author` key. A code is bearer-grade: a
  leaked code from the expected node replays for about an hour, and the check
  trusts that node itself — both documented residuals.
  `toggle_favorite_by_user`/`toggle_bookmark_by_user` are removed: they let
  any caller edit any user's saved lists.

The [2026-11-16 maintainer reply](LEITHER_STRUCTURAL_ANSWERS_2026-11-16.md)
clarifies that cross-node `RunMApp` exposes no transport session to the
receiver. A platform-set `fromnid` remains undecided. It would require an
RPC or request-authentication change. Tweet's use of `BELoginAsAuthor`
counts as external usage under the freeze. Existing author-owned per-object
storage has no complete app-identity migration path in V0.24.74.

The request, what is built, what is missing and how to test are in
`Tweet-iOS/docs/OWNER_ONLY_WRITES_MEMO.md`. Leither's sign-in behavior is recorded in
the technical foundation, section 8.2.

## Account Locks and Device Bans (backend only, 2026-12-01)

**Status:** backend implemented in TweetBackendApp `437055c` and published to the
debug app only (`twbe` version 1850). The release app does not have it. No client
sends a device id yet, so a lock blocks the account but bans no device. The
remaining work below is deferred until it is needed.

Purpose: stop an abusive user from registering again after admin locks their
account. The match is on a **device id only**, never on IP.

Objects and where they live:

- **`locked`, `lockedAt`** on the User, written on its root node like every other
  change to it, then backed up and published.
- **`registeredOn`** on the User names the node that registered it and holds its
  device fingerprint. It is set only when the client sent a device id.
- **Device fingerprint:** the Leither content id of `tweet-device:<device id>`,
  derived the same way as password ids and identical on every node. The raw id is
  never stored and is redacted from request logs.
- **Registration record:** each node keeps `user id → {device, registeredAt}` in its
  own Database MiMei (mark `tweet:device-registrations:<node id>`, rights
  `0x072f6f00`, no guest access). It is committed and **never published**. It is
  not in the User, because a public User would show which accounts share a device.
  It stays on the registering node when the account later migrates.
- **Ban list:** one Database MiMei with a fixed identity (mark
  `tweet:banned-devices`, guest-readable), keyed by fingerprint. Only admin's root
  node writes it, and it publishes after each ban. Other nodes fetch a copy on
  first use and provide it, so Leither keeps it current from then on.

Marks contain `:` so they can never equal a username, which is also a database
mark (`resolveUserName`).

Flow:

1. `register` accepts optional `deviceid`, refuses a fingerprint on the ban list,
   records the fingerprint on this node **before** creating the account, and sets
   `registeredOn`.
2. The operator of **admin's root node** runs `tweet-lock-account.sh <username>`.
   Shell access to that machine is the authority, as for `tweet-owner.sh`: the
   `lock_account` entry acts only while the script's request file sits beside the
   Leither executable.
3. Admin's root calls `apply_account_lock` on the account's root, then
   `get_device_registration` on the `registeredOn` node. Both are peer-only and
   admit only admin's root (`requirePeerCall` on admin's id, plus the
   `admin` username check). Admin's root then adds the fingerprint to the ban list.
4. `login` (password and session forms) and every write to an account's own data
   (`requireOwner`, `requireBoundOwner`) refuse a locked account, with or without a
   session. Admin moderation and other users' reads are unaffected.

Admin roots on 2026-12-01 (resolve `admin` with `get_userid` and read its
`hostIds[0]` before locking): release `mKOihoVuFnQ2xt33R51KTQXSBkX` on minipc;
debug `iFG4GC9r0fF22jYBCkuPThybzwO` on tahoe.

Limits observed on `twbe`:

- **A just-created ban list is invisible for about half a minute.** A node that has
  never fetched it finds no provider, reads that as "nothing banned", and registers
  the device. When the list is found but the first fetch outlasts the MApp's wait
  (`mapp call bounded`), the registration is refused, not let through. Later checks
  use the local copy. How fast a later ban reaches a node that already holds the
  list has not been measured.
- **Locking a brand-new remote account may need retries** until admin's root can
  discover and fetch it.
- **The device id is client-supplied.** A client that invents a new id per
  registration is not stopped. This deters people using the real app, not a
  scripted `register`.

Deferred work, to start when needed:

1. **Clients send `deviceid` with `register`**: iOS, a random id in the Keychain,
   this device only, not iCloud-synced (survives reinstall); Android, `ANDROID_ID`
   (survives reinstall, reset by factory reset); web, a random id in browser storage
   (cleared with site data). MAC addresses are unavailable on all three.
2. Switch `deviceIDRequired()` to true once released clients send it.
3. Publish the backend to the release app.
4. Privacy policy (`TweetWeb/privacy.html`) and App Store / Play privacy labels for
   device-id collection.
5. An unlock command, to undo a mistaken lock.
6. Probe whether Leither passes the client IP to a MApp. If it does, use it only for
   per-IP registration rate limits, never for bans.

## One-Level Reference Synchronization

Leither follows Mimei references one level below the synchronized parent. It does not recursively synchronize the full descendant graph.

```text
User
└── Tweet                  included when User is synchronized
    └── Comment            not included by the User synchronization
        └── Reply          not included by the User synchronization
```

Likewise:

- Synchronizing a User includes that User's directly referenced Tweets.
- Synchronizing a Tweet includes that Tweet's directly referenced Comments.
- Synchronizing a Comment includes that Comment's directly referenced Replies.
- Synchronization stops after that one child layer.

The sorted lists used for pagination, such as a tweet's comment list, do not replace Mimei references. Both the list entry and the parent-to-child reference must be maintained.

## Backend Reference Invariants

Successful creation must establish these references before the updated parent is backed up and published:

```text
create tweet:   MMAddRef(user, userId, tweetId)
create comment: MMAddRef(parent, parentId, commentId)
delete tweet:   MMDelRef(user, userId, tweetId)
delete comment: MMDelRef(parent, parentId, commentId)
```

After adding or deleting a reference, back up and publish the parent object so other nodes can observe its current child graph.

If comment creation is delegated to the parent author's remote root node, that node owns creation of the comment and the parent-to-comment reference. Synchronizing the updated parent back to the initiating node should then carry its direct comment children.

## Dual storage formats

New users, tweets and comments/replies use File MiMeis. New message stores
use Database MiMeis, created with rights `0x072f6f00` (no guest access). They are
never published. The backend opens them as the application author.
Existing Database and File records retain their format and MID; existing File
accounts and message histories remain addressable. Existing File node indexes
remain usable, while nodes without one use their node application database.
New tweets use the File adapter with native author-to-tweet and parent-to-comment
references. This policy does not repair or migrate previously published records.

Format dispatch remains per object. Existing File MiMeis use a core JSON file
and per-member collection directories. Either format can reference tweets or
comments of the other format. Directory entries never substitute for native
MiMei references. Password-derived identities and binary package containers keep
their existing File type; they are not new social-record storage.

In the reference invariants above, committing the parent means `MMBackup` for a
database parent or `FilesFlush` followed by `MFSetCid` for a File parent. Never
call `MMBackup` after `MFSetCid`. Publication and one-level synchronization remain
required separately. The target Leither runtime must be checked for visibility
of native references committed with the File root before deployment.

The v2/v3 response envelopes are unchanged. File User/Tweet payloads optionally
report `storageFormat: "tweet-file-v1"`; `health` advertises the formats the server
supports. Old backends remain usable for database data but cannot serve File
objects. Keep File-capable roots and serving/discovery nodes for existing File
records. `health` reports `creationFormat: "mixed"` and a `creationFormats` map:
`user`, `tweet` and `comment` are `tweet-file-v1`; `messages` is `database`.
It continues advertising support for both formats. This policy does not migrate
existing records or add serialization or cross-node transactions.

## Read and Recovery APIs

Normal reads trust the access node:

- `get_user` reads a user copy.
- `get_tweet` reads a tweet/comment copy.
- `get_comments` reads the direct children listed by a tweet/comment.

Explicit synchronization APIs are temporary client-side remedies while Leither synchronization is unreliable:

- `resync_user` synchronizes a User from its root and therefore also its directly referenced Tweets. It does not synchronize the Tweets' Comments.
- `refresh_tweet` synchronizes a Tweet or Comment from its root and therefore also its directly referenced Comments or Replies. It does not recursively synchronize deeper descendants.

After `refresh_tweet`, clients still call `get_comments` to load and render the refreshed direct children.

### Feed pages with known ids (2026-12-07)

`get_tweet_feed` takes an optional `known` parameter: a JSON array of tweet ids
the client already holds. For a slot whose id is in `known`, the reply carries
the stub `{"mid": <id>, "known": true}` instead of the Tweet object, and the
node skips reading that Tweet and its original. Everything else is unchanged:

- The page keeps exactly one entry per slot (object, stub or `null`), so
  "fewer than `ps` entries means no more pages" still holds. A stub is not a
  shorter page.
- A slot whose Tweet is unavailable or private is still `null`.
- A stub says nothing about the Tweet's current state. A known Tweet that was
  edited, made private or changed counts is not reported; a client sees that
  only by reading the page again without `known`.

Client obligations:

- Send only ids the client can render from its own copy at the moment the
  reply arrives. A stub for an id the client has since dropped is a hole the
  client cannot fill from this reply.
- A client that omits `known` gets full pages, as before; clients adopt it
  independently.

Use on iOS and Android: while the user scrolls, the main feed renders cached
pages only. After the scroll stops, each page shown from cache is fetched once
with `known` set to the ids of its neighbouring cached pages, so tweets the
cache lacked are found without re-sending the ones it has. A page the user
stays on is read again without `known` to refresh counts, at most once a
minute. The neighbouring-page window absorbs the small drift between cached and
server page boundaries; a larger drift only costs full objects, never
correctness.

Use on Web: the saved feed is shown whole on open, so each page read past
page 0 sends the ids shown from two pages before to one page after it as
`known`. When a scroll stops, the pages on screen are read again without
`known`, at most once a minute each. Page 0 is always read in full on every
client.

## Current Client Policy

Routine screen opening should use normal read APIs rather than forcing synchronization.

Deep-link Tweet Detail loading uses a two-stage ordinary-read policy:

1. Resolve the author first with actual `get_user` requests, because a User
   normally has more providers and its provider lookup completes faster.
2. Call `get_tweet` on that proven author access node with
   `fromdetailview="true"`. When the node can serve the Tweet and is not already
   its provider, this asks the node to take the Tweet provider role so Leither
   keeps its copy updated. When the node holds no data for the Tweet at all
   (it provides the author, but Leither has not yet replicated this Tweet), the
   server pulls the Tweet from its root with `MiMeiSync`, takes the provider role
   and then serves it, so the first read succeeds. This pull happens only for a
   detail-view read of a missing Tweet on a non-root node; it never runs for a
   routine read or for a Tweet the node already holds.
3. If that node cannot yet serve the newly-published Tweet, discover providers
   by `tweetId` and retry `get_tweet` there. Tweet provider discovery is the
   slower fallback because the Tweet normally has fewer providers. If those
   reads also fail, stop; do not cycle through more User providers.

Cached author or Tweet data may be displayed immediately, but it never suppresses
this server read sequence.

On iOS and Android, explicit user recovery is attached to pull-to-refresh:

- Profile pull: `resync_user` for the User and direct Tweets.
- Tweet Detail pull: `refresh_tweet`, then `get_comments` for direct Comments.
- Comment Detail pull: `refresh_tweet`, then `get_comments` for direct Replies.

iOS and Android main-feed pull-to-refresh first call `sync_user` for appUser on its access
node when that node differs from appUser's root. This pulls appUser's existing
root state without scanning or explicitly syncing followed Users. The pull
waits for that request, then reloads page zero from the local cache and calls
`get_tweet_feed` as before. It does not require a new-tweet count before syncing.
If the sync fails, the error is logged and the existing reload still proceeds.
The separate session-opening check still runs once per session.

Periodic detail refreshes use ordinary reads and do not force `refresh_tweet`.

TweetWeb currently has no pull-to-refresh interaction. Any Web recovery synchronization must therefore have an explicit, intentional trigger; it must not be accidentally hidden inside a general-purpose cached read helper.

Do not remove the explicit recovery APIs merely because Leither is expected to perform synchronization. They remain necessary until Leither's behavior is verified to be reliable in production. Conversely, do not run these heavier recovery operations on every routine screen opening without a documented need.

## Backend Synchronization Policy

### Feed refactor decision — 2026-10-09

An appUser can follow hundreds of users. Do not turn feed opening or a main-feed
pull into a network check or forced synchronization against every followed root.
Leither provider replication is responsible for keeping followed Users and their
direct Tweet references current. The root still scans local following tweet lists
and checks local provider status; the refactor removes per-following forced sync,
not that local scan. Main-feed pull-to-refresh recovers appUser alone on the access
node, then reads the feed already assembled on its root. It does not discover
posts the root has not yet collected. This deliberately accepts replication delay
in exchange for avoiding network work proportional to the number of followings.

The backend mirrors the client policy above. A node that already provides a
Mimei is kept current by Leither's own replication. The backend keeps no
version or score bookkeeping of its own to detect staleness; the former
`node_update_score`, `node_get_score` and `node_update_mid_by_score` entries
were a workaround for unreliable early replication and have been removed.
`MiMeiIsProvider` — a local table lookup, not a network call — decides whether
provider setup or an explicit recovery pull is needed:

- **Following-feed collection trusts provider replication.** On appUser's root
  node, `update_following_tweets` checks `MiMeiIsProvider` for each followed User
  before reading it. If false, it calls `MiMeiProvide` for that User directly,
  without `MiMeiSync`. It then reads the local tweet list; Leither supplies
  updates to the User and its directly referenced Tweets. This is the behavior
  of `update_following_tweets`. Providing is not an immediate
  freshness barrier, so newly available data may appear on a later feed check.
- **Explicit profile and detail recovery force the sync.** These actions reach
  `refresh_tweet`, `resync_user` and `sync_user`.
  Being a provider promises the copy will catch up, not that it already has.
  On an access node (one that is not the object's root) each of these calls
  `MiMeiSync` directly; on the root node there is nothing to pull. No score
  comparison gates the sync.
- **Access-node feed catch-up still pulls appUser.** The non-root branch of
  `update_following_tweets` calls `MiMeiSync` for appUser to retrieve the feed
  assembled on its root. It does not walk or explicitly sync followed Users.
- **Taking or keeping a copy checks `MiMeiIsProvider` first.** Following an
  account, saving a tweet, quoting a tweet and `mimei_provide` want possession,
  not freshness; replication supplies the rest. A node holding no copy at all is
  not a provider, so the check costs nothing there.

Pulling an object back after a write is not a case the backend has. Clients send
every mutation to the account's root node themselves, so no node forwards a
write and then synchronizes the result back. The delegated-write branches still
present in the legacy `.js` entries are dead paths, not a pattern to copy.

Routine reads still force nothing. `get_tweet` with `fromdetailview="true"`
announces the Tweet only when this node is not already a provider. After that
announcement, Leither—not a client polling loop—is responsible for keeping the
provider copy synchronized; the completion time remains unbounded in the P2P
system.

The one read-triggered pull is a detail-view miss. When `get_tweet` is called with
`fromdetailview="true"` and this node holds no data for the Tweet, the backend:

1. Finds the author's root host from the client's `authorhostid` or, for a Tweet
   quoted by a v3 reply, from the quoted Tweet's author account (`authorid`). With
   no root host known, or when this node is the root, it skips the peer pull.
2. Calls `MiMeiSync` for the Tweet, then `MiMeiIsProvider`/`MiMeiProvide` as in
   the provider-role bullet above.
3. Reads the Tweet again and returns it. If the sync fails, the read reports
   "Tweet not found" and clients continue with provider discovery by `tweetId`.

This is deliberately narrow: the request names a Tweet the user explicitly opened,
and the alternative is reporting "not found" for a Tweet Leither has not yet
delivered. A node that already holds the Tweet takes no sync here.

### Local recovery and rollout guidance — 2026-11-16

The [maintainers' V0.24.74 source review](LEITHER_STRUCTURAL_ANSWERS_2026-11-16.md)
gives the following guidance for future recovery and rollout changes:

- Separate missing local metadata (code `30000`) from missing local version
  records and permission failures (code `1101`). For File MiMei,
  `OpenMM ver is empty` tells the caller that the local alias is missing when
  metadata is present. See the [local read checks](../../reference/LEITHER_AND_MIMEI.md#diagnosing-a-missing-local-file-mimei-version).
- When recovery already knows the object's source node, `MiMeiSync` can take
  its node ID via `SourcePeer`. If the MApp wait budget expires, recheck the
  local read while sync proceeds. A failed `MiMeiShow` lookup leaves network
  existence unknown.
- For app rollouts, an explicit source-directed sync can advance each serving
  node's app copy. A build ID embedded in the app and returned by `health`
  would identify the code that answered. Keep the existing per-node capability
  checks while serving nodes run different builds.

## Review Checklist

Before changing creation, loading, or synchronization code, verify:

1. Is the object being written to the correct root node?
2. For comments/replies, is routing based on the parent author's root node rather than the comment writer's root node?
3. Does the parent receive the correct child Mimei reference?
4. Is the parent backed up and published after its reference changes?
5. Does deletion remove both the pagination-list entry and Mimei reference?
6. Is the code relying on only one level of synchronization?
7. Does the recovery call synchronize the correct parent level for the missing data?
8. Are normal reads and explicit recovery operations kept distinct?
9. Have impacts been checked across iOS, Android, Web, and backend callers?
10. Does a forced synchronization serve explicit user recovery, rather than work
    `MiMeiIsProvider` shows is unnecessary?
