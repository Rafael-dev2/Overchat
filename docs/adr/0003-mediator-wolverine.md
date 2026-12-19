# 0003 — Use Wolverine as the Mediator

- **Status:** Accepted
- **Date:** 2026-12-19

## Context
We need a mechanism to decouple communication between application components, simplifying command and query processing. MediatR adopted a commercial licensing model.

## Decision
Use Wolverine as the mediator and messaging solution, replacing the need for MediatR.

## Consequences
- Decoupling between handlers and application components.
- Native support for commands, queries, and messaging integration.
- Reduced dependency on libraries with commercial licensing.
- Wolverine needs to be learned and configured.
