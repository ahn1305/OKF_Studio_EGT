---
type: Runbook
title: Orders Freshness Alert
description: How to triage a freshness alert on the orders ingestion pipeline.
tags: [oncall, incident, data-quality]
timestamp: 2026-01-01T00:00:00Z
---

# Trigger
A freshness alert fires when [orders](/tables/orders.md) lags more than 30
minutes behind its expected SLA.

# Steps
1. Check the orders ingestion pipeline dashboard.
2. If the job failed, restart it and confirm the backfill completes.
3. Escalate to on-call if lag exceeds 2 hours.
