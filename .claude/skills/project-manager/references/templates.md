# Templates Library

## CLAUDE.md Template

```markdown
# [Project Name]

## Overview
- Type: [Web App / CLI Tool / Desktop App / Game / Library]
- Tech Stack: [language + framework + database]
- Current Phase: Requirements Analysis
- One-liner: [what the project does, what problem it solves]

## Architecture Decision Records
(Full details in docs/adr/)
- ADR-0001: [Decision title] — [one-line summary]

## Module Status
| Module | Status | Key File Paths |
|--------|--------|----------------|
| [module name] | [done/in-progress/not-started/blocked] | [paths] |

## Known Constraints & Pitfalls
- [constraint/pitfall] — Expires: [when it can be removed or must be re-evaluated]
- [constraint/pitfall] — Expires: [when it can be removed or must be re-evaluated]

## Active Tasks
1. [task name] — [status] — [feature branch] — [next step]
2. [task name] — [status] — [feature branch] — [next step]
```

---

## PROGRESS.md Template

```markdown
# Progress — [Project Name]

> Updated: YYYY-MM-DD | Current Phase: [requirements/design/development/testing/deployment]

## Requirements [ ]
- [ ] Competitive research (if needed)
- [ ] User stories
- [ ] Acceptance criteria
- [ ] Prioritization
- [ ] Edge case analysis
- [ ] Compliance audit (if needed)

## Design [ ]
- [ ] Tech selection
- [ ] Architecture design (C4)
- [ ] Database schema
- [ ] API contract
- [ ] Component tree (frontend projects)
- [ ] Routing design

## Development [ ]
### [Module A] [ ]
- [ ] [sub-task 1]
- [ ] [sub-task 2]

## Testing [ ]
- [ ] Test plan
- [ ] Unit tests
- [ ] Integration tests
- [ ] E2E tests
- [ ] Edge case tests
- [ ] Performance tests
- [ ] Security scan
- [ ] Accessibility check

## Deployment [ ]
- [ ] Infrastructure as Code
- [ ] Dockerization
- [ ] CI/CD pipeline
- [ ] Monitoring & alerts
- [ ] Release runbook

## Backlog / TODO
- [ ] [item] — Source: [task name] — Priority: [high/medium/low]
```

Status markers: `[ ]` todo | `[~]` in-progress | `[x]` done | `[!]` blocked

---

## ADR Template

File path: `docs/adr/NNNN-short-description.md`

```markdown
# ADR-NNNN: [Decision Title]

## Date
YYYY-MM-DD

## Status
[Proposed / Accepted / Deprecated / Superseded by ADR-XXXX]

## Context
[Why does this decision need to be made? What's the background?]

## Decision
[What we decided to do]

## Options Considered
1. **Option A** — Description / Pros / Cons
2. **Option B** — Description / Pros / Cons
3. **Option C** — Description / Pros / Cons

## Trade-offs
[Compromises and risks introduced by this decision]

## Related
[Related ADRs, Issues, PR numbers]
```

---

## Sub-Agent Input Package Template

```
## Task: [short task name]
## Phase: [requirements/design/development/testing/deployment]
## Module: [module name]

### Task Description
[What to do, in one sentence. Add background and rationale if needed.]

### Context Files
Here are the files you need for this task. Ignore files not listed here:

**File: [path]**
[paste full content or relevant excerpt]

**File: [path]**
[paste full content or relevant excerpt]

### Constraints
- Do not modify: [files/functions/configs/interfaces that are off-limits]
- Must follow: [code conventions, naming rules, API contracts]
- Watch out for: [known pitfalls, tricky areas]

### Acceptance Criteria
- [ ] [verifiable criterion 1]
- [ ] [verifiable criterion 2]
- [ ] [verifiable criterion 3]

### Output Requirements
Append this structured report at the end of your response (together with your code):

## Task Result: [task name]
- What was done: [one sentence summarizing actual work completed]
- Files changed: [list of file paths]
- Decisions made: [new decisions made during this task, or "None"]
- Remaining issues: [unfinished/deferred items with reason and expiration. Or "None"]
- Notes for next developer: [implicit constraints, caveats, gotchas. Or "None"]
```

---

## Commit Message Templates

```
feat(<scope>): <what was added>        # New feature
fix(<scope>): <what was fixed>         # Bug fix
chore: <what was done>                 # Non-code change
docs: <what was documented>            # Documentation
test(<scope>): <what was tested>       # Tests
refactor(<scope>): <what changed>      # Refactoring (no behavior change)
```

