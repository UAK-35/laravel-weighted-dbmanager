# Investigation — the reader window opens at 17:00 and the pooler stays on the writer

| | |
|---|---|
| Cluster / service / container | `lpr-backend-cluster-01` / `lpr-backend-sites-svc-02` / `lpr-backend-cntnr-01` |
| Task asked about | `04db0ee87ac041dc847749bf2b68b1e0` — `STOPPED` at 17:11:09 UTC, exit `137`, Fargate 1.4.0 |
| Task used as the live witness | `bd5737aadf8f4dc5af6526492d2d9cd2` — booted 16:01:25 UTC, same service and image |
| Task definition | `lpr-backend-sites-tdef-01:48` — one environment variable, `APP_ENV` |
| Region / profile | `us-east-1` / `lpr` |
| Log group / stream | `/ecs/lpr-backend-sites-tdef-01` / `ecs/lpr-backend-cntnr-01/04db0ee87ac041dc847749bf2b68b1e0` |
| Question | why the reader window was not flipped on time on this task |

All times below are UTC, which is what the container logs and `reader_windows` are written in.

## Answer

**Nothing in this deployment flips pgcat at a window boundary.** The only mechanism registered on the
schedule is the per-minute `db:pgcat-flip`, and that entry is bounded by the container's boot window:
from the boot stamp it gets `flip_window_seconds` (480) and then it does nothing at all until the
container is replaced. The tasks that would move the pooler at 14:20 and 17:00 —
`activate_readers:<HH:MM>` and `deactivate_readers:<HH:MM>`, `WindowFlipSchedule` — are **not
registered**, because this deployment's `/app/site0/html/config/db-manager.php` carries
`SWRR_PGCAT_WINDOW_FLIP_ENABLED = false`, and that switch — read as
`swrr.pgcat.schedule.windows.enabled` — is what registers them. The per-minute
entry is armed on purpose — `SWRR_PGCAT_SCHEDULE_ENABLED = true` — and it is doing exactly what it was
configured to do.

With the boundary tasks unregistered, a container's mode therefore changes on two occasions only:
when it boots, and when a person forces one. A container that boots inside a window hides this,
because its first eight minutes converge it to the right mode; one that boots outside a window keeps
whatever it converged to, and the next boundary passes unmarked:

| the container | booted | converged at boot | the 17:00 boundary | what the state file records |
|---|---|---|---|---|
| `bd5737aa` (live, outside both windows at boot) | 16:01:25 | `writer` at 16:03:04 (correct — 16:01 is between windows) | nothing | `last_flipped_at 17:13:17`, `flipped_via manual` |
| `04db0ee8` (the stopped task) | 10:02:41 (inside `10:00–14:20`) | not recoverable — its state file died with it | nothing logged; the task was killed at 17:11:09 | — |

The thirteen minutes are the fault measured: the window opened at 17:00, the pooler stayed on the
writer, and the mode did not move to `readers` until **17:13:17**, by hand. `flipped_via: manual` is
the package's own word for it — the reader-window tasks would have written `window`.

## The two clocks, and which one stopped

`config/db-manager.php` ships two reader windows — `10:00:00–14:20:00` and `17:00:00–20:30:00`, on
`reader_days: [1..5]`, `timezone: UTC` — and two separate mechanisms that may follow them:

| mechanism | what it does | what bounds it | armed here? |
|---|---|---|---|
| `db:pgcat-flip`, every minute (`FlipSchedule`) | converges the pooler to the resolver's mode | `swrr.pgcat.flip_window_seconds` — 480 s from the boot stamp, then `windowClosed` for the life of the container | **yes** |
| `activate_readers:` / `deactivate_readers:` (`WindowFlipSchedule`) | moves the pooler at each boundary, probing the target first | `lead_seconds` / `grace_seconds` around each boundary | **no** — `swrr.pgcat.schedule.windows.enabled` resolves to `false` |

With the first armed and the second off, a container gets its eight minutes and is then a bystander.
`FlipSchedule`'s own docblock says so: *"For the container's boot window and then it stops."* That is
deliberate — it is what makes a container that could not converge look broken rather than busy — but
it is only a working configuration if the boundary tasks are armed beside it, which the published
config's `windows` block documents as off by default and leaves to the installation.

## The two switches, and which one is the fault

The deployment's `config/db-manager.php` carries two values that between them decide this:

| switch → setting | value here | what it arms | verdict |
|---|---|---|---|
| `SWRR_PGCAT_SCHEDULE_ENABLED` → `swrr.pgcat.schedule.enabled` | `true` | the per-minute `db:pgcat-flip`: boot convergence, the beat, the pool repairs | correct, and it has to stay |
| `SWRR_PGCAT_WINDOW_FLIP_ENABLED` → `swrr.pgcat.schedule.windows.enabled` | `false` | `activate_readers:` / `deactivate_readers:` at each boundary | **the fault** |

