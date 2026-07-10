## Documentation Templates

> Templates group into lifecycle phases. The flow below is the *default* path — each project picks the subset that fits.

## Lifecycle Phases

### Phase 1 — Discovery / Inception

GitHub issue (intake — not a template). Lives in the issue tracker, *not* the repo. Only graduates to a doc if it becomes a project.

### Phase 2 — Justification & Approval

- [Business Case](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/business-case.md) — scales with project size: light usage covers project-brief intake (problem + reasons + scope + risks); heavy usage adds full investment justification.
- [Business Case Financial Model](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/business-case-financial-model.md) — produced only when financial analysis is material enough to warrant its own document.

### Phase 3 — Knowledge Transfer (in)

- [Takeover](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/takeover-handover.md) — receiving party fills in this template when inheriting an existing system or project. Same template as Phase 9 Handover (different perspective).

### Phase 4 — Decide & Design

- [Request for Comments (RFC)](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/request-for-comments.md) → [Architecture Decision Record (ADR)](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/architecture-decision-record.md) → [Design Doc (aka Tech Spec)](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/design-doc.md)

RFC, ADR, and Design Doc are not strictly linear. ADRs can crystallize during RFC, during Design Doc work, or after-the-fact during Implementation when an emergent decision needs capture.

### Phase 5 — Build Contract

- [Test Plan](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/test-plan.md) — project-level, optional; runs **parallel to the Design Doc** because it depends on architecture choices to define environments and integration strategy. Required in regulated contexts (FDA, IEC 62304, ISO 13485, ISO 26262).
- [Test Cases](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/test-cases.md) — per-feature, derived from the Planner's *acceptance criteria* (not from the Design Doc); drafted **pre-code** as the build contract. Can come before or after the DD depending on whether the design surfaces new edge cases.

### Phase 6 — Implementation

Code gated by Test Cases. No template.

### Phase 7 — Operate

- [Runbook](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/runbook.md) — living document for handling systems and failures.
- [Standard Operating Procedure](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/standard-operating-procedure.md) — repeatable procedures for compliance and consistency.

### Phase 8 — Report Progress

- [Project Status Update](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/project-status-update.md) — recurring stakeholder reporting.

### Phase 9 — Closure

- [Handover](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/takeover-handover.md) — outgoing party fills in this template when transferring out ownership at project closure or role change. Same template as Phase 3 Takeover (different perspective).
- [Project Retrospective](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/retrospective.md) — outcomes and lessons captured at project end.

### Phase 10 — Always-Living Reference

These three docs are *never closed*, but their update triggers differ:

- [Tech Stack Overview](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/tech-stack-overview.md) — updated when an ADR changes a tech choice (new framework, swapped database, new observability stack, etc.).
- [Architecture Overview](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/architecture-overview.md) — updated when system behavior or structure shifts. The Diátaxis *Explanation* doc — describes how an existing system, module, component, or area works for someone with zero prior context. **Scope is flexible** — multiple per repo: one for the whole app, others for specific sub-systems or areas of complexity.
- [Data Dictionary](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/data-dictionary.md) — updated on any schema change (new table, new field, type change, removal). No ADR required; a migration is enough.
- [Business Glossary](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/business-glossary.md) — updated whenever new terminology enters the domain or an existing term's meaning shifts. No ADR or migration required.

### Orthogonal Flow A — Incident (any time, system-lifetime)

- [Post Incident Review (aka Postmortem)](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/post-incident-review.md) — **system-lifetime**, not project-bound. Accumulates against the running system over its whole life; a project can close while PIRs continue.

### Orthogonal Flow B — People & Recruiting (not in repo)

HR-adjacent docs. **None of these live in the repo** — they are personal or HR artifacts. Templates are linked below for use when needed.

