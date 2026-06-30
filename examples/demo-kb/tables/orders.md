---
type: Table
title: Orders
description: One row per completed customer order across all channels.
resource: https://console.example.com/data/sales/orders
tags: [sales, orders, revenue]
timestamp: 2026-01-01T00:00:00Z
---

Part of the [sales dataset](/datasets/sales.md). Loaded hourly by the orders
ingestion pipeline; see the [orders freshness runbook](/runbooks/orders-freshness.md).

# Schema
| Column | Type | Description |
|--------|------|-------------|
| `order_id` | STRING | Globally unique order identifier. |
| `customer_id` | STRING | Foreign key into [customers](/tables/customers.md). |
| `total_usd` | NUMERIC | Order total in US dollars. |
| `placed_at` | TIMESTAMP | When the customer submitted the order. |

# Joins
Joined with [customers](/tables/customers.md) on `customer_id`.
