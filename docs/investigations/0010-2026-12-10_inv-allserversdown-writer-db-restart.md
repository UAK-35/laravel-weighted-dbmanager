# Investigation — every pool answered `AllServersDown` for six minutes on 10 December 2026

| | |
|---|---|
| Cluster / service / container | `lpr-backend-cluster-01` / `lpr-backend-sites-svc-02` / `lpr-backend-cntnr-01` |
| Tasks | `533928aaefef4c0abb2f1583d35a073d` (booted 09:41:57), `fca2ac751242475692b6d93c361fce42` (09:41:54), `fdd69a8ac04c4b8a87c8ab36fc4b3013` (16:01:20) — all `RUNNING` |
| Region / profile | `us-east-1` / `lpr` |
| Log group / streams | `/ecs/lpr-backend-sites-tdef-01` / `ecs/lpr-backend-cntnr-01/<task id>` |
| Database instances | `lpr-database-4c` — writer, PostgreSQL 17.9, `db.t3.2xlarge`; `lpr-database-4c-r7` — read replica, `db.t4g.large` |
| Question | why `health/up failed: connection "pgsql_proxy" answered nothing for "select 1"` happened after 17:52 UTC |

All times are UTC, which is what the container logs, the RDS events and the pooler's state file
are written in.

## Answer

**The writer database restarted.** `lpr-database-4c` stopped at about 17:51:30 and answered again
at 17:58:39. While it was away, the pgcat pool that points at it had no server to connect to, and
pgcat answered every query routed to that pool with:

```
SQLSTATE[58000]: <<Unknown error>>: 7 FATAL: could not get connection from the pool - AllServersDown
```

The health check's `select 1` landed on that pool, so `/up` failed, the ALB health check failed, and
all three tasks logged the error the question quotes. **The pooler was not at fault and nothing was
misconfigured**: inside the failing health reading, pgcat's own admin console listed `writer_db_1`
and `reader_db_1`, and the pooler's file declared both hosts.

The impact was partial, not total. Queries routed to the reader pool kept working: each task logged
365 to 371 `200` responses in the same six minutes, beside 267 to 294 `AllServersDown` lines.

**The only database instance that restarted in that window is `lpr-database-4c`.** The read replica
`lpr-database-4c-r7` did not restart; its replication stopped at 17:53:11 and resumed at 17:59:11.

## The timeline, and what each line comes from

| time | what happened | where it is written |
|---|---|---|
| 17:51:27 | `checkpoint starting: time` — the last line the writer logs before the break | `lpr-database-4c`, `error/postgresql.log.2026-12-10-17` |
| 17:52:30 | first `AllServersDown` on `fca2ac75` — a user query on `login_accounts` | that task's log stream |
| 17:52:32 | first `health/up failed` on `533928aa` | that task's log stream |
| 17:52:34 | first `AllServersDown` on `fdd69a8a` — a user query on `view_manifest_new` | that task's log stream |
| 17:53:11 | `Replication has stopped.` on `lpr-database-4c-r7` | RDS event |
| 17:54:41 | `Recovery of the DB instance has started.` on `lpr-database-4c` | RDS event |
| 17:58:38 | replica cannot reach the primary: `connection to server at "10.1.1.129", port 5432 failed: Connection refused` | `lpr-database-4c-r7`, `error/postgresql.log.2026-12-10-17` |
| 17:58:39 | `starting PostgreSQL 17.9`, then `database system was interrupted; last known up at 2026-12-10 17:46:34 UTC` and `database system was not properly shut down; automatic recovery in progress` | `lpr-database-4c`, same log file |
| 17:58:40 | `database system is ready to accept connections` — and the last `health/up failed` on `533928aa` | writer log / task stream |
| 17:58:43 | `DB instance restarted` on `lpr-database-4c` | RDS event |
| 17:58:46 | `Recovery of the DB instance is complete.` | RDS event |
| 17:59:11 | `Replication for the Read Replica resumed` on `lpr-database-4c-r7` | RDS event |
| 17:59:14 | last `AllServersDown` on `fdd69a8a` — a request already in flight when the writer returned | that task's log stream |
| 18:00 → 18:30 | no `AllServersDown` on any task; `GET /up` answers `Application up` | task streams |

## What each task logged

| task | booted | `AllServersDown` lines since 17:45 | `health/up failed` | last error | errors after 18:00 |
|---|---|---|---|---|---|
| `533928aaefef4c0abb2f1583d35a073d` | 09:41:57 | 283 | 19 | 17:58:40 | 0 |
| `fca2ac751242475692b6d93c361fce42` | 09:41:54 | 267 | 9 | 17:58:38 | 0 |
| `fdd69a8ac04c4b8a87c8ab36fc4b3013` | 16:01:20 | 294 | 3 | 17:59:14 | 0 |

The counts are log lines, not requests: one failed request writes several lines. All three tasks
were the same generation of the service — none was replaced, and none stopped.

## The pooler was healthy throughout

The health reading that failed carries its own pooler evidence inside it:

```
"admin": {"status": "read", "pools": ["writer_db_1", "reader_db_1"],
          "evidence": "the admin console at tcp://127.0.0.1:5433 listed 2 pool(s)"},
"pools": [{"database": "writer_db_1", "status": "answered"}, {"database": "reader_db_1", "status": "answered"}]
```

So the earlier failure family — a pool missing from the file, `FATAL: No pool configured for
database` — did not happen here. `/etc/pgcat/pgcat.toml` on the live container declares both pools
with the right hosts, and the flip state file is clean: `last_mode: readers`, `last_flipped_at
17:00:04`, `flipped_via: window`, `last_refusal: null`, `beat_at` advancing past 18:16. `AllServersDown`
is pgcat's word for *the pool exists and no server in it can be reached* — the opposite of "no pool".

