# 0002 — Use Keycloak for User Authentication

- **Status:** Accepted
- **Date:** 2026-12-19

## Context
We need a centralized solution to authenticate users.

## Decision
Use Keycloak as the identity and authentication provider.

## Consequences
- Centralized user management and authentication.
- Support for OAuth 2.0 and OpenID Connect.
- The application is relieved of responsibility for credentials and passwords.
- A Keycloak instance must be maintained and configured.
