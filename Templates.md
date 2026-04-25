## Documentation Templates

| Document Type                                                    | Focus                    | When to Use                                                        | Audience                     | Created By                       | Reviewed/Approved By              |
| ---------------------------------------------------------------- | ------------------------ | ------------------------------------------------------------------ | ---------------------------- | -------------------------------- | --------------------------------- |
| [Business Case](../wiki/Templates-(BC))                          | Justifying an initiative | To secure support, funding, or prioritization                      | Leadership, Product, Finance | PM, Product Lead, Architect      | Leadership, Finance, Stakeholders |
| [Business Case Financial Model](../wiki/Templates-(BCFM))        | Financial justification  | To evaluate the financial impact of a project                      | Leadership, Finance          | PM, Product Lead                 | Leadership, Finance, Stakeholders |
| [Business Glossary Definitions](../wiki/Templates-(BGD))         | Shared terminology       | To define key business and technical terms used across teams       | Entire organization          | Product, Data, or Domain Experts | Product Owners, Data Governance   |
| [Data Dictionary Catalog](../wiki/Templates-(DDC))               | Data structure metadata  | To define schema, fields, data types, and data governance elements | Engineers, Analysts, DBAs    | Data Engineers, DBAs             | Data Governance, Tech Leads       |
| [Tech Stack Overview](../wiki/Templates-(TSO))                   | System tech inventory    | To document current technologies                                   | Devs, ops, architects        | Engineer, Tech Lead              | New team members, Auditors        |
| [Request for Comments](../wiki/Templates-(RFC))                  | Proposed change          | Before implementing big changes                                    | Whole engineering org        | Engineer, Tech Lead              | Peers, Tech Leads, Architects     |
| [Architectural Decision Record](../wiki/Templates-(ADR))         | Architecture decisions   | When making or changing architecture                               | Devs, architects             | Tech Lead, Architect             | Architects, Senior Devs           |
| [Tech Spec Design Doc](../wiki/Templates-(DD))                   | Implementation plan      | Before coding complex features                                     | Devs, PMs, architects        | Engineer, Tech Lead              | Dev Team, Product, QA             |
| [Project Status Update](../wiki/Templates-(PSU))                 | Project progress         | Regular reporting to stakeholders                                  | Stakeholders, Project Team   | Project Manager                  | Project Sponsor, Leadership       |
| [Project Retrospective](../wiki/Templates-(PR))                  | Project reflection       | At project end, to capture outcomes and lessons                    | Leadership, Project Team     | PM, Team Lead                    | Project Sponsor, Leadership       |
| [Test Plan](../wiki/Templates-(TP))                              | Test strategy            | Cross-feature, release, or project-level test strategy; required in regulated contexts | QA, Devs, Product, Compliance | Test Lead, Senior Tester        | QA Lead, Product Owner, Engineering Lead |
| [Test Cases](../wiki/Templates-(TC))                             | Test documentation       | To document and track test scenarios and quality assurance         | QA, Devs, Product            | QA Engineer, Developer           | QA Lead, Product Owner            |
| [Run-book](../wiki/Templates-(RB))                               | Operational procedures   | For handling systems & failures                                    | SREs, on-call, ops           | SRE, DevOps, Service Owner       | Platform, On-call Engineers       |
| [Standard Operating Procedure](../wiki/Templates-(SOP))          | Repetitive tasks         | For compliance and consistency                                     | Support, DevOps              | DevOps, SRE                      | Team Lead, Compliance             |
| [Post Incident Review (aka Postmortem)](../wiki/Templates-(PIR)) | Incident analysis        | After failures                                                     | SREs, leadership             | On-call Engineer, SRE            | SRE Lead, Engineering Manager     |
| [Technical Handover & Takeover](../wiki/Templates-(THT))         | Knowledge transfer       | When transferring ownership or onboarding new engineers            | Engineers, Maintainers       | Authoring Engineer               | Receiving Team Lead, Architect    |
| [Brag Document](../wiki/Templates-(BD))                          | Self-assessment          | Before reviews or promo cycles                                     | Manager, self                | Individual Contributor           | Manager                           |
| [Performance Improvement Plan](../wiki/Templates-(PIP))          | Performance correction   | When an employee's performance needs formal guidance               | Individual Contributor, HR   | Manager, HR                      | HR, Department Head               |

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



## Tutorial Video Script Template

Use this template to script clear, structured tutorial videos with defined goals, key steps, narration, and expected learner outcomes.

<sub>[![](../wiki/images/TechSmith-Tutorial_Video_Script_Template.png)](../wiki/images/TechSmith-Tutorial_Video_Script_Template.png)</sub>


## Proprietary Internal Software License Notice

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

## Proprietary Software License Notice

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
