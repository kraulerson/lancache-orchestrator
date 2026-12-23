# Changelog

All notable changes to this project will be documented in this file.

Format based on [Keep a Changelog](https://keepachangelog.com/) with extended categories
for handoff clarity. Categories are ordered by impact severity.

<!--
  Category definitions:
  - Security: Vulnerability fixes, dependency patches for CVEs, auth changes
  - Data Model: Schema migrations, data format changes, rollback notes
  - Added: New features, new endpoints, new commands
  - Changed: Modifications to existing behavior
  - Fixed: Bug fixes (reference BUGS.md entry if applicable)
  - Removed: Removed features, deprecated endpoints
  - Infrastructure: CI/CD changes, dependency updates, configuration changes, tooling
  - Documentation: Significant doc updates (new ADRs, updated threat model, revised user guide)
-->

## [Unreleased]

### Infrastructure — the weekly Steam manifest fetch gets a three-hour ceiling on the NAS — 2026-12-22

Host configuration only; no code in this repository changed.
- **Infrastructure: `ORCH_MANIFEST_FETCH_TIMEOUT_SEC=10800` in the agent's
  `agent.env`** (the code default is 7200), applied with the documented manifest
  sync and an agent recreate on 2026-12-22 at 22:08 UTC. The weekly helper run
  took 94 to 109 minutes in the nine successful runs from 2026-10-17 to
  2026-12-15 and was killed at the two-hour ceiling on 2026-11-10 and
  2026-12-22, which left Kuma 182 and group 119 red each time. The cause of the
  slower weeks is not known: the agent logs only the last 500 characters of the
  helper's stderr, and the recreate deleted the agent's log of the 2026-12-22
  kill.
- **Documentation:** `docs/deploy/live-configuration.md` section 2.2 records the
  setting, what is and is not known about it, and the backup file; section 5
  gains a quick-reference row.

### Infrastructure — Docker on the NAS waits for the cache volumes before it starts — 2026-12-17

Host configuration only; no code in this repository changed.
- **Infrastructure: new systemd drop-in on the NAS,**
  `/etc/systemd/system/docker.service.d/requires-volumes.conf`
  (`RequiresMountsFor=/volume1 /volume2`). After the unclean shutdown of
  2026-12-16 the cache volume's fsck ran about five minutes and Docker started
  the containers before `/volume1` was mounted, because the volume is `nofail` in
  `/etc/fstab`. `lancache-monolithic`, `cache-catcher` and `orchestrator-agent`
  bound the empty mount-point directory on the 28 G boot disk. nginx's
  `min_free=100g` could not be met there, so its cache manager deleted the files
  it stored, which cache-catcher reported as a mass eviction. The real cache was
  not touched. The agent measured an empty cache and 120 games were recorded
  `up_to_date` → `not_downloaded`; the measurement breaker tripped 11 times.
- **Recovered 2026-12-17 08:07 UTC** by restarting the three containers on the
  mounted volume. The sweep takes the least recently measured games first, so
  the 120 came last: pass 61 recorded all of them back to `up_to_date` by
  2026-12-18 22:22 UTC, about 38 hours after the restart. Six other games, first
  measured during the incident as `not_downloaded`, were re-measured `up_to_date`
  by a new-games check.
- **Documentation:** `docs/deploy/live-configuration.md` gains section 2.6 (the
  setting, how to recognise the failure, the check to run after a NAS boot, the
  rollback), a row in the section 5 quick reference and an entry in the section 6
  backup list.
- **Known gap, not fixed here:** `/api/v1/health` reported
  `cache_volume_mounted: true` throughout, because with the agent enabled the
  field means only that the agent is reachable (issue #404).

### Added — an uncommanded cache eviction makes the orchestrator re-check the whole library (Feature 32) — 2026-11-24

Feature B of the New - Not Cached design (section 3b; Karl's P2 and N1). Before
this, an eviction turned Kuma 220 DOWN and sent an email, but the cache status of
every game measured before it stayed as it was until the weekly Wednesday sweep
happened to reach each one.
- **Added: cache-catcher records its eviction alerts.** Each *sent* eviction alert
  (not a cooldown-suppressed one, not `mode000`, never a commanded purge) appends
  one JSON line to `/events/eviction-events.jsonl`. The new module
  `tools/cache_catcher/eviction_events.py` writes it after the email and the Kuma
  push, and a write failure is logged and swallowed, never raised.
- **Added: agent `GET /v1/cache/eviction-events?since=`.** It reads
  `eviction_events_path` (default `/cache-events/eviction-events.jsonl`, on a
  read-only mount). A missing file means no events. A missing directory (the volume
  is not mounted) is a 503, so it can never look like "no evictions". Malformed,
  partial or non-ISO lines are skipped, and the response holds at most the newest
  1,000 events. cache-catcher logs `EVENTS <path>: writable|MISSING|READ-ONLY` at
  startup.
- **Added: control-plane `EvictionWatch`.** It polls every `eviction_poll_sec`
  (300; `0` turns it off; otherwise at least 60).
  - A new event restarts the sweep pass, so every game measured before the
    eviction is measured again, and queues a sweep (`source='trigger'`). The
    boundary is the earlier of the event time and now, plus 20 min, which covers
    the rest of the burst (cache-catcher's 15-min alert cooldown) and a NAS clock
    running ahead. An unparseable time falls back to now.
  - A Wednesday cron sweep that dedups against a forced sweep promotes it to
    `source='scheduler'`, so the sweep monitor (180) still sees the schedule run.
  - The watch does not chain while the latest sweep failed within the measurement
    breaker's window.
  - While that forced pass is unfinished, a poll that finds no sweep queued or
    running queues the next one.
  - Running only when sweeps are enabled and an agent is configured.
- **Data Model: migration 0020.** `sweep_pass` gains `forced` (0/1) and
  `last_eviction_ts`, the newest event acted on, so a restart never acts twice.
  `restart_pass()` stores the boundary in `CURRENT_TIMESTAMP` format, which is
  what `last_measure_attempt_at` is compared against. `complete_pass()` clears
  `forced`.
- **Infrastructure:** a new NAS volume `cache-catcher-events`, mounted read-write
  in cache-catcher and read-only in the agent. See
  `docs/deploy/live-configuration.md`.
- **Monitoring:** no new monitor. Kuma 220 already alerts on the eviction itself.
  Forced sweeps are `trigger`-sourced and push the scheduler-only sweep monitor (180)
  only when a cron slot promotes them, so a dead scheduler stays visible. The forced
  pass shows in the `eviction_watch.*` and `sweep.*` logs and in
  `sweep_pass.forced`.
- **Changed (monitoring): Kuma 298 and 299 go from about 7 h to a 13 h heartbeat
  interval** (Karl's K1, applied at deploy). A forced pass holds the job queue for
  about 5.5 h per sweep, so a 6-hourly new-games check could miss a 7 h window with
  nothing wrong. The trade-off is that a stalled check scheduler is noticed about
  6 h later.
- **Changed from the design:**
  - The design had a partially finished sweep queue its own successor. That cannot
    work: its own row is still `running` and the in-flight index drops the insert.
    The watch does the chaining instead.
  - The acted-on timestamp lives in `sweep_pass`, not in a new table.

### Added — "New - Not Cached": a recently bought game is measured within hours and an uncached one raises an alert (Feature 31) — 2026-11-21

A game bought on 2026-11-19 showed Unknown until the weekly Wednesday sweep reached
it, even after SteamPrefill had downloaded it. Orchestrator side of the feature
(Feature A); Game_shelf's label and filter are a separate repository and PR.
Feature B (the full re-check after a cache eviction, design section 3b) is **not
built**.
- **Added: job kind `new_games_check`.** It first runs the Steam library sync
  (a failure is logged and the check goes on), then measures each game in the check
  set one at a time through `validate_one_game`, so cache status is still written
  only by `record_measurement`. The check set is owned Steam and Epic games first
  seen within `new_game_window_days` (7), with status `unknown`, `not_downloaded`
  or `validation_failed`, that are not blocked and not excluded. A run the
  scheduler started then also re-measures every game currently overdue as
  `not cached` (skipping any the check set just measured), so fixing a download
  clears the alert at the next scheduled check, at most 6 h later; trigger, API and
  CLI runs do not.
- **Added: the overdue set.** A new game is overdue when it is still not cached
  after the 7-day window (`pending_update` counts as cached), or still `unknown`
  `new_game_unknown_alert_hours` (48) after it was first seen. Games with no
  `first_seen_at` are never overdue. It has no time-out; blocking or excluding the
  game clears it (ADR-0021).
- **Added: three ways to start a check.** A cron (`new_games_check_cron`,
  `30 2,8,14,20 * * *` UTC); `SteamDownloadWatch`, which polls the agent's
  `GET /v1/steam/downloaded-state` every `steam_download_poll_sec` (600; 0
  disables it) and enqueues a check with `source='trigger'` when entries are
  added (the first poll, about 10 min after start, only records the baseline; an
  agent error or an empty answer keeps it, and so does a poll whose enqueue was
  deduped or failed, so the next poll re-tries; the poller runs only when
  `new_games_check_enabled` is on, and `steam_download_poll_sec` must be 0 or at
  least 60); and `POST /api/v1/new-games-check`, which returns
  202 `{job_id, queued}` with `source='api'`.
- **Added: `orchestrator-cli cache check-new`.** Calls that endpoint and reports
  queued, or already in flight.
- **Added: `first_seen_at` and `is_new` on `GameResponse`.** `is_new` is true when
  the game was first seen within the window and is neither blocked nor excluded.
  The orchestrator owns the 7; Game_shelf does not duplicate it.

### Data Model — migration 0019: `games.first_seen_at`, job kind `new_games_check`, job source `trigger` — 2026-11-21

- `games.first_seen_at TEXT NULL` (UTC `YYYY-MM-DDTHH:MM:SSZ`). Library sync stamps
  it on INSERT only, never on the conflict path. Rows that exist at migration time
  keep NULL, so the existing library never turns "new" (ADR-0020); no backfill.
- `jobs` is rebuilt (the 0014 recipe) so its CHECK lists `kind='new_games_check'`
  and `source='trigger'`, and `idx_jobs_new_games_check_inflight` dedups a check
  already queued or running. `JobResponse.kind` and `.source` and the CLI `_KINDS`
  list are widened to match.
- Rollback: restore the pre-migration DB backup; there are no down-migrations.

### Changed — a new Epic purchase becomes eligible for scheduled Epic prefill within hours, not up to a week — 2026-11-21

Scheduled Epic prefill downloads only measured games
(`status_measured_at IS NOT NULL`), and until now only the weekly sweep measured a
new Epic purchase. The new-games check measures it at the next 02:30, 08:30,
14:30 or 20:30 UTC run, so it can be downloaded by the next scheduled prefill after
that. This is intended (Karl, 2026-11-12: a purchase should be cached within about
12 hours). The download code is unchanged.

### Infrastructure — two new Uptime Kuma push monitors and their environment variables (deploy step) — 2026-11-21

- `job:orch-new-games-check`, env `ORCH_KUMA_PUSH_NEW_GAMES`: liveness only. The
  scheduler pushes it when a scheduled run finishes (the normal job heartbeat, so a
  trigger or manual run cannot mask a dead scheduler). When the cron fires while a
  trigger or API check holds the single in-flight slot, the cron promotes that row
  to `source='scheduler'` and the worker re-reads `source` before the heartbeat, so
  the run still counts as the scheduled one.
- `orch:new-games-overdue`, env `ORCH_KUMA_PUSH_NEW_GAMES_OVERDUE`: DOWN while any
  game is overdue, naming it, UP otherwise. Pushed on every scheduler and trigger
  run, including one that fails on a tripped circuit breaker; CLI and API runs
  never push it.
- Both are push monitors in group 119, bound to notification 3, with a heartbeat
  interval of about 7 h. They are separate so "the check stopped" is
  distinguishable from "a game is overdue". Unset, a variable disables its push.
- New settings: `new_game_window_days`, `new_game_unknown_alert_hours`,
  `new_games_check_enabled`, `new_games_check_cron`, `steam_download_poll_sec`.
  See `docs/deploy/live-configuration.md`.

### Documentation — Feature 31, ADR-0020 and ADR-0021 — 2026-11-21

FEATURES.md, PROJECT_BIBLE.md, `docs/deploy/live-configuration.md`, and two ADRs:
first-seen time, not purchase date, defines "new"; the overdue alert never times
out.
- **Known gap (S1).** A Steam purchase SteamPrefill never starts has no
  orchestrator row, so it never shows "New - Not Cached" and never alerts. Closing
  it needs Game_shelf as an ownership source (ADR-0016, ADR-0018, both Proposed).
  Tracked in #392.

### Fixed — a large Steam game is no longer impossible to measure on its first validate (#390) — 2026-11-13

The Talos Principle 2 and Street Fighter 6 stayed `unknown` through a weekly
sweep and two hand-run validates, all with `AgentError: agent unreachable:
ReadTimeout`. The validate read budget is `300 s + chunks / 40 per s`, using the
game's last `chunks_total > 0` from `validation_history`.
- A never-validated game has no such row, so it got the bare 300 s.
- A large game times out, and the timeout fires before any history row is
  written.
- So the game never gained a size, and the budget never grew. This is the same
  self-locking shape as #308.

- **Added: agent `GET /v1/steam/chunk-count/{app_id}`.** It returns how many
  chunks a validate of the app would stat. It uses the same `_steam_chunk_paths()`
  enumeration as `/v1/steam/validate`, so shared-redist depots are skipped the
  same way, and it returns 0 without a manifest. It sits behind the agent's
  existing bearer and source-IP middleware.
- **Fixed: `validator/disk_stat.py`.** Every Steam validate asks the agent for
  that count, through `AgentClient.steam_chunk_count`. It sizes the timeout from
  `max(history, count)`.
  - **Why every validate, not only the first (review finding 1, Karl's ruling):**
    a stored `chunks_total` counts only depots with files present, while
    validate stats them all.
  - **Toxic Commando PTS** recorded 14 chunks for an old build against 61,125
    now statted. It has been stuck since 2026-10-13 by the same trap.
  - **Mafia** recorded 11,140 against 88,331, about 7 s from the cliff.
  - A failed count call surfaces as an agent error rather than falling back to a
    size that is the trap.
- **Hardened: the count call** (review finding 2).
  - It has an explicit 300 s read timeout instead of the 30 s default; counting
    ARK took 18 s under load.
  - The agent runs the enumeration with `asyncio.to_thread`, so it no longer
    stalls the agent's event loop.
  - `app_id` must be ≥ 0, so a negative id returns 422.
- **Fixed: #380's sweep start gate** (review finding 3, Karl's ruling). A
  never-measured Steam game with no history and no size (2,481 of 2,581 Steam
  rows have none) was costed at 0 s, while its validate may now run 300 s +
  chunks/40. It is now costed by the agent's count × 10.3 ms. If the count
  fails, it is logged and the game is admitted, and its validate surfaces the
  error.
- **Deploy order (review finding 4):** **agent first, then control plane.** Roll
  back the other way. A control plane with #390 against an agent without it gets
  404 on every Steam validate.
- **Tests:**
  - agent endpoint: the count equals validate's `chunks_total` for one depot, and
    exceeds it when a depot is statted then excluded; 0 without a manifest; 401
    without the bearer; 422 for a negative id; runs off the event loop;
  - client: one GET, with a read timeout of at least 300 s;
  - `disk_stat`:
    - the first validate is sized by the count;
    - a stale small history is overruled by the count;
    - a larger history is kept;
    - a count failure surfaces;
  - sweep: a never-measured Steam game is costed by the count;
  - mutant (history wins over a larger count): caught;
  - five existing test fakes gained a `steam_chunk_count` returning 0, which is
    behavior-neutral.

### Fixed — newly purchased Epic games are cached again (#388) — 2026-11-12

New Epic purchases sat at `status='unknown'` for good: 12 owned games on
2026-11-12, after 421 validations between them, and no Epic prefill job in 30
days. It was a deadlock:
- An Epic manifest is stored only by a prefill.
- Validating a game without one returned `error/no_manifest`, which writes no
  cache truth.
- Scheduled prefill takes only games *measured* absent (#305).

- **Fixed: `validator/disk_stat.py::_validate_epic_game`.**
  - A game never prefilled (`last_prefilled_at IS NULL`) with no manifest now
    validates as `missing` (reason `never_prefilled`). It becomes
    `not_downloaded` with `status_measured_at` set, so scheduled prefill takes it.
  - **Only for games scheduled prefill can take:** the same block-list and
    `exclude` filters as `scheduler/jobs.py`. Otherwise it stays `no_manifest`.
    Without that, 27 live rows would flip, not 8: the 15 retired to `blocked` by
    migration 0018 (undoing it, and counted twice on Game_shelf's "Not cached"
    tile) and 4 excluded games given a label nothing can correct.
  - A prefilled game with no manifest is still an error. That means something
    broke and must not trigger a download.
  - `unknown → not_downloaded` is upward, so the circuit breaker ignores it.
  - **Live effect:** of the 12 stuck games, the 8 that are eligible are queued
    for prefill once measured. They are 3 Train Sim World 7 routes, Mechabellum,
    Cardpocalypse, System Shock 2 25th, and the two FINAL FANTASY VII titles. A
    game the Epic launcher already pulled through lancache may be served from
    cache; that depends on the CDN identifier matching, and is unverified.
- **Tests:**
  - `tests/jobs/test_epic_never_prefilled.py` covers the chain end to end
    (validate, then measurement, then scheduled prefill), plus the block-listed,
    excluded and `allow`-override cases.
  - `tests/validator/test_disk_stat.py` has two cases.
  - Mutants caught: dropping the `last_prefilled_at` condition, and dropping the
    `mode = 'exclude'` filter.
- **Added: auto-block after 10 consecutive manifest 4xx (review finding 1).**
  - **Why:** once measured `not_downloaded`, a game Epic will not serve would be
    retried by every scheduled prefill, 4 times a day, forever. The Ouroboros
    King did this 34 times in 9 days in July, until block-listed by hand.
  - **What:** `jobs/handlers/prefill.py` now adds the game to `block_list`
    (source `api`, reason naming #388) when this failure and the game's previous
    9 prefill jobs are all manifest API or manifest download HTTP 4xx.
  - **What doesn't count:** 401 (auth refresh) and 429 (rate limit) are
    transient. A success or any other error breaks the streak.
  - **Undo:** `orchestrator-cli game unblock <id>`.
  - **Tests:** `tests/jobs/test_epic_auto_block.py` (6 tests). Mutants caught: a
    threshold of 9, and 429 counted.
- **Residual risk, recorded on #388 (review finding 3):** a bulk DB event that
  leaves many manifestless, never-prefilled Epic rows would let them be
  prefilled without a disk measurement.

### Fixed — a sweep no longer starts a game it cannot finish before the cap, and a cap-hit no longer costs the next sweep (#380) — 2026-11-01

Sweep 47123 (2026-10-31 03:00 UTC) failed with `job exceeded max runtime of
21600.0s (cancelled)`. The #311 deadline stops games *starting* 30 min before the
cap, but ARK (369,317 chunks) started 5m52s before that line. Its validation
outlasted the 35m52s that remained. Single validations had grown to ~70 min
(Atomic Heart 69.5, ARK 65.5, Diablo IV 63.5). The cap also equalled the 6 h
sweep interval, so the cancel landed on the next trigger. Its dedup check still
saw 47123 running and skipped the 09:00 sweep.

- **Fixed: a size gate in `jobs/handlers/sweep.py`.**
  - A game starts only if 1.25 × its expected validation fits before the hard
    cap, with a 120 s buffer.
  - The expectation is the **largest** of three figures:
    - its **worst** non-error run in the last 30 days. Its last run is not
      enough: ARK ranged 7.6–65.5 min across 23 runs;
    - its chunk count × 10.3 ms, the p95 per-chunk time of cached runs. This
      covers a quick run made while the game was absent from the cache;
    - its size ÷ 61 MB/s, the slowest 5% of large-game runs since 2026-10-01.
      Only 100 of 2,566 Steam rows carry a size.
  - Error runs (`chunks_total = 0`) are excluded. They measured nothing and can
    take a second, which would otherwise override the size (as in #308).
  - A deferred game is logged `sweep.game_deferred` and left unstamped, so the
    next run takes it first.
  - A scheduled sweep that defers games reports `pass N partial` and succeeds. A
    `full` (validate-all) run still reports `full sweep: N games`.
  - The estimate is capped at `budget − max(margin, 240 s)`. A game costed above
    a whole run therefore still starts at the beginning of one, even with a
    small margin.
  - The hard line is measured from the handler's first statement, so the
    validator self-test (an agent RPC) and the candidate reads count, as they do
    for the worker's timer.
- **Changed: `job_max_runtime_sec` default 21600 → 21300** (5 h 55 min).
  - A sweep picked up at its trigger now ends before the next :00 trigger. A
    sweep picked up late, for example behind Tuesday's fetch_manifests, can
    still reach the next trigger, because the cap counts from pickup.
  - It applies to every job kind; no other kind is known to approach 6 h.
  - The sweep's own deadline moves 5 min earlier with it.
- **Tests:**
  - `tests/jobs/test_sweep_size_gate.py` (11 tests) uses a driven clock and the
    same budget and margin, so only the size gate decides. It covers:
    - history alone;
    - the 30-day window;
    - error rows;
    - the chunk floor;
    - a small margin;
    - the line counting from the handler's start;
    - the estimate cap;
    - no budget.
  - `tests/core/test_settings.py` checks the default cap ends at least a minute
    before the next sweep, using the interval derived from the default cron.
  - Mutants each caught by at least one test: no estimate cap, no budget guard,
    an empty history query, the window inverted to +30 days, and the window
    widened to 365 days.
  - The candidate-SQL spy in `tests/jobs/test_sweep_handler.py` now records only
    reads of `games`.
- **Review:** one adversarial review raised 5 findings, all reproduced and fixed
  here:
  - error rows overriding the size;
  - the buffer allowing a permanent no-op with a small margin;
  - the history half untested;
  - the line measured after the self-test;
  - stale docs.
- **Documentation:**
  - `docs/deploy/live-configuration.md`, the `settings.py` margin comment and
    `README.md` no longer advise raising the margin for large titles, and give
    the new cap.
  - The stale 6 h figures in `agent_client.py` and the sweep comments are
    corrected.

### Documentation — the live validation sweep runs one day a week — 2026-11-08

- **Documentation: `docs/deploy/live-configuration.md`** records the new live
  setting `ORCH_VALIDATION_SWEEP_CRON=0 3,9,15,21 * * wed` in
  `/root/orch-lxc.env` (LXC 1105).
  - **Why:** at four runs a day, the sweep kept the NAS cache array busy about
    21 h of every 24, and passes 45 and 46 found nothing.
  - **The cost:** a lost game is now typically noticed 7–8 days later (up to
    about 2 weeks for games checked late on a Wednesday), not about 1 day.
- **Infrastructure: Kuma 180's interval went from 43200 to 691200 s** to match
  the new schedule.
- The same doc corrects the pass length (about 25 h across 4–5 runs; it was
  ~12.5 h when #311 landed).
- No code changed. The default in `settings.py` stays four runs a day.

### Security — certifi trusted emSign roots with compromised intermediate keys (PYSEC-2026-4320) — 2026-10-25

The CI dependency audit began failing on `main`'s pins with two newly disclosed advisories. It surfaced on PR #377, whose diff touches no requirements file.

- **Security: `certifi` 2026.2.25 → 2026.10.23** in both lockfiles.
  - **PYSEC-2026-4320** (alias GHSA-6q48-6c7w-9gw2): *"certifi bundles emSign root CAs with compromised intermediate CA keys"*, fixed in 2026.10.19.
  - `certifi` is transitive via `httpx`, and it is the trust store for the orchestrator's HTTPS calls. Those include Epic's OAuth token, library, launcher and catalog services (`core/settings.py`) and the Steam store API (`platform/steam/store.py`). So until the fix is deployed, a certificate chaining to a compromised intermediate would be accepted on those calls.
  - **The running images on both hosts still carry 2026.2.25.** The fix reaches production only when both planes are rebuilt and redeployed.
- **Infrastructure: `setuptools` 84.0.0 → 84.2.1** in `requirements-dev.txt` only, for **GHSA-xmj3-9gf7-h52w** (LOW): a Windows path escape via `namespace_packages.txt` during legacy wheel installation. It is not shipped at runtime, and it does not apply on Linux or macOS.
- **Infrastructure: fixed by recompiling,** as with `anyio` (#349): `pip-compile --upgrade-package certifi` on both lockfiles, and `--upgrade-package setuptools` on the dev file with `--allow-unsafe` kept, so the `pip` and `setuptools` pins survive. No other pin moved.

### Documentation — the Bible described a Steam login, CLI commands, an API envelope and container hardening that do not exist — 2026-10-16

- **`PROJECT_BIBLE.md` §3.1, §3.2, §3.3, §3.4 rewritten.** They still described
  ADR-0001's single process with a gevent `steam-next` thread and "no sidecars".
  That design was replaced by the control-plane/agent split in PRs #174–#199, and
  the Steam worker was deleted (ADR-0013). Nothing in `src/` imports `steam-next`
  or `gevent`. The sections now record:
  - the two processes and the single job worker;
  - SteamPrefill and the one-login manifest helper (ADR-0019) as the only
    components that hold a Steam login, plus the session-free Steam code that
    still runs in the control plane;
  - the ADRs actually issued up to 0019, and what became of the six that were
    scheduled at Phase 1 and never written;
  - the pinned stack, which now includes the .NET helper.
- **`PROJECT_BIBLE.md` §3.5 and §7.3 no longer claim hardening that is not live.**
  `docker inspect` on LXC 1105 shows a writable root filesystem, no dropped
  capabilities, no `no-new-privileges`, and the token supplied as the `ORCH_TOKEN`
  env var rather than a secret file. Only non-root holds. Tracked in #374. The
  token-rotation steps now name the real files on both hosts. §10.5 and §11.1
  still state the original target and are not edited here; #374 records them.
- **`PROJECT_BIBLE.md` §5.1 records migration 0018** and corrects:
  - the table count, from eight entity tables to eleven;
  - the list of `jobs` kinds;
  - the migrations that created `prefill_exclusions` and `steam_app_info`.
- **`PROJECT_BIBLE.md` §7.2 no longer documents `orchestrator-cli auth steam`.**
  The section now names the components that hold Steam sessions and the helper's
  exit codes and `login` renewal path. The Epic rules no longer claim things the
  code does not do:
  - an access token is not persisted;
  - no hashed token is logged;
  - there is no startup check of session-file modes.
- **`PROJECT_BIBLE.md` §9 matches the code.**
  - The CLI table is taken from `orchestrator-cli --help`. `auth steam` and
    `db rollback` are gone, and `cache`, `selection`, `game list`, `game purge`
    and `status` are added.
  - Exit codes 4 and 130 are noted as not implemented, and exit 2 also covers
    Click's usage errors.
  - Output uses `✓`/`⚠`/`✗` glyphs, not `[OK]`/`[ERROR]`.
  - The REST surface is 25 routes, not 12, and `/api/v1/stats` does not exist.
  - Mutations return plain shapes such as `{"job_id": N}`; the DQ6
    `{"ok","job_id","message"}` envelope promised to Game_shelf was never built.
  - Unknown fields return 400, not 422.
  - The docs pages are loopback-only and exempt from the bearer.
  - The status page's real polling endpoints are listed.
  - The CORS variable is `ORCH_CORS_ORIGINS`.
- **`FEATURES.md` Features 28 and 29** no longer read "pending live
  verification". Both were verified live: on 2026-09-19 and 2026-09-23.
- **UAT 18 triage, B4 row:** records homelab's confirmation that the auto-update
  idle guard is installed and proven, plus the two follow-ups homelab owns.

### Fixed — Steam manifest helper re-sends depot-key requests Steam drops (#369); cron weekdays must be named (UAT 18 B3) — 2026-10-16

- **Root cause (B1, SEV-2).** Steam silently drops about 1% of
  `ClientGetDepotDecryptionKey` requests: in an instrumented run 20 of 1,988 got no
  answer within 55 s, while answered ones took 100 ms at p50 and 224 ms at most, so
  a dropped request is dropped, not slow. `GetDepotKeyAsync` made one attempt,
  SteamKit2's ~10 s job timeout became a `SteamRequestException`, and `FetchRunner`
  failed the whole app. Apps need about 12 key requests each (app 24010 needs
  1,184). At 1% dropped per request, the share of apps with at least one drop is
  1 - 0.99^12 = 11.4% for a 12-request app; measured, 148 of 1,212 apps (12.2%)
  failed, and the weekly run hit 13.5%, above the 7% alarm.
- **Fix.** New `RequestRetry` (`tools/steam_manifest_helper`) sends the request up
  to 3 times, retrying only a `SteamRequestException`; `SessionLostException` and
  every other exception propagate at once, and there is no delay because the job
  timeout already spaces the attempts. `MapDepotKey` stays outside the retry, so an
  explicit `EResult` refusal is never re-sent. In a scratch build a re-sent request
  was answered on the second attempt every time (2 of 2, about 0.5 s) and 145 of 148
  previously failing apps succeeded. xUnit +5 (60 to 65); a source guard in
  `tests/test_steam_helper_source_guards.py` pins the call shape.
- **Cron weekday (UAT 18 B3, SEV-3).** APScheduler 3.x counts 0 as Monday, so
  `fetch_manifests_cron = "0 5 * * 1"` fired on Tuesday while the docs said Monday.
  Karl kept Tuesday: the default is now `"0 5 * * tue"` (Tuesday 05:00 UTC, Monday
  23:00 MDT; behaviour unchanged), and `validation_sweep_cron`,
  `scheduled_prefill_cron` and `fetch_manifests_cron` now reject a day-of-week field
  containing any digit (`1`, `0-4`, `*/2`, `mon,3`) with a message that says to use
  day names (`mon`..`sun`). `*` and names, including ranges like `mon-fri`, are
  accepted. The `SchedulerManager`
  constructor default matches.
- **Docs (B2, SEV-3).** The fetch-ratio alarm is Kuma **182**
  (`job:orch-fetch-manifests`); 176 is `job:steam-prefill`. The 2026-10-08 entry
  below and the 7% security audit named 176 and are corrected, and the docs that
  called the weekly fetch "Monday" now say Tuesday 05:00 UTC (Monday 23:00 MDT).
- **Not done here.** DepotDownloader parity for skipping unowned depots (the licence
  gate) is filed as a separate issue, #371.

### Changed — the weekly manifest-fetch alarm goes red above 7% failed, not 10% (#361) — 2026-10-08

- **Measured rate.** The first live run of the one-login helper (job 46856,
  2026-10-08 14:21-15:51 UTC) logged `apps=1211 fetched=257 skipped=3000 failed=59
  not_attempted=0 helper_exit=0 logons=1`, a failure rate of 4.9% (59/1211).
  Failures by kind: 47 `error`, 11 `no_depots`, 1 `not_owned`.
- **Decision.** Karl lowered the `fetch_manifests_max_failure_ratio` default from
  0.10 to 0.07 on 2026-10-08, so Kuma 182 (`job:orch-fetch-manifests`) goes DOWN above 7% (85 of 1211 or more;
  84 of 1211 is still UP). Boundary tests pin both sides.
- **Recurring cause.** 26 of the 47 `error` failures are depot-key timeouts, tracked
  in issue #369, the largest single source of recurring failures.

### Changed — the weekly Steam manifest fetch logs in once, not 1,211 times (#361) — 2026-10-07

- **Root cause: one Steam login per game, and a back-off that never ran.**
  `fetch_manifests` started a DepotDownloader process per app (1,211 logins in a
  run), holding the Steam account in a rate limit for hours and refusing the
  06:00 MDT SteamPrefill run on three Mondays. The #228 back-off read `stderr`
  while DepotDownloader writes to `stdout`: **0** `transient_retry` events across
  729 failures on 2026-10-06.
- **A new helper logs in once** (`tools/steam_manifest_helper/`, C#, SteamKit2
  3.4.0, MIT). It imports the token DepotDownloader already saved, fetches every
  app's manifests in that one session, waits 60 s and reconnects at most once on
  a drop, and reports one JSON line per app.
- **Python calls the helper once per run** and keeps choosing games, parsing
  manifests and writing `.shas`. `fetch_all()` and `FetchResult` are unchanged.
- **Apps the helper never reports are now counted as failed**
  (`manifest_fetch.app_unreported`). A run that reports none fails the job;
  partial failures turn the heartbeat red past `fetch_manifests_max_failure_ratio`.
- **`fetch_manifests_max_failure_ratio` drops from 0.75 to 0.10** (Karl,
  2026-10-07). 0.75 sat above DepotDownloader's ~0.59 steady state, which was the
  rate limit #361 removes, so 0.75 would have read UP at 74% failed. The Task 1
  spike's 100-app sample would score about 1-2% under production rules, on a
  sample biased toward clean apps; Karl set 10% on 2026-10-07 and re-checks it
  against the first live run.
- **What is logged on a failure depends on how the helper ended.** A non-zero
  exit or a missing summary logs `manifest_fetch.helper_failed` (exit code,
  `helper_outcome`, `logons`, the summary's reason when there is one, and the
  stderr tail). A timeout prints no summary: it logs
  `manifest_fetch.helper_timed_out` with the stderr tail. A helper that never
  starts logs only `manifest_fetch.run_aborted`.
- **Final-review fixes before the first deploy:**
  - A timeout no longer discards finished work: the `ok` apps reported before the
    kill are archived, then the run raises.
  - The CM connection is tried up to 3 times (5 s, then 15 s apart) before the
    single logon, which is never retried. A connect that never succeeds, or a
    logon Steam never answers, now reads "could not reach Steam" instead of a
    login refusal.
  - Every summary carries `logons`; the agent logs it in `manifest_fetch.done`, so
    the live one-login check reads `"logons": 1` there.
  - The summary's session status is logged as `helper_outcome`: the live logger
    redacted any key containing "session", so it always read `<redacted>`.
  - No longer green with nothing archived: an empty selection skips the helper,
    logs a `manifest_fetch.no_apps` warning and returns `FetchResult(0, 0, 0, 0)`,
    which still reports UP because `summarise_tally` treats apps=0 as ok; a
    `not_attempted` line after a clean exit
    counts as failed; a manifest that parses to no SHA is still skipped (zero-chunk
    depots are real: 49 empty `.shas` live) but now warns
    (`manifest_fetch.empty_manifest`), and a run in which every manifest parses
    empty raises as parser or format drift (`manifest_fetch.all_manifests_empty`).
  - An app id that does not fit a uint32 is dropped and counted as failed
    (`manifest_fetch.app_id_out_of_range`) instead of failing the whole run.
  - The helper's catch-all prints the exception type and a fixed text, never the
    exception's message, which can carry a URL.
- **DepotDownloader is removed** from the image, along with the
  `manifest_fetch_delay_sec`, `manifest_fetch_max_retries` and
  `manifest_fetch_retry_backoff_sec` settings. `depotdownloader_binary` becomes
  `steam_manifest_helper_binary`, and a new `manifest_fetch_timeout_sec`
  (`ORCH_MANIFEST_FETCH_TIMEOUT_SEC`, default 7200 s) bounds one helper run.
- **A new `login` command renews the session** (`SteamManifestHelper login
  --username <name> --session-dir <dir>`, needs a TTY and approval in the Steam
  app). It is the only way to renew once DepotDownloader is gone; a rejected token
  fails the run loudly and names it. See `docs/deploy/INSTALL.md`.
- **CI's amd64 image limit is now 275 MiB** (was 250): the image is about
  254 MiB with the 86 MiB self-contained helper in place of the 75 MiB
  DepotDownloader. The image build runs the helper's tests and fails if it finds
  no tests.
- **Rollback is by image tag, not a switch:** `docker tag orchestrator:dpa-pre-361
  orchestrator:dpa`, then recreate the agent in an inter-sweep gap, syncing
  `orchestrator-manifests` first as `docs/deploy/INSTALL.md` §6 requires.
- Not deployed yet. Security audit:
  `docs/security-audits/steam-manifest-helper-security-audit.md`. ADR 0019.

### Fixed — the cache-index alarm can no longer read healthy with no room (#363) — 2026-10-06

- **A ceiling of zero is now an answer, not an unknown.** `effective_capacity()`
  filtered ceilings by truthiness, so a RAM ceiling of exactly 0 was dropped and
  the alarm measured against the 80M zone instead: roughly 44% used, **up**,
  when the host could hold no keys at all. That is the false-healthy direction
  the alarm was built to rule out.
- A non-positive ceiling now reads `OVER FLOOR ... so no room; check
  RAM_BUDGET_BYTES` instead of dividing by it. It is only reachable through a
  `RAM_BUDGET_BYTES` of zero, a negative number, or less than one key's size:
  an operator typo, so no live reading was ever affected.
- **A budget of 0 is now "no room" too.** The first version of this fix kept a
  ceiling of 0, but `ram_capacity_keys()` still turned a budget of 0, the
  likeliest typo, into "unknown" before that code ever saw it, so it still read
  healthy. The pre-merge adversarial review caught it. A new end-to-end test
  follows `RAM_BUDGET_BYTES=0` from the env file to a DOWN push, because the
  unit tests had skipped the step where the bug lived.
- Found by the UAT 17 exploratory agent on 2026-09-21, and filed at UAT 17
  consolidation on 2026-10-06.

### Fixed — the cache-index alarm can no longer crash on a bad message (#362) — 2026-10-06

- **`kuma.push()` now keeps its "Never raises" promise for every input.**
  `len(msg)` and `url.strip()` both ran outside the `try`, so a `None` message or
  a non-string URL raised. No caller passes either today. But inside `alert()`
  the exception would reach the fanotify loop and kill the guard.
- A `None` or non-string message now sends as text, because a heartbeat with an
  odd message is still a heartbeat. A message that cannot be rendered at all
  reports undelivered. A mutation test confirms that test fails if rendering
  moves back outside the `try`.
- Found by the UAT 17 exploratory agent on 2026-09-21, and filed at UAT 17
  consolidation on 2026-10-06.

### Fixed — a corrupted history can no longer make the cache-index alarm read healthy (#355) — 2026-09-22

- **SEV-1.** `float("nan")` succeeds, so `read_history()`, which caught only
  `ValueError`, admitted a corrupted row of `/log/key_budget.csv` as a
  measurement. Every IEEE 754 comparison against NaN is False, so it fell past
  every guard in `project_days_to()` and `verdict()` and the alarm reported
  **up**. The only outward sign was the garbled message `nand to floor`. A false
  all-clear in the alarm built because the 2026-07-31 mass deletion was an
  absent signal read as a quiet one.
- Guarded in both places, because either alone leaves a gap.
  `read_history()` now skips non-finite fields as it already skipped malformed
  ones. `project_days_to()` returns `None` for any non-finite input or result,
  making NaN the fourth "unknowable" case beside too few points, flat and
  shrinking.
- Added `tests/tools/test_key_budget_probe.py`, the probe's first tests. The plan
  had argued it needed none because its decisions lived in `key_budget.py`.
  But input validation is a decision, and it lived in the untested file.
- Found by the UAT 17 exploratory agent. Merged in PR #356; deployed to the NAS
  2026-09-23. This entry was missed at the time and added 2026-10-06.

### Data Model — migration 0018 retires a status no code can produce or clear — 2026-09-21

- **19 owned games carried `status='failed'` permanently (#316).** No module
  writes `'failed'` any more — `grep` finds it only in comments — and 0015's
  repair predicate required a `last_validated_at` these rows do not have, so it
  passed them by. They *are* re-attempted daily, but every attempt errors, which
  correctly takes the attempt-only path and writes no cache truth. The label
  therefore survived forever. UAT 15 judged the display acceptable, which is why
  it sat open; acceptable-to-look-at is not the same as true.
- **Migrated to `'blocked'`, not `'unknown'`.** Both are legal in the 0001 CHECK
  constraint. `'unknown'` means "not established yet" — a state the sweep exists
  to resolve, which would imply pending work forever. `'blocked'` means "we are
  not going to fetch this", which is the operational truth: these rows are
  already excluded from prefill, so the status finally matches the behaviour.
- **The operator's instruction was conditional** — migrate only if they genuinely
  cannot be downloaded — so it was verified live first. It holds by two different
  mechanisms: 15 Epic rows are refused by Epic's own manifest API (HTTP 4xx, and
  the titles explain it — EA App products, a mobile SKU, a delisted game), and 4
  Steam rows are absent from SteamPrefill's 1192-app selection so no manifest can
  ever land, three of those four being tools rather than games.
- **`commanded = 1` on every audit row.** 19 downward transitions arriving in one
  instant would otherwise sit in the circuit breaker's rolling window at 76% of
  its default threshold of 25 — a maintenance migration able to halt cache-truth
  writes library-wide. That is precisely what #310/0016 added the flag for.
  `downward` is recorded honestly as 1; the commanded flag, not a falsified
  direction, is what excludes it.
- **Not predicated on `status_measured_at`,** even though all 19 rows have it
  NULL. Filtering on a column these rows happen to lack is the exact mistake
  0015's repair made. Ownership is likewise not filtered — a row skipped for
  being unowned would become a fresh instance of this bug when library_sync
  re-owned it. `status_measured_at` stays NULL and `last_error` is preserved:
  `'blocked'` is a policy decision, not a cache observation.
- 8 tests. Full suite **1993 passed, 3 deselected**.


### Documentation — the architecture doc described a system that no longer existed — 2026-09-19

- **`PROJECT_BIBLE.md` §3.5 rewritten.** It still described the pre-re-architecture
  single-container stack on the DXP4800 alongside lancache — the design replaced
  by the two-host control/data-plane split across PRs #174–#199. The Bible was
  not updated at the time, so for roughly two months the governing architecture
  document described a deployment that did not exist. Now records the real
  topology and the four operational consequences that bite: the agent must run
  as uid 0, it is unreachable from its own host, a container recreate reaps a
  running sweep, and `cache-catcher` is the exception that needs no window.
- **`PROJECT_BIBLE.md` §8.5 amended and §8.7 added.** §8.5 said "no external
  observability stack", which Uptime Kuma now contradicts. Amended rather than
  deleted: the rule still holds for *metrics* stacks, and the reason it changed
  is that several failures proved undetectable from inside the application,
  because the thing that failed was the thing that would have reported it. §8.7
  documents the keys_zone alarm and the four decision rules that carry it.
- **`README.md` corrected.** It told every reader the service was "built and
  tested but not yet packaged for production install" and that deployment was a
  future phase. It has been live across two hosts since 2026-08. Replaced with
  the truth, a pointer to the new install guide, and an accurate list of which
  Phase 3/4 artifacts genuinely are still missing.
- **`docs/deploy/INSTALL.md` added** — the first rebuild-from-scratch guide this
  project has had. Reconstructed from live inspection of all three hosts, with
  §10 listing the eight things it **cannot** tell you rather than guessing at
  them. The most serious: `cache-catcher:latest` has no Dockerfile or build
  script anywhere — it was produced by `docker commit` of a hand-modified
  container, so it is irreproducible and must be treated as a backup artifact.
- **`docs/deploy/live-configuration.md` corrected** — it implied all Kuma
  monitors live in group 119. Verified live: monitors 176–178 are in group
  **120** (`host: DXP4800`), split by which host pushes.
- **Also recorded for the first time:** the NAS compose directory is at
  `/volume2/@home/karl/lancache-host/`, not `/home/karl/...`; `docker-compose.yml`
  exists **nowhere but that host** and is in no backup located; the four compose
  volumes are `external: true` and must be created by hand before first `up`;
  and there is a fifth cron job (GOG library backup, `0 4,16 * * *`) that no
  prior document mentioned.

### Added — the cache index can now say it is filling up — 2026-09-18

- **The keys_zone alarm.** The 2026-07-31 mass deletion was nginx's cache-manager
  evicting live game data from a ~94%-full `keys_zone`. Nothing could see it
  coming: `df` does not measure the cache index, nginx OSS publishes no gauge for
  it (no `http_api_module`, `stub_status` omits cache zones), and the error log
  logged **nothing at all** through the full nine days — nginx logs a forced
  expire that fails, never the normal evict-to-fit path. The alarm therefore
  derives the metric.
- **`tools/cache_catcher/key_budget.py`** — pure stdlib decision logic: sample
  leaf directories, scale the mean to all 65536, and compare against the nearest
  real ceiling, `min(zone_keys, ram_keys)`, **named** in the message so an
  operator learns which constraint is binding rather than only a colour. Trips
  DOWN on crossing `FLOOR` (0.75) **or** on projecting under `HORIZON_DAYS` (90)
  to it.
- **`tools/cache_catcher/kuma.py`** — stdlib Uptime Kuma push that never raises.
  Same semantics already settled in `clients/heartbeat.py` and
  `run-steam-prefill.sh`: an unset URL is a deliberate disable and counts as
  delivered; a 404 and a refused connection are both undelivered.
- **`tools/cache_catcher/key_budget_probe.py`** — the I/O shell. Reads
  `CACHE_INDEX_SIZE` and RSS from the running nginx via `/proc` rather than
  hardcoding either, so resizing the zone cannot silently invalidate the alarm.
- **Four degenerate cases are the substance of the feature,** each one a failure
  this system has already had: an unreadable leaf is a read failure and never an
  empty one; a sample that read nothing reports `unknown`, not zero; a flat or
  **shrinking** trend projects nothing, because a falling object count means
  eviction is already under way and extrapolating it answers a reassuring
  "never"; and an unknown sample, ceiling or trend pushes DOWN rather than
  staying silent. 41 tests.

### Changed — the eviction tripwire can now prove it is alive — 2026-09-18

- `fanotify_guard.py` alerted by **email only**, so a dead guard and a quiet
  cache were indistinguishable — the fourth instance of the defect #326, #330 and
  #337 each describe. It now pushes Uptime Kuma as well, from two daemon threads
  that run beside the fanotify loop.
- **Two monitors, not one.** `lancache:cache-guard` answers only *is this process
  running*; `lancache:cache-eviction` answers only *is cache loss happening now*.
  A single monitor carrying both signals could not tell them apart. Both are
  pushed from one wall-clock thread and never with the same value, so a liveness
  tick can never paint over a live eviction.
- Because Kuma treats silence as DOWN, the eviction monitor needs its own
  heartbeat and therefore a **latch**: it stays DOWN for an hour after the last
  `eviction` or `mode000` alert instead of flipping green 15 minutes into an
  incident still in progress.
- A commanded `purge` still moves **no** monitor and stays an email NOTICE. That
  was the entire point of #337 and is preserved deliberately.

### Infrastructure — 2026-09-18

- New Kuma push monitors `lancache:key-budget`, `lancache:cache-guard` and
  `lancache:cache-eviction` in group **119**, each bound to notification **3
  ("Telegram - Storage")**. Binding is not optional: monitors 176–182 spent
  months turning red on a dashboard and telling nobody.
- New uncommitted config file `/log/keybudget.env` on the NAS, holding the three
  push URLs (credentials, mode `600`, root-owned) plus the tuning values. Every
  key has a default in `key_budget_probe.DEFAULTS`, so a missing file is a
  working configuration with all three monitors disabled.
- The deploy is `docker cp` + `docker restart cache-catcher` and touches nothing
  that serves traffic or runs jobs, so it does not need an inter-sweep gap.
- `no-urllib-on-main-loop` is suppressed at line level in `kuma.py`. The rule
  guards the orchestrator's asyncio loop (TM-015, ADR-0001); this module runs in
  a container with no event loop and no `httpx` to install. Line-level so the
  rule stays armed everywhere else.
- **Related, deliberately out of scope:**
  [#346](https://github.com/kraulerson/lancache-orchestrator/issues/346) —
  `keys_zone=10000m` needs ~10 GiB of shared memory on a 15.4 GiB host that also
  carries an 8 GiB agent limit, so the host OOMs before the index fills. It needs
  a lancache restart, so the gauge measures its ceiling from live RAM instead of
  trusting the configured number.
- Design: `docs/superpowers/specs/2026-09-18-keys-zone-alarm-design.md`. Plan:
  `docs/superpowers/plans/2026-09-18-keys-zone-alarm.md`.

### Fixed — the disk cron was installed broken and never ran — 2026-09-18

- The first version of `/etc/cron.d/orch-disk-heartbeat` used a bare `%25` in the
  push URL. **crontab translates an unescaped `%` to a newline** and passes the
  remainder as stdin, so the command was silently truncated. It installed
  cleanly, logged no error, and never fired — the exact silent failure the
  monitor exists to prevent, occurring in the monitor itself.
- Caught only by **waiting for a scheduled run** rather than trusting the manual
  test, which had passed. Now escaped as `\%25`, with `SHELL`/`PATH` set to match
  the working breaker cron, and verified firing autonomously at `14:00:01`.

### Infrastructure — the disk can now tell you it is filling — 2026-09-18

- **Kuma monitor 217 (`host:orch-lxc-disk`) + `/etc/cron.d/orch-disk-heartbeat`.**
  The LXC root was found at **94% used, 1.3 GB free**, having logged
  `pool.disk_low` **939 times** into a file nobody reads. A full disk stops
  SQLite writing, which stops cache truth being recorded at all — the system knew
  for hours and had no way to say so.
- Every 15 minutes the cron pushes **down at >=85%**, up otherwise. 85% leaves
  ~3 GB on this 20 GB disk: about a week of warning instead of hours. Because
  every run pushes, a dead cron, a dead LXC or a wrong URL all surface as red,
  the same property that makes the breaker monitor meaningful.
- **Deliberately a cron, not application code**, even though `db/pool.py` already
  computes this: a filling disk is a host condition that takes the orchestrator
  down with it, so an in-app alert dies exactly when it is needed. It also needs
  no rebuild or container recreate, so it never has to be scheduled around a
  running sweep. Verified end to end — green push, then a forced red proving the
  Telegram notification fires, then restored.

### Documentation — the Bible named the wrong table for database growth — 2026-09-18

- `PROJECT_BIBLE.md` §5 called `measurement_transitions` the retention concern at
  "~1.7M rows/year". Measured: **18,766 rows, 1.0 MB** — wrong by two orders of
  magnitude. The estimate assumed a row per measurement, but only a *transition*
  writes one, and a converged library is mostly unchanged measurements.
- The real consumer is **`manifests` at 978.8 MB — 92%** of the ~1.1 GB database
  — from 923 blob rows. Only 73.6 MB is superseded versions, so the deferred
  "keep latest 3 per game" pruning would recover ~7%; the rest is current and
  needed. Growth is event-driven (649 MB during August's backfill, nothing
  fetched since 2026-09-01), not a steady leak.
- Recorded in `live-configuration.md` §1.3 that the 2026-09-18 disk incident was
  **not** the database: 3.3 GB of deploy-time DB backups, 25 stale rollback
  images and a 1.96 GB build cache. Clean up after a deploy or it recurs.


### Fixed — concurrent breaker trips notified six times, not once — 2026-09-17

- **Found by writing the test #333 asked for.** `_breaker_notice_due()` checked,
  then the Kuma push was **awaited**, then the clock was stamped. Two coroutines
  could pass the check before either stamped — and the sweep validates games
  concurrently (`sweep_batch_size` defaults to 2), so this is the shape
  production runs. Measured: **six concurrent trips, six Kuma GETs**, against a
  dedupe mechanism whose entire purpose is to emit one.
- The slot is now **reserved before anything is awaited**. Check and reserve are
  both synchronous, so no other coroutine can pass the check in between.
  Reserving for the short backoff first keeps #313 intact: a push that turns out
  to have failed costs 60 s of silence, not the whole window, and the
  reservation is extended to the full window only on delivery.

### Fixed — three tests now prove the property they are named for (#333) — 2026-09-17

- **The backoff bound** was asserted by a tight sequential loop whose real elapsed
  time is milliseconds; it would have passed identically if `_BREAKER_RETRY_SEC`
  were an hour, or absent. Now driven by a controllable clock: suppressed at 59 s,
  retried at 61 s, and a *delivered* push proved to hold for the full window
  rather than the backoff.
- **The check/stamp race** was never exercised concurrently. Now is — and it
  failed, which is how the defect above was found.
- **The sweep deadline** was only ever asserted at `sweep_batch_size: 1`, forced
  in every test "for deterministic ordering", while production runs 2. Now proved
  at 2: no game starts validating at or after the deadline. That property held —
  it simply had never been demonstrated.


### Fixed — a purged Steam game comes back again — 2026-09-17

- **#339, SEV-2.** Purging a Steam game deleted its chunks and left SteamPrefill's
  `successfullyDownloadedDepots.json` untouched, so the next host cron run saw
  "already fetched", skipped it, and the cache stayed empty **permanently**.
  `purge.py` claims reversibility because an emptied cache lands in the set
  prefill selects on — true for Epic, where the orchestrator owns prefill; false
  for Steam (2540 of 3217 owned games), where prefill is the host cron driven by
  that file.
- Found by executing UAT session 16 scenario 9 against production — the first
  end-to-end run of the purge path since #310/#321 shipped. Alien Shooter was
  purged 19:24; the cron ran and completed OK the next day at 12:29 and issued
  **zero** depot requests for it.
- The agent now clears the purged app's depot entries after a **successful**
  delete (`clear_downloaded_depots`), so the next prefill re-fetches. Verified by
  hand first: removing the key made the very next run pull the game back — 584
  depot requests, 583/583 chunks cached afterwards.
- **Safety choices.** Only runs when something was actually deleted. An
  unparseable file is left exactly as found — rewriting what we could not read
  would discard SteamPrefill's record of the entire library to re-fetch one game.
  The write is atomic. On the unavoidable race with SteamPrefill's own rewrite,
  the worst case is our removal being lost, which is precisely today's behaviour
  and never corruption.


### Fixed — a commanded purge no longer raises an eviction alarm — 2026-09-16

- **#337, SEV-3.** cache-catcher emailed `cache eviction detected (583 deletes/60s)`
  for purge job 46589 deliberately deleting Alien Shooter's 583 chunks. Its own
  log named the culprit on every line — `cmd=[/app/.venv/bin/python -m
  orchestrator.agent]` — and the alert decision ignored it. The cost is not one
  email: every future purge cries wolf, and the alert that matters (nginx's
  cache-manager evicting from a full `keys_zone`, the 2026-07-31 mass-deletion
  signature) arrives in an inbox trained to dismiss it.
- Deletes are now classified by the deleting process. A commanded purge is
  counted separately, reported as a **NOTICE** on its own cooldown so it can
  never suppress a real eviction alert, and **excluded from the eviction
  counter** — the same distinction the circuit breaker already makes via
  `commanded = 1`. Eviction alerts now name the actor.
- **Unknown alerts.** Only a positively identified orchestrator agent is treated
  as commanded; nginx, nfsd, a stray `rm`, or a process whose `/proc` entry
  vanished all still count. Matching is on the exact `-m orchestrator.agent`
  invocation, not the bare word — a `rm -rf /opt/orchestrator-backup` must not
  be able to silence the alarm.

### Infrastructure — cache-catcher is under version control — 2026-09-16

- The guard ran **only** from the container's `/log` volume: no history, no
  review, no way to test a change before it was the thing guarding the cache.
  Now vendored at `tools/cache_catcher/` with a deployment runbook.
- `fanotify_guard.py` loads `libc.so.6` at import and cannot run off the NAS, so
  the decision logic lives in a stdlib-only `delete_actor.py` that is linted,
  tested (11 tests) and runs in CI. The guard itself is ruff-excluded and
  deliberately **not** reformatted: the deployed file must stay byte-identical to
  the reviewed one.


### Fixed — a malformed purge response no longer strands a false green — 2026-09-16

- **#332, SEV-2.** `purge_handler` coerced the agent's counts with `int()`
  **before** running the post-delete measurement, and `agent_client` casts
  `resp.json()` to `dict[str, Any]` with no validation. A response carrying
  `null` or a non-numeric string therefore raised *after* the files were
  unlinked and *before* anything measured the disk — leaving `games.status` at
  its stale pre-purge value, with **no** `validation_history` row and **no**
  `measurement_transitions` row. The database was indistinguishable from "no
  purge was ever attempted" until the next sweep reached that game, which since
  #311 can be a full pass away (~16.4 h observed).
- That is **#310's exact failure mode** — deleted files under a green badge —
  reached eight days later through unvalidated input rather than wrong counts.
- **Two independent hardenings, because one would not have been enough.** The
  counts are now parsed by `_as_count()`, which never raises and logs
  `purge.count_unusable` for anything it cannot use; and the parse **moved to
  after** `validate_one_game()`, since the values are only read afterwards. The
  ordering is the real fix: a reporting-metadata parse failure can no longer
  suppress the cache-truth write, which had the two backwards.
- 0 is the safe default in both directions: too low only makes the
  `outcome == "error"` fallback decline to claim a delete it cannot prove, never
  invents one that did not happen.


### Fixed — a breaker alert that never arrived no longer silences the incident — 2026-09-15

- **A failed Kuma push burned the dedupe stamp and silenced a library-wide
  incident (#313, SEV-3).** `_breaker_notice_due()` stamped its once-per-window
  clock **before** attempting the push, and `heartbeat.push` swallowed every
  failure internally — so `_notify_breaker`'s own `except` never fired in
  production. Measured in UAT 15: 2 trips, 1 push attempt, the second silent.
  It compounds: the sweep aborts on the **first** trip, so a sweep makes exactly
  one push attempt, and an unreachable NAS is precisely correlated with the mass
  eviction that trips the breaker. The two failure modes are not independent.
- **`heartbeat.push` now reports delivery** (`-> bool`, still never raises), and
  the breaker stamps its clock **after** the attempt: the full window if the
  operator was told, a short `_BREAKER_RETRY_SEC = 60` backoff if not. The naive
  fix — stamp only on success — would have reopened the defect the stamp exists
  to prevent: ~1000 pushes and ~20 min of pure timeout inside one incident-scale
  sweep. A new `measurement.breaker_notice_undelivered` warning records the miss.
- **Also closes a latent defect nobody had noticed:** an HTTP error response is
  now treated as undelivered. A mistyped `ORCH_KUMA_PUSH_MEASUREMENT_BREAKER`
  answers 404 — the request completed and nobody was told — which was previously
  indistinguishable from success, silently disabling breaker alerting forever.

### Documentation — a client can ignore lancache entirely, and IPv6 is why — 2026-09-15

- **`docs/deploy/live-configuration.md` §3.3 (new).** A SteamOS handheld reported
  a cached game as downloading from the internet, with Game_shelf correctly
  showing it cached. Root cause was **no IPv6 on the client**: Steam runs a
  dual-stack connectivity check before it will register a caching proxy, and
  when that check fails it reports `0 caching proxies`, never logs
  `Enabling local content cache`, and falls back to the public CDN over HTTPS —
  which lancache cannot cache because it cannot spoof TLS. Steam records its own
  verdict as `"ipv6check_http_state" "bad"` in `config.vdf`; grep that first.
  Enabling IPv6 on the client fixed it: **12,850 HITs, 0 MISSes** immediately
  after.
- Documented the anti-fix too, because it is the obvious thing to reach for and
  it is wrong: pointing `cache*.steamcontent.com` at lancache (hosts file or DNS)
  was tested live and does nothing but detour traffic — Steam connects on :443
  and lancache forwards the TLS stream untouched. Only
  `lancache.steamcontent.com` belongs in `steam.txt`.
- Added the one query that settles "is this client actually using the cache?",
  and the note that lancache serves cached content over plain **HTTP on :80** —
  a client showing only :443 to Valve/Akamai is bypassing it.


### Data Model — a sweep pass is now a thing the database can express — 2026-09-14

- **Migration 0017 adds the one-row `sweep_pass` marker** (`pass_number`,
  `pass_started_at`), enforced single by `CHECK (id = 1)` — there is exactly one
  pass in flight, and a schema that cannot express a second one cannot drift into
  expressing one by accident. Additive `CREATE TABLE` plus one seeded row: no
  existing table is touched and nothing is backfilled.
- `pass_started_at` is seeded to `CURRENT_TIMESTAMP` at migration time, which
  makes **every** existing game a candidate for pass 1. Deliberate: the live DB
  has 3212 owned games and no NULL `last_measure_attempt_at`, so any earlier
  stamp would let pass 1 "complete" within minutes without measuring a thing.

### Fixed — the sweep monitor can go green again, because a pass can now finish — 2026-09-14

- **No sweep could ever complete (#311, SEV-2).** A full pass costs ~12.5 h —
  8.1 TiB of manifest-backed cache at the ~650 GiB/h the NAS sustains — against a
  6 h `job_max_runtime_sec`. `sweep_handler` re-queried all 3212 candidates on
  every run with no concept of a pass, so `sweep.completed` could only fire if one
  6 h run covered the whole library. It never did: **15 of 16 sweeps since
  migration 0015 were recorded `failed`**, the Uptime Kuma sweep monitor could
  never go green, and nothing anywhere proved the library had been covered end to
  end. (Twelve of those 15 were a second, unrelated cause — container recreates
  reaping the running job. That one is an operational fix, not a code fix.)
- **Candidates are gated on the pass, not on recency.** The sweep now selects
  `last_measure_attempt_at IS NULL OR <= pass_started_at`, so an empty candidate
  set is a *proof of coverage* rather than a coincidence. Draining the list emits
  **`sweep.pass_completed`**, advances the marker, and pushes a clean pass to Kuma.
  Resumability is unchanged — the ordering already guaranteed it, and no game can
  starve.
- **A cut-off sweep is now a success, not a failure.** `sweep_handler` watches its
  own clock and stops starting new games `sweep_deadline_margin_sec` before the
  worker's budget would cancel it, returning
  `pass 3 partial: 1089/3212 games, 3.5 TiB of 8.1 TiB`. Progress is reported in
  **bytes as well as games** because games/hour misled this project twice: 2455 of
  3212 owned games have no manifest and cost nothing, while 3.6 TiB sits in 39
  titles. The job succeeds and the monitor stays green, which is the honest answer
  to the question Kuma actually asks — "is the schedule still running?"
- **`failed` on a sweep means genuinely broken again.** The only remaining ways a
  sweep reports DOWN are a tripped circuit breaker (still aborts, still re-raises,
  and now additionally does **not** advance the pass) and an unhandled exception.
- **Side effect: #314 is closed.** Stopping between games rather than being
  cancelled mid-validate means attempt-writes can no longer land after the job row
  is already terminal.
- A `full` sweep (the Game_shelf "validate everything" button) is deliberately
  **not** pass-gated and does not advance the marker — a manual run cannot stand in
  as proof of pass coverage.

### Added — 2026-09-14

- **`ORCH_SWEEP_DEADLINE_MARGIN_SEC`** (default `1800`): how long before
  `job_max_runtime_sec` a sweep stops starting new games. The check happens
  *between* games, so the margin must cover the longest single validate or the job
  is hard-cancelled anyway — ARK ModKit (244 GB, 359,671 chunks) is ~22 min at
  current throughput, hence 30. A margin at or above `job_max_runtime_sec` is
  **rejected at boot**: it would make every sweep a no-op that still reported
  healthy, which is worse than the DOWN it replaced (security audit finding 1,
  SEV-3, fixed in this change).

### Documentation — 2026-09-14

- Corrected the "~39 min sweep" claim in `settings.py`, which documented a
  sweep/prefill non-overlap guarantee the schedule has not provided since a pass
  became 12.5 h. The `:45` Epic prefill now lands squarely inside a running sweep;
  the comment says so, and points at the unbuilt sweep-defer feature rather than
  implying the cron should be nudged again.


### Fixed — a purge that deleted nothing no longer reports an intact cache as gone — 2026-09-14

- **`purge_handler` measures the disk after the deletes instead of assuming what
  they did (#310, SEV-2).** It read `files_failed` and never acted on it: whatever
  the agent reported, it recorded a hard-coded `partial` measurement and a
  `chunks_cached = 0` observation. The agent returns HTTP 200 with
  `{"deleted": 0, "failed": N}` when every unlink fails, which is exactly what
  happens when it comes back as uid 1000 instead of `0:0` — a fault this project
  has hit twice. Every unlink then returns EACCES, **the cache on disk is
  completely intact**, and the orchestrator wrote `validation_failed` over it and
  queued the whole set for re-download. Because the write was `commanded`, the
  circuit breaker — built for exactly "the agent is lying about what it read" —
  was skipped by construction, so a bulk purge of an intact library produced
  **zero breaker signal**.
- **Cache truth now comes from a real post-purge validation**, sharing
  `validate_one_game()` with the validate job and the sweep. That also settles the
  partial case honestly: 300 of 337 deleted records the 37 chunks that survived,
  where "any failure is total failure" would have claimed an empty cache and
  "infer it from the delete counts" would still have been trusting the agent's
  report of its own work rather than the disk.
- **Reversibility (ADR-0015) is unchanged.** A measured-empty cache is
  `not_downloaded` and a measured-partial one `validation_failed`; both are in the
  set F5/F6 re-prefill from, and the single writer still stamps
  `status_measured_at`, which Epic's scheduled prefill also requires. The one
  visible difference is that a clean purge now usually reads `not_downloaded`
  where it used to read `validation_failed`.
- **If the post-purge validation itself fails after files were really deleted**,
  the handler falls back to the conservative `partial` plus the emptied-cache
  observation. Leaving the pre-purge status would put a green badge over a cache
  the system had just emptied — the mirror defect `commanded` was introduced to
  fix. With no successful delete there is nothing to correct, so the attempt-only
  write stands and the status is left alone.
- **`_record_cache_emptied` ignores error rows when carrying the manifest size
  forward** (`AND chunks_total > 0`). This is #308 one file over: the failed
  validation that fallback path follows appends its own 0-chunk error row, so
  taking the size from "the newest row" would have reported the game as 0 chunks.
  An error measured nothing, so it carries no size information.

### Data Model — migration 0016 marks a commanded transition — 2026-09-14

- **`measurement_transitions.commanded`** (`INTEGER NOT NULL DEFAULT 0 CHECK (commanded IN (0, 1))`).
  A commanded measurement is exempt from the circuit breaker's veto but is no
  longer exempt from the log. It used to be both, which left the largest
  deliberate cache change the system can make with no entry at all in the one
  immutable record of cache truth.
- **The breaker's window count and its partial index both exclude commanded
  rows.** Writing the rows without marking them would leave a library-sized purge
  sitting in the breaker's window, refusing the next sweep's first honest
  measurement — a false alarm the operator caused themselves, which is how a
  breaker stops being trusted. Every row written before this migration was an
  observation, which is what the `DEFAULT 0` gives them.

### Documentation — three stale facts in CLAUDE.md, and the UAT archive path that silently discarded every archive — 2026-09-14

- **`.gitignore`'s `test-results/` pattern is anchored to the repository root.**
  A bare directory pattern with a trailing slash matches at *any* depth, so it
  also matched `docs/test-results/` — the exact directory CLAUDE.md instructs the
  agent to archive reviewed UAT sessions and security-scan results into. Every
  such archive since the ignore was added was therefore written to disk and never
  tracked; only six files, added before the pattern existed, are in the
  repository. The anchored form `/test-results/` still ignores the Playwright
  artifact directory at the root, which is what the pattern was for. The two
  session 15 archives that had been stranded locally are committed here.
- **The UAT HTML template path in CLAUDE.md pointed at a directory that does not
  exist** (`templates/uat/templates/`). The real location is
  `tests/uat/templates/`, which is where the Markdown fallback on the same line
  already pointed.
- **The test count in the Current State block was stale**: 1835 → 1867 passing
  (3 deselected), verified by a full run on 2026-09-14.

### Added — the API and CLI now say when a game's cache status was measured — 2026-09-13

- **`status_measured_at` is exposed on `GET /api/v1/games` and the game detail
  endpoint**, and therefore on `orchestrator-cli game show`, which renders whatever
  the endpoint returns. Migration 0015 has recorded this timestamp since 2026-09-08
  and nothing surfaced it: the operator could see that a game was Cached but not
  whether that was verified an hour ago or three weeks ago, which undercuts the
  point of separating cache truth from job outcome. It is **not** interchangeable
  with `last_validated_at`, which is stamped by attempts too — including errored
  ones — and so answers "when did we last try" rather than "when did we last know".
  A never-measured game reports `null`; the value is never backfilled from an
  attempt. Found by the operator in UAT session 15, scenario 1 (#309).

### Fixed — one transient error no longer cripples a large game's validate budget forever — 2026-09-13

- **`validate_game` took the newest `validation_history` row regardless of outcome.**
  An errored run writes `chunks_total = 0` (`validate_one_game` inserts
  unconditionally), which collapsed to `None` and dropped the budget to the 300s
  base. Measured on ARK: Survival Evolved — **9292s before an error row, 300s
  after**. It could not recover: at 300s the game times out, and the resulting
  `AgentError` propagates out of `validate_one_game` *before* the history insert,
  so no new row is written and the zero row stays newest permanently. The largest
  games in the library — exactly the ones the recalibration existed to rescue —
  became silently unvalidatable after a single "cache not mounted" moment. The
  lookup now takes the newest row that actually measured something
  (`AND chunks_total > 0`); an error measured nothing and carries no size.
  Found by the exploratory agent in UAT session 15 (#308).

### Security — the measurement breaker's Kuma push URL is redacted, and so are the four that never were — 2026-09-07

`ORCH_KUMA_PUSH_MEASUREMENT_BREAKER` is a credential in its own right: with an Uptime Kuma push monitor the URL *is* the token. It arrived as a plain `str` alongside four pre-existing `kuma_push_*` settings — and `core/logging.py`'s `_SENSITIVE_KEY_RE` matched none of `kuma`, `push`, `breaker` or `url`, so **all five were invisible to the log redactor**, not just the new one. Nothing in the codebase logs any of them today; the finding (security audit #5, SEV-4) is that the protection was resting on nobody having yet typed `_log.info("…", url=…)`. `_SENSITIVE_KEY_RE` now carries `kuma[_-]?push|push[_-]?url|webhook`. `tests/core/test_logging.py::test_kuma_push_urls_redacted` pins two of the five field names — `kuma_push_measurement_breaker` and `kuma_push_sweep` — asserting end to end that the token bytes never reach stdout and that both keys render as `<redacted>`. The wider matrix (the other three field names, `push_url`, `webhook_url`, `kuma-push`, the upper-case env form, and `status` / `game_id` / `last_job_outcome` confirmed *not* over-redacted) was an audit probe against the matcher, not a committed test. **One alias is deliberately still open:** a bare `url=` key is unmatched, so the fix covers the field names in use rather than every spelling. Typing the five fields as `SecretStr` would close it and is not required.

### Data Model — migration 0015 splits cache truth from job outcome — 2026-09-07

`games.status` carried two unrelated meanings: what a measurement found on disk, and how the last job ended. Implements [`docs/superpowers/specs/2026-09-04-cache-validation-integrity-design.md`](docs/superpowers/specs/2026-09-04-cache-validation-integrity-design.md).

- **Four new `games` columns**, all pure `ADD COLUMN`: `status_measured_at` (when cache truth was last established by a real measurement — moves only on success), `last_measure_attempt_at` (when measurement was last *attempted*, success or failure), `last_job_outcome` and `last_job_outcome_at` (how the last job ended, never consulted for a download decision). **The `status` vocabulary is unchanged.** An earlier draft renamed the values to `cached`/`partial`/`missing`/`unknown`; rejected on 2026-09-04 because `games.status` carries a `CHECK` constraint, SQLite cannot alter one in place, and the rename would have forced the full snapshot/drop/recreate recipe on the table holding the whole library while breaking the API, the CLI, Game_shelf and a large share of the test suite. The rename was cosmetic; the column split and the write restriction are the correctness fix, and they are orthogonal to naming.
- **The repair predicate is exact, and deliberately narrow.** `UPDATE games SET status='unknown', status_measured_at=NULL WHERE status IN ('validation_failed','failed') AND last_validated_at >= '2026-09-01 03:00:00' AND last_validated_at <= '2026-09-01 03:47:59'`. Legitimately-cached rows also fall inside that window — Epic `up_to_date` runs from 03:30:09 and Steam `up_to_date` to 23:28:13 — and resetting a good measurement discards information for no gain, so **`up_to_date` rows in the window are left untouched**. So are the **1357 Steam `not_downloaded` rows stamped 2026-06-18**: those are genuine measurements, merely stale, and their old timestamps put them at the front of the measurement queue on their own. Resetting to `unknown` starts no traffic, because under the new download policy `unknown` means *measure it*, never *download it*.
- **`last_measure_attempt_at` is seeded from `last_validated_at`, not left NULL.** NULL would tie the whole library at the front of the queue and fall back to arbitrary `id` order — the exact bias being removed. Seeding puts the June-stamped rows ahead of September's. Truth rows that survived the repair (`up_to_date` / `validation_failed` / `not_downloaded`) also have `status_measured_at` back-seeded from `last_validated_at`. Index `idx_games_measure_attempt` on `games(last_measure_attempt_at)` supports the new ordering.
- **New `measurement_transitions` table** (STRICT): `game_id` (FK, `ON DELETE CASCADE`), `prior`, `new_status`, `downward` (`CHECK (downward IN (0,1))`), `occurred_at`. One row per *observed* truth write (commanded changes excepted — see the purge note under Changed), with a partial index `idx_measurement_transitions_window ON (occurred_at DESC) WHERE downward = 1` for the circuit breaker's window count. **Durable rather than in-memory because a restart is precisely the scenario that produced the 2026-09-01 corruption**, and an in-process counter would have reset through it.
- **The migration writes directly rather than through `record_measurement()`**, so its own mass downward reset cannot trip the breaker on its own repair.

### Added — a circuit breaker on mass cache-state loss — 2026-09-07

On 2026-08-31 the data-plane agent read 65 of 256 cache buckets and reported **~8% cached on every game**. Each of those answers passes every per-game validity check; nothing local can tell a degraded reader from a real eviction. The breaker is the check that operates at library scale.

- Inside `record_measurement()`, cache states are ranked — `up_to_date` 3, `validation_failed` 2, `not_downloaded` 1, `unknown` 0 — and a **drop in rank** is counted. `pending_update`, `downloading`, `blocked` and `failed` carry no rank and take no part in the comparison at all; neither does a game with no prior status, since there is nothing to have lost. **Upward and level moves are ignored at any volume**, which is what keeps the recovery sweep silent: every row the migration repaired starts at `unknown`, so every measurement of it moves up.
- Once `ORCH_MEASUREMENT_BREAKER_THRESHOLD` (default 25) downward transitions have occurred inside `ORCH_MEASUREMENT_BREAKER_WINDOW_MINUTES` (default 60), `record_measurement()` raises `CircuitBreakerTripped` and **writes nothing at all**. The pending write is counted alongside the transitions already logged, so with the default threshold 24 land and **the 25th is the one refused**. The breaker is checked *before* any write, so the library keeps the last state a trustworthy measurement gave it. 25 sits far above a normal sweep's incidental losses and far below a library-wide collapse.
- Notification reuses the **existing** Uptime Kuma emitter (`clients/heartbeat.py::push`, already used by the worker's job heartbeats) behind a new `ORCH_KUMA_PUSH_MEASUREMENT_BREAKER` URL — one push, `status=down`, with the count and window. A second HTTP client with its own timeout and truncation policy was drafted and rejected. Delivery (email, Discord, whatever the operator wired up) is Kuma's job. A dead monitor can never suppress the exception that halts writing.
- **The notification storm was caught in review, before merge.** The first implementation announced once per *refused write* rather than once per trip: a refused write inserts no transition row, so the count stays frozen at the threshold and every later downward measurement re-enters the trip block, while the sweep catches the exception per game and keeps going. The 2026-08-31 scenario would have produced roughly **a thousand ERROR lines and a thousand 10-second Kuma pushes** — about 20 minutes of pure timeout had Kuma been unreachable. It is now deduped to once per open window (time-boxed, not latched: a breaker still open an hour later is still news, and Kuma needs a fresh DOWN to stay red), with later refusals logged as `measurement.breaker_refused` at INFO so the scale stays recoverable from the log.

### Changed — one writer for cache truth, and what that makes visible — 2026-09-07

- **`orchestrator.jobs.measurement.record_measurement()` is the only function permitted to write `games.status` and `games.status_measured_at`.** Six modules stopped writing it: `validate.py`, both prefill handlers, `worker.py`, the boot `reaper.py`, `purge.py` and `library_sync.py`. Everything that wants to say "this job went badly" calls `record_job_outcome()`, which has no access to the truth columns.
- **`downloading` and `failed` are no longer written into `games.status` by anything.** They are job-lifecycle values, and the in-flight signal is the `jobs` row (`state='running'`), which already existed. `failed` is now vestigial for cache purposes. Consequence, named rather than discovered later: **Game_shelf's `Downloading` and `Failed` badges and filter options become dead** once this deploys — a follow-up in that repo, alongside the already-planned "remove `Failed` from the filter" and the `Partial` → `Partly cached` relabel. The API and CLI still accept both values as filters, for legacy rows.
- **A game with nothing on disk now reads "Not downloaded" instead of "Partial · 0%".** `_STATUS_FOR["missing"]` maps to `not_downloaded`, where the old table in `validate.py` mapped both `partial` and `missing` to `validation_failed`. Nothing cached is not a failed validation, and the two are ranked differently by the breaker.
- **`record_job_outcome()` mirrors its text into the legacy `last_error` column** until that column is retired. `GET /api/v1/games`, the CLI and Game_shelf all still read `last_error`, and every writer that used to maintain it was one of the `status='failed'` statements this design deleted — leaving the field frozen would have been a silent regression.
- **A breaker trip aborts the sweep, and the job says so.** The sweep now logs **`sweep.aborted`** (the usual `total` / `cached` / `validation_failed` / `evicted` / `recovered` / `errors` counts, plus `reason`) and re-raises, instead of `sweep.completed`. **Anyone alerting on `sweep.completed` needs to know the new event.** Abandoning the remaining games costs nothing: they keep their older `last_measure_attempt_at`, so the next run picks them up first.
- **The sweep's `recovered` counter also counts `not_downloaded` → `cached`.** The sweep now reaches `not_downloaded` rows, and a game that was truly absent and is found cached is exactly as much a recovery as one that was merely partial.
- **`library_sync` no longer resets `not_downloaded` to `unknown`** on its upsert. A library enumeration is not a cache measurement. That reset existed only because the gated sweep skipped `not_downloaded`, so a prefilled row could never correct itself; the sweep now carries no status filter at all, so the reset has no job left to do.
- **Purge routes its status flip through the single writer**, as `record_measurement(..., "partial", tx=tx, commanded=True)` inside the transaction it already shared with its `validation_history` row. It therefore now also stamps `status_measured_at` — which is exactly the evidence the new Epic prefill needs in order to re-queue a purged game, preserving F18 reversibility — and `last_validated_at`, which agrees with the observation written in the same transaction. **`commanded=True` means a purge is never refused by the breaker, and writes no transition row.** The files are already unlinked by the time this runs, so a refusal would not preserve truth; and a purge is a change this system *caused*, not an observation whose trustworthiness is in question. **The trade, named rather than discovered later:** a mass purge does **not** trip the breaker, so a purge storm is invisible to that alarm. It stays visible in the `jobs` table (one `purge` row per game), in the per-game `measurement.commanded` log line written in its place, and in Game_shelf.
- **A prefill's outer exception handler no longer overwrites a more specific reason** the inner path already recorded (Epic's chunk tally, SteamPrefill's output tail). The old `WHERE ... AND status='downloading'` clause did this implicitly by no-oping; the rewrite makes it explicit.

### Fixed — the validation sweep could never finish, and job failures were being recorded as cache contents — 2026-09-07

Three defects, all confirmed live on 2026-09-01.

- **D1 — the sweep could never finish, and this was permanent rather than intermittent.** Candidates were selected `ORDER BY id` with no cursor, offset or resume predicate, and the handler walked from the top. Job 46446 ran for exactly its 21600s budget against 3197 candidates, was cancelled, and moved `steam.up_to_date` from 6 to 46; the next run restarted at the same low ids, so **every game past the six-hour mark was unreachable, forever**. Selection is now `ORDER BY last_measure_attempt_at ASC NULLS FIRST, id ASC` — ordering, not a stored cursor, because a cursor goes stale on every insert or delete and needs its own repair path. Games already attempted sort to the back, so an interrupted sweep resumes correctly by construction. `last_measure_attempt_at` is stamped on **every** attempt: without that, a game that always times out sorts to the front forever and blocks the head of the queue.
- **D2 — `not_downloaded` was a dead end.** The gated candidate SQL filtered `status IN ('unknown','up_to_date','validation_failed')`. `not_downloaded` was absent, so **1357 Steam games stamped 2026-06-18 were invisible to every sweep since** and no amount of running it would reach them. **The filter is gone entirely, not extended.** Selecting on status at all is the bug class; removing the filter removes it permanently rather than adding one more value to a list that will go stale again.
- **D3 — job outcomes were written into cache truth.** Between 03:00 and 03:47 on 2026-09-01, an orchestrator restart interrupted a prefill batch and stamped **1769 games** (1115 Steam, 654 Epic) with the dead job's outcome. The dominant recorded reason was `prefill interrupted (orchestrator restart or job timeout) — re-run prefill` (350 rows); a further 83 rows carried no error at all; only ~81 were genuine Epic API failures (16 × HTTP 404 on dead titles, 58 × HTTP 403 transient, 7 × bad manifest magic). Because Epic's scheduled prefill selected on `g.status <> 'up_to_date'`, those corrupted statuses **would have queued 655 Epic prefills** — every Epic game not *proven* cached — re-downloading titles almost certainly already on disk. Steam was structurally spared that particular outcome (the query is hard-scoped to `platform = 'epic'`, and Steam selection keys on `last_prefilled_at` and the on-disk `.bin` cache) but still carried the corrupted records and the wrong badges.
- **A cancelled or timed-out sweep now writes zero cache truth.** `CancelledError` records the *attempt* and re-raises so the job actually ends; any other per-game exception records the attempt, counts the error and carries on; `CircuitBreakerTripped` stops the whole sweep. **Replayed against this design, the 2026-09-01 event corrupts nothing** — it leaves only attempt timestamps, and the affected games rotate to the front of the next run.
- **Epic's scheduled prefill now requires measured evidence of absence:** `g.status IN ('validation_failed','not_downloaded') AND g.status_measured_at IS NOT NULL`, where it previously said `g.status <> 'up_to_date'` — which is how "not proven cached" came to mean "download it". Nothing downloads without a measurement that actually looked and found the game absent or incomplete. **Epic scheduled prefill stays disarmed** (`ORCH_SCHEDULED_PREFILL_ENABLED=false` in `/root/orch-lxc.env` since 2026-09-04) until the sweep has re-measured the library; re-enabling it then queues the real number rather than 655 guesses.

- **A breaker-refused purge left a green badge over deleted files (security audit finding 1, SEV-2; fixed in `c50399c`).** Purge unlinks first and records second. When the breaker refused the record, the whole transaction rolled back — status, `status_measured_at` and the `validation_history` row — while the files stayed gone, so the game read *cached* with nothing behind it, was ineligible for re-prefill, and could not be corrected by the sweep the same breaker had just halted. `record_measurement()` grew a `commanded` flag for exactly this: a commanded change skips the breaker and the transition log, because the breaker exists to catch an agent lying about what it read and must not veto a write about files this system itself deleted. Verified by re-running the original exploit probe end to end, not by reading test names.
- **`validate` now writes its `validation_history` row and its measurement in one transaction (security audit finding 2, SEV-3; fixed in `c50399c`).** They were two separate writes, so a refused or failed measurement could leave a history row asserting a cache state that `games` never took — the same divergence class as the purge defect, one layer up.
- **The writer guard also catches `INSERT` forms (security audit finding 4, SEV-4; partly fixed in `c50399c`).** A new row needs no `UPDATE` to carry cache truth, and `library_sync` already inserts into `games`; adding `status` to one of those column lists was invisible to the first pattern. `INSERT INTO games (… status …)`, `INSERT OR REPLACE` and `INSERT OR IGNORE` are now caught. Four of the six documented evasions remain open by decision — see Known Limitations in `FEATURES.md`.
- **Rollout note — the first convergence sweeps after deploy are EXPECTED to trip the breaker, and that is not a fault.** Every downward move they record is real: months of genuine lancache evictions landing on rows still stamped green, plus the `validation_failed` → `not_downloaded` reclassification on first re-measurement (a game with nothing on disk is no longer "Partial · 0%"). Roughly 24 corrections per run will therefore arrive as `sweep.aborted`, a failed sweep job and a Kuma DOWN. **The correct operator response is not to clear the alarm blind.** First confirm the agent is healthy — the 2026-08-31 signature was ~8% cached reported on *every* game, after the agent lost read access to most of the 256 cache buckets and had to be pinned to `--user 0:0` (see `docs/security-audits/cache-validation-integrity-security-audit.md`). Once the agent is proven good, raise `ORCH_MEASUREMENT_BREAKER_THRESHOLD` in `/root/orch-lxc.env` for the convergence passes and restore it to 25 as soon as one sweep completes clean. **Do not re-enable Epic prefill until that clean sweep has run.**
### Infrastructure — the single-writer rule is enforced by a build-breaking source scan — 2026-09-07

`tests/test_measurement_writer_guard.py` walks `src/orchestrator`, and **fails the build** if any module other than `jobs/measurement.py` contains a statement assigning `status` or `status_measured_at` on `games`. The scan is deliberately source-level rather than runtime: the regression this prevents is a new `UPDATE games SET status=...` typed into a handler, and no test exercising today's code paths would ever run it.

- It **tokenizes to blank `#` comments before joining adjacent string-literal seams**, because this repo's dominant SQL idiom interleaves comment lines *between* the literals of one statement — which is exactly how `library_sync`'s `ON CONFLICT … DO UPDATE SET … status = CASE` escaped the first draft of the guard. Source that does not lex is scanned raw rather than reported clean.
- The pattern matches both the `UPDATE games SET` and `DO UPDATE SET` heads and **stops at `WHERE`**, which is what spares the boot reaper's legitimate `UPDATE games SET last_job_outcome=? WHERE status='downloading'`. A single quote is deliberately *not* excluded from the body, so an inline SQL literal earlier in the same `SET` clause (`SET last_error='boom', status='failed'`) cannot hide the truth column that follows it.
- Both edges are pinned by a sample table — eleven forms it must catch, nine legitimate writes it must not flag — so a future tightening or loosening of the regex fails visibly.
- **Known blind spot, recorded rather than glossed:** a truth write assembled from *non-adjacent* literals (`+` concatenation, or an f-string) is invisible to the scan. Nothing in the repo is written that way, and the `no-f-string-sql` Semgrep rule does not cover it either — that rule matches `.execute(f"…")` / `.execute("…" + …)`, while this codebase writes through the pool's `execute_write` wrapper.

### Documentation — cache validation integrity design and plan — 2026-09-07

- [`docs/superpowers/specs/2026-09-04-cache-validation-integrity-design.md`](docs/superpowers/specs/2026-09-04-cache-validation-integrity-design.md) — the approved design: the three defects with their live evidence, the four decisions, the exact repair predicate, the ordering-not-a-cursor argument, the breaker's rank table, and the four-step rollout.
- [`docs/superpowers/plans/2026-09-04-cache-validation-integrity.md`](docs/superpowers/plans/2026-09-04-cache-validation-integrity.md) — the test-first implementation plan (eight tasks).

### Fixed — adversarial review of the recalibration: four defects, same shape as the one it fixed — 2026-09-01

An independent adversarial reviewer returned **BLOCK** on the change below. Every finding verified before any code moved. Each is a number that was correct in isolation and wrong in the system around it — which is exactly what the recalibration existed to fix, reproduced one layer up.

- **The ceiling was never bound to the budget that actually kills.** `worker.py:224` wraps every handler in `asyncio.wait_for(job_max_runtime_sec)` = 21600s. A validate ceiling above that is a fiction, and worse than useless: `CancelledError` is a `BaseException`, so it bypasses the sweep's per-game `except Exception` and aborts validates writing **no** `validation_history` row — the precise "cannot self-correct" mechanism the change was written to remove. 14400 ≤ 21600 already held; nothing enforced it. Now pinned by a test reading the real Settings value.
- **The per-call budget ignored the sweep's own concurrency.** `sweep_batch_size` defaulted to 10 concurrent validates funnelling into the agent's `_CACHE_STAT_WORKERS = 2` executor, on a disk at 62–79% iowait. The 48–54 chunks/sec every budget derives from was measured **sequentially**, so under a sweep each call got a fifth to a tenth of it against a budget assuming the full rate. Default 10 → **2**, pinned to `_CACHE_STAT_WORKERS` by a test. Cost: some lost overlap on Epic's non-stat-bound work, accepted for honest budgets.
- **Steam never got a size-aware budget, and the previous audit certified that as safe.** `steam_validate` was called with no chunk count, keeping the flat 300s base — ~12,000–16,000 chunks at the measured rate, so every large Steam game still timed out and never self-corrected. The audit called it "backward-compatible: unaffected"; it is unchanged, and on this hardware unchanged means broken. Steam self-enumerates agent-side so there is no manifest row to read, but the orchestrator holds the previous run's `validation_history.chunks_total`. A never-validated game falls back to the base.
- **The sweep re-validated the same head forever.** Candidates were `ORDER BY id`. The sweep is one job killed at 6h and needs ~147h for the library, so it is *always* truncated — games past the ~1M-chunk mark were unreachable by construction. **The fix on the merged tree is PR #305's, not this branch's:** candidates are now ordered least-recently-*attempted* first (`ORDER BY last_measure_attempt_at ASC NULLS FIRST, id ASC`) with **no status filter at all**, superseding the `last_validated_at` ordering written here. That column is stamped on every attempt rather than only on success, so a game that always times out cannot pin the head of the queue — which the ordering in this entry would have allowed — and dropping the filter also reaches the `not_downloaded` rows this entry never addressed. Either way, each truncated run advances coverage instead of repeating.
- **The tests did not constrain the implementation.** Demonstrated rather than argued: rate `1.0` and ceiling `86400.0` — absurd in both directions, ceiling *above* the job budget — left all 28 tests passing. After the fix the same mutation fails 2. The two existing `steam_validate` spies broke on the signature change, which is the spy doing its job; they now accept `chunk_count` **explicitly** rather than absorbing it via `**kwargs`.
- **`chunks_per_sec` is now genuinely configurable.** The docstring claimed overriding it needed no code edit; as shipped there was no Settings field and both call sites used the default. Now `validate_assumed_chunks_per_sec`, injected through the AgentClient constructor.

**Deferred:** Game_shelf's client-side poll ceilings (~90s per-game, ~12 min full-sweep) will time out the UI on legitimately long validations. Cross-repo.

### Fixed — the validate budget is calibrated against measured disk throughput, not a hidden constant — 2026-09-01

The NAS was rebuilt on OpenMediaVault on 2026-08-31 to remove UGREEN's `ugacl` shim. The rebuild left the NVMe cache that had fronted the RAID0 detached, and validation — stat-heavy random metadata I/O — collapsed from a measured **1,471–1,539 chunks/sec to 48–54**. Same code, same games; the hardware underneath changed.

- **`VALIDATE_TIMEOUT_PER_CHUNK_SEC = 0.00217` encoded an unstated assumption of ~461 chunks/sec.** At the real 50/sec the budget was ~9× short, and the point where a game could no longer finish inside its own budget was `chunks / 50 > 300 + 0.00217 × chunks`, i.e. **above ~16,826 chunks — 379 of 1,811 games (21%)**, including ARK: Survival Evolved (369,317), ARK ModKit UE4 (359,671), Warhammer 40,000: Darktide (310,059) and God of War (216,751). Confirmed live: Ghostwire Tokyo (~24,000 chunks) failed with `ReadTimeout` after 352s while Mortal Shell (14,142) succeeded, straddling the predicted line exactly.
- **Those games could not self-correct.** A timed-out validate writes **no** `validation_history` row, so the game keeps whatever status it had — permanently, however many sweeps run. This is the same failure family as [#297], one layer down: that fix removed a flat cliff by scaling with chunk count, but the *scale factor* was itself calibrated against hardware that no longer exists.
- **The rate is now an explicit `VALIDATE_TIMEOUT_ASSUMED_CHUNKS_PER_SEC` (40.0), and a `chunks_per_sec` keyword on `validate_timeout_for`.** 40 is deliberately below the measured 48 so a slow day does not reintroduce the cliff. Stating the throughput rather than a derived per-chunk figure is the actual fix: the previous form hid the assumption where nothing could flag it when it stopped being true. Being wrong in the *optimistic* direction is what caused the incident.
- **Ceiling raised 1,800s → 14,400s.** A ceiling below the largest real game's requirement (~9,533s at 40/sec including the base) just moves the cliff. The ceiling's remaining job is narrower — bound a genuinely wedged agent — and it is no longer a scheduling constraint, because no full sweep fits in a 6-hour window at any ceiling on this hardware. The superseded test asserting `<= 1800` on that reasoning is replaced, with the dead premise recorded rather than deleted.

**Not fixed here:** the underlying storage regression. Restoring a cache layer (`lvconvert --type cache` over the idle 360 GB NVMe, or more RAM to hold the ~10–15 GB metadata working set) is an infrastructure decision tracked separately. This change makes the system correct on the hardware as it currently is.

### Fixed — UAT session 14: eight defects, all of them a green status that had stopped meaning anything — 2026-08-26

The test gate blocked the next feature. Its counter knew about two features; **158 commits** had landed since the previous session, so the three agent arms were scoped to the real surface. Both features under test met their acceptance criteria — `epic-prefill-status-based` is live and behaving as specified, `f18-cache-purge` satisfies all ten points of its spec coverage against ADR-0015 and #37. **Every defect found was in what the system reported, not in what it did.**

- **A manifest with no chunks now reports `error`, not `cached` ([#292]).** Both agent `_classify` functions, plus a steam branch that duplicated the same reasoning inline, treated zero chunks as "nothing to cache, so up to date" — with a comment defending it. A zero-byte `.bin`, three bytes of garbage, an empty `.shas` and an Epic manifest with an empty `ChunkHashList` are indistinguishable from a genuinely empty app, and all reported a green that `validate.py` mapped to `up_to_date`. `error` is both honest and safe: `_STATUS_FOR` has no entry for it, so an unreadable manifest leaves `games.status` untouched rather than flipping it green *or* falsely failing a healthy game. An existing test asserted the defect as intended behaviour and is corrected. **An app whose depots are exclusively shared redist still reports `cached`** — those manifests parsed successfully and were excluded deliberately; treating them as unreadable would leave the app re-validating every 6h forever, and one at `downloading` would become `failed`, which the sweep excludes.
- **The manifest archive can no longer make a truncated copy permanent ([#292]).** `sync_manifests_to_archive` copied straight to the final filename and skipped by name forever, so an interrupted copy was never replaced. It now copies to a **uniquely named** temp file and renames into place, and treats a zero-byte archive entry as absent so an install that already suffered this heals itself. The name is unique per attempt because two callers run concurrently — the background loop and `_capture_prefill_manifests` with `settle_seconds=0` — and a shared temp name lets one truncate the other's file mid-copy, publishing a partial manifest under the final name.
- **A purged game no longer reports itself as fully cached ([#293]).** Found by the human tester, who declined a clean pass and flagged that the counts looked wrong. `chunks_cached` is not a column on `games`; the API reads it from the newest `validation_history` row, which was historically accurate — purge simply never recorded that it had changed anything, so Game_shelf's badge showed "Cached 337/337" for a game whose files had just been deleted. Purge now appends an observation, in the **same transaction** as the status flip so a crash cannot leave the two disagreeing. History stays append-only; a failed purge and a purge with no prior validation both write nothing, because claiming an empty cache on no evidence is the same false report pointing the other way.
- **`fetch_manifests` reports its tally to the monitor ([#294]).** It recorded `succeeded` while 669 of 1170 apps failed, the failures visible only in the agent's warning stream. **Job state is deliberately unchanged** — `succeeded` means the work ran, and with 669 the steady state against 98.7% coverage, failing the job would make `failed` meaningless in the other direction. The tally now travels to the Kuma heartbeat and pushes DOWN only above `ORCH_FETCH_MANIFESTS_MAX_FAILURE_RATIO` (default 0.75, deliberately above the current 0.59 so the monitor is not born red). A malformed tally reads as healthy rather than raising, which it previously did — turning a version skew into a failed job.
- **The documented `pytest` invocation no longer hangs forever ([#295]).** `resolve-tools.sh` `eval`ed ~40 third-party version commands with no time bound; `colima version` against a wedged lima ssh never returned. `check-phase-gate.sh` skips the resolver when `CI` is set, so **CI never saw this — only developers did.** Both evals are now bounded, using `timeout`, `gtimeout` or perl's `alarm` — deliberately not `timeout` alone, which is GNU coreutils and absent from a stock macOS, precisely the platform that reaches this code. Full suite: 68s, from never terminating.
- **`orchestrator-cli jobs --kind` accepts every kind the database stores ([#296]).** The list was pinned to migration 0002 and never moved when 0009 added `fetch_manifests` and 0014 added `purge`, so a purge could be recorded but never audited from the CLI — half of F18's audit criterion. The replacement guard derives the expected set from the migrated schema instead of restating it, because the old guard had gone stale in exactly the way it existed to prevent.
- **The validation sweep no longer aborts the largest games ([#297]).** Every validate used a flat 300s. Game 15035 (359,671 chunks) was cut off on **27 consecutive sweeps across 52 days** while reporting `up_to_date`, and being cut off aborts the run rather than discarding finished work — the agent's handler is torn down on client disconnect. The budget now scales with `manifests.chunk_count`. **Live outcome: the first successful validate in 54 days found the game genuinely partial — 22,102 of 359,671 chunks missing, ~16 GiB — having displayed as fully cached since 2026-07-03.**
- **The data-plane agent caps request bodies ([#298]).** It accepted a body of any size; a 238 MB POST returned 200 after 88 seconds and moved its RSS from 63 MB to 698 MB permanently, on the CPU-constrained NAS beside lancache. The cap is 128 MiB, **deliberately far looser than the API's 32 KiB** — `/v1/epic/validate` legitimately carries an ~88 MB base64 manifest, and the API's cap would have rejected every Epic validation. A test asserts the agent's cap must stay looser, so the discrepancy cannot be "fixed" into an outage.

### Added — Uptime Kuma push heartbeats for the scheduled jobs — 2026-08-26

Kuma marks a monitor DOWN when no heartbeat arrives inside its interval, which makes it the only thing here that detects a job **silently ceasing to run**. Everything else reports on work that happened.

- Emitter sends `GET <url>?status=up|down&msg=<text>`, 10s timeout, message truncated to 200 chars keeping the **tail** (the specific failure is at the end). Hooked into the worker where a job's outcome is decided, so one place covers every kind.
- **Only a run the SCHEDULER started may push.** Every monitored kind can also be triggered by hand — prefill from the CLI or Game_shelf, sweep from `POST /api/v1/sweep` (Game_shelf's full-sweep button), library_sync from the epic `/sync` endpoint, fetch_manifests from its own trigger. Heartbeating a manual run would let clicking a button mask a wedged scheduler, which is worse than no monitor at all. An earlier revision gated only prefill on a false claim that the other three could not be triggered manually; caught in adversarial review before merge.
- A push failure can never fail a job: swallowed at two levels and logged only. If Kuma is unreachable its monitor goes DOWN for want of a heartbeat, which is the correct signal anyway.
- The four `ORCH_KUMA_PUSH_*` URLs are secrets and live only in the environment; an unset variable disables that heartbeat.

### Security — the LAN allowlist was silently refusing the monitoring host — 2026-08-26

`ORCH_ALLOWED_SOURCE_IPS` listed only the Game_shelf LXC, so Uptime Kuma's poll of `/api/v1/health` had taken **854 consecutive 403s over at least 6.8 days and had never once been green**. Not an authentication failure — the token was correct — and nothing surfaced it. `10.100.23.57` added; config only, no code change ([#299]).

[#292]: https://github.com/kraulerson/lancache-orchestrator/issues/292
[#293]: https://github.com/kraulerson/lancache-orchestrator/issues/293
[#294]: https://github.com/kraulerson/lancache-orchestrator/issues/294
[#295]: https://github.com/kraulerson/lancache-orchestrator/issues/295
[#296]: https://github.com/kraulerson/lancache-orchestrator/issues/296
[#297]: https://github.com/kraulerson/lancache-orchestrator/issues/297
[#298]: https://github.com/kraulerson/lancache-orchestrator/issues/298
[#299]: https://github.com/kraulerson/lancache-orchestrator/issues/299

### Infrastructure — CI gate rework from adversarial review of the fix itself — 2026-08-19

Reviewing the security fix below found defects in it. Three review rounds, each finding real problems in the round before. Recorded here because they are CI/configuration changes, and because a fix that reintroduces the flaw it closes is worth naming.

- **The two-step `pip-audit` reinstated the blindness it was meant to close.** Both audits were `run:` steps in one job, so the dev step inherited the default `if: success()` and was **skipped whenever the runtime step failed**. Since `requirements-dev.txt` is a verified strict superset of `requirements.txt` (all 30 runtime pins present at identical versions), the runtime step contributes zero detection and could only ever *suppress* the new one — a runtime advisory would mask every dev-only advisory, which is precisely the failure being fixed. Collapsed to one invocation: `pip-audit -r requirements.txt -r requirements-dev.txt` (`-r` repeats), so there is nothing to mask.
- **The licence denylist had the same SPDX drift the allowlist just had.** `--fail-on` matched only `GNU General Public License (GPL)` and the long-form AGPLv3, while pip-licenses emits SPDX short forms — as this very change proved, since `hypothesis` reports `MPL-2.0`. A dev dependency declaring `GPL-3.0-only` matched neither spelling, over a package set this change doubled. Added `GPLv2`/`GPLv3` long forms and the `GPL-2.0-only`/`-or-later`, `GPL-3.0-only`/`-or-later`, `AGPL-3.0-only`/`-or-later` short forms. (Note the residual limitation: `--allow-only` fails a package only when *all* its licences are disallowed, so a dual-licensed `MIT OR GPL-3.0` still passes that half — `--fail-on` is the real guard.)
- **Two redundant installs removed from the licences job.** `pip install --require-hashes -r requirements.txt` was re-satisfied immediately by the dev superset on the next line, and `pip install pip-licenses` was both a no-op (it is pinned in the dev lockfile) and an unpinned, unhashed PyPI resolution sitting directly beneath two `--require-hashes` installs.
- **`uv.lock` deleted, not merely gitignored.** The ignore rule hid the 142-byte stub from `git status` while leaving it on disk, so `uv sync` in this checkout still produced an environment with none of the pinned runtime dependencies — the ignore made the problem *less* visible rather than fixing it. File removed; the rule stays so a regenerated stub cannot be committed.
- **Both regression tests were strengthened after review showed each had a hole.** The skew test compared only the intersection of the two lockfiles, so a runtime pin absent from the dev lockfile was silently excluded rather than flagged; it now asserts containment (`requirements.txt ⊆ requirements-dev.txt`), which is the invariant `-r requirements.in` actually establishes. The licence-parity test was blind to the very entry its docstring named: deleting the compound `Apache Software License; MIT License` from `ALLOWED_LICENSES` left both token sets equal — its halves are already separate members — while `tests/test_licenses.py` would fail on `sniffio` and `uvloop`. It now also compares segment counts. Both new guards were confirmed failing by injecting the exact scenario (`['fastapi']` removed; `18 segments vs 16`), then restored.

- **Second review round found the first rework had made things worse, and it is recorded rather than quietly amended.** Collapsing both lockfiles into one `pip-audit` invocation looked like the clean fix for the `if: success()` masking — but pip-audit raises `package idna has duplicate requirements` and aborts with **empty output** the moment the two files disagree on any version. Reproduced against the pre-fix tree: the combined form reports *nothing*, while the dev-only form correctly reports `idna 3.11 PYSEC-2026-215`. Version skew is precisely the condition signalling trouble, so the "fix" converted partial masking into total masking. Now a single audit of `requirements-dev.txt` alone, which the containment test proves is a superset of the runtime file.
- **`--fail-on` gained the guard it never had.** The changelog above calls it "the real guard" — `--allow-only` fails a package only when *every* one of its licences is disallowed, so a dual-licensed `MIT OR GPL-3.0-only` passes it — yet nothing asserted the denylist's contents. It also still missed the trove "or later" classifiers (`GPLv2+`, `GPLv3+`, `AGPLv3+`), which are more widely used than the plain forms that were added, plus the deprecated bare SPDX ids. Both widened and now asserted by `test_ci_licence_denylist_covers_every_copyleft_spelling_pip_licenses_emits`, as a floor rather than an equality.
- **`uv.lock` absence is now a test, not just an ignore rule.** `uvx` is invoked by `scripts/lib/helpers.sh`, so uv can recreate the stub at any time — and the ignore rule guarantees nobody would see it happen in `git status`.
- **The allowlist parity test used `re.search`**, binding to the first `--allow-only` in the workflow, so a second licence gate added later would drift unguarded behind the first one's green result. Now `re.findall`, asserting every occurrence.

- **Third review round: two more defects of my own, plus reuse.** The `uv.lock` guard justified itself with a mechanism that does not exist — it claimed `uvx` could recreate the file, but `uvx` is `uv tool run`, which builds an ephemeral environment and never writes a project lockfile. The docstring now states what is true, including that the guard cannot fire in CI at all (the file is gitignored, so a fresh checkout can never hold it) and is a local-developer guard only. Separately the lockfile parser was a hand-rolled regex that *silently skipped* any requirement form it could not read — direct references, `===`, marker-split pins — so an unparseable runtime pin would vanish from the containment check instead of failing it, and duplicate names resolved last-wins. Replaced with `packaging` (already pinned in both lockfiles): `canonicalize_name` and `Requirement`, with versions collected as sets so a double pin surfaces as a collision. The workflow is now parsed as YAML rather than scraped as text, so re-wrapping the folded `run: >-` licence gate — a byte-identical no-op to the shell — no longer reddens the build.

**Process note, recorded rather than glossed:** the regression tests landed in `489202b`, *after* the fix in `c76cec8`, contrary to the test-first rule in CLAUDE.md. They were verified by reverting the fix and watching them fail, which is real evidence but not the same as watching them fail before the fix existed.

### Security — dev lockfile carried a vulnerable `idna`, and no gate could see it — 2026-08-19

- **`requirements-dev.txt` pinned `idna==3.11`** (PYSEC-2026-215 / GHSA-65pc-fj4g-8rjx, fixed in 3.15). Commit `6656cad` patched `idna` to 3.15 in `requirements.txt` and never regenerated the dev lockfile, so **every CI run installed the vulnerable version** — the Lint and Test jobs both `pip install --require-hashes -r requirements-dev.txt` (`ci.yml:32`, `:58`). Production was never affected; it installs `requirements.txt`. The real cost was that tests ran against a different, vulnerable `idna` than production. Now pinned to **3.15**, matching the runtime lockfile exactly rather than drifting to a newer version — the regeneration changes exactly one line.
- **Duration: 91 days, not the "ten days" an earlier draft of this entry claimed.** `6656cad` patched the runtime lockfile on **2026-05-20**; the skew was found **2026-08-19**. The corrected figure matters because it rules out the cause the first draft named.
- **Root cause: nothing ever compared the two lockfiles.** `pip-audit` scanned `requirements.txt` only (`ci.yml:129`), so no check could see a CVE in a dev pin, and no check compared the files to each other. Both gaps are closed here — the audit now covers **both lockfiles as two independent steps**, the second marked `if: always()` so a runtime advisory cannot skip it, and `tests/test_lockfile_consistency.py` asserts the two files agree. (One invocation over both files was tried and reverted: it aborts on any skew. See the Infrastructure entry.) Verified the audit bites before adding it: against the pre-fix lockfile it reports exactly `idna 3.11 PYSEC-2026-215`; against the fixed one, clean.
- **`pip-compile` was *not* the cause, though it did block the repair at the end.** pip-tools 7.6.0 cannot import `stdlib_pkgs` from the `pip==26.2.1` this repo pins — reproduced in the project `.venv`. But that pin landed **2026-08-09** (`507d258`), so `pip-compile` ran fine for the first **81 of the 91 days**. An earlier draft asserted "even a maintainer who wanted to regenerate the dev lockfile could not", which is false for the overwhelming majority of the window and would have misdirected the next investigation. PR #287 (pip-tools 7.6.1) repaired it; this change is the first regeneration since.
- **The licence gate had the same blind spot** — it installed `requirements.txt` only, so a dev dependency adopting GPL/AGPL would pass green. It now installs `requirements-dev.txt` too. That exposed a real divergence: `tests/test_licenses.py` allows the SPDX short form `MPL-2.0` (which `hypothesis` reports) but the CI allowlist carried only the long form `Mozilla Public License 2.0 (MPL 2.0)`. The two allowlists are duplicated by hand and had silently drifted apart; `MPL-2.0` is added to the CI copy. Gate verified passing before the change was written — measured in the project `.venv`, which is evidence rather than proof: it holds packages in neither lockfile and is version-skewed on several, so the CI job installs a different set. The exact CI `pip-licenses` invocation was re-run against it and exits 0.
- **`uv.lock` is now gitignored.** An untracked 8-line stub declaring the project with **zero** `[[package]]` entries was sitting in the working tree, not ignored. Committed, it would have given the repo two lockfiles that completely disagree — `uv sync` installing none of the pinned runtime dependencies while `pip install --require-hashes -r requirements.txt` installs the real set.

- **Regression tests added** (`tests/test_lockfile_consistency.py`), because fixing the pin without them leaves the drift free to recur. One asserts every package pinned in *both* lockfiles carries the same version — it reports `{'idna': ('3.15', '3.11')}` against the pre-fix tree, which is precisely the skew nothing detected for 91 days. The other asserts the CI `--allow-only` allowlist and `tests/test_licenses.py::ALLOWED_LICENSES` agree, normalising both by pip-licenses' own `;` splitting so the compound `Apache Software License; MIT License` entry compares correctly; it reports `only in tests/test_licenses.py: ['MPL-2.0']` against the pre-fix tree. Both were confirmed failing by temporarily reverting the corresponding fix, then restored.

Every finding above surfaced from adversarial review of the routine Dependabot PRs #285/#286/#287, and each was reproduced independently before being acted on. Further reviews of *this* change found more — see the Infrastructure entry above.

### Documentation — ADR-0018 v3 §5.11: Steam credential custody decided, plus a designed fallback — 2026-08-19

- **ADR-0018 §5.11 rewritten (v3).** Two claims in the v2 text were wrong and are corrected in place. (1) v2 asserted Steam's prefill auth *"is not a bearer token and cannot be served over HTTP"* — false: the file holds a persisted session artifact (513 bytes; understood from prior investigation to be a SteamKit2 refresh-token JWT, though the encoding could **not** be re-verified this session — reading it is blocked as a live credential, tracked as OQ6). The correction holds regardless of encoding: a small file holding a token is as serveable as any other file. Transport was never the obstacle; renewal and custody semantics are. (2) Every prior draft discussed **one** Steam credential; there are **three**, at two privilege levels — Game_shelf's read-only Web API key, SteamPrefill's full-session badge, and DepotDownloader's separate `-remember-password` session, the last of which appeared in no earlier draft. Inventory verified against the live hosts 2026-08-18.
- **Renewal cadence corrected.** SteamPrefill's badge was replaced once between 2025-07-28 and 2026-04-14 (~261 days) with **no operator action**, and has not been rewritten in the 126 days since. The unattended re-auth cadence is roughly eight months, not the "~200 days then attended 2FA" an earlier session's note assumed — that note is superseded. Each run exchanges the stored refresh token for a short-lived access token; the stored token renews only near expiry.
- **Decision recorded (operator, 2026-08-19): single custody, distinct badges.** The service becomes sole custodian of all three credentials, but they are **not** merged into one shared token — #2 and #3 carry identical power, so merging saves no privilege while handing two independent programs one mutable secret to race on (the §5.7 hazard, and the shape of the live Epic defect in §2.4). The API key is never lent at all: the service calls `GetOwnedGames` itself and publishes entitlements. Delivery for the two badges is checkout/check-in over the agent's existing authenticated channel, which already holds read-write mounts on both stores. This supersedes v2's "Phase C, uncommitted" position on custody.
- **Fallback architecture designed, not adopted** — `docs/superpowers/specs/2026-08-19-mapped-credential-mount-fallback-design.md`. Replacing each tool's credential path with a network mount of the service's store was considered seriously and specified in full (transport, degraded-mode behaviour, divergence rules, failure-mode comparison, cutover, rollback, an eight-case test plan, and five open questions) so that it can be adopted on evidence rather than improvised. Not chosen now because renewal replaces the file by rename — which detaches a single-file mount and forces a whole-directory mount, dragging a 176 KB per-run file onto the share — because it makes prefill availability depend on cross-subnet reachability, and because NFS `AUTH_SYS` would carry a full account session in cleartext. §13 of that document states, deliberately, the five axes on which it beats the adopted design.
- **Adversarial self-review, part 1 — eight superseded passages corrected (2026-08-19).** Rewriting §5.11 in place left **eight** other passages in the ADR still asserting the position it supersedes: the intro summary (§Context), the §3 objection register, §3's "overstated for Steam" aside, the §4 phase list, §6 step 7, alternative D, and two lines of the closing summary. Two of them repeated verbatim the *"not broker-able / there is no token to serve"* claim that §5.11 v3 declares false. The worst asserted that the operator *"explicitly did not ask for one login for everything"* — written before he asked for precisely that consolidation, and actively misleading to a future reader. All corrected; every custody reference in the document now agrees.
- **Adversarial self-review, part 2 — two claims downgraded from fact to assumption, one rejection reason withdrawn (2026-08-19).** (a) *The badge is a JWT* was asserted as fact but never verified this session — reading `account.config` is blocked as a live credential, so it rests on a prior session's note. The fallback design's newest-`iat` divergence rule (R1) depends on it, and now says so. (b) *Renewal replaces the file by rename* was also unverified: same path, same 513-byte size, new mtime fits an in-place rewrite equally well. It was load-bearing — the sole reason single-file mounts were rejected — and **if it is wrong the fallback design becomes simpler and its hot-neighbour problem disappears**. Both are now tracked as **OQ6**, which notes an `inotify` watch on `Config/` answers the rename question without reading the credential at all. (c) §5.11's rejection of the mount cited NFS `AUTH_SYS` cleartext — an objection to a design the fallback spec does not propose, since it rejects NFS itself and specifies encrypted SMB3. That reason is withdrawn. Also replaces a citation to a non-repo memory file with the underlying live finding.
- **§6 step 1 corrected.** The claim that removing `GET /api/setup/qr/:launcher_id` "loses nothing (zero callers)" was wrong: `frontend/src/pages/Setup.jsx:207` calls it. The zero-caller claim is true of the TOTP *generators* (per C1), not of the endpoint. Removal is still safe, but only if the frontend builds the `otpauth://` URI from the submitted secret in the same change — `loadQR`'s catch block swallows failures silently, so deleting the route alone would leave a button that does nothing.

### Documentation — ADR-0018 supersedes ADR-0017 (rejected) on the ownership question — 2026-08-17

Records the full arc of the ownership-source decision, including the design that did not survive review.

- **ADR-0018 (Proposed)** — *Standalone Ownership Service: contract first, service on trigger.* Adopt the ownership **contract** now (full snapshot + monotonic generation id, hosted by Game_shelf, pushed to the orchestrator's proven `prefill_exclusions.py` reconcile pattern), harden the credential store in place because that is prerequisite work under every topology, and build the standalone service **only when a named trigger fires** — with its full specification recorded so that, if built, it is built right the first time. Specifies what ADR-0017 omitted: the credential **write** plane and its trust boundary, per-consumer scoped tokens (never the shared `ORCH_TOKEN`), key derivation with AAD binding and a tested rotation routine, per-launcher refresh mutex with persist-before-use, and human-in-the-loop as a first-class state.
- **ADR-0017 — rejected and removed.** Two independent adversarial reviews found its load-bearing evidence false on both sides of the decision (Battle.net is an unimplemented stub rather than the flagship credential risk — Ubisoft is the password holder; `epicCatalog.js` does couple to Game_shelf's schema; the return shape is named after `game_editions` columns; and Game_shelf already pushes *and* pulls in production with graceful degradation). Its nine verified errors are preserved in ADR-0018 §1 (C1–C9, plus R1 recording that ADR-0018 v1 itself answered a misstated requirement), so the record of what was wrong outlives the document. The number 0017 is retired, not reusable.
- **ADR-0018 v2** — revised the same day after the requirement was restated by the operator. v1's headline objection ("unattended everything is impossible") refuted a claim never made and was load-bearing in its decision to gate construction; with it withdrawn the decision reverses to **build, phased**. Adds **§5.12: a management web interface, required in Phase A** — add/edit/delete platforms, view logs, status board — which also resolves the security review's finding that a read-only API never specified where credentials are *entered*. That section sets an auth floor above Game_shelf's and records the `DELETE credentials` trap that would have un-owned 222 editions.
- **ADR-0016** — its invariant (*ownership is an explicit input, never inferred from cache contents*) stands unchanged and is the durable contribution. Two corrections noted inline: the circular enumeration is at `library_sync.py:103`, not `:89`, and there are **four** cache-derived enumeration sites rather than one — fixing only the first leaves new games visible but inert.

### Fixed — the manifest fetcher's recently-purchased safety net looked in the wrong directory — 2026-08-17

`_enumerate_app_ids` covers apps prefilled *outside* `selectedAppsToPrefill.json` by taking (has `.bin`) minus (has `.shas`) — a net added by the #213 follow-up specifically so a `--recently-purchased` game still gets its `.shas` sidecar. It read the `.bin` only from `steam_manifest_cache_dir`, but the agent's archive-sync loop writes newly-prefilled manifests to `steam_manifest_archive_dir`. The net that exists precisely for those games therefore never saw them.

- **Confirmed live 2026-08-17:** all 11 newly-purchased Steam games had their `.bin` in the archive and **zero** in the manifest cache, so none was ever a fetch candidate.
- **Fixed:** the `.bin` scan now unions both roots. The `.shas` side is unchanged, so the delta stays bounded and a run still cannot trigger a full-library DepotDownloader logon burst (#228).
- **Impact was latent, not active:** those games validate correctly from the archived `.bin`, so nothing was broken — the sidecar coverage simply never materialised. Same directory-mismatch shape as the archive-sync defect fixed earlier the same day.

### Fixed — a dying agent background task logged nothing, hiding failures indefinitely — 2026-08-17

Every fire-and-forget task in the agent (prefill, pull, manifest fetch, archive sync) was wired as `bg_tasks.add(task)` + `task.add_done_callback(bg_tasks.discard)`. `discard` releases the strong reference without ever inspecting the task, and asyncio only reports an unretrieved exception when the task object is garbage-collected — which for a task held in a set until it finishes means the traceback is discarded along with the reference. A task that raised simply vanished.

This is the reason the manifest-archive sync silently no-oped **for a week** before anyone noticed. `db/pool.py` already guarded its own tasks with `_log_bg_task_exception`; the agent never adopted the same discipline.

- **Fixed:** new `agent/background.py` with `track_background_task(task, bg_tasks)`, which holds the strong reference *and* attaches an exception-logging callback emitting `agent.background_task_failed` at error level with the task name, message and exception type. All four agent call sites now use it, so the two concerns can no longer be separated by accident — the exact way this bug arose.
- **Cancellation is deliberately not reported as a failure:** the lifespan cancels every tracked task on shutdown/redeploy, so logging that as an error would make each normal restart look like a crash and train operators to ignore the signal.
- Covered by four tests: a failing task logs, a successful one does not, a cancelled one does not, and the strong reference is still released when the task completes.

### Fixed — the manifest archive sync watched the wrong directory, so newly-prefilled games stayed invisible — 2026-08-17

The agent's lifespan started `manifest_archive_sync_loop` with `steam_manifest_cache_dir` (`/steamprefill-cache`) as its source. That is one of the roots `GET /v1/steam/prefilled-apps` already enumerates, and it is static — so the loop copied **0 files every cycle for a week**, and because its success log is guarded by `if copied:` it did so in complete silence.

Meanwhile the host prefill cron runs SteamPrefill with `HOME=/tmp`, so real manifests land in `steam_prefill_live_cache_dir` (`/tmp/.cache/SteamPrefill`) — a directory nothing synced, and which is lost when the agent container restarts.

- **Live impact:** 11 newly-purchased Steam games (Abyssus, Astroloot, Bloody Spell, Riftstorm, Swordcery + 6 Ghost Recon titles) were fully downloaded into lancache yet never appeared in the orchestrator, because their manifests never reached a root `prefilled-apps` enumerates. Confirmed on the live agent: 62 `.bin` files were pending in the live cache with 0 of them archived; the newest archived `.bin` predated them by a week.
- **Fixed:** the loop now watches `steam_prefill_live_cache_dir`. Regression test asserts the source *and* destination the lifespan wires up — the previous tests only asserted that a task existed, which is why the wrong directory went unnoticed.
- **Related:** the post-prefill capture (`_capture_prefill_manifests`) already used the live dir correctly, but only fires for agent-initiated prefills; host-cron prefills bypass it entirely, leaving this loop as their only path to the archive.

### Fixed — SteamPrefill could hang for days, and the single-flight gate could attribute one game's download to another — 2026-08-17

Phase 1 of the Steam-prefill-ownership plan (`docs/superpowers/specs/2026-08-14-steam-prefill-ownership-design.md`), reworked after an adversarial review found 16 defects in the first cut — three of which made the change a net regression. The orchestrator's Steam prefill path had no timeout and no mutual exclusion, leaving it strictly *less* safe than the host cron it may eventually replace: on 2026-08-12 a `SteamPrefill --force` run was found alive **5 days 18 hours** after logging `Prefill complete!` and never exiting.

- **Fixed — hang protection.** `SteamPrefillDriver` gains `timeout_sec` (default 36000s, matching the cron's `RUN_MAX`, setting `steam_prefill_timeout_sec`). A run past it is killed by whole **process group** (`SIGTERM` → `SIGKILL` after 60s), not just the direct child — the cron's own alert text admits its `timeout` kills only the `docker exec` client. The kill path now emits structured logs, including the SIGKILL escalation.
- **Fixed — orphaned process on shutdown.** `_run` had no `CancelledError` handler, and `CancelledError` is a `BaseException` that `except Exception` never sees (the UAT-11 `gevent.Timeout` shape). Since `start_new_session=True` detaches the child into its own group, an agent redeploy left SteamPrefill running with the gate already cleared — so the restarted agent would start a *rival* invocation against the same auth/cache, the exact corruption this work prevents. Cancellation now kills the group.
- **Fixed — the setting was inert.** `timeout_sec` was passed only in the lifespan's driver construction, which never runs: the eager `create_agent_app` assignment means its `if not hasattr(...)` guard is always false. `ORCH_STEAM_PREFILL_TIMEOUT_SEC` had no effect at all.
- **Fixed — cross-game attribution.** The single-flight gate ignored `app_ids` entirely, so a request for app 440 while 730 was running returned 730's `job_id` with 202. The control plane then wrote `cached_version` and `last_prefilled_at` for a game that was **never downloaded** — worse than the pre-gate behaviour, which at least prefilled it. Dedup now requires an identical request (`app_ids` **and** `force`); different work gets **409**. This also stops a `force=true` Repair (#203) being silently downgraded onto a running non-force run.
- **Fixed — wedge on an unknown job id.** `_in_flight_job_id` treated a missing job snapshot as still-running, so a stale gate returned a dead `job_id` forever and blocked all prefill until the process restarted. It now fails open, which is what its docstring always claimed.
- **Fixed — `fetch-manifests` raced the selection file.** `prefill_apps` temporarily overwrites `selectedAppsToPrefill.json`; the fetcher reads it. An overlap enumerated ~1 app instead of ~1100 and silently reopened the `.shas` coverage gap #213 closes. It is now gated behind the same in-flight check.
- **Fixed — client abandoned runs 8h early.** `AgentClient.steam_prefill` used the default 7200s poll ceiling against a 36000s agent-side timeout, so the control plane always gave up first — marking the game failed while SteamPrefill ran on, and (with the gate) blocking every later prefill for the remainder. It now uses a per-endpoint ceiling above the agent timeout, the same remedy `fetch_manifests` already used.
- **Fixed — timeout discarded the diagnostic.** `wait_for(communicate())` threw away everything printed before the hang — precisely what distinguishes "hung after finishing" from "hung mid-download". Output is now streamed into a bounded tail and returned with the timeout result.
- **Changed — scope.** `prefill_recent()` and `POST /v1/steam/prefill-recent` were dropped. They existed to give the orchestrator new-purchase discovery, but the host cron now runs `--recently-purchased` directly, leaving that code with no production caller; it belongs with the Phase 3 scheduling work that would actually use it. This also removes the prune-bypass hazard it carried.
- **Documentation:** the gate's docstring claimed the host cron's `flock` protected against overlap. It does not — the driver never takes that lock, so an agent run and a cron tick can still collide until the cron is retired. Corrected, along with a comment in `scheduler/jobs.py` that asserted a `--recently-purchased` host cron which had never existed (see ADR-0016).

### Fixed — a cached Steam game stuck at `not_downloaded` could never correct itself — 2026-08-16

Found during a live investigation into games showing no cache status. The gated sweep's candidate SQL (`jobs/handlers/sweep.py`) selects only `('unknown','up_to_date','validation_failed')`, and `library_sync`'s upsert deliberately preserved `status` — so a game recorded `not_downloaded` was never validated and had no path back, even when it was fully present in the cache. Live impact: 8 owned Steam games, including **Half-Life: Alyx**, **Killing Floor 2** and **Total War: PHARAOH DYNASTIES**, were prefilled and sitting in lancache while the orchestrator reported them as not downloaded. #250 had added `'unknown'` to the sweep for newly-*inserted* games; legacy `not_downloaded` rows from the pre-re-arch-③ ownership sync were not covered.

- **Fixed:** `library_sync`'s Steam upsert now resets `not_downloaded` → `unknown` when the app is present in the agent's prefilled manifest cache — direct evidence the game IS cached. The existing gated sweep then validates it and resolves the real status. Self-healing on the next 6-hourly sync; no data migration required.
- **Deliberately not** widening the sweep to all `not_downloaded` rows: 1355 of the 1363 have no cache evidence, so that would add ~1363 wasted validations per tick on a CPU-constrained host to catch 8 games. Only rows with cache evidence are reconsidered, so sweep churn is unchanged.
- **Scope:** only `not_downloaded` is reset; `up_to_date` and `validation_failed` are untouched (they are already sweep candidates, and resetting them would discard a real validation result). Covered by three tests including both negative guards.

### Infrastructure — ruff 0.16.2; Markdown excluded from the formatter — 2026-08-16

ruff 0.16 began formatting Python code blocks embedded in Markdown, which expanded the formatter's file set from 250 to 427 and would have failed CI's Lint job on 37 documentation files. Excluding `*.md` (the opt-out Astral's formatter docs prescribe) restores the previous file set exactly.

- **Not merely cosmetic:** the reformat rewraps `hashlib.md5(cache_key.encode())  # nosemgrep: insecure-hash-algorithms` in `docs/reference/security-scan-guide.md` across three lines, moving the suppression comment off the line it suppresses — a documented example that would have silently stopped being valid.
- Verified with the bump applied: `ruff check` clean, `ruff format --check` 250 files, `mypy` strict clean, full suite 1649 passed.

### Documentation — ADR-0016: ownership as an explicit input (Proposed) — 2026-08-16

Records the diagnosis behind 11 owned Steam games being permanently invisible to the orchestrator, and lays out the options for fixing it structurally. `library_sync` enumerates the Steam library from apps SteamPrefill has **already prefilled**, so ownership is inferred from cache contents — a game the cache has never held is indistinguishable from one that does not exist. Epic is unaffected (`library_enumerate()` is a real ownership API; counts agree exactly across both systems), which makes the asymmetry the defect rather than the architecture.

- **Establishes the invariant:** ownership is an explicit input, never inferred from cache contents.
- **Four options weighed:** host `--recently-purchased` (applied as an operational stopgap; does not satisfy the invariant), a direct Steam Web API ownership client, a Game_shelf ownership push, and a hybrid. Recommends the hybrid, with push-only direction, per-launcher freshness metadata that fails loud, and reconcile-then-prune for the 1363 licence-residue rows.
- **Status is Proposed** — the decision is not yet made. Four open questions are recorded (Steam credential, F2P inclusion, authority on conflict, residue disposal).
- **Also documents** that `scheduler/jobs.py:288` asserts a `--recently-purchased` host cron that has never existed; correcting that comment is owed by the implementing change.

### Fixed — Steam validation and purge silently ignored most of a multi-depot game's secondary depots — 2026-08-16

`locate_manifest_bins` globbed `.bin` manifests as `{app_id}_{app_id}_*` — true only for a game's primary depot. SteamPrefill names secondary depots `{app_id}_{depotGroupId}_{depot}_{gid}.bin` with a differing group id, so the old glob silently excluded them as candidates. Live investigation found Grim Dawn's 9 real depots: only 1 matched the old pattern; the locator fell back to a 51-day-old `.shas` sidecar for 5 more and found nothing at all for the remaining 3 — explaining why Grim Dawn, STAR WARS Jedi: Survivor, and Battlefield 2042 stayed `validation_failed` despite the host Steam prefill cron completing successfully every 6h. Design: `docs/superpowers/specs/2026-08-16-manifest-locator-depot-glob-design.md` (5 rounds of independent adversarial review).

- **Fixed:** the `.bin` glob widens to match the app id once instead of twice; `.shas` is unchanged (its naming is fixed, written only by this project's own fetcher).
- **Also affects `/v1/steam/purge`:** it shares the same lookup (`_steam_chunk_paths`), so purging a multi-depot game now deletes every depot's chunks, not just the ones the old glob happened to see. The shared-redist cross-game-deletion protection (`steam_shared_redist_depots`, #245) is keyed by depot id inside that shared function, independent of which glob found the file, so it is unaffected.
- **Deploy note:** every currently-`up_to_date` owned Steam game is re-validated on the next scheduled sweep tick (its candidate query already includes `up_to_date`, not just `validation_failed`) — see the design spec §6/§8 for the rollout runbook and decision rule.

### Fixed — Epic prefill fired on an interval anchored to container start, so its offset from the Steam cron drifted — 2026-08-14

The scheduled prefill driver (Epic-only; Steam is prefilled by the host SteamPrefill cron) used an `IntervalTrigger` of `library_sync_interval_sec`. APScheduler counts an interval from process start, so the gap between the host Steam cron and the orchestrator's Epic prefill was whatever the container's last restart happened to make it — observed at +1h58m — and moved silently on every restart. Nothing was broken by this, but the separation that keeps the two off each other's WAN was accidental rather than configured.

- **Fixed:** the job now uses `CronTrigger.from_crontab(..., timezone="UTC")`, so the slot is wall-clock and survives restarts.
- **Added:** `ORCH_SCHEDULED_PREFILL_CRON` (`scheduled_prefill_cron`), defaulting to `45 3,9,15,21 * * *`, validated fail-fast at settings construction like `validation_sweep_cron`.
- **Why that slot:** a fixed **+3h45m** after the host Steam cron. The NAS runs MDT and prefills at 00/06/12/18 local; because the UTC offset and the cadence are both 6h, that is also 00/06/12/18 UTC. The `:45` is not cosmetic — the validation sweep starts on the hour at those same hours and runs ~39 min, and it is platform-agnostic, so an Epic game validated while its prefill is still writing reports as a false partial. Starting at :45 lets the sweep drain first.
- **Documentation:** the `validation_sweep_cron` comment claimed the sweep was offset from an `epic 1/7/13/19` host cron. There is no Epic host cron — Epic has been orchestrator-owned since Piece 2, and the crontab on the NAS documents that it is deliberately absent to avoid double-prefill. Corrected to describe the real schedule.

Note for operators: the cross-launcher dedup this schedule feeds already exists and is unchanged — Game_shelf pushes the "already covered on a higher-priority launcher" set to `PUT /api/v1/prefill-exclusions/gameshelf/epic` daily (115 Epic games at time of writing), and `enqueue_scheduled_prefill` skips them.

### Fixed — bodiless HTTP errors rendered as a blank `HTTP 404:` — 2026-08-13

`OrchClient._request` built its error as `f"HTTP {status}: {detail}"` from the JSON body, falling back to `resp.text[:200]`. A response with no body — common from a reverse proxy — left nothing after the colon. This was worst in exactly the case it matters most: a wrong `--url`/`ORCH_API_URL` pointed at a host that does not serve the route. (#265)

- **Fixed:** a shared `_error_detail()` helper tests the **raw** value before any `str()` coercion, so the two cases that bypass a naive fix are handled: `{"detail": null}` coerces to the truthy literal `"None"` (rendering `HTTP 404: None`), and a whitespace-only value stays truthy while displaying as nothing. Both now report empty. A structured `detail` is still rendered — the API's own validation handler returns it as a **list** of per-field errors (as the #263 out-of-range 400 does), and treating a non-string as empty would hide the real failure.
- **Fixed:** the empty case falls back to static text plus the request the client made — `HTTP 404: no response body (GET /api/v1/games/7)`. Two phrases, chosen on whether a body arrived at all: nothing at all points at a misrouted `--url` or a proxy answering for a route the orchestrator never saw, while a body carrying no `detail` means the API answered but explained nothing.
- **Security:** the fallback deliberately does **not** use `resp.reason_phrase`. It is server-controlled — httpx decodes it as ASCII with `errors="ignore"` and h11 accepts any non-CRLF bytes — so ANSI escape sequences could be emitted into the operator's terminal. An earlier attempt in #261 used it and was reverted for this; a test now pins that it cannot come back. The synthesized text lives only in the human-facing message: `ApiError` carries no structured detail field, so nothing can branch on a string the server did not send.
- **Fixed:** the `401` branch coerced identically and had the same defect — a 401 carrying `{"detail": null}` raised `AuthError("None")`. It now shares the helper and falls back to the existing `check ORCH_TOKEN` hint.

### Added — `contains` filter operator + `game list --title/--offset` with a truncation footer — 2026-08-13

`orchestrator-cli game list` rendered only `data["games"]` and never read the `meta` envelope. The server caps `limit` at 500, so against a ~3,177-game library an operator saw exactly 500 rows with **no truncation indicator** and read that table as the complete set. Worse, `game list` is the only way to *discover* an id: #260 fixed `game block <id>` for any id, but ids past the cap remained unreachable because nothing could surface them. (#264)

- **Added:** a `contains` filter operator in `api/_query_helpers.py`, compiling to `LIKE ? ESCAPE '\'`. `%`, `_` and the backslash itself are escaped in the value — backslash first, since escaping it last would re-escape the backslashes just added and turn `\%` back into a live wildcard — and the result is wrapped as `%value%`. The wrapping happens in `build_where_clause`, **not** `parse_filters`, so `meta.applied_filters` echoes the substring the operator asked for rather than the SQL pattern derived from it.
- **Security:** the value reaches SQL only as a bound parameter; the emitted fragment is byte-identical whatever it contains. The Hypothesis property test in `TestSqlInjectionResistance` is extended to the new op, asserting exact-SQL equality across arbitrary text plus an odd-backslash check that every surviving metacharacter is genuinely escaped (a naive "preceded by a backslash" check passes for `\\%` — a literal backslash followed by a *live* wildcard).
- **Added:** `contains` is restricted to `str`-typed fields at `FilterAllowList` construction, so a LIKE against an integer column is a startup failure rather than a per-request surprise. The typed-string sentinels (`"timestamp"`) are excluded too: they are structured values with a format validator, not free text. Substrings are capped at `MAX_CONTAINS_LENGTH = 200` at the parse boundary — an unbounded pattern is an unbounded scan — which is a 400, not a slow query.
- **Added:** `title` joins the games filter allow-list with `ops={"contains"}` only. No `eq`: an exact-match op on a free-text column would mostly return nothing while looking like it worked.
- **Added (CLI):** `game list --title <substring>` (sent as `title_contains`) and `--offset` (rejected locally if negative, omitted from the request when 0). When `meta.has_more` is set, a footer now prints `showing N of TOTAL — use --offset N for the next page`, where N is the server's own offset plus the rendered row count, so following it pages forward instead of repeating the window. Every `meta` read is a `.get`: a response without the envelope still renders its table rather than raising.

### Fixed — an out-of-range `game_id` returned HTTP 500 instead of a validation error — 2026-08-13

`GET /api/v1/games/{game_id}` and the `prefill` / `validate` / `purge` triggers all typed the path parameter as a bare `int`, which in Python is unbounded. An id outside SQLite's signed 64-bit INTEGER range reached aiosqlite parameter binding and raised `OverflowError`. `Pool.read_one` wraps only `aiosqlite.Error` and the routes catch only `PoolError`, so nothing converted it: the request returned HTTP 500 plus an unhandled traceback — 5xx alerting tripped by trivially-reachable input. (#263)

- **Fixed:** a single shared `GameIdPath = Annotated[int, Path(ge=1, le=INT64_MAX)]` (new `src/orchestrator/api/routers/_path_params.py`) bounds the id on all four routes, so an out-of-range value is rejected at the validation layer before it can reach the DB. One alias rather than four inline literals, so the read path and the three trigger paths cannot drift apart.
- **Changed (contract):** id `0` and negative ids now answer **400** where they previously answered 404. The lower bound is not cosmetic — SQLite's INTEGER range is *signed*, so the negative end overflowed exactly like the positive end. Rowids start at 1, so no reachable row changes behavior.
- The status is **400**, not the 422 the issue text suggested: this app maps `RequestValidationError` to 400 globally (`api/main.py`), as the pre-existing `test_non_integer_id_returns_400` already asserted. `2**63-1` remains a legal id and still answers a clean 404.
- The four importing routers carry `# noqa: TC001`. Ruff sees an annotation-only use and offers to move the import into a `TYPE_CHECKING` block; that would break route registration, because FastAPI resolves the annotation at runtime and this module uses `from __future__ import annotations`.

### Security — pin transitive `h2` to 4.4.1 (GHSA-6hr6-w5qg-qmwg) — 2026-08-09

The CI dependency audit began failing on `h2==4.3.0`: **GHSA-6hr6-w5qg-qmwg** (medium) — *"duplicate Host header could facilitate request smuggling"*, vulnerable `<= 4.4.0`, fixed in `4.4.1`. `h2` is transitive via `httpx[http2]` (the orchestrator uses httpx as a client for Epic CDN pulls and agent RPC). Newly disclosed rather than a regression: main last ran green on 2026-07-22 and would fail this audit today.

- **Security:** `h2==4.4.1` pinned in `requirements.in`, following the convention already used there for `python-dotenv` and `starlette` — an explicit transitive override with the advisory cited inline, so a future `pip-compile` cannot silently regress it. httpx 0.28.1 requires only `h2>=3,<5`, so no httpx bump is needed.
- **Infrastructure:** lockfiles regenerated. `hpack` 4.1.0 → 4.2.0 (required by h2 4.4.1). In `requirements-dev.txt` the `--allow-unsafe` build-tool pins moved with the regeneration: `pip` 26.0.1 → 26.2.1 and `setuptools` 83.0.0 → 84.0.0 (dev lockfile only; not shipped at runtime).

### Fixed — `game block`/`unblock`/`show` failed for game ids past the first 500 — 2026-08-09

`orchestrator-cli game block <id>`, `unblock <id>`, and `show <id>` resolved a game id by fetching `GET /api/v1/games?limit=500` and scanning the result. The server caps that list at 500 rows, so any game outside the first 500 was unreachable — with ~3,177 games in the library, that was the large majority. Hit live while blocking 15 dead/delisted Epic apps (repeated Epic manifest API `HTTP 404`) after the cache-recovery incident: 13 of 15 could not be blocked, and the block-list had to be written directly, bypassing API validation. (#260)

- **Fixed:** `_resolve_app()` and `game_show()` now resolve via `GET /api/v1/games/{game_id}` through a shared `_fetch_game()` helper — correct for any id, and O(1) instead of fetching 500 rows. The detail endpoint already existed (#141); the list-scan and its "no detail endpoint exists" docstrings were stale.
- **Changed:** a missing id now surfaces the server's own `HTTP 404: game not found` instead of `game <id> not found (in the first 500)`, which described the removed list-scan and misled operators into thinking the game merely sorted too late. The CLI deliberately does **not** re-word the 404: three adversarial review rounds showed that re-wording required classifying the status, and every attempt conflated a missing *game* with a missing *route* (a wrong `--url`/`ORCH_API_URL` or a proxy), reproducing the very misdiagnosis this change exists to remove.
- `game prefill`/`validate`/`purge` were never affected — they POST to `/api/v1/games/{game_id}/…` and never resolved the id client-side.

- **Changed (exit codes):** `game block`/`unblock` now reject an API response whose `platform`/`app_id` is missing, non-string or empty, instead of sending the literal `"None"` to the block-list endpoint and reporting success at exit 0. `game show` renders its fields all-or-nothing so a malformed record cannot leave a half-written result that a redirect captures as a valid short record. Both path segments of the `unblock` DELETE are now percent-encoded — previously only `app_id` was, so a `/` or `#` in `platform` could re-target the request at a different block-list row.

Note (unchanged behavior, documented for operators): the block-list only gates **scheduled** prefill. An explicit force-prefill still runs on a blocked game, so a bulk force-prefill re-attempts known-dead apps.

### Changed — manual-downloads endpoint supports Amazon/Humble/Itch (space/dot launchers + files) — 2026-07-10

The manual-download listing (`GET /v1/manual-downloads/{launcher}` + control proxy) is extended so Game_shelf can diff Amazon, Humble Bundle, and Itch.io downloads against the owned library, not just GOG. (#222)

- **Changed:** the launcher-name allowlist widens from `^[A-Za-z0-9_-]+$` to `^[A-Za-z0-9 ._-]+$` (both agent and control routers), so folder names with a space or dot — `Amazon Games`, `Humble Bundle`, `Itch.io` — are reachable. Path traversal stays impossible (no `/`; the resolve-under-root guard rejects `.`/`..`).
- **Changed:** a new `?include_files=true` query lists loose installer/archive *files* (Humble/Itch downloads are single files, not per-game folders), not just directories. Default `false` keeps GOG/Amazon dir-only listing byte-identical (zero regression).
- **Changed:** `AgentClient.manual_downloads(launcher, include_files=False)` URL-encodes the launcher (spaces/dots) and forwards the flag.

### Fixed — newly-purchased Steam games stuck at `unknown` (new-purchase auto-coverage) — 2026-07-07

A Steam game bought and cached by the host `SteamPrefill prefill --recently-purchased` cron stayed `status='unknown'` in the orchestrator indefinitely (Game_shelf showed "Unknown"). Root cause: the scheduled *gated* validation sweep enumerated only `up_to_date`/`validation_failed` games, and there is **no scheduled *full* sweep** — so a row inserted at the default `unknown` (library_sync writes title+owned only) was never auto-validated by any cron. (`games.metadata` being NULL was a red herring: the validator reads the on-disk `.bin`/`.shas`, which the host had already written; the legacy depot metadata on older rows is vestigial pre-③ data.)

- **Fixed:** the gated validation sweep (`jobs/handlers/sweep.py::_CANDIDATE_SQL`) now also validates `unknown` **owned** games, so a recent purchase is auto-validated off its already-cached manifest within one 6h cycle (an uncovered `unknown` game returns `outcome='error'`, which validate leaves untouched — non-clobbering).
- **Changed:** the Steam manifest fetcher (`platform/steam/manifest_fetcher.py`) now also covers apps with a live `.bin` but no durable `.shas` — recent purchases downloaded outside the SteamPrefill selection — bounded to that delta so the first run never triggers a full-library DepotDownloader logon burst (#228). Wired via `manifest_cache_dir=steam_manifest_cache_dir` in `agent/app.py`.
- **Changed:** the selection reconcile (`scheduler/jobs.py::auto_classify_block`) now re-adds prefilled-but-not-excluded apps to `selectedAppsToPrefill.json`, so a recently-purchased download persists in `SteamPrefill --select-apps` and the durable prefill set (operator deselects, tracked as DB excludes, are still honored). No host-cron edit, no schema change, no 2FA; `games.metadata` untouched.

### Fixed — Steam validate/purge exclude shared Steamworks Common Redistributables depots (false-partial fix) — 2026-07-05

Go-live investigation: ~50 fully-cached Steam games flipped `cached → partial` on 2026-07-04 with **no game update**. Root cause: the DepotDownloader manifest fetcher (PR #213) started writing `.shas` sidecars that include the **shared Steamworks Common Redistributables depots** (app 228980 — VC++/DirectX runtime, depots 228981–228990) into each game's manifest. Those depots are shared across games and only ever *partially* cached, so the depot-scoping "drop depots with zero files present" rule couldn't exclude them (present > 0) — they dragged each game's percentage below 100%. A manifest containing depot 228990 (in 40 of the affected games) had never once validated as cached. The games' own content was fully cached the whole time.

- **Changed:** the shared steam validate/purge enumeration (`agent/routers/steam.py::_steam_chunk_paths`) now skips depots in the new `steam_shared_redist_depots` setting (default = the app-228980 set `228981..228990`, env-overridable via `ORCH_STEAM_SHARED_REDIST_DEPOTS`). Cache status now reflects a game's OWN content. Purge also skips them — it must never delete chunks other games share.
- Reversible + immediate: the next validation sweep re-marks the affected games `cached` with no re-fetch or WAN cost. A follow-up will fix the fetcher to stop writing redist `.shas` at the source.

### Added — F18 operator-driven cache purge (#37) — 2026-07-05

A reversible, operator-driven per-game cache purge: delete a game's cached chunk files, then let the existing validate/re-prefill path re-download a clean copy. Covers the failure modes the disk-stat validator can't (silent bit-corruption, crash-orphan partials, operator "wipe and re-fetch") without a proactive full-SHA-verification scheduler. Per ADR-0015 (`docs/ADR documentation/0015-operator-driven-cache-purge.md`, Accepted). Mirrors the validate flow: control enqueues a `purge` job → the data-plane agent (which alone holds the cache filesystem) enumerates the game's chunk paths exactly as validate does and `unlink`s the present ones → control sets `status='validation_failed'` so F5/F6 re-prefills.

- **Added:** agent `POST /v1/steam/purge {app_id}` and `POST /v1/epic/purge {app_id,version,cdn_base,raw_manifest_b64}` → `{deleted,failed,bytes_freed}`; `purge_chunks` disk primitive (`validator/disk_stat.py`); `AgentClient.steam_purge`/`epic_purge`.
- **Added:** control `purge` job handler (sets `validation_failed`, emits `game.purged` `{files_deleted,files_failed,total_bytes_freed}`); API `POST /api/v1/games/{game_id}/purge` (bearer, idempotent, in-flight dedup); CLI `orchestrator-cli game purge <game_id>`. (The API is keyed by `game_id` for consistency with the sibling prefill/validate triggers; ADR-0015 drafted `{platform}/{app_id}`.)
- **Data Model:** migration `0014_jobs_kind_purge.sql` — STRICT-table rebuild (mirroring 0009) adding `'purge'` to the `jobs.kind` CHECK plus `idx_jobs_purge_inflight` (partial UNIQUE on `game_id` where kind='purge' and in-flight) so `ON CONFLICT DO NOTHING` dedups concurrent triggers. Row-preservation + accept/reject verified; checksum pinned.
- **Security:** deletes are bounded by two layers — `cache_path` rejects any non-32-hex hash and asserts containment, and every purge routes its path list through `under_cache_root` (`agent/_paths.py`), which drops `..` traversal, symlink escape, and the cache root itself. Single-game scope, bearer auth on both hops, reversible (deleted chunks re-download from the CDN). Audit `docs/security-audits/f18-cache-purge-security-audit.md` (no findings).
- **Infrastructure:** the agent's lancache cache mount is relaxed `:ro → :rw` (the agent must be able to `unlink`). This is a deliberate defense-in-depth reduction (ADR-0015), bounded by the path guards + reversibility. The agent redeploy (`deploy-agent.sh`) must update the mount; the LXC redeploy is code-only. The Game_shelf "Delete from cache" button lands in a follow-up PR.

### Fixed — Epic scheduled_prefill loops (go-live fix): key off validation status, not version-diff — 2026-07-04

Go-live discovery: Epic games have **no version data** (the Epic library API returns no `buildVersion`, so `current_version` is always NULL), and the Epic prefill handler sets `cached_version = current_version` (NULL). Piece 2's `enqueue_scheduled_prefill` used a version-diff (`cached_version IS NULL OR cached_version <> current_version`), which is always true for Epic and can never be cleared — enabling the Epic scheduled prefill would have re-enqueued the **entire ~532-game non-excluded Epic library every 6h forever** (an infinite loop over the steal-bound agent), not a one-time wave.

- **Changed:** the Epic-scoped `enqueue_scheduled_prefill` now enqueues owned Epic games where `status <> 'up_to_date'` (not validated as cached) — bounding it to the ~19 genuinely-uncached games today. A prefill's enqueued validate flips status to `up_to_date`, removing the game from the set; the nightly disk-stat sweep re-validates so eviction/drift re-triggers. New Epic purchases (status `unknown`) are still picked up.
- Unblocks the Epic cutover (enable `ORCH_SCHEDULED_PREFILL_ENABLED=true` + retire the host EpicPrefill cron). Security audit `docs/security-audits/epic-prefill-status-based-security-audit.md` (no findings). Caught before the cutover was enabled — no production impact.

### Added — Manual-download folder listing endpoint (#222, agent + orch) — 2026-07-04

Games downloaded by hand (GOG / Humble / Itch / Amazon — launchers with no prefill automation) live in per-launcher folders on the lancache host (`/lancache/lancache/cache/GOG/<game>`, …). This exposes that listing so a coverage checker can diff the owned library against what was actually downloaded.

- **Added:** agent `GET /v1/manual-downloads/{launcher}` → `{launcher, present, entries}` (lists game folders under `manual_downloads_cache_path/<launcher>/`; filters non-dirs, `!*` control entries, dotfiles). New setting `manual_downloads_cache_path` (default `/data/cache` — the parent of the nginx hash cache; the agent already mounts it, so no new mount).
- **Added:** orchestrator `GET /api/v1/manual-downloads/{launcher}` proxying the agent + `AgentClient.manual_downloads()`.
- **Security:** the `{launcher}` path component is allowlisted (`^[A-Za-z0-9_-]+$`) at both hops and the agent re-asserts the resolved target is a direct child of the cache root — path traversal is impossible. Read-only; proxy never 500s (agent errors → 503). Audit `docs/security-audits/manual-download-checker-agent-security-audit.md` (no findings).
- The Game_shelf slug-diff coverage report (owned library vs these folders) lands in a follow-up. Only GOG has data today; Humble/Itch/Amazon folders are added when Karl downloads them.

### Added — MP-only prefill exclusion: multiplayer-only games flagged (#366) — 2026-07-04

A Steam game with a multiplayer category and NO single-player mode (e.g. Dota 2) is typed `game` by the store, so the type/name classifier couldn't catch it. Operator decision (Karl 2026-07-04): exclude multiplayer-only games from prefill — not worth the cache/WAN for a rare one-off play.

- **Data Model:** migration `0013_steam_app_info_categories.sql` adds nullable `has_single_player` / `has_multiplayer` INTEGER columns to `steam_app_info` (plain ADD COLUMN; NULL = categories not yet fetched; checksum pinned).
- **Changed:** `store.fetch_app_info` widens the appdetails fetch to `filters=basic,categories` and returns the two flags (derived from the store `categories` list); `library_sync` stores them and backfills rows whose flags are NULL (budget-bound, self-healing).
- **Changed:** `selection_classifier.classify()` flags `multiplayer-only` = has_multiplayer AND NOT has_single_player, but ONLY when both flags are known (an un-fetched game is never guessed). `auto_classify_block` + `GET /api/v1/selection/candidates` pass the flags through, so MP-only games are auto-excluded after their first download and pruned from `selectedAppsToPrefill.json` via Piece 1.
- Full suite 1495; security audit `docs/security-audits/mp-only-exclusion-security-audit.md` (no findings).

### Added — Game_shelf cross-launcher exclusion reconcile endpoint (Piece 3, orchestrator side) — 2026-07-04

Game_shelf holds the authoritative cross-launcher game identity (editions sharing a `game_id` across launchers). When an Epic game is already owned + cached on a higher-priority launcher (Steam self-prefills), its Epic copy is redundant. This lets Game_shelf push that set to the orchestrator so the Epic scheduled prefill (Piece 2) skips it — no name-matching re-implemented in the orchestrator.

- **Data Model:** migration `0012_prefill_exclusions_gameshelf_source.sql` widens `prefill_exclusions.source` CHECK to include `'gameshelf'` (standard rename-out → create-canonical → copy → drop table rebuild; loss-less; new checksum pinned in `CHECKSUMS`).
- **Added:** `PUT /api/v1/prefill-exclusions/gameshelf/{platform}` `{app_ids: [...]}` — self-healing reconcile that makes the `source='gameshelf'` exclude rows match the pushed set exactly. Insert `ON CONFLICT DO NOTHING` (never clobbers an operator `allow` or existing operator/classifier row); delete scoped to `source='gameshelf'` + platform (never touches operator/classifier rows); insert + delete in one transaction; idempotent. `app_ids` bounded (≤50 000, each 1–64 chars); unknown platform / bad id → 400.
- No scheduler change: Piece 2's `enqueue_scheduled_prefill` already skips any `mode='exclude'`.
- Full suite 1477; security audit `docs/security-audits/piece3-gameshelf-exclusions-security-audit.md` (no findings). Game_shelf-side compute + push lands in a separate Game_shelf PR.

### Added — Epic auto-download via the orchestrator (Piece 2) — 2026-07-04

SteamPrefill auto-grabs Steam purchases from the last 2 weeks, but **EpicPrefill never auto-downloads new games** — it only updates its list. So new Epic games silently never cached. The orchestrator now owns Epic: `library_sync` is registered on the cron for **epic** too (it was steam-only), and the scheduled prefill (`enqueue_scheduled_prefill`) is **scoped to `platform='epic'`** so it prefills uncached Epic games via the pure-Python F6 path — without double-prefilling every Steam game (SteamPrefill's job). Still gated by `owned`, block_list, and `prefill_exclusions`. `enqueue_library_sync(pool, platform)` is now parameterized; new `LIBRARY_SYNC_EPIC_JOB_ID` cron job. Full suite 1466; security audit `docs/security-audits/piece2-epic-auto-download-security-audit.md` (no findings). Deploy: set `ORCH_SCHEDULED_PREFILL_ENABLED=true` on the LXC + retire the host EpicPrefill cron.

### Added — Steam auto-prune of selectedAppsToPrefill.json (auto-classify actuator, Piece 1) — 2026-07-04

The #225 auto-classify-block wrote `prefill_exclusions` rows but gated the orchestrator's *own* scheduled prefill — which is disabled on prod, where the host **SteamPrefill cron** does the prefilling from `selectedAppsToPrefill.json`. So the exclusions never actually stopped Steam re-downloads. This wires the actuator to the file the host cron reads: after `auto_classify_block` classifies, it calls a new agent endpoint that reconciles `selectedAppsToPrefill.json` — **removes** classifier-excluded non-games and **keeps/re-adds** operator-'allow' games — so the next SteamPrefill run skips them. Download-once-then-block, per the operator decision.

- **`reconcile_selection`** (`platform/steam/selection_file.py`, pure/stdlib): removes exclude ids, ensures restore ids present, restore wins over exclude, drops non-integers.
- **`POST /v1/steam/prune-selection`** (`agent/routers/steam.py`, bearer): reconciles the file, preserving the ORIGINAL curated list once in a `.bak` sidecar; no-op writes nothing.
- **`AgentClient.prune_steam_selection`** + `enqueue_auto_classify_block` actuation (best-effort, never-raises) threaded through `SchedulerManager` / `api/main.py` (agent-enabled only).
- Reversible: `selection allow steam/<id>` → the game is restored to the selection on the next tick. Non-destructive (never deletes cache). Import-isolation preserved; full suite 1464; security audit `docs/security-audits/piece1-steam-prune-selection-security-audit.md` (no findings).


### Added — Auto-classify-block: stop re-prefilling non-games after they download once (#225) — 2026-07-04

The scheduled prefill downloads every owned game, so soundtracks / tools / SDKs / dedicated servers / demos got cached and re-cached on every cycle. New behavior (operator decision 2026-07-04 — "download everything, then classify and block after"): a new scheduler step, on the same interval as the prefill, runs the #229 classifier over owned Steam games that have been prefilled at least once and inserts an `exclude` row into the new `prefill_exclusions` table for flagged non-games. The scheduled prefill gains a `NOT EXISTS(... mode='exclude')` clause, so the next cycle skips them — the non-game is downloaded **once**, then never re-pulled.

- **`prefill_exclusions` table** (migration 0011): `(platform, app_id, mode ∈ {exclude,allow}, reason, source ∈ {classifier,operator})`, `UNIQUE(platform, app_id)`. `mode='allow'` is the operator's **sticky** override — the auto step's `ON CONFLICT DO NOTHING` + `NOT EXISTS` candidate filter never overwrite it, so an un-excluded game keeps caching and is never re-flagged.
- **`enqueue_auto_classify_block`** (`scheduler/jobs.py`, gated by `auto_classify_block_enabled`, default on): never-raises scheduler callback; idempotent. Steam-only (`steam_app_info` is Steam-only) — a game Steam types `game`, including a **multiplayer-only** title, is never auto-excluded (that stays a manual block; catching MP-only would need storing Steam's Multi-player categories, a follow-up).
- **Operator override API** (`api/routers/prefill_exclusions.py`, bearer): `GET` list, `POST /{platform}/{app_id}` set allow|exclude (source=operator), `DELETE` clear.
- **CLI** (`selection allow|exclude|unset|exclusions`).
- **Non-destructive:** only affects prefill scheduling; never deletes cache. Full suite 1451; security audit `docs/security-audits/issue-225-auto-classify-block-security-audit.md` (no findings).

### Changed — Selection classifier: drop `advertising` from the exclude types (#229 follow-up) — 2026-07-04

The first live `selection classify` run flagged real games — **Darksiders II** (50650) and **Eufloria** (41210) — because Steam types some real games' app_ids as `advertising`. Removed `advertising` from `_NON_GAME_TYPES` so the classifier stops producing those false positives. A genuine MP-only/promo entry typed `advertising` (e.g. COD BO2 Zombies) is now an operator judgement call, like a utility Steam types as `game`. Strictly reduces flagging — the parent-feature security audit still applies. (`platform/steam/selection_classifier.py`)

### Added — Prefill-selection exclusion classifier + `selection classify` CLI (#229) — 2026-07-03

Scheduled prefill pulls every app in the operator's `selectedAppsToPrefill.json`; soundtracks, dedicated servers, SDKs, tools, demos, and videos waste WAN pulls and cache space. New read-only review flags them as **candidates** to remove — it never edits the curated selection (the issue's own gate).

- **Classifier** (`platform/steam/selection_classifier.py`, pure/stdlib): `classify(app_type, name)` returns an exclusion reason for non-game store types (`music`/`application`/`tool`/`demo`/`video`/…) or a name match (`dedicated server`, `SDK`, `soundtrack`, `OST`, `benchmark`, `authoring tool`), else `None`. Name phrases are full (not a bare "server", which would over-match "Observer"). A genuine utility Steam types as `game` (e.g. Lossless Scaling) is deliberately NOT flagged — it stays an operator judgement call.
- **`GET /api/v1/selection/candidates`** (`api/routers/selection.py`, bearer-gated): classifies every app in `steam_app_info` (type + name cached by library_sync) and returns `{candidates: [{app_id, name, app_type, reason}], total_candidates, total_scanned}`. Read-only; 503 on pool failure.
- **`orchestrator-cli selection classify`** (`cli/commands/selection.py`): prints the candidates as a table with a "remove from selectedAppsToPrefill.json — nothing was changed" reminder.

26 new tests (classifier sweep, router happy/empty/401/503, CLI list/none); full suite 1415. Security audit: `docs/security-audits/issue-229-selection-classifier-security-audit.md` (no findings — read-only, no ReDoS, the selection is never mutated).

### Added — GET /api/v1/games/{id} single-game detail endpoint (#141) — 2026-07-03

The games API was list-only. Added `GET /api/v1/games/{game_id}` returning `{"game": {...}}` — a single game by numeric id with the **same** field set a list row carries (including the `blocked` flag and the latest validation chunk counts for a `Partial · N%` badge), so a consumer can fetch one game without paginating the whole library. 404 when no game has that id; 400 for a non-integer id (via the app's global validation handler); 503 on pool failure; 401 without a bearer token. The row projection (`_GAME_ROW_SELECT`) and the row→model builder (`_row_to_game_response`, incl. the metadata size-cap / malformed-row guards) were factored out of the list endpoint and are now shared by both, so list and detail can never drift in what a "game row" contains. All 472 API tests pass (9 new). Security audit: `docs/security-audits/issue-141-games-detail-endpoint-security-audit.md` (no findings — parameterized `?` lookup, fixed error bodies, cheaper than the list). (`api/routers/games.py`)

### Fixed — Manifest fetcher: retry transient DepotDownloader failures instead of losing the app (#228) — 2026-07-03

`cache fetch-manifests` failed nearly every app with `rc=1` / "A task was canceled. Lost connection to Steam" when DepotDownloader logged on back-to-back — Steam rate-limits rapid logons (this was misdiagnosed as expired auth; DD logs in clean, and a single spaced-out fetch always succeeds). The fetcher now distinguishes **transient** DD failures (Steam rate-limit / lost CM connection / logon timeout, matched by a narrow stderr regex plus a `subprocess.TimeoutExpired` catch → new `TransientFetchError`) from **permanent** ones (app not owned / no build → plain `RuntimeError`). `_run_with_retry` retries only transient failures with bounded exponential backoff (`manifest_fetch_retry_backoff_sec` × 2^attempt, capped 120s, up to `manifest_fetch_max_retries=3`); permanent failures raise immediately and are counted `failed` as before. The inter-logon delay default was also raised `3→8s` — 3s still tripped the limiter. A persistently rate-limited app is bounded by the retry cap and isolated, so it can never stall the rest of the sweep. (`platform/steam/manifest_fetcher.py`, `core/settings.py`, `agent/app.py`)

### Fixed — Epic manifest parse crash on games with prerequisites (2026-07-04) — 2026-07-04

Epic games whose manifest declares installer prerequisites (`prereq_count > 0`) failed to prefill with `malformed Epic manifest: … unpack requires a buffer of 4 bytes` or `UnicodeDecodeError: 'utf-16-le' … illegal surrogate` — e.g. Homeworld Remastered Collection, Homeworld: Deserts of Kharak, Midnight Ghost Hunt. The binary-manifest parser read `prereq_count * 4` FStrings from the ManifestMeta, but Epic writes `prereq_count` id strings plus name/path/args, so the loop over-ran the meta block into the ChunkDataList and interpreted chunk bytes as a bogus FString length (a huge UTF-16 read → illegal surrogate, or a read past EOF → struct error). Games with no prerequisites (`prereq_count = 0`) skipped the loop and parsed fine, which is why only a subset failed. Fix: the ManifestMeta body is not needed for chunk-path derivation (the version comes from the header) and `meta_size` already bounds it, so `_parse` now seeks straight to `meta_size` instead of walking the meta fields — provably non-regressive for working manifests (they land at the identical offset) and eliminating the over-read for all games. Verified live: Homeworld Remastered's real manifest now parses to 7887 chunks / 7.58 GB. (`platform/epic/manifest.py`)

### Security — Epic validator: no network / no auth at validate time (2026-07-01) — 2026-07-01

The new Epic disk-stat validator (`POST /v1/epic/validate` on the agent) performs zero network I/O and holds no credentials at validate time. It base64-decodes the manifest bytes it is given, derives cache-key paths, and stats local files — nothing else. The `cdn_base` and manifest bytes originate from the control-plane DB, where they were SSRF/traversal-validated at Epic prefill time: `fetch_manifest` enforces `_HOSTNAME_RE` (plausible public FQDN, no bare labels / IPs) on the CDN host and a `".." in cdn_base` guard before any download, and the manifest is capped during streaming (`manifest_size_cap_bytes`) and at decompression (`_MAX_DECOMPRESSED_BYTES = 256 MiB`). See `docs/security-audits/epic-validation-parity-security-audit.md`.

### Added — Epic disk-stat validation parity with Steam F7 (2026-07-01) — 2026-07-01

Epic games now get real per-chunk, on-disk validation — parity with Steam's F7 cache-stat validator — producing true `Partial · N%` badges, `up_to_date`/`validation_failed` status, and `validate-all` sweep coverage for Epic without any Epic API call at validate time.

- **Agent `POST /v1/epic/validate`** (`agent/routers/epic.py`, bearer-gated): accepts `{app_id, version, cdn_base, raw_manifest_b64}`, parses the Epic binary manifest, derives each chunk's lancache cache-key (`md5(identifier + cdn_base/chunk_path + "bytes=0-10485759")` — identical formula to Steam, proven live against real cached Epic chunks), stats `/data/cache` via the bounded cache-stat executor, and returns `{chunks_total, chunks_cached, chunks_missing, outcome, versions, error}` — the same shape Steam returns.
- **Present-if-any semantics** (`validator/disk_stat.py::validate_chunks_any`): a chunk counts cached if it exists under **any** of the configured Epic identifiers (`epicgames`, `egs-cloudfront-chunks.epicgamescdn.com`). Epic content is commonly cached under both; checking all identifiers catches chunks regardless of which CDN host served them at prefill time.
- **`epic_cache_identifiers` setting** (`core/settings.py`, env `ORCH_EPIC_CACHE_IDENTIFIERS`, comma-separated, default `["epicgames", "egs-cloudfront-chunks.epicgamescdn.com"]`): the set of lancache cache identifiers Epic content is stored under. Configurable so a new Epic CDN host can be added without a code change. Confirmed complete against the live lancache access log (62388 `epicgames` lines + 25625 `egs-cloudfront-chunks.epicgamescdn.com` lines on `ChunksV*`/`.chunk` requests).
- **`AgentClient.epic_validate`** (`clients/agent_client.py`): single `POST /v1/epic/validate` (300s timeout, same pattern as `steam_validate`). No polling — Epic validation is synchronous.
- **Platform-agnostic validate + sweep** (`jobs/handlers/validate.py`, `jobs/handlers/sweep.py`): `validate_handler` now accepts `platform='epic'`; `validate_game` dispatches by platform (Steam path unchanged; Epic reads the stored manifest + `cdn_base` from the DB and calls the agent). The sweep candidate SQL drops `platform='steam'`, so Epic games at `up_to_date`/`validation_failed` (and in `--full` mode, all Epic games) are now swept on the 6h/weekly cadence. `validate_one_game`'s recording (validation_history + games.status + chunks_cached/total) is reused unchanged — it was already platform-agnostic.
- **Cache-key proven live at scale**: 600 deduplicated Epic chunk URLs from the live access log → 587/600 (97.8%) present on disk; the 13 misses are chunks of one partially-evicted game, not formula errors.

### Data Model — migration 0010: `manifests.cdn_base` (2026-07-01) — 2026-07-01

- **`db/migrations/0010_manifests_cdn_base.sql`:** adds `cdn_base TEXT` (nullable) to the `manifests` table. Required for Epic disk-stat validation: the cache-key is `md5(identifier + cdn_base/chunk_path + slice)`, so `cdn_base` must be persisted alongside the manifest. Simple `ALTER TABLE … ADD COLUMN` — no table recreate. Pre-existing Epic manifest rows have `cdn_base=NULL` and return `outcome="error", error="no_cdn_base"` (status unchanged) until the next nightly Epic prefill re-populates `cdn_base` and self-heals. Steam manifest rows leave `cdn_base=NULL` (unused by the Steam validator).
- **`jobs/handlers/prefill.py`:** Epic prefill upsert now writes `manifest.cdn_base` (set by `fetch_manifest` from the signed CDN URI's directory path, stable per game version because lancache strips the short-lived query string).

### Fixed — Steam manifest fetcher: enumeration source + DepotDownloader session path (go-live, 2026-07-01) — 2026-07-01

Two bugs found during live go-live (both in `platform/steam/manifest_fetcher.py`), fixed with the operator's 2FA session preserved (no re-login):
- **Enumeration** now reads `selectedAppsToPrefill.json` (the operator's clean store app_ids) instead of unioning in `successfullyDownloadedDepots.json`, whose keys are content/depot ids DepotDownloader can't get an access token for (`Insufficient privileges`) — the `manifest_locator` module already flagged that file as an unreliable index.
- **DepotDownloader persists its `-remember-password` session in .NET IsolatedStorage under `$HOME`** (not the working dir), so the fetcher now runs DD with `HOME=<config_dir>` (the persistent mount) and `login_from_session` checks the IsolatedStorage `account.config` there. Live-verified: the preserved session authenticates as the operator and the selected apps fetch manifests cleanly.

### Added — Steam manifest-only fetcher closes the validation-coverage gap (2026-06-30) — 2026-06-30

Adds a new `fetch_manifests` job that runs DepotDownloader with `-manifest-only` to produce `.shas` sidecars (one chunk SHA per line) for every prefilled Steam app — without re-downloading any game content. This closes the validation gap where SteamPrefill only wrote a manifest `.bin` for apps with new content and pruned the rest via `clear-temp`, leaving ~747 of ~1077 prefilled apps returning `no_manifest_in_cache` and unvalidatable despite having ~13 TB of chunks on disk. The validator already reads `.shas` alongside `.bin`, so once a fetch run completes, the full prefilled set can be validated.

- **`platform/steam/manifest_fetcher.py`:** `DepotDownloaderManifestFetcher` self-enumerates the cached Steam app set from `successfullyDownloadedDepots.json` / `selectedAppsToPrefill.json` (auto-grows; nothing hardcoded), calls DepotDownloader `-manifest-only` per-app with per-app `except Exception` isolation (a crash on one app never aborts the batch) and a hard `except BaseException` boundary at the batch level, then writes `{app}_{app}_{depot}_{gid}.shas` sidecars into the manifest archive. A one-time interactive `docker exec` `--remember-password` login is the only credential step; every subsequent run is unattended (persisted login key). Loud total-failure raise when all apps fail (session likely expired).
- **`platform/steam/steamkit_manifest_parser.py`:** parses SteamKit2 `.manifest` (protobuf) files written by DepotDownloader `-manifest-only`, extracting chunk SHA1 hashes for the `.shas` sidecar.
- **`agent/routers/steam.py`:** `POST /v1/steam/fetch-manifests` starts the fetch job on the agent; single-flight guard returns the existing `job_id` when one is already running. `GET /v1/steam/fetch-manifests/{job_id}` polls status.
- **`clients/agent_client.py`:** `fetch_manifests()` POSTs to `/v1/steam/fetch-manifests` and polls to done with a 6-hour ceiling (vs. the default 2-hour — a full library fetch can take hours).
- **`jobs/handlers/fetch_manifests.py`:** control-plane worker handler dequeues `fetch_manifests` jobs, delegates to the agent via `agent_client.fetch_manifests()`, and records `fetched/skipped/failed/apps` in the job result.
- **`api/routers/fetch_manifests_trigger.py`:** `POST /api/v1/fetch-manifests` (bearer-gated) triggers an on-demand `fetch_manifests` job. No `/status` endpoint — use `GET /api/v1/jobs` to poll.
- **`scheduler/jobs.py`:** `enqueue_fetch_manifests` inserts a `fetch_manifests` job row (DB-deduped via `idx_jobs_fetch_manifests_inflight`, migration 0009). **`scheduler/manager.py`:** registers a weekly cron (`fetch_manifests_cron`, default `"0 5 * * 1"`, Monday 05:00 UTC — offset from the sweep at 03/09/15/21 and the host prefill crons).
- **`cli/commands/cache.py`:** `orchestrator-cli cache fetch-manifests` triggers an on-demand run.
- **`db/migrations/0009_jobs_fetch_manifests_unique.sql`:** partial-unique index `idx_jobs_fetch_manifests_inflight` (at most one queued/running `fetch_manifests` job at a time, DB-enforced).
- **Dockerfile:** DepotDownloader 3.4.0 linux-x64 binary pinned by sha256 (`a999dec6…`), downloaded and sha256-verified in the **builder** stage and `COPY`'d into the runtime stage — no `curl`/`unzip` in the runtime image. Self-contained .NET 8 build; no `.NET` runtime required. No new Python dependency.

### Fixed — UAT-13 hardening: status-page never-raises + deterministic manifest-capture path (2026-06-30) — 2026-06-30

UAT-13 adversarial review of #208/#209 surfaced two verified SEV-2 silent-failure modes (both confirmed *not* breaking the live deployment — hardening, fixed test-first). See #210, #211.

- **`api/routers/platforms.py` (#210):** `_live_steam_auth_status()` called `get_settings()` *outside* its try/except, so a settings failure (e.g. a future runtime reload with invalid config) would have propagated uncaught and 500'd the status page — violating the function's documented "Never raises" contract. `get_settings()` is now inside the try, so any failure falls back to the stored column value.
- **`platform/steam/prefill_driver.py` + `agent/app.py` (#211, prevention):** the capture's source path assumed the agent's `HOME=/tmp` but nothing enforced it — a deploy that omitted the env would silently strand SteamPrefill's manifests and re-introduce the false-Partial bug. `SteamPrefillDriver` now accepts `home` and pins the SteamPrefill subprocess `HOME` (derived from the same `steam_prefill_live_cache_dir` the capture reads), so SteamPrefill writes where the capture reads *by construction*. Identical live behavior (`HOME` stays `/tmp`); the control-plane fallback driver is unchanged (it delegates to the agent).
- **`agent/routers/steam.py` (#211, observability):** after a successful prefill, the agent now logs a `steam_prefill.live_cache_missing` **warning** if the live cache `/v1` dir is absent — the unambiguous HOME-drift symptom — so a path mismatch is loud instead of a silent `copied=0`. Does not false-positive on the normal already-archived→0-copied case. 5 new tests; no migration.

### Fixed — False "Partial" badges: validate now pins to the prefilled manifest gid + captures agent manifests (2026-06-30) — 2026-06-30

A force-prefilled game (e.g. "All Hail the Orb") could sit at a stable "Partial · 71%" even though it was fully cached for its current version. Root cause (live-traced): the agent runs SteamPrefill with `HOME=/tmp`, so SteamPrefill writes its manifest to `/tmp/.cache/SteamPrefill` — **not** the host cache (`steam_manifest_cache_dir`) the durable archive-sync reads — so agent-driven (force-)prefills' manifests were never archived. The validator then fell back to the **newest archived manifest by mtime**, which for these games was a months-old build; the chunks unique to that stale version no longer exist, so they counted "missing" forever and no prefill could close the gap.

- **`agent/routers/steam.py` `steam_validate`** now reads SteamPrefill's own `downloaded_state()` (`successfullyDownloadedDepots.json`) and pins manifest selection to the **gid that was actually prefilled**, per depot — so validate measures the current version, not the latest manifest on disk. Falls back to newest-by-mtime per depot when there's no record (and tolerates a missing/unreadable record).
- **`agent/manifest_locator.py` `locate_manifest_bins`** gains a `prefilled_gids` per-depot *selection preference* (the cache is still the source of truth; the gid record is not used as an enumeration index — consistent with the module's existing rationale).
- **`agent/routers/steam.py` `start_prefill`** captures the manifests SteamPrefill wrote to its HOME cache into the durable archive after a successful prefill (reusing the existing append-only sync primitive), so the prefilled gid's manifest is available to validate. A capture failure never fails the prefill job.
- **`settings.py`:** `steam_prefill_live_cache_dir` (default `/tmp/.cache/SteamPrefill`, the agent's `$HOME/.cache`). No migration. 13 new tests. (One-time: existing stranded manifests in the agent's HOME cache are backfilled into the archive at deploy so already-prefilled games clear without a re-prefill.)

### Fixed — Steam auth status was a stale orphaned column; now sourced live (2026-06-30) — 2026-06-30

`GET /api/v1/platforms` (read by the CLI `status` and the Game_shelf cache dashboard) reported Steam's `auth_status` from the `platforms.auth_status` DB column — but that column has had **no Steam writer since re-arch ③c** (the legacy ValvePython worker that wrote it was deleted), so it was frozen at a stale `expired` and would have read `expired` forever regardless of the real SteamPrefill session (which was healthy — `--force` prefills ran fine). The fix overrides the **steam** row's `auth_status` with the same LIVE signal `/health` already uses — `agent_client.auth_status()` when `agent_enabled`, else `prefill_driver.auth_status()`, each of which stats the persisted `account.config` — and clears the equally-stale `last_error`. Defensive: when the signal can't be determined (agent down / no driver / any error) it falls back to the stored value and never raises. Epic is unchanged (it has a real writer). `api/routers/platforms.py`; 6 new tests; no migration.

### Fixed — Agent-RPC resilience: a transient connect blip no longer kills a long job (2026-06-30) — 2026-06-30

UAT-12. The control plane reaches the data-plane agent over HTTP with no retry, so a single transient `ConnectTimeout` — e.g. the agent's single uvicorn listener briefly CPU-starved by a heavy `SteamPrefill --force` on the steal-bound VM, lagging `accept()` past the 10s connect timeout — failed the **entire** multi-hour job. Observed live (A Plague Tale `--force` left a residual gap until a clean re-run reached 99.998%).

- **`clients/agent_client.py`:** bounded **connect-phase retry in `_request`** (`ConnectError`/`ConnectTimeout`/`PoolTimeout` mean the request never reached the agent → safe to retry any method, no duplicate side effects; default 2 retries with backoff). Connect timeout **10s → 15s** absorbs brief accept-lag in one attempt; poll interval **0.5s → 3s** cuts the connect count ~6×. One change hardens the Steam-prefill poll, Epic `pull` poll, `steam_validate`, and `library_sync`, and largely stops `/health` flapping. HTTP-status errors and `agent job failed` still propagate immediately; non-connect transport errors are not blind-retried (POST-safety).

### Fixed — Force-prefill dedup-upgrade TOCTOU race (2026-06-30) — 2026-06-30

UAT-12. The force dedup-upgrade `UPDATE jobs SET payload=? WHERE id=?` (from the force-prefill feature below) had no state guard: if the worker claimed the queued prefill (→ `running`, reading its non-force payload) between the API's dedup read and the UPDATE, the UPDATE rewrote the running job's payload to `force=true` — so the DB falsely recorded that force ran when it didn't. Added `AND state='queued'` + rowcount-aware logging (only log `force_upgraded` when it actually applied; otherwise a too-late dedup hit). `api/routers/prefill_trigger.py`.

### Added — Force prefill option (`--force` / `?force=true`) (2026-06-29) — 2026-06-29

A normal prefill skips any app SteamPrefill's own state already considers complete, so a game left `partial` by **lancache eviction** (chunks evicted from disk, but SteamPrefill still records them as downloaded) is never refilled — triggering a plain prefill does nothing. A **forced** prefill re-requests *every* chunk (SteamPrefill `--force`): lancache serves still-cached chunks as LAN hits and re-fetches only the evicted/missing ones from the Steam CDN, repairing the partial. It never re-downloads a whole game from the internet — only the genuinely-missing chunks cost WAN.

- **API:** `POST /api/v1/games/{id}/prefill?force=true` (bearer-gated; default false → fully backward-compatible). The flag rides in the job's existing `payload` column as `{"force": true}` — **no migration**.
- **Dedup upgrade:** a force request that dedups onto a still-**queued** non-force prefill rewrites that job's payload to force, so the in-flight dedup (migration-0006, one prefill per game) doesn't silently swallow the force; a **running** prefill is returned unchanged (can't switch mid-run).
- **Handler (`jobs/handlers/prefill.py`):** `_steam_prefill` parses `payload.force` (robust to NULL / non-JSON → False) and threads it through the existing `force=` seam to `SteamPrefillDriver.prefill_apps` / the agent's `POST /v1/steam/prefill`. **Steam only**; Epic ignores it.
- **CLI:** `orchestrator-cli game prefill <id> --force` / `-f`.
- Re-introduces a per-job force the 2026-06-23 CORE-2 cleanup removed as a *dead* top-level key — now sourced from the `payload` the worker actually selects, so it is live, not dead.

### Changed — Validator scopes to prefilled depots; reads `.shas` manifests (2026-06-29) — 2026-06-29

Fixes multi-language Steam titles showing a permanent "Check failed". The validator located **every** depot in an app's manifest set, but SteamPrefill only prefills the operator's selected language/OS depots — so other-language depots (never downloaded) dragged games like Dota 2 (44% cached) and BG3 (53%) to a perpetual `partial`/`missing`.

- **Depot-scoping (`agent/routers/steam.py`):** validation now stats chunks **per depot** and **excludes any depot with zero chunk files on disk** (never prefilled — all chunks absent). Exclusion gates on *presence*, not readability: a depot whose files exist but are unreadable (mode-000, #76/#128) or empty is **kept** and counted in full, so that corruption stays a visible gap instead of being silently dropped as "never prefilled". If *no* depot has any files present the app is `missing` over the union (never a false `cached`); an empty manifest set is still `cached`. Excluded depots are logged (`steam_validate.depots_excluded`). (A depot fully evicted to 0 files is indistinguishable from never-prefilled and is excluded — accepted, as whole-depot eviction-to-zero is rare under per-file LRU.)
- **`.shas` manifest support** (lands via the independent-fetcher commit): `locate_manifest_bins` globs both `.bin` and `.shas`, and the validate handler parses `.shas` sidecars (one SHA per line) via `parse_shas` — letting the validator cover apps SteamPrefill never wrote a `.bin` for.

### Changed — Scheduled validation sweep now every 6 hours (2026-06-29) — 2026-06-29

- `validation_sweep_cron` default `"0 3 * * 0"` (weekly) → `"0 3,9,15,21 * * *"` (every 6 h at 03/09/15/21 UTC), offset from the host prefill crons (steam 0/6/12/18, epic 1/7/13/19, gog 4/16) so a sweep never overlaps a prefill burst. Keeps cache statuses fresh as eviction/permission drift accumulates. Override via `ORCH_VALIDATION_SWEEP_CRON`.

### Added — Latest-validation chunk counts on `GET /api/v1/games` (2026-06-28) — 2026-06-28

`GET /api/v1/games` now returns `chunks_cached` and `chunks_total` per game, sourced from the **newest** `validation_history` row (by `started_at`, `id` tie-break) via correlated scalar subqueries — same EXISTS-not-JOIN rationale as `blocked`, served by `idx_vh_game`. Both are `null` for games that have never been validated. This lets a UI render a "Partial · N%" badge for `validation_failed` games (and a cached-fraction for any game) without a second round-trip to `validation_history`. Purely additive to the response model; no migration.

### Added — Durable Steam manifest store + validate-all backfill (2026-06-24) — 2026-06-24

Lets the orchestrator validate the *entire* prefilled Steam library, not just the subset SteamPrefill currently has a fresh manifest for. SteamPrefill only writes a manifest `.bin` when an app has new content (and treats saved manifests as temporary via `clear-temp`), so its cache covered ~330 of ~1077 prefilled apps; the other ~747 returned `no_manifest_in_cache` and could never be validated though their ~13 TB of chunks were on disk.

- **Durable manifest archive (agent):** a new append-only archive (`steam_manifest_archive_dir`, default `/manifest-archive`) the agent copies every manifest `.bin` it sees into, immune to SteamPrefill `clear-temp`. Validate + enumerate now read the **union** of the live cache and the archive, newest-`.bin`-per-depot by mtime (which also fixes manifest version drift). An absent/unmounted archive dir is a no-op — byte-identical to prior behavior.
- **Periodic archive sync (agent):** a background task (`manifest_archive_sync_interval_sec`, default 1800 s; `0` disables) copies new manifests into the archive before any pruning, with an mtime-settle guard so half-written files are skipped, append-only and per-file fault-isolated.
- **`POST /api/v1/sweep` + `orchestrator-cli cache validate-all`:** trigger a one-shot full validation sweep (`payload {"full": true}`) over EVERY steam game — the validate-all backfill that flips genuinely-cached games to `up_to_date` after seeding the archive. The endpoint reports the actual queued sweep's mode and whether this call queued it; the CLI warns when a non-full sweep is already in flight (so a dedup never masquerades as a backfill).

### Changed — F13 sweep gains a full mode (2026-06-24) — 2026-06-24

- The scheduled-sweep handler honors a `full` flag on the job payload: `full` validates all steam games (`… WHERE platform='steam'`), the default keeps the status-gated candidate set (`up_to_date`/`validation_failed`). The weekly cron stays status-gated; `enqueue_validation_sweep(*, full, source)` carries the flag. No migration — reuses the existing `jobs.payload` column and the `idx_jobs_sweep_inflight` dedup.

### Changed — Re-arch ④ control-plane-to-LXC prep (2026-06-23) — 2026-06-23

Makes the control plane safe to run off-host (the final re-architecture step: brain → Proxmox LXC, agent stays on the UGREEN NAS). Code merged + Phase 0 live-verified on the NAS; the cutover itself is the operator runbook below.

- **Validator health gate is agent-aware (§3a):** when `agent_enabled`, `validator_self_test` sources `validator_healthy` from the data-plane agent's `GET /v1/health` (which now reports it, run against the agent's mounted cache) instead of stat-ing a local cache path the LXC won't have. The boot gate and the F13 sweep both pass `agent_client`; flag-off keeps the local-stat path byte-identical.
- **AgentClient connection reuse (§3b-1):** one persistent `httpx.AsyncClient` reused across calls, closed on lifespan shutdown — the cross-host control→agent link no longer rebuilds a client per request. The per-call 300s validate timeout is preserved.
- **Agent import decoupling (§3b-2 / ARCH-4):** moved `detect_non_loopback_bind` → `core/net.py` and the pure middleware constants → `api/_constants.py` so the data-plane agent process no longer transitively imports `api.main` or `db.pool` (proven by a subprocess import-graph guard).

### Documentation — LXC cutover runbook (2026-06-23) — 2026-06-23

- `docs/deploy/lxc-cutover-runbook.md`: the operator cutover (provision → parallel bring-up → atomic flip → live-verify) + rollback for moving the control plane to the Proxmox LXC.

### Removed — Code-review SEV-4 housekeeping (review 2026-06-23) — 2026-06-23

- Deleted the dead `adapters/{steam,epic}` + `status/` stub packages (imported nowhere; superseded by `platform/{steam,epic}`).
- Removed the dead CLI `auth steam` command — it POSTed to `/api/v1/platforms/steam/auth`, deleted in ③c (Steam auth is host-side SteamPrefill now). Epic auth + `auth status` remain.

### Changed — Code-review SEV-4 housekeeping (review 2026-06-23) — 2026-06-23

- **SEC-4:** Epic `AuthCodeBody` now sets `extra="forbid"`, matching the input-validation convention of the other request bodies (an unknown field is rejected with 400).
- **NAME-6/5:** collapsed the redundant `_steam_library_sync` pass-through wrapper into the real handler, giving symmetric `_steam_library_sync` / `_epic_library_sync` names.
- **NAME-9:** removed stale `steam_session_path` references from comments/docstrings (the setting was deleted in ③c).

### Documentation — ADR amendments (review 2026-06-23) — 2026-06-23

- **ARCH-1:** ADR-0013 (Steam subprocess isolation) marked **superseded** by re-arch ③c — the gevent/ValvePython worker it describes was deleted.
- **ARCH-2:** ADR-0001 amended — the Steam-subprocess thread + `adapters/` layer it described are no longer live (re-arch ②/③).

### Security — Code-review SEV-3 batch: SSRF + OOM hardening (review 2026-06-23) — 2026-06-23

- **SSRF (SEC-2/NEW-8):** the agent `/v1/pull` `host` field becomes the Host header lancache uses to pick an upstream, so an IP-literal / internal / port-or-path host could drive lancache to proxy-fetch arbitrary hosts (e.g. the `169.254.169.254` cloud-metadata endpoint). It's now validated as a plausible public FQDN, mirroring the Epic CDN-host guard (Steam + Epic CDN FQDNs still pass).
- **OOM (NEW-4):** the Epic manifest size cap was checked only after the full body was buffered. The download now streams with an incremental cap that aborts as soon as the running total exceeds the limit — a hostile/misbehaving CDN can no longer OOM the prefill.

### Fixed — Code-review SEV-3 batch: robustness/lifecycle (review 2026-06-23) — 2026-06-23

- **NEW-1:** the data-plane agent had no lifespan shutdown; on redeploy the dedicated cache-stat thread pool was leaked and in-flight prefill/pull tasks abandoned. The agent now cancels pending background tasks and shuts the executor down on stop.
- **COR-4:** `enumerate_library` paginated with an unbounded `while True`; a server returning a repeated cursor (or endless distinct cursors) could loop forever. Added repeated-cursor detection + a page-count backstop.
- **MEM-2/COR-7:** `AgentClient._post_then_poll` polled forever with no deadline and raised a raw `KeyError` on a 202 body missing `job_id`. Added a bounded poll deadline (`poll_timeout_sec`) and a clean `AgentError` on a malformed 202.
- **COR-2:** the SteamPrefill `.bin` parser surfaced any ChunkId bytes as a "SHA"; a non-hex / wrong-length / uppercase value would derive a wrong cache key and report a false miss. It now drops anything that isn't a 40-char lowercase-hex SHA1.
- **COR-5:** `EpicClient` token refresh wasn't serialized; concurrent callers double-spent the rotating (single-use) refresh token, invalidating the session. Refreshes are now serialized with a lock + a token-changed double-check so the loser reuses the fresh token.

### Removed — Code-review SEV-3 batch — 2026-06-23

- **CORE-2:** removed the dead prefill `force` flag — it was read from a job key the job row never carries (always `False` in production). The agent/driver `force` parameters remain (default `False`) for deliberate future use.

### Fixed — Code-review SEV-2 batch (multi-agent review 2026-06-23) — 2026-06-23

Four SEV-2 robustness/lifecycle defects found by a full-project review, fixed test-first:

- **Security/Logging (LOG-1):** `configure_logging()` was defined but never called in any production entrypoint, so the API and agent ran structlog's default `ConsoleRenderer` — the JSON one-line-per-event contract and the secret-redaction processor were silently absent. Now wired into `create_app()` (API) and `agent.__main__.main()` (agent) before the first log line.
- **Stability (CORE-1):** `Pool.write_transaction()` left the single writer connection mid-transaction if `COMMIT` failed (e.g. `SQLITE_BUSY`, which doesn't trip writer replacement), wedging every subsequent write with "cannot start a transaction within a transaction" until restart. The COMMIT is now wrapped with a best-effort `ROLLBACK`, mirroring `execute_write`.
- **Stability (COR-1):** the agent's `POST /v1/steam/validate` 500'd on a single corrupt/foreign `.bin` in the SteamPrefill cache (non-numeric depot field / unreadable file). Each manifest is now parsed in isolation — a bad one is logged and skipped; if every manifest fails, the endpoint returns a graceful `outcome="error"` instead of crashing the validate job.
- **Memory (MEM-1):** `AgentJobStore` grew unbounded on the long-lived agent (a `_Job` retained forever per prefill/pull/validate). It now bounds retention, evicting the oldest **terminal** (done/failed) jobs past a cap while never dropping a running job mid-flight.

### Removed — Legacy ValvePython Steam worker (re-arch ③c) — 2026-06-22

The gevent/`steam[client]` subprocess worker is fully deleted now that the data-plane agent owns Steam prefill, validation, and library enumeration via SteamPrefill (re-arch ① + ② + ③a/③b, all live).

- **Deleted** `platform/steam/{worker,client,protocol,session,enumerate}.py` (the worker, its IPC client, NDJSON protocol, session metadata, enumerate helpers), the `manifest_fetch` job handler + its `POST /api/v1/games/{id}/manifest/fetch` route + the `game manifest` CLI command, and the Steam `auth*` endpoints (`POST/GET /api/v1/platforms/steam/auth*`). Epic auth (separate router) is untouched.
- **Removed** the `venv-steam-worker` Docker build stage + `requirements-steam-worker.{in,txt}` (smaller image, no gevent), `Deps.steam_client`, and the worker settings (`steam_worker_*`, `steam_session_dir`, `steam_session_path`).
- The `steam_validate_via_agent` / `steam_enumerate_via_prefill` flags are collapsed — validate and library_sync now go through the agent unconditionally.

### Changed — validate + library_sync delegate to the agent unconditionally — 2026-06-22

- `validate_game` resolves the game's `app_id` and calls the agent's `/v1/steam/validate`; the legacy DB-manifest + `manifest_expand` + local cache-key path is gone.
- Steam `library_sync` always enumerates the prefilled library via the agent (`prefilled_apps` → Steam store type filter). The `manifests.raw` column is retained (Epic prefill writes it; the deferred F7-Epic validation will read it).

### Security — LAN-bind source-IP allowlist + fail-closed boot guard — 2026-06-18

- Source-IP allowlist (`SourceAllowlistMiddleware`) gates all API paths to loopback + `ORCH_ALLOWED_SOURCE_IPS` when bound off-loopback; defense-in-depth over the bearer token for LAN exposure.
- Fail-closed boot guard: a non-loopback bind with no `ORCH_ALLOWED_SOURCE_IPS` refuses to start.

### Added — `ORCH_ALLOWED_SOURCE_IPS` source-IP allowlist setting — 2026-06-18

- `ORCH_ALLOWED_SOURCE_IPS` setting (comma-separated IPs/CIDRs) + `Settings.allowed_source_networks`.

### Infrastructure — LAN-exposure deploy recipe documented — 2026-06-18

- Documented LAN-exposure deploy recipe (LAN-scoped docker publish + host nftables rule) in README.

### Added — F8 block list + scheduled prefill driver (version-diff) — 2026-06-17

The orchestrator becomes the automatic **Steam+Epic prefill driver** (completes F12's "diff enqueues prefills"): a 6h cycle prefills only the games that actually changed, with an operator block-list to exclude games.

- **Block-list REST resource** (`GET/POST/DELETE /api/v1/block-list`): paginated wrapped envelope + allow-list filters (`platform`/`source`), idempotent POST (`201` new / `200` existing, accepts an unknown `(platform, app_id)` for pre-blocking), idempotent DELETE (`{removed: 0|1}`). `block_list` is the single source of truth — no schema change (the table shipped in `0001_initial.sql`).
- **CLI** `game block <id> [--reason]` / `game unblock <id>` (resolve id→`(platform, app_id)` via the list, then POST/DELETE), and a `BLOCKED` column on `game list`. New `OrchClient.delete`.
- **`games.blocked`** (bool) on `GET /api/v1/games` via a correlated `EXISTS` subquery (no JOIN → no filter-clause ambiguity).
- **Scheduled prefill driver** (`enqueue_scheduled_prefill`, registered on the library-sync interval, `scheduled_prefill_enabled`): one diff insert enqueues `prefill` for owned games where `cached_version IS NULL OR cached_version <> current_version OR status='validation_failed'`, excluding block-listed ones (`ON CONFLICT DO NOTHING` + the migration-0006 in-flight index dedup).

### Changed — version tracking populates the dormant `current_version`/`cached_version` columns — 2026-06-17

- `library_sync` now writes `current_version` from enumeration: Steam = public-branch `buildid` (composite SHA-256 of sorted depot:gid as fallback), Epic = `buildVersion`. `COALESCE` preserves a known-good version when an enumeration carries none (never erases tracking).
- Prefill is the **sole** writer of `cached_version` (= `current_version`, on full success). Steam prefill now **re-fetches a fresh manifest when version-diverged** so a patched game caches *current* content (not the stale manifest); Epic already fetched fresh. Validate updates `status` but never `cached_version` (a standalone sweep can validate a stale manifest).

### Data Model — `current_version`/`cached_version` now populated; `block_list` now consumed — 2026-06-17

No migration. The two version columns (vestigial since `0001`) are now maintained, and the `block_list` table (also from `0001`) gains its first reader/writer.

### Security — block-list endpoints bearer-gated + bound-checked — 2026-06-17

All three block-list endpoints are behind the global bearer middleware; inputs are bounded by pydantic `Literal`/`Field` AND the table CHECK constraints; all SQL is parameterized (allow-list field names only). An adversarial-review pass found and we fixed two SEV-2 correctness defects test-first (Epic infinite re-prefill; steam stale-manifest false version-stamp) and one SEV-4 (CLI `unblock` now URL-encodes `app_id`). Full suite **1253 pass**; mypy(strict)/ruff/semgrep/gitleaks clean. See `docs/security-audits/f8-block-list-security-audit.md`.

### Infrastructure — prefill logs WHY chunks failed (#169, step 1) — 2026-06-16

A failed prefill recorded only the failure **count** (`prefill: 2430/2430 chunks failed`), so diagnosing it meant code-spelunking. The downloader already captured per-chunk `(uri, reason)` tuples; they just weren't surfaced.

- `prefill.completed` (steam) and a new `prefill.epic.chunks_failed` (epic) now carry a `failure_reasons` histogram (top reasons → counts, e.g. `{'http 403': 2418, 'ConnectError': 12}`), and the game's `last_error` includes the dominant reasons — so `403`-needs-token vs `404`-not-found vs `ConnectError`-lancache-down is visible from the CLI/API and logs.
- **Tests:** `_summarize_failures` (count + top-N), and `last_error` includes the reason. Full suite **1212 pass**; mypy(strict)/ruff/semgrep clean.
- Step 1 of #169 (the F5 prefill download failing on newly-versioned Steam chunks): this makes the cause diagnosable; the actual download fix follows once the live HTTP status is read.

### Fixed — steam worker restarts on a wedged op (#153 / F-INT-6) — 2026-06-16

When a steam op timed out (`IPCTimeoutError`) or was cancelled (job-runtime timeout → `CancelledError`), the **serial** worker subprocess was left wedged on the abandoned op, and the next steam job queued behind it (potentially timing out too).

- `SteamWorkerClient` now flags `_needs_restart` on such a timeout/cancel and, before the **next** op, SIGKILLs the wedged worker and respawns a fresh one (`_restart_after_wedge`). Per the operator decision, this **loses the logged-in Steam session** (the worker doesn't auto-relogin), so the next credentialed op returns `NotAuthenticated` and the orchestrator's auth-flip prompts a re-auth — an accepted cost vs. a worker stuck behind an unkillable op. The deliberate SIGKILL is **not** counted against the restart-storm guard (`_intentional_restart` suppresses the EOF death callback).
- **Concurrency-correct** (adversarial review caught these): the client is shared between the jobs loop and the API auth endpoints, so the restart-check + send are serialized under a new `_ipc_lock` (released before the long `_await_response`, so responses still correlate concurrently); `_needs_restart` is cleared only after a **confirmed respawn** (so a cancelled/failed restart retries rather than reusing a dead worker); `proc.wait()` is bounded (5s) so an unkillable process can't hang the restart; and a cancel mid-send re-flags + drops the orphan pending future.
- **Tests:** `TestWorkerRestartOnWedge` (6) — flag-on-timeout/cancel, restart-before-next-op, `shutdown` exemption, storm-guard suppression, and **restart-exactly-once under concurrency**. Two adversarial review passes (the second confirmed all findings resolved). Full suite **1209 pass**; mypy(strict)/ruff/semgrep clean.

### Fixed — mid-fetch auth loss via EResult + manifest double-compression (#122, #123.1) — 2026-06-15

- **#122 (redone correctly):** a Steam session lost *mid* manifest fetch was masked as a generic `SteamAPIError`, so the orchestrator's auth-flip (`platforms.auth_status='expired'`) never fired and the operator wasn't told to re-auth. The fix maps a **genuine auth-loss `EResult`** (steam-next's `SteamError.eresult` ∈ `{NotLoggedOn, LoggedInElsewhere, Expired, Revoked, AccessDenied}`) to `kind=NotAuthenticated`. Crucially, transient results — notably `EResult.Timeout` from a slow/dropped CM — stay a **retryable** `SteamAPIError`, so a network blip never forces a needless 2FA re-auth. This replaces the first attempt (a `connected`/`logged_on` socket-state proxy), which an adversarial review flagged as a SEV-2 (socket-up ≠ credentials-valid). An unambiguous session-wide loss surfacing on a per-depot call now fails the whole fetch (vs. a false-partial success); `AccessDenied` on a per-depot call stays a skip (the "depot not owned" case is indistinguishable there).
- **#123.1:** the worker stored `zstd(serialize())` but `serialize()` defaults to ZIP-compressing, so blobs were `zstd(ZIP(protobuf))` — double-compressed. Now stores `zstd(serialize(compress=False))` = `zstd(protobuf)` (smaller). Verified against steam-next 1.4.4: `DepotManifest.deserialize` auto-detects (tries `ZipFile`, falls back to raw), so the F7 `manifest.expand` round-trip and already-stored `zstd(ZIP(pb))` blobs both still parse.
- **Tests:** five new `test_manifest_fetch_*` cases including the **anti-regression** `..._transient_timeout_eresult_is_not_auth_loss` (Timeout must stay retryable) and `..._per_depot_access_denied_is_skipped`. Adversarial review: **no defects** (verified `EResult.Timeout` ∉ the auth sets against the live library). Full suite **1203 pass**; mypy(strict)/ruff/semgrep clean. Live-validated against the real Steam CDN (worker live-round).

### Documentation — #123.3 trigger `job_id` race verified resolved + guarded — 2026-06-15

The #123.3 concern (a trigger endpoint's `ORDER BY id DESC LIMIT 1` re-read returning the *wrong* `job_id` under concurrency) is **obsolete**: the prefill/validate/manifest triggers already re-select filtered by `(kind, game_id, in-flight state)`, backed by the migration-0006/0007 partial UNIQUE indexes + `INSERT ... ON CONFLICT DO NOTHING`, so the returned id is deterministic per game. The issue's proposed `lastrowid` fix would in fact be *unreliable* here (a no-op `ON CONFLICT` INSERT leaves `lastrowid` stale). No code change needed.

- Added `test_concurrent_triggers_across_games_return_correct_per_game_id` — fires concurrent validate POSTs across distinct games and asserts each response's `job_id` belongs to *its* game, locking the invariant in so a future regression to a global re-select is caught.

### Infrastructure — dedicated bounded executor for cache stat I/O (#123.4) — 2026-06-15

`validate_chunks` offloaded its `stat()` batches to the **shared default** thread pool (`run_in_executor(None, ...)`). asyncio also uses that pool for stdlib offloads such as `getaddrinfo` (DNS), so a hung NFS cache mount filling it with blocked `stat()` threads could starve the pool and stall the orchestrator's own HTTP probes (lancache heartbeat, Epic API) — a cross-subsystem failure from one bad mount.

- Cache stat I/O now runs on a **dedicated, bounded `ThreadPoolExecutor`** (`thread_name_prefix="cache-stat"`, 2 workers — the batch loop is sequential and the jobs worker is serial, so the bound is for isolation, not parallelism). A hung mount now stalls at most validation, never DNS/HTTP.
- The pool is created lazily (on the event-loop thread, so no creation race) and torn down in the app-lifespan shutdown (`shutdown_cache_stat_executor()`, idempotent; `cancel_futures=True` so a hung-mount backlog can't block shutdown). Ordering: the jobs worker is already stopped before the executor shuts down, so no validation is in flight.
- **Tests:** `test_validate_chunks_uses_dedicated_cache_stat_pool` (stats run on a `cache-stat` thread, not the default pool), `test_shutdown_cache_stat_executor_is_idempotent_and_recreates`. Full suite **1192 pass**; mypy(strict)/ruff/semgrep clean.

### Fixed — manifest `chunk_count` is now unique chunks, not summed refs (#121, #123.2) — 2026-06-15

`_handle_manifest_fetch` stored `chunk_count` as `sum(len(mapping.chunks))` across all file mappings, which double-counts content-deduped chunks (Steam shares one chunk across many files). F7's `manifest.expand` + `validate` dedup by SHA, so the operator saw e.g. "1820 chunks" (BL12) vs the validator's "1100" for the same depot — confusing, and the "all cached" arithmetic looked inconsistent.

- `chunk_count` now uses the protobuf's true value, `ContentManifestMetadata.unique_chunks` — the same unique count F7 validates against. If that field is *absent* (a steam-next rename / older protobuf) it falls back to the summed refs **and warns to stderr** (drained by the orchestrator), so a silent revert to double-counting is visible rather than masked. A legitimately-empty depot (`unique_chunks == 0`) is preserved as 0.
- **#123.2:** dropped the dead `name` field from the manifest IPC payload — the orchestrator handler never consumed it.
- **Tests:** `test_manifest_fetch_chunk_count_is_unique_not_summed`, `test_manifest_fetch_chunk_count_falls_back_when_field_absent`. Full suite **1192 pass**; mypy(strict)/ruff/semgrep clean.
- **Deferred (adversarial review):** #122 (mid-fetch `NotAuthenticated` masking) — the quick `connected`/`logged_on` proxy conflates a transient CM socket drop with real auth loss, which would force a needless 2FA re-auth (SEV-2); it will be redone with EResult-based detection. #123.1 (double-compression) — changes the stored BLOB format and needs the F7 expand round-trip validated live first.

### Fixed — `GET /api/v1/manifests` now exposes `depot_id` (#127) — 2026-06-15

UAT-9 live finding. Migration `0003` added `manifests.depot_id` (populated correctly by the BL12 manifest fetch — verified live), but the BL9 read endpoint's `SELECT` and `ManifestResponse` model predated the column, so every row came back `depot_id: null`. The DB was correct; this was purely a read-side exposure gap (F7's validator reads the DB directly, so it was unaffected).

- `depot_id` is now in the manifests `SELECT`, the `ManifestResponse` model (`int | None` — nullable for rows written before the column existed), and the row mapping.
- **Tests:** `TestManifestDepotIdExposure` (a stored `depot_id` is returned; a NULL one stays `null`); the per-manifest field-set test now includes `depot_id`. Full suite **1191 pass**; mypy(strict)/ruff/semgrep clean.

### Security — bump starlette 1.1.0 → 1.3.1 (2 CVEs) — 2026-06-15

A newly-disclosed advisory flagged `starlette==1.1.0` with two vulnerabilities (`GHSA-82w8-qh3p-5jfq`, `GHSA-jp82-jpqv-5vv3`), failing the CI `Dependencies` (pip-audit) gate on every branch including `main`.

- Pinned `starlette==1.3.1` (the fix version) explicitly in `requirements.in` and recompiled the hashed `requirements.txt`, mirroring the existing `python-dotenv` CVE-override precedent. `fastapi==0.136.3` requires only `starlette>=0.46.0` (no upper bound), so this is compatible **without** a FastAPI bump; only `starlette` moved.
- Verified: `pip-audit --requirement requirements.txt --disable-pip --strict` → "No known vulnerabilities found"; full suite **1192 pass** against starlette 1.3.1.

### Fixed — DB pool writer now self-heals after a replacement storm (#152 / F-INT-2) — 2026-06-15

UAT-11 integration finding. Readers already self-heal after a replacement storm (`_lost_reader_slots` + heal-on-acquire), but the writer did not: once the writer storm guard tripped (or a replacement open failed), `self._writer` was left pointing at the dead connection with `_writer_healthy=False` and `_checkout_writer` kept yielding it — **every write failed until a process restart** (health_check live-probes the writer → 503 → HEALTHCHECK container restart). SEV-3, recovery-by-restart, asymmetric with readers.

- `_checkout_writer` now heals-on-checkout when the writer is known-dead: it opens a fresh writer connection (under `_writer_lock`, so it can't race a concurrent replacement swap), restores `_writer_healthy=True`, and best-effort-closes the old one — so writes recover **without a restart** once the fault clears. If the heal-open itself fails (persistent fault), it raises `PoolError` (loud → 503) rather than yielding a dead/closed connection.
- **Tests:** `tests/db/test_pool_writer_self_heal.py` — recovery after the fault clears, and the loud-`PoolError` path when the heal-open fails. Full suite **1192 pass**; mypy(strict)/ruff/semgrep clean.

### Fixed — Steam worker crash on slow-CDN `gevent.Timeout` — 2026-06-14

Root-caused via the new stderr drain (below) during the UAT-11 live leg: a manifest fetch for a Steam app with a slow CDN depot crashed the worker process (`steam_worker.died reason=stdout_closed`), failing that job **and every subsequent job until restart**. The captured stderr showed `gevent.timeout.Timeout: 15 seconds`.

- **Root cause:** `gevent.Timeout` subclasses `BaseException` (by gevent's design, so a stack-unwinding timeout can't be swallowed by a bare `except Exception`). steam-next's CDN/CM calls raise it when a depot is slow, so it escaped every `except Exception` in the worker handlers **and** the dispatch loop, terminating the process. This is intermittent and CDN-timing-dependent — which is why the same app (211) succeeded in 4s on one attempt and a different app (340) crashed at 15s on another, and why it was never the `#15` manifest-cleanup change (a `BaseException` bypasses try/except regardless of wrapping).
- **Fix (defense in depth):** `worker.py` now imports `gevent.Timeout` and (1) the `manifest.fetch` handler catches it → clean **retryable** `SteamCDNTimeout` error (it fails the job rather than recording a partial manifest set as success — the `#109` false-empty lesson — and cleans its temp BLOBs), and (2) the worker's `main()` dispatch loop wraps every handler so **no** op's `gevent.Timeout` (or any unexpected exception) can take the worker down.
- **Tests:** `test_manifest_fetch_gevent_timeout_does_not_crash_worker`, `test_dispatch_loop_survives_handler_gevent_timeout` (the `gevent` stub's `Timeout` subclasses `BaseException` to faithfully reproduce the escape). Full suite **1190 pass**; mypy(strict)/ruff/semgrep clean.

### Fixed — Steam worker stderr is now drained + captured — 2026-06-14

Caught during the UAT-11 live leg: the Steam worker subprocess crashed ~25s into an `app_id=211` manifest fetch with `steam_worker.died reason=stdout_closed` and **zero diagnostics** — the worker's `stderr` was a `PIPE` that nothing ever consumed, so its traceback (the only window into the opaque gevent/steam-next subprocess) was discarded.

- The orchestrator now runs a dedicated task that drains the worker's `stderr` line-by-line for the worker's lifetime, logging each as `steam_worker.stderr` and retaining the last 50 lines in a ring buffer. The `steam_worker.died` (and restart-storm-guard) breadcrumb now carries the last 10 stderr lines, so a crash is self-explaining (Python traceback, or a native `Segmentation fault` line).
- Also closes a latent stall: an undrained `stderr` PIPE fills its ~64 KiB OS buffer under a chatty worker and blocks the next write — freezing the whole gevent hub mid-fetch. Draining removes that failure mode.
- **Tests:** `TestWorkerStderrDrain` (ring capture, death-log breadcrumb, drain task wired in `start()`). Full suite **1188 pass**; mypy(strict)/ruff/semgrep clean.

### Fixed — Docker image entrypoint + console-script shebangs — 2026-06-13

Caught during the UAT-11 live deploy: the runtime container failed to start (`sh: exec: uvicorn: not found`).

- The venv is built at `/build/.venv` and `COPY`'d to `/app/.venv`, so every pip console script hardcodes a `#!/build/.venv/bin/python` shebang that doesn't exist in the runtime image — breaking both the `uvicorn` entrypoint and the **bundled `orchestrator-cli` console script** (it would `ENOENT` inside the container). The Dockerfile now rewrites those shebangs to `/app/.venv/bin/python` after the copy.
- The entrypoint now runs `python -m uvicorn` (shebang-independent) rather than the `uvicorn` console script, while keeping the `ORCH_API_HOST` loopback default from F-INT-3.

### Fixed — UAT-11 remediation — 2026-06-13

Remediation of the UAT-11 findings (automated PASS; exploratory + integration legs). All fixed test-first.

- **Fixed (cli, SEV-2):** a missing `ORCH_TOKEN` produced a raw ~15-frame traceback from the in-process `config`/`db` commands — `handles_local_errors` caught `ValidationError` but not the scrubbed plain `ValueError` that `Settings.__init__` re-raises for the missing token. Now catches `ValueError` (which subsumes `ValidationError`). (S11-E-01)
- **Fixed (jobs, F-INT-1 — regression from the per-job timeout):** the max-runtime timeout cancels the handler via `CancelledError` (a `BaseException`), which bypasses the prefill/validate "never leave the game `downloading`" guard — leaving the game stuck. Now the worker (which is *not* cancelled) resets the game on timeout, and a new boot-time `reap_orphaned_game_status` reaper recovers any game left `downloading` by a crash. (F-INT-1)
- **Data Model:** migration `0007_jobs_manifest_fetch_unique` adds the in-flight UNIQUE index `manifest_fetch` was missing (the last job kind without one); `manifest_trigger` now `INSERT ... ON CONFLICT DO NOTHING`. (F-INT-5)
- **Security/Deploy (F-INT-3):** the Dockerfile no longer hardcodes `--host 0.0.0.0` — it binds `ORCH_API_HOST`, defaulting to loopback (`127.0.0.1`), so the trigger endpoints aren't exposed to the LAN by default and the non-loopback boot warning only fires when intentionally opted in.
- **Fixed (cli, UX):** wrong Steam/Epic credentials now surface the server's 401 detail instead of the misleading "check ORCH_TOKEN" (S11-E-03); `--state`/`--kind`/`--status` are `click.Choice`-validated so a typo is rejected up front instead of silently returning an empty table (S11-E-04); `game <id>` rejects non-positive ids with an actionable message (S11-E-05); `config show` no longer over-redacts URL fields like `epic_token_url` and auto-sizes the key column (S11-E-06/10); the noisy `/run/secrets does not exist` warning is suppressed on the operator path (S11-E-07); `db vacuum` errors name the DB path (S11-E-08); `python -m orchestrator.cli.main` works via a `__main__` guard (S11-E-09); `--limit` help documents the 500 cap (S11-E-11).
- **Documentation:** new **Operator CLI** section in the README (invocation, `ORCH_TOKEN`, commands, exit-code contract) and the env-var table now lists the validation-sweep, `ORCH_JOB_MAX_RUNTIME_SEC`, and `ORCH_STEAM_LICENSE_WAIT_SEC` settings. (F-INT-4 + CLI-undocumented gap)
- **Deferred to follow-up issues:** F-INT-2 (writer-connection self-heal — surfaces via health→503) and F-INT-6 (free the serial steam worker on a timeout-cancel).
- **Tests:** regression tests across `tests/cli/`, `tests/jobs/`, `tests/db/`, `tests/test_dockerfile.py`. Full suite **1183 pass**; mypy(strict)/ruff/gitleaks/semgrep clean.

### Added — jobs worker operability (eval quick-wins) — 2026-06-13

Two operability improvements to the jobs worker, from the post-audit codebase eval.

- **Logging:** each job now runs inside its own `correlation_id` (plus `job_id`/`job_kind`) bound into contextvars — the job-side analogue of the HTTP `request_context()`. Every log line a job emits (worker → handler → validator → pool) now carries the same `correlation_id`, so a job's full lifecycle is greppable by one ID. Previously only the HTTP path had correlation IDs; job logs could only be tied together by manually-passed `job_id`.
- **Self-recovery:** a configurable per-job wall-clock budget (`job_max_runtime_sec`, default 6h, `0` disables) wraps each handler in `asyncio.wait_for`. A wedged handler (e.g. a hung steam-IPC call) is cancelled and the job marked failed with a `jobs.handler.timed_out` log — so it can no longer hold the single worker loop forever, and the system self-heals **without a process restart**. Chosen over a standalone periodic reaper because, in the single-worker topology, timing out the handler also frees the worker (a reaper can't). A false timeout on a genuinely-long prefill is non-catastrophic: the partial cache persists and a retry resumes from it.
- **Tests:** `test_job_logs_share_a_correlation_id`, `test_hung_handler_times_out_and_marks_failed`. Full suite **1165 pass**; mypy(strict)/ruff/semgrep clean.

### Fixed — full-codebase audit remediation — 2026-06-09

Remediation of the confirmed (2-skeptic verified) findings from the multi-agent full-codebase audit. The `db/pool.py` concurrency findings shipped separately; the rest are collected here, each fixed test-first.

- **Fixed (db migrate, SEV-3):** apply-time SQL errors are now wrapped in `MigrationError` with a **scrubbed** message (`type(e).__name__` only) instead of escaping as a raw `sqlite3` exception. The previous behaviour broke the documented contract and the API-lifespan `except MigrationError`, and reflected SQLite's raw error text (including literals) into operator output.
- **Fixed (db migrate, SEV-3):** macOS filesystem-type detection now parses `mount` (the real fstype — `nfs`/`smbfs`/`apfs`) instead of `stat -f %T`, which returns the inode file-type *sigil* and never a network-FS name — silently defeating the WAL-on-network-FS corruption guard on darwin.
- **Security (steam, SEV-3):** the Steam worker now sweeps expired 2FA challenges on every `auth.begin`, so an abandoned login flow's cleartext password no longer lingers in worker-process memory past its 5-minute TTL.
- **Security (steam, SEV-3):** the steam-next credential directory (holds the long-lived refresh token) is created `0700` + chmod'd, not left at the umask default — it was world-traversable, weaker than the non-secret session metadata.
- **Fixed (steam, SEV-3):** `library.enumerate` now waits a configurable, much longer interval for the Steam license list (default 60s vs. the old hardcoded 10s) and **signals a retryable `LicenseListTimeout`** when it never populates — instead of returning a false empty library that the orchestrator recorded as a green zero-game sync.
- **Fixed (steam, SEV-4):** `manifest.fetch` now tracks every BLOB temp file it writes and deletes them on a mid-loop failure — previously, a depot raising after earlier depots wrote temp files leaked those files permanently (the orchestrator never learns their paths on the error path), accumulating on the container FS.
- **Tests:** first unit coverage for the gevent worker via a `sys.modules` steam-next stub harness (`tests/platform/steam/test_worker_audit.py`).
- **Fixed (epic, SEV-3):** `POST /platforms/epic/auth` now catches an `OSError` from persisting the refresh token (read-only/full FS, symlink at the path) and returns a clean `503` instead of leaking an unhandled `500` — and never reflects the tokens. Previously the consumed one-time OAuth code was burned with the operator left on a 500.
- **Fixed (epic, SEV-3):** the documented *401-forces-refresh* contract is now implemented — `EpicClient` forces a token refresh and retries once when a library/manifest call returns `401` (token revoked early, or a missing/unparseable expiry that defeated the proactive refresh). Previously such a token deadlocked the process-singleton client until restart, failing every Epic job. `EpicLibraryError`/`EpicManifestError` now carry the upstream `status_code`.
- **Data Model:** migration `0006_jobs_prefill_validate_unique` adds partial UNIQUE indexes enforcing **at most one in-flight `prefill` and one in-flight `validate` per game** (mirrors the `library_sync`/`sweep` guards from 0004/0005). Pre-existing duplicates are cancelled before the index is created.
- **Fixed (jobs, SEV-3):** `prefill_trigger` (and `validate_trigger`) now `INSERT ... ON CONFLICT DO NOTHING` against that index, so concurrent triggers (operator double-click, CLI racing the API) can no longer queue duplicate prefills/validations — previously the non-atomic SELECT-then-INSERT raced into duplicate full downloads.
- **Fixed (jobs, SEV-4):** the steam prefill handler's auto-enqueue of a `validate` job is now `ON CONFLICT DO NOTHING`, so it no longer piles up redundant validate rows that burn the serial steam slot.
- **Fixed (prefill, SEV-3):** both the Steam and Epic chunk downloaders now catch `httpx.RequestError` (covers `DecodingError` from a corrupt/mislabeled `Content-Encoding`), so one bad chunk is recorded as a single failure instead of escaping `asyncio.gather` and aborting the entire game's prefill (cancelling every sibling chunk).
- **Fixed (jobs, SEV-4):** the jobs worker now retries a transient pool error on the terminal status write (`mark_succeeded`/`mark_failed`) before giving up, shrinking the window where a successful job is left stuck `running` for the next-boot reaper to mislabel `failed`.
- **Fixed (validator, SEV-3):** `validator_self_test` now fails when the cache directory is **empty AND not a mountpoint** — the signature of an unmounted Docker bind-mount/volume (Docker silently auto-creates an empty dir at the target). Previously it reported healthy and the validator then flagged every cached game as missing. A correctly-mounted-but-fresh cache is still a mountpoint, so it passes.
- **Fixed (cli, SEV-3):** the in-process `config show` / `db migrate` / `db vacuum` commands now surface a clean exit 1 (not a raw pydantic traceback) when a malformed `ORCH_*` env var makes `get_settings()` raise `ValidationError`. The shared decorator (renamed `handles_local_errors`) now also catches `ValidationError`, and `config show` is wrapped by it.
- **Fixed (settings, SEV-4):** the `config.secret_shadowed_by_env` diagnostic now matches `os.environ` case-insensitively, so a lowercase `orch_token` env var (which `case_sensitive=False` accepts and lets shadow the secrets file) also triggers the warning — previously only the uppercase `ORCH_TOKEN` did.

### Fixed — DB pool concurrency (full-codebase audit) — 2026-06-09

A multi-agent codebase audit surfaced three `db/pool.py` concurrency defects (each 2-skeptic verified); all fixed test-first.

- **Security/Stability (SEV-2):** the reader heal path was an unsynchronized check-then-act on `_lost_reader_slots` — under a reader deficit plus concurrent reads, two acquirers both passed the `> 0` guard before either decremented, both minted a reader, over-healed past `readers_count`, drove the deficit negative (suppressing all future heals), and the surplus reader's release `put()` into the bounded queue **blocked forever** (connection leak + hung request). This reopened the previously-fixed reader-exhaustion deadlock on the heal side. Fixed by serializing the heal check-then-act under a new `_heal_lock`, so the deficit strictly bounds the number of heals and can never go negative.
- **Stability:** the reader release and replacement paths now use `put_nowait` instead of a blocking `put()`, so a release can never hang even if the queue is unexpectedly full (defense in depth for the overflow above). A surplus reader is *dropped from circulation* (left in `_reader_pool` for shutdown to close) — **not** background-closed, which would race `_teardown_connections` into an aiosqlite double-close deadlock. `_teardown_connections` now also closes queued readers (deduped by `id()`), fixing a latent connection/thread leak.
- **Stability (SEV-4):** two concurrent writer replacements for the same broken connection both assigned `self._writer`, leaking the first. Fixed with a compare-and-swap under `_writer_lock` (`if self._writer is old_conn`); the loser closes the connection it opened instead of leaking it.
- **Tests:** `tests/db/test_pool_concurrency_audit.py` (3 regression tests — concurrent over-heal, release-never-blocks-on-full-queue, concurrent-writer-surplus-closed). Full suite **1139 pass**; mypy(strict)/ruff/gitleaks/semgrep clean.

### Added — F11 `orchestrator-cli` — 2026-06-08

Implements F11 (Manifesto §50) — a Click-based operator CLI bundled in the container that drives the local REST API with the bearer token. The console entry `orchestrator-cli` was already declared in `pyproject.toml`; this fills it in.

- **Added:** `src/orchestrator/cli/` package — `OrchClient` (sync `httpx.Client` wrapper with a MockTransport test seam + exit-code-bearing exceptions), colorblind-safe `output` helpers (icon + text label, never color alone — Intake §9), a root `cli` group, and seven command modules. Commands: `auth steam|epic|status` (interactive Steam 2FA + Epic code, both prompted hidden, never echoed), `library sync`, `status`, `game list|show|prefill|validate|manifest`, `jobs`, `db migrate|vacuum`, `config show`. All HTTP except `db`/`config`, which run **in-process** (schema/maintenance ops are never exposed over HTTP). `game show` filters the list endpoint (no `GET /games/{id}`).
- **Changed:** `pyproject.toml` `[project.scripts]` entry repointed to `orchestrator.cli.main:main` (the exit-code-mapping wrapper).
- **Errors:** API unreachable → exit 2, auth failure (401) → exit 3, other → 1 (Manifesto F11). No `--json` (deferred, OQ6); `game block|unblock` deferred to the F8 block-list API. A backstop in `handles_api_errors` turns a malformed 2xx body (a missing/renamed field) into a clean exit 1 instead of a raw traceback; every `httpx.TransportError` subclass (incl. a mid-deploy server disconnect) **and** an `httpx.InvalidURL` from a fat-fingered `--url` map to exit 2; the in-process `db migrate`/`db vacuum` commands get a `handles_db_errors` wrapper so a `MigrationError`/sqlite failure is a clean exit 1, not a stacktrace.
- **Security:** the API's `RequestValidationError` handler (`api/main.py`) now strips the rejected `input` (and `ctx`/`url`) from the 400 detail, keeping only `type`/`loc`/`msg`. FastAPI's default payload echoed the raw request body — so a malformed `POST /platforms/steam/auth` reflected the **submitted password** straight back in the response. This also closes the UAT-10 deferred "validation-error input echo" item. `config show` redacts secret-bearing fields by **name** (`token`/`secret`/`password`), so the plain-`str` `epic_client_secret` is masked, not only the `SecretStr` `orchestrator_token`.
- **Tests:** 61 CLI tests via Click `CliRunner` + `httpx.MockTransport` — exit-code mapping, the Steam 2FA 200/202→200 paths (asserting creds/codes are never echoed), `config show` redaction, `db migrate`/`vacuum` happy-path **and** error-path (MigrationError / non-SQLite file → clean exit 1), the `limit` pagination param (not `per_page`), `game show` found/not-found, every `httpx.TransportError` subclass + a malformed `--url` → exit 2, `/health` 503-degraded rendering, ragged-table tolerance, and the malformed-2xx backstop; plus a server-side test that a body validation error never reflects the submitted password. Full suite **1136 pass**; mypy(strict)/ruff/gitleaks/semgrep clean. Two 4-lens adversarial-review passes (secret-leak / exit-code / HTTP-correctness / robustness) were run over the batch and each finding skeptic-verified; the confirmed defects (credential reflection, `epic_client_secret` leak, transport/URL error escapes, `db` error escapes) were fixed in-batch test-first — see `docs/security-audits/f11-cli-security-audit.md`. New deps: none (click/httpx/aiosqlite already direct).

### Added — F13 Scheduled Validation Sweep — 2026-06-07

Implements F13 (Manifesto OQ7) — a scheduled job that re-runs F7 disk-stat validation across the cached Steam library to catch **LRU eviction drift** (games that were `up_to_date` flip to `validation_failed` when evicted) and **recovery** (`validation_failed` → `up_to_date` when re-cached). Keeps `games.status` honest over time with no operator action. Follows the F12 pattern: the scheduler enqueues, the jobs worker executes.

- **Data Model:** migration `0005_jobs_sweep_unique.sql` — partial UNIQUE index `idx_jobs_sweep_inflight` (≤1 queued/running `sweep` job), mirroring the library_sync guard; `CHECKSUMS` updated.
- **Added:** a second cron job on `SchedulerManager` (`CronTrigger.from_crontab`, default `"0 3 * * 0"` = Sundays 03:00 UTC) firing a thin, never-raises `enqueue_validation_sweep` callback (`ON CONFLICT DO NOTHING`); a new `sweep` job handler that pre-flight-skips on validator-unhealthy / no-steam-client (job succeeds), enumerates steam games with status `up_to_date`+`validation_failed`, validates them 10-at-a-time (`Semaphore(sweep_batch_size)`) with per-game error isolation, and emits a `sweep.completed` summary (total / by-outcome / evicted / recovered / errors).
- **Changed:** extracted `validate_one_game()` from the validate handler so the F7 validate job and the F13 sweep share identical record/status logic (incl. the UAT-10 #3 transient-`downloading` rule); the validate handler is now a thin wrapper (behaviour unchanged).
- **Settings:** `validation_sweep_enabled` (default true), `validation_sweep_cron` (default `"0 3 * * 0"`, fail-fast validated via `CronTrigger.from_crontab`), `sweep_batch_size` (default 10, ge 1).
- **Tests:** settings (cron fail-fast), migration dedup invariant, enqueue callback (never-raises + dedup), scheduler registration (enabled/disabled), `validate_one_game` parity, sweep handler (skip paths, enumeration filter, per-game isolation, registration), and boot wiring (disable via `ORCH_VALIDATION_SWEEP_ENABLED`). Full suite **1074 pass**; mypy(strict)/ruff/gitleaks/semgrep clean. A 4-lens adversarial review caught and fixed in-batch (test-first) two SEV-3 defects: the `evicted` metric miscounting `error` outcomes (now gated on a genuine `partial`/`missing` regression, with `validation_error` surfaced), and the sweep's 10-wide concurrency outrunning the strictly-serial steam worker (now a single-flight `Lock` on `SteamWorkerClient.manifest_expand` so trailing requests don't spuriously time out). Security audit: 0 open findings (`docs/security-audits/f13-scheduled-sweep-security-audit.md`).
- **Deferred (follow-ups):** Epic disk-stat sweep (F7-Epic), manifest-version pruning (keep latest 3), incremental/changed-manifest-only validation, the `SWEEP_WARN_HOURS` status-page banner.

### Fixed — UAT-10 remediation (F5/F6 automated sweep) — 2026-06-04

Remediates the 11 confirmed findings (+ 1 observation) from the UAT-10 automated
adversarial sweep over F5 (Steam prefill) and F6 (Epic prefill). Each fix landed
test-first; full suite **1051 pass**, mypy(strict)/ruff/gitleaks/semgrep clean.
Security audit: `docs/security-audits/uat10-remediation-security-audit.md`.

- **Security — Epic manifest decompression bomb (SEV-2):** `platform/epic/manifest.py` inflated the zlib body with unbounded `zlib.decompress`; a tiny compressed manifest (under the 128 MiB *compressed* cap) could expand to GBs and OOM the process. It now uses a bounded `zlib.decompressobj().decompress(body, max_decompressed)` (256 MiB default) and raises `EpicManifestError` before allocating beyond the cap.
- **Security — Epic manifest fetch SSRF (SEV-3):** `fetch_manifest` GET-ed the response-supplied CDN `uri` *before* validating it; the FQDN + `..` guards ran only afterward. The host (FQDN) and path-traversal checks now run **before** the GET, so a hostile/MITM'd Epic response can no longer drive the manifest fetch at an internal host/IP.
- **Changed — Epic prefill is now triggerable (SEV-3):** `POST /api/v1/games/{id}/prefill` was hardcoded to `steam` (400 for non-steam), leaving the Epic prefill handler reachable only by a manual DB insert. The trigger now accepts `steam`/`epic` and enqueues a job carrying the game's own platform; an unsupported platform still returns 400.
- **Fixed — Steam prefill stuck `downloading` (SEV-3):** an IPC/worker/auth failure during manifest expand/fetch left the game in `downloading` forever (only the *jobs* row was marked failed). `_steam_prefill` now wraps its work and marks the game `failed` (`WHERE status='downloading'`), mirroring the Epic path.
- **Fixed — post-prefill validate error leaves game stuck (SEV-3):** a successful prefill followed by a `validate` returning `outcome='error'` (e.g. cache unmounted) never resolved the transient `downloading` status. The validate handler now resolves only that transient state to `failed` (scoped `WHERE status='downloading'`) without clobbering an already-classified status.
- **Fixed — Epic OAuth success-path error contract (SEV-4):** a malformed/non-JSON HTTP 200 from the token endpoint raised a raw `KeyError`/`JSONDecodeError` (→ a 500 instead of the documented 401). It now raises `EpicAuthError`, logging only `what`+`status` (never the body/token).
- **Changed — Steam auth auto-enqueue:** switched `_queue_library_sync_job_best_effort` to atomic `INSERT ... ON CONFLICT DO NOTHING` (was a SELECT-then-INSERT straddling an `await`), consistent with the other four call sites.
- **Tests:** added regression tests for every fix above, plus the previously-missing coverage the sweep flagged — Epic downloader retry (503→200 recovery, transport-error retry-then-fail), `verify_cached` MISS-ratio + non-gating low-ratio warning, the CDN `..` traversal guard, and the `O_NOFOLLOW` symlink/TOCTOU guard. Removed a redundant `pytest.mark.asyncio` that warned on two sync tests.

### Added — F6 Epic CDN Prefill (full Epic stack) — 2026-06-03

Implements F6 from PROJECT_BIBLE §1.2 — brings Epic Games to parity with the Steam pipeline: OAuth → library enumeration → manifest fetch + parse → chunk prefill through the lancache → cache-HIT verification. All **pure-Python / async-httpx in the orchestrator process** — no `legendary` runtime dependency, no gevent, no worker subprocess (unlike Steam's ADR-0013 isolation). De-risked end-to-end by `spikes/spike_b_epic_prefill.py` (PASS). **No DB migration** — the schema was already Epic-ready. **ADR-0014** records pure-Python-over-`legendary` (a deliberate deviation from the Phase-0 Manifesto wording).

- New `src/orchestrator/platform/epic/` package: `models.py` (dataclasses); `manifest.py` (binary-manifest parser ported from the spike — magic `0x44BEC00C`, zlib body, FString/GUID/chunk-data-list, version-aware `chunk_path` with ChunksV5/base64 for v≥22 and legacy hex; raises `EpicManifestError`, bounds `chunk_count`); `oauth.py` (authorization-code + refresh grants, refresh-token persisted 0600 at `epic_session_path`); `library.py` (paginated enumeration); `client.py` (`EpicClient` — token lifecycle facade, threaded via `Deps.epic_client`).
- New `src/orchestrator/prefill/epic_downloader.py` — async httpx, `Host`-header CDN routing + Epic UA, `Semaphore`, stream+discard, `[1,4,16]s` retry (4xx not retried), plus `verify_cached` (sample `X-Upstream-Cache-Status: HIT`).
- Handler Epic branches (dispatch on `job.platform`): `library_sync` (→ upsert `games`, `platform='epic'`); `prefill` (set `downloading` → **fresh** manifest fetch [Epic signed URLs expire] → store manifest + `size_bytes` → download → sample HIT-verify → `up_to_date`; any failed chunk → `failed`). Since F7-Epic disk-stat is deferred, the inline HIT verification is the validation — no separate validate job for Epic.
- New `POST/GET /api/v1/platforms/epic/auth` (submit `legendary.gl/epiclogin` code → exchange + persist + auto-enqueue `library_sync`; never echoes tokens) and `POST /api/v1/platforms/epic/library/sync` (parallel to the Steam route; per-platform dedup via `idx_jobs_library_sync_inflight`).
- Settings: `epic_token_url`, `epic_library_url`, `epic_manifest_url_template`, `epic_client_id`/`epic_client_secret` (the public legendary launcher creds), `epic_user_agent`, `epic_manifest_label`, `epic_platform`; reuses `epic_session_path`/`epic_refresh_buffer_sec`/`chunk_concurrency`/`prefill_chunk_*`.
- `validator/cache_key.epic_chunk_uri()` is **staged but unwired** — the F7-Epic disk-stat validator is a deferred follow-up (the Epic on-disk cache-key can only be derived from real cached chunks, post-live-UAT).
- **Hardened after a 4-lens adversarial review of the batch:** manifest download is now bounded by `manifest_size_cap_bytes` (was an OOM vector); the parser bounds `prereq_count` + validates `meta_size` (DoS guards); `fetch_manifest` validates the response-supplied CDN host (FQDN) + rejects `..` in the CDN base (SSRF/traversal); the refresh-token file opens with `O_NOFOLLOW` (symlink TOCTOU); `EpicClient` refreshes a near-expiry access token (`epic_refresh_buffer_sec`); and `_epic_prefill` marks the game `failed` on any error rather than leaving it stuck `downloading`. The review also caught two untested parser paths (zlib-compressed body, UTF-16 FString) — now covered.
- ~44 new tests (binary parser golden vectors incl. v22-base64 + legacy-hex + **zlib-compressed** + **UTF-16** + malformed/size-cap/bad-host; OAuth exchange/refresh/persist; paginated library; manifest fetch; EpicClient token lifecycle + expiry-refresh; downloader Host/path/retry/4xx/HIT; handler Epic branches + failure-marks-failed; auth + sync routers). Full suite: **1038 pass**. ruff/mypy(strict)/gitleaks clean. Security audit: 0 open findings (`docs/security-audits/f6-epic-prefill-security-audit.md`). **Live Epic UAT** (real account: deploy, paste auth code, prefill a title, confirm HIT) is the manual stopping point — analogous to F5's Steam 2FA.

### Fixed — SEV-4 backlog remediation (code review 2026-06-02) — 2026-06-02

The five SEV-4 findings from the 2026-06-02 review, batched.

- **Stability — `/health` false 503 from a busy reader:** `Pool.health_check()` probed every reader in `_reader_pool`, including checked-out ones. A reader busy with a slow real query would queue the `SELECT 1` probe behind it; the 1 s `wait_for` then timed out and marked the reader unhealthy — and `/health` requires `readers.healthy == readers.total`, so a single busy reader forced a spurious 503. It now probes only **idle** readers and counts in-use readers healthy (they're serving traffic and the read path self-polices a genuinely broken one); it also avoids running a probe concurrently on a connection mid-stream. In-use readers are tracked explicitly via an `_inuse_readers` id-set maintained in `_checkout_reader` (no reliance on `asyncio.Queue` internals — hardened after the adversarial review of this fix).
- **Correctness — `acquire_writer` dangling transaction:** the raw writer escape hatch yielded a connection with no transaction control. A caller that opened a transaction and forgot to commit/rollback left it open; the **next** writer's `execute_write` would then commit those stray writes along with its own. `acquire_writer` now rolls back any open transaction on context exit (best-effort), and documents that callers should prefer `write_transaction()`/`execute_write()`.
- **Stability — `pool_busy_timeout_ms` floor:** the setting allowed `0`, which disables SQLite's busy wait so any write contention surfaces immediately as `WriteConflictError`. Floor raised to `100` ms (`Field(ge=100)`).
- **Security — settings token-redaction precision (and an alias regression caught in review):** the startup token-error scrubber matched `"token" in str(loc)` as a substring (over-broad). It now matches each error-`loc` element **exactly and case-insensitively** against the secret field's lookup names. The adversarial review of this very fix caught a **SEV-1**: pydantic puts the matched *alias* in the error `loc`, so a too-short token supplied via the `ORCH_TOKEN` env var has `loc=('ORCH_TOKEN',)` — a naive field-name-only match would have **missed it and leaked the raw token** (worse than the substring). `_SECRET_FIELD_NAMES` now includes both `orchestrator_token` and `orch_token`; verified empirically against the env-alias path.
- **Resource — `manifest_fetch` temp-file leak:** the worker writes every depot's compressed BLOB to its own temp file up front; the per-iteration `finally` only cleaned the entry being processed, so a size-cap raise (or a skipped malformed entry) leaked the unprocessed depots' temp files. The loop is now wrapped in a `try/finally` that unlinks all `raw_path`s on exit (idempotent; the prompt per-iteration cleanup is kept so disk frees as we go).
- Tests: +9 (busy-reader health stays healthy; `acquire_writer` rolls back a dangling txn that would otherwise bleed into the next write; busy_timeout `0` rejected / `100` accepted; token error scrubbed via both kwarg and `ORCH_TOKEN` env-alias paths vs non-secret field; size-cap raise cleans unprocessed temp files). The batch was adversarially re-reviewed (3 lenses) — which caught the SEV-1 alias regression, the `_inuse_readers` hardening, and the rollback log. Full suite: **994 pass + 3 slow**. ruff/mypy(strict)/gitleaks clean.

### Fixed — SEV-3 cluster remediation (code review 2026-06-02) — 2026-06-02

Five verified SEV-3 findings from the 2026-06-02 review, batched.

- **Data Model / Stability — `library_sync` dedup race (migration 0004):** cron `enqueue_library_sync` and `POST /…/library/sync` both did an app-level SELECT-then-INSERT that straddled an await, so concurrent triggers could insert duplicate in-flight `library_sync` rows (the existing `idx_jobs_dedupe` is non-unique). Migration 0004 adds a **partial UNIQUE index** `idx_jobs_library_sync_inflight ON jobs(platform) WHERE kind='library_sync' AND state IN ('queued','running')` (with a one-time cleanup that cancels all-but-earliest pre-existing duplicates so it applies to deployed DBs). Both call sites now `INSERT … ON CONFLICT DO NOTHING`; `enqueue_library_sync` returns the real `rowcount` (was a hardcoded `return 1`); the sync endpoint returns the single in-flight job's id whether it inserted or deduped.
- **Stability — heartbeat `invalidate()` race:** `LancacheProbe.invalidate()` nulled the cache timestamp outside the refresh lock, so an in-flight `_refresh()` wrote a fresh timestamp on completion and swallowed the operator's forced refresh for a full TTL. Replaced with a one-shot `_force_refresh` flag, cleared at refresh **start**, so an invalidate arriving mid-refresh still forces the next probe.
- **Correctness — logging reserved-key protection:** `_protect_reserved_keys` only rescued `correlation_id` (contextvars-owned); user kwargs named `level`/`timestamp` were silently overwritten by the downstream `add_log_level`/`TimeStamper` processors. They are now rescued to `user_level`/`user_timestamp` (numbered-slot collisions handled). `RESERVED_KEYS` trimmed to the keys actually protected (`{correlation_id, level, timestamp, event}`) — `logger`/`logger_name` were never auto-added in this chain.
- **Security — `build_order_by_clause` ORDER BY injection footgun:** `allow_list` was optional and field re-validation was skipped when omitted (asymmetric with `build_where_clause`) — a latent ORDER BY injection for any hand-built `SortField` caller. `allow_list` is now **required**, and `direction` is validated against `{asc, desc}` too (the `Literal` type isn't enforced at runtime — an adversarial review of this fix found the `direction` half of the same footgun still open). All three routers already pass `allow_list` and build sort specs via `parse_sort`, so neither half was reachable in practice.
- Tests: +~24 (dedup index enforcement + concurrent enqueue + migration-cleanup; heartbeat mid-flight-invalidate determinism; level/timestamp rescue + numbered-slot chain + accurate `RESERVED_KEYS`; order-by required-allow_list + field/direction rejection; sync 503 retry path). Reaper/worker fixtures switched off `library_sync` for multi-in-flight scenarios (now singleton-per-platform). The batch was adversarially re-reviewed (4 lenses) before commit. Full suite: **984 pass**. ruff/mypy(strict)/gitleaks clean.

### Fixed — Security/Stability: DB pool reader-exhaustion deadlock (SEV-2) — 2026-06-02

Surfaced by the multi-agent code review. On reader I/O errors (e.g. a failing DB volume), `_replace_connection`'s storm-guard and replacement-open-failure paths returned **without re-queueing** the reader, permanently shrinking the reader pool; with `_checkout_reader` awaiting `self._readers.get()` with **no timeout**, once the queue drained **every read blocked forever** while the pool still reported `state="ready"` and raised no `PoolError`. The existing chaos/slow tests masked it (they asserted only a health symptom, never the loud-failure contract, and never issued the follow-up read that would hang).

- **Bounded reader acquire** (`db/pool.py` `_acquire_reader`): reads now wait at most `pool_reader_acquire_timeout_sec` (default 30 s) for a free reader; on exhaustion they raise `PoolError` (→ 503) instead of hanging — fail loud, not silent.
- **Lost-slot tracking + heal-on-exhaustion:** a give-up replacement now records the lost slot (`_lost_reader_slots`) instead of silently leaking it; on an acquire timeout with a recorded deficit the pool opens a fresh reader, so capacity **recovers automatically once the fault clears** (rather than requiring a restart).
- New setting `pool_reader_acquire_timeout_sec` (default 30.0, range 0<t≤300).
- New regression tests `tests/db/test_pool_reader_exhaustion.py` (exhaustion → `PoolError` within bounded wall-clock, not a hang; recovery after the fault clears). Strengthened the two masking storm tests to assert the lost-slot contract. Full suite: 966 pass + 3 slow.

### Fixed — Stability: scheduler `start()` no longer leaks a stale instance (SEV-2) — 2026-06-02

From the 2026-06-02 code review. `SchedulerManager.start()` guarded idempotency with `if self._scheduler is not None and self._scheduler.running: return`. On the **non-running** path — a held-but-stopped scheduler, e.g. after a prior `shutdown()` that raised partway and left `_scheduler` dangling — `start()` fell through and **overwrote** `self._scheduler` with a fresh `AsyncIOScheduler`, silently abandoning the prior object instead of disposing of it. The "idempotent start" contract was false on that path. Currently unreachable via the single-call lifespan, but a latent lifecycle bug.

- `start()` now disposes any held-but-stopped scheduler (warning `scheduler.replacing_stale_instance` + new best-effort `_dispose_stale_scheduler()`, which clears the reference and stops the instance if it is somehow still running) **before** building a fresh one — the manager never abandons a scheduler it owns.
- Hardened per an adversarial review of the fix: `start()`/`shutdown()` are now serialized behind an `asyncio.Lock`, and `_dispose_stale_scheduler()` is synchronous, so the rebuild is atomic and a future concurrent caller (e.g. a restart endpoint) can never race to construct two schedulers. Uncontended acquire does not suspend, so the single sequential lifespan path is unchanged. (The reviewed TOCTOU/`wakeup`-after-`_eventloop=None` races were shown empirically to be unreachable in the current code; the lock makes the atomicity explicit and durable rather than resting on a subtle no-await invariant.)
- +3 regression tests (`tests/scheduler/test_manager.py`): replacing a stale non-running instance emits the warning, runs the dispose path, and swaps cleanly (no silent leak); end-to-end recovery after a dangling scheduler yields a fully functional, job-registered scheduler; and two concurrent `start()` calls after a dangling scheduler converge on exactly one running instance. Tests use `structlog.testing.CapturingLogger` patched onto the module logger (the app sets `cache_logger_on_first_use=True`, which defeats `capture_logs` once any earlier test caches the bound logger) and poll for APScheduler's deferred shutdown to keep the precondition deterministic. Full suite: 966 pass. ruff/mypy(strict, `src/`)/gitleaks clean. Security audit: 0 findings (`docs/security-audits/scheduler-start-leak-fix-security-audit.md`).

### Added — F5 Steam CDN Prefill — 2026-05-29

Implements F5 from PROJECT_BIBLE §1.2 — downloads a Steam game's depot chunks **through** the lancache so they get cached. Together with F7 this closes the orchestrator's core loop (prefill → cache → validate). Steam-only; F6 (Epic) deferred.

- New `src/orchestrator/prefill/downloader.py` — async httpx engine. For each chunk, `GET {lancache_base_url}/depot/{depot_id}/chunk/{sha}` with `User-Agent: Valve/Steam HTTP Client 1.0` + `Host: lancache.steamcontent.com`, **streamed and discarded**, so lancache caches it under the exact key F7 validates (verified live, spike A5). Bounded by `Semaphore(chunk_concurrency)`; per-chunk read timeout + retry/backoff (`[1,4,16]s`, 4xx not retried). Chunk URLs are unauthenticated — no manifest request code needed.
- New `src/orchestrator/jobs/handlers/prefill.py` — `prefill` job handler: sets `games.status='downloading'`, builds the deduped `(depot_id, sha)` chunk list (latest manifest per depot → worker `manifest.expand`, reusing F7's path; fetches manifests first if the game has none), downloads, and on full success **enqueues a `validate` job (ID5)**. Any failed chunk → `games.status='failed'` + job failed.
- New `POST /api/v1/games/{game_id}/prefill` (`api/routers/prefill_trigger.py`) — bearer-gated, in-flight dedup, 202/400/404/503.
- Settings: `lancache_base_url` (`http://127.0.0.1`), `steam_cdn_host` (`lancache.steamcontent.com`), `prefill_user_agent`, `prefill_chunk_timeout_sec` (10), `prefill_chunk_max_attempts` (3); reuses the pre-staged `chunk_concurrency` (32).
- ~25 new tests (downloader via httpx MockTransport: headers/path/retry/4xx/concurrency/progress; handler status transitions + ID5 enqueue + fetch-if-no-manifests; trigger 202/dedup/404/400/auth/503; settings bounds). Full suite: 963 pass. ruff/mypy/gitleaks/semgrep clean; security audit 0 SEV (`docs/security-audits/f5-steam-prefill-security-audit.md`).

### Fixed — F7 validator excludes unreadable (mode-000) cache files — 2026-05-29

Bundled with F5 (operator-approved). `disk_stat` now requires the owner-read bit (`st_mode & 0o400`) in addition to exists + size>0. ~1.7% of cache files on the host are mode-000 — they exist but lancache (`www-data`) can't read them (`Permission denied` → 500 → re-download), so they were being over-counted as cached. The check uses `stat()` only (no `open()`), so it works despite the orchestrator (uid 1000) not being able to read `www-data:600` files. Operational finding: issue #128.

### Fixed — UAT-9 hardening (BL12 + F7 agent sweep) — 2026-05-29

Remediation of the UAT-9 adversarial agent sweep over BL12 + F7 (pre-live-test hardening). Deferred SEV-3/4 items tracked in issues #121–#123.

- **Security/correctness (SEV-2):** `cache_levels` is now validated both at config load (`Settings`) and in `cache_path` — widths must each be ≥1 and total ≤32. A value like `"0"` or `"99"` previously passed the regex and silently produced wrong cache paths (validator reporting *everything missing* deployment-wide).
- **SEV-2 — large-manifest IPC (S2-1/S2-2):** `manifest.fetch` packed all depots into one IPC response line, overflowing the 10 MiB cap on 50+ depot games (worker killed → restart-storm); `manifest.expand` inflated a stored BLOB to a ~170 MB stdin line. Both now use a **temp-file handoff**: the producer writes the BLOB to a temp file on the shared container FS (`tempfile.gettempdir()`, uuid-named) and the IPC carries the path; the consumer reads then unlinks. Eliminates IPC-size limits for both ops.
- **SEV-3 — validator robustness:** a manifest that expands to zero chunks is now classified `cached` (up to date), not `error`; a malformed chunk SHA yields `outcome=error` instead of an uncaught crash that loses the whole job; `validate_game` asserts the worker-parsed `depot_id` matches the DB row (fails closed on mismatch).
- **SEV-3/4 polish:** D8 path-containment backstop in `cache_path`; `validate_chunks` no longer follows symlinks (a symlinked cache path is not a genuine chunk) and aggregates per-file stat errors into one WARN per run.
- Tests: +~15 (cache_levels bounds, 0-chunk, malformed-SHA, depot mismatch, symlink, temp-file handoff round-trips). Full suite: 928 pass. ruff/mypy/gitleaks/semgrep clean.

### Added — F7 Cache Validator (disk-stat) — 2026-05-28

Implements F7 from PROJECT_BIBLE §1.2 — the orchestrator's core value proposition. Determines whether a Steam game's depot-manifest chunks are present in the lancache on-disk cache by computing each chunk's nginx cache path and `os.stat`-ing it. Records a `validation_history` row and updates `games.status`. `/health.validator_healthy` is now real.

- New `src/orchestrator/validator/cache_key.py` — pure, offline cache-key derivation. The nginx key is `md5(identifier + uri + slice_range)`; the on-disk path consumes hex from the END of the digest per `levels` (for `2:2`: `<H[-2:]>/<H[-4:-2]>/<H>`). **Verified empirically against the live lancache (spike A4), correcting two FRD errors: 10 MiB slice (not 1 MiB) and the levels directory ordering.** Validates `depot_id`/`sha_hex` shape (path-traversal guard).
- New `src/orchestrator/validator/disk_stat.py` — `validate_chunks` (batched `os.stat` via `run_in_executor`; cached = exists AND size>0, never size-match) + `validate_game` (latest manifest per depot, dedup chunk SHAs, classify cached/partial/missing/error).
- New worker IPC op `manifest.expand` (`platform/steam/worker.py`) — **offline** zstd-decompress + `DepotManifest(data)` parse in the worker venv (ADR-0013 D14), returning `{depot_id, chunk_shas}`. No Steam session required, so validation works even with expired auth. Plus `client.manifest_expand()` + per-op timeout.
- New `src/orchestrator/jobs/handlers/validate.py` — `validate_handler`: writes `validation_history` (`method='disk_stat'`) and maps outcome → `games.status` (cached→`up_to_date`, partial/missing→`validation_failed`; **`error` never clobbers status**).
- New `POST /api/v1/games/{game_id}/validate` (`api/routers/validate_trigger.py`) — bearer-gated, in-flight dedup, 202/400/404/503.
- New `src/orchestrator/validator/self_test.py` — startup self-test (cache root is a listable dir + key-derivation smoke) wires `app.state.validator_healthy`; `/health` now includes it in the `all_healthy` conjunction (was a BL5 stub-false).
- Settings: `steam_cache_identifier` (default `steam`) + `steam_worker_manifest_expand_timeout_sec` (default 120, 30..600).
- ~50 new tests (cache_key golden vectors incl. 3 real cached chunks, disk_stat engine, validate handler, trigger router, self-test, health gating, settings, migration). Full suite: 919 pass. ruff/mypy/gitleaks/semgrep clean; security audit 0 SEV (`docs/security-audits/f7-cache-validator-security-audit.md`).

### Data Model — `manifests.depot_id` (migration 0003) — 2026-05-28

Adds a nullable `depot_id INTEGER` column to `manifests` plus index `idx_manifests_game_depot(game_id, depot_id, fetched_at DESC)`. F7 needs `depot_id` to build chunk URLs (`/depot/<depot_id>/chunk/<sha>`) and to select the latest manifest per depot. The BL12 `manifest_fetch` handler now populates it (the depot id was already in the worker IPC payload). Forward-only, nullable `ADD COLUMN` (STRICT-safe, no table rebuild); no backfill needed (no live manifest data exists yet). CHECKSUMS manifest pinned.

### Added — BL12 Steam Manifest Fetcher (F1 milestone 3/3) — 2026-05-28

Implements BL12 from PROJECT_BIBLE §1.2 MVP cutline — the final F1 milestone. Fetches the operator's owned depot manifests for a single Steam app via the worker subprocess's Steam CDN client and upserts the `manifests` table, recording version, chunk count, total bytes, and the raw compressed manifest BLOB. Unblocks the F7 validator (which deserializes the stored BLOB inside the worker venv).

- New `manifest_fetch` job kind. Migration [`0002_jobs_kind_manifest_fetch.sql`](src/orchestrator/db/migrations/0002_jobs_kind_manifest_fetch.sql) extends the `jobs.kind` CHECK constraint (SQLite can't ALTER a CHECK in place — uses the snapshot→drop→recreate→restore recipe with a regex-clean expected-tables set).
- New [`src/orchestrator/jobs/handlers/manifest_fetch.py`](src/orchestrator/jobs/handlers/manifest_fetch.py) — `manifest_fetch_handler`. Looks up `app_id` from `games`, calls `steam_client.manifest_fetch(app_id)`, UPSERTs each returned depot manifest `ON CONFLICT(game_id, version)`, and sets `games.size_bytes` to the SUM of manifest `total_bytes` (full install size across depots). Re-fetch of the same `manifest_gid` is idempotent; a new gid adds a historical row.
- New worker IPC op `manifest.fetch` in [`src/orchestrator/platform/steam/worker.py`](src/orchestrator/platform/steam/worker.py) — lazily constructs a `CDNClient`, calls `cdn.get_manifests(app_id, branch="public")`, and returns `{manifests: [{depot_id, manifest_gid, name, total_bytes, chunk_count, raw_b64}, ...]}`. Per spike-A3, the raw manifest is serialized via protobuf `.serialize()` (NOT pickle — `CDNDepotManifest` holds an unpicklable `cdn_client` back-reference), then zstd-compressed and base64-encoded.
- New [`src/orchestrator/api/routers/manifest_trigger.py`](src/orchestrator/api/routers/manifest_trigger.py) — `POST /api/v1/games/{game_id}/manifest/fetch`. Handler-side dedup of in-flight jobs (race-tolerant per P8); 202 + `job_id`, 400 non-steam, 404 unknown game, 503 on `PoolError`.
- `client.manifest_fetch(app_id)` method + per-op `manifest.fetch` timeout override on `SteamWorkerClient`.
- `NotAuthenticated` from the worker flips `platforms.auth_status='expired'` before re-raising (mirrors the BL11 F-UAT6-3 fix), so an expired session surfaces in `/platforms`.
- Anomaly guard: a single manifest BLOB exceeding `Settings.manifest_size_cap_bytes` (default 128 MiB) raises rather than storing — defends against a malformed/hostile CDN response.
- 35 new tests: 13 handler (`tests/jobs/test_manifest_fetch_handler.py`), 9 router (`tests/api/test_manifest_trigger_router.py`), settings bounds (`tests/core/test_settings.py`), client IPC round-trip (`tests/platform/steam/test_client_unit.py`), migration runner coverage. Full suite: 874 pass.

### Data Model — `jobs.kind` adds `manifest_fetch` (migration 0002) — 2026-05-28

`jobs.kind` CHECK constraint extended from `('prefill','validate','library_sync','auth_refresh','sweep')` to additionally allow `'manifest_fetch'`. Forward-only; the recipe preserves all existing rows and recreates the four `idx_jobs_*` indexes identically to 0001. Rollback: restore from backup (no down-migration — STRICT table CHECK changes are not reversible without a data round-trip). CHECKSUMS manifest pinned for supply-chain tamper detection.

### Added — F10 Status Page — 2026-05-28

Implements F10 from PROJECT_BIBLE §1.2 + §9.3. Single-file HTML status dashboard at `GET /`. Operator-facing summary of system state — Health, Platforms, Active Jobs, Library Stats, Recent Errors — polled from the existing `/api/v1/*` endpoints.

- New [`src/orchestrator/api/routers/status.py`](src/orchestrator/api/routers/status.py) — embeds a single-file HTML+CSS+vanilla-JS page. Self-contained: no external dependencies (works offline on LAN-only deployments).
- `GET /` is auth-exempt at the page-fetch level (Bible §9.3) — the embedded JS prompts the operator for the bearer token at first load and persists it in `sessionStorage` for subsequent `/api/v1/*` calls. The data endpoints themselves remain auth-gated by `BearerAuthMiddleware`.
- Accessibility (Intake §9 colorblind constraint): every status indicator combines **color + ASCII icon + text label**. Text label is the hard constraint — survives even with color stripped.
- Polling: `/health`, `/platforms`, `/jobs` (queued + running) every 2 s; `/games`, `/manifests`, `/jobs?state=failed` every 10 s. Backs off to 10 s on 5xx until success.
- Security headers: `Cache-Control: no-store`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`. `<meta name="robots" content="noindex,nofollow">`.
- Bundle size: ~14 KB raw, ~5.8 KB gzipped — well under the Bible §9.3 < 20 KB ceiling.
- 18 new tests: route returns 200 + text/html, security headers, auth exemption, panel/pill IDs present, accessibility text labels, size invariants, no-external-deps regex check, endpoint references for drift detection.

### Added — F12 Scheduler subsystem — 2026-05-28

Implements F12 from PROJECT_BIBLE §1.2 MVP cutline and JQ3 (`/health.scheduler_running` is now real). APScheduler 3.11.2 `AsyncIOScheduler` integrated into FastAPI lifespan; periodically enqueues `library_sync` jobs for the BL11 jobs worker to execute.

- New `src/orchestrator/scheduler/` package with `SchedulerManager` (wraps `AsyncIOScheduler`) + `enqueue_library_sync` cron callback. `replace_existing=True` jobs registered at boot; in-memory `MemoryJobStore` (default) means cron config re-renders on every restart.
- Settings:
  - `scheduler_enabled: bool = True` — diagnostic / dev escape hatch
  - `scheduler_library_sync_interval_sec: int = 21600` (6h, range 60..86400)
- Lifespan ordering: scheduler starts at step 4b (between jobs worker spawn and lancache probe init); shuts down FIRST in teardown so it can't enqueue work during shutdown.
- `/health.scheduler_running` reads `app.state.scheduler_manager.running`. No-lifespan test fixtures fall back to `False` via `getattr(..., None)` guard.
- Cron callbacks include dedup against existing queued/running library_sync rows (mirrors the manual sync endpoint) so cron + operator triggers don't race onto duplicate rows.
- 25 new tests: 7 in `tests/scheduler/test_jobs.py` (enqueue + dedup + error swallow), 7 in `tests/scheduler/test_manager.py` (start/stop/running/jobs), 3 in `tests/api/test_lifespan_scheduler.py` (integration), 5 in `tests/core/test_settings.py` (defaults + bounds), 3 in `tests/api/test_health_endpoint.py` (probe wiring). Full suite: 830 pass.
- Updated `tests/api/test_lifespan.py::test_lifespan_returns_503_through_handler_when_unhealthy` — `scheduler_running` is now `True` post-F12; `validator_healthy` is the remaining stub-false subsystem keeping /health at 503.

### Fixed — ID2 lancache probe: real lancache returns 204 with header identifier — 2026-05-28

Surfaced by post-PR-#113 deployment testing against the running `lancachenet/monolithic` image: lancache's `/lancache-heartbeat` endpoint returns **HTTP 204 No Content** (not 200) and identifies itself via the **`X-LanCache-Processed-By`** response header. PR #113's `LancacheProbe._refresh()` strictly checked for 200 → would have reported `lancache_reachable: false` even against a healthy lancache.

- `LancacheProbe` now accepts any 2xx status code AND requires the `X-LanCache-Processed-By` header. The header check is positive identification — defends against misconfigured DNS bypass / wrong target where some other 2xx-responding service would otherwise pass the probe.
- Headers checked case-insensitively (httpx normalizes lookup).
- New structured log event: `lancache.probe.missing_identifier_header` (WARN) fires when a 2xx response arrives without the lancache header — helps operators diagnose "responsive endpoint, wrong target."
- 5 new tests in `tests/lancache/test_heartbeat.py` (204 with header, 200 with header, all-2xx-with-header, 2xx-without-header-rejected, case-insensitive header match). Renamed `test_non_200_returns_false` → `test_non_2xx_returns_false`.

### Added — ID6 Startup Job Reaper — 2026-05-27

Implements `docs/phase-0/frd.md:649` ID6 — the "startup reaper for abandoned jobs" requirement. Closes the SEV-3 deployment-shape finding F-UAT6-8 (stale `library_sync` jobs surviving container restarts forever).

- New `src/orchestrator/jobs/reaper.py` with `reap_running_jobs(pool) -> int`. Single atomic `UPDATE jobs SET state='failed', error=..., finished_at=CURRENT_TIMESTAMP WHERE state='running'`.
- FastAPI lifespan calls the reaper after pool init but before the jobs worker task spawns — orphans get cleaned before the new worker could conceivably mis-claim them. Defensive try/except around the call so a failed reap doesn't abort boot.
- Tests: 7 unit tests in `tests/jobs/test_reaper.py` (empty table, no-running, single, multiple, mixed-states, idempotency, error-message length contract). 3 integration tests in `tests/api/test_lifespan_reaper.py` driving the real lifespan via `asgi_lifespan.LifespanManager` — seeds an orphaned `running` job pre-boot, verifies it's flipped to `failed` post-boot.

### Added — ID2 Lancache self-test — 2026-05-27

Implements the ID2 implicit-dependency feature from `docs/phase-0/frd.md:645` and `docs/phase-1/architecture-proposal.md` — the operator-facing `/api/v1/health` endpoint now surfaces a real `lancache_reachable` boolean derived from an HTTP probe to `<lancache>/lancache-heartbeat`, replacing the BL5 stub-false.

- New `src/orchestrator/lancache/` package with `LancacheProbe` (async, cache-TTL'd, concurrency-safe via `asyncio.Lock`). 16 tests cover happy path, every documented httpx failure mode, TTL cache hit/miss/refresh, concurrent-probe collapse, and URL validation.
- New Settings fields:
  - `lancache_heartbeat_url` (default `http://lancache/lancache-heartbeat`)
  - `lancache_probe_timeout_sec` (default 5.0, range 0–60)
  - `lancache_probe_cache_ttl_sec` (default 30.0, range 0–600)
- FastAPI lifespan startup constructs the singleton probe and stashes it on `app.state.lancache_probe`. The `/health` router calls `await probe.probe()` per request (cache-fast — usually no IO).
- Tests in `tests/api/test_health_endpoint.py` verify the wiring through stub probes; the no-lifespan `unit_app` fixture falls back to `False` instead of crashing.

### Fixed — Post-UAT-6 SEV-2 batch — 2026-05-27

Closes #107 (licenses enumeration) and #109 (`get_product_info` timeout) — both surfaced by the UAT-6 live operator session against a real Steam account.

- **#107** — Worker library enumeration extracted from `worker.py` into a pure, unit-testable `enumerate.py` module:
  - `wait_for_licenses(client, timeout=10s)` polls `client.licenses` (which is `dict[int, License]`, populated asynchronously by `EMsg.ClientLicenseList`) until non-empty or deadline
  - `enumerate_apps(client, batch_size=50)` iterates `licenses.values()` (the previous code iterated the dict yielding keys, then `getattr(int, "package_id")` returned None — explaining the "0 apps for every real account" symptom)
  - Skips `auto_access_tokens=True` for the package call — `licenses[pid].access_token` is already known, saving one Steam round-trip per batch
- **#109** — Chunks `get_product_info(packages=...)` and `get_product_info(apps=...)` into batches of 50. New `Settings.steam_worker_library_enumerate_timeout_sec` (default 300, range 30–3600) drives a per-op timeout override in `SteamWorkerClient._send_and_await` so library_enumerate gets a 5-minute budget while other ops keep the 30s default.

Test coverage: 30 new tests in `tests/platform/steam/test_enumerate.py` covering the chunking, wait, build-package-request, extract-app-ids, extract-app-metadata, and end-to-end enumeration paths; 3 new tests in `tests/platform/steam/test_client_unit.py` for the per-op timeout override. Full suite: 760 tests pass.

### Documentation

- New `spikes/spike_a2_steam_modern.md` — full steam-next 1.4.4 API investigation documenting the actual licenses/get_product_info/login surfaces that BL10/BL11 had wrong.
- New `docs/known-limitations.md` — operator-facing note explaining the steam-next-driven container-restart re-auth requirement.
- Closed #108 (session persistence) with detailed won't-fix-at-current-scope rationale referencing the spike doc. Opened strategic follow-up #111 for future Steam-library evaluation.

### Security — UAT-6 SEV-2 remediation — 2026-05-26

Three production-blocking findings from the UAT-6 agent sweep, all fixed test-first:

- **F-UAT6-1 [SEV-2]** (`src/orchestrator/platform/steam/client.py`) — `SteamWorkerClient.start()` now passes `limit=MAX_IPC_LINE_BYTES + 1 KiB` to `asyncio.create_subprocess_exec`, sizing the StreamReader's internal buffer above asyncio's default 64 KiB. Pre-fix, any Steam library response > 64 KiB (true for any account with ~600+ apps) would have crashed the reader task on a raw `ValueError` from `readline()`, leaked the worker subprocess, and prevented the restart-storm guard from firing. The `_read_loop` now also catches `ValueError` and `LimitOverrunError`, emitting `steam_worker.ipc_response_overflow` and calling `_on_worker_died(reason='response_too_large')`.
- **F-UAT6-2 [SEV-2]** (`src/orchestrator/platform/steam/{client,worker}.py`) — Worker now reads its credential-location directory from `os.environ["ORCH_STEAM_SESSION_DIR"]` (falling back to the historical default) instead of the hardcoded `/var/lib/orchestrator/steam_session`. `SteamWorkerClient.start()` forwards `Settings.steam_session_dir` into the subprocess env. Pre-fix, operators with a customized volume mount silently lost refresh-token persistence across restarts.
- **F-UAT6-3 [SEV-2]** (`src/orchestrator/jobs/handlers/library_sync.py`) — `library_sync_handler` now catches `SteamWorkerError(kind='NotAuthenticated')`, updates `platforms.auth_status='expired'` and `last_error`, then re-raises so the job is still marked failed. Other `SteamWorkerError` kinds (e.g. `SteamAPIError`) leave `auth_status` unchanged — those represent transient failures, not session expiry. Pre-fix, `GET /platforms` would show `auth_status='ok'` while `GET /platforms/steam/auth/status` simultaneously returned `authenticated=false`.

### Added — BL11 Steam Library Sync (F1 milestone 2/3) — 2026-05-25
- `src/orchestrator/jobs/` package — generic asyncio job dispatcher
  (`worker.py`, `handlers/__init__.py` registry). Single-loop topology
  (spec D10) with atomic SELECT-then-UPDATE claim under `BEGIN IMMEDIATE`
  so concurrent claims serialize.
- `library_sync` handler (`src/orchestrator/jobs/handlers/library_sync.py`)
  calls `library.enumerate` on the steam worker subprocess and upserts the
  `games` table via `INSERT ... ON CONFLICT(platform, app_id) DO UPDATE` —
  re-sync is idempotent; downstream lifecycle columns (status,
  cached_version, last_validated_at) are preserved.
- `POST /api/v1/platforms/steam/library/sync` — manual sync trigger with
  handler-side dedup of queued/running jobs (existing in-flight job_id
  returned instead of creating a duplicate).
- `library.enumerate` IPC op on the steam worker subprocess. Walks
  `_client.licenses` → `get_product_info(packages=...)` → `get_product_info(apps=...)`
  to assemble owned-app metadata; live Steam validation deferred to UAT-6.
- `SteamWorkerClient.library_enumerate()` async method.
- Auto-queue `library_sync` job after BOTH Steam auth-success paths
  (no-2FA and 2FA), best-effort — DB failure during enqueue is logged
  but does NOT fail the auth response.

### Changed — BL11
- FastAPI lifespan now spawns the jobs worker asyncio task at startup
  and cleanly stops it (5 s shutdown timeout, then cancel) ahead of
  steam-client + pool shutdown.

### Infrastructure — BL11
- Settings field `jobs_worker_poll_interval_sec` (range 0.05–60.0,
  default 1.0) governs the empty-queue poll cadence.

### Documentation — BL11
- New BL11 feature entry in `FEATURES.md`.
- Plan: `docs/superpowers/plans/2026-05-25-bl11-library-sync.md`.

### Security
- **UAT-5 remediation (7 findings)** hardening the BL5-BL9 API surface:
  - **U5-1 [SEV-2]** (`middleware.py`) — bearer-auth Authorization header now
    decoded with `errors="strict"` (was `errors="ignore"`, which silently
    dropped non-ASCII bytes); added 4096-byte header-size cap. Non-conforming
    HTTP clients can no longer send byte sequences that decode to the same
    token via silent normalization.
  - **U5-2 [SEV-2]** (`routers/games.py`, `routers/jobs.py`, `routers/platforms.py`) —
    per-row response-model construction wrapped in `try/except ValidationError`.
    Out-of-Literal DB values (CHECK-constraint drift, raw SQL writes) now drop
    the offending row with a structured `api.{entity}.row_dropped` log instead
    of crashing the whole request to 500.
  - **U5-3 [SEV-2]** (`routers/games.py`, `routers/jobs.py`) — defensive
    `isinstance(raw_meta, (str, bytes, bytearray))` guard before `len()` on
    metadata/payload bytes. Future pool drivers that return non-buffer types
    (dict, int) no longer raise unhandled TypeError to 500.
  - **U5-4 [SEV-2]** (`_query_helpers.py`) — `_coerce_value` rejects
    non-finite floats (`NaN`, `Infinity`, `-Infinity`). Previously these
    flowed through to `json.dumps` and crashed to 500; now they 400 with a
    clear `value must be finite` message.
  - **U5-5 [SEV-2]** (`routers/platforms.py`) — platforms now rejects any
    query parameter with 400 for cross-router consistency. Previously
    `?password=foo` silently returned 200 (the other 3 F9 endpoints all 400).
  - **U5-6 [SEV-2]** (`routers/platforms.py`) — added `PlatformsMeta` to the
    response envelope (`{platforms, meta}`). Envelope shape now matches
    games/jobs/manifests; meta carries `total` plus empty
    `applied_filters`/`applied_sort` (platforms doesn't paginate or filter).
  - **U5-8 [SEV-3]** (`routers/games.py`, `routers/jobs.py`) — both routers
    declare an empty `IncludeAllowList` and call `parse_includes`. Any
    `?include=foo` value now rejects with 400; previously silently ignored.
    Locks in the BL9 convention so future typos surface.

  See [UAT-5 session](tests/uat/sessions/2026-05-20-session-5/) for full
  consolidated findings + 4 individual + 2 umbrella issues filed (#78-#87).

### Added
- **BL10 — Steam authentication substrate** (F1 milestone, BL10/3). First
  real data-ingestion feature substrate. Subprocess-isolated steam-next
  worker (gevent-patched, separate venv) communicates with the asyncio
  orchestrator via newline-delimited JSON over stdin/stdout pipes.
  New endpoints:
  - `POST /api/v1/platforms/steam/auth` (loopback-only) — initiates
    Steam login; returns `200` (no 2FA) or `202 + challenge_id` (2FA
    required).
  - `POST /api/v1/platforms/steam/auth/{challenge_id}` (loopback-only) —
    completes 2FA with a code; 5-min TTL on challenges.
  - `GET /api/v1/platforms/steam/auth/status` (bearer; NOT loopback-only;
    Game_shelf reads it).

  Session persistence: steam-next manages its own credential dir at
  `/var/lib/orchestrator/steam_session/` (mode 0700); the orchestrator
  writes a metadata JSON at `/var/lib/orchestrator/steam_session.json`
  (mode 0600) — NEVER contains tokens, only `{steam_id, username,
  last_refreshed_at, sha256_prefix, auth_method_version}`. Atomic write
  via `os.replace` from a tempfile.

  `platforms` table updates: `auth_status` transitions `never → ok` or
  `→ error`; `last_sync_at` updated on success; `last_error` populated
  on failure (truncated to 200 chars); `config` JSON has `{steam_id,
  username, last_refreshed_at}` — NEVER tokens (D12).

  Settings additions: `steam_worker_python_path`,
  `steam_worker_ipc_timeout_sec` (default 30), `steam_worker_max_restart_attempts`
  (default 3), `steam_session_dir`, `jobs_worker_poll_interval_sec`
  (used in BL11; pinned here for venv-shape stability).

  See [F1 spec](docs/superpowers/specs/2026-05-24-f1-steam-credentials-fetcher-design.md)
  and [ADR-0013](docs/ADR%20documentation/0013-steam-subprocess-isolation.md)
  for full architecture.
- **`GET /api/v1/manifests`** (BL9 / Feature 9 partial) — third paginated F9
  read endpoint, introduces the **`?include=` opt-in expansion convention**.
  Default sort `fetched_at:desc` (matches `idx_manifests_game_fetched`).
  Per-endpoint filterable: `game_id` (eq, `_in`), `version` (eq, `_in`),
  `fetched_at` (range), `chunk_count` (range), `total_bytes` (range).
  Sortable: `id`, `game_id`, `version`, `fetched_at`, `chunk_count`,
  `total_bytes`. `raw` BLOB column intentionally excluded. With
  `?include=game`, the response embeds a `game: {title, platform, app_id}`
  summary via a follow-up `WHERE id IN (...)` games lookup keyed by the
  distinct game_ids on the page (switched from the LEFT JOIN spec'd in D7
  to avoid an ambiguous-`id` issue with the unqualified ORDER BY tie-breaker
  — same wire behavior, cleaner SQL). Adds `IncludeAllowList` +
  `parse_includes` to `_query_helpers.py` (+~30 LoC, identifier-validated
  + `"include"` reserved) — future endpoints can opt-in to FK expansion
  cheaply. See
  [spec](docs/superpowers/specs/2026-05-20-bl9-manifests-readonly-design.md)
  and [audit](docs/security-audits/bl9-f9-manifests-readonly-security-audit.md).
- **`GET /api/v1/jobs`** (BL8 / Feature 9 partial) — second paginated F9
  read endpoint. Returns the orchestrator jobs feed with filter, sort,
  and pagination. Default sort `id:desc` (most-recently-created first);
  active jobs surface via `?state_in=queued,running`. Per-endpoint
  filterable: `kind`, `game_id`, `platform`, `state`, `progress` (range),
  `source`, `started_at`/`finished_at` (range). Sortable: `id`, `kind`,
  `state`, `progress`, `started_at`, `finished_at`. `payload` JSON column
  included as parsed dict (UAT-4 hardening: 64 KiB cap + RecursionError
  catch + null on parse failure); `error` truncated to 200 chars.
  Validates the proposition that BL7+UAT-4-hardened `_query_helpers.py`
  conventions propagate cheaply — **zero changes to the shared module**.
  See [spec](docs/superpowers/specs/2026-05-20-bl8-jobs-readonly-design.md)
  and [audit](docs/security-audits/bl8-f9-jobs-readonly-security-audit.md).
- **`GET /api/v1/games`** (BL7 / Feature 9 partial) — first paginated F9
  read endpoint. Returns the games library with filter (operator-suffix
  syntax: `field`, `field_in`, `field_gte`, `field_lte`), sort (multi-field
  with `:asc`/`:desc` + server-appended `id:asc` tie-breaker with
  de-duplication), and offset-based pagination (default 50, max 500,
  reject 400 above max). Rich meta envelope: `total`, `limit`, `offset`,
  `has_more`, `applied_filters`, `applied_sort`. New shared module
  `src/orchestrator/api/_query_helpers.py` provides parser/validator/SQL
  builder primitives reusable by every future paginated F9 endpoint
  (`/jobs`, `/manifests`, etc.). `metadata` column included as parsed JSON
  (null on parse failure); `last_error` truncated to 200 chars (BL6
  pattern). Pool failures translate to 503 with structured
  `api.games.read_failed` log. SQL injection resistance pinned by both
  unit tests and a Hypothesis property test. See
  [spec](docs/superpowers/specs/2026-05-17-bl7-games-readonly-design.md)
  and [audit](docs/security-audits/bl7-f9-games-readonly-security-audit.md).
- **`GET /api/v1/platforms`** (BL6 / Feature 9 partial) — first real
  domain endpoint on the BL5 substrate. Returns the auth + sync status
  of every configured platform, with Steam pinned first in the response
  order. Six fields per platform (name, auth_status, auth_method,
  auth_expires_at, last_sync_at, last_error); `config` column
  intentionally excluded from the response surface. `last_error`
  truncated to 200 chars at the API layer (defense-in-depth on top of
  upstream redaction). Pool failures translate to HTTP 503 with a
  structured `api.platforms.read_failed` log event. Locks the wrapped
  envelope shape `{"<resource>": [...]}` that every future F9 read
  endpoint will inherit. See
  [spec](docs/superpowers/specs/2026-04-30-bl6-platforms-readonly-design.md)
  and [audit](docs/security-audits/bl6-f9-platforms-readonly-security-audit.md).
- **FastAPI app skeleton** (BL5 / Feature 5) — `create_app()` factory at
  `src/orchestrator/api/main.py`. Lifespan runs migrations + initializes
  the BL4 pool singleton on startup; closes the pool with the BL4 30 s
  hard timeout on shutdown. Run with
  `uvicorn orchestrator.api.main:create_app --factory --host 127.0.0.1 --port 8765`.
  See [ADR-0012](docs/ADR%20documentation/0012-fastapi-skeleton-architecture.md).
- **`GET /api/v1/health`** endpoint per Bible §8.4. Returns the 7-field
  response (status / version / uptime_sec / scheduler_running /
  lancache_reachable / cache_volume_mounted / validator_healthy /
  git_sha) with HTTP 200 if all subsystems healthy, 503 otherwise.
  **Note:** BL5 ship state intentionally returns 503 because three
  subsystems (`scheduler_running`, `lancache_reachable`,
  `validator_healthy`) are stub-false until BL6+ flips them as features
  land. Container HEALTHCHECK and k8s liveness probes should expect 503
  during this transition.
- **OpenAPI schema** at `/api/v1/openapi.json`, **Swagger UI** at
  `/api/v1/docs`, **ReDoc** at `/api/v1/redoc`. `bearerAuth`
  security_scheme registered so Swagger UI's Authorize button works.
- **`asgi-lifespan==2.1.0`** added to `requirements-dev.txt` for
  test-time lifespan integration.

### Security
- **TM-013 fingerprinting defense:** bearer-auth implemented as pure
  ASGI middleware (not FastAPI Depends), so 404s on non-exempt paths
  also require auth. Returns 401 with timing-safe `hmac.compare_digest`
  comparison (UTF-8-encoded bytes, length-tolerant).
- **OQ2 loopback enforcement:** path pattern
  `^/api/v1/platforms/[^/]+/auth$` additionally requires
  `request.client.host == "127.0.0.1"`. The route is reserved in BL5
  (the actual handler lands in F1/F2); the middleware logic is in
  place so BL6+ inherits enforcement automatically.
- **TM-012 log redaction:** rejected bearer tokens logged with
  `rejection_fingerprint` (8 hex of SHA-256, non-reversible). Field
  name avoids the "token"/"auth"/"bearer"/"secret" keywords because
  ID3's `_redact_sensitive_values` would auto-redact them. Verified by
  `test_no_raw_token_in_logs` and `test_auth_rejected_event_emits_with_sha256_prefix`.
- **TM-018 memory bomb defense:** ASGI middleware enforces 32 KiB
  request-body cap (Bible §9.2). Two paths: Content-Length proactive
  check (immediate 413 before any read); streaming check via
  `receive()` interception (interrupts mid-stream when accumulated
  bytes exceed cap). Streaming variant verified by direct middleware
  unit test against a fake downstream app.
- **CORS hardened:** `allow_credentials=False`. Bearer-token auth flows
  in `Authorization` header, not cookies — closes the
  `allow_origins=*` + `allow_credentials=true` footgun by constraint.
  `allow_headers` whitelist: `Authorization`, `Content-Type`,
  `X-Correlation-ID`. `expose_headers`: `X-Correlation-ID` (for
  Game_shelf to log + correlate API calls).
- **Correlation-ID propagation:** outermost middleware enters ID3's
  `request_context()` per-request. Echoed in response header. Every
  log line during request processing carries the correlation_id via
  structlog contextvar — downstream debugging can grep one CID for
  the full request trace.

#### UAT-3 remediation (2026-04-30)

Empirical UAT pass plus 5 parallel agents surfaced 11 SEV-2 + 4 SEV-3
items against the BL5 surface; all live + queued items fixed test-first
in this revision. See
`tests/uat/sessions/2026-04-27-session-3/agent-results/_consolidated.md`
and `tests/api/test_uat3_remediation.py` (28 new regression tests).

- **S2-A — exempt-prefix exact-match.** `BearerAuthMiddleware` now uses
  exact-or-subpath matching keyed on a per-path `allow_subpaths` flag
  (`AUTH_EXEMPT_PATHS` in `dependencies.py`) instead of unanchored
  `startswith`. Closes the latent foot-gun where a future route like
  `/api/v1/healthcheck` would silently bypass auth.
- **S2-B — `git_sha` recon defense.** `/api/v1/health` truncates the
  `git_sha` field to 8 chars before returning it. Operators with CI
  pipelines that set `GIT_SHA` to the full 40-char commit hash no
  longer leak it pre-auth.
- **S2-C + S3-h — schema/UI loopback restriction.** `/api/v1/openapi.json`,
  `/api/v1/docs` (+ `/oauth2-redirect`), and `/api/v1/redoc` are now
  gated behind the OQ2 loopback check. Loopback access works (developers
  can browse Swagger), LAN access returns 403. IPv6 forms (`::1`,
  `::ffff:127.0.0.1`) are honored alongside IPv4 `127.0.0.1`.
- **S2-D — non-loopback bind warning.** Lifespan emits
  `api.boot.non_loopback_bind_warning` at WARNING when `api_host !=
  "127.0.0.1"`, with explicit hint about reverse-proxy OQ2 bypass risk.
  Phase 3 backlog item: optional `OQ2_TRUSTED_PROXIES` allowlist.
- **S2-F — CORS outermost.** Middleware order revised: CORS now wraps
  CorrelationId/BodySizeCap/BearerAuth so 401/413 short-circuit
  responses include `Access-Control-Allow-Origin` headers. Operators
  see real status codes in the browser instead of the misleading
  "CORS error" mask. Trade: CORS-rejected preflights lack a
  correlation_id (those rejections are rare and client-misconfigured).
- **S2-G — no duplicate `http.response.start`.** `BodySizeCapMiddleware`
  tracks a `response_started` flag in the wrapped send; if the cap
  trips after the downstream handler has begun streaming a response,
  the middleware logs and lets the connection close naturally instead
  of emitting a protocol-violating second start frame.
- **S2-I — module-level `app`.** `orchestrator.api.main` exposes a
  lazy `app` attribute via PEP 562 `__getattr__`. Standard
  `uvicorn orchestrator.api.main:app` and Dockerfile `CMD ["uvicorn",
  "orchestrator.api.main:app", ...]` patterns now work without the
  `--factory` flag. Lazy construction means just importing the module
  (e.g. for `create_app` in tests) doesn't load settings.
- **S3-m — RFC 7235 case-insensitive Bearer scheme.** Middleware
  accepts `bearer`, `BEARER`, `BeArEr`, etc. — HTTP scheme is
  case-insensitive per RFC 7235 §2.1.

### Changed
- **Middleware ordering revised** (UAT-3 S2-F). New outermost-→innermost
  order: `CORS → CorrelationId → BodySizeCap → BearerAuth`. Spec §5.1
  language updated; ADR-0012 D5 superseded by ADR-0012 addendum.
- **`AUTH_EXEMPT_PREFIXES` → `AUTH_EXEMPT_PATHS`.** Now a tuple of
  `(path, allow_subpaths)` pairs. Backwards-compatibility shim
  `AUTH_EXEMPT_PREFIXES = tuple(p for p, _ in AUTH_EXEMPT_PATHS)` kept
  for any external import.

### Fixed
- **S2-J — migration runner wraps `sqlite3.OperationalError`** as
  `MigrationError` so the lifespan's catch-and-`SystemExit(1)` contract
  holds for the most common operator failures (bad path, permission
  denied, read-only filesystem). Without this, raw sqlite3 errors
  produced a 50-line traceback instead of the documented structured
  `api.boot.migrations_failed` event.
- **S3-a — lifespan partial-init cleanup.** Post-init steps run inside
  `try/finally`; if any step after `init_pool()` raises, `close_pool()`
  still executes so writer/reader connections aren't leaked at process
  death.
- **S3-k — ASGI-headers redaction.** `_redact_sensitive_values` now
  detects the list-of-(bytes,bytes)-tuples shape used by `scope["headers"]`
  and applies the sensitive-key regex per pair. Eliminates the latent
  bypass if any future code logs `scope=scope`.

- **Async DB pool** (`src/orchestrator/db/pool.py`, BL4 / Feature 4) —
  hybrid 1-writer-N-reader topology on top of `aiosqlite`. Defense-in-depth
  write serialization (`asyncio.Lock` + `BEGIN IMMEDIATE` + `busy_timeout`).
  Comprehensive API: `read_one`/`read_all`/`read_one_as`/`read_all_as`/
  `read_stream`/`execute_write`/`execute_many_write` single-statement
  helpers, `read_transaction`/`write_transaction` multi-statement contexts,
  `acquire_reader`/`acquire_writer` raw-connection escape hatches. Module-
  level singleton (`init_pool`/`get_pool`/`reload_pool`/`close_pool`).
  See [ADR-0011](docs/ADR%20documentation/0011-db-pool-architecture.md).
- **`migrate.verify_schema_current()`** — async helper that asserts the
  applied migration set matches the packaged manifest. Called by
  `Pool.create()` unless `skip_schema_verify=True` (which logs
  `pool.schema_verification_skipped` at WARNING).
- **`pool.schema_status()`** — read-only introspection surface for
  `/api/v1/health` consumers; returns `{applied, available, pending,
  unknown, current}`.
- **`pool.health_check()`** — concurrent per-connection probe with 1 s
  per-probe timeout. Reports writer + reader health, replacement counts,
  uptime.
- **5 new typed Settings fields** (`pool_readers`, `pool_busy_timeout_ms`,
  `db_cache_size_kib`, `db_mmap_size_bytes`, `db_journal_size_limit_bytes`)
  driving pool sizing and SQLite PRAGMA tunables. See ADR-0010 addendum.
- **`config.pool_readers_over_provisioned` diagnostic warning** — fires
  when `pool_readers > chunk_concurrency` (readers will idle).

### Security
- **No raw SQL or parameter values reach log output** (TM-012). Every
  `pool.*` log emission uses `_template_only(sql)` (literals replaced
  with `?`) and `_shape(params)` (parameter type names only, never values).
  Hypothesis property tests in `tests/db/test_pool_property.py` exercise
  the scrubbers across arbitrary value shapes; capsys-based regression
  tests verify end-to-end log scrubbing through the structlog JSONRenderer.
- **Reader connections are read-only at the SQLite layer.** `PRAGMA
  query_only=ON` applied after open; writes through a reader handle fail
  with `OperationalError("readonly database")`. Defense-in-depth alongside
  the application-level reader/writer split.
- **PRAGMA verification at boot.** Each of 9 PRAGMAs (busy_timeout,
  foreign_keys, synchronous, temp_store, cache_size, mmap_size,
  journal_size_limit, plus reader-only query_only) is set then read back;
  mismatch raises `PoolInitError(role=...)` and aborts pool startup.
  Defends against silent SQLite ABI changes that could drop a PRAGMA.
- **Connection-replacement storm guard.** Per-role 60-second sliding
  window; >3 replacements trips the guard and refuses further auto-recovery
  (pool transitions to degraded; operator must `reload_pool()`).
  Prevents disk-failure storms from amplifying into infinite-reconnect
  CPU/IO loops.
- **Background-task error logging** (SEV-3 finding from Phase 2.4 audit,
  fixed inline). Replacement and safe-close tasks now register a done
  callback that logs `pool.background_task_failed` at ERROR with task
  name, error message, and error type. Without this, replacement
  failures would have been silently swallowed by asyncio defaults.
- Correlation-ID leak fix: `request_context()` now uses structlog's
  token-based reset, so nested context managers restore the outer block's
  CID rather than wiping all contextvars. Eliminates cross-request bleed
  via pooled workers that was the core risk behind issue [#9](https://github.com/kraulerson/lancache-orchestrator/issues/9).
- User kwargs that collide with framework-owned reserved keys
  (`correlation_id`, `level`, `timestamp`, `event`, `logger`, `logger_name`)
  are now rescued to `user_<key>` (with numbered-slot collision handling)
  rather than silently overriding. Protects audit-trail integrity against
  attacker-controlled input reaching `log.info(**user_dict)`. (Issue [#10](https://github.com/kraulerson/lancache-orchestrator/issues/10))
- Recursive secret-value redaction: any log-event key matching the
  sensitive-key regex (password, passwd, passphrase, token, jwt, secret,
  authorization, bearer, cookie, session, api_key, apikey, credential,
  private_key, privkey, signature, plus letter-bounded pwd/pin/otp/mfa/
  tfa/sid/creds/salt/nonce) has its value replaced with `<redacted>`
  before the JSONRenderer sees it. Walks nested dicts and lists.
  Cycle-safe — a self-referential structure is substituted with
  `<cyclic>` rather than blowing the stack. (Issue [#14](https://github.com/kraulerson/lancache-orchestrator/issues/14),
  re-audit N3+N4)
- Migrations runner now refuses to boot on network filesystems (NFS, CIFS,
  SMB, GlusterFS, Ceph, Lustre, BeeGFS, GPFS, OCFS2, GFS2, MooseFS, plus
  FUSE-backed `sshfs`/`cifs`/`smb`/`glusterfs`/`s3fs`/`gcsfuse`/`goofys`).
  Opt-in `ORCH_REQUIRE_LOCAL_FS=strict` upgrades unknown-fs to hard failure
  for deployments where silent WAL corruption is worse than refusing to
  start. (Issues [#12](https://github.com/kraulerson/lancache-orchestrator/issues/12), re-audit F1+F2)
- Pinned SHA-256 checksums for every packaged migration in a new
  `CHECKSUMS` manifest. Tamper of an unapplied migration is now detected
  before apply. Supply-chain defense: an attacker modifying a migration
  file must also modify the manifest in the same commit. (Issue [#5](https://github.com/kraulerson/lancache-orchestrator/issues/5))
- Post-apply schema-object sanity check derived from each migration's SQL
  now runs inside the transaction before COMMIT, so a failure triggers
  ROLLBACK. Prevents the boot-loop failure mode where `schema_migrations`
  claims migrations are applied but the expected tables are missing. (Issue [#6](https://github.com/kraulerson/lancache-orchestrator/issues/6), re-audit F6)

### Data Model
- `0001_initial.sql` relocated to the `orchestrator.db.migrations` Python
  subpackage. Runner now loads migrations via `importlib.resources.files()`
  rather than a `__file__`-relative filesystem path — mitigates the
  "attacker-writable app dir → arbitrary DDL on restart" class of risk.
  (Issue [#13](https://github.com/kraulerson/lancache-orchestrator/issues/13))
- Header comment in `0001_initial.sql` corrected — previous version
  falsely claimed atomicity that the implementation didn't deliver.

### Added
- `MigrationError` typed exception for all migrations-framework failures.
- `tests/db/test_migrate.py` (42 tests) covering every UAT-1 finding and
  every re-audit hardening item.
- `docs/security-audits/id1-sqlite-migrations-security-audit.md` records
  the full pre- and post-fix audit trail.
- ADR-0008 documents the atomicity / checksum / packaging decisions.
- `orchestrator.core.logging.request_context()` context manager for
  scoped correlation-ID binding. Supersedes the raw `bind_correlation_id()`
  + `clear_request_context()` pair, which remain as low-level primitives.
- Public `RESERVED_KEYS` constant exported from `orchestrator.core.logging`.
- `tests/core/test_logging.py` (55 tests) covering every UAT-1 + re-audit
  logging finding.
- `docs/security-audits/id3-structured-logging-security-audit.md` records
  the logging audit trail.
- ADR-0009 documents the scoped-context / reserved-key / redaction /
  log-level-validation decisions.
- `src/orchestrator/core/settings.py` (ID4) — typed application configuration
  via pydantic-settings `BaseSettings`. 16 fields covering API (`api_host`,
  `api_port`, `cors_origins`, `log_level`, `orchestrator_token`), database
  (`database_path`, `require_local_fs`), platform sessions
  (`steam_session_path`, `epic_session_path`), Lancache cache topology
  (`lancache_nginx_cache_path`, `cache_slice_size_bytes`, `cache_levels`,
  `chunk_concurrency`), and miscellaneous (`manifest_size_cap_bytes`,
  `epic_refresh_buffer_sec`, `steam_upstream_silent_days`). Defaults
  sourced from Bible §7.2/§7.3/§9, Spike F, and the Lancache deployment
  params memory.
- `orchestrator.core.settings.get_settings()` — `@lru_cache` singleton
  accessor. `reload_settings()` provided as a test / SIGHUP escape hatch.
- Four diagnostic `@model_validator(mode="after")` warnings:
  `config.secret_shadowed_by_env` (env and `/run/secrets` both set),
  `config.api_bound_non_loopback` (`api_host` isn't loopback),
  `config.cors_wildcard` (`"*"` in `cors_origins`),
  `config.chunk_concurrency_unvalidated` (`chunk_concurrency > 32`, the
  Spike F gate ceiling).
- `tests/core/conftest.py` — shared autouse `_isolated_env` fixture that
  scrubs `ORCH_*` env vars, chdirs to `tmp_path` (blocks host `.env`
  discovery), resets structlog defaults + contextvars (matching the ID3
  test pattern), and clears the `get_settings()` cache before and after
  every test in `tests/core/`.
- `tests/core/test_settings.py` (67 tests) — full coverage of required
  fields, the 15 optional defaults, field validators, source precedence,
  secret-loading paths, 5-shape × 3-serialization redaction parametrize,
  4 warnings + 1 negative case, singleton behavior, and 2 SEV-2
  regression tests (pickle-block, ValidationError scrubbing).
- `docs/security-audits/id4-settings-security-audit.md` records the
  audit trail.
- ADR-0010 documents the flat-layout / source-order / singleton /
  redaction-layer / validation-scope decisions.

### Changed
- `run_migrations()` rewritten: explicit `BEGIN IMMEDIATE` wraps the whole
  read+apply pass; PRAGMAs run outside any transaction; per-statement
  `conn.execute()` inside the transaction (instead of `executescript()`,
  which auto-commits and defeated atomicity). (Issue [#3](https://github.com/kraulerson/lancache-orchestrator/issues/3))
- Gap migrations are now rejected with a hard error naming the missing ID,
  instead of being silently skipped. (Issue [#4](https://github.com/kraulerson/lancache-orchestrator/issues/4))
- Concurrent runners serialize cleanly via `PRAGMA busy_timeout = 5000`
  combined with the single `BEGIN IMMEDIATE`; the losing runner no-ops
  after re-reading `applied_map`. (Issue [#8](https://github.com/kraulerson/lancache-orchestrator/issues/8))
- `configure_logging(log_level=...)` now validates input against
  `{DEBUG, INFO, WARNING, ERROR, CRITICAL}` (case-insensitive, stripped).
  Raises `ValueError` on anything else instead of silently falling back
  to INFO — operator typos in `LOG_LEVEL` surface at startup rather than
  at incident time. (Issue [#15](https://github.com/kraulerson/lancache-orchestrator/issues/15))

### Fixed
- Migration atomicity — see Security/Changed entries above. (Issue [#3](https://github.com/kraulerson/lancache-orchestrator/issues/3))
- Silent-skip of gap / out-of-order migrations. (Issue [#4](https://github.com/kraulerson/lancache-orchestrator/issues/4))
- Drift detection on unapplied migrations. (Issue [#5](https://github.com/kraulerson/lancache-orchestrator/issues/5))
- `schema_migrations` tamper bypass. (Issue [#6](https://github.com/kraulerson/lancache-orchestrator/issues/6))
- Concurrent-runner race. (Issue [#8](https://github.com/kraulerson/lancache-orchestrator/issues/8))
- WAL journal-mode unconditionally set without FS probe. (Issue [#12](https://github.com/kraulerson/lancache-orchestrator/issues/12))
- Correlation-ID context bleed across pooled workers. (Issue [#9](https://github.com/kraulerson/lancache-orchestrator/issues/9))
- Reserved-key clobber from user kwargs. (Issue [#10](https://github.com/kraulerson/lancache-orchestrator/issues/10))
- Missing PII/secret redaction in log values. (Issue [#14](https://github.com/kraulerson/lancache-orchestrator/issues/14))
- `log_level` silent fallback to INFO on typo. (Issue [#15](https://github.com/kraulerson/lancache-orchestrator/issues/15))
- Short-token redaction regex silently failed on `user_pwd` / `my_pin` /
  `otp_code` / `creds_list` etc. shapes because Python `\b` uses `\w`
  boundaries and `_` is `\w`. Replaced with letter-class boundaries.
  **Caught and fixed before ship** by the BL2 re-audit pass. (Re-audit N3)
- Settings module redaction primitives: `SecretStr` is supplemented by
  a `__reduce__` override that blocks pickling (pydantic's default
  pickler serialises `_secret_value` cleartext, which any future DX
  sugar like multiprocessing task args or Celery would write to an
  attacker-readable queue). `Settings.__init__` intercepts pydantic's
  `ValidationError` for token-field failures and re-raises as
  `ValueError` with a scrubbed message — pydantic core otherwise
  echoes the raw rejected token in `input_value`, which a rotation-
  failure startup would land in the systemd journal. **Caught and
  fixed before ship** by the BL3 re-audit pass. (Audit A1 + A2)

### Removed
- `migrations/0001_initial_down.sql` and all doc references to
  `orchestrator-cli db rollback`. Rollback is intentionally out of MVP
  scope; re-introducing it will require a dedicated ADR covering
  versioning and data-preservation policy. (Issue [#7](https://github.com/kraulerson/lancache-orchestrator/issues/7))
- Top-level `migrations/` directory (contents moved into the package).

### Infrastructure
- `pyproject.toml`: added `[tool.setuptools.package-data]` to ship
  `*.sql` + `CHECKSUMS` inside the `orchestrator.db.migrations` package.
  Per-file ruff `S101/S105/S106` ignore for `tests/core/test_logging.py`
  (redaction tests necessarily include fake credential literals as inputs).
- `Dockerfile`: removed the `COPY migrations/ /app/migrations/` step
  (migrations now ride along inside the installed wheel).
- `.semgrep/orchestrator-rules.yaml`: `no-sync-sqlite` rule now excludes
  `tests/db/test_migrate.py`. `no-credential-log` rule now excludes
  `tests/core/test_logging.py` — redaction tests verify the processor by
  logging literal credential-named kwargs and asserting the value becomes
  `<redacted>`.

### Documentation
- New ADR: [`ADR-0008 — Migration Runner Architecture`](docs/ADR%20documentation/0008-migration-runner-architecture.md).
- New ADR: [`ADR-0009 — Logging Framework Architecture`](docs/ADR%20documentation/0009-logging-framework-architecture.md).
- New audit artifacts:
  `docs/security-audits/id1-sqlite-migrations-security-audit.md`,
  `docs/security-audits/id3-structured-logging-security-audit.md`, and
  `docs/security-audits/id4-settings-security-audit.md`.
- FEATURES.md now documents Feature 1 (ID1 migrations), Feature 2
  (ID3 structured logging), and Feature 3 (ID4 settings module) with
  links, known limitations, and test-coverage summaries.
- New ADR: [`ADR-0010 — Settings Module Design`](docs/ADR%20documentation/0010-settings-module-design.md).
- Design spec at `docs/superpowers/specs/2026-04-23-id4-settings-module-design.md`
  and implementation plan at `docs/superpowers/plans/2026-04-23-id4-settings-module.md`
  record the 14-decision brainstorm and 11-task execution trail for BL3.
