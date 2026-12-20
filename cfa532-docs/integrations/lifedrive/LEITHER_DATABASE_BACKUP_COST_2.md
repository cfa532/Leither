# Leither issue: Database MiMei backup cost, follow-up

**Canonical home:** `cfa532/Leither/cfa532-docs/integrations/lifedrive/`
**Date:** 2026-12-14
**To:** Leither developer
**Status:** Draft for the email conversation; not yet sent.
**Replies to:** your reply of 2026-12-14 to
[the report](LEITHER_DATABASE_BACKUP_COST.md), recorded in
[the reply record](LEITHER_DATABASE_BACKUP_COST_ANSWERS_2026-12-14.md) with our check
of gen8's log.

---

Thank you for the quick and thorough reply, and for the plan to cut back Leither's
maintenance work. The `rmlastver`, `delref` and `check` explanations are especially
useful.

**Please go ahead with all three proposed steps:** `LogConfig.level` 1→2 on gen8,
removing the per-reference debug line and batching `clearRef`, and making the
`BackupMACDIAG` scan switchable.

To help you choose what to cut next, here is what a catalog backup on gen8 actually
costs. The 12:59 backup you analysed was the slowest of the afternoon, not a typical
one.

## 1. A normal backup takes 30–46 s, and verification is most of it

Start to `DelVers`, from gen8's log:

| Backup (UTC) | Length |
|---|---|
| 11:44:16, 11:46:54, 11:59:04 | 36 s, 46 s, 30 s |
| 12:45:11, 12:56:37, 13:08:35 | 31 s, 44 s, 32 s |
| 11:39:26 (first after the repair) | 78 s |
| 11:50:04 | 3 min 24 s |
| 12:59:38 | 2 min 50 s |

Where the time goes in a normal one:

| Phase | Time |
|---|---|
| Incremental `BackupData2LogTable <prev> <new>` | 0–3 s (205913→206021, 108 sequence numbers, took 1 s) |
| `BackupMACDIAG` | Printed within 1 s of the incremental pass |
| `check=true` verification: the gap before the full pass, `BackupData2LogTable 0 <new>`, then the fill | About 10 s + 5 s + 12–14 s |
| `DelVers` | 4–10 s |

So the 98 s incremental pass at 12:59 was disk contention: `file_get_info` calls
took 11–13 s at 12:59:05–24. It is not an inherent full-table cost.

After your three steps, the verification will still take 25–30 s of every backup,
under the write lock. You advised keeping `check=true`, and we agree.

- **Q1.** Could the verification check only the paths the backup changed, instead of
  clearing `macdb` and rebuilding the whole tree from 1? Of the recurring work, this
  looks like the largest saving per backup.

## 2. The write lock, measured

No `MMAddRef` to the catalog appears during any backup, which confirms the lock.
Between 11:39 and 11:59 the catalog was locked for about 6.5 minutes out of 20, not
15. Of the six failed link uploads, four fell inside a backup, one came 11 s after
one ended, and one was outside any backup. We are weighing your cadence advice on
our side.

## 3. The checkfail most likely followed an interrupted backup

A catalog backup started at 11:25:33 and never reached `DelVers`: the V0.24.86
self-update restarted Leither at 11:28:40. The next backup, at 11:29:18, started from
the same `lastBkSeq=205643`, and it failed its check at 11:36:22.

- **Q2.** Does a self-update wait for running backups to finish? Is a backup cut off
  by a restart expected to leave state that fails the next check? If so, an update
  that waits for backups would avoid the repair: a 10-minute backup and a rebuild of
  19,163 node MACs on this disk.

## 4. `delref=true` and our earlier probe disagree

Your reply says `delref=true` clears the current version's reference set. Our probe
recorded the opposite: after `MMAddRef`, then `MMBackup(…, "delref=true")`,
`MMGetRef` still listed the reference. That was on a Database
MiMei, on an earlier version.

- **Q3.** Was `delref=true` perhaps not parsed in that form, or does "clear" act
  somewhere `MMGetRef` does not show? Our applications never pass
  `delref=true`. We only want the reference document to be right.
