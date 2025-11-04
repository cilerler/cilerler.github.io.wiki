## Source Control

### Environments

| environment |  branch               |
| ----------- |  -------------------- |
| development |  local \| feature/*   |
| integration |  develop              |
| testing     |  qa                   |
| staging     |  preview              |
| production  |  main                 |

### Versioning

Given a version number MAJOR.MINOR.PATCH, increment the:
1. MAJOR version when you make incompatible API changes
2. MINOR version when you add functionality in a backward compatible manner
3. PATCH version when you make backward compatible bug fixes

Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

More details can be found [here](https://semver.org/).

### Git Branches

> ⚠️ Avoid large commits, and **DO NOT** change any code that is irrelevant to the current task!    
> 🎗️ _(Remember that your PR may get reverted; do not create unnecessary dependency.)_

#### Flow

| Name           | Convention (*)              | Branch off from  | Merge Type | Merge back into                             |
| :------------- | :-------------------------- | :--------------- | :--------- | :------------------------------------------ |
| main           |                             |                  |            |                                             |
| develop        |                             | main             | Normal     | release-*                                   |
| hotfix-*       | [A-Za-z0-9_]*               | main             | Normal     | main, then develop and then other branches  |
| support-*      | [A-Za-z0-9_]*               | main             |            | no merge back into anything                 |
| release-*      | [A-Za-z0-9_]*               | develop          | Normal     | main                                        |
| feature/*      | (issueNumber)-[A-Za-z0-9_]* | develop          | Squash     | develop                                     |
| bug/*          | (issueNumber)-[A-Za-z0-9_]* | develop          | Squash     | develop                                     |
| chore/*        | (issueNumber)-[A-Za-z0-9_]* | develop          | Squash     | develop                                     |
| refactor/*     | (issueNumber)-[A-Za-z0-9_]* | develop          | Squash     | develop                                     |
| docs/*         | (issueNumber)-[A-Za-z0-9_]* | develop          | Squash     | develop                                     |
| task/*         | (issueNumber)-[A-Za-z0-9_]* | develop          | Squash     | develop                                     |



## GitHub Project Tracking Setup

> [!TIP]
> You may copy the standard project board for your own use.
> 1. go to [BluePrint](https://github.com/orgs/OneDeveloperWay/projects)  
> 2. click on `...` next to `BluePrint`
> 3. click on `Make a copy`
> 4. change the `Owner` as your account
> 5. click on `Copy project`

### Fields

#### Type

```text
- 🎯 Initiative              : A high-level strategic goal or large-scale project
- 🚀 Epic                    : A large body of work for a major product component
- 🎁 Feature                 : A distinct, shippable product capability or service
- 💡 Story                   : A request, idea, or new functionality
- 🪲 Bug                     : An unexpected problem or behavior
- 🔬 Spike                   : A time-boxed research task to reduce uncertainty
- 🛠️ Enhancement             : An improvement to refactoring or technical debt
- ✔️ Task                    : A specific piece of work
```

#### Impact

```text
- 🗃️ Data                    : An item focused on data integrity, accuracy, or models
- 🧬 Functionality           : An item that adds new capabilities or fixes a broken one
- 🖱️ User Experience         : An item focused on usability, workflow, or intuitive interactions
- ⚖️ Performance & Stability : An item focused on speed, reliability, or system health
- 🎨 User Interface          : An item focused on visual styling, layout, or aesthetics
```

#### Value Area

```text
- 👷 Architecture            : Delivers internal value to the system or development team
- 🧑‍💼 Business                : Delivers direct value to the end-user or customer
```

#### Value

```text
- 🪨 Platinum                : (1) A critical, high-impact item that directly drives a primary business goal
- 🥇 Gold                    : (2) A high-value item that provides a significant return on investment (ROI) or customer value
- 🥈 Silver                  : (3) A standard item that provides clear, moderate value and improves the product
- 🥉 Bronze                  : (4) A low-value item, 'nice-to-have' improvement, or minor fix
```

#### Priority

```text
- 🔴 Urgent                  : (1) Production is down or work is blocked. This item must be fixed immediately
- 🟡 High                    : (2) A critical, high-value item that is a primary focus for the team
- 🟢 Medium                  : (3) A necessary item that provides value and should be addressed in the near future
- 🔵 Low                     : (4) A non-critical item or minor improvement that can be done when time allows
```

#### Effort

```text
- (1, 2, 3, 5, 8, 13, ...)   : Story points based on Fibonacci sequence to estimate complexity and effort
```

#### Status

```text
- 📥 New                     : A new request that has not been reviewed or processed
- 📝 Refining                : A status for items being reviewed and detailed by the product owner
- 🚦 Planning                : A status for items that are fully refined, estimated, and ready for a sprint
- ⏹️ On Hold                 : A status for items that are blocked by an external dependency or cannot be worked on
- 📌 Todo                    : A status for items that are committed to a sprint but not yet started
- 🏗️ In Progress             : A status for items that are being actively worked on by a developer
- 👓 In Review               : A status for items that are finished and waiting for a code review
- 🧪 In Test                 : A status for items that are undergoing Quality Assurance or User Acceptance Testing
- 🚚 Deploy                  : A status for items that are tested, approved, and ready to be merged to production
- 🏁 Done                    : A status for items that are verified and live in the production environment
```

#### Iteration

```text
- Sprint X                    : The date range for the sprint (e.g., Sprint 1: Jan 1 - Jan 14)
- Sprint Y                    : The date range for the sprint (e.g., Sprint 2: Jan 15 - Jan 28)
```

#### Area Path

```text
- ☁️ Infrastructure          : For work on the core platform, CI/CD, hosting
- 📈 Observability           : For work on monitoring, logging, tracing, and alerting
- 📦 Shared libraries        : For work on core libraries that are shared across multiple areas
```

#### Swimlane

```text
- 🔥 Expedite                : A high-priority lane for urgent, unplanned work (like production bugs) that must be addressed immediately
- ⭐ Focus                   : A lane for all items that are part of the current Sprint Goal. This is the team's primary commitment
```

> [!NOTE]
> The standard lane for all other work that was planned and committed to for the sprint.


### Views

<details>
  <summary><small>New</small></summary>

  - **Layout:** Board
  - **Visible Fields:** `Title`, `Type`, `Impact`, `Value Area`, `Value`, `Priority`, `Area Path`, `Parent issue`, `Sub-issues progress`, `Labels`
  - **Configuration:**
      - `Group by`: `Priority`, 
      - `Sort by`: `Priority` (ASC)
      - `Field sum`: `Count`
      - `Slice by`: `none`
  - **Filter:** `status:"📬 New"`

</details>

<details>
<summary><small>Product Backlog</small></summary>

- **Layout:** Table
- **Visible Fields:** `Title`, `Type`, `Impact`, `Value Area`, `Value`, `Priority`, `Area Path`, `Parent issue`, `Sub-issues progress`, `Labels`
- **Configuration:**
    - `Group by`: `none`
    - `Sort by`: `manual`
    - `Slice by`: `none`
- **Filter:** `no:status`

</details>

<details>
<summary><small>Product Backlog Refinement</small></summary>

- **Layout:** Table
- **Visible Fields:** `Title`, `Type`, `Impact`, `Value Area`, `Value`, `Priority`, `Area Path`, `Parent issue`, `Sub-issues progress`, `Effort`, `Milestone`, `Labels`
- **Configuration:**
    - `Group by`: `Milestone`
    - `Sort by`: `Priority` (ASC)
    - `Field sum`: `Count`
    - `Slice by`: `none`
- **Filter:** `type:Story,Bug,Spike,Enhancement status:"📝 Refining"`

</details>

<details>
<summary><small>Sprint Planning</small></summary>

- **Layout:** Table
- **Visible Fields:** `Title`, `Type`, `Impact`, `Value Area`, `Value`, `Priority`, `Area Path`, `Parent issue`, `Sub-issues progress`, `Effort`, `Milestone`, `Iteration`, `Assignees`, `Labels`
- **Configuration:**
    - `Group by`: `Milestone`
    - `Sort by`: `Iteration` (ASC), `Priority` (ASC)
    - `Field sum`: `Count`, `Effort`
    - `Slice by`: `none`
- **Filter:** `type:Story,Bug,Spike,Enhancement status:"🚦 Planning"`

</details>

<details>
<summary><small>Sprint Board</small></summary>

- **Layout:** Board
- **Visible Fields:** `Title`, `Type`, `Impact`, `Value Area`, `Value`, `Priority`, `Area Path`, `Parent issue`, `Sub-issues progress`, `Effort`, `Milestone`, `Iteration`, `Assignees`, `Reviewers`, `Linked pull requests`, `Labels`
- **Configuration:**
    - `Column by`: `Status`
    - `Swimlanes`: `Swimlane`
    - `Sort by`: `Priority` (ASC)
    - `Field sum`: `Count`, `Effort`
    - `Slice by`: `none`
- **Filter:** `type:Story,Bug,Spike,Enhancement -status:"📬 New","📝 Refining","🚦 Planning"`

</details>

<details>
<summary><small>Sprint Taskboard</small></summary>

- **Layout:** Board
- **Visible Fields:** `Title`, `Type`, `Impact`, `Value Area`, `Value`, `Priority`, `Area Path`, `Parent issue`, `Sub-issues progress`, `Milestone`, `Iteration`, `Assignees`, `Reviewers`, `Linked pull requests`, `Labels`
- **Configuration:**
    - `Column by`: `Status`
    - `Swimlanes`: `Swimlane`
    - `Sort by`: `Priority` (ASC)
    - `Field sum`: `Count`
    - `Slice by`: `none`
- **Filter:** `type:Task -status:"📬 New","📝 Refining","🚦 Planning"`

</details>

<details>
<summary><small>Sprint Review</small></summary>

- **Layout:** Table
- **Visible Fields:** `Title`, `Type`, `Impact`, `Value Area`, `Value`, `Priority`, `Area Path`, `Parent issue`, `Sub-issues progress`, `Milestone`, `Iteration`
- **Configuration:**
    - `Group by`: `Value`
    - `Sort by`: `Priority` (ASC)
    - `Field sum`: `Count`
    - `Slice by`: `none`
- **Filter:** `type:Story,Bug,Enhancement status:"🚚 Deploy","🏁 Done"`

</details>

<details>
<summary><small>Sprint Retrospective</small></summary>

- **Layout:** Table
- **Configuration:**
    - `Group by`: `none`
    - `Sort by`: `Iteration` (DESC)
    - `Slice by`: `none`
- **Visible Fields:** `Title`, `Iteration`
- **Filter:** `label:retrospective`

</details>

<details>
<summary><small>Product Roadmap</small></summary>

- **Layout:** Roadmap
- **Visible Fields:** `Title`, `Type`, `Impact`, `Value Area`, `Value`, `Priority`, `Area Path`, `Parent issue`, `Sub-issues progress`, `Milestone`, `Iteration`
- **Configuration:**
    - `Group by`: `none`
    - `Markers`: `Iteration and Milestone`
    - `Sort by`: `Value` (DESC), `Priority` (ASC)
    - `Dates`: `Iteration`
    - `Zoom level`: `Month`
    - `Slice by`: `none`
- **Filter:** `type:Initiative,Epic,Feature value-area:"🧑‍💼 Business" -status:"📬 New","📝 Refining"`

</details>


### Labels

<details>
<summary><small>Standard</small></summary>

```text
| Label                 | Description                                                               | Color   |
| --------------------- | ------------------------------------------------------------------------- | ------- |
| ===                   | ===                                                                       | ===     |
| good first issue      | Good for newcomers                                                        | #7057ff |
| help wanted           | Extra attention is needed                                                 | #008672 |
| invalid               | This doesn't seem right                                                   | #e4e669 |
```

</details>

<details>
<summary><small>Process Anti-Patterns</small></summary>

```text
| Label                 | Description                                                               | Color   |
| --------------------- | ------------------------------------------------------------------------- | ------- |
| ticket misuse         | Unclear or incomplete tickets.                                            | #d73a4a |
| premature involvement | Involving DEV before requirements are set                                 | #d73a4a |
| bug inflation         | Labeling non-bugs as "Bugs"                                               | #d73a4a |
| requirements churn    | Changing requirements or acceptance criteria mid-project                  | #d73a4a |
| scope creep           | Adding new issues to an existing ticket                                   | #d73a4a |
| retrospective         | Flagged for discussion in the next retrospective                          | #0075ca |
```

</details>

<details>
<summary><small>Investigation Outcomes</small></summary>

```text
| Label                 | Description                                                               | Color   |
| --------------------- | ------------------------------------------------------------------------- | ------- |
| can't reproduce       | Followed the repro steps but the problem does not appear                  | #d73a4a |
| by design             | Behavior matches the spec; no change needed                               | #e4e669 |
| external              | Root cause is outside our code (third-party service, OS bug, etc.)        | #d73a4a |
```

</details>

<details>
<summary><small>Closure Status</small></summary>

```text
| Label                 | Description                                                               | Color   |
| --------------------- | ------------------------------------------------------------------------- | ------- |
| deferred              | Pushed beyond the current iteration or release                            | #ffffff |
| cut                   | Dropped from the release to hit the deadline; may return to backlog later | #ffffff |
| merged                | Work folded into another story that now owns the scope                    | #ffffff |
| pivoted               | Direction changed; replaced by a new story with different goals           | #ffffff |
| out of scope          | Discovered in triage but does not belong in this product or release       | #ffffff |
| won't do              | Product owner explicitly decided not to pursue this work                  | #ffffff |
| canceled              | Task no longer needed                                                     | #ffffff |
| obsolete              | Feature or code path was removed; bug no longer relevant                  | #ffffff |
```

</details>

### Linking

```
{link-type} {repositorOwner}/{repositoryName}#{issueNumber}
```

##### Types

- is blocked by
- blocks
- is duplicated by
- duplicates

<details>
<summary><small>Custom Link Types</small></summary>

- is cloned by
- clones
- has to be finished together
- has to be done after
- has to be done before
- start is earliest end of
- earliest end is start of
- has to be started together
- split from
- split to
- added to idea
- is idea for
- is implemented by
- implements
- merged into
- merged from
- is caused by
- causes
- relates to

</details>


## Project Management Triangle

<!-- [![](wiki/images/project-management-triangle.jpg)](https://asana.com/resources/project-management-triangle) -->
<a href="https://asana.com/resources/project-management-triangle" rel="nofollow"><img src="../wiki/images/project-management-triangle.jpg" alt="project-management-triangle" width="330"></a>

## 5W1H

<!-- ![](wiki/images/5w1h.jpg) -->
<img src="../wiki/images/5w1h.jpg" alt="5w1h" width="330">

## Structured Problem Solving

<!-- ![](wiki/images/structured-problem-solving.png) -->
<img src="../wiki/images/structured-problem-solving.png" alt="structured-problem-solving" width="330">

## SWOT

<a href="https://en.wikipedia.org/wiki/SWOT_analysis" rel="nofollow"><img src="../wiki/images/SWOT_en.svg" alt="swot" width="330"></a>

## Argument Map Components

<!-- [![](wiki/images/argument-map-components.png)](https://en.wikipedia.org/wiki/Argument_map) -->
<a href="https://en.wikipedia.org/wiki/Argument_map" rel="nofollow"><img src="../wiki/images/argument-map-components.png" alt="argument-map-components" width="566"></a>


## [The Pomodoro Technique](https://pomofocus.io/)

<!-- [![](wiki/images/the-pomodoro-technique.png)](https://sketchplanations.com/the-pomodoro-technique) -->
<a href="https://sketchplanations.com/the-pomodoro-technique" rel="nofollow"><img src="../wiki/images/the-pomodoro-technique.png" alt="the-pomodoro-technique" width="566"></a>

