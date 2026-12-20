# Leither Read-Access Questions — Reply from the maintainers (2026-12-03)

**Provenance:** Received 2026-12-03 as `REPLY-DRAFT-2026-12-03.md` and preserved
below unchanged. Its own header marks it draft v2, "to be checked by the author
before sending", so its wording may still change. It reports Leither V0.24.80,
released to qxz, tx, minipc and homepi; gen8 was not yet upgraded. Its post-release
readings (section 5 of the reply) were taken by the maintainers on 2026-12-03 and
have not been reproduced by us. Code citations refer to their private repository.

**Companion questions:** [Leither read-access questions](LEITHER_READ_ACCESS_QUESTIONS.md)
(2026-12-02). The reply was written without that memo: it numbers Q1–Q6 from the
maintainers' own task card `#728`. Its Q1, Q2, Q3, Q5 and Q6 match ours. It says it
does not cover Q4, although its scope item 2 answers the metadata half of our Q4.

**Follow-up:** [Leither read-access questions II](LEITHER_READ_ACCESS_QUESTIONS_2.md),
which also records our own anonymous probes on gen8 after it reached V0.24.80. They
confirm the `mm://` forms, database reads and `MMGetRef` are refused.

## What the reply settles, against our questions

| Our question | Reply | Status |
|---|---|---|
| 1(a) read gate version | V0.24.80 | Answered |
| 1(b) scope | `FilesLs`/`MFLs`/`FilesStat` judge subject × mid × Read on `/.mm`, `/.mm/<mid>` and every `mm://<mid>:<ver>` form; `/.mm` itself is judged as a directory object (system-only when there is none). `IpfsPinLs`/`RepoLs` are system-session only | Answered; the maintainers measured `/.mm/<mid>` on a private MiMei and the `/.mm` root, not the `mm://` forms of a private MiMei |
| 1(c) empty-session share `FilesStat` | Still succeeds; measured | Answered |
| 2 anonymous `/ipfs/<cid>` | By design: a CID is the key; a leaked CID is not revoked. They closed the listing routes instead | Declined; loopback-only and per-node switch not addressed |
| 3 bitswap and DHT | Bitswap serves any connected peer by CID, no peer filter; the DHT provide strategy is `all` | Confirmed open; no change this round (decision card `#730`) |
| 4 database reads and metadata | Metadata: `mmversions`, `mmvernamed`, `mimeiversions`, `mmrights`, `MiMeiShow`, `GetMiMeiStat`, `MMOpenUrl("files://…")` now checked, `5006` on denial | Half answered; database reads by a non-owner and `MMGetRef` not answered |
| 5 remote sync of a private MiMei | The file and metadata routes could be bypassed before V0.24.80 (`mmrights` check commented out, `mimeiversions` ignoring the sid, `MFOpenMacFile` not binding mid to file id); fixed. Database record sync always checked the requesting node | Answered for metadata; blocks remain reachable through question 3 |
| 6 retained versions | Retained versions share the MiMei's rights; a change takes effect immediately on the node that made it; 30 minutes is other nodes' cache TTL | Answered; corrects our assumption about the local delay |

Also new in V0.24.80: `MFOpenMacFile` requires the given mid to reference the file
(`#729`), and `MMAddRef` refuses to register "a file that already belongs to another
mid" unless the caller can read that mid (`#731`).

---

# 关于「MiMei 读权限」问题的答复（草案 v2，含发布后实测，待作者核对后发送）

> **状态**：v2（2026-12-03 19:5x）。v1 的「发布前只给范围与计划」阶段已结束——本版含**发布后实测读数**。
> **发送前**：请作者核对措辞与收件人（原文问题清单不在本仓，Q1–Q6 按 `#728` 卡面归纳）。
> **依据**：卡 `#724`–`#731`；证据 `planning-artifacts/read-gate-2026-12/Q3-Q5-EVIDENCE.md`；本版新增实测见 §五。

---

## 一、范围：哪些入口现在按「读权限」管

1. **`/.mm` 与 `mm://` 的读面**（`#725`）：`FilesLs`／`MFLs`／`FilesStat` 统一按「主体（登录用户或 guest）× 该 mid × 读权」判；`/.mm` 根按普通目录对象判（有对象且授读则可列，无对象则系统专属）；`mm://<mid>:last`／`:cur`／编号版本折到同一 mid，不给 `:last` 单独开口子。**Guest 可读的分享（share）保持可读**，包括「空会话 stat 分享版本」仍成功。
2. **版本与元数据口**（`#726`）：`getvar` 的 `mmversions`／`mmvernamed`／`mimeiversions`／`mmrights`、`MiMeiShow`、`MMOpenUrl("files://…")`、`GetMiMeiStat` 一并纳入同一判据。此前 `mmrights` 的判权代码是被注释掉的（`frame/GetVar.go:320-338`），本版已恢复。
3. **全量 CID 枚举口**（`#724`）：`IpfsPinLs`／`RepoLs` 改为仅系统会话可用——它们是比 `/.mm` 更直接的「一次列出全部 CID」的入口。
4. **mac 文件打开口**（`#729`）：`MFOpenMacFile` 要求「调用方给的 mid 必须是该文件的引用者」，不再允许「拿自己的一个 mid + 别人的文件 id」打开。
5. **附加引用口**（`#731`）：`MMAddRef` 不再允许把「已属于别人 mid 的文件」登记到自己的 mid 下（除非调用方对来源 mid 有读权）。
6. **DB 记录同步面**（早已如此）：按请求方节点身份判读权（`frame/mdb.go:61-77`）。

