# Architecture

## Overview
The system uses a local LGTM-style observability stack with an instrumented demo application. Incident telemetry is collected through OpenTelemetry and stored across logs, metrics, and traces. A Python investigation service queries the telemetry backends and prepares structured evidence for AI summarization.

## Components
- Grafana OSS: dashboards and visualization
- Prometheus: metrics
- Loki: logs
- Tempo: traces
- OpenTelemetry Collector: telemetry pipeline
- Demo app: emits telemetry
- Incident simulator: creates controlled failures
- AI Investigator API: assembles evidence and generates grounded summaries