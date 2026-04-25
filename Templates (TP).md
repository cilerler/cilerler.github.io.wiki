# Test Plan Template

> **Template Purpose:** Define the cross-feature, release, or project-level test strategy. Captures scope, approach, environments, entry / exit criteria, schedule, risks, and the index of Test Cases that fulfill the plan.

---

## When to Use a Test Plan

A Test Plan is **opt-in** — most per-feature work does not need one. Reach for it when any of the following apply:

| Trigger | Why a TP earns its keep |
|---------|-------------------------|
| Multi-feature release / coordinated launch | Need a single document to align test environments, integration approach, performance targets across features |
| Project-level work (`/docs/projects/P{N}/`) | TP sits alongside `BusinessCase.md`, `Retrospective.md` as a project artifact |
| Regulated contexts (FDA, IEC 62304, ISO 13485, ISO 26262) | TP is a *required* deliverable, not optional |
| Non-functional test strategy | Performance, security, accessibility, chaos testing that doesn't fit cleanly under any single feature's Test Cases |

**Skip the TP** when feature-by-feature work with Planner's acceptance criteria + per-feature Test Cases + CI gates already captures the verification approach.

> A Test Plan **contains references to or implies** the set of Test Cases that fulfill it. One TP, many TCs. Do **not** duplicate scenario-level content between them — keep TC-level detail in [Templates (TC)](../wiki/Templates-(TC)); keep strategy / environment / schedule content here.

---

## Document Metadata

| Field | Value |
|-------|-------|
| **Title** | Test Plan: [Release / Project / Initiative Name] |
| **Scope** | App-wide / Module / Project P{N} / Release v{X.Y} |
| **Project / Release ID** | [e.g. P3, v2.5, Q3-launch] |
| **Owner (Test Lead)** | [Name] |
| **Author** | [Name, if different from Owner] |
| **Created** | [YYYY-MM-DD] |
| **Last Updated** | [YYYY-MM-DD] |
| **Status** | Draft / Approved / Active / Archived |
| **Related Docs** | [Links to RFCs, Design Docs, ADRs, parent or child TCs] |

---

## 1. Introduction & Purpose

[1-2 paragraphs. Why this Test Plan exists, what it covers, who it is for. Detail belongs in the sections below — keep this short.]

---

## 2. Scope

### In Scope

| # | Item | Notes |
|---|------|-------|
| 1 | [Feature / component / integration to be tested] | [optional notes] |
| 2 | [...] | |

### Out of Scope

