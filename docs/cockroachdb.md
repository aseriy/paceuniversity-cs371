# CockroachDB — 3-Node Cluster Across Two Ryzen Servers

**Project:** Pace University CS371
**Contributors:** Bayron Arevalo Loja (Ryzen-0) and Justin O'Brien (Ryzen-1)
**Last verified:** November 23, 2026
**Status:** Operational; replication and SQL read/write verified

## Overview

We deployed a **3-node CockroachDB v25.4.4 cluster** across two physical Ryzen servers connected through the Nebula VPN. Docker Swarm manages container placement and networking; HAProxy exposes the SQL endpoint.

These are three different counts:

- **Physical servers:** 2 — Ryzen-0 and Ryzen-1.
- **Docker Swarm hosts:** 2 — one manager and one worker.
- **Active CockroachDB nodes:** 3 — database IDs **1, 2, and 4**.

CockroachDB node ID 3 was decommissioned during migration. Database node IDs do not have to be consecutive.

## Architecture

| Physical server | Hostname | Nebula IP | Swarm role | Active CockroachDB IDs |
|---|---|---|---|---|
| Ryzen-0 (Bayron) | `cs371-bc9b0c` | `10.80.0.10` | Manager | 1, 2 |
| Ryzen-1 (Justin) | `cs371-bc9a92` | `10.80.0.11` | Worker | 4 |

### CockroachDB services

| Swarm service | CockroachDB ID | Physical server | Verified replicas |
|---|---|---|---|
| `ryzen_roach-ryzen-0` | 1 | Ryzen-0 | 1/1 |
| `ryzen_roach-ryzen-1` | 2 | Ryzen-0 | 1/1 |
| `ryzen_roach-twix` | 4 | Ryzen-1 | 1/1 |

The separate `crdbswarm_*` services shown by `docker service ls` belong to a different deployment and are **not** counted as part of this three-node cluster.

## Prerequisites

- Two Linux Ryzen servers with Docker Engine and Docker Swarm.
- Nebula VPN connectivity between `10.80.0.10` and `10.80.0.11`.
- CockroachDB v25.4.4 image available on both hosts.
- Cluster-CA-signed TLS node certificates and administrative root client certificates.
- Persistent storage on each host.

**Security:** Never commit `node.key`, `client.root.key`, or any other private key to GitHub.

## Docker Swarm infrastructure (separate from database membership)

Docker Swarm is the **orchestration layer**, not the CockroachDB database itself. Ryzen-0 is the manager; Ryzen-1 is a worker. The `ryzen` stack uses the `ryzen_default` overlay network and Docker service discovery, including names such as `tasks.roach-ryzen-0` and `tasks.roach-twix`.

The `ryzen_haproxy` service was verified as `1/1` and publishes:

- **SQL:** Ryzen-0 port `16258`, mapped to HAProxy target port `26257`.
- **Admin endpoint:** Ryzen-0 port `18081`, mapped to target port `8080`.

CockroachDB containers use SQL port `26257` and inter-node RPC port `26258`. TLS certificates are supplied through Docker Swarm secrets, and stores use persistent host bind mounts. Ryzen-1's store is `/var/lib/ryzen-crdb/twix`.

The `ryzen_default` overlay network is **not manually attachable**. A standalone `docker run --network ryzen_default` fails; administrative troubleshooting can instead use a temporary container sharing an existing CockroachDB container's network namespace.

## Migration: rolling replacement of database Node 3

The original Swarm-managed `ryzen_*` cluster ran three CockroachDB nodes (IDs 1, 2, and 3) **all on Ryzen-0**. We moved to a cross-server deployment without rebuilding the database:

1. Prepared Ryzen-1's persistent store, compatible CockroachDB image, cluster-signed TLS certificate, and Swarm connectivity.
2. Created the `ryzen_roach-twix` service pinned to Ryzen-1. CockroachDB assigned **database node ID 4**.
3. Verified all four database nodes were live and Node 4 had received replicas; no ranges were reported unavailable or under-replicated.
4. Checked readiness to decommission Node 3 using `cockroach node decommission 3 --dry-run --checks=enabled`. Result: **ready**, **0 blocking ranges**, initially **41 replicas**.
5. Ran the controlled decommission with authenticated root client credentials:

   ```bash
   cockroach node decommission 3 --checks=enabled --wait=all
   ```

   The command moved Node 3's replicas away and reported:

   ```text
   node is draining... remaining: 0 (complete)
   node n3 drained successfully
   No more data reported on target nodes.
   ```

