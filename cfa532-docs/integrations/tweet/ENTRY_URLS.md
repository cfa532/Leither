# Tweet entry URLs

How the Android and iOS Tweet apps find a Leither node when they start, and how
the entry URLs behind that are defined, bound, saved and published. The goal is
an app that can always start: no single server, domain, DNS provider or network
path should be able to stop it.

The apps are built to cope with failures as long as the network data is
correct. **Keep entry problems on the servers and fix them there.** Do not change
the apps' entry code (`BASE_URL`, saved-list order, sequential tries) to
compensate; the owner decided this on December 13, 2026.

Facts below about client code were read from the sources on December 13, 2026
(Android `Tweet`, iOS `Tweet-iOS`). Providers, file contents and entry hosts were
last checked on December 20, 2026.

## 1. How an app finds its entry

```text
cold start
  -> saved entry-URL list (empty on a fresh install) + compiled BASE_URL
  -> GET http://<entry URL>/            (one URL at a time)
  -> entry page: window.setParam({ addrs: [[...]], mid: "<appId>", ... })
       addrs = address groups of the nodes that provide the app
       mid   = the app the domain is bound to
  -> race the node addresses; the first reachable one becomes the entry node
  -> app runs
  -> ~5-6 s later, in the background:
       find a provider of the ENTRY_URLS file
       GET http://<provider>/mm/<ENTRY_URLS mid>
       one URL per line -> replaces the saved list
```

Once any entry page loads, the app knows every node that provides the app and
races them, so after that point a single dead node does not matter. **The weak
step is loading the first entry page.** Everything in this document protects
that step.

The web app (TweetWeb) has no entry list: it runs inside the Leither page it was
opened from. Its browser fallback domain is a separate mechanism, documented in
`TweetWeb/docs/BROWSER_FALLBACK_DOMAIN_MIGRATION.md`.

## 2. The pieces

| Piece | Where it is defined | What it does |
|---|---|---|
| `BASE_URL` | Compiled into each app build | The only entry on a fresh install, and the last-resort entry for every installed app |
| Entry URL | A hostname: DNS → nginx → Leither, bound with `setdomain` | Serves the entry page of one app |
| Binding | `Leither mimei setdomain --mid <appId> <host>` on the node that serves the host | Makes that host open that app's entry page |
| App providers | `Leither mimei provide --mid <appId>` on each node | Puts a node in the entry page's `addrs` and lets it serve the app |
| `ENTRY_URLS` file | A File-type MiMei, one URL per line | The list every installed app saves and tries before `BASE_URL` |

### Compiled constants

| | Android release | Android debug | iOS release | iOS debug |
|---|---|---|---|---|
| `BASE_URL` | `tweet.fireshare.us` | `twbe.fireshare.us` | `http://t1.fireshare.us` | `http://twbe.fireshare.us` |
| App ID | `heWgeGkeBX2gaENbIBS_Iy1mdTS` | `d4lRyhABgqOnqY4bURSm_T-4FZ4` | `heWgeGkeBX2gaENbIBS_Iy1mdTS` | `d4lRyhABgqOnqY4bURSm_T-4FZ4` |
| `ENTRY_URLS` file | `dSXMdZNrpMw0xJQEbxPZn5nnLBK` | `VQ3xCeguhlAF1jY7zfn-HM_Vrad` | `dSXMdZNrpMw0xJQEbxPZn5nnLBK` | `VQ3xCeguhlAF1jY7zfn-HM_Vrad` |

Sources: Android `app/build.gradle.kts` (`buildConfigField`), iOS
`Sources/App/AppConfig.swift` (`baseUrl`, `appId`, `entryMimeiId`).

## 3. Client behavior the servers must respect

| Behavior | Android | iOS |
|---|---|---|
| Saved list | `custom_urls` preference, comma-joined | `custom_urls` in UserDefaults, comma-joined |
| Order tried | Saved list in file order, then `BASE_URL` | A `Set`: **random order**, `BASE_URL` included |
| Tries | One URL at a time | One URL at a time |
| Time lost to a dead URL | Up to about 25 s (10 s connect + 15 s read) | Up to about 60 s (URLSession default) |
| A URL that answers fast without `setParam` | Skipped quickly | Skipped quickly |
| App ID taken from the entry page `mid` | Release builds | Both builds |
| When the file is read | Every start, about 6 s after launch, once a node is reachable | Every start, 5 s after the user is ready, once a node is reachable |
| Effect of reading the file | **Replaces** the saved list | **Replaces** the saved list |
| `http://` missing in the file | Added when saved | Added when tried |

Code: Android `PreferenceHelper.getAppUrls`/`setAppUrls`,
`HproseInstance.resolveEntryIPInternal`, `TweetActivity` `loadEntryUrls`;
iOS `PreferenceHelper`, `HproseInstance.findEntryIP`/`fetchHTML`,
`AppDelegate.fetchAndSetAppUrls`.

## 4. Rules for a fail-proof entry

