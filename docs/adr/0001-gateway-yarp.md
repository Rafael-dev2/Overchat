# 0001 — Use YARP as the API Gateway

- **Status:** Accepted
- **Date:** 2026-12-19

## Context
We need a reverse proxy in .NET that routes requests, validates JWTs, and applies rate limiting.

## Decision
Use YARP (Yet Another Reverse Proxy).

## Consequences
- Native integration with ASP.NET Core.
- Declarative configuration in `appsettings.json`.
