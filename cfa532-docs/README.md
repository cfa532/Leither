# Leither documentation maintained by cfa532

This is the canonical home for our Leither technical reference and the entry point
for documentation throughout this fork. The collection is maintained independently
of `3and4/Leither`, in the fork-owned `cfa532-docs/` namespace. Upstream files stay
at their original paths so their links, examples and future merges continue to work.

## Read first

- [Leither and MiMei Technical Foundation](reference/LEITHER_AND_MIMEI.md): storage,
  versions, commit and pin cost, references, identity, MApps, browser bootstrap,
  versioned runtime evidence, the V0.24.63 CLI/IPFS inspection findings, and the
  V0.24.73 rights model and Files read/write enforcement (section 8.1), and
  username/password and key sign-in from clients as observed on V0.24.47 and
  V0.24.73 (section 8.2), and the V0.24.74 maintainers' source findings on
  deterministic creation, local read errors, synchronization, author sessions
  and MApp rollout, and the V0.24.74 runtime finding that a node runs one call
  at a time per MApp, with the `/entry` writer's limits (section 9.2), and the
  maintainers' group-chat statements of 2026-09 to 2026-11 on sync results,
  version regressions, single-writer design and address announcement (section 7),
  the Files write-gate rollout (section 8.1), the per-app request lock (section
  9.2), CORS and `#` links (sections 9.3–9.4), and node storage, power-loss and
  memory incidents (section 11.1).
- [中文技术参考](reference/zh-CN/LEITHER_AND_MIMEI.md): the existing Chinese edition;
  it is a partial translation and may lag the English reference.
- [Complete source index](UPSTREAM_INDEX.md): all existing non-hidden Markdown,
  HTML and text documentation, examples' READMEs, website drafts and historical
  pages, grouped by purpose. It includes fork additions as well as inherited files.
- [Maintenance and upstream sync](MAINTENANCE.md): ownership, evidence, safe merges
  and the limits of protection from a destructive reset.

## Frequently used source documents

| Topic | Source |
|---|---|
| Overview and setup | [中文 README](../README.md), [English README](../README_EN.md) |
| API map | [API index](../api/Api.md), [MiMei operations](../api/MiMei.md) |
| Key authentication | [Supported contract](../doc/KEY_AUTH_GUIDE.md), [login example](../example/key-auth-login/README.md) |
| Concepts | [MiMei](../doc/MiMei-en.md), [directory model](../doc/Directory-en.md), [PKI](../doc/Pki-en.md) |
| Application hosting | [Application APIs](../api/App.md), [deployment](../api/LApp.md) |
| Typed RPC surface | [Go binding](../lapi/README.md), [RPC](../rpc/README.md), [examples](../example/rpc/) |
| Node operations | [macOS autostart](../leither-autostart-macos-guide.md), [macOS TUS setup](../doc/tus-server-macos-setup.md) |
| Historical context | [Install notes and changelog](../Install.md); its listed version is historical |

## Consolidated evidence and integration contracts