Examples:
- `feat(auth): implement user registration endpoint`
- `fix(api): handle empty array returning 500`
- `chore: initialize project structure`

---

## Human Confirmation Template

```
## [Phase Name] Complete — Awaiting Confirmation

### Completed
- [item 1]
- [item 2]

### Key Decisions
- [Decision 1] → See ADR-NNNN
- [Decision 2] → See ADR-NNNN

### Next Steps
Entering [next phase] phase:
1. [sub-task 1]
2. [sub-task 2]
3. [sub-task 3]

### Your Confirmation Needed
Do you approve the decisions above? Proceed to next phase?
```

---

## Node Review Template

Used after every development sub-task. Present this to the human for sign-off before merging.

```
## Node Complete: [task name] — Awaiting Review

### What Changed
[1-2 sentence summary of what was implemented]

### Commits
[paste the output of: git log develop..feature/<branch> --oneline]

### Testing Checklist: [task name]

#### Happy Path
- [ ] [specific action to verify the main flow works]
- [ ] [specific action to verify the main flow works]

#### Edge Cases
- [ ] [specific edge case to test — null/empty/boundary values]
- [ ] [specific edge case to test]

#### Integration
- [ ] [specific integration point to verify]
- [ ] [specific integration point to verify]

#### Error Handling
- [ ] [specific error scenario to trigger]
- [ ] [specific error scenario to trigger]

#### Regression Spot-Check
- [ ] [existing feature that might be affected]
- [ ] [existing feature that might be affected]

#### Code Quality
- [ ] Commits are fine-grained and tell a clear story
- [ ] No dead code, debug prints, or orphaned TODO markers
- [ ] Naming is clear and consistent with project conventions

### How to Verify
[Commands to run, URLs to visit, or specific steps to reproduce]

---
Please review. Reply with:
- "Approved" or "LGTM" → merge and continue
- Specific issues → will document, rework, and resubmit
```

---

## Lessons Learned Template

File: `docs/lessons-learned.md`. Append a new entry after each human rejection.

```markdown
# Lessons Learned

## LL-001: [Mistake summary]
- **Date**: YYYY-MM-DD
- **Task**: [task name]
- **What went wrong**: [description of the issue]
- **Root cause**: [why it happened — process gap, missing constraint, ambiguity]
- **Prevention**: [how to avoid in future — constraint added, checklist updated, etc.]

## LL-002: [Mistake summary]
...
```

---

## Development Log Template

File: `docs/development-log.md`. Created during project initialization. Every agent — main and sub — writes timestamped entries here. This is the shared chronological narrative of the entire project.

### File Initialization Template

```markdown
# Development Log — [Project Name]

> Started: YYYY-MM-DD
> This log is the shared chronological record of all agent activity.
> Main agent and sub-agents both write entries here.

---

## YYYY-MM-DD
```

Append a new `## YYYY-MM-DD` heading at the start of each day.

### Main Agent Entry Formats

**Phase transition:**
```
### HH:MM | Main | Phase Transition
- [Old Phase] → [New Phase]
- Completed: [key deliverables from the completed phase]
- Next: [what starts now]
```

**Task dispatch:**
```
### HH:MM | Main | Task Dispatch
- Task: [task name] | Phase: [phase] | Module: [module]
- Agent: [Explore / Plan / general-purpose]
- Branch: feature/<module>-<task-slug>
```

**Node review — approved:**
```
### HH:MM | Main | Review Approved
- Task: [task name] | Branch: feature/<module>-<task-slug>
- Result: Approved. Merged to develop.
```

**Node review — rejected:**
```
### HH:MM | Main | Review Rejected
- Task: [task name] | Branch: feature/<module>-<task-slug>
- Issues: [summary of what human flagged]
- Action: Documented as LL-XXX. Re-dispatching with corrected constraints.
```

**Git operation:**
```
### HH:MM | Main | Git
- [merge / tag / branch delete]: [details]
```

**Exception / escalation:**
```
### HH:MM | Main | Exception
- Issue: [what happened]
- Resolution: [how it was handled]
```

### Sub-Agent Entry Format

The sub-agent writes this as part of its structured report. The main agent appends it verbatim:

```
### HH:MM | Sub: <task-slug> | Task Complete
- Task: [task name] | Phase: [phase] | Module: [module]
- What was done: [concise summary — what actually got built/fixed/researched]
- Files: [comma-separated file paths]
- Decisions: [new decisions made, or "None"]
- Remaining: [unfinished/deferred items, or "None"]
```
