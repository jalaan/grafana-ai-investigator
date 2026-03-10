# Product Requirements Document

## Product
Grafana AI Investigator

## Problem
Engineers spend too long correlating logs, metrics, and traces during incidents. Existing workflows require manually pivoting across telemetry sources, slowing triage and increasing mean time to resolution.

## Goal
Create an AI-assisted investigation workflow that assembles relevant telemetry evidence and produces grounded incident summaries with suggested next checks.

## Target users
- SREs
- Platform engineers
- DevOps engineers
- Engineering managers during incident review

## Core user story
As an engineer responding to an incident, I want a concise, evidence-backed investigation summary so I can identify likely causes faster without manually searching multiple telemetry systems.

## MVP
- ingest logs, metrics, and traces from demo services
- simulate incidents
- query telemetry for an incident window
- produce grounded summary
- show likely impacted services
- recommend next checks

## Non-goals
- autonomous remediation
- production-grade multi-tenant auth
- full Grafana plugin development in v1

## Success metrics
- time to first meaningful summary
- evidence coverage rate
- precision of likely-root-cause suggestion
- demo usability feedback