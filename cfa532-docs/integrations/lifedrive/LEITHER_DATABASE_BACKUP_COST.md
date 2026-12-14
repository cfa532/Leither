# Leither issue: each Database MiMei backup copies and clears every reference

**Canonical home:** `cfa532/Leither/cfa532-docs/integrations/lifedrive/`
**Date:** 2026-12-14
**To:** Leither maintainers
**Status:** Sent to the Leither developer on 2026-12-14; answered the same day, see
[the reply record](LEITHER_DATABASE_BACKUP_COST_ANSWERS_2026-12-14.md).
**Node:** gen8. Leither self-updated and restarted at 2026-12-14 11:28 UTC; the
newest version named in its log is V0.24.86. `mmdb` is on `/mnt/6T2`, a 5.5 TB
hard disk mounted as NTFS through ntfs-3g.

---

A backup of a Database MiMei costs time and disk writes in proportion to every
reference the MiMei holds, not to what changed. On gen8, LifeDrive's household
catalog holds 14,990 references. Six new references produce one backup that
copies all 14,990 into the new version and then removes all 14,991 from the
previous one, one at a time, with a debug line for each. During a bulk upload
this repeats every few minutes, and the disk saturates.

## 1. What LifeDrive does

- Each user's catalog is one Database MiMei (here
  `Gvxqkxle0v15dSf38wKrgX-SnxG`). It references each file's CID once with
  `MMAddRef`, so Leither keeps the pin count.
- After writes it calls `MMBackup(sid, mid, "LifeDrive catalog")` with no
  options. It never does this on a timer. The backup runs 2 s after writes stop,
  or at most 30 s after the first unbacked-up write, and never sooner than twice
  the previous backup's duration. Other nodes see changes only after a backup,
  so we cannot delay it much more.
- During today's link upload (11:39–11:59 UTC) each photo added one reference.
  That produced five backups, at 11:39, 11:44, 11:46, 11:50 and 11:59, for
  about 30 photos. The log has 19 backups of this catalog between 07:42 and
  13:04 UTC.

## 2. One backup, from gen8's log

The backup of 12:59:38 UTC, which created version 206125. Six `MMAddRef` calls
had been made since the previous backup at 12:56:37.

| UTC | Log | Meaning |
|---|---|---|
| 12:59:38 | `Backup uid=… mid=Gvxqkxle… memo=LifeDrive catalog` | Backup starts |
| 13:01:55 | `BackupMACDIAG begin=206102 verseq=206125 lastBkSeq=206101 … nodeMacDist=map[205696:19119 …] dataRows[inRange=14 orphan=20041]` | 14 data rows in range, 20,041 orphans |
| 13:02:24 | `ProcessBackupTable end` | The table pass took 2 min 46 s for 24 sequence numbers |
| 13:02:24 | `GetRefWithoutLock2 … ver=cur len(sps)=14990`, `cloneCurRef2Ver … Zrange len=14990` | All 14,990 references copied into version 206125 |
| 13:02:28 | `DelVers … delVers=[206101]` | Previous version deleted |
| 13:02:28 | `sonid=Qm… incRef Srem ok midver=Gvxqkxle…206101`, **14,991 lines** | Each reference removed one by one, with one debug line each |

There are 15,748 log lines between 12:59:38 and 13:04, nearly all of them the
per-reference `Srem` lines. Today's log has 257,084 such lines for this catalog
alone.

## 3. Effect on the node

A separate analysis of gen8 today reported the following. We have not
reproduced these figures.

- About 45,000 small transactions per backup: one add per copied reference, and
  one remove plus one count per deleted reference. It attributes these to
  `mimei/Ref.go:395-402` (copy) and `Ref.go:326/336` (`SRem` and `SCard` in
  `clearRef`), with `bRmLastVer=true`.
- The reference keys are spread across the whole key space. Over 3.6 hours the
  memtable took 197 MiB and LevelDB rewrote 5,027 MiB of SST files, about 25×
  write amplification.
- On the hard disk this means 4 KiB random I/O at 7–18 ms each. 50–120 IOPS keep
  it 95–98% busy.

Our own measurement on 2026-11-27 matches: `/mnt/6T2` was 99% busy with about 75
random writes per second from Leither. What LifeDrive users see: between 11:45
and 11:53 UTC today, five uploads through a link failed to save, and
`file_get_info` took 10–24 s. A separate full-disk scan had ended at 11:38, so
those minutes are not a clean measurement.

## 4. Questions

1. **Can a new version share the reference set instead of copying it?** For
   example, record only the references added and removed since the previous
   version. Then a backup that adds six references would cost six writes, not
   14,990.
2. **Can a deleted version's references go in one operation?** Today each is
   removed with its own `Srem`, `SCard` and debug line. Even if per-reference
   removal has to stay, could the line drop below debug level? At this volume the
   log is part of the disk load.
3. **What does `ProcessBackupTable` do for 2 min 46 s when 14 rows are in
   range?** What are the 20,041 orphan data rows, and the 19,119 node MACs at
   sequence 205696? Are they growing, and can they be cleaned up?
4. **Is there a supported way to avoid the copy and clear today?** We call
   `MMBackup` with no options. An earlier probe of ours found that `delref=false`,
   `delref=true` and an invalid option all behaved the same as far as `MMGetRef`
   could show. See section "Undocumented Variadic Options" in
   [the reference](../../reference/LEITHER_AND_MIMEI.md). What do `delref` and
   `bRmLastVer` actually control?
5. **Until this changes, how often should a Database MiMei with about 15,000
   references (and growing) be backed up?** We now back up within 30 s of a
   change. A longer delay would cut the load, but other nodes would see changes
   later.

LifeDrive has not changed its backup behaviour pending your answer.
