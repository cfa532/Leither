# Leither issue: Database MiMei backup cost — Reply from the developer (2026-12-14)

**Provenance:** Received 2026-12-14, the same day as
[the report](LEITHER_DATABASE_BACKUP_COST.md), and preserved below unchanged. It
answers the report's five questions against gen8 on V0.24.86. It cites the
developer's own analysis document ("判读件 §8"), which we have not seen, and source
lines in the maintainers' private repository.

**Nothing was promised.** The developer proposes three changes and is waiting for
our confirmation. A shared or delta reference set (Q1) and an O(1) version delete
(Q2) are medium- to long-term design items.

## What the reply settles

| Question | Reply | Consequence for LifeDrive |
|---|---|---|
| Q1, share the reference set | Not today. Each version's references are an independent snapshot (`cloneCurRef2VerEx`, `Ref.go:366-415`: one batched `Zadd` plus one `SAdd` per reference into the reverse index), and that full list is the wire format other nodes sync (`GetRefs`, `MMGetRef`). A delta would change reads, sync, GC and pin counting | Each backup copies all of the catalog's references for the foreseeable future |
| Q2, delete in one operation | Not today. `clearRef` does `SRem` + `SCard` per reference (`Ref.go:250-356`). Possible now: one batched transaction, skip the extra `SCard`, drop the per-reference debug line at `Ref.go:332`; setting `LogConfig.level` 1→2 removes the lines immediately. True O(1) needs the reverse index partitioned by version | Deleting the old version stays proportional to the reference count, but can get cheaper |
| Q3, the slow phase | Not `ProcessBackupTable` (under 1 s). The time goes to building the change table, the per-backup `BackupMACDIAG` scan and the `check=true` digest verification. The 20,041 orphan rows are normal (current rows outside the change range plus history), cleared by `mimeiGC` when versions are deleted. The 19,119 node MACs keyed by 205696 are the MAC tree base rebuilt at 11:37 | Nothing for us to clean up |
| Q4, options (`Backup.go:386-425`) | `rmlastver`, default true: deletes the previous `last` version, which is where the delete storm comes from; `false` skips it but versions pile up. `delref`, default false: `true` clears the **current** version's reference set; do not use it. `check`, default true: runs the full digest verification (29 s at 12:59); keep it. Unknown option names are ignored silently | We pass no options to the catalog backup, which is right. Our `delref=false` elsewhere is the default and harmless. Never pass `delref=true` |
| Q5, cadence | A backup costs about the same however small the change, and holds the MiMei's write lock (`WithDataOpWLock`) throughout. Until the code improves: one backup after a bulk upload finishes, or raise the 30 s limit to 2–5 minutes | Writes to the catalog wait during every backup. `catalog_publish.go` assumes they continue |
| New fact | gen8 self-updated to V0.24.86 at 11:28 UTC. At 11:36:22 a `BackupMDB checkfail` was followed by an automatic two-stage repair (`delAllBackupDB deleted=35144->0`); none since. Not yet attributed | See our check below |

The developer's proposed next steps, awaiting our confirmation:

1. gen8 `LogConfig.level` 1→2, removing about 93% of log I/O.
2. Remove the per-reference debug line at `Ref.go:332` and batch `clearRef` into one
   transaction.
3. Make the full `BackupMACDIAG` scan switchable instead of running it on every
   backup.

Later the same day the developer said, by way of the owner, that Leither runs too
much maintenance work and that they will cut it back as far as possible.

## Our check against gen8's log (2026-12-14)

We listed the phase markers of every catalog backup since 10:44 UTC
(`Backup uid=…`, `BackupData2LogTable`, `BackupMACDIAG`, `ProcessBackupTable end`,
`DelVers`).

**The developer's breakdown of the 12:59 backup matches the log, but that backup was
not typical.** Backup lengths, start to `DelVers`:

| Backup (UTC) | Length | Notes |
|---|---|---|
| 10:44:40, 11:04:54 | 15 min, 14 min | An unrelated full-disk scan saturated `/mnt/6T2` until 11:38 |
| 11:25:33 | Never finished | Cut off by the self-update restart at 11:28:40 |
| 11:29:18 | About 10 min | Ended in the checkfail at 11:36:22 and the repair; `DelVers` at 11:39:05 |
| 11:39:26 | 78 s | First backup after the repair |
| 11:44:16, 11:46:54, 11:59:04 | 36 s, 46 s, 30 s | |
| 11:50:04 | 3 min 24 s | 2 min 39 s between the incremental pass and the full pass |
| 12:45:11, 12:56:37, 13:08:35 | 31 s, 44 s, 32 s | |
| 12:59:38 | 2 min 50 s | The backup the developer analysed |

- The incremental change-table pass (`BackupData2LogTable <prev> <new>`) took
  0–3 s in every other backup, including 205913→206021 (108 sequence numbers) in
  1 s. Its 98 s at 12:59 coincided with other slow disk work (`file_get_info` took
  11–13 s at 12:59:05–24), so it was contention, not an inherent full-table cost.
- In a normal backup on gen8, the `check=true` verification takes about 25–30 s:
  a gap of about 10 s, then `BackupData2LogTable 0 <new>` (about 5 s), then the
  fill (12–14 s). `DelVers` takes 4–10 s. The `BackupMACDIAG` line is printed within
  a second of the incremental pass.
- **The write lock holds up.** No `MMAddRef` to the catalog appears during any
  backup. Between 11:39 and 11:59 the catalog was locked for about 6.5 minutes out
  of 20 (not about 15). Of the six link uploads that failed `complete_failed`
  between 11:45 and 11:53, four fell inside a backup (11:47:40, 11:50:59, 11:52:03,
  11:53:06), one came 11 s after one ended (11:45:03), and one (11:48:58) was
  outside any backup. The identity service discards the underlying error, so we
  cannot tell whether those saves timed out.
- **The checkfail most likely follows the interrupted backup.** The 11:25:33 backup
  never reached `DelVers`. The next one, at 11:29:18, started from the same
  `lastBkSeq=205643` and failed its check at 11:36:22.
- **`delref=true` conflicts with our earlier probe.** The
  [reference](../../reference/LEITHER_AND_MIMEI.md) records that after `MMAddRef`
  and a backup with `delref=true`, `MMGetRef` still listed the reference. If
  `delref=true` cleared the current version's references, the probe should have
  shown it gone.

---

## The reply (unchanged)

核查已完成：对方模型的读数和我们的取证一致：当前日志中 catalog backup 20 次、DelVers 18 次，Gvxq 的 SRem 272,075 行；当前 14,990 条引用。有三处需要订正或补充，然后逐条回答它的 5 个问题。结论已写进判读件 §8。

三处订正 / 补充
那 2 m 46 s 不是 ProcessBackupTable。按 12:59:38 那次 backup 的逐行日志：
12:59:38–44：PutDataKV 只写了 14 行；
12:59:50–13:01:28（约 98 s）：BackupData2LogTable(206101,206125) 全表扫描 2 万行找这 14 条变更，建立 leaf/update 表；
13:01:44–55（约 11 s）：每备份都跑的 BackupMACDIAG 全量诊断（扫全部 NodeMac、全数据行计 orphan）；
13:01:55：增量 ProcessBackupTable（24 个 seq）< 1 s；
13:01:55–13:02:24（29 s）：check=true 缺省导致的 digestCompute 全量 MAC 校验（清 macdb 临时库、全库 2 万行写入、从 1 重建整棵树）；
13:02:28–38（10 s）：DelVers 的 14,991 行 SRem，之后 compaction 拖尾数分钟。 整个 backup 持该 mid 的写锁约 3 分钟（MMBackup 的 WithDataOpWLock），这正对应 11:45–11:53 那 5 次上传失败。
orphan=20,041 是正常形态：是未在当前变更范围内的当前数据行 + 历史行（判读件明确写的阴性对照），不是垃圾；会随目录/历史增长，由 mimeiGC 在删版本时清。nodeMacDist 的 205696:19119 的键是版本号，不是序号；它是 11:37 UTC 全量重建留下的 MAC 树基座（每次 backup 只新增变更路径上的十几行，12:59 这次 beginPrev(206101)NodeMacs=13）。
新增事实：gen8 在 11:28 UTC 自升级到 V0.24.86；11:36:22 UTC 出现过一次 BackupMDB checkfail（V0.24.86 升级后 8 分钟），随后自动两阶段修复（delAllBackupDB deleted=35144->0），之后无新 checkfail。之前“今日 checkfail=0”只对 10:10 前成立。这次自愈事件是否与升级有关尚未归因，应另跟。
对 5 个问题的答复口径
Q1 新版本能否共享引用集？ 今天不行。版本引用是独立快照（Ref.go:366-415 的 cloneCurRef2VerEx：一次 Zadd 批量写 + 对每条引用一次 SAdd 写反查表），而且这份完整引用列表就是发布/同步给其它节点的线上格式（GetRefs / MMGetRef）。改成 delta 要动读路径、同步协议、GC 与 pin 统计；#795–#797 的版本锚只改版本根存储，不动引用集。属中长期设计项。

