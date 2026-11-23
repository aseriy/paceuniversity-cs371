# CockroachDB — Ryzen Docker Swarm Deployment

**Project:** Pace University CS371
**Contributor:** Bayron Arevalo Loja
**Last verified:** November 23, 2026
**Status:** Working single-host, three-node CockroachDB cluster

## Overview

This deployment runs CockroachDB v25.4.4 using Docker Swarm and HAProxy, following the general structure of the CockroachDB Omnibus project.

The deployment currently consists of three CockroachDB instances, all running on the same physical server, Ryzen-0 (`cs371-bc9b0c`).

The other Ryzen servers were unavailable or unreachable over the weekend. We plan to test a multi-server deployment once those machines become accessible.

## Architecture

- **Host:** Ryzen-0 (`cs371-bc9b0c`)
- **Docker Swarm stack:** `ryzen`
- **CockroachDB instances:** `roach-ryzen-0`, `roach-ryzen-1`, `roach-ryzen-2`
- **HAProxy:** TCP load balancing across the three instances
- **SQL endpoint:** Port `16258`
- **DB Console:** HTTPS on port `18081`
- **Nebula VPN address:** `10.80.0.10`
- **Persistent storage:** `/var/lib/ryzen-crdb/node0`, `node1`, and `node2`
- **Security:** TLS certificates supplied through Docker secrets

## Deployment Files

| File | Purpose |
|---|---|
| `ryzen.yml` | Docker Swarm service configuration |
| `Dockerfile.ryzen` | CockroachDB container image |
| `entrypoint-ryzen.sh` | Builds the join list and starts CockroachDB |
| `Dockerfile.haproxy.ryzen` | HAProxy container image |
| `haproxy-run.bash` | Generates HAProxy configuration and starts the load balancer |

The configuration references external Docker secrets. Certificates and private keys are intentionally excluded from this repository.

## Verification Results

The following tests succeeded on November 23, 2026:

- All three CockroachDB nodes were live and available.
- SQL connections through HAProxy succeeded.
- Database `ryzen_test` was created.
- Table `ryzen_test.replication_test` was created.
- A test row was inserted and retrieved successfully.
- Range `79` had replicas on nodes `{1,2,3}`.
- Node `3` was identified as the range leaseholder.
- The DB Console displayed three live nodes, 55 ranges, zero under-replicated ranges, and zero unavailable ranges.

## Current Limitations

Although CockroachDB has three replicas, all instances run on Ryzen-0. The deployment therefore does not provide physical-server fault tolerance.

Cross-server replication and failover have not yet been tested.

The DB Console also reported a licensing deadline of November 30, 2026, which requires follow-up.

## Next Steps

1. Restore connectivity to additional Ryzen machines.
2. Update Docker Swarm placement constraints to distribute database instances across physical hosts.
3. Verify cross-server replication and failover.
4. Review HAProxy port assignments to avoid conflicts with existing services.
5. Test SQL access from another Nebula-connected machine.
6. Document secure connections using `cockroach sql` and PostgreSQL-compatible application drivers.

## Important

This deployment is separate from the existing `crdbswarm` stack and GlusterFS configuration. Those services should not be modified while testing the Ryzen deployment.
