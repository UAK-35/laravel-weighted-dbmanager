# Issue — `swrr.pgcat.config_path.unusable` is a verdict on the auditor, not on the file

| | |
|---|---|
| Cluster / service / container | `lpr-backend-cluster-01` / `lpr-backend-sites-svc-02` / `lpr-backend-cntnr-01` |
| Task that logged the fault | `04db0ee87ac041dc847749bf2b68b1e0` — booted 10:02:41 UTC, `STOPPED` 17:11:09 UTC, exit `137` |
| Task that showed both verdicts | `bd5737aadf8f4dc5af6526492d2d9cd2` — booted 16:01:25 UTC, `RUNNING` |
| Region / profile | `us-east-1` / `lpr` |
| Log group / stream | `/ecs/lpr-backend-sites-tdef-01` / `ecs/lpr-backend-cntnr-01/<task-id>` |
| Code folder | `/app/site0/html` (main API site) |
| Measured | 2026-11-13, 10:02–18:16 UTC, CloudWatch Logs and ECS Exec |
| Related | `docs/investigations/0005-2026-10-27_inv-boot-stamp-vs-container-boot-stamp.md` — the same defect on `swrr.pgcat.boot_file`; `docs/investigations/0009-2026-11-13_inv-reader-window-not-flipped-on-time.md` — the fault this was found beside |

## The symptom

Two sentences about one file, from the same package and the same task definition, minutes apart:

```
prod.WARNING: [WeightedDB] flip target [/etc/pgcat/pgcat.toml] is not writable, so a flip may not
get its copy into place (mode 0644, owner root:root).
{"severity":"warning","finding":"swrr.pgcat.config_path.unusable","setting":"swrr.pgcat.config_path",
 "path":"/etc/pgcat/pgcat.toml","state":"unwritable"}
```

```
prod.WARNING: [WeightedDB] The pgcat flip target is usable again — it is there, and the directory it
sits in accepts the copy a flip writes beside it — or pgcat flipping is off.
{"severity":"warning","finding":"swrr.pgcat.config_path.unusable","resolved":true,
 "setting":"swrr.pgcat.config_path","path":"/etc/pgcat/pgcat.toml","state":"unwritable"}
```

The second is not a repair. On `bd5737aa` the file was `root root 3893`, mode `0644`, mtime `17:13`
UTC — measured with `ls -l` in the same session that printed the "usable again" line — before, during
and after the resolution. What changed between the two verdicts was **which process asked**.

## Evidence

**The fault firing, on the task that has since stopped.** Twenty lines, 16:55:20 → 17:08:42 UTC, at
cadences from seconds to two minutes, every one quoting `mode 0644, owner root:root`, the last of
them two and a half minutes before the task was killed for failing `/up`. Between 10:04:28 — the end of a clean boot, when the
entrypoint had just reported `pgcat variants: active 660 www-data:www-data` — and 16:55:20 the same
finding did not appear at all. The file existed throughout. Its owner changed somewhere in that gap,
and the only thing that writes it with root is a flip run from an ECS Exec session, which lands as
`uid=0(root)`.

**The fault resolving, on the task that is still running, with the file unchanged.** At 18:07:48 and
again at 18:09:45 the root-run `php artisan db:pgcat-flip --status --env=prod` printed the resolution
sentence, `resolved: true`, `first_reported_at` re-stamped each time — while `ls -l /etc/pgcat` in the
same session showed:

```
-rw-r--r--. 1 root root     3893 Nov 13 17:13 pgcat.toml
drwxr-x---. 2 root www-data 4096 Nov 13 16:01 sources
-rw-r-----. 1 root www-data 3385 Nov 13 16:01 pgcat-no-readers.toml
-rw-r-----. 1 root www-data 3893 Nov 13 16:01 pgcat-readers.toml
```

The same container had logged the *raised* sentence against that same ownership at 16:58:31, 17:00:33,
17:01:31, 17:02:06 and 17:08:15. One file, one mode, one owner, two contradictory verdicts.

**The three principals involved, each measured:**