6. Verified Node 3 had `membership=decommissioned` and `gossiped_replicas=0`, while the other three nodes remained healthy.
7. Removed only the old Swarm service:

   ```bash
   sudo docker service rm ryzen_roach-ryzen-2
   ```

The old Node 3 bind-mounted store at `/var/lib/ryzen-crdb/node2` was **not deleted**. This procedure was a **rolling node replacement**, not a transfer of Node 3's on-disk identity to Ryzen-1.

## Verification — November 23, 2026

### Cluster membership and replica health

After decommissioning, `cockroach node status --ranges --decommission` showed:

| Database ID | Physical server | Live | Membership | Ranges | Unavailable | Under-replicated |
|---|---|---|---|---:|---:|---:|
| 1 | Ryzen-0 | Yes | active | 56 | 0 | 0 |
| 2 | Ryzen-0 | Yes | active | 56 | 0 | 0 |
| 3 | Ryzen-0 | No | decommissioned | — (0 replicas) | — | — |
| 4 | Ryzen-1 | Yes | active | 56 | 0 | 0 |

Each active node reported **56 ranges** with **zero unavailable and zero under-replicated ranges** at verification time.

### SQL connectivity through HAProxy

The SQL client connected to `localhost:16258` on Ryzen-0 and executed:

```sql
SELECT now(), count(*) AS active_nodes
FROM crdb_internal.gossip_nodes
WHERE is_live = true;
```

**Result:** `active_nodes = 3` at approximately **21:49 UTC**.

### SQL read/write verification

A dedicated test database was used without changing existing application tables:

```sql
CREATE DATABASE IF NOT EXISTS cs371_test;
CREATE TABLE IF NOT EXISTS cs371_test.replication_check (
  id INT PRIMARY KEY,
  message STRING,
  created_at TIMESTAMPTZ DEFAULT now()
);
UPSERT INTO cs371_test.replication_check (id, message)
VALUES (1, 'CockroachDB Ryzen-0 and Twix test successful');
SELECT * FROM cs371_test.replication_check;
```

The commands returned `CREATE DATABASE`, `CREATE TABLE`, and `INSERT 0 1`. The final `SELECT` returned the inserted row, timestamped **2026-11-23 21:50:15 UTC**. The test database remains in place.

These results verify SQL connectivity, basic reads/writes, and healthy reported replica distribution. They are **not** a physical-server failover test.

## Troubleshooting and operational notes

- **Root client certificate required:** Administrative commands need `ca.crt`, `client.root.crt`, and `client.root.key`. A node certificate alone produced `problem with client cert for user root: not found`.
- **SQL versus RPC ports:** For the successful final administrative status check, the CLI connected directly to `tasks.roach-ryzen-0:26257` from Node 0's network namespace. Some earlier attempts through other ports failed TLS negotiation.
- **Overlay attachment:** The `ryzen_default` network rejected manually attached standalone containers because it is non-attachable.
- **Initialization service:** `ryzen_roachinit` appeared as `0/1` after cluster initialization; it is not an additional running database node.

## Earlier standalone-container experiment (historical)

An earlier **separate** experiment used standalone Docker containers on Ryzen-0 and Ryzen-1. SQL connectivity worked, but replication was incomplete: a check reported **55 ranges on Ryzen-0 and none on Ryzen-1**. That result applies only to the earlier experiment, **not** to the later verified `ryzen_*` three-node Swarm-managed deployment.

## Limitations and next steps

Although replicas are distributed across both physical servers, **two of the three active CockroachDB nodes run on Ryzen-0**. Losing Ryzen-0 can remove the majority required for quorum, so this configuration **does not guarantee database availability after a Ryzen-0 host failure**.

A production-oriented design should evaluate a third independent physical failure domain, appropriate locality/replication placement, and controlled host-failure testing. No such failover test was performed during this verification.

## Conclusion

As of November 23, 2026, the `ryzen_*` deployment has a **3-node CockroachDB cluster across two physical Ryzen servers**, with healthy reported replication and successful SQL read/write tests through HAProxy. Docker Swarm is the orchestration layer; its host count is distinct from CockroachDB's database node count.