| # | Item | Rationale |
|---|------|-----------|
| 1 | [Explicitly excluded area] | [why it's excluded] |
| 2 | [...] | |

---

## 3. Test Objectives

What success looks like for this test effort. Tie each objective to program-level acceptance criteria, quality goals, or compliance requirements.

- [ ] [Objective: e.g., verify all P0 user journeys pass end-to-end]
- [ ] [Objective: e.g., performance — p99 < 500ms under {load profile}]
- [ ] [Objective: e.g., zero Critical security findings]
- [ ] [Objective: e.g., WCAG 2.1 AA compliance for all public pages]

---

## 4. Test Approach

### 4.1 Test Levels

| Level | Owner | Tooling | Notes |
|-------|-------|---------|-------|
| Unit | Developer | MSTest | Run on every commit |
| Integration | Tester | Testcontainers | |
| System / E2E | Tester | [tool] | |
| User Acceptance | Product Owner / Stakeholder | [process] | |

### 4.2 Test Types

| Type | Strategy | Tools |
|------|----------|-------|
| Functional | [risk-based / coverage-based] | |
| Performance / Load | [targets, scenarios] | [k6, JMeter, Gatling, etc.] |
| Security | [SAST / DAST / dependency scan / pen test] | [tools] |
| Accessibility | [WCAG level, automated + manual] | [axe, WAVE, Lighthouse] |
| Reliability / Chaos | [fault injection scope] | [Chaos Mesh, Litmus, Gremlin] |
| Compatibility | [browsers, OS, devices, versions] | |
| Regression | [strategy, automation level, frequency] | |

---

## 5. Test Environments

| Environment | Purpose | Data Strategy | Owner |
|-------------|---------|---------------|-------|
| Local | Developer self-test | [seed scripts / in-memory] | Developer |
| CI | Automated pipeline runs | [ephemeral / Testcontainers] | Platform |
| Staging | Pre-prod validation, UAT | [anonymized prod-derived / synthetic] | Platform |
| Production | Smoke, canary, synthetic monitoring only | [live] | SRE |

---

## 6. Test Data Strategy

| Aspect | Approach |
|--------|----------|
| Source | [synthetic / anonymized production / hybrid] |
| PII handling | [masking, tokenization, exclusion rules] |
| Refresh cadence | [e.g., weekly snapshot from prod, anonymized] |
| Volume targets | [per environment, especially for performance testing] |
| Cleanup | [post-run teardown, retention policy] |

---

## 7. Entry Criteria

Testing begins when **all** of the following are true.

- [ ] Code builds clean in CI
- [ ] Unit tests pass
- [ ] Test environment provisioned and healthy
- [ ] Test data available and refreshed
- [ ] Required Test Cases drafted and approved (see section 13)
- [ ] Dependencies (services, integrations) available
- [ ] [other prerequisites specific to this release]

---

## 8. Exit Criteria

Testing is complete when **all** of the following are true.

- [ ] Every in-scope acceptance criterion is mapped to a passing Test Case
- [ ] Zero open Blocker / Critical defects
- [ ] All performance targets met
- [ ] Security review signed off (if applicable)
- [ ] Accessibility targets met (if applicable)
- [ ] UAT sign-off captured
- [ ] [other criteria specific to this release]

---

## 9. Resources & Roles

| Role | Person(s) | Responsibility |
|------|-----------|----------------|
| Test Lead | [Name] | TP ownership, sign-off, coordination |
| Tester(s) | [Names] | TC authoring, execution, reporting |
| Developer(s) | [Names] | Unit tests, defect triage, fixes |
| Reviewer | [Name] | Quality gates, code review |
| Product Owner | [Name] | UAT sign-off, scope decisions |
| SRE / Platform | [Name] | Test environments, observability |

---

## 10. Schedule / Milestones

| Milestone | Target Date | Owner | Status |
|-----------|-------------|-------|--------|
| Test Plan approved | [YYYY-MM-DD] | Test Lead | |
| Test environments ready | [YYYY-MM-DD] | Platform | |
| Test Cases drafted | [YYYY-MM-DD] | Tester | |
| Test execution start | [YYYY-MM-DD] | Tester | |
| UAT start | [YYYY-MM-DD] | Product Owner | |
| UAT complete | [YYYY-MM-DD] | Product Owner | |
| Release sign-off | [YYYY-MM-DD] | Test Lead | |

---

## 11. Risks & Mitigations

| # | Risk | Likelihood | Impact | Mitigation | Owner |
|---|------|------------|--------|------------|-------|
| 1 | [Risk description] | High / Med / Low | High / Med / Low | [Mitigation plan] | [Name] |
| 2 | [...] | | | | |

---

## 12. Deliverables

- [ ] This Test Plan (approved)
- [ ] Test Cases documents (linked in section 13)
- [ ] Test execution reports (per environment / per cycle)
- [ ] Defect list and triage notes
- [ ] Final test summary report
- [ ] Release sign-off document

---

## 13. Test Cases Index

| # | Test Cases Document | Feature / Component | Owner | Status |
|---|---------------------|---------------------|-------|--------|
| 1 | [Link to TC doc] | [feature] | [Tester name] | Drafted / Executing / Passed |
| 2 | [...] | | | |

---

## 14. Test Execution Summary

### Overall Status (updated each cycle)

- **Total Test Cases:** [Number]
- **Executed:** [Number]
- **Passed:** [Number]
- **Failed:** [Number]
- **Blocked:** [Number]
- **Not Run:** [Number]
- **Pass Rate:** [%]

### Cycles

| Cycle | Start | End | Tester | Environment | Pass / Fail / Blocked |
|-------|-------|-----|--------|-------------|-----------------------|
| 1 | [YYYY-MM-DD] | [YYYY-MM-DD] | [Name] | [Env] | [counts] |

### Critical Issues Found

1. **[Issue ID]** — [Brief description] — Severity: Critical / High
2. **[...]**

### Blockers

- [List any blockers preventing test execution]

---

## 15. References

- [RFCs informing this plan]
- [ADRs of architectural relevance]
- [Design Docs]
- [`.github/CONTRIBUTING.md` Testing section](https://github.com/cilerler/melis/blob/main/.github/CONTRIBUTING.md)
- [External standards: IEEE 829, ISO/IEC/IEEE 29119, ISTQB syllabus, regulatory requirements]

---

## 16. Sign-Off

| Name | Role | Date | Signature / Approval |
|------|------|------|----------------------|
| [Name] | Test Lead | [YYYY-MM-DD] | |
| [Name] | Product Owner | [YYYY-MM-DD] | |
| [Name] | Engineering Lead | [YYYY-MM-DD] | |
| [Name] | Compliance Officer (regulated only) | [YYYY-MM-DD] | |

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1 | [YYYY-MM-DD] | [Name] | Initial draft |
| 1.0 | [YYYY-MM-DD] | [Name] | First approved version |

---

**Template Version:** 1.0
**Last Updated:** April 2026
**Maintained By:** QA Team