| who | how it was read | can it write `/etc/pgcat/pgcat.toml` (`0644 root:root`)? |
|---|---|---|
| php-fpm (the request path, `/health/db`, the queue workers) | `www-data` — the entrypoint's own `active 660 www-data:www-data` line, and the fpm pool config | **no** |
| the per-minute `db:pgcat-flip` | root's crontab: `* * * * * run-parts --report /etc/cron.minutely`, and `/etc/cron.minutely/lpr-schedules` holds `schedule:run` | **yes** |
| an operator's ECS Exec session | `id` → `uid=0(root) gid=0(root)` | **yes** |

So the warning is wrong in both directions. The component that actually flips this pooler is root and
would have written the file without difficulty; the components that raise the warning are the ones
that never write it. And a flip that *did* run from the request path would fail for real, because the
ownership is root.

## Root cause

`PgcatConfigFlipper::fileProblems()` judges the target with `is_writable()`, as whoever is executing:

```php
} elseif (!is_writable($target)) {
    $problems[] = $this->fileProblem(
        'config_path',
        self::FILE_UNWRITABLE,
        $target,
        "flip target [{$target}] is not writable, so a flip may not get its copy into place.",
    );
}
```

and the shared helper beside it asks the same question the same way —
`file_exists($path) ? is_writable($path) : self::directoryWritable(dirname($path))`
(`PgcatConfigFlipper::writable()`, and `Support\WritableFile` behind it). `is_writable()` is answered
by the kernel for the *calling* process's uid and groups, so the same file is writable, unwritable or
writable again depending on whether a cron-root run, an exec-root run or an fpm-www-data request
performed the audit. The setting is a fact about the file; the verdict is a fact about the auditor,
and the record keeps the verdict.

The two sentences come from different places and neither knows about the other:

- the raised one is the fault list's, above;
- the resolved one is `WeightedDatabaseServiceProvider::fileResolution('config_path')`, which closes a
  finding out when *this* boot sees the file usable — *"or pgcat flipping is off"*. A resolution
  written by a root audit therefore contradicts a fault raised by the fpm audit of the same file, and
  the audit record's throttle re-stamps `first_reported_at` on each new raising, so the pair repeats
  for as long as both principals keep auditing.

This is the defect `0005` recorded for the boot stamp — *"the package asks 'could this process write
it?' and reports the answer as 'can the container record its boot?'"* — on `config_path` instead. The
boot stamp's version was a false alarm about a file the package never writes. This one is a false
alarm about a file the package *does* write, from a process that is not the one that writes it, which
is worse: it names the flip as broken while the flip is the thing that works.

## Why it matters

- **It hides the real fault.** In the session that found it, the reader-window boundary at 17:00 did
  not land because `SWRR_PGCAT_WINDOW_FLIP_ENABLED` is `false` (0009). The log was full of "the flip
  may not get its copy into place", which points at permissions and is wrong; the switch that was
  actually off had no sentence at all. Whoever reads this warning next will chown a file that did not
  need it.
- **It cannot be trusted in the other direction either.** A flip run from the request path, or after a
  deploy that re-chowns the file to root, genuinely cannot write it — and the same sentence is used
  for that, so a real refusal is indistinguishable from the noise.
- **It cycles.** Raised and resolved by turns on an unchanged file, each with its own log line, at a
  cadence that grows with the number of processes that audit. On a container with fpm workers, a cron
  entry and an operator's exec session that is three reporters and two sentences each round.
- **The record it writes is the wrong one.** `db:doctor`'s `write paths` row and `/health/db` read the
  same list, so a preflight run from either can report a permission fault that the writer does not
  have.

## The fix

Two halves: make the package judge the writer's question, and make the deployment have one writer.

1. **Judge what a flip needs, as the flip needs it, in `fileProblems()`.** For `config_path` the
   question is: the file exists, the variant is readable, and a temp file can be written *beside* the
   target and renamed over it. That is not an `is_writable()` fact about the auditor — it is the
   rehearsal `PgcatConfigFlipper::rehearse()` already performs for `--dry-run`: it proves the
   directory accepts the copy and removes the proof again. Reuse it, and report `mode` and `owner` as
   a note beside the verdict rather than as the reason for it.
2. **If a reading from the request path is kept, label it.** A finding raised by a process that cannot
   write the file should say so — `state: unwritable (as www-data; the flip runs as root)` — and it
   should not be the same finding key as the writer's verdict, or the two will keep closing each
   other out. `0005` asked for the same split on the boot stamp: the reading is the reader's question,
   a mode the writer does not share is a note.
