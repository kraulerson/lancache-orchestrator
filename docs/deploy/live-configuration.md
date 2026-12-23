<!-- Last Updated: 2026-12-22 -->

# Live configuration — both production hosts (operator)

The state of the two production hosts as they actually run today, and **which
failure each setting prevents**. Verified against the live boxes on 2026-09-10.

## Why this document exists

Between 2026-09-08 and 2026-09-10 a run of production fixes was applied *directly
to the machines*. They are correct and they work — but several of them live only
on the hosts, in files that are **not in this repository and not version
controlled anywhere**:

| Not version controlled | Host | Contains |
|---|---|---|
| `/home/karl/lancache-host/docker-compose.yml` (and `agent.env`, `.env`) | NAS | the agent's uid, memory cap, DNS, healthcheck |
| `/home/karl/lancache-host/run-steam-prefill.sh` | NAS | the Steam prefill wrapper + its Kuma heartbeat |
| `karl`'s crontab | NAS | prefill schedule + the push-URL environment line |
| `/etc/systemd/system/docker.service.d/requires-volumes.conf` (and the older `waitAllMounts.conf` beside it) | NAS | make Docker wait for `/volume1` and `/volume2` (§2.6) |
| `/root/orch-lxc.env`, `/root/deploy-orchestrator-lxc.sh`, `/etc/cron.d/orch-breaker-heartbeat` | LXC 1105 | tokens, feature flags, sweep tuning, breaker heartbeat |
| `/opt/uptime-kuma/data/kuma.db` | CT 1057 | every monitor and notification binding |

Rebuild any host from this repo alone and every one of those is lost. **Two have
already been lost once and each caused a production outage** — the agent's
`user: "0:0"` (every game measured ~8% cached) and its `dns:` (Steam prefill
failed silently for 13 days). Both were re-applied by hand and are now persisted
in compose; this document is the record of *why* they are there, so the next
person does not delete them as noise.

Most entries below are annotated in the live files themselves. This is the
cross-host summary; the files remain authoritative.

> `docs/deploy/lxc-cutover-runbook.md` is the **one-time** migration procedure
> that produced this topology. It is history. This document is the living state.

**Topology recap.** Control plane (API, jobs, scheduler, SQLite) on Proxmox LXC
1105 = `10.100.23.105`. Data-plane agent (byte-puller, disk-stat, prefill
drivers) on the UGREEN NAS beside lancache: SSH `karl@192.168.1.30`, but the
agent container itself sits on the `lancache_mv` macvlan at `192.168.1.44:8780`
and lancache at `192.168.1.40`. Monitoring on CT 1057 = `10.100.23.57:3001`.

---

## 1 — LXC 1105 (`10.100.23.105`): control plane

Container `orchestrator`, image `orchestrator:dpa`, `--network host`, DB on the
`orchestrator-data` docker volume. Health is **`/api/v1/health` on port 8765** —
not `/health`, not 8080. It requires the bearer token:

```sh
T=$(grep '^ORCH_TOKEN=' /root/orch-lxc.env | cut -d= -f2-)
curl -s -H "Authorization: Bearer $T" http://localhost:8765/api/v1/health
# {"status":"ok", ..., "scheduler_running":true, "validator_healthy":true, "agent_reachable":true}
```

### 1.1 `/root/orch-lxc.env`

Variable **names** and the non-secret values that matter operationally. Never
print or copy the secret values anywhere — `ORCH_TOKEN` and the five
`ORCH_KUMA_PUSH_*` push URLs are credentials.