Q2 删除能否一次完成？ 今天不行：clearRef 是逐条 SRem+SCard（Ref.go:250-356）。可以做的是：14,990 条 SRem 合成一个事务/批量写（反查表按 sonid 分键，仍需每 sonid 一个键位，但可一次提交），跳过多余的逐条 SCard，并立刻去掉 Ref.go:332 的逐条 DEBUG（配置层面把 LogConfig.level 1→2 也能立刻消掉这 14,991 行/次）。真正的 O(1) 要做到把反查表按版本分区，是重新设计。

Q3 ProcessBackupTable 为什么 2 m 46 s / orphan / NodeMac？ 见上面三处订正：实际 ProcessBackupTable <1 s；耗时在 O(全表) 的变更表构建、每备份的全量诊断、以及 check=true 的全量校验。orphan 是正常的当前数据 + 历史；19,119 NodeMac 是 11:37 重建的树基座；不需要按“垃圾”清，GC 会随删版本处理（其 20% 护栏可能暂缓）。

Q4 今天有无支持的规避方式？（Backup.go:386-425）

rmlastver 缺省 true：控制是否删除上一个 last 版本——删除风暴来自这里。传 rmlastver=false 可跳过删除，但克隆 14,990 条、全表扫描、全量校验仍然做，且旧版本的引用/数据/NodeMac 会累积，只适合做对照实验。
delref 缺省 false：置 true 清的是当前版本（cur）的引用集，不是旧版本，风险高，不要用来降低负载。
check 缺省 true：为 true 才做那 29 s 的 digestCompute 全量校验；check=false 可省掉，但失去 checkfail 早发现——考虑到今天 11:36 刚发生过一次，不建议关。
未知选项名被静默忽略（parser 没报错）——这解释了对方“无效选项与 delref=true/false 结果一样”的探针：默认 rmlastver=true 已经删旧版，而 delref 只动 cur，MMGetRef 看不出差别。
MMBackup 的默认 check=true 下，它确实无法通过现有选项获得“delta 或 O(1) 删除”，只能避开删除（rmlastver=false）或校验（check=false）。
Q5 多久备份一次？ 单次成本≈固定（与变更量无关），且 lock 约 3 分钟。当前“30 s 上限”在批量上传时会连续背靠背备份（20 分钟内 5 次≈锁 15 分钟），这正是上传失败的时间窗。在代码修好前，建议：批量上传收尾后提交一次，或把上限从 30 s 放宽到 2–5 分钟（远程可见性延迟是他们的取舍）。不要开 delref=true。

我方下一步（未动手，待你确认）
可先做的三条：① gen8 LogConfig.level 1→2（立刻去掉 93% 日志 IO）；② Ref.go:332 逐条 Debug 移除 + clearRef 批量事务；③ BackupMACDIAG 全量诊断改为按需开关（每次 backup 都扫 4 万行）。中长期再评估引用集的 delta/版本分区方案。
