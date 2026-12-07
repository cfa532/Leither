# Leither Read-Access Questions II — Reply from the maintainers (2026-12-04)

**Provenance:** Received 2026-12-04 as `ROUND2-REPLY-V4-2026-12-04.md` (reply v4) and
preserved below unchanged. It answers [questions II](LEITHER_READ_ACCESS_QUESTIONS_2.md)
and describes Leither V0.24.81, rolled out from 2026-12-04 21:42 to qxz, tx, gen8,
minipc and homepi. Code citations refer to the maintainers' private repository.

**Our check:** gen8 and minipc reported `V0.24.81` on 2026-12-04; AV1
(`drive.lepan.org`) still reported `V0.24.74`. Our anonymous probes on gen8 against a
household member's private drive, identity and catalog then returned `1101:Permission
denied` for every read listed in questions II, including the `mm://` forms, `/.mm`,
`MFLs`, `mminfo`, `MMGetRef` and database `Hscan`/`Hget`, and HTTP `403` for
`GET /mm/<mid>:last/`. `MMOpen` still returns a handle. We did not test `MMAddRef` or
`MFOpenMacFile`.

**Correction to the reply:** section 1(b) says the `1101` we measured came from
`MMAddRef`. We did not call `MMAddRef`; our `1101` was `MMGetRef` and the catalog reads
by a user who cannot read another member's catalog. The reply's answer is unaffected.

## What the reply settles

| Question II | Reply | Status |
|---|---|---|
| 1(a) which DHT | Leither's own WAN/LAN DHT (`/ipfs/mimei/kad/1.0.0`, `/ipfs/lan/kad/1.0.0`), not the public IPFS DHT; joined only through Leither seed nodes. No allowlist: any publicly reachable Leither node may join and hold provider records | Answered |
| 1(b) provide only public roots | Possible, not this round. Block-level filtering needs a DAG walk; `roots` announces every pin root, private ones included; records outlive revocation by their TTL; it does not change bitswap or `/ipfs/` | Declined |
| 1(c) encryption | No change to the block layer and no data-plane encryption planned. "Don't wait for us": encrypt before content enters Leither | Answered: LifeDrive's job |
| 2 `MMAddRef` across users | V0.24.81 drops the ownership check: only `Write` on the target MiMei. Same-photo dedup and the avatar CID work again. `MFSetCid` was never affected | Answered |
| 2, consequence | `MFOpenMacFile` no longer requires the given mid to reference the file id; a non-empty mid the caller can read suffices. A macfile id, like a CID, is a key to the content | New |
| 3 denial responses | `1101` for every read denial (content, listing, metadata, database); HTTP `403` for `/mm/` (also with no session); `404` missing; `500` real faults; `5006` kept for operations that need an administrator | Answered |
| 4 when a CID stops being served | Last reference removed → recursive pin removed, but blocks go only when GC runs, hourly and only above the watermark (default 90% of `StorageMax`). A CID still reachable from another pin stays. After GC `/ipfs/<cid>` may fetch from another provider. A node that fetched a block keeps and serves it until its own GC. Revoking a share removes an access path, not the content | Answered |

---

# 关于「Leither Read-Access Questions II」的答复（v4，2026-12-04）

> **对应版本**：V0.24.81。2026-12-04 21:42 起向 qxz／tx／gen8／minipc／homepi 五个节点滚动发布（本文写于发布进行中，到版查询见 §6）。
> **对象**：你 2026-12-03 的 follow-up（Q1–Q4）。本文接 2026-12-03 的 v2 答复，只写变化和结论，不重述背景。
> **一句话**：Q2 的两处归属闸已撤（id 即内容），Q3 的拒绝码已统一（1101／HTTP 403）；Q1／Q4 口径不变。

## 0. 这一版改了什么

