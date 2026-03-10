# Grafana AI Investigator

AI-powered incident investigation assistant for Grafana-style observability workflows.

## Why this project
Modern incident response requires engineers to pivot across logs, metrics, and traces before they can form a hypothesis. This project prototypes an AI-assisted investigation workflow that assembles telemetry evidence and produces grounded summaries with recommended next checks.

## What it does
- Collects logs, metrics, and traces from an instrumented demo application
- Simulates realistic incidents such as latency spikes and service failures
- Queries telemetry across an incident window
- Produces explainable AI-generated investigation summaries
- Demonstrates how AI can accelerate observability workflows without hiding source evidence

## Stack
- Grafana OSS
- Loki
- Tempo
- Prometheus
- OpenTelemetry Collector
- Python
- FastAPI
- Docker Compose

## Project status
Phase 0 / 6 complete: product framing and repository scaffolding

## Planned deliverables
- local LGTM stack
- demo incident scenarios
- evidence retrieval service
- AI investigation summaries
- Grafana dashboards
- polished product documentation