`true` on the first is not a mistake and not a co-culprit. It is what converges a container's pooler
in its first eight minutes, and what leaves the `beat_at` this investigation read to prove the
schedule is alive. With it `false` there would be no convergence at all and no beat to read. It
cannot follow a boundary because `flip_window_seconds` bounds it — that bound is the design, not an
accident of this deployment.

`false` on the second is the whole of the answer to "why was the window not flipped on time": the
switch that registers one task per boundary is off, so there is no task to run late. The value is
not wrong on its face — the published config ships it off, and an installation that leaves it off
keeps a container's mode fixed after boot — but this deployment keeps two reader windows, so it
needs something to follow them, and the per-minute entry is structurally unable to.

## What the stopped task's stream actually says

The stream is the whole of the evidence for `04db0ee8`, and it is nearly empty of the package:

| time | line |
|---|---|
| 10:02:41 | `container boot stamped at 1794564161 into /tmp/container-booted-at (the pgcat flip window starts here)` — so the window ends 10:10:41 |
| 10:02:42 | `pgcat variants: active 660 www-data:www-data, sources protected in /etc/pgcat/sources`, then `rendered config templates: pgcat.toml, pgcat-readers.toml, pgcat-no-readers.toml, database.prod.ini` |
| 10:03:23 | two findings resolved — `swrr.pgcat.state_file.unusable` and `swrr.pgcat.lock_file.unusable`, `/var/swrr`, `directory_unwritable` — raised at 10:03:04 and closed nineteen seconds later, so the first scheduled runs could not write the state or take the lock |
| 10:03:47 | `chown`/`chmod`: `cannot access '/etc/pgcat/pgcat-readers.toml'` and `pgcat-no-readers.toml` — the entrypoint names paths the variants are not at (they are in `/etc/pgcat/sources`), cosmetic, not a blocker: the flipper's `readers_path` points at `sources` |
| 10:04:17 | `container BOOT FINISH stamped at 1794564257 into /tmp/container-booted-finished-at` — the first-time install (composer, `.env` decrypt, config cache) took the first 96 s of the window |
| 10:04:28 → 16:55:20 | **nothing from the package for six hours fifty minutes** |
| 16:55:20 → 17:08:42 | `swrr.pgcat.config_path.unusable … mode 0644, owner root:root` — twenty lines, then silence until the task died |
| 17:11:09 | `STOPPED`, exit `137`, `Task failed ELB health checks` in `lpr-backend-sites-04` |

There is **no** `[pgcat-flip]` line and **no** `[pgcat-window-flip]` line anywhere in the stream, and
no package line at 14:20 or at 17:00 — nothing in the task's whole stream is a flip.

That silence is the fingerprint, not the absence of evidence: a run that finds the window closed
prints nothing to the log stream and exits `0` — its output goes to
`storage/logs/scheduled_tasks/pgcat_flip.log`. A flip that *tried and failed* would have written
`[pgcat-flip] …` to stdout and been in this stream.

## What the container that is still running says

The pgcat switches are settings in the deployment's `config/db-manager.php`, which every task of the
service boots from the image, so this container answers the same question. `php artisan
db:pgcat-flip --status --env=prod` on `bd5737aa`:

```
| enabled             | yes
| resolver_mode       | readers
| last_applied_mode   | readers
| readers_path        | /etc/pgcat/sources/pgcat-readers.toml
| no_readers_path     | /etc/pgcat/sources/pgcat-no-readers.toml
| flip_window         | 480s from boot (2026-11-13T16:01:25Z)
| flip_window_state   | closed at 2026-11-13T16:09:25Z
| flip_converged      | yes at 2026-11-13T16:03:04+00:00 (mode writer)
| flip_runs           | 7 recorded (last no_change at 2026-11-13T16:09:05+00:00)
| reader_window       | open — reads should use the replica pool
| pooler_config       | readers config — the variant a reader window asks for
| reader_window_state | in step with the windows
```

`/var/swrr/pgcat-flip-state.json` on the same container:

```json
{ "beat_at": "2026-11-13T18:08:02+00:00",
  "last_mode": "readers", "previous_mode": "readers",
  "last_flipped_at": "2026-11-13T17:13:17+00:00", "flipped_via": "manual",
  "runs": 7, "last_run_at": "2026-11-13T16:09:05+00:00", "last_kind": "no_change",
  "converged_at": "2026-11-13T16:03:04+00:00", "converged_mode": "writer" }
```

Three facts in those two blocks decide the question:

1. `runs: 7` and `last_run_at: 16:09:05` — the entry's acting stopped when the boot window closed at
   16:09:25, and it has not acted since, while `beat_at` keeps advancing to 18:08. The schedule is
   alive; the flipper is not acting. That is the design working as written.
2. `last_flipped_at 17:13:17`, `flipped_via: manual`, `previous_mode: readers` — the readers mode was
   already in place when a hand re-applied it at 17:13, and no window task wrote `via window` at
   17:00. Only a person ever moved this pooler across the boundary.
3. `schedule:list` on that container lists **one** pgcat entry and nothing else:

   ```
   * * * * *  php artisan db:pgcat-flip
   ```

   A `grep -i readers` over the same output returns nothing. There is no `activate_readers:17:00` to
   run late, because there is none at all.

`storage/logs/scheduled_tasks/pgcat_flip.log` says the same thing once a minute, in the package's own
words:

```
[2026-11-13 18:08:02] prod.INFO: Command started: db:pgcat-flip with input: {}
window closed (mode=readers): the flip window closed: this container booted at
2026-11-13T16:01:25Z and had 480 seconds, so no further attempts are made until it is replaced
[2026-11-13 18:08:02] prod.INFO: Command db:pgcat-flip completed successfully
```

`mode=readers` on that line is the resolver saying *the window is open and reads belong on the
replicas*; the entry declines because its own eight minutes are over. It would say the same thing at
14:20 with `mode=writer` on a container that booted inside the first window.

## What a flip writes: confirmed

**A flip is a byte copy of one variant over the live file, not a render.**
`PgcatConfigFlipper::swap()` (`src/Pgcat/PgcatConfigFlipper.php`) takes its two paths from the config
and picks the source by the mode it is applying:

| mode being applied | source |
|---|---|
| `readers` | `swrr.pgcat.readers_path` → `/etc/pgcat/sources/pgcat-readers.toml` |
| `writer` | `swrr.pgcat.no_readers_path` → `/etc/pgcat/sources/pgcat-no-readers.toml` |

and writes it to `swrr.pgcat.config_path` → `/etc/pgcat/pgcat.toml`. The class docblock's "ATOMIC
FILE SWAP" is the whole of it: read the source into memory, write `{target}.tmp.{pid}`, `rename()`
that over the target — atomic on one filesystem, so pgcat never reads a half-written file — then
`supervisorctl signal HUP "pgcat:*"` (the default `reload_command`), or `restart` when `use_reload`
is off, or `start` when supervisord knows pgcat but it is not running, which is the repair path and is
deliberately not rolled back. Before the copy it reads the current target so a failed reload can be
undone, and it inspects supervisorctl *first*: a flip that cannot signal the pooler refuses before it
replaces anything.

The live container agrees, and that is how the copy was confirmed rather than assumed: `--status`
names both variants under `/etc/pgcat/sources/` (block above), the writability finding names the
target `/etc/pgcat/pgcat.toml`, and `ls -l /etc/pgcat /etc/pgcat/sources` showed `pgcat.toml` at
3893 bytes beside `sources/pgcat-readers.toml` at 3893 bytes, with the writer variant at 3385, while
the applied mode was `readers`. The live file *is* the variant, byte for byte.

One distinction worth keeping straight: those three `.toml` files are rendered **once, at boot**, by
the entrypoint (`rendered config templates: pgcat.toml, pgcat-readers.toml, pgcat-no-readers.toml,
database.prod.ini`), which writes the active file and the two variants under `sources/`. A flip
renders nothing and consults nothing twice — it copies whichever variant the resolver's current mode
names. That is also why the writability finding is about `config_path` and not about `sources/`: the
directory a flip needs is the target's, because the temp file is written beside the target and
renamed onto it.

## The root-owned target: a real warning, and a false one

Twenty times between 16:55:20 and 17:08:42, the stopped task logged:

```
flip target [/etc/pgcat/pgcat.toml] is not writable, so a flip may not get its copy into place
(mode 0644, owner root:root)
```

On the live container the file is still `root root 3893` at 17:13, with the two variants at
`/etc/pgcat/sources` as `root www-data 0640`. The ownership came from a flip run **as root**: an
`execute-command` session lands as `uid=0(root)`, so a manual `--force-mode` there copies the variant
into place as root, and the running application (`www-data`, through php-fpm) can no longer write it.

That is not why the boundary did not flip, and the log reads as if it were:

- the scheduled entry itself runs **as root** — root's crontab is
  `* * * * * run-parts --report /etc/cron.minutely`, and `/etc/cron.minutely/lpr-schedules` holds the
  `schedule:run`. Root can write a `0644 root:root` file, so a scheduled flip would have succeeded.
  Nothing tried, because there was nothing to try;