- [Role Brief](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/role-brief.md) — tech-team intake brief handed to HR / recruiting when opening a requisition. HR translates it into the public job posting (with compensation, benefits, EEO statement, application process).
- [Brag Document](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/brag-document.md) — personal artifact for performance reviews and promotion cycles.
- [Performance Improvement Plan](https://github.com/cilerler/lillian/blob/main/.github/skills/documentation-generator/templates/performance-improvement-plan.md) — HR artifact for formal performance guidance.

None of these participate in the project lifecycle.

---

## Idea Napkin

Use this canvas to clarify what you are building, why it matters, and what outcome you expect. It is a fast validation tool for the core problem, proposed solution, and expected impact.

[![](../wiki/images/Idea-Napkin.png)](../wiki/images/Idea-Napkin.png)

<sub>Nono Weinzierl Product Expert – UX & Research @ Orbit http://www.orbitdigital.de/</sub>


## Insight Canvas

Use this canvas to capture user research signals such as pains, motivations, quotes, and behaviors. It helps transform observations into actionable product insights.

[![](../wiki/images/Insight-Canvas.png)](../wiki/images/Insight-Canvas.png)

<sub>Nono Weinzierl Product Expert – UX & Research @ Orbit http://www.orbitdigital.de/</sub>

## Business Model Canvas

Use this canvas to map how the idea creates, delivers, and captures value. It aligns customer segments, value propositions, channels, costs, and revenue streams in one view.

<sub>[![](../wiki/images/business_model_canvas_poster.png)](../wiki/images/business_model_canvas_poster.png)</sub>


## Product Storyboard

Use this storyboard to visualize the end-to-end user journey from first touchpoint to final value. It helps teams design meaningful moments, not just isolated features.

[![](../wiki/images/Product-Storyboard.png)](../wiki/images/Product-Storyboard.png)

<sub>Nono Weinzierl Product Expert – UX & Research @ Orbit http://www.orbitdigital.de/</sub>

## Project Canvas

Use this canvas to translate strategy into execution by defining milestones, owners, resources, risks, and success criteria. It is the planning bridge between product vision and delivery.

<sub>[![](../wiki/images/project-canvas.png)](../wiki/images/project-canvas.png)</sub>


## The Canvas Journey - From Problem to Product

| Order | Canvas | Purpose | Article Description |
| ----- | ------ | ------- | ------------------- |
| 1 | Idea Napkin | What are we building and why? | A one-page litmus test for your idea. It forces you to articulate the problem, solution, and benefits in a single view - with a brutal honesty check via the Importance/Effort/Impact scoring at the bottom. If you cannot fill this out clearly, you are not ready to build. |
| 2 | Insight Canvas | Who are we building for and what do they actually feel? | A deep-dive into your target user's world. Raw quotes, observed pains, desired gains - captured without interpretation first, then synthesized into key insights. This is where empathy meets data. Every feature decision traces back to something on this canvas. |
| 3 | Business Model Canvas | How does this become a business? | The classic Osterwalder framework adapted for your idea. Partners, activities, value propositions, customer segments, channels, revenue streams - all on one page. This is where cool idea becomes viable business. If the Revenue Streams box is thin, go back to canvas #2. |
| 4 | Product Storyboard | What does the user experience feel like? | A scene-by-scene walkthrough of how a real user encounters, uses, and benefits from your product. START -> scene -> END. This bridges the gap between abstract strategy (canvases 1-3) and concrete UX. It forces you to think in moments, not features. |
| 5 | Project Canvas | How do we execute this? | The operational reality check. Milestones, deliverables, success criteria, team, resources, risks - all mapped against the vision. This is the last canvas because it needs everything above as input. It turns vision into a plan with dates and accountability. |

The flow is: Idea -> User -> Business -> Experience -> Execution

- You cannot understand the user (#2) until you know what you are solving (#1).
- You cannot model the business (#3) until you understand the user's pains and gains (#2).
- You cannot storyboard the experience (#4) until you know the value propositions and channels (#3).
- You cannot plan execution (#5) until you have validated the experience makes sense (#4).

Each canvas answers a question that the next canvas assumes is already answered. Skip one and the downstream canvases have blind spots.

---

## Tutorial Video Script Template

Use this template to script clear, structured tutorial videos with defined goals, key steps, narration, and expected learner outcomes.

<sub>[![](../wiki/images/TechSmith-Tutorial_Video_Script_Template.png)](../wiki/images/TechSmith-Tutorial_Video_Script_Template.png)</sub>

---

## License Templates

### Proprietary Internal Software License Notice

© MyCompany. All rights reserved.

This software, including all source code and related documentation (the "Software"), is proprietary and confidential information of MyCompany.

**TERMS OF USE:**
Access to and use of this Software is strictly limited to authorized employees and contractors of MyCompany and is governed by your **Employment Agreement**, **Contractor Agreement**, and/or **Non-Disclosure Agreement (NDA)** with MyCompany.

By accessing, copying, or using the Software, you acknowledge and agree that:
1.  All intellectual property rights in the Software are and shall remain the exclusive property of MyCompany.
2.  Unauthorized copying, distribution, or use of this Software is strictly prohibited and may result in immediate termination and severe civil and criminal penalties.
3.  You shall not attempt to reverse engineer, decompile, or otherwise discover the source code structure of any executable or binary parts of the Software.

**DISCLAIMER OF WARRANTY:**
THE SOFTWARE IS PROVIDED "AS IS," WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NONINFRINGEMENT. IN NO EVENT SHALL MYCOMPANY BE LIABLE FOR ANY CLAIM, DAMAGES, OR OTHER LIABILITY.

### Proprietary Software License Notice

© 2026 MyCompany All rights reserved.

This software, including all source code and related documentation (the "Software"), is the proprietary and confidential information of MyCompany

**TERMS OF USE:**
Access to and use of this Software is strictly limited to authorized employees, contractors, and licensees of MyCompany. Use is governed by your specific **Employment Agreement**, **Contractor Agreement**, **License Agreement**, and/or **Non-Disclosure Agreement (NDA)** with MyCompany.

**INTELLECTUAL PROPERTY:**
All rights, title, and interest in and to the Software are the exclusive property of MyCompany. Unauthorized copying, distribution, or use is prohibited and may result in civil and criminal penalties.

**RESTRICTIONS:**
You shall not attempt to reverse engineer, decompile, or otherwise discover the source code structure of the Software.

**DISCLAIMER & LIMITATION OF LIABILITY:**
THE SOFTWARE IS PROVIDED "AS IS" WITHOUT WARRANTY. IN NO EVENT SHALL MYCOMPANY BE LIABLE FOR DAMAGES EXCEEDING THE TOTAL FEES PAID BY YOU FOR THE SOFTWARE. THIS AGREEMENT IS GOVERNED BY THE LAWS OF THE STATE OF FLORIDA.