| 场景 | V0.24.80（你现在可能看到的） | V0.24.81 起 |
|---|---|---|
| Q2 `MMAddRef(B_catalog, cid)` | `1101` 拒绝（要求对来源 mid 有读权） | **允许**（只判 B 的 catalog `Write`） |
| Q2 `MFOpenMacFile(mid, fileid)` | 要求 `mid` 是该 fileid 的引用者 | **不再要求**（空 `mid` 仍拒） |
| Q3 `FilesLs`／`MFLs`／`FilesStat` 无读权 | `5006` “Run as administrator” | **`1101` Permission denied** |
| Q3 `getvar`（版本/权限四名）、`MiMeiShow`、`GetMiMeiStat`、`MMOpenUrl(files://.mm)` | `5006` | **`1101`** |
| Q3 DB `Hscan`／`Hget` 无读权 | 无码字符串 `Forbidden operation! …` | **`1101`**（`dbID`/`rights` 只进节点日志） |
| Q3 HTTP `/mm/` 无读权 | HTTP `500` | **HTTP `403`** |

**版本判断**：`curl -s 'http://<node>:<端口>/getvar?name=ver'`，到版返回 `"V0.24.81"`。仍是 `"V0.24.80"` 的节点按左列旧行为，不是新逻辑没生效。

## 1. Q2：MMAddRef 与同一内容

**模型变更（2026-12-04）**：macfile id 与 IPFS CID 等同——两者都是内容摘要，id 即内容，泄漏 id 等同泄漏内容。引用登记层不再按「其它引用 mid 的读权」判归属。

- **(a)** V0.24.80 上 `MMAddRef` 的归属校验不区分类型：CID 和内部 macfile id 都会被查。V0.24.81 起不再判归属，只检查目标 mid 的 `Write`。
- **(b)** **你测到的 `1101` 就是 V0.24.80 的旧闸**（看板 `#731`）。V0.24.81 起同样的调用不再被拒：B 的 `MMAddRef(B_catalog, cid)` 只要求 B 对 B 的 catalog 有 `Write`，不再要求 B 对 A 的 mid 有读权。家庭同照片、头像 CID 这类跨 mid 复用都会恢复。
- **(c)** `MFSetCid` 本来就不受该规则影响（走内部引用路径，没有归属闸），两版都可用。V0.24.80 上唯一的副作用是：`MFSetCid` 把接收方 mid 写进该 CID 的被引用表后，后续对同一 CID 的 `MMAddRef` 可能仍被 `1101` 拒绝；V0.24.81 起此副作用消失。

**需要一并说明**：这次撤销与 mac 文件打开口的归属绑定是同一决定——`MFOpenMacFile` 也不再要求「调用方给的 mid 引用过这个 fileid」。V0.24.81 起，知道 macfile id 就能按 id 打开（仍需非空 mid；读数据时按该 mid 校验 `Read`，空 mid 仍拒）。**`mid` 权限只决定用哪个数据区会话、读数据时有没有 Read，不再是内容归属边界。** 如果 LifeDrive 把 mac 内容的隔离建立在 mid 权限上，需要按这个模型重新评估；若要求「id 泄漏时内容仍保密」，只能在内容进入 Leither 之前由 LifeDrive 自己加密。

## 2. Q3：拒绝响应

**V0.24.81 起的契约**：

| 场景 | V0.24.80 | V0.24.81 |
|---|---|---|
| `MFGetData`／`MFReaddir` 无读权 | `1101` | `1101`（保持） |
| `FilesLs`／`MFLs`／`FilesStat` 无读权 | `5006` “Run as administrator” | **`1101` Permission denied** |
| `getvar` 的 `mmversions`／`mmvernamed`／`mimeiversions`／`mmrights`、`MiMeiShow`、`GetMiMeiStat`、`MMOpenUrl(files://.mm)` | `5006` | **`1101`** |
| DB `Hscan`／`Hget` 无读权 | 无数字码 `Forbidden operation! dbID=… info.Right=…` | **`1101`**；`dbID`／`rights` 只进节点日志 |
| HTTP `/mm/` 无读权 | HTTP `500` | **HTTP `403`**（无会话也 403） |
| 资源不存在 | 404／missing | 保持 |
| 真故障 | 500／其它 | 保持 500 |

- **(a)** 客户端可以依赖 **`1101` ＝ 拒绝**；missing 用 404／不存在，failed 用 500／其它。`MFGetData`／`MFReaddir` 的 `1101` 保持稳定。
- **(b)** DB 读拒绝带数字码（`1101`），细节不再拼进给客户端的错误串。
- **(c)** HTTP `/mm/` 拒绝返回 403（不单独做 401，避免与 guest 只读主体混淆）。
- **(d)** 读拒绝不再用 “Run as administrator”，统一为 “Permission denied”；`5006` 保留给真正需要管理员权限的操作。

**代码落点**：`frame 811c4ad`（`#725`/`#726` 读闸 `5006`→`1101`）、`mimei ca380cb`（DB `1101`、`OpenMMHttpFile` `1101`）、`pnet 4b72ea4`（`/mm/` `1101`→`fs.ErrPermission`→`403`）。三模块 `go test ./...`／`go vet ./...` 本地全绿；CI 1216（frame／mimei／pnet 批量）✅。

## 3. Q1：私有 CID 的 DHT 公告（口径不变）

**(a) 不是公网 IPFS DHT。** Leither 用自建 WAN/LAN 双 DHT：WAN 协议 `/ipfs/mimei/kad/1.0.0`，LAN `/ipfs/lan/kad/1.0.0`；公网 IPFS 的 `/ipfs/kad/1.0.0` 不服务，公共 bootstrap 已关闭，只从 Leither 种子节点加入。provider 记录只落在 Leither 节点上。

边界：DHT 不设节点白名单，任何公网可达的 Leither 节点都能加入并成为 provider 记录的持有者；节点也接受任意 libp2p 入站连接，bitswap 对连上的 peer 按 CID 回块，HTTP `/ipfs/<cid>` 对知道 CID 的人开放。**公告面收窄到 Leither 节点，不等于读取面收窄。**

**(b) 技术上可以做，但本轮不做。** 过滤点在本地公告侧，不需要 per-peer 身份判断；但「某块只被私有 MiMei 引用」不是现成索引：MiMei 元数据只到文件根 CID，块级 DAG 节点要沿 DAG 展开；只按根过滤的话内部块仍会被公告。`roots` 策略也不等于「只公告已发布 MiMei 的根」——它公告所有 pin 根（含私有）。公告有 TTL 和 reprovide 周期，权限撤销后已发出的记录不会立刻消失。最关键的：它只减少「CID 被谁发现」，不改变 bitswap／`/ipfs/` 的读取语义。

**(c) 直说：目前不改块提供层，也不把数据面加密作为在做的方向；不要等我们。** 如果 LifeDrive 需要「没有授权就拿不到明文」这一保证，合适的落点是内容进入 Leither 之前由 LifeDrive 自己加密。我们继续按「CID 即钥匙」如实写文档，不承诺「私有块只服务有权 peer」。

## 4. Q4：CID 何时停止服务（口径不变）

1. 最后一个显式引用移除时，`delRef` 会摘掉该 CID 的 recursive pin（`clearObjByID` → `IpfsPinRm`），但块要等 **GC 真正跑过** 才删除。`PeriodicGC` 每小时检查一次，**只有存储超过 watermark（默认 90% × StorageMax）才回收**；低水位时可能长期不回收。手动 `repo gc` 才可强制。
2. **「最后一个 MiMei 引用」不等于「没有 pin」**：同一 CID 可能仍是另一个 pinned DAG 的子块（内容去重），此时不会被回收，节点仍会服务。权威条件是「没有任何 pin／MFS root 能到达它，且 GC 已跑」。
3. **GC 之后**：bitswap 不再有块，不能服务；但 `/ipfs/<cid>` 网关仍可能**从网络拉取**后返回（别的节点有 provider 时），没有 provider 才 404／超时。所以「本节点停止服务」与「这个 CID 停止可访问」不是一回事。
4. **通过 bitswap 取过块的节点**：块会写入本地 blockstore。若这次取块属于某个 pin 操作，会被 pin 住；若是临时读取（网关／预览），是未 pin 缓存，GC 可回收。只要块还在，bitswap 就会服务其他 peer（无 pin／peer 过滤），`provide=all` 也可能公告它。**取过块的节点可以继续服务，撤销无法收回已取走的字节。**
5. **分享撤销**：删除分享副本的版本只移除接收方的引用／pin；owner 的 catalog 仍引用同一 CID，pin 还在，节点继续服务。接收方已下载的副本仍在（pin 或缓存）。所以「撤销分享」是移除访问路径，不是删除内容。

