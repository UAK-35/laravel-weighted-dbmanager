# ECS Task Failure Investigation Report

**Task ARN:** `arn:aws:ecs:us-east-1:863518412634:task/lpr-backend-cluster-01/9bb5d0f2a85e49dca144934f296a8b17`
**Task Definition:** `lpr-backend-sites-tdef-01:48`
**Cluster:** `lpr-backend-cluster-01`
**Service:** `lpr-backend-sites-svc-02`
**Stop Code:** `ServiceSchedulerInitiated`
**Stop Reason:** Task failed ELB health checks in target group `lpr-backend-sites-04`
**Date:** 2026-11-13

---

## Root Cause Analysis

### Root Cause: pgcat Reader Pool Not Loaded at Boot — `reader_db_1` DNS Resolution Failure

The task was stopped by the ECS service scheduler because it failed ELB health checks
on target group `lpr-backend-sites-04`. The chain of failure is fully traceable through
the logs:

---

### Failure Chain

#### 1. DNS Resolution Failure at Container Boot

At startup, the pgcat connection pooler attempted to resolve the RDS read replica hostname: lpr-database-4c-r7.c5gg0owow3pa.us-east-1.rds.amazonaws.com


DNS resolution failed (`getent exited 2 and printed nothing`). As a result, pgcat
**removed the `reader_db_1` pool** from its active configuration and only loaded
`writer_db_1`. The log explicitly states:

> *"1 of 2 pgcat pool(s) point at addresses that do not resolve from this task
> and were removed: reader_db_1"*

---

#### 2. pgcat Running Without the Reader Pool

The pooler started successfully but with only one pool (`writer_db_1`).
The `reader_db_1` pool was never registered.
The application's health check probed the pgcat admin console and confirmed:

| Pool         | Status    |
|--------------|-----------|
| `writer_db_1` | ✅ Present |
| `reader_db_1` | ❌ Missing |

---

#### 3. `/up` Health Check Returns HTTP 500

Laravel's `DiagnoseDatabaseHealth` listener ran a `select 1` against the `pgsql_proxy`
connection (which maps to `reader_db_1`). This failed with:
SQLSTATE[08006] [7] connection to server at "127.0.0.1", port 5433 failed: FATAL: No pool configured for database: "reader_db_1", user: "postgresAdmin"


The `/up` endpoint caught the `RuntimeException` and returned **HTTP 500** instead of 200.

**Log evidence:**
[2026-11-13 10:06:35] prod.ERROR: health/up failed: connection "pgsql_proxy" answered nothing for "select 1": SQLSTATE[08006] [7] connection to server at "127.0.0.1", port 5433 failed: FATAL: No pool configured for database: "reader_db_1", user: "postgresAdmin"


---

#### 4. ELB Health Check Fails → Task Stopped

The ALB health check polls `GET /up` on port 80.

**Target Group Configuration (`lpr-backend-sites-04`):**

| Setting                    | Value  |
|----------------------------|--------|
| Health Check Path          | `/up`  |
| Protocol                   | HTTP   |
| Healthy Threshold          | 7      |
| Unhealthy Threshold        | 3      |
| Health Check Interval      | 35s    |
| Health Check Timeout       | 20s    |
| Success Codes              | 200    |

The task was marked unhealthy after **3 consecutive 500 responses (~105 seconds)**,
and ECS (`ServiceSchedulerInitiated`) stopped it.

---

## Container Health Summary

| Container              | Last Status | Health Status | Health Check Command |
|------------------------|-------------|---------------|----------------------|
| `lpr-backend-cntnr-01` | RUNNING     | **UNHEALTHY** | `/app/pooler-healthcheck.sh --quiet && curl -fskS -m 5 -o /dev/null http://127.0.0.1/up` |

---

## Target Group Health at Time of Investigation

| Target IP       | Port | AZ          | State      | Reason                          |
|-----------------|------|-------------|------------|---------------------------------|
| 172.31.86.25    | 80   | us-east-1c  | Draining   | Deregistration in progress      |
| 172.31.92.102   | 80   | us-east-1c  | Healthy    | —                               |
| 172.31.29.199   | 80   | us-east-1d  | Healthy    | —                               |
| 172.31.26.86    | 80   | us-east-1d  | Draining   | Deregistration in progress      |
| 172.31.21.130   | 80   | us-east-1d  | Healthy    | —                               |
| 172.31.83.66    | 80   | us-east-1c  | Draining   | Deregistration in progress      |

> The failed task's IP (`172.31.86.25`) is currently in **draining** state,
> confirming it has been deregistered from the target group.

---

## Resolution Recommendations

### Immediate Fix

**1. Investigate why the RDS read replica DNS is not resolving at task startup.**

The hostname `lpr-database-4c-r7.c5gg0owow3pa.us-east-1.rds.amazonaws.com` failed
DNS resolution inside the task's network context. Check:

- Whether the RDS read replica instance is **stopped or deleted**.
- Whether the task's subnet/VPC has DNS resolution enabled (`enableDnsSupport = true`).
- Whether the task is in a subnet that can reach the RDS endpoint (same VPC, correct
  security group rules).

**2. Check the RDS read replica status directly.**

If `lpr-database-4c-r7` is in a stopped, failed, or deleted state, that is the
underlying root cause and must be restored before new tasks will succeed.

---

### Structural Fixes

**3. Make the `/up` health check more resilient.**

The current health check fails the entire task if the *reader* database is unavailable.
Consider:

- Separating writer and reader health checks so a reader outage doesn't kill the task.
- Making `DiagnoseDatabaseHealth` degrade gracefully (warn instead of throw) when the
  reader pool is missing, so `/up` still returns 200 and the task stays alive to serve
  write traffic.

**4. Add a pgcat pool reload mechanism.**

The log notes:
> *"Nothing re-applies that configuration past the boot window, so every read to it
> fails until the container is replaced."*

Consider adding a retry/reload mechanism in the container entrypoint that re-attempts
DNS resolution and reloads pgcat config after a short delay, rather than permanently
dropping the pool on a transient DNS failure at boot.

**5. Tune the ELB health check thresholds.**

The healthy threshold of **7** is very high — it means a task needs ~245 seconds
(7 × 35s) of consecutive healthy responses before being considered healthy.
If the DNS issue is transient, this makes recovery very slow.
Consider reducing the healthy threshold to **3–5**.

---

## Task Definition Reference

| Property             | Value                                                                 |
|----------------------|-----------------------------------------------------------------------|
| Family               | `lpr-backend-sites-tdef-01`                                           |
| Revision             | 48                                                                    |
| CPU                  | 2048 (2 vCPU)                                                         |
| Memory               | 4096 MB                                                               |
| Network Mode         | `awsvpc`                                                              |
| Launch Type          | FARGATE                                                               |
| Container Image      | `863518412634.dkr.ecr.us-east-1.amazonaws.com/lpr/backend-image:79684e444d7acdd35b707b55c7e73328697ee751` |
| EFS Volume           | `fs-0eb4102a2a1344b88` (access point `fsap-05619b00bde271c91`)        |
| Log Group            | `/ecs/lpr-backend-sites-tdef-01`                                      |
| Health Check         | `/app/pooler-healthcheck.sh --quiet && curl -fskS -m 5 -o /dev/null http://127.0.0.1/up` |
| Health Check Interval| 30s                                                                   |
| Health Check Timeout | 10s                                                                   |
| Health Check Retries | 6                                                                     |
| Start Period         | 300s                                                                  |

---

*Report generated by AWS assistant — 2026-11-13*


