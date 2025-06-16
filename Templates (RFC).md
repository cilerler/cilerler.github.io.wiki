# Request for Comments: Introduce Event-Driven User Notification System

## Authors
Jane Doe (@jdoe), Platform Team

## Status
In Review

## Context
Current notification system is tightly coupled with the monolith...

## Proposal
Use Dapr Pub/Sub for async delivery. Services publish events to topics...

## Alternatives
- Keep current system
- Move to RabbitMQ directly instead of Dapr

## Open Questions
- Do we need guaranteed delivery?
- What are the latency requirements?

## Timeline
- POC: March 15
- Full rollout: April 1
