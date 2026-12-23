<p align="center">
  <img src="docs/brand/telemgrid-mark.svg" width="56" height="56" alt="TelemGrid logo">
</p>

<h1 align="center">TelemGrid</h1>

<p align="center"><b>Every signal. One platform.</b></p>

<p align="center">English · <a href="README.tr.md">Türkçe</a></p>

TelemGrid is a self-hosted observability and security analytics platform. It is a personal project I designed and built end to end.
- **Input:** structured events over HTTP and OpenTelemetry.
- **Pipeline:** events are buffered durably in NATS JetStream and indexed into OpenSearch.
- **One web app:** search, chart, alert on and investigate logs, metrics, traces, security detections and statistical anomaly signals.

> **The source code is private; this repository contains only showcase material:** screenshots, a demo video, an architecture diagram and this description. Everything shown uses synthetic data.

![TelemGrid Logs Explorer: severity histogram, field discovery with exact counts, and structured results](docs/screenshots/02-logs-explorer-light.png)

## Demo

- **[Watch the 88-second demo](https://ozgenurozcan.com/work/telemgrid/#demo)**: plays in the browser, on my portfolio.
- **[Download the demo video](docs/media/telemgrid-demo.webm)**: WebM, 16 MB, 1440 × 900.
- **[All 19 screenshots](docs/GALLERY.md)**: light and dark themes.

## Capabilities

| Capability | What it actually does |
|---|---|
| Centralized log management | Batches of events per source, each source with its own API keys and size limits. A strict contract: id, timestamp, severity, body, attributes, resource, trace and span ids. Events go into daily OpenSearch indices. |
| Structured log exploration | Logs Explorer: time range, full-text and structured filters, severity toggles, histogram, field discovery with top values, event inspector, saved searches. Paging stays stable while new events arrive. |
| Real-time event streaming | Ingest answers only after NATS JetStream has stored the event; a worker indexes from the stream. Accepted events are durable on a single node before the client gets its answer. |
| Live Tail | New events as they are accepted, marked as pending or indexed. Best-effort and rate-limited (at most 50 events per second shown); the Logs Explorer stays the complete view. |
| Infrastructure metrics | OTLP/HTTP metrics (gauges, sums, histograms) and a metrics explorer with aggregation and grouping. It receives what applications and collectors send; it does not ship its own host agents. |
| Distributed tracing | OTLP/HTTP traces, a trace waterfall, and links from each span to its logs. |
| Custom dashboards | Single-value, time-series, breakdown and top-N panels over a shared time range. A server-side engine turns panel definitions into bounded OpenSearch aggregations. Charts are drawn without a chart library. |
| Alerting and webhook notifications | Threshold rules on count, error count, error rate, average duration or absence of events. Pending, firing and resolved states; acknowledgement; in-app notifications. Optional signed webhooks, off by default, only to allow-listed hosts. |
| Security analytics | A versioned security schema on top of the log contract: category, action, outcome, user, source and destination address. |
| Detection rules | Threshold and sequence rules, with templates mapped to MITRE ATT&CK techniques. Every evaluation scans all entities of its window within a fixed budget, or reports itself as incomplete. |
| Incident management | Detections keep their evidence events. Incidents have status, assignee, notes and an audit history. |
| Statistical anomaly detection | Log volume and error rate per workspace, every five minutes, against a rolling one-day baseline. Uses a robust z-score (median and MAD). Each signal explains its numbers and links to the logs of its window. It is statistics, not AI: no LLM, no machine learning, no root-cause claims. |
| Multi-tenancy and RBAC | Workspaces with Administrator and Viewer roles. The workspace comes only from the API key or the user's membership, never from the request body. Every query is scoped to the workspace on the server. |
| Audit logging | Administrative changes (sources, API keys, rules, settings) are recorded in a per-workspace audit log: who did what, and when. Sign-in events are not included yet. |
| Pipeline monitoring | Throughput, indexing latency, backlog, worker heartbeats, rule-based insights, and a dead-letter queue with replay. |
| Backup and restore | Backup and restore of PostgreSQL, NATS JetStream and OpenSearch, with checksums. Restore and upgrade are verified by scripted drills on isolated installs. |

## Architecture

![TelemGrid architecture: applications, OpenTelemetry and a file collector send events to the API, which publishes them to NATS JetStream; the worker indexes into OpenSearch and runs the alert, security and anomaly evaluators, storing results in PostgreSQL](docs/architecture.svg)

**Event processing flow**
1. **Accept.** The API authenticates the API key (stored as a peppered hash), validates the batch and publishes each event to JetStream. It answers only after JetStream acknowledges, or with a retryable `503`.
2. **Buffer.** A file-backed work-queue stream holds events until the worker takes them. When the size limit is reached, new events are refused, never silently dropped.
3. **Index.** The worker pulls batches and writes them with bulk `create` and a deterministic document id. It acknowledges a message only after OpenSearch has accepted it.
4. **Retry or dead-letter.** Transient failures are retried with back-off. After the retry budget, or for errors that can never succeed, the event goes to a dead-letter queue in PostgreSQL. Administrators can replay it from there.
5. **Evaluate.** On fixed schedules, the alert, security and anomaly evaluators run bounded queries and store their results in PostgreSQL.

## Technology stack

| Layer | Technology | Why |
|---|---|---|
| API and worker | C#, .NET 10, ASP.NET Core minimal APIs | Two separate processes: ingest and queries stay responsive while indexing and evaluation run in the background. |
| Ingest buffer | NATS JetStream (file storage) | Durable acknowledgement before the client's answer; explicit acks and redelivery for the worker. |
| Event store and search | OpenSearch 3 | Daily indices, full-text search, bounded aggregations. Clients never send raw OpenSearch queries. |
| Metadata and state | PostgreSQL, EF Core with Npgsql | Workspaces, rules, alerts, detections, incidents, anomaly signals, dead letters and audit, all in transactional storage. |
| Web app | React 19, TypeScript, Vite, TanStack Query | A dense investigation UI with light and dark themes and its own chart components. |
| Telemetry input | HTTP JSON, OpenTelemetry OTLP/HTTP, a file collector with a durable local spool | |
| Development environment | Docker Compose with pinned image digests, all ports on loopback | Repeatable local dependencies and isolated test installs. |
| Tests | xUnit v3, Testcontainers, Vitest, Testing Library, Playwright, axe-core | |

## Engineering decisions

- **At-least-once delivery, idempotent indexing.**
  - No claim of exactly-once processing.
  - A redelivered event cannot become a duplicate: indexing uses `create` with a deterministic id, and an identical payload under an existing id counts as already indexed.
  - The same id with a different payload is kept aside as a conflict, not overwritten.
- **Retries bounded by the worker, not the broker.** The broker allows unlimited redelivery and the worker enforces the retry budget, so no unprocessed message is discarded silently. Failures that can never succeed go straight to the dead-letter queue, with the reason.
- **Each store has one job.**
  - JetStream buffers.
  - OpenSearch serves search and aggregations.
  - PostgreSQL holds everything that needs transactions or a history.
  - The API and the worker each use their own least-privilege accounts in all three.
- **Tenant isolation in one place.**
  - The workspace is resolved on the server from the API key or the session membership.
  - Every OpenSearch query is built by the server from a validated query model and filtered by workspace.
  - Integration tests cover cross-workspace access.
- **Security by default.**
  - HTTP-only SameSite=Strict session cookies and an antiforgery token on state-changing requests.
  - Role checks on every endpoint; a Content Security Policy without inline scripts.
  - Login throttling and rate limits. Forwarded headers are trusted only from proxies that are configured explicitly.
  - API keys are shown once, stored as peppered hashes, and can be rotated with an overlap window.
  - Webhooks are signed and limited to allow-listed hosts.
- **Bounded work, stated honestly.**
  - Dashboards, alerts and security evaluations have explicit limits on ranges, buckets, entities, candidates and time.
  - When a limit is hit, the result says it is incomplete or partial instead of looking complete.
- **Scheduling without duplicates.** Rules are claimed with a lease and evaluated at most once per time slot. The result is stored durably, so restarts and parallel evaluators do not create duplicate alerts or detections.
- **Explainable statistics instead of black boxes.** Anomaly detection uses median and MAD, so a few spikes cannot distort the baseline, and shows the numbers behind every signal.
- **Decisions are written down.** The source repository keeps 33 architecture decision records (ADR-0020 to ADR-0052), covering event identity, dead letters, tenant isolation, paging, alert scheduling, security coverage and others.
- **Release engineering.** Each release is a source package with a file manifest and SHA-256 checksums, verified after extraction. Each release also has:
  - a secret scan, a dependency audit and a license inventory;
  - a backup/restore drill and an upgrade drill from the previous release, both on isolated installs.

## Verification

All figures come from the v0.3.0-rc2 release gate: one Windows 11 laptop, Docker Desktop, single-node containers, synthetic data.

> Each suite below passed in one full run. The full end-to-end run used the source before the last two code commits: one changed how the recovery time budget is measured, the other fixed test typing only. The affected end-to-end specs were then re-run on the final source in all three browsers, and 21 of 21 passed.

| Check | Result |
|---|---|
| Unit tests (.NET) | 593 passed |
| Integration tests (real PostgreSQL, NATS JetStream and OpenSearch in containers) | 183 passed, including a tenant-isolation sweep over 56 endpoints and webhook TLS tests against a local HTTPS receiver |
| Web component tests (Vitest) | 130 passed |
| End-to-end tests in Chromium, Firefox and WebKit, with axe-core accessibility rules | 166 passed, 0 failed, on an isolated install. 47 are skipped by design (measurement, capture and browser-independent tests) |
| Backup/restore drill on isolated installs | 43 / 43 checks |
| Upgrade drill from v0.3.0-rc1 | 24 / 24 checks, including kept security and anomaly data and recovery of the buckets missed during the upgrade |
| Secret scan, npm audit, NuGet vulnerability check | clean |

- **Review.** Before the release, a structured, agent-assisted internal code review covered eight areas. All High findings were fixed, each with a regression test.
- **Earlier stability risk.** In the rc1 gate, one dashboard-resize step failed once. The test was hardened, and the step did not fail in the rc2 full run. The root cause is not confirmed.

**Selected measurements.** These are local measurements with synthetic data, not production capacity guarantees.

| Measurement | Result |
|---|---|
| Ingest acceptance, 500 events per request, 8 clients | median 7 219 events/s (measured for an earlier release; the code path is unchanged) |
| 50 security rules over 50 000 events | steady evaluation slot 534 ms; no duplicate detections |
| Security budget, 12 000 entities in one window | stops at 10 000 entities in 1.1 s and reports the evaluation as incomplete |
| Anomaly detection, 20 workspaces | one evaluation cycle in 222 ms |
| Anomaly recovery, 10 workspaces with 59 missed buckets each | caught up in 3 cycles; longest cycle 1.3 s; no duplicates |
| Logs search p95, idle / while evaluations run | 27 ms / 33 ms |

## Current release and known limitations

**v0.3.0-rc2** is a pre-release for evaluation and learning. It is not a stable or production-ready release.

- **Deployment.** Not deployed to production; single node, with no replication. No TLS termination and no container images for the API and the worker.
- **Webhooks: partially validated.** TLS was verified against a local HTTPS receiver: valid, untrusted, expired and wrong-host certificates. Delivery to a real external HTTPS endpoint, and the TCP connect timeout, are not verified.
- **File collector: partially validated.** Windows x64 only; Linux, macOS and arm64 are not validated.
- **Tenant isolation: validated by a systematic sweep.**
  - 56 workspace endpoints were tested: non-members, foreign ids and viewer roles.
  - No data leaked and no side effects were found.
  - This is not an external security test.
- **Anomaly detection.** No seasonality: regular daily or weekly peaks can be flagged. Buckets missed while the worker was stopped are recovered only for the last 24 hours, at most 24 per workspace and cycle, within a 10-second budget per cycle. A bucket that was already judged is not judged again when late events arrive.
- **Security evaluations.** They can be incomplete when they hit their budget, and they say so. Detections and incidents have no retention policy yet.
- **Delivery and analytics.** At-least-once, not exactly-once. Percentiles, distinct counts and top-N values are approximations.
- **Security testing.** No external penetration test has been done.

## Development status

TelemGrid is an active personal project, built in phases. Each phase has its own decision records, tests and release checks.

The source code is private and is not published here. Directions under consideration, not promises:
- a production deployment profile;
- seasonality-aware baselines;
- retention for detections and incidents;
- collector validation on more platforms;
- a members and invitation flow.

## Developer

**Özgenur Özcan**, software engineer (C# and .NET).

- Portfolio: [ozgenurozcan.com](https://ozgenurozcan.com)
- TelemGrid case study: [English](https://ozgenurozcan.com/work/telemgrid/) · [Türkçe](https://ozgenurozcan.com/tr/work/telemgrid/)
- GitHub: [github.com/ozgezzcn](https://github.com/ozgezzcn)
- LinkedIn: [linkedin.com/in/ozgezzcn](https://www.linkedin.com/in/ozgezzcn/)

Copyright © 2026 Özgenur Özcan. All rights reserved. See [NOTICE.md](NOTICE.md).