> 1–5 已随 **V0.24.80** 发布到 qxz／tx／minipc／homepi 四节点（gen8 因地址漂移暂未到版）；每条的可复跑读数见 §五。

## 二、六个问题的直接回答

- **Q1（哪些路径会按权限判、范围多大）**：见上「范围」1–3。范围＝`/.mm` 根、`/.mm/<mid>`、`mm://<mid>:<版本>` 的所有版本；`/ipfs/<cid>` **不是**权限口（见 Q2）。Guest 读的分享保持可读。
- **Q2（`/ipfs` 是不是设计上的旁路）**：是设计——CID 本身即钥匙，知道 CID 就能取；已泄露的 CID 不收回。正因如此，我们把**能列出 CID 的入口全部收紧**（`pin ls`／`repo ls`／版本与元数据口），让「拿到 CID」不再匿名可得。
- **Q6（版本与权限的关系、撤销生效时间）**：保留的历史版本与当前版本共用同一个 mid 的权限；本节点上权限变更**即时生效**；其它节点的 30 分钟是它们的缓存 TTL，不是授权有效期。
- **Q3（节点是否对任何持有块的 peer 都应答）**：**是**。bitswap 服务端对任何连上的 peer 都按 CID 回块（无 peer 级过滤），且 DHT 的 provide 实际策略是 `all`（会把库里的 CID 一并公告）。→ 见第三节，**这一条本轮不承诺改变**。
- **Q5（另一节点能否同步它没有读权的私有 MiMei）**：元数据/文件面**此前可以**（`mmrights` 判权被注释、`mimeiversions` 未用 sid、`MFOpenMacFile` 的 mid 与 file id 不绑定）——本版已收口并有实测（§五）；DB 记录同步面本来就有真判权。→ 见第三节。
- **Q4**：本仓没有原始问题清单，草案未覆盖 Q4，请作者补充或告知原问题。

## 三、实话：已核实的两处缺口与处理

1. **文件/元数据面**：`mmrights` 判权被注释、`mimeiversions` 未用 sid、`MFOpenMacFile` 的 mid 与文件 id 不绑定——均可被「自己的 mid + 别人的 id」绕过。
   - **已修并上线（V0.24.80）**：`#729`（文件打开口绑定归属）、`#731`（附加引用口校验归属）、`#726`（元数据口判权；`mmrights` 恢复判权，拒绝码为 `5006`）。
2. **块提供面**：bitswap 无 peer 过滤、provide=`all`，私有 MiMei 的块会被公告并可被任何 peer 按 CID 取走。
   - **现状不承诺「私有块只在本节点、不服务无权 peer」**；是否改为 per-peer 过滤或数据面加密，属网络层取舍（裁决卡 `#730`，默认：本轮不改，按「CID 即钥匙」如实说明）。

## 四、时间与承诺

- 上面 1–6 已随 **V0.24.80** 上线（四节点实测，见 §五）；gen8 到版后不改变结论。
- **不承诺**的部分只有块提供面（第三节第 2 条），如需改变会单独给方案与成本。
- 逐条证据（代码行号、测试名、原始读数）可随时提供；本仓证据文件 `planning-artifacts/read-gate-2026-12/Q3-Q5-EVIDENCE.md`。

## 五、发布后实测（2026-12-03 19:3x–19:4x，V0.24.80）

方法：用**无会话**客户端（`sid=""`＝guest，等价于匿名访客）对节点直调；另用 `curl` 打 HTTP `getvar` 与分享页。

**私有 mid（`NMjdalKCMHss5f_Bqscp_jnnqKm`，homepi）——全部拒绝：**

| 入口 | 读数 |
|---|---|
| `FilesLs("/.mm/<mid>")` | `5006 Insufficient permissions` |
| `getvar name=mmversions` | `5006` |
| `MiMeiShow` | `5006` |
| `GetMiMeiStat` | `5006` |
| `MMOpenUrl("files://.mm/<mid>/")` | `5006` |

**根与目录面（qxz）：** `FilesLs("/.mm")`、`MFLs("/.mm")`、`FilesStat("/.mm")` 均 `5006`。

**公开/分享面——保持放行：** `FilesLs("/.mm/<公开 mid>")` 正常返回；`FilesStat("mm://<公开 mid>:last/")` 成功；分享页 `http://vzhan.cn/mm/1UDqGiBl…/`、`…/Ngi8Ogig…/` 均 HTTP 200（40,135／36,031 B）。

**伪造身份：** `getvar?name=mmversions&sid=<伪造>` ⇒ `5006`，节点日志同时落 `[DIAG] nodeop-deny … reason=not-authenticated`（fail-closed）。

**测试：** `cd frame && go test -run 'TestWebApiClassification|TestFiles|TestMidFromFilesMMPath' -count=1 .` ⇒ `ok frame 0.124s`。