1. **Never retire a compiled `BASE_URL` host.** `tweet.fireshare.us`,
   `t1.fireshare.us` and `twbe.fireshare.us` are the only entry for a fresh
   install and the fallback for every installed app, for as long as those builds
   exist. Keep their DNS, routes and bindings working.
2. **Only publish URLs that already work.** Bind and test a host before adding
   it. A dead URL costs up to 25 s on Android and 60 s on iOS on every start
   where it is reached, and iOS may reach it first.
3. **Spread the list across independent paths.** At least one URL per entry
   server, and different DNS providers: today Alibaba DNS (`lepan.work`) and
   Cloudflare (`dtweet.com`, `fireshare.us`, `fireshare.uk`). A server or a DNS
   provider failing then leaves other URLs working.
4. **Publish a complete list every time.** Reading the file replaces the saved
   list, so what you publish is all an installed app keeps (plus its
   `BASE_URL`). Never publish an empty or one-URL list. An app can only fetch a
   corrected list after it gets in through some URL, which is why rule 1 matters.
5. **Retire a URL in two steps.** Remove it from the file first. Keep its DNS,
   route and binding working for months afterward: apps that have not started
   since still hold the old list, and nothing reports when they are gone.
6. **Keep release and debug apart.** Bind each host to exactly one app, and list
   it only in that app's file. A release host bound to the debug app (or the
   reverse) switches iOS, and Android release, to the wrong app.
7. **Make every entry server a provider of the app it binds.** Otherwise the
   entry page's `addrs` does not list it, and it cannot serve the app's files.
8. **Keep several current providers of each `ENTRY_URLS` file.** Apps fetch the
   file from whichever provider they find. After each publish, check that every
   provider serves the new version (section 6).
9. **Order the file by reliability.** Android tries it in file order; iOS does
   not, so order only helps Android.
10. **Entry hosts are plain HTTP.** No redirect to HTTPS and no HSTS on the
    domain. A Cloudflare-proxied record works (`fireshare.us` is proxied), but
    for mainland China use a DNS-only record pointing straight at a mainland
    server.

## 5. Current setup (December 20, 2026)

### Entry servers

| Server | Public address | Leither | Hosts bound |
|---|---|---|---|
| Shanghai (`a1-shanghai`, Alibaba Cloud) | `47.103.106.167` | `lifedrive-leither.service`, root `/home/admin/.local/share/leither`, port 4803, run as `admin` | `tweet.lepan.work` → release, `twbe.lepan.work` → debug |
| AV1 | `47.245.61.67` | `leither.service`, root `/root/demo`, port 4801 | `tweet.dtweet.com` → release, `twbe.dtweet.com` → debug; plus the browser fallback hosts |
| minipc | `125.229.161.122` | `leither-tweet.service`, root `/mnt/tweet/tweet`, port 8088 | The `fireshare.us` / `fireshare.uk` hosts, via Cloudflare |

- **Shanghai:** Tweet shares the LifeDrive Leither node. The server has 1.6 GB of
  RAM and that node uses about 800 MB, so do not start a second Leither there.
  An older `leither.service` (`/home/admin/demo`) is disabled. nginx site
  `/etc/nginx/sites-available/tweet-entry` (enabled by symlink) proxies the two
  hosts to port 4803. `lepan.work` DNS is at Alibaba (HiChina).
- **AV1:** the nginx block for the two `dtweet.com` hosts is in
  `/etc/nginx/sites-enabled/leither-fireshare`. Their DNS is two DNS-only `A`
  records in Cloudflare's `dtweet.com` zone. The `dtweet.com` root and `www`
  stay on the Cloudflare Worker that serves app links; they are not entry hosts.
- **minipc:** reached through Cloudflare-proxied `fireshare.us` records.

gen8 (`leither-demo`, root `/mnt/6T2/demo`, port 8002) and tahoe (root
`/usr/local/darwin`, port 8081) provide the apps but have no entry host bound.

### Providers

| MiMei | Providers |
|---|---|
| Release app `heWgeGkeBX2gaENbIBS_Iy1mdTS` | minipc, gen8, tahoe, AV1, Shanghai |
| Debug app `d4lRyhABgqOnqY4bURSm_T-4FZ4` | minipc, gen8, tahoe, AV1, Shanghai |
| Release `ENTRY_URLS` `dSXMdZNrpMw0xJQEbxPZn5nnLBK` | minipc, gen8, tahoe, AV1, Shanghai |
| Debug `ENTRY_URLS` `VQ3xCeguhlAF1jY7zfn-HM_Vrad` | minipc, gen8, AV1, Shanghai (tahoe holds the current copy but is not listed) |

### File contents

Release `dSXMdZNrpMw0xJQEbxPZn5nnLBK`, version 8:

```text
http://tweet.lepan.work
http://tweet.dtweet.com
http://t1.fireshare.us
http://tweet.fireshare.uk
```

Debug `VQ3xCeguhlAF1jY7zfn-HM_Vrad`, version 6:

```text
twbe.lepan.work
twbe.dtweet.com
twbe.fireshare.us
```

On December 20, 2026 all five servers served these contents, and every host above,
plus `tweet.fireshare.us`, returned the right app's entry page within 4 s.

## 6. Procedures

### Add an entry server or host

1. **DNS:** point the host at the server. Wait until it resolves.
2. **nginx:** add an HTTP server block for the host that proxies to the local
   Leither port and keeps the `Host` header. Back up the active file first, run
   `nginx -t`, then `systemctl reload nginx`. Do not replace an existing
   catch-all or other site's block.
3. **Leither:** check the service is enabled at boot and that its port answers
   from outside (open it in the cloud security group if not).
4. **Providers:** on that node, for the app it will serve and for that app's
   `ENTRY_URLS` file:

   ```bash
   ./Leither mimei sync --mid <mid>
   ./Leither mimei provide --mid <mid>
   ./Leither mimei isprovider --mid <mid>
   ```

5. **Bind:** from the node's Leither root:

   ```bash
   ./Leither mimei setdomain --mid <appId> <host>
   ```

   The host must already reach this node through DNS and nginx: otherwise
   `setdomain` fails with `cannot get hostid. <host> is not a nomarl leither node!`.
   On December 13 one binding failed this way and succeeded on a retry.
6. **Test:** `curl http://<host>/` must return 200 with
   `mid:"<appId>"` in `window.setParam`.
7. **Publish** the new list (below), with the new host in the right place.

### Edit and publish an `ENTRY_URLS` file

Edit on minipc, from `/mnt/tweet/tweet`. Write the complete list to a file,
then:

| File | Identity |
|---|---|
| Release `dSXMdZNrpMw0xJQEbxPZn5nnLBK` | `-k gen8.key` |
| Debug `VQ3xCeguhlAF1jY7zfn-HM_Vrad` | minipc's own identity (no `-k`); `gen8.key` is refused with `1101:Permission denied` |

```bash
./Leither [-k gen8.key] mimei setdata --mid <mid> <list file>
./Leither [-k gen8.key] mimei backup  --mid <mid>
./Leither [-k gen8.key] mimei publish --mid <mid>
```

Do not paste the publisher's full output into logs or documents.

Then make sure every provider serves the new version:

```bash
curl http://<provider address>/mm/<mid>
```

On December 13, other providers still served the old version several minutes
after a publish. Running `./Leither mimei sync --mid <mid>` on AV1 and
Shanghai brought them up to date at once.

If a sync starts and never finishes, name a provider that already serves the new
version. `findprovs` lists the peer IDs:

```bash
./Leither mimei findprovs --mid <mid>
./Leither mimei sync --mid <mid> -s <peer id>
```

Do not use `--force`: it skips verification.

### Retire a host

1. Publish the file without it.
2. Check every provider serves the new file.
3. Leave its DNS, nginx route and binding in place for months (rule 5). Never
   retire a compiled `BASE_URL` host (rule 1).

### Check the whole setup

```bash
for h in tweet.lepan.work tweet.dtweet.com t1.fireshare.us tweet.fireshare.uk \
         tweet.fireshare.us twbe.lepan.work twbe.dtweet.com twbe.fireshare.us; do
  curl -s -o /tmp/e.html -w "$h %{http_code} %{time_total}s " --max-time 15 "http://$h/"
  grep -o 'mid:"[^"]*"' /tmp/e.html | head -1
done
```

Each line should show 200, a time under a few seconds, and the app ID that
host is bound to. Then compare each `ENTRY_URLS` file across its providers.

## 7. Open issues (December 20, 2026)

None known for the entry hosts or the `ENTRY_URLS` files. Both issues recorded on
December 13 are resolved:

- **gen8 served stale `ENTRY_URLS` files.** On December 13 `mimei sync` on gen8
  started and never finished. By December 20 the release file was current there.
  The debug file was still at version 2 on gen8 and tahoe, until a sync that named
  AV1 as the source finished in 2 s and 12 s. Why the December 13 sync hung was
  not found, and a sync without a named source was not retried.
- **The release entry pages did not list Shanghai.** They now do.

## 8. Change record

**December 20, 2026**

- Synchronized the debug `ENTRY_URLS` file (version 6) to gen8 and tahoe from AV1.
  Nothing was republished.

**December 13, 2026**

- Shanghai: made the existing LifeDrive Leither node a provider of both apps and
  both `ENTRY_URLS` files; added the `tweet-entry` nginx site; bound
  `tweet.lepan.work` and `twbe.lepan.work`.
- AV1: made it a provider of the debug app and both `ENTRY_URLS` files (it
  already provided the release app); added the `dtweet.com` entry block to
  nginx (backup
  `/etc/nginx/backups/leither-fireshare.pre-dtweet-entry-20261213-220952`);
  added DNS-only `A` records `tweet` and `twbe` in Cloudflare's `dtweet.com`
  zone; bound `tweet.dtweet.com` and `twbe.dtweet.com`.
- `ENTRY_URLS`: published release versions 6-8 and debug versions 4-6. Added
  the Shanghai and AV1 hosts first, and removed `t1.www333.store`,
  `twbe.www333.store` and `twbe.blockvault.store`. The debug file's version 3 on
  minipc had never been published; version 4 replaced it.
- No app code changed.
