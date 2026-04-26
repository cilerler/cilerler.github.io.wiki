## DORA Core Model

The DORA (DevOps Research and Assessment) framework identifies the capabilities that drive software delivery performance and organizational outcomes.

[![DORA Core Model](../wiki/images/dora-core-v2.1.0-detail.png)](https://dora.dev/research)

---

## DAMA-DMBOK

The DAMA-DMBOK (Data Management Body of Knowledge, 2nd ed., DAMA International) is the industry reference for data governance — covering data architecture, modeling, master/reference data, data quality, metadata management, integration, and warehousing.

[![DORA Core Model](https://dama.org/wp-content/uploads/sites/2326/2025/06/Figure-5-The-DAMA-Wheel-Dark-Option.png)](https://www.dama.org/cpages/body-of-knowledge)

---

## Diátaxis

Diátaxis is the documentation framework that classifies technical writing into four distinct quadrants by audience need: **Tutorial** (learning-oriented), **How-to** (task-oriented), **Reference** (information-oriented), and **Explanation** (understanding-oriented). Each quadrant has its own shape, audience, and writing style — and conflating them produces docs that serve no one well.

[![Diátaxis Quadrants](https://diataxis.fr/_images/diataxis.png)](https://diataxis.fr/)

---

## Scrum Ceremonies & Realistic Available Developer Time

A standard two-week sprint provides 80 working hours per developer. However, several fixed time commitments must be deducted to calculate realistic availability:

- **Organization Overheads**  
  Approximately 2 hours per sprint for general meetings and mandatory trainings (e.g., HR sessions or company-wide meetings).
- **Sprint Ceremonies**  
  About 18 hours per two-week sprint, allocated as follows:
    - **Sprint Planning**  
      Up to 4 hours (2 hours per week of sprint length)
    - **Daily Scrum**  
      15 minutes daily, totaling 2.5 hours per two-week sprint (10 working days)
    - **Sprint Review**  
      Up to 2 hours (1 hour per week)
    - **Sprint Retrospective**  
      Up to 1.5 hours (45 minutes per week)
    - **Product Backlog Refinement**  
      Up to 10% of total capacity (~8 hours per developer)

After these deductions, developers are left with roughly 60 effective working hours per sprint. To maintain product health, it's recommended to reserve 20% of this time (~12 hours) for handling technical debt. This results in about 48 hours per sprint available for new feature development and bug fixing per developer.

### Lifecycle

[![](../wiki/images/agile-scrum-lifecycle-diagram.png)](https://docs.microsoft.com/en-us/devops/plan/what-is-scrum)

## Teams

[![](../wiki/images/P1.jpg)](https://www.pmi.org/learning/library/product-ownership-team-sport-9323)

## 5W1H Work Item Mapping

| 5W1H | Description | Work Item Example |
| --- | --- | --- |
| Why *(The Goal)* | Strategic, product, and capability reason for the work | `Initiative` → `Epic` → `Feature` |
| What *(The Value)* | The specific piece of value to be delivered or the work to be done | `Story` / `Bug` / `Spike` / `Enhancement` |
| How *(The Plan)* | How the team will technically implement the "What." | `Task` |
| When *(The Time)* | The timebox for delivery | `Iteration` |
| Who *(The Person)* | The person responsible for the work | `Assigned To` |
| Where *(The Area)* | The product area or component structure related to the work | `Area Path` |

## Story Template

```markdown
As a `[type of user]`,  
I want `[an action or goal]`  
so that `[a benefit or value]`

### Acceptance Criteria:
1. ...
```


## Effort Estimation Factors

- **Hours**  
The developer's best estimate of the focused, hands-on time needed to complete the story. This includes tasks such as coding, debugging, minor design discussions, environment setup, documentation, and other related activities, assuming ideal conditions (no interruptions, clear requirements, and the necessary skills already in place).

- **Complexity**  
The inherent difficulty of the task, considering factors like logic depth, number of components involved, unfamiliar technologies, and the overall learning curve.

- **Risk**  
The level of uncertainty surrounding the work, including unclear requirements, unstable dependencies (e.g., APIs or services), potential technical surprises, and reliance on other teams or systems.

```math
Fibonacci Numbers = 1, 1, 2, 3, 5, 8, 13, ...
```
```math
Effort = MapToClosestFibonacci (Hours * Complexity * Risk)
```

## P1 Definition

A P1 incident is the highest level of severity that indicates a system-wide failure, data loss, or critical risk requiring immediate, around-the-clock response and resolution. It affects a large portion of users or business operations and demands the highest priority for triage, escalation, and fix.

- **Security Breach or Major Vulnerabilit**
A confirmed or actively exploited security vulnerability that puts data, systems, or user privacy at high risk, requiring immediate containment and remediation.

- **Widespread Outage**
Multiple users are completely unable to access or use the system, and the issue is not caused by their local environment (e.g., same physical location, ISP, etc).

- **Active Data Corruption**
There is ongoing data corruption, and continuing without intervention will result in additional data loss or irreversible damage to business-critical data.

- **Critical Business Impact**
A core business function is completely down or severely impacted, preventing the company or its customers from conducting essential operations (e.g., transactions, orders, logins, or communications).

- **Regulatory or Compliance Violation**
A system issue that puts the organization at risk of violating legal, regulatory, or contractual obligations, particularly around data handling or availability.

- **Reputational Risk**
The incident is already or likely to become publicly visible (e.g., social media complaints, press coverage, customer escalation), potentially damaging the company’s brand.

## Execution Principles

> [!TIP]
> Agile isn't **cowboy coding**. It is not a license for improvisation. It's a disciplined framework, not a free-for-all approach to "figuring things out later."

- **Scrum Discipline**  
  The Scrum Master protects the team and ensures strict adherence to Scrum roles, ceremonies, and artifacts, no compromises.
- **Backlog Authority**  
  The Product Owner has the final say on the backlog's content and priority. Their decisions guide what gets built and when.
- **Planning Point Allocation**  
  Assign story points not only to Stories but also to Bugs, Spikes and Enhancements to reflect their planning and capacity impact.
- **Sprint-Bound Work** `Story`, `Bug`, `Spike`, `Enhancement`, and `Task` items must be completed within a single sprint.
- **Single Developer Ownership**  
  Every story must be independently deliverable by a single developer, no shared ownership or parallel effort.
- **Definition of Done (DoD) Reinforcement**  
  Delivery isn't complete until the code is clean, tested, maintainable, and meets all quality and acceptance criteria.
- **Technical Debt Visibility**  
  The Development Team drives the issue by making the impact of technical debt undeniable and quantifiable, continuously educating the Product Owner, and integrating quality into the "Definition of Done".
- **Velocity Measurement**  
  Track two types of velocity, product velocity for Stories, and engineering velocity for all work items, including Bugs, Spikes and Enhacements.

## Common Pitfalls and Anti-Patterns in Software Development

### Ticket Misuse

Creating or updating tickets without objectives, reproduction steps, acceptance criteria, business context, full-window screenshots, meaningful updates, or correct labels misguides priorities, fuels confusion, and sparks endless back-and-forth.

> [!TIP]
> A well-written ticket should include all necessary information so a developer can pick it up and finish it without asking questions, even at 3 AM.

### Premature Involvement

Involving DEV when the PRODUCT team has not reached consensus.

### Bug Inflation

Labeling most of the issues as a "BUG". There are better categories (FEATURE, OPTIMIZATION, ENHANCEMENT, TASK). "BUG" should be reserved for actual coding errors caused by developer mistakes, reflecting work quality.

### Requirements Churn

Changing requirements or acceptance criteria mid-project. Once work begins, changes shouldn't be allowed, new features or tweaks should wait until the end and shouldn't affect the original timeline.

### Scope Creep

Mixing new issues into the same ticket. If a ticket is for one problem, any new (related or unrelated) issue belongs in a new ticket.

### Context Switching

Rapidly shifting focus between multiple tasks or tickets. Once a sprint begins, unless there's a production failure, new tasks should wait until the next sprint.

### Ignoring Technical Debt

Avoiding necessary refactors leads to accumulating issues that become costlier to fix later.

> 💡 If a bug is a flat tire, technical debt is driving on bald tires. You can still go for now, but eventually it's going to cost more than just new tires.

Technical debt is not bug fixing or feature development. It's the cost of shortcuts taken in the system's foundation that slow us down over time. Fixing bugs is fixing what's broken. Paying down tech debt is investing in doing things right so we stop breaking stuff or wasting time later.

#### What Technical Debt Is:

Technical debt refers to the intentional or unintentional compromises in code quality, architecture, or tooling, usually made to meet a deadline or deliver faster. This includes:

- Skipping best practices (e.g., not using dependency injection or SOLID principles)
- Using outdated or unsupported libraries
- Avoiding patterns that would make the system more extensible or testable
- Hardcoded configs or quick fixes instead of generalized solutions
- Not automating tests or CI/CD properly
- Poor observability setups (e.g., missing telemetry or structured logging)

It's fundamentally about the internal structure and maintainability of the system, not its behavior or functionality as perceived by the end user.

#### What Technical Debt Is Not:

- **Bugs:** If a feature doesn't work as expected, that's a bug. It's not debt, it's a defect.
- **Feature gaps:** Missing functionality is a roadmap or product issue, not debt.
- **Infrastructure issues:** Downtime or slowness due to infra config or capacity limits are usually ops problems, not tech debt (unless caused by code-level shortcuts).
  
![](../wiki/images/technical-debt.png)


## Roles

[![](../wiki/images/scrum-roles.gif)](https://resources.scrumalliance.org/Article/scrum-roles-demystified/)


## Values

[![](../wiki/images/scrum-values.png)](https://www.scrum.org/resources/what-is-scrum/)


## Agile Subway Map

[![](../wiki/images/agile-subway-map.png)](https://www.agilealliance.org/agile101/subway-map-to-agile-practices/)


## Midnight Sailboat Retrospective Template
[![](../wiki/images/Midnight-Sailboat-Retrospective-Template.png)](https://www.lucieagolini.com/work/sailboat-retrospective-miro-template)