3. **De-duplicate across principals.** Key the audit record's finding on `(setting, path, mode, owner,
   principal)` so a root audit cannot mark an fpm finding resolved and an fpm audit cannot raise a
   finding about a file root is about to write. A resolution should be written only by the principal
   that raised the fault, or by a change in the mode/owner itself.
4. **Or give the deployment one writer, and the argument goes away.** Either run the scheduled entry as
   `www-data` and keep `/etc/pgcat/pgcat.toml` at `0660 www-data:www-data`, or keep root as the writer
   and never audit the path from the request path. Today it is neither: cron runs as root, fpm asks as
   `www-data`, and the file is `0644 root:root` because an operator's flip ran as root. Any two of
   those three disagree.

The smallest change that stops the false alarm is 1. The change that stops it recurring is 3, because
a single deployment will always have more than one process that can see the file.

## What is not established

- **Which audit entry point raised the fpm-side line.** The sentences, keys and `state` values match
  the boot audit's finding shape, but the call site that runs it on the request path (the `/health/db`
  probe or the boot audit re-read) was not traced. Both would make the same judgement.
- **The moment `/etc/pgcat/pgcat.toml` became `root:root` on the stopped task.** It was `660
  www-data:www-data` at 10:04:17 (`BOOT FINISH`) and `0644 root:root` by 16:55:20; the task's own flip
  log for that stretch is gone with the container, so the write in between is inferred from `uid=0` on
  the exec path, not observed.
- **Whether the flapping is purely the two principals or also the throttle.** `first_reported_at` moves
  with each raising, which is consistent with a per-run throttle that does not carry the previous
  reporter; the audit record's exact keying was not read.
- **Whether any flip actually failed because of the ownership.** None was attempted in the window this
  was measured in — the per-minute entry had stood down and the boundary tasks are not armed (0009) —
  so the ownership's cost is reasoned from the principals, not measured as a failed swap.

## Verification

| Claim | Command | Expected |
|---|---|---|
| the fault firing on the stopped task | `aws logs filter-log-events … --filter-pattern '"swrr.pgcat"'` on `04db0ee8` | 20 lines, 16:55:20 → 17:08:42, `mode 0644, owner root:root` |
| the resolution with the file unchanged | ECS Exec: `php artisan db:pgcat-flip --status --env=prod` | "The pgcat flip target is usable again …", `resolved: true` |
| the file it was said about | ECS Exec: `ls -l /etc/pgcat /etc/pgcat/sources` | `pgcat.toml` `0644 root root`, mtime unchanged by the resolution |
| the exec principal | ECS Exec: `id` | `uid=0(root) gid=0(root)` |
| the writer principal | ECS Exec: `crontab -l`, `ls /etc/cron.minutely` | `run-parts --report /etc/cron.minutely` → `lpr-schedules` |
| the judgement in code | `src/Pgcat/PgcatConfigFlipper.php` — `fileProblems()`, `writable()` | `is_writable()` as the calling process |
| the closing sentence in code | `src/Providers/WeightedDatabaseServiceProvider.php` — `fileResolution()` | "usable again … or pgcat flipping is off" |

The live readings are true of `bd5737aadf8f4dc5af6526492d2d9cd2` at 18:07–18:16 UTC on 2026-11-13;
the firing readings are true of `04db0ee87ac041dc847749bf2b68b1e0` at 16:55–17:08 UTC the same day,
which is now stopped. A later task has its own log stream and its own `/var/swrr`.

## Deliberately not investigated

- **The second API site** (`/app/site2/phpdb`), nginx, php-fpm tuning and the EFS mounts.
- **Why the operator's flip ran as root.** An ECS Exec session is root unless configured otherwise;
  whether the deployment should change that is a deployment decision, and it is the alternative fix
  in 4, not a fact about this package.
- **The `state_file`/`lock_file` findings at boot** (`/var/swrr`, `directory_unwritable`, resolved
  10:03:23). They are the same class of reading, but they were resolved by a real change — the
  directory became writable — and folding them in would blur a measured repair with an invented one.
