# TelemGrid v0.3.0 screenshots

All 19 screens are 1440 × 900, in light and dark themes. They come from an isolated test installation with synthetic data. [Back to the README](../README.md) · [Türkçe README](../README.tr.md)

The demo video is in [`media/telemgrid-demo.webm`](media/telemgrid-demo.webm) (88 s). It also plays in the browser on the [portfolio case study](https://ozgenurozcan.com/work/telemgrid/#demo).

## Logs

**1. Overview.** System health of the API and its dependencies, the workspace, and the ingestion pipeline at a glance.
![Overview, dark theme](screenshots/01-overview-dark.png)

**2. Logs Explorer.** Severity histogram, field discovery with exact counts, and structured results.
![Logs Explorer, light theme](screenshots/02-logs-explorer-light.png)

**3. Field discovery.** Indexed fields with top values to include or exclude, plus sampled attributes.
![Field discovery, dark theme](screenshots/03-field-discovery-dark.png)

**4. Event inspector.** The selected event's fields, JSON, attributes and resource.
![Event inspector, light theme](screenshots/04-event-inspector-light.png)

**5. Live Tail.** New events as they are accepted, marked pending or indexed. Rate-limited.
![Live Tail, dark theme](screenshots/05-live-tail-dark.png)

## Dashboards

**6. Dashboard.** Single values, time series, severity distribution and top services over one time range.
![Dashboard, light theme](screenshots/06-dashboard-light.png)

**7. Dashboard editor.** Adding a top-N panel: measure, field, visualization, filters and size.
![Dashboard editor, dark theme](screenshots/07-dashboard-editor-dark.png)

## Operations

**8. Pipeline health.** Ingest and index rates, queue depth, index latency, retries, dead letters and workers.
![Pipeline health, light theme](screenshots/08-pipeline-health-light.png)

**9. Sources.** Event sources with their status, active API keys and last event, plus a Collectors tab.
![Sources, dark theme](screenshots/09-sources-dark.png)

## Alerting

**10. Alert rules.** Rules with state, health and the last and next evaluation times.
![Alert rules, light theme](screenshots/10-alert-rules-light.png)

**11. Alert history.** Firing and resolved alerts with their values, conditions and durations.
![Alert history, dark theme](screenshots/11-alert-history-dark.png)

## Metrics and traces

**12. Metrics.** An OTLP metric charted with aggregation and grouping.
![Metrics, light theme](screenshots/12-metrics-light.png)

**13. Trace waterfall.** The spans of one trace, linked to their logs.
![Trace waterfall, dark theme](screenshots/13-trace-waterfall-dark.png)

## Security

**14. Security overview.** Open detections, incidents and enabled rules, with trends by severity, category and entity.
![Security overview, dark theme](screenshots/14-security-overview-dark.png)

**15. Detections.** Repeated failed sign-ins detected per user by a threshold rule.
![Detections, light theme](screenshots/15-detections-light.png)

**16. Detection detail.** One detection with its rule, MITRE ATT&CK mapping and evidence events.
![Detection detail, light theme](screenshots/16-detection-detail-light.png)

**17. Incident.** Status, severity, assignment, linked detections and a timeline with notes.
![Incident, dark theme](screenshots/17-incident-dark.png)

## Statistical anomaly detection

**18. Signals.** Log volume and error rate per workspace, compared with each workspace's own recent history.
![Intelligence, light theme](screenshots/18-intelligence-light.png)

**19. Anomaly detail.** Actual and expected values, the robust score, the baseline period and a plain explanation. Statistics, not AI.
![Anomaly detail, dark theme](screenshots/19-anomaly-detail-dark.png)