| Document | Scope and status |
|---|---|
| [Runtime issues](reference/RUNTIME_ISSUES.md) | Versioned historical Leither interpreter, API and operational evidence from TweetBackendApp |
| [Tweet data and synchronization contract](integrations/tweet/DATA_AND_SYNC_CONTRACT.md) | Canonical current cross-client ownership, references, routing and recovery invariants |
| [Tweet entry URLs](integrations/tweet/ENTRY_URLS.md) | Canonical current: how the apps find their first node; entry hosts, `setdomain` bindings, providers, the `ENTRY_URLS` files, and the rules and procedures that keep app start-up fail-proof |
| [Leither structural questions (Tweet)](integrations/tweet/LEITHER_STRUCTURAL_QUESTIONS.md) | Questions to upstream about the author identity, cross-node RunMApp, node app codes and write authority; answered 2026-11-13 — see the [maintainers' reply](integrations/tweet/LEITHER_STRUCTURAL_ANSWERS_2026-11-13.md) |
| [Leither structural questions II (Tweet)](integrations/tweet/LEITHER_STRUCTURAL_QUESTIONS_2.md) | Six follow-ups answered on 2026-11-16 in the [maintainers' reply](integrations/tweet/LEITHER_STRUCTURAL_ANSWERS_2026-11-16.md). The `fromnid` decision remains open. |
| [TweetWeb connection management](integrations/tweet/WEB_CONNECTION.md) | Historical server-side connection integration notes; examples are not newly revalidated |
| [Leither read-access questions (LifeDrive)](integrations/lifedrive/LEITHER_READ_ACCESS_QUESTIONS.md) | Questions to upstream, 2026-12-02, answered in part on 2026-12-03 in the [maintainers' draft reply](integrations/lifedrive/LEITHER_READ_ACCESS_ANSWERS_2026-12-03.md): V0.24.80 checks listing and metadata reads; `/ipfs/<cid>` and bitswap stay open by design |
| [Leither read-access questions II (LifeDrive)](integrations/lifedrive/LEITHER_READ_ACCESS_QUESTIONS_2.md) | Follow-ups, 2026-12-03, with our anonymous V0.24.80 probes on gen8; answered 2026-12-04 in the [maintainers' reply](integrations/lifedrive/LEITHER_READ_ACCESS_ANSWERS_2026-12-04.md): V0.24.81 denies every private read with `1101` (HTTP `403`) and allows `MMAddRef` across users; CIDs and macfile ids remain keys to content, so applications must encrypt for privacy |
| [Leither questions III: encrypted content and browser access (LifeDrive)](integrations/lifedrive/LEITHER_ENCRYPTION_AND_BROWSER_QUESTIONS.md) | Questions of 2026-12-05/07 on which private data becomes announced blocks, nodes behind NAT, prompt release of unreferenced CIDs, key facilities, browser authentication and a streaming route; answered 2026-12-08 in the [maintainers' draft reply](integrations/lifedrive/LEITHER_ENCRYPTION_AND_BROWSER_ANSWERS_2026-12-08.md): blocks are announced when written, Database MiMei versions are not blocks, connected peers can fetch from NAT nodes, and nothing new is promised |
| [Leither questions III, follow-up (LifeDrive)](integrations/lifedrive/LEITHER_ENCRYPTION_AND_BROWSER_QUESTIONS_2.md) | Draft, 2026-12-09, not yet sent: no automatic block announcement is visible, what `Provide.Enabled=false` changes, AutoNAT on two nodes; our measurements and answers to the maintainers' two questions |
| [Leither issue: Database MiMei backup cost (LifeDrive)](integrations/lifedrive/LEITHER_DATABASE_BACKUP_COST.md) | Sent 2026-12-14, answered the same day: each backup of a catalog with 14,990 references copies all of them into the new version and removes all of them from the old one, one debug line each; a 2 min 46 s table pass with 20,041 orphan rows; five questions |
| [Leither issue: Database MiMei backup cost, reply (LifeDrive)](integrations/lifedrive/LEITHER_DATABASE_BACKUP_COST_ANSWERS_2026-12-14.md) | The developer's reply of 2026-12-14, unchanged, with our check of gen8's log: a backup holds the MiMei's write lock; a normal catalog backup takes 30–46 s, mostly `check=true` verification; `rmlastver`, `delref` and `check` explained; three fixes proposed; maintenance work to be cut back |
| [Leither issue: Database MiMei backup cost, follow-up (LifeDrive)](integrations/lifedrive/LEITHER_DATABASE_BACKUP_COST_2.md) | Draft, 2026-12-14, not yet sent: approves the three fixes; incremental verification; a backup cut off by a self-update restart before the checkfail; `delref=true` against our probe |
| [LifeDrive key-auth review (中文)](integrations/lifedrive/KEY_AUTH_REVIEW.zh-CN.md) | Historical native-key design and V0.24.12 observations; not the current household auth design |
| [Migration record](MIGRATION.md) | Source revisions and the single maintained destination for every moved document |

The English and Chinese technical foundations above are maintained here as well.
Old document paths in LifeAlbum, TweetBackendApp and TweetWeb contain only
relocation notices. Repository indexes, section links and agent instructions point
to the central documents; there are no full archived copies to update separately.

## Ownership and scope

Maintain new explanations, corrections and versioned observations here. Source
Markdown and runnable examples outside this directory remain inputs to review;
they are not automatically the contract of the installed binary. Prefer installed
help and verified API behavior when a source document disagrees with the runtime.

Leither-specific integration contracts and evidence are consolidated here, grouped
by application. General product architecture, application implementation and release
runbooks stay with their applications. Links back to implementation context preserve
provenance and require the reader's existing access to private repositories.

Normal merge-based fork syncs preserve committed fork-only additions. This directory
is not immune to a force reset or a future conflict at the same path. Follow the
maintenance guide rather than assuming that its name or an ignore rule protects it.

The first consolidation is dated 2026-10-16. The source baseline and full document
inventory are recorded in the source index. New document links become available on GitHub
when the consolidation changes are committed and pushed to this fork.
