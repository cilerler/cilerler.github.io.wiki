# Request for Comments: Introduce Event-Driven User Notification System

## Metadata

**RFC ID:** 202506281102
**Date**: 2025-06-28
**Version:** 1.0  
**Authors**: Dilbert (@dilbert), Platform Team

## Status

| Status      | Description                                                                 |
|-------------|-----------------------------------------------------------------------------|
| Draft       | Proposal is being written and not yet submitted for review.                 |
| In Review   | Proposal has been submitted and is under active review by stakeholders.     |
| Accepted    | Proposal has been reviewed and approved for implementation.                 |
| Rejected    | Proposal has been reviewed and declined, with reasons documented.           |
| Implemented | Proposal has been successfully implemented and is live in production.       |
| Withdrawn   | Proposal has been retracted by its author or team before full evaluation.   |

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
