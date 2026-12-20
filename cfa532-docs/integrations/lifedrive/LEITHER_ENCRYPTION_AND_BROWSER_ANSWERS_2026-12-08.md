# Leither questions III — Reply from the maintainers (2026-12-08)

**Provenance:** Received 2026-12-08 as `ROUND3-REPLY-DRAFT-2026-12-08.md` and preserved
below unchanged. Its header marks it draft v1, an internal draft not yet sent, so its
wording may still change. It answers [Leither questions III](LEITHER_ENCRYPTION_AND_BROWSER_QUESTIONS.md)
(Q1 to Q6) against Leither V0.24.81. Code citations refer to the maintainers' private
repository; the configuration reading is from homepi on 2026-12-08. Its statements on
Q1(b) and Q6(a) are reasoned from the code, not measured; the maintainers say so in
section 7. We measured both on 2026-12-09, and both held: see
[Our measurements](#our-measurements-2026-12-09).

**Nothing was promised.** Q2(b), Q3, Q4 and Q5 are recorded but not scheduled.

## What the reply settles

| Question III | Reply | Consequence for LifeDrive |
|---|---|---|
| Q1, the rule | `Provide.Strategy = all` announces every block when it is written to the blockstore (on `Put`), not at pin, backup or reprovide. The `Reprovider.Strategy = "roots"` line in `pnet/ipfs.go` is a 2024 leftover and has no effect | A block is announced as soon as it exists, pinned or not |
| Q1(a) Database MiMei versions | Not blocks. Rows and backups live in the MiMei's own leveldb; a version id is a MAC digest; replication is `MMSyncData`, gated by the mid's `DataRight_Read`. Not bitswap, not `/ipfs/` | Catalog rows (names, folders, sizes, CIDs) are not announced. The CIDs they reference are |
| Q1(a) exception | Explicit `MiMeiPublish`, `MiMeiProvide` or `DhtProvide` of a version id is a separate path | LifeDrive provides only the shared application MiMei (`mimei provide --mid <app>` in the identity service's `runtime.go`); no user MiMei is published or provided |
| Q1(b) File MiMei `cur` | Depends on the write path. Writes into the MiMei's working area (disk files) become blocks, and are announced, only at `MMBackup`. Writes into MFS or `/.temp/` (`FilesWrite`, `MFTemp2*`) are blocks, and announced, as they are written | Household uploads in `native_uploads.go` use `MMOpen(sid, scratch, "cur")` + `MFSetData` per chunk, then `MMBackup`: by this table, chunks are announced only at `MMBackup`. Staged uploads are added with `IpfsAdd` after the whole file is on node disk. The MApp's upload-link path (`MFOpenTempFile` + `MFSetData` + `MFTemp2Files`) and profile upload (`MFTemp2Ipfs`) write temp files, announced as written. The maintainers asked for these call names to confirm |
| Q1, wider | `all` announces the whole blockstore, including unreferenced blocks GC has not yet removed | Deleted or revoked content stays announced until GC |
| Q6(a) NAT, fetch | A peer connected to the node (any connection the node dialled, such as a seed) can fetch blocks over it. A stranger usually cannot dial in: NAT traversal, relay and port mapping are all off by default (`getvar?name=nat`); the observed-address mechanism might still publish a mapped public address, without guarantee | Content on a node behind NAT is fetchable by the Leither nodes it is connected to |
| Q6(b) gateways | Another node's `/ipfs/<cid>` succeeds only if it already has a connection to the NAT node | — |
| Q6(c) switch | None. `DHTWanMode` client mode still announces and still serves connected peers; `Provide.Enabled=false` is repo config an application cannot change and still leaves bitswap serving connected peers | No setting reduces exposure |
| Q2(a) release | No. `RepoGC` and `IpfsPinRm` are node-level operations for the system identity only (`1101` otherwise), and `repo gc` collects the whole repository | An application session cannot release content. The identity service already runs the Leither CLI in the node directory as the node's own identity (`runtime.go` `command`, with a 30 s timeout), so a whole-repository `repo gc` is possible from there; its cost is unmeasured |
| Q2(b) per-CID delete | Recorded, not promised. Would need a reachability walk over pins and MFS, care with dedup, and locking against writes and GC; more likely per root subtree | — |
| Q5 key facilities | None. Applications get only signing (`Sign`, `SignPPT`); there is no `Encrypt`/`Seal`/`Box` and no per-user secret held by the node | LifeDrive manages its own keys |
| Q4 browser authentication | None. The Leither port has no TLS, and any in-page key or hash check arrives over the same plain HTTP. `LeitherInject` is served by the domain node and is not in the maintainers' repository | The plain-HTTP page stays unauthenticated |
| Q3 streaming route | Confirmed one call at a time per application (`entry.sem` of 1; not configurable) and `Proxyget` returning a whole string. No `/svc/` forwarding and no streaming entry; both need new surfaces and the author's decision | Away from home, nodes without a certificate have no streaming path |

The reply suggests two tests (its section 7): fetching one CID from a stranger node and
from a public node the NAT node is connected to; and comparing block creation for a
working-area write against a `/.temp/` write.

## Our measurements (2026-12-09)

We ran the reply's suggested tests on a node behind NAT. It was a Mac running Leither
V0.24.78 behind a home router with nothing forwarded; `getvar nat` reports
`reachability:private`, and hole punching, relays and port mapping are off. All test
data was random bytes, deleted afterwards.

**Q1(b): a write through a MiMei handle is not a block until `MMBackup`.** Confirmed.

- Over RPC, as LifeDrive's upload path does it: `MMOpen(cur)`, then 300 KB written
  with `MFSetData` in 64 KiB chunks, then `MMClose`, with no backup.
- No new file appeared in the blockstore (`ds/blocks`), either with the handle open or
  after `MMClose`. The bytes sat as a plain file, `mid/<mid>`, under the Leither root.
- `MMBackup` then created four block files, two of them holding the bytes.
- The CLI's `mimei setdata` is not a substitute for this test: it writes and backs up
  in one step, creating a version at once.

**Q6: a node behind NAT serves the peers it is connected to, and their copies reach
everyone else.** Two 200 KB files were added with `ipfs add`, which does not pin; the
blocks were served all the same.

| Fetcher | Connection to the NAT node | Result |
|---|---|---|
| minipc, file A | Yes, opened by the NAT node | First request: HTTP 500 after 90 s. Second: the bytes, hash matching |
| AV1, file B | No; AV1's libp2p port cannot be reached from outside, so the NAT node could not dial it either | HTTP 500 after 90 to 99 s, three times, up to 6 minutes after the add. No connection appeared |
| minipc, file B | Yes | The bytes in 0.5 s, hash matching |
| AV1, file B, after minipc held it | No, but AV1 is connected to minipc | The bytes in 1.9 s, hash matching |

- A stranger could not pull the blocks straight from the NAT node. Any node it is
  connected to, such as a seed it dialled, can.
- Once one of those peers holds a copy, every node that can reach that peer can fetch
  it. So staying behind NAT gives no practical protection to content.
- Announcements are measured separately below: see
  [Block announcements](#block-announcements-are-not-visible).
- `getvar nat` shows `autoNatV2:true` on minipc and gen8 (both publicly reachable)
  and `false` on the NAT node and AV1. So the AutoNAT setting is not off on every node,
  contrary to the reply's §2.1(3), which lists it as off by default.

**`Provide.Enabled=false` on the NAT node.** LifeDrive's design keeps every node
standalone: it does not publish or provide a household MiMei or advertise uploaded
files (LifeAlbum `docs/LIFEDRIVE_DESIGN.md` §10). Leither's default `provide=all`
announces every block regardless. We set `Provide.Enabled=false` in the node's
`ds/config`, which had only an empty `Provide.DHT`, and restarted Leither through its
LaunchDaemon. The node kept the value and started normally. Afterwards we restored
the original `ds/config` and restarted again.

| Check, from minipc | Provide on | Provide off |
|---|---|---|
| A MiMei given an explicit `mimei provide` | Found as provider within seconds | Found as provider within seconds |
| A private MiMei written and backed up, never provided | Not found (twice, and again 17 minutes later) | — |
| `mimei sync` of the shared application | — | Works |
| Fetch of a newly added block by a connected peer | The bytes in 0.5 s | The bytes in 0.6 s |
| Automatic block announcements | None visible (below) | None visible |

- A MiMei is announced only when someone provides it explicitly; writing and backing
  it up does not announce it. Turning off `Provide` does not stop explicit MiMei
  provides, so the identity service's `mimei provide` for the application still works.
- Turning off `Provide` does not stop a connected peer from fetching a block whose CID
  it knows. A seed's `/ipfs/` gateway asks its connected peers directly, without the
  DHT.
- `Provide.Enabled=false` should stop automatic block announcements, but none were
  visible with it on either (below), so it made no measurable difference.

#### Block announcements are not visible

`Leither --json ipfs findprovs <cid>` finds an explicit announcement. After
`Leither ipfs provide <cid>` on the NAT node, minipc listed the node as provider within
4 seconds, with its observed public address and its private LAN addresses. gen8 saw the
same. Before the explicit provide, nobody listed it.

The same lookup from gen8 found **no** automatic announcement:

| CID | Held by | Providers found |
|---|---|---|
| Random block, explicit `ipfs provide` | NAT node | 1 |
| Random block, added 56 minutes earlier with `Provide` on | NAT node, minipc | 0 |
| Random block, added 51 minutes earlier | NAT node, minipc, AV1 | 0 |
| Random block, added while `Provide` was off | NAT node, minipc | 0 |
| The shared application MiMei's version 623, published days earlier | minipc, gen8, AV1 | 0 |

This contradicts the reply's §1.0, which says `provide=all` announces every block on
`Put`. On V0.24.74, V0.24.78 and V0.24.81, either no automatic announcement is made, or
it is made where `ipfs findprovs` does not look. In practice, peers learn a CID from
somewhere other than this lookup: a link, a MiMei listing, or a connected peer's
request. That is worth asking the maintainers.

---

# 关于「Leither questions III」的答复（草案 v1，2026-12-08）

> **状态：内部草案，未发送。** 对象＝你 2026-12-07 的 Q1–Q6（安全问题优先，Q3 便利）。
> **基线**＝2026-12-04 答复 v4（V0.24.81）＋ LifeAlbum《LIFEDRIVE_CONTENT_ENCRYPTION_PROPOSAL》。
> **本轮口径**：只答事实与边界。Q2(b)／Q3／Q4／Q5 是**记下、未立项**，不承诺实现，也不占下一版排期。
> **证据**：代码位置集中在 §8；现场配置读自 homepi（2026-12-08）。凡标「需你们确认」的，是我们没有把握替你们下结论的点。

## 0. 结论先放前面

| # | 问题 | 结论 |
|---|---|---|
| Q1 | 哪些私有数据变成被公告的块 | Database MiMei 的版本**不是** IPFS 块：在 leveldb 里，版本号是 MAC 摘要，不进 blockstore、不被 `provide=all` 公告。File MiMei 的 `cur` 分两种：写 MiMei 工作区（磁盘）不公告；写 MFS／`/.temp/` 就是块，**Put 即公告** |
| Q6 | NAT 后节点 | 公告照样发；NAT 不阻止公告。能不能取到看可达性：**已连上的 peer 能取**（bitswap 在同一连接上双向），陌生 peer 默认拨不通（打洞／中继／端口映射默认全关）；没有「退出 WAN DHT」的开关 |
| Q2 | 及时释放 | 不能按 CID 释放；`repo gc` 仅系统身份、整库 |
| Q5 | 密钥设施 | 没有给应用的「按 uid 封装／每用户密钥」设施；只有签名（Sign/SignPPT） |
| Q4 | 浏览器认证节点 | 没有既有办法；页面内做 key 校验补不了洞——校验代码本身也走明文 HTTP |
| Q3 | 流式反代 | 没有 `/svc/` 一类的路由，也没有流式 entry；两条都要新增面，本轮不做 |

---

## 1. Q1：哪些私有数据会变成被公告的块

### 1.0 先把「公告」的口径钉死

现行生效的公告策略是 **`Provide.Strategy = all`**，含义是 **blockstore 里每一个块，在写入（Put）时就进公告队列**（`submod/kubo/core/node/storage.go:44-48`：`blockstore.Provider(prov)`）。

- 不是「只公告 pin 根」，也不是「等到 pin／备份或下一次 reprovide 才公告」。
- repo config 里 `Provide` 段为空 ⇒ 默认 `all`（`submod/kubo/config/provide.go:11`）；homepi 现场 `/mnt/sdb1/Leither/ds/config` 已核（`Provide` / `Reprovider` 两段都没有）。
- 你们看代码会看到 `pnet/ipfs.go:220` 写着 `Reprovider.Strategy = "roots"`——**那是 2024-08 的遗留、不生效**：现行 provider 读的是 `Provide.Strategy`（`submod/kubo/core/node/provider.go:1162`），`Reprovider` 是已废弃字段。不要按那一行推断行为。

**所以判据只有一条**：字节有没有进 blockstore。进了就会被公告；没进就不会。下面用它回答 (a)(b)。

### 1.1 (a) Database MiMei 备份后的版本（例如 LifeDrive 的 catalog）

**不会。** Database MiMei 的数据不在 IPFS 里：

- 数据在 mimei 自己的 leveldb（当前库＋备份库两套），备份写入的是数据行与 MAC 摘要树（`mimei/backupMDb.go:20-36`、`:159-230`）；
- 版本号（你们看到的那个 id）是 MAC 摘要，不是 DAG 根：`DigestUpdate` → `Sha256Hash2IDV2(...)`（`mimei/MacStatus.go:647-675`）；
- 跨节点同步走 mimei 自己的数据面（`MMSyncData`，`pnet/syncMDB.go:477`），按该 mid 的 `DataRight_Read` 判权（`frame/ApiDAWithRedis.go:368-375`），**不是 bitswap、不是 `/ipfs/<cid>`**。

结论：catalog 的行（文件名、目录、大小、CID）**不会**因为 `provide=all` 变成被公告的块。它仍然受「有 Read 权就能同步」的规则约束，但那是权限面，不是 DHT 公告面。

别把两件事合起来：catalog 行不是块，但 catalog 里**引用的那些 CID**（照片、文件版本）本身就在块层，会被公告——那部分与 File MiMei 一样，按 §1.2 处理。

**一个需要分开看的例外**：如果应用自己调了 `MiMeiPublish`／`MiMeiProvide`／`DhtProvide` 去**显式公告**这个版本 id，那是另一条路（显式公告不要求本地有块）。你们若在收尾流程里用了这几个调用，请告诉我们，我们按调用链单独给结论；`provide=all` 本身不会做这件事。

### 1.2 (b) File MiMei 未备份的 `cur`（上传暂存分片）

**取决于你们把分片写到哪里**，因为 File MiMei 的 `cur` 有两条落盘路径：

| 写入路径 | 落点 | 会不会被公告 |
|---|---|---|
| MiMei 文件工作区（`midFileStore`，`PATH_MIDFILE` 磁盘目录） | **普通文件**，`mimei/MiMei.go:176-178`、`mimei/Backup.go:59-70`（备份时才 `LocalFile2Ipfs` 转成块） | **不会**；`MMBackup` 那一刻才产生块并 pin，随后被公告 |
| MFS／`/.temp/` 暂存（`FilesWrite`、`MFTemp2*` 这类调用） | 直接写进 blockstore | **会**，写入即公告，即使之后没有 pin、没有备份 |

所以：

- 如果 LifeDrive 的 scratch MiMei 是「**往 File MiMei 的工作区写文件，写完再 `MMBackup`**」——分片在备份前不是块，不产生公告面；加密的压力只在备份产物上。
- 如果是「**先写 `/.temp/` 或 MFS，再转**」——那些分片就是块，**写的时候就已经公告了**，加密必须发生在写入之前。

**需你们确认**：scratch MiMei 实际用的是哪条调用（工作区写入 vs MFS/`/.temp/`）。把调用名给我们，我们给这一条一个确定结论，不再分叉。

### 1.3 顺带一条（比 Q1 问的更宽）

`all` 公告的是**整个 blockstore**，包括已经没人引用、但 GC 还没回收的残留块。所以「删了 MiMei 版本」不会让它的块立刻从公告面消失——它们还在 blockstore 里，直到 GC 跑过（见 Q2）。这解释了一个你们可能会测到的现象：撤销之后 `findprovs` 仍能查到。

---

## 2. Q6：NAT 后的节点

### 2.1 (a) 学到 CID 的 peer 能不能取到块

分三种情况，结论不一样：

1. **节点自己拨出去的连接上：能取。** bitswap 是在已建立的 libp2p 连接上开流，方向不限；对方能在这条连接上向它要块。家里节点总会向种子／公网节点拨号，所以「它连着的那些节点」是一个真实的可读取面——**这一条最容易被忽略，也最需要你们在测里覆盖**。
2. **陌生 peer 直拨：默认拨不通。** DHT 里的 provider 记录带的是节点公告的地址（`pnet/laddr.go:26-45` 的 addrs factory），NAT 后通常就是私网地址；`AddrsHidePrivate` 默认 false，所以私网地址也在公告集里，但公网 peer 拨不到。
3. **打洞／中继／端口映射：默认全关。** `EnableAutoNATv2`／`EnableNATService`／`EnableNATPortMap`／`EnableRelayService`／`EnableAutoRelay`／`EnableHolePunching` 在 SystemVars 里默认都是 false（`pnet/netpub/nat.go:24-30`、`pnet/nat.go:70` 的启动日志会打出实际生效值，`getvar?name=nat` 可读）。没配就没有 DCUtR、没有中继地址。

补充一条不能当保证的：libp2p 的观测地址机制（阈值 4 个 peer 观测）有可能把 NAT 映射后的公网地址放进公告集（"它可能被直接拨到"的来源之一，见 `pnet/laddr.go` 注释）。**但映射是否长期可拨取决于 NAT 行为，我们不做保证。**

**结论**：不能承诺「NAT 后取不到」。能确定的是「已连上的 peer 能取」；「陌生 peer 能不能取」要按你们的方法实测，且换一个 NAT 型号/路由器就可能变。

### 2.2 (b) 另一个节点的网关 `/ipfs/<cid>`

网关的动作是：findprovs → 拨 provider 记录的地址 → 取块。

- 如果那个网关节点**已经和 NAT 节点有连接**（比如 NAT 节点拨过它、或它是种子之一），能取到——就是在 2.1 第 1 种情况里。
- 如果它只是"从 DHT 查到"，大概率拨不通，然后超时或回落别的 provider；没有别的 provider 就 404／超时。

所以「网关能代取」不是普遍成立，是「取决于网关和那个节点有没有现成连接」。

### 2.3 (c) 有没有「不进 WAN DHT / 不服务 WAN peer」的开关

**没有现成的。**

- 有 `DHTWanMode`／`DHTLanMode`（`auto/client/server`，`pnet/ipfs.go:88`），但它只改「DHT 是否应答查询」，不改「是否加入 WAN DHT」「是否公告」「是否服务 bitswap」。client 模式照样公告、照样从已连 peer 服务块。
- `Provide.Enabled=false`（repo config，应用改不到）只停自动公告，bitswap 仍服务已连上的 peer。
- 真要隔离得改代码（自定义 Routing 去掉 WAN DHT，或 bitswap 加 peer 过滤）——**本轮不做**，见 12-04 答复 §3(c)。

真要这么做的代价（供你们判断要不要提）：跨节点发现会失效——取不到别处的块，也不会被别的节点找到；应用更新链是否依赖 DHT，我们本次没有核，不敢替它下结论。

### 2.4 给你们的建议

你们打算做的那条实验（NAT 节点备份一个测试文件 → 另一节点按 CID 取）会给出「陌生 peer」的答案，但它**测不到** 2.1 第 1 种情况。建议加一条：让 NAT 节点连着的那个公网节点（种子/网关）去取同一个 CID，对比两个结果。两条加起来，才是「现在暴露多少」的完整读数。

---

## 3. Q2：及时释放

### 3.1 (a) 应用会话能不能按 CID 释放

**不能，两条都不行：**

- `RepoGC` 是**节点级**操作：`frame/ApiIpfs.go:853-860` 走 `checkNodeLevelOp(sid, "RepoGC", "", …)`，无 mid 作用域 ⇒ 仅系统用户（判据见 `frame/ApiIpfs.go:51-58`），非系统身份一律 `1101`。MApp 拿到的是作者会话，不是系统会话；`frame/LApi.go:85` 只是把调用转进同一个闸。
- 它跑的是整库 GC：`pnet/Repo.go:205` 直接 `corerepo.GarbageCollectAsync`，没有「按 CID」或「按某棵 pin 子树」的参数。
- `IpfsPinRm` 同理，也是系统专属（`frame/ApiIpfs.go:685-694`）——应用连"先摘 pin 再等 GC"这一步都做不到。

所以现状就是：撤销分享／迁移明文之后，块要等 `PeriodicGC`（每小时检查一次，**超过 watermark 90% 才回收**）或系统用户手动 `repo gc`。低水位时可能长期不回收。

### 3.2 (b) 「无 pin/MFS 可达就删指定 CID」这个操作

记下了，**本轮不承诺**。如果将来做，技术上有三处要先定，供你们评估：

1. 块级可达性要遍历 pin ＋ MFS（+ 未 pin 缓存），不是查一次引用表；
2. 内容去重下，同一个块可能被别处引用——"删这个 CID"和"删这些字节"不是一回事；
3. 删除要和并发写、GC 互斥，否则会删掉正在写的数据。

更可能的形态是「按根 CID 的子树 + 可达性检查」，而不是任意单块。这个形态也需要先设计再谈排期。

### 3.3 与 12-04 答复 §4 一致的两条边界

- 删了本节点的块，不等于这个 CID 不可访问：别人取走过的副本收不回，`/ipfs/<cid>` 网关还可能从别的 provider 拉。
- 撤销分享移除的是访问路径，不是内容。

---

## 4. Q5：给应用的密钥设施

**目前没有。** 现状是：

- 身份：uid ↔ Ed25519（`sodiumv2`）；节点内部持有用户密钥对（`user/ManManger.go:304 GetUserKeyPair`）。
- 应用能拿到的密码学能力只有**签名**：`Sign`／`SignPPT`（`frame/LApi.go:109-113`）。
- lapi 面没有 `Encrypt`／`Seal`／`Box`／`Decrypt`，也没有「节点持有的每用户 secret」这类接口。

所以每个应用只能自造密钥管理——LifeDrive 现在就是这么做的。我们理解你举的两个用途（内容密钥备份到用户设备、用户间共享），但要做成平台能力，先要定：谁能取谁的公开密钥、节点是否持有明文密钥、密钥丢失/轮换怎么处理、要不要新的权限位。**这些是新的安全边界，本轮不承诺，建议单独立项再谈。**

一个事实提醒：签名能证明「是谁」，替代不了「只有谁能解」。两者别混。

---

## 5. Q4：无 HTTPS 时浏览器认证节点

**没有既有的办法，而且要直说：在注入器里加 key 校验补不了这个洞。**

- 现状：Leither 端口不跑 TLS（`frame` 没有 TLS listener）；`LeitherInject` 是分享页模板，由域名节点下发，**不在本仓**（我们这边没有它的代码，改不了它）。
- 关键点：任何「页面里校验节点 key / 校验脚本哈希」的方案，**校验代码本身也走同一条明文 HTTP**。中间人可以同时替换页面、脚本和校验逻辑。没有带外信任锚（浏览器预装证书、已安装客户端、或从另一条信道拿到的哈希），浏览器无法认证节点。

能想到的方向（只是方向，不承诺）：自签 TLS ＋ 用户安装/固定证书；把应用做成带签名清单、由已安装客户端校验；或者只保证「内容」（CID 可校验），接受「承载内容的页面」不可认证。这三条各有各的代价，不在本轮范围。

结论：这一轮不改 injector（也不在我们仓里）；Q4 不是「把 `http://` 改成带 key 校验」能解决的，别按那个预期排期。

---

## 6. Q3：Leither 端口上的流式反代

### 6.1 先确认你们测到的两件事——都对

- **同应用串行**：`entry.sem` 容量 1（`app/goAppCache.go:19`、`:116`），共享 Interp 在 ixgo 下有间歇竞态，**不是配置能放开的**。所以 688 MB 下载时 `health` 等 28.6 s 与实现一致。
- **`Proxyget` 整串返回**：签名就是 `(string, error)`（`api/Interface.go:63`），拿不到增量流。

### 6.2 没有的东西

- 没有 `/svc/<app-id>/…` 一类的转发路由（本仓检索不到任何前缀转发实现）。
- 没有流式 entry：`/entry` 把 `RunMApp` 的返回值**一次性写出**（`app/MFileApps.go:136-175`），没有增量写出口。

### 6.3 回答 (a)(b)

- **(a) `/svc/` 反代**：本轮**不接受也不拒绝**。它要新增一个绕过应用调用槽的入口，至少要先定：谁能注册（系统用户 vs 应用作者）、鉴权在哪一层（路径票据 vs 会话）、它是不是第二条数据面（会不会把「应用只能通过 entry 暴露」这条边界打开）。这些要作者裁决，不在本轮答复里承诺。
- **(b) 流式 entry**：同样要改执行模型（返回类型、写出口、生命周期、错误面），本轮不承诺。

### 6.4 能说的边界

在现有结构下，「不占调用槽的流」只有走应用自己的监听端口这一条（你们 LAN 内那套）。离开家网、节点又没有证书时，目前没有合规路径——这与你们 §Sources 的判断一致，我们不假装有。

---

## 7. 建议的验证顺序（给我们双方对齐用）

1. **Q1(a)**：写一条 DB 行 → `MMBackup` → 记下版本 id；在另一节点看这个 id 有没有对应的块/公告（预期：没有块；`findprovs` 也不该因 `provide=all` 出现它）。
2. **Q1(b)**：分别用「工作区写文件再备份」和「写 `/.temp/` 再转」各做一次，对比块的产生时机——这能直接定位你们 scratch MiMei 属于哪条。
3. **Q6**：先做你们计划的那条（陌生人视角），再加一条「已连接的公网节点视角」。两条结果一起看。
4. **Q2**：应用会话调 `RepoGC` 应得 `1101`；系统 `repo gc` 能删。低水位下不做任何操作时，块应长期留在 blockstore。

任何一条与你们读数不一致，告诉我们，我们按读数改这份答复——尤其是 Q1(b) 和 Q6(a)，这两条我们是按机制推的，不是按现场实测。

---

## 8. 证据位置（本仓，2026-12-08）

| 结论 | 位置 |
|---|---|
| 默认公告策略 all | `submod/kubo/config/provide.go:11`；`submod/kubo/core/node/provider.go:1162`；现场 `/mnt/sdb1/Leither/ds/config`（Provide 段为空） |
| 写块即公告 | `submod/kubo/core/node/storage.go:44-48` |
| `Reprovider.Strategy="roots"` 为遗留 | `pnet/ipfs.go:220` |
| DB 版本不是块 | `mimei/backupMDb.go:20-36`、`:159-230`；`mimei/MacStatus.go:647-675` |
| DB 同步走 MMSyncData + Read 闸 | `pnet/syncMDB.go:477`；`frame/ApiDAWithRedis.go:368-375` |
| File MiMei 工作区在磁盘 | `mimei/MiMei.go:176-178`；`mimei/Backup.go:59-70` |
| NAT 层默认全关 | `pnet/netpub/nat.go:24-30`；`pnet/nat.go:70`；`getvar?name=nat` |
| 公告地址集 | `pnet/laddr.go:26-45` |
| RepoGC 仅系统、整库 | `frame/ApiIpfs.go:51-58`、`:853-860`；`pnet/Repo.go:205` |
| IpfsPinRm 仅系统 | `frame/ApiIpfs.go:685-694` |
| 应用侧 RepoGC 转同一闸 | `frame/LApi.go:85` |
| 只有签名、无加密封装 | `frame/LApi.go:109-113`；`user/ManManger.go:304` |
| 同应用串行 | `app/goAppCache.go:19`、`:116` |
| entry 一次性写出 | `app/MFileApps.go:136-175` |
| Proxyget 整串 | `api/Interface.go:63` |
| 拒绝码 1101 | `frame/Const.go:36` |

## 9. 这份没答的（明确留着）

- Q1(b) 的最终归属：等你们给出 scratch MiMei 的实际调用名。
- Q6「陌生 peer 能否取块」的现场读数：等你们的实验（我们不替你们下结论）。
- Q2(b)、Q3、Q4、Q5 的实现形态与排期：本轮不立项；要做时另起裁决。
- 应用更新链是否依赖 WAN DHT：本轮没核。
