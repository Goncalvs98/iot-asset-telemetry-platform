# IoT Asset & Telemetry Management Platform

![Status](https://img.shields.io/badge/status-work%20in%20progress-yellow)
![Stack](https://img.shields.io/badge/.NET-C%23-512BD4)
![Architecture](https://img.shields.io/badge/Architecture-Modular%20Monolith-informational)

> [!IMPORTANT]
> **Status: Active Engineering Development (Target Freeze: 2027-04-18)**
> Headless backend under construction. Bounded contexts, outbox messaging, and integration tests are being implemented incrementally.

## Overview
Headless Modular Monolith in .NET designed to manage IoT device lifecycles and ingest real-time telemetry with strict module boundaries and resilient asynchronous messaging.

## Bounded Contexts
- **FleetManagement (`fleet` schema):** Device lifecycle state machine (`Provisioned -> Active -> Maintenance -> Decommissioned`), serial validation, and zone assignment.
- **TelemetryMonitoring (`telemetry` schema):** Reading ingestion, threshold/geofencing rule evaluation, and incident generation.

## Architectural Patterns
- **DDD:** Encapsulated aggregates (no public setters) and strongly typed Value Objects (`SerialNumber`, `GeoCoordinate`, `TemperatureThreshold`).
- **Messaging:** Internal Domain Events and cross-module Integration Events via the **Transactional Outbox Pattern** (EF Core + Background Worker + RabbitMQ).
- **Pragmatic CQRS:** EF Core for write commands; Dapper / `AsNoTracking` projections for read endpoints.
- **Testing:** xUnit domain tests + end-to-end integration tests using **Testcontainers** (PostgreSQL + RabbitMQ).

## Milestones
- [ ] Solution structure with isolated modules and separate PostgreSQL schemas
- [ ] `FleetManagement` state machine and domain unit tests
- [ ] Transactional Outbox worker + RabbitMQ integration
- [ ] `TelemetryMonitoring` ingestion, Dapper queries, and Testcontainers CI pipeline