| Variable | Value | Note |
|---|---|---|
| `ORCH_TOKEN` | *(secret)* | shared with the NAS agent's `agent.env` — the same token both ways |
| `ORCH_POOL_READERS` | `4` | |
| `ORCH_DB_CACHE_SIZE_KIB` | `8192` | |
| `ORCH_DB_MMAP_SIZE_BYTES` | `134217728` | |
| `ORCH_LANCACHE_HEARTBEAT_URL` | `http://192.168.1.40/lancache-heartbeat` | lancache liveness, straight to the monolithic container |
| `ORCH_API_HOST` | `0.0.0.0` | bound wide; the allowlist below is what actually restricts it |
| `ORCH_ALLOWED_SOURCE_IPS` | `10.100.23.102,10.100.23.57` | Game_shelf + Uptime Kuma. **Fail-closed at boot** — an empty/absent value refuses to start rather than serving everyone (PR #173) |
| `ORCH_AGENT_BASE_URL` | `http://192.168.1.44:8780` | the agent's **macvlan** address, not the NAS host address |
| `ORCH_AGENT_ENABLED` | `true` | |
| `ORCH_SCHEDULED_PREFILL_ENABLED` | `true` | Epic scheduled prefill. Was `false` through the post-#305 convergence period; re-enabled once the recovery sweeps completed |
| `ORCH_SWEEP_BATCH_SIZE` | `2` | see below |
| `ORCH_SWEEP_DEADLINE_MARGIN_SEC` | *(absent — default `1800`)* | see below |
| `ORCH_VALIDATION_SWEEP_CRON` | `0 3,9,15,21 * * wed` | one sweep day a week since 2026-11-08; see below |
| `ORCH_KUMA_PUSH_LIBRARY_SYNC` | *(secret URL)* | job heartbeat → Kuma 179 |
| `ORCH_KUMA_PUSH_SWEEP` | *(secret URL)* | → Kuma 180 |
| `ORCH_KUMA_PUSH_SCHEDULED_PREFILL` | *(secret URL)* | → Kuma 181 |
| `ORCH_KUMA_PUSH_FETCH_MANIFESTS` | *(secret URL)* | → Kuma 182 |
| `ORCH_KUMA_PUSH_MEASUREMENT_BREAKER` | *(secret URL)* | → Kuma 216, and read by the cron heartbeat in §1.2 |
| `ORCH_KUMA_PUSH_DISK` | *(secret URL)* | → Kuma **217**, read by the disk cron in §1.3 |
| `ORCH_KUMA_PUSH_NEW_GAMES` | *(secret URL)* | `job:orch-new-games-check` liveness; see §3.1 and "New - Not Cached" below. Monitor id assigned when created |
| `ORCH_KUMA_PUSH_NEW_GAMES_OVERDUE` | *(secret URL)* | `orch:new-games-overdue`; see §3.1 and below. Monitor id assigned when created |

**New - Not Cached settings (Feature 31) — all absent from the file and at their
defaults. The two push URLs above were added to `/root/orch-lxc.env` at the
2026-11-22 deploy (Kuma 298 and 299).** An unset push URL disables that push.

| Setting (env `ORCH_<NAME>`) | Default | Meaning |
|---|---|---|
| `NEW_GAME_WINDOW_DAYS` | `7` | a game is "new" this long after the orchestrator first sees it |
| `NEW_GAME_UNKNOWN_ALERT_HOURS` | `48` | a new game still `unknown` this long after first seen is overdue |
| `NEW_GAMES_CHECK_ENABLED` | `true` | the scheduled check |
| `NEW_GAMES_CHECK_CRON` | `30 2,8,14,20 * * *` | UTC; about 1.5 h after each SteamPrefill host-cron start in winter |
| `STEAM_DOWNLOAD_POLL_SEC` | `600` | seconds between polls of the agent's `downloaded-state`; `0` disables the poller |

The poller needs `ORCH_AGENT_ENABLED=true` and `NEW_GAMES_CHECK_ENABLED=true`
(it only queues checks, so it is off when checks are). Its first poll runs about
10 min (one `STEAM_DOWNLOAD_POLL_SEC`) after the control plane starts. Its
baseline is in memory, so that first poll only records it and triggers nothing; the
cron covers that gap. Run a check by hand with `orchestrator-cli cache check-new`
(it queues a check of new games; a manual run never pushes either monitor).

**Eviction re-check setting (Feature 32) — absent from the file, at its default.**

| Setting (env `ORCH_<NAME>`) | Default | Meaning |
|---|---|---|
| `EVICTION_POLL_SEC` | `300` | seconds between polls of the agent's `/v1/cache/eviction-events`; also the longest gap before the next sweep of an eviction-forced pass is queued. `0` disables it; otherwise at least 60 |

- **When it runs.** The watch runs only with `ORCH_AGENT_ENABLED=true` and
  `VALIDATION_SWEEP_ENABLED=true`, because it only queues sweeps.
- **What a new event does.** It restarts the sweep pass at the eviction time and
  queues a `trigger` sweep. Until the pass completes, a sweep is re-queued whenever
  none is queued or running.
- **Where to see it.** Forced sweeps do not push the sweep monitor (180), which
  is scheduler-only. Watch `eviction_watch.*` in the logs, or
  `SELECT forced, last_eviction_ts FROM sweep_pass`.
- **An older agent.** If the agent lacks the endpoint, every poll logs
  `eviction_watch.agent_error` and nothing is triggered.

**Deliberately absent:** `ORCH_VALIDATION_SWEEP_ENABLED`. It defaults to `true`,
so the scheduled validation sweep is on. Do not "helpfully" add it set to
`false`; if you ever set it to pause sweeps, delete the line again afterwards
rather than flipping it back to `true`, so the file keeps saying only what
differs from the defaults. `ORCH_MEASUREMENT_BREAKER_THRESHOLD` is likewise
absent and therefore at its default (25 downward transitions).

**`ORCH_SWEEP_BATCH_SIZE=2` — why 2 and not more (PR #303).** The agent's
disk-stat worker pool has **2** workers. Any control-plane concurrency above 2
does not add throughput: the extra calls simply queue behind the pool, and the
per-call timeout budget starts running while the request is still waiting for a
worker, so a wider batch makes calls *time out* that would otherwise have
succeeded. It distorts every timing signal the sweep has. If the agent's pool
size ever changes, change this to match it — they are one number in two files.

**`ORCH_SWEEP_DEADLINE_MARGIN_SEC` — absent, and should usually stay absent
(#311).** A sweep stops starting new games this long before `job_max_runtime_sec`
(5 h 55 min since #380) would cancel it, then reports a partial pass and
**succeeds**. A value at or above `job_max_runtime_sec` is **refused at boot**. It
would make every sweep a no-op that still reported healthy, which is worse than
the DOWN it replaced.

**The margin does not have to cover the longest game any more (#380).** The check
gates only the *start* of a game, so the old advice was "raise the margin if a
larger title lands". By 2026-10 single validations reached ~70 min (Atomic Heart
69.5, ARK 65.5) against a 30 min margin. On 2026-10-31 ARK started 6 min before
the line and the job was hard-cancelled. A **size gate** now also refuses to start
a game whose expected validation, × 1.25, does not fit before the cap. The
expectation is the largest of three figures:
- its worst non-error run in the last 30 days;
- its chunk count at 10.3 ms per chunk;
- its size at 61 MB/s.

Error runs are ignored, because they measured nothing. Most Steam rows have no
size, so for those the history and chunk count carry the estimate.

A refused game is logged `sweep.game_deferred`, left unstamped, and taken first by
the next run. Small games keep starting right up to the margin.

**`ORCH_JOB_MAX_RUNTIME_SEC` — absent; default 21300 s (5 h 55 min, #380).** It
used to equal the 6 h sweep interval. A cap-hit then landed on the next sweep's
trigger instant, whose dedup check still saw the old job running and **skipped
that slot**, so one overrun cost two runs. The live weekly schedule still has
its four Wednesday runs 6 h apart, so this applies there too. Keep it at least a
minute under the interval; `tests/core/test_settings.py` enforces that for the
default.

**`ORCH_VALIDATION_SWEEP_CRON=0 3,9,15,21 * * wed` — one sweep day a week
(2026-11-08).**
- **Why it changed.** At the default four runs a day, the sweep kept the cache
  array busy about 21 h of every 24. The NAS measured about 1,100 small reads a
  second on `md125`, all from the agent's validate calls.
  - A full pass of 3,256 games (about 8.1 TiB) took about 25 h across 4–5 runs.
    Passes 45 and 46 ran back to back, and each found 0 failures and 0
    evictions.
- **The schedule.** The four runs now happen on Wednesdays (UTC), which is
  Tuesday 20:00 to Wednesday about 19:30 MST.
  - That is about 22 h of sweeping a week, slightly less than one pass.
  - The pass resumes the next week, so on average a full pass completes about
    every 8 days. Passes only finish on Wednesdays, so completions are 7 days
    apart, with a 14-day gap about every 8 weeks.
  - A game the cache lost is therefore typically noticed 7–8 days later. A game
    checked in the last ~3 h of a Wednesday's runs (about 14% of the library)
    can wait about 2 weeks for its next check. Until then, the game downloads
    from the upstream CDN at normal speed.
- **Name the weekday.** APScheduler counts day-of-week digits from Monday = 0,
  so `* * 3` would mean Thursday. Current code refuses digits at boot (UAT 18
  B3).
- **To restore four runs a day,** delete the line rather than setting it to the
  default value, and set Kuma 180's interval back to `43200`.

**What the sweep monitor (Kuma 180) now means.** Since #311 a sweep pushes `up`
on *every* scheduled run: `pass N partial: 1089/3212 games, 3.5 TiB of 8.1 TiB`
while a pass is still in flight, and `pass N complete: ...` when it finishes.
A pass spans 4–5 runs (about 25 h against the 5 h 55 min cap since #380; it was
~12.5 h when #311 landed).

Kuma 180's heartbeat interval is **691200 s (8 days)** to match the weekly
schedule. It was `43200` (12 h), and at that interval the monitor would sit red
six days a week. The last push of a sweep day lands about Thursday 02:30 UTC.
If the next Wednesday is missed entirely, the monitor turns red about Friday
02:30 UTC (Thursday ~19:30 MST). So:

- **green** → the schedule is running. It does **not** mean the library was
  covered; read the message for that.
- **red** → a tripped circuit breaker or an unhandled exception. Hitting the
  runtime cap is no longer a failure, so red is a real fault again.
- **red because nothing arrived** → the scheduler, the container, or the LXC is
  down, exactly as before.

A pass that silently stops *advancing* — the same partial percentage run after
run — is not something this monitor can see. Check `sweep.pass_completed` in the
logs, or the `sweep_pass` row, if you need coverage freshness rather than
liveness.

### 1.2 `/etc/cron.d/orch-breaker-heartbeat`

```
17 6 * * * root U=$(grep '^ORCH_KUMA_PUSH_MEASUREMENT_BREAKER=' /root/orch-lxc.env | cut -d= -f2-); \
  [ -n "$U" ] && curl -fsS -m 15 "$U?status=up&msg=breaker+armed+daily+heartbeat" >/dev/null 2>&1
```

**Why this exists.** Kuma 216 is a *push* monitor, and a push monitor treats
silence as DOWN. The orchestrator only ever pushes to it on a **trip** (`down`)
— a healthy breaker is, by design, silent. Without a daily `up`, the monitor
would sit permanently red and be worthless. With it, the semantics are clean:

- **red because the orchestrator pushed `down`** → the cache-loss circuit
  breaker actually tripped; investigate the sweep.
- **red because nothing arrived for ~48 h** → the LXC, the container, or cron is
  dead. Also a real alarm, and one nothing else was catching.

Do not remove this cron thinking it is cosmetic; removing it converts monitor 216
from a working alarm into a permanent false alarm.

### 1.3 Deploy procedure

The clone at `/root/lancache-orchestrator` is **not kept current between
deploys** — it is normal for it to be dozens of commits stale. Always pull first.

```sh
# 0. Tag the current image for rollback FIRST — on both hosts.
docker tag orchestrator:dpa orchestrator:dpa-pre-<PR-or-issue>

# 1. Build on the LXC (it has the clone and the Dockerfile).
cd /root/lancache-orchestrator && git pull --ff-only
docker build -t orchestrator:dpa .

# 2. Restart the control plane.
sh /root/deploy-orchestrator-lxc.sh
```

Rollback tags present today include `orchestrator:dpa-pre-305`,
`dpa-pre-303`, `dpa-pre-deps`, plus a long tail back to `dpa-pre-epic`. The
convention is **tag before every build**, named for the PR or issue being
deployed. Roll back by re-tagging and re-running the deploy script:

```sh
docker tag orchestrator:dpa-pre-<ref> orchestrator:dpa && sh /root/deploy-orchestrator-lxc.sh
```

If the change also touches `agent/`, the identical image must reach the NAS.
The LXC **cannot** SSH to the NAS (host key verification fails, and that is not
to be "fixed" on a production box without asking) — stream it through a machine
that reaches both:

```sh
# From the Mac:
ssh root@10.100.23.105 'docker save orchestrator:dpa' | ssh karl@192.168.1.30 'docker load'
```

Tag on the NAS too, before the load: `docker load` silently steals the `:dpa`
tag from the old image and leaves it dangling as `<none>`, recoverable only by
digest.

### 1.4 DB backup convention

Before any deploy carrying a migration, take a backup **from inside the running
container** using SQLite's backup API. That is WAL-safe and needs no downtime —
`cp` of a live WAL database is not:

```
/var/lib/orchestrator/backup-pre-<ref>-<UTC timestamp>.db
```

Live example from the migration-0015 deploy:
`/var/lib/orchestrator/backup-pre-305-20260908T111950Z.db` (~1.1 GB, alongside
`orchestrator.db` in the `orchestrator-data` volume). These are full copies of a
gigabyte-scale DB; prune old ones deliberately, and keep at least the one
matching the currently-deployed image tag.

---

### 1.3 `/etc/cron.d/orch-disk-heartbeat`

```
SHELL=/bin/sh
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
*/15 * * * * root U=$(grep '^ORCH_KUMA_PUSH_DISK=' /root/orch-lxc.env | cut -d= -f2-); \
  P=$(df --output=pcent / | tail -1 | tr -dc '0-9'); \
  [ -n "$U" ] && [ -n "$P" ] && { if [ "$P" -ge 85 ]; then \
      curl -fsS -m 15 "$U?status=down&msg=LXC+root+${P}\%25+full" >/dev/null 2>&1; else \
      curl -fsS -m 15 "$U?status=up&msg=LXC+root+${P}\%25+used" >/dev/null 2>&1; fi; }
```

**Every `%` MUST be backslash-escaped as `\%`.** crontab translates an unescaped
`%` to a newline and passes everything after it to the command as stdin. The
first version of this line used a bare `%25` (the URL-encoded `%` for the
percentage sign), installed cleanly, reported no error anywhere, and **never
ran** — the silent failure this monitor exists to prevent, in the monitor itself.
It was caught only by waiting for a scheduled run instead of trusting a manual
test. The breaker cron in §1.2 never hit this because its message contains no
`%`.

**Why this exists.** On 2026-09-18 the LXC root was found at **94% used, 1.3 GB
free** — and the only warning was `pool.disk_low`, which the orchestrator had
logged **939 times** into a file nobody reads. A full disk stops SQLite writing,
which stops cache truth being recorded at all. The system knew for hours and had
no way to say so.

**Why a cron and not the application**, when `db/pool.py` already computes this:
a filling disk is a **host** condition that takes the orchestrator down with it,
so an in-app alert dies exactly when it is needed. The cron keeps pushing. It
also needs no rebuild and no container recreate, so it never has to be scheduled
around a running sweep.

**Why 85%** — about 3 GB free on this 20 GB disk, which is roughly a week of
headroom rather than the hours that were left when this was found.

**Why every run pushes, up or down.** Kuma treats silence as DOWN, so a dead
cron, a dead LXC or a wrong URL all surface as red. Same property that makes the
breaker monitor (216) meaningful.

**What actually fills this disk** — measured, because the obvious answers were
wrong. The database is ~1.1 GB and 92% of it is the `manifests` table's
compressed blobs (978 MB across 923 rows; ARK ModKit alone is 63 MB). Only
**73.6 MB** of that is superseded versions, so the long-deferred "keep latest 3
per game" pruning would recover ~7%. `measurement_transitions`, which
PROJECT_BIBLE §5 long named as the retention concern, is **1.0 MB**.

The 2026-09-18 incident was not the database at all: it was **3.3 GB of
deploy-time DB backups**, 25 stale rollback images and a 1.96 GB Docker build
cache. Clean those up after a deploy, or this recurs.

## 2 — NAS `192.168.1.30`: data-plane agent

Everything except the systemd drop-ins of §2.6 lives in `/home/karl/lancache-host/`
(compose project: lancache monolithic + lancache-dns + `orchestrator-agent` +
cache-catcher). **This
directory is not version controlled** — which is exactly why the settings below
need writing down. Deploy is `docker compose up -d --force-recreate
orchestrator-agent`; compose never builds the image (bare local tag
`orchestrator:dpa`, no `build:` key).

### 2.1 The four settings on `orchestrator-agent` that are load-bearing

**`user: "0:0"` — required, and already lost once.**
lancache's cache directories are really `0700 www-data`. Running as uid 1000 the
agent can enter only **65 of the 256** hash buckets, so every game measures at
roughly 8% cached and the whole cache-truth pipeline reports a fabricated
catastrophe. The fix was originally applied only to the *running* container; a
recreate on 2026-09-08 silently dropped it and reproduced the incident. It is
now in compose. Do not "tidy" it away as a security smell — the alternative is a
measurement layer that lies.

**`mem_limit: 8g` — the difference between a restart and a zombie.**
A sweep at concurrency 10 grew the agent to 9.9 GB (Epic manifests decode into
300k-chunk lists) and the kernel's **global** OOM killer eventually took it after
hours of thrashing — leaving a container Docker still displayed as `Up` with no
process inside it, i.e. an outage that monitoring could not see. With a cgroup
limit the kill is immediate and container-scoped, and `restart: unless-stopped`
brings the agent straight back.

**`dns: [192.168.1.40]` — required, and already lost once.**
Without it, `lancache.steamcontent.com` resolves to the real Steam CDN and
SteamPrefill aborts in seconds with `LancacheNotFoundException`. This was lost
when the container was started by a hand-typed `docker run` instead of compose,
and Steam prefill then failed **98 consecutive runs over 13 days** while
monitoring stayed green (see §2.4 for the other half of that bug).

**The explicit `healthcheck` on `127.0.0.1:8780/v1/health`.**
The inherited image healthcheck probes the *control plane* on `:8765`, a port the
agent never binds — so the container reports `unhealthy` forever and can never
signal a real outage. The override probes the agent's own port:

```yaml
healthcheck:
  test: ["CMD", "python", "-c",
         'import httpx; httpx.get("http://127.0.0.1:8780/v1/health").raise_for_status()']
  interval: 30s
  timeout: 5s
  retries: 3
  start_period: 10s
```

### 2.1a The `cache-catcher-events` volume (Feature 32)

cache-catcher writes each sent eviction alert to `eviction-events.jsonl`. The agent
serves it to the control plane, which restarts the sweep pass. The NAS compose file
`/home/karl/lancache-host/docker-compose.yml` is **not in this repository**. Make
these edits there, with a change card, and back the file up first.

```yaml
# under the top-level volumes: (all volumes here are external)
  cache-catcher-events: { external: true }

# under services.cache-catcher.volumes:
      - cache-catcher-events:/events

# under services.orchestrator-agent.volumes (read-only on purpose):
      - cache-catcher-events:/cache-events:ro
```

The agent mounts this dedicated volume, not cache-catcher's `/log`. `/log` holds
the SMTP credentials and the Kuma push URLs.

**Deploy order:**
1. Create the volume and edit the compose file:
   `docker volume create cache-catcher-events`, then the compose edits above.
2. Recreate the agent on the new image. Verify uid 0 and 256/256 buckets (§2.5),
   and the mount: `docker exec orchestrator-agent test -d /cache-events && echo ok`.
3. Copy cache-catcher's code, including the new `eviction_events.py`, into `/log`,
   then recreate cache-catcher (its volumes changed). Verify Kuma 219 and 220
   resume, and that `docker logs cache-catcher` shows `EVENTS
   /events/eviction-events.jsonl: writable`.
4. Run the control-plane deploy (migration 0020, then `EvictionWatch`).

`eviction-events.jsonl` does not exist until the first eviction, and a missing
file is normal. A missing *directory* is not: the agent then answers 503 and the
control plane logs `eviction_watch.agent_error` on every poll.

**Note:** the deliberate Kuma 220 test recipe (12 deletes in a scratch directory)
now also triggers a full forced re-check, about 25 h of sweeping. Run it only when
that is acceptable. A stuck forced pass is cleared under a change card with
`UPDATE sweep_pass SET forced = 0 WHERE id = 1`.

### 2.2 `agent.env` (not version controlled)

Names and non-secret values: `ORCH_TOKEN` *(secret, matches the LXC)*,
`ORCH_POOL_READERS=4`, `ORCH_DB_CACHE_SIZE_KIB=8192`,
`ORCH_DB_MMAP_SIZE_BYTES=134217728`,
`ORCH_LANCACHE_HEARTBEAT_URL=http://192.168.1.40/lancache-heartbeat`,
`ORCH_API_HOST=0.0.0.0`, `ORCH_ALLOWED_SOURCE_IPS=10.100.23.102,10.100.23.105`,
`ORCH_AGENT_BASE_URL=http://127.0.0.1:8780`,
`ORCH_SCHEDULED_PREFILL_ENABLED=false`, `ORCH_AGENT_ENABLED=true`,
`ORCH_STEAM_USERNAME`, `ORCH_AGENT_BIND_HOST=0.0.0.0`,
`ORCH_AGENT_BIND_PORT=8780`, `ORCH_LANCACHE_BASE_URL=http://192.168.1.40`,
`ORCH_MANIFEST_FETCH_TIMEOUT_SEC=10800`.

`ORCH_LANCACHE_BASE_URL` is what Epic validation resolves against; omitting it
breaks Epic specifically, not Steam, so the failure looks platform-shaped rather
than config-shaped. Env changes require a container **recreate**, not a restart.

`ORCH_MANIFEST_FETCH_TIMEOUT_SEC=10800` (added 2026-12-22; the code default is
7200) is the whole-run ceiling for the weekly Steam manifest helper. By the
`started_at` and `finished_at` of their job records, the nine successful runs
from 2026-10-17 to 2026-12-15 took 5,640 s (job 47160) to 6,514 s (job 47075).
The runs of 2026-11-10 and 2026-12-22 were killed at 7,200 s, the second with
3,705 manifests already archived. Each kill leaves Kuma 182 and its group 119
red until the next successful scheduled run. The control plane does not cut a
longer run short: it polls the agent for up to 21,600 s and its job budget is
21,300 s.

Two things are not known. Why some weeks run longer: the agent logs only the
last 500 characters of the helper's stderr, and a recreate deletes the agent's
log (the recreate of 2026-12-22 deleted the record of that day's kill). And
whether the helper can hold the Steam login while a Steam prefill runs. The
prefill cron runs at 00:00 local time on the NAS (America/Denver): 07:00 UTC in
winter, inside a fetch only when it runs long, but 06:00 UTC in summer, inside
every normal fetch. The file as it was before the change is
`agent.env.bak-20261222-fetch-timeout`, beside it.

### 2.2a `cache-catcher`: `/log/alert.env` and `/log/keybudget.env` (not version controlled)

Both live in the container's `/log` volume, which survives `docker rm`. Both hold
credentials and are root-owned, mode `600`. `alert.env` holds the Gmail SMTP
config; `keybudget.env` holds the three Kuma push URLs plus the gauge's tuning
values:

`KUMA_PUSH_KEY_BUDGET`, `KUMA_PUSH_CACHE_GUARD`, `KUMA_PUSH_CACHE_EVICTION`
*(all three secret — a push URL is the whole credential)*, `SAMPLE_LEAVES=256`,
`RAM_BUDGET_BYTES=9663676416`, `FLOOR=0.75`, `HORIZON_DAYS=90`,
`PROBE_INTERVAL_SEC=86400`.

Every key has a default in `key_budget_probe.DEFAULTS`, so a missing file is a
working configuration with all three monitors disabled — an unset push URL
disables that heartbeat rather than erroring. Write the file **directly on the
NAS**; never paste a push URL into a commit, a log or a chat.

`RAM_BUDGET_BYTES` is the honest ceiling on this host, not the configured one.
`keys_zone=10000m` would need ~10 GiB of shared memory on a 15.4 GiB NAS that
also carries an 8 GiB agent limit, so the host OOMs before the index fills
(**#346** — needs a lancache restart, deliberately out of scope for the alarm).

Changes to `keybudget.env` need a `docker restart cache-catcher`, not a recreate.
That restart touches nothing that serves traffic or runs jobs, so it does not
have to wait for an inter-sweep gap.

### 2.3 Before any recreate: sync manifests to the archive

**Do this first, every time.** SteamPrefill's live manifest cache is
`/tmp/.cache/SteamPrefill` *inside the container* and a recreate destroys it —
confirmed live once at 62 live `.bin` → 0. Anything not yet copied to
`/manifest-archive` is gone permanently, and the affected games silently revert
to invisible.

```sh
docker exec orchestrator-agent python -c \
  'from pathlib import Path; from orchestrator.agent.manifest_archive import sync_manifests_to_archive; \
   print(sync_manifests_to_archive(Path("/tmp/.cache/SteamPrefill"), Path("/manifest-archive")))'
```

It prints the number of manifests copied, is append-only, and is safe to run at
any time.

### 2.4 `run-steam-prefill.sh` + the crontab

Steam prefill is a **host cron** (every 6 h), not an orchestrator job; Epic is the
orchestrator's. They share no lock, deliberately.

- **The wrapper now pushes its own Kuma heartbeat** — `status=up` only when
  **both** passes exit 0, otherwise `status=down` with the failure reason — and
  it **exits non-zero on failure**. Previously it always exited 0 and the
  crontab appended `&& curl …status=up`, so Kuma was told "success" after every
  run of the 13-day total outage. A wrapper that reports its own outcome is the
  only version of this that can ever go red.
- The push URL lives in a crontab **environment line**
  `KUMA_PUSH_STEAM_PREFILL=` (name only — never print or paste the URL). Unset =
  no push, which the script tolerates.
- **Two timeouts.** `RECENT_MAX=4h` bounds the `--recently-purchased`
  new-purchase discovery pass; `RUN_MAX=10h` bounds the selection pass. They are
  separate so a stall in the first cannot eat the budget of the second and
  starve the actual prefill. Either timeout sends an email alert.
- **Skip counting.** Overlapping runs are still skipped (concurrent SteamPrefill
  runs corrupt the shared cache and `Config/` state), but consecutive skips are
  counted and an email goes out after **3** (~18 h). This exists because a
  SteamPrefill was once found alive for 5 d 18 h *after* printing "Prefill
  complete!" — a bare `flock -n` would have skipped every tick from then on, in
  silence.
- Backups of the pre-change versions: `run-steam-prefill.sh.bak-20260909` and
  `.locks/crontab.bak-20260909`.

### 2.5 Post-recreate verification — all three have failed in production

Run all three after **every** agent recreate. Each corresponds to a real outage.

```sh
# 1. Running as root (0700 cache dirs) — expect 0
docker exec orchestrator-agent python -c "import os; print(os.getuid())"

# 2. All cache buckets visible — expect 256
docker exec orchestrator-agent sh -c 'ls /data/cache/cache | wc -l'

# 3. lancache DNS override in effect — expect 192.168.1.40
docker exec orchestrator-agent getent hosts lancache.steamcontent.com
```

Verified 2026-09-10: `0`, `256`, `192.168.1.40`. If #1 returns 1000 or #2
returns 65, stop — do not let a sweep run; it will overwrite cache truth with
garbage.

**Health-check gotcha:** the agent is on a macvlan and is **not** reachable from
the NAS host's own shell (`127.0.0.1`, `.30`, `.31` all fail) — a curl from
inside an SSH session to the NAS looks exactly like a dead agent even when it is
perfectly healthy. Check `docker ps` / `docker logs` on the NAS, or curl
`http://192.168.1.44:8780/v1/health` **from the LXC**.

### 2.6 Docker must wait for the volumes (`requires-volumes.conf`)

`/etc/systemd/system/docker.service.d/requires-volumes.conf`, added 2026-12-17.
Like everything else in this section it is **not version controlled**. The file
on the NAS also carries two comment lines above these:

```ini
[Unit]
RequiresMountsFor=/volume1 /volume2
```

**Why.** `/volume1` is `nofail` in `/etc/fstab`, so `local-fs.target` does not
wait for it, and the older `waitAllMounts.conf` drop-in (`After=local-fs.target`)
therefore does not either. After the unclean shutdown of 2026-12-16 the volume's
fsck ran from 19:04:56 to 19:09:48 MST and `/volume1` mounted at 19:10:14. Docker
had started the containers at 19:05:00, so the `/volume1` bind mounts of
`lancache-monolithic`, `cache-catcher` and `orchestrator-agent` captured the empty
mount-point directory on the 28 G boot disk (`/dev/mmcblk0p2`).

What that looked like, for the next person who sees it:

- nginx cached onto the boot disk. `min_free=100g` can never be met there, so the
  cache manager deleted the files it stored: in the four hours with traffic
  after the boot hour, deletes per hour matched cache misses per hour to within
  0.3%.
  cache-catcher raised its eviction alert. The real cache was not touched.
- The agent measured an empty cache. 120 games went `up_to_date` →
  `not_downloaded`. The measurement breaker tripped 11 times and aborted 11
  sweeps: five recorded 24 games each, six recorded none.
- The key-budget gauge reported `0 of 256 leaves readable`.
- `/api/v1/health` stayed `ok` with `cache_volume_mounted: true` throughout. That
  field only means "the agent answers" (issue #404). Do not read it as a mount
  check.

**Check, after any NAS boot** — the first three lines must name the `pool1`
device, never `/dev/mmcblk0p2`:

```sh
docker exec lancache-monolithic df -h /data/cache | tail -1
docker exec orchestrator-agent df -h /data/cache | tail -1
docker exec cache-catcher sh -c 'grep " /volume1 " /proc/self/mountinfo'
systemctl show docker.service -p RequiresMountsFor   # RequiresMountsFor=/volume2 /volume1
```

**If a container is on the boot disk anyway:** `docker restart
lancache-monolithic cache-catcher orchestrator-agent` rebinds the real volume
(done 2026-12-17 08:07 UTC; the cache manager's deletes stopped in the same
second). nginx then rebuilds its index of about 40 M files, which takes hours;
its cache loader removes a few files as it goes (62 in the first seven hours).
The sweep corrects the wrongly recorded games, but last: it has no status filter
and takes the least recently measured games first
(`src/orchestrator/jobs/handlers/sweep.py`), so the 120 came at the end of the
pass and showed as `not_downloaded` until then. Pass 61 completed on 2026-12-18
at 22:22 UTC, about 38 hours after the restart, with `"recovered": 120`.
`orchestrator-cli game validate <id>` measures one game on request, but it
queues behind the running sweep and should not be relied on while the disks are
busy. The one validation tried during this incident waited about 2 h 44 min in
the queue, then ran about 52 minutes and failed with `AgentError: agent
unreachable: ReadTimeout`. The agent was up; its answer did not arrive in time.
A Steam prefill was running throughout those 52 minutes, and the nginx cache
loader had not finished rebuilding the index (its process was still running at
2026-12-18 07:43 UTC with 23 h 36 min elapsed, so it had started at the 08:07
restart).

**Cost of the setting.** If `/volume1` or `/volume2` fails to mount, Docker does
not start and all four containers, `lancache-dns` included, stay down until the
mount is fixed. Karl accepted that on 2026-12-17: a cache that is down is better
than one that silently caches to the boot disk. Docker also now waits out the
whole fsck, with no timeout on the queued start job (`JobTimeoutUSec=infinity`):
after an unclean
shutdown `lancache-dns`, which binds only `/volume2`, starts about five minutes
later than it used to. Docker's data root is `/volume2/docker-storage`, so
without `/volume2` Docker would come up with no containers at all. `/volume2` is
`nofail` too, and before this setting nothing made Docker wait for it: on the
incident boot it happened to mount 0.7 s before dockerd started. Keep both paths
in the drop-in. The setting has not yet been exercised by a real boot.

**Left behind on purpose:** about 289 MB of cache files from the six bad hours sit
on the boot disk under the `/volume1` mount point, hidden by the mount (Karl's
decision, 2026-12-17). They are why boot logs `volume1.mount: Directory
/volume1 to mount over is not empty, mounting anyway`.

Rollback: delete the file, then `systemctl daemon-reload`. No restart is needed
to add or remove it.

---

## 3 — CT 1057 (`10.100.23.57:3001`): Uptime Kuma

Uptime Kuma **v2.4.0**, systemd unit `uptime-kuma`, database
`/opt/uptime-kuma/data/kuma.db` (**not version controlled — back it up**).

### 3.1 Monitors

- **216 `job:orch-measurement-breaker`** — push type, in group **119
  "host: lancache-orchestrator (1105)"**, bound to notification **3 "Telegram -
  Storage"**. Fed by the orchestrator on a breaker trip and by the daily cron
  heartbeat in §1.2.
- **176–182** — `job:steam-prefill`, `job:steamprefill-update`,
  `job:gog-backup`, `job:orch-library-sync`, `job:orch-validation-sweep`,
  `job:orch-epic-prefill`, `job:orch-fetch-manifests`. All push type. These were
  bound to notification 3 on **2026-09-09**; before that they had **no
  notification binding at all** — they turned red on the dashboard and told
  nobody. If you add a monitor, binding it to a notification is not optional.

  **Correction, verified live 2026-09-19: there are TWO groups, not one.**
  Earlier wording here implied every monitor sits in group 119. It does not:

  | group | name | monitors |
  |---|---|---|
  | **119** | `host: lancache-orchestrator (1105)` | 179, 180, 181, 182, 216, 218, 219, 220 |
  | **120** | `host: DXP4800 (lancache NAS)` | 176, 177, 178 |

  The split is by *which host pushes*, which is why the three SteamPrefill/GOG
  cron monitors are separate — those crons run on the NAS, everything in 119 is
  pushed by the LXC or by a container on it.

- **`lancache:key-budget`** — push type, group **119**, notification **3**. Fed
  every 24 h by the `key_budget_probe` thread inside `cache-catcher`. DOWN means
  the cache index is over `FLOOR` (0.75 of the binding ceiling), or projected to
  reach it inside `HORIZON_DAYS` (90), or that the sample or the ceiling could
  not be read. Silence means the probe thread died.
- **`lancache:cache-guard`** — push type, group **119**, notification **3**. Fed
  every 15 min by the liveness thread. It answers **only** "is the guard process
  running". Silence means the guard is dead.
- **`lancache:cache-eviction`** — push type, group **119**, notification **3**.
  Fed by the same 15-min thread, and immediately on an alert. It answers **only**
  "is cache loss happening now": DOWN on an `eviction` or `mode000` alert,
  latched DOWN for 1 h after the last one, UP otherwise.

- **`job:orch-new-games-check`** (Kuma **298**) and **`orch:new-games-overdue`**
  (Kuma **299**). Both are push type, in group **119**, bound to notification
  **3** (the binding is not optional). Their push URLs are in `/root/orch-lxc.env`
  as `ORCH_KUMA_PUSH_NEW_GAMES` and `ORCH_KUMA_PUSH_NEW_GAMES_OVERDUE`.
  - **Heartbeat interval: 13 h (46800 s).** They were created at 7 h on
    2026-11-22 and are raised at the Feature 32 deploy (Karl's K1, 2026-11-25).
  - **Why 13 h:** the cron fires every 6 h, but during an eviction-forced re-check
    pass (Feature 32) sweeps hold the single job queue for about 5.5 h at a time.
    About one forced pass in four delays a check past 7 h, which gave a false DOWN.
  - **The trade-off:** a genuinely stalled check scheduler is noticed about 6 h
    later than before.
  - `job:orch-new-games-check` answers **only** "is the scheduled check running".
    The scheduler pushes it when a scheduled run finishes; trigger, API and CLI
    runs never do, so they cannot mask a dead scheduler. When the cron fires while
    a trigger or API check is already queued or running, that in-flight check is
    promoted to a scheduler run and pushes on finishing, so a T1 check holding the
    single slot does not starve the monitor. Silence means it stopped.
  - `orch:new-games-overdue` answers **only** "is a new game stuck". DOWN, with the
    titles and a reason (`not cached` or `unmeasured`), while any game is still not
    cached after the 7-day window or still `unknown` 48 h after first seen; UP
    otherwise. Pushed on every scheduler and trigger run, never on API or CLI runs.
    It has no time-out: it clears only when each game is cached, blocked or
    excluded (ADR-0021). Scheduler runs also re-measure every game overdue as
    `not cached`, so once the download is fixed the next scheduled check (at most
    6 h away) measures it and the monitor goes UP. To measure sooner, run
    `orchestrator-cli game validate <id>`; the monitor then updates at the next
    scheduled or trigger check. Kuma notifies only on a status change, so a second game
    going overdue while it is already DOWN sends no new notification; the message
    and the `new_games.overdue` log lines still list it.

**Why `cache-guard` and `cache-eviction` are two monitors and not one:** a single
monitor carrying both signals cannot distinguish "the guard is dead" from "the
cache is being evicted". That is the same defect #326, #330 and #337 each
describe, and it would have been the fourth instance. The latch exists because
Kuma treats silence as DOWN, so the eviction monitor needs a heartbeat of its
own — and without a latch the next heartbeat would flip it green 15 minutes into
an incident that was still running.

Verified live 2026-09-10: 176–182 and 216 all carry `notification_id = 3`.

### 3.2 How monitors were created and edited

The UI is fine for one-off edits; bulk changes were made in the DB:

1. `systemctl stop uptime-kuma`
2. Back up the DB first: `/opt/uptime-kuma/data/kuma.db.bak-<reason>-<YYYYMMDD-HHMMSS>`
   — e.g. `kuma.db.bak-prebreaker-20260908-150606` (creating monitor 216) and
   `kuma.db.bak-prebindings-20260909-115410` (binding 176–182).
3. Insert/update rows with `sqlite3` (note: `sqlite3` is **not** on `PATH` on
   this container; Python's `sqlite3` module works, and a read-only inspection
   should open the file with `mode=ro` so a look never becomes a write).
4. `systemctl start uptime-kuma`

Kuma reads **notification bindings** from the DB at send time, so changing only
`monitor_notification` rows needs no restart. Changing a monitor's own
definition does.

---

## 3.3 Client-side: a machine that ignores lancache entirely

Not orchestrator config, but this cost a full afternoon on 2026-09-15 and the
symptom is badly misleading: **Game_shelf correctly reports a game as cached, and
the client downloads it from the internet anyway.**

**Check IPv6 on the client first.** Steam runs a dual-stack connectivity check
before it will register a caching proxy. If the client has no working IPv6, that
check fails and Steam silently falls back to the public CDN over HTTPS — which
lancache cannot cache, because it cannot spoof TLS. Steam writes its own verdict
into its config:

```sh
grep -i ipv6check ~/.steam/steam/config/config.vdf
# "ipv6check_http_state"   "bad"     <- the smoking gun
```

Confirm from the client's content log:

```sh
grep -E "caching proxies|local content cache" ~/.steam/steam/logs/content_log.txt | tail
# "Got 40 download sources and 0 caching proxies ..."   <- broken
# no "Enabling local content cache" line at all          <- broken
```

**Fix: enable IPv6 on the client.** Verified on a SteamOS handheld 2026-09-15 —
immediately afterwards, 12,850 HITs and 0 MISSes in the lancache access log.

**Do NOT "fix" this by pointing `cache*.steamcontent.com` at lancache** (hosts
file or DNS). Tested live and it does not work: Steam connects to lancache on
:443, lancache forwards the TLS stream upstream untouched, nothing is cached, and
all download traffic now detours through the NAS for no benefit. Upstream rejects
this for the same reason (`lancachenet/monolithic#85`, `uklans/cache-domains#151`).
Only `lancache.steamcontent.com` belongs in `steam.txt`; one entry is correct.

**Confirming a client is actually using the cache** — the one query that settles it:

```sh
ssh karl@192.168.1.30 \
  'grep "<client-ip>" /volume2/@home/karl/lancache-host/logs/access.log \
   | grep "\[steam\]" | grep -oE "\"(HIT|MISS)\"" | sort | uniq -c'
```

Nothing at all means the client never reached lancache — that is a client
problem, not a cache problem. Note that lancache serves cached content over plain
**HTTP on port 80**; a client showing only :443 connections to Valve/Akamai is
bypassing the cache.

## 4 — Verify after any change

| # | Check | Command | Expect |
|---|---|---|---|
| 1 | Control plane healthy | `curl -s -H "Authorization: Bearer $T" http://localhost:8765/api/v1/health` on 1105 | `status:ok`, `scheduler_running`, `validator_healthy`, `agent_reachable` all true |
| 2 | Agent container | `docker ps` on the NAS | `orchestrator-agent … Up … (healthy)` |
| 3 | Agent uid | `docker exec orchestrator-agent python -c "import os; print(os.getuid())"` | `0` |
| 4 | Cache buckets | `docker exec orchestrator-agent sh -c 'ls /data/cache/cache \| wc -l'` | `256` |
| 5 | Agent DNS | `docker exec orchestrator-agent getent hosts lancache.steamcontent.com` | `192.168.1.40` |
| 6 | Agent reachable cross-host | `curl -s http://192.168.1.44:8780/v1/health` **from the LXC** | 200 |
| 7 | Manifests preserved | archive `.bin` count did not drop across the recreate | non-decreasing |
| 8 | Breaker heartbeat | Kuma 216 | green within 24 h of the 06:17 cron |
| 9 | Job heartbeats | Kuma 176–182 | green, each bound to notification 3 |
| 10 | Rollback available | `docker images \| grep dpa-pre-` on both hosts | a tag for the image you just replaced |

---

## 5 — Quick reference: setting → failure it prevents

| Host | Setting | Failure it prevents |
|---|---|---|
| NAS | `user: "0:0"` | uid 1000 sees 65/256 buckets → every game reports ~8% cached; cache truth is fabricated (**lost once, 2026-09-08**) |
| NAS | `dns: [192.168.1.40]` | `lancache.steamcontent.com` → real CDN → `LancacheNotFoundException`; Steam prefill dead (**lost once: 98 failed runs / 13 days**) |
| NAS | `mem_limit: 8g` | global OOM kill leaves a zombie container Docker still shows as `Up`; no restart, no signal |
| NAS | explicit `healthcheck :8780/v1/health` | inherited check probes `:8765` → permanently `unhealthy` → a real outage cannot be reported |
| NAS | manifest sync before recreate | the in-container live manifest cache is destroyed; affected games silently go invisible |
| NAS | wrapper pushes its own Kuma heartbeat, exits non-zero | `&& curl …status=up` in cron reported success for 13 days of total failure |
| NAS | `RECENT_MAX=4h` / `RUN_MAX=10h` | a hung pass runs forever, or starves the pass after it |
| NAS | skip counter + email after 3 | a finished-but-hung SteamPrefill holds the lock and skips every tick, silently |
| NAS | `ORCH_LANCACHE_BASE_URL` | Epic validation resolves nothing; looks like an Epic bug, is a config bug |
| NAS | `ORCH_MANIFEST_FETCH_TIMEOUT_SEC=10800` | the weekly manifest fetch needs 94 to 109 minutes and was killed at the two-hour default twice (2026-11-10, 2026-12-22); each kill leaves Kuma 182 and group 119 red until the next successful scheduled run |
| NAS | `docker.service.d/requires-volumes.conf` (`RequiresMountsFor=/volume1 /volume2`) | Docker starts while a `nofail` volume is still in fsck; the cache containers bind the empty mount point on the boot disk, nginx deletes every file it stores and the agent measures an empty cache (**happened once, 2026-12-16**) |
| LXC | `ORCH_SWEEP_BATCH_SIZE=2` | concurrency above the agent's 2-worker pool only queues, and burns the per-call timeout budget while queued |
| LXC | `/etc/cron.d/orch-breaker-heartbeat` | a push monitor with no `up` is permanently red; with it, red means a real trip **or** ~48 h of a dead LXC/cron |
| LXC | `ORCH_VALIDATION_SWEEP_ENABLED` absent | the sweep stays on at its default; an explicit `false` left behind silently stops all measurement |
| LXC | `ORCH_VALIDATION_SWEEP_CRON` weekly, weekday named, Kuma 180 at `691200` | the cache array is read ~21 h a day; a digit weekday runs on the wrong day or refuses boot; a 12 h Kuma interval is red six days a week |
| LXC | `ORCH_ALLOWED_SOURCE_IPS` | the API is bound `0.0.0.0`; this is the only thing restricting it (fail-closed at boot) |
| LXC | `dpa-pre-<ref>` tag before every build | no named rollback; `docker load` leaves the old image dangling, recoverable by digest only |
| LXC | `backup-pre-<ref>-<ts>.db` before a migration | no point-in-time DB to return to if a migration is wrong |
| Kuma | monitors bound to notification 3 | a monitor that goes red on the dashboard and tells nobody (**true for 176–182 until 2026-09-09**) |
| Kuma | `kuma.db.bak-<reason>-<ts>` before DB edits | a hand-written SQL mistake takes the whole monitoring config with it |

---

## 6 — Back this up

Nothing in §1–§3 is recoverable from this repository. A host rebuild needs, at
minimum:

- `/root/orch-lxc.env`, `/root/deploy-orchestrator-lxc.sh`,
  `/etc/cron.d/orch-breaker-heartbeat`, and the latest
  `/var/lib/orchestrator/backup-pre-*.db` (LXC 1105)
- `/home/karl/lancache-host/` in full — compose, `agent.env`, `.env`,
  `run-steam-prefill.sh`, `cachedomains/`, `.locks/` — plus `crontab -l` for
  `karl` and `/etc/systemd/system/docker.service.d/requires-volumes.conf` (NAS)
- `/opt/uptime-kuma/data/kuma.db` (CT 1057)

The env files and the crontab contain credentials. Back them up somewhere
encrypted; never into this repository.