## The database that restarted

`lpr-database-4c`, `db.t3.2xlarge`, PostgreSQL 17.9, endpoint
`lpr-database-4c.c5gg0owow3pa.us-east-1.rds.amazonaws.com`. It is the writer for both purposes:

- the RDS proxy `lpr-database-3-proxy-3` (the host pgcat's `writer_db_1` points at) has exactly one
  target — `lpr-database-4c`, role `READ_WRITE`;
- `lpr-database-4c-r7` declares `lpr-database-4c` as its `ReadReplicaSourceDBInstanceIdentifier`.

So the writer pool reached the instance that was down, and the reader pool reached the replica that
was not.

## Why the instance restarted

Every cause that leaves a trace was checked, and none of them is present:

| what would explain it | what the account says |
|---|---|
| a reboot requested through the API or the console | `RebootDBInstance` — no event between 12:00 and 18:30 UTC (nor `ModifyDBInstance`, `FailoverDBCluster`, `StartDBInstance`) |
| a maintenance action | preferred window `mon:02:00-mon:03:00`; `PendingModifiedValues` is `{}` |
| a backup or snapshot | backup window `00:01-01:01` |
| memory or CPU exhaustion | `FreeableMemory` 14.5 GiB at 17:52; CPU 34–50% in that minute; `DatabaseConnections` a flat 127 |
| a clean shutdown | the writer's log has no shutdown lines; the restart itself says `database system was not properly shut down` |

Three further facts point the same way: the instance published no CloudWatch datapoints from 17:53
to 17:57 (it was not there to publish them), `FreeableMemory` jumped to 31.9 GiB on the first
datapoint after the restart (a fresh instance, not a resumed one), and the Postgres log ends
mid-checkpoint with no message.

**The restart was unplanned.** The instance stopped abruptly at about 17:51:30, RDS ran crash
recovery from the last checkpoint record, and the database was back at 17:58:40. RDS reports what it
did (`Recovery of the DB instance has started`) but not why the instance failed. That detail is
host-level and is available only in an AWS support case, with the instance id and these timestamps.

## Why the read replica is not the second restart

`lpr-database-4c-r7` has no `DB instance restarted` event and no startup sequence in its log around
17:52. Its two events — `Replication has stopped.` at 17:53:11 and `Replication for the Read Replica
resumed` at 17:59:11 — are the replica reporting the writer's absence, which is what a replica does
when its source goes down. Its own log at 17:58:38 names the same thing from the other side:
`could not connect to the primary server`.

That is also why the outage was partial: the replica kept serving, so the reader pool kept answering
while the writer pool could not.

## What this is not

It is not the failure the earlier records in this folder describe, and the package had nothing to
repair:

- no pool was pruned and no variant was swapped, so the new `variants_equal` reading and the
  `swrr.pgcat.refresh_command` repair do not apply;
- the flipper's own window flip at 17:00:04 succeeded, and its state file records no refusal;
- pgcat did not restart and did not lose a pool.

The pooler did exactly what a pooler does when its one server goes away: it kept the pool and told
each client that no server was up.

## What to do

1. **Nothing in pgcat or in this package.** The configuration was correct and recovered by itself.
2. **If `/up` must not fail when only the writer is down**, that is a health-check design question,
   not a pooler one: the check runs `select 1` on `pgsql_proxy` and the ALB acts on the answer.
   Either accept a reader answer for the liveness probe, or keep the current strictness and treat a
   writer outage as an outage.
3. **Ask AWS why** if it repeats: open a support case for `lpr-database-4c` with 17:51:27–17:58:46
   on 10 December 2026. Nothing in the account's own records names a cause.
4. **Make it visible earlier next time**: an RDS event subscription on `Recovery of the DB instance
   has started` would have produced a notification at 17:54:41, four minutes before the pooler
   recovered.
5. **Expect a short lag window after recovery**: replication resumed at 17:59:11, so reads between
   17:58:46 and 17:59:11 could be served by a replica that had not yet caught up.

## Read, not assumed

- `aws logs filter-log-events` over the three tasks' streams for `AllServersDown`, `health/up failed`
  and `response status: 200`, with the counts and the first and last timestamps above;
- `aws ecs describe-tasks` and `list-tasks` for the three tasks of the service;
- `aws rds describe-events` for the last 24 hours, and `describe-db-instances` for both PostgreSQL
  instances (endpoint, class, status, `PendingModifiedValues`, windows);
- `aws rds download-db-log-file-portion` on `lpr-database-4c` and `lpr-database-4c-r7` for the 17 and
  18 hour files;
- `aws rds describe-db-proxy-targets` on `lpr-database-3-proxy-3`;
- `aws cloudtrail lookup-events` for `RebootDBInstance`, `ModifyDBInstance`, `FailoverDBCluster` and
  `StartDBInstance`;
- `aws cloudwatch get-metric-statistics` on `AWS/RDS` for `FreeableMemory`, `CPUUtilization` and
  `DatabaseConnections` on `lpr-database-4c`;
- on the live container: `/etc/pgcat/pgcat.toml`, `/var/swrr/pgcat-flip-state.json`, the tail of
  `/app/logs/pgcat.log`, and `GET /up` (which answers `Application up`).

## Deliberately not investigated

- **Why the host failed.** RDS exposes the recovery, not the cause; only a support case can answer it.
- **The exact share of failed requests.** The counts above are log lines, and one failed request
  writes several; per-request accounting would need the access log rather than the application log.
- **Whether the RDS proxy returned its own error to clients.** The application saw pgcat's
  `AllServersDown`; what the proxy answered to pgcat's own connect attempts was not captured.
