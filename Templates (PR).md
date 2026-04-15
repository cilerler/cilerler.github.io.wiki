# Project Retrospective: P7 — Observability Baseline Rollout

## Status

| Status    | Description                                                              |
|-----------|--------------------------------------------------------------------------|
| Draft     | The retrospective is being written. Input is still being gathered.       |
| In Review | The draft is under peer or leadership review.                            |
| Final     | Approved and shared with stakeholders.                                   |
| Archived  | Retrospective is closed and preserved for reference.                     |

## Project Information

|  |  |
| :---- | :---- |
| **Project ID:** | P7 |
| **Project Name:** | Observability Baseline Rollout |
| **Business Case:** | [BusinessCase.md](../wiki/P7-BusinessCase) |
| **Duration:** | 2025-09-01 → 2026-01-31 (22 weeks; originally planned 16) |
| **Team:** | Cengiz (Tech Lead), 2 Platform Engineers, 1 SRE, 1 PM |
| **Author:** | Cengiz |
| **Retrospective Date:** | 2026-02-07 |

## Summary

Rolled out a standard observability baseline (OpenTelemetry traces, Grafana dashboards, Loki log shipping, and OnCall alert routing) across all 14 production services. Project delivered the full scope but ran **6 weeks over plan** due to underestimated effort on legacy `.NET Framework 4.8` services and mid-project scope expansion to cover the reporting platform.

## Original Goals vs Outcomes

*Goals taken verbatim from the approved Business Case.*

| Goal | Expected Outcome | Actual Outcome | Met? |
| :--- | :--- | :--- | :--- |
| Instrument all .NET services with OpenTelemetry | 100% service coverage | 14/14 services instrumented | Yes |
| Standardize Grafana dashboards | Each service has an auto-provisioned dashboard | 14/14 dashboards provisioned via Flux GitOps | Yes |
| P95 MTTR under 15 minutes for covered services | MTTR ≤ 15 min | Measured at 11 min across three drills | Yes |
| Stay within $40k cloud cost ceiling | Monthly spend ≤ $40k | Settled at $47k/month (Loki ingestion higher than forecast) | No |
| Deliver within 16 weeks | Close by 2025-12-23 | Closed 2026-01-31 (6 weeks late) | No |

## Timeline Highlights

| Date       | Milestone |
| :--------- | :--- |
| 2025-09-01 | Kickoff. Services inventory frozen. |
| 2025-09-26 | First service (`user-api`) fully instrumented and dashboarded. End-to-end reference implementation complete. |
| 2025-10-24 | Batch rollout of 8 greenfield .NET 10 services completed on schedule. |
| 2025-11-17 | Reporting platform (`report-gateway`) added to scope by steering committee. |
| 2025-12-15 | Legacy `.NET Framework 4.8` services confirmed requiring custom instrumentation path. Original deadline slipped. |
| 2026-01-22 | Final legacy service (`billing-adapter`) instrumented via side-car exporter. |
| 2026-01-31 | Project closed. Handover to Platform team completed. |

## What Went Well

- Reference implementation on `user-api` established a clean template; every subsequent greenfield service reused it without modification.
- Flux GitOps delivery of Grafana dashboards (one `dashboard.json` per service) eliminated manual dashboard creation and kept configuration in code.
- OnCall alert routing was set up once per module and reused across components — zero routing misfires in post-rollout incident drills.
- Pairing the SRE with feature teams during first-service instrumentation spread knowledge quickly — by week 6 every team could instrument their own service.
- Daily 15-minute standups stayed disciplined; no meeting bloat despite the size of the team.

## What Didn't Go Well

- Loki log ingestion costs exceeded forecast by ~18%. The original estimate assumed retention at 30 days; actual retention was set to 90 days to satisfy a compliance requirement that surfaced mid-project.
- Legacy `.NET Framework 4.8` services required a side-car exporter pattern not accounted for in the initial plan. Discovery cost us 3 weeks.
- Adding the reporting platform to scope in week 11 was not rebaselined — no extra timeline or budget adjustment was made at the time.
- Grafana dashboard iteration was slow because UX feedback came late. Two dashboards were redesigned after release because stakeholders first saw them in production.

## Root Causes

- **Under-scoping of legacy services:** The Business Case assumed a uniform `.NET 10` fleet. A pre-project service audit was documented but not repeated at kickoff, and stale assumptions carried through.
- **Missing retention requirement:** Compliance was not represented on the project steering committee at kickoff. The 90-day retention requirement surfaced only when legal reviewed the draft runbook.
- **Scope drift without rebaseline:** The team treated the reporting platform as "just one more service" rather than a scope change. No formal re-estimation occurred.

## Lessons Learned

- Audit the target fleet immediately at kickoff, even when a recent inventory exists. Software changes faster than documentation.
- Pull in compliance, finance, and security stakeholders at the Business Case stage — late requirements are never free.
- Any change to scope, even a "small" one, must trigger a written rebaseline of cost and timeline. If nobody wants to own the rebaseline, the change is actually large.
- Stakeholder dashboard reviews should happen on the very first dashboard, not the last. The cost of reiterating UI is linear in dashboards.

## Action Items for Future Projects

| Action | Owner | Target Date | Status |
| :--- | :--- | :--- | :--- |
| Add a "fleet audit" checkpoint to the project kickoff template | PM | 2026-02-21 | Open |
| Require compliance sign-off on all Business Cases involving data retention | Architect + Compliance | 2026-02-28 | Open |
| Update steering committee RACI to include compliance as "Consulted" for all platform projects | PM | 2026-02-14 | Open |
| Publish Grafana dashboard stakeholder review checklist for reuse | SRE | 2026-02-14 | Done |
| Document the .NET Framework 4.8 side-car instrumentation pattern as an ADR | Platform Lead | 2026-03-07 | Open |

## Metrics

| Metric | Plan | Actual | Delta |
| :--- | :--- | :--- | :--- |
| Budget (project + first 3 months ops) | $168k | $191k | +13.7% |
| Duration | 16 weeks | 22 weeks | +6 weeks |
| Services instrumented | 14 | 14 | 0 |
| Dashboards delivered | 14 | 14 | 0 |
| P95 MTTR (post-rollout, measured) | ≤ 15 min | 11 min | −4 min |
| Monthly observability spend | ≤ $40k | $47k | +17.5% |

## Acknowledgements

- **Platform team** — owned the Flux GitOps pipeline for dashboard delivery end-to-end.
- **SRE (Aysu)** — paired with every feature team through first-service instrumentation; largely responsible for the rapid knowledge spread.
- **Compliance (Deniz)** — surfaced the retention requirement early enough to avoid a post-launch remediation.

## Links

- [Business Case (BusinessCase.md)](../wiki/P7-BusinessCase)
- [Business Case Financial Model (BusinessCaseFinancialModel.md)](../wiki/P7-BusinessCaseFinancialModel)
- [Status Updates](../wiki/P7-StatusUpdates)
- [ADR-042: Side-car OpenTelemetry exporter for .NET Framework services](../wiki/adr-042-sidecar-otel-exporter)
- [Runbook: Loki ingestion cost alerting](../wiki/runbook-loki-ingestion-cost)