## 5. 没有变的部分（明确不承诺）

- **块提供层**：bitswap 无 peer 过滤、provide=`all`，按「CID 即钥匙」如实说明；不承诺「私有块只服务有权 peer」，也不把数据面加密作为在做的方向（见 §3(c)）。
- **枚举收窄不等于读权收窄**：`IpfsPinLs`／`RepoLs` 已改为系统会话专属（V0.24.80 起），`/.mm` 与版本/元数据口按 mid 判权（V0.24.81 统一拒绝码）；但 `/ipfs/<cid>`、bitswap 仍是 CID 即钥匙。
- **`#729`／`#731` 的旧行为不再出现**：按 id 打开、跨 mid 引用登记都不再要求归属关系。若你的代码为兼容 V0.24.80 加了「按来源 mid 读权」的预检，可以在新版本上移除。

## 6. 怎么验证

建议按下面的顺序，先确认版本，再看行为：

```bash
# 1) 版本（V0.24.81 之前是 "V0.24.80"）
curl -s 'http://<node>:<端口>/getvar?name=ver'          # 期望 "V0.24.81"

# 2) 私有 mid 的 HTTP 读面，无会话：旧版 500，新版 403
curl -s -o /dev/null -w '%{http_code}\n' 'http://<node>:<端口>/mm/<私有mid>/'

# 3) 公开/分享面仍放行（不应被新闸误伤）
curl -s -o /dev/null -w '%{http_code}\n' 'http://<node>:<端口>/mm/<公开mid>/'
```

- **guest 会话**（`sid=""`）调 `FilesLs("/.mm/<私有mid>")`：旧版 `5006`，新版 **`1101:Permission denied`**；`getvar?name=mmversions`、`MiMeiShow`、`GetMiMeiStat`、`MMOpenUrl` 同。
- **`MMAddRef`**：B 对 B 的 catalog 有 `Write` 时，`MMAddRef(B_catalog, <A 的 cid>)`：旧版 `1101`，新版**成功**。
- **`MFOpenMacFile`**：非空 mid 按 id 打开不再要求该 mid 引用过这个 fileid；空 mid 仍 `1101`。
- **伪造 sid**：仍 fail-closed，返回 `1101`，节点日志同时落 `[DIAG] nodeop-deny … reason=not-authenticated`。

## 7. 版本与证据

- **V0.24.81**（2026-12-04 发布）中，与本文相关的行为改动只有三处：`frame 811c4ad` ＋ `mimei ca380cb`／`5edcdb4` ＋ `pnet 4b72ea4`（外加版本号提升）；同版另有一处微信应用页面的前端资源改动，与本答复无关。
- 本地：三模块 `go test ./...`、`go vet ./...` 全绿；CI 1216（三模块批量）✅。
- 发布：2026-12-04 21:42 起滚动更新五个节点，到版以 `/getvar?name=ver` 为准；到版后无需任何客户端改动，旧版节点仍按 §0 左列行为。
- 内部证据：`planning-artifacts/read-gate-2026-12/Q3-Q5-EVIDENCE.md`（代码行号、测试名、发布后探针读数）；需要原始读数可以直接要。
