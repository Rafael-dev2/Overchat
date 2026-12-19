# 0004 — Use Kafka and RabbitMQ as Messaging Brokers

- **Status:** Accepted
- **Date:** 2026-12-19

## Context
We need messaging solutions that cover both event persistence and traceability, and reliable message delivery between services.

## Decision
Use Apache Kafka for publishing and storing facts, allowing event replay, and RabbitMQ for message delivery, queue management, and failure handling through Dead Letter Queues (DLQ).

## Consequences
- Kafka enables retention and reprocessing of historical events.
- RabbitMQ provides delivery control and handling for unprocessed messages.
- Clear separation between event streaming and message delivery responsibilities.
- Increased operational complexity from maintaining two brokers.
