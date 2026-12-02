# Observability Blueprint

An independent [Agent Skill](https://agentskills.io/specification) for making application telemetry consistent, actionable, and safe. It works with existing tooling and does not require OpenTelemetry, Prometheus, Grafana, Kubernetes, or a particular agent.

## Install

From the project where you want to use it:

```bash
npx skills add happycloudwtf/observability-blueprint
```

Or place [SKILL.md](SKILL.md) and this README in the agent's documented skill directory. Ask explicitly: “Use Observability Blueprint to standardize our widget API logs and correlate the worker's retries with the original request.”

## What it covers

- Structured events, severity levels, stable error codes, request/correlation IDs, and distributed trace context.
- Metrics with explicit units and bounded dimensions; dashboard names, owners, and drill-downs; actionable alerting and no-data handling.
- Separate startup, liveness and readiness checks; audit evidence that survives diagnostic filtering and sampling.
- In-slice updates to contracts and runbooks, exact agent-instruction links, and verification evidence that survives a handoff.

The [structured widget log example](SKILL.md#2-define-structured-logs-and-correlation) uses `PERMISSION_DENIED`. An expected denial remains visible without automatically becoming a service error or paging an operator.

## Sources and adaptations

| Reference | What the skill borrows |
| --- | --- |
| [OpenTelemetry Logs Data Model](https://opentelemetry.io/docs/specs/otel/logs/data-model/) | Typed fields, severity mapping, and optional trace/span correlation without prescribing an application JSON encoding. |
| [W3C Trace Context](https://www.w3.org/TR/trace-context/) | Interoperable context propagation and privacy/trust rules, not a requirement to trace every request. |
| [Prometheus metric and label naming](https://prometheus.io/docs/practices/naming/) | One quantity and unit per metric, with bounded dimensionality; follow the project's backend naming convention. |
| [Google SRE Workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) | Alerts tied to user impact and error-budget burn where an SLO exists; no universal thresholds. |
| [Kubernetes probe semantics](https://kubernetes.io/docs/concepts/workloads/pods/probes/) | Separate initialization, restart, and traffic-eligibility decisions even on other platforms. |
| [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) | Data minimization, safe encoding, protected access, and a distinct audit purpose. |
| [Grafana dashboard best practices](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/best-practices/) | Meaningful names, focused dashboards, and links from alerts to triage views. |

## Companion skills

Use [API Contract](https://github.com/happycloudwtf/api-contract-blueprint/blob/main/SKILL.md) for caller-visible errors, [Security](https://github.com/happycloudwtf/security-blueprint/blob/main/SKILL.md) for audit policy and access, [Configuration](https://github.com/happycloudwtf/configuration-blueprint/blob/main/SKILL.md) for deploy-time telemetry settings, [Integration](https://github.com/happycloudwtf/integration-blueprint/blob/main/SKILL.md) for provider behavior, and [Event Architecture](https://github.com/happycloudwtf/event-architecture-blueprint/blob/main/SKILL.md) for async delivery guarantees. [Documentation](https://github.com/happycloudwtf/documentation-blueprint/blob/main/SKILL.md) covers keeping the runbook and agent navigation current. See the [Blueprint Skills hub](https://github.com/happycloudwtf/blueprint-skills) for all skills; none is a prerequisite.

## Manual smoke checks

Use a disposable app or staging fixtures. These scenarios are not a claim that a particular deployment has passed them.

1. **Widget sales setting:** exercise success, expected denial, and unexpected storage failure. Find each outcome by the request ID, verify the stable codes and severities, and show that the denial is not counted as an availability failure. Check that permitted identifiers and synthetic sensitive fields are handled as documented.
2. **Async retry:** send two concurrent jobs through a fake provider with a retry. Verify context isolation, correct correlation, distinct attempt vs. terminal metrics, bounded labels, and no secret-bearing context in exported telemetry.
3. **Dependency degradation:** simulate an outage. Confirm liveness does not restart healthy replicas, readiness matches declared traffic behavior, a test alert fires and clears on the expected signal, and missing telemetry does not look healthy.
4. **Audit and resume:** test a protected action and a rollback with diagnostic sampling enabled. Confirm the audit trail distinguishes them, then use only the instruction links and task record to find the runtime contract, runbook, last check, and next step.

## License

MIT. See [LICENSE](LICENSE).
