# Architectural Decision Record: ADR-004: Decision to Use Azure SQL vs Local SQL Server

## Status
- Proposed: The decision is documented but not yet agreed upon. It is open for discussion.
- Accepted: The decision has been agreed upon by the stakeholders and is now the official direction.
- Rejected: A proposed decision that was formally rejected. It's often good to keep these to document what was considered and why it was denied.
- Superseded by ADR-XXX: An older decision that is no longer valid because a new ADR has replaced it. This creates a clear chain of decision-making.
- Deprecated: A decision that is no longer relevant or in effect, but not directly replaced by another ADR.

## Context
As part of our move toward a scalable, maintainable, and cloud-native architecture, we evaluated our options for hosting the application's relational database. The choice came down to:
- **Azure SQL Database** (PaaS)
- **Local SQL Server Instance** (IaaS or on-prem)
The database will support a microservices-based architecture deployed via Kubernetes with DAPR sidecars for service-to-service communication. We also plan to integrate observability via OpenTelemetry and related tooling.

## Assumptions

- The application will remain hosted in Azure for the foreseeable future.
- Expected data volume will remain within Azure SQL's scalable limits.
- Team has sufficient Azure knowledge to manage and monitor PaaS offerings.
- No regulatory requirements prevent use of public cloud services.
- Azure's uptime and reliability will meet our SLA requirements.

## Considered Options

### Option 1: Azure SQL (PaaS)
**Pros:**

- Managed backups, patching, and high availability.
- Native integration with Azure ecosystem (IAM, monitoring, security).
- Supports auto-scaling and geo-replication.
- Less infrastructure overhead; team focuses on application logic.
- Built-in SLA with 99.99% availability.

**Cons:**

- Potential latency for large local data transfers.
- Cost may scale up significantly with high usage patterns.
- Less control over SQL Server version and OS-level customization.

### Option 2: Local SQL Server
**Pros:**

- Full control over server configuration and tuning.
- Potentially lower costs for low-scale deployments.
- No dependency on internet connectivity or Azure uptime.

**Cons:**

- Requires manual maintenance, backups, and patching.
- Scaling requires significant DevOps effort (cluster management, load balancing).
- Reduces agility in a cloud-native development environment.
- Higher operational overhead for disaster recovery and replication.

## Decision
We chose **Azure SQL Database**.
This aligns with our cloud-native strategy and reduces our operational burden. It gives us better integration with Azure services, improves our development agility, and ensures managed high availability and scalability without needing to manually manage infrastructure.
The database's usage patterns align well with Azure SQL's strengths, and we are willing to absorb the higher cost for the benefits in operational simplicity and platform integration.

## Consequences
- Increased reliance on Azure infrastructure and ecosystem.
- Team needs to monitor Azure SQL-specific performance metrics and quotas.
- Must account for egress costs and latency in scenarios with high-volume local data interaction.
- Operational focus will shift from infrastructure maintenance to data architecture and performance optimization.

## Risks
- Vendor lock-in with Azure ecosystem.
- Potential cost overruns with high usage or unoptimized queries.
- Dependency on Azure's regional availability for low-latency access.

## Implementation Details
- Begin migration to Azure SQL by Q2 2024.
- Conduct performance testing by Q3 2024.
- Train team on Azure SQL management tools within 3 months.

## Stakeholders
- DevOps team
- Application architects
- Database administrators

## Supersedes
- ADR-001: Initial decision to use Local SQL Server.
- Legacy on-prem SQL Server setup.

## Related Decisions
- ADR-002: Decision to use Azure Kubernetes Service (AKS) for microservice deployment
- ADR-003: Decision to implement observability using OpenTelemetry with Azure Monitor

## Changelog

| Version | Date         | Status     | Change Description                         | Author(s)     |
|---------|--------------|------------|--------------------------------------------|---------------|
| 1.1     | 2025-01-20   | Accepted   | Added 'Vendor Lock-in' risk after review.  | Architect     |
| 1.0     | 2024-12-31   | Accepted   | Finalized decision and marked as accepted. | Architect     |
| 0.2     | 2024-12-15   | Proposed   | Document reviewed, no major changes.       | Dev Team      |
| 0.1     | 2024-12-01   | Proposed   | Initial proposal.                          | DevOps Team   |
