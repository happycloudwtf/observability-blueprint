---
name: observability-blueprint
description: Design, implement, or review consistent observability for an application or service. Use for structured logs, correlation IDs, error codes, metrics and cardinality, distributed traces, health checks, audit events, dashboards, alerts, SLO monitoring, or missing, noisy, or sensitive telemetry. Focus on operational signals; combine with performance guidance when measuring or optimizing workload performance. Reuse project conventions and verify signals end to end.
---

# Observability Blueprint

Make user impact visible and failures diagnosable without exposing sensitive data or making telemetry a critical dependency of ordinary requests.

## 1. Start with an operational question

Identify the operation, its owner, what users experience when it fails, and what an operator should be able to check or do. Find existing logger/context helpers, metric definitions, tracing, probes, dashboards, alert rules, runbooks, and data policies. Reuse existing instrumentation before adding a new signal or backend. In review-only mode, cite exact files and gaps without changing the project.

Choose only useful signals: metrics quantify behavior, logs explain individual outcomes, traces connect time spent across boundaries, probes drive platform decisions, and audit records preserve accountability. A small app may only need structured logs, a few metrics, and a health check. None of these signals replaces authoritative domain state.

## 2. Define structured logs and correlation

- Specify field names, types, required vs. contextual fields, timestamp format (e.g. UTC/RFC 3339 for JSON), and stable operation/event names. Prefer structured encoding, not assembled text. Map to the collector schema where relevant rather than prescribing a universal field spelling.
- Use a bounded error vocabulary from the relevant contract; map unknown provider errors to stable internal categories. Keep messages for humans and never bucket or alert by raw error text. Record terminal failures once at the handling boundary; distinguish retry attempts from the final outcome.
- Agree on severity semantics: `debug`/`trace` for temporary diagnostics; `info` for normal milestones and expected outcomes; `warn` for degradation or unusual recoverable conditions; `error` for an unexpected failed operation; `fatal` where supported for a failure that prevents the process from continuing. A routine permission denial may warrant a security event without being a service error. A log level is not an alert policy.
- Define each ID's ownership and lifetime. `requestId` identifies one ingress request (define whether it is returned to the caller); `correlationId`, when needed, groups a logical operation across requests/jobs/retries; `traceId` identifies a distributed trace and `spanId` a unit of work. Do not equate any of these with identity, authorization, event IDs, or idempotency keys.
- At ingress, generate an opaque ID or accept one under a documented trust and validation policy; bound length, reject malformed context for telemetry, and do not echo unsafe input. Carry permitted context through HTTP clients, queue metadata and worker scopes, resetting context between concurrent requests/jobs. Use W3C Trace Context for compatible HTTP tracing and supported propagation for other transports. Across trust boundaries discard or restart context when policy requires it; never propagate secrets in headers or baggage. External sampling hints must not override local limits.
- Use stable span names (route templates, job types, adapter operations), bounded attributes, and parent-child relationships for direct work or span links for independent/batched work where appropriate. Log trace/span context only when available; a trace ID does not guarantee a retained trace. Keep metrics and required audit evidence independent of trace sampling.

Illustrative application log, not a mandatory schema or an OTLP payload:

```json
{
  "timestamp": "2026-01-15T12:34:56.789Z",
  "level": "info",
  "service": "widget-api",
  "operation": "update-sales-control",
  "requestId": "req_7f29a4",
  "entityType": "widget",
  "entityId": "w_example_42",
  "outcome": "denied",
  "errorCode": "PERMISSION_DENIED"
}
```

Include `entityId` only if policy permits it and it aids diagnosis. Allowlist fields and redact at the source: no credentials, session tokens, raw headers or payloads, sensitive personal data, or raw provider errors by default. Check exported logs, spans, and exceptions, not just logger calls. Bound event sizes, buffering and retries; observe dropped telemetry and define behavior when export fails.

## 3. Define metrics, dashboards and alerts together

- Pick a small set of user-facing signals: volume, failures and latency; add saturation or backlog/age where it explains degradation. Separate request attempts from business outcomes and decide which outcomes count toward the user-facing indicator (e.g. expected denials are not server failures).
- For each metric record source, type, unit, dimensions and aggregation. Use counters for accumulated events, gauges for current state, and histograms or an equivalent distribution for latency; do not average percentiles across instances. Reuse platform conventions for names and unit/type suffixes. Use bounded dimensions such as route template, operation, status class or a curated error category; never use request, trace, user, entity IDs, raw paths, or free text as metric labels. Estimate series count across label combinations and buckets.
- Use a stable dashboard title convention (e.g. `Widget API / Service Overview`) and stable link/ID; prefer environment filters to copies when access boundaries permit. Record purpose, owner, units, data gaps, and drill-down links to relevant logs, traces and runbooks. Treat stale/missing data differently from healthy zero.
- Alert on actionable user impact or explicitly owned audit/telemetry failure, not every exception. Specify signal/query, window and threshold, fire/resolve behavior, no-data and low-traffic handling, owner, routing, deduplication, and a runnable first response with links. Page only when action cannot wait; otherwise use a ticket or dashboard. If a credible SLO exists, consider multiwindow error-budget burn alerts; do not invent targets or copy generic thresholds. Validate delivery and recovery in a safe channel.

## 4. Separate health and audit from diagnostics

- **Startup**: initialization has completed. **Liveness**: restarting could fix a stuck process; keep local and cheap, and do not restart healthy replicas for a downstream outage. **Readiness**: the instance can serve its intended traffic; check only critical conditions with bounded timeouts and account for degraded operation and shared dependency failure. Define what the platform actually does on each result. Return minimal status externally; restrict detailed diagnostics. Use an end-to-end synthetic check if internal probes cannot show user impact.
- Agree with security/product owners which actions and outcomes must be auditable. Use a distinct audit event contract (who, action, target, time, outcome, and permitted correlation reference), trustworthy server-derived identity, and protected storage/access/retention. Define durability, how recorded success relates to the committed action, retry/deduplication where needed, and what happens if audit persistence fails. Required audit evidence must not disappear due to ordinary log level or sampling. It is not a debug log or a domain event stream.

## 5. Verify the smallest useful slice and keep docs current

1. Exercise success, expected rejection, and one representative failure in a local or staging environment. Inspect parsed output, safe IDs, error classification, metric counts and units, and correlated logs/spans at the receiving backend where available.
2. Exercise relevant boundaries: concurrent requests, one async handoff or retry, exporter outage, or a required dependency becoming unavailable. Confirm context does not bleed, probes drive only intended actions, and buffers remain bounded. Use synthetic values to verify sensitive fields never leave the process.
3. Where applicable, check audit success vs. rollback/failure, dashboard queries and no-data behavior, and test alert firing, routing, and clearing without paging production staff. Distinguish tested behavior from intended behavior if any environment is unavailable.
4. Treat existing telemetry fields, metric units and dashboard/alert queries as contracts: migrate consumers together or support old and new names for a documented transition; avoid double counting. Update the actual schema, queries, probe behavior, and runbook in the same slice that changes them. Do not edit unrelated docs.
5. In the project's existing `AGENTS.md`, `CLAUDE.md`, or client-specific entry point, route recurring observability tasks to this exact `SKILL.md` and the actual project contract/runbook paths or sections. These are navigation links, not automatic installation. Record decisions, commands/results, gaps, and next action in the current plan, issue, or PR. After handoff or context compaction, read those pointers and verify against the current files rather than relying on chat.

Report the operational question, affected signals and consumers, exact changed paths, evidence, and remaining gaps. See the [README](README.md) for sources, manual scenarios, and companion skills.