- the finding flaps between `unusable` and `usable again` on a file whose owner never changed: the
  raised lines at 16:58–17:08 and the resolution at 18:07:48 — `resolved: true`, again at 18:09:45 —
  both describe a `0644 root:root` file, because `is_writable()` is asked by whichever process audits
  and only a root one can answer yes. That is the wrong-principal defect
  `0005-2026-10-27_inv-boot-stamp-vs-container-boot-stamp.md` recorded for the boot stamp, now
  recorded on its own as `docs/issues/0008-2026-11-13_issue-config-path-unusable-wrong-principal.md`.

So the warning is worth fixing for a different reason than it appears to give: it makes a healthy
fpm-side audit look like a broken flip, and it would block any flip that a non-root process ran.

## The repair

1. **Set `SWRR_PGCAT_WINDOW_FLIP_ENABLED = true`** — in `/app/site0/html/config/db-manager.php`
   beside the value that is there now, or as an environment variable that reaches `env()`. Then
   `php artisan schedule:list` should show four entries — `activate_readers:10:00`,
   `deactivate_readers:14:20`, `activate_readers:17:00`, `deactivate_readers:20:30` — each logging to
   its own file under `storage/logs/scheduled_tasks/`. Two things the boundary flips will then depend
   on: the target each one points at has to answer before the mode is applied (a replica that does
   not resolve leaves the pool where it is and reports it rather than pointing reads at nothing), and
   each window has to be longer than `lead_seconds + grace_seconds` — 960 s — which both of these are
   by a wide margin.
2. **Keep the per-minute entry armed.** The two do not contend: the entry checks the boot window
   before it takes its lock, so once a container has converged it does nothing at a boundary, and
   `WindowFlipSchedule`'s own lead/grace keeps it from probing a window it is not in. The entry is
   what converges a container that boots *outside* a window, which is exactly the case a deploy
   creates.
3. **Put the target back under the application's user** after any root-run flip —
   `chown www-data:www-data /etc/pgcat/pgcat.toml` at `0660`, as the entrypoint's own
   `active 660 www-data:www-data` line intends — or run manual flips as `www-data`. Otherwise the
   next flip a non-root process attempts is the one that fails.
4. **Watch `reader_window_state`.** `in step with the windows` is the row that says the pooler and the
   resolver agree; for thirteen minutes on 17:00–17:13 it would have reported the pooler out of step
   with the windows, and nothing was reading it.

## Read, not assumed

- the stream itself, by paginating `get-log-events` and by `filter-log-events` over it for `pgcat`,
  `WeightedDB`, `flip`, `readers`, `window`, `schedule`, `reload`, `boot stamp`;
- `aws ecs describe-tasks` for `04db0ee8` — `STOPPED` at 17:11:09 UTC, exit `137`, `Task failed ELB
  health checks`; and `describe-services` for the task-set drains at 17:04 and 17:17;
- `describe-task-definition lpr-backend-sites-tdef-01:48` — one environment variable, `APP_ENV`,
  which is why the two pgcat switches are the deployment's config file rather than the task
  definition;
- the two switches as the deployment sets them: `SWRR_PGCAT_SCHEDULE_ENABLED = true` and
  `SWRR_PGCAT_WINDOW_FLIP_ENABLED = false` in `/app/site0/html/config/db-manager.php`;
- on `bd5737aa`: `db:pgcat-flip --status`, `cat /var/swrr/pgcat-flip-state.json`,
  `ls -l /etc/pgcat /etc/pgcat/sources`, `tail storage/logs/scheduled_tasks/pgcat_flip.log`,
  `php artisan schedule:list`, `grep -n WINDOW_FLIP config/db-manager.php`, `crontab -l`,
  `ls /etc/cron.minutely`, `id`;
- the package's own words for all of it: `config/db-manager.php` (`reader_windows`,
  `flip_window_seconds`, `schedule.windows`), `src/Pgcat/FlipSchedule.php`,
  `src/Pgcat/WindowFlipSchedule.php`, `src/Pgcat/FlipWindow.php`,
  `src/Pgcat/PgcatConfigFlipper.php`.

## Deliberately not investigated

- **Whether reads actually went to the replicas during 14:20–17:00.** That needs the pooler's own
  pool counters or `pg_stat_activity` on the endpoints, and the task that lived through those hours
  is gone. What the file said is proven; where the queries ran is not.
- **Why `/up` started failing and the tasks were replaced.** That is a second fault with a different
  clock: the target group checks Laravel's `/up`, not the package's `/health/db`, the
  service drained two CodeDeploy task sets at 17:04 and 17:17, and php-fpm was reloaded at 16:51,
  16:58 and 17:02. None of that is a boundary flip, and none of it is in this package's surface.
- **Whether `/var/swrr` is per-task or a shared volume.** The state file recorded `runs: 7` and one
  `converged_at` for one container's boot, which is what a per-task file looks like; a shared file
  would rewrite those on every replacement. It does not change the answer, and it is a separate
  question about the deployment.
