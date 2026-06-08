# Phase Details

## Requirements Phase

### Checklist
- [ ] All user roles identified (end user, admin, system)
- [ ] Each user story has Given/When/Then acceptance conditions
- [ ] Features prioritized (MoSCoW or RICE model)
- [ ] Edge cases covered (empty input, overflow, concurrency, network failure)
- [ ] Compliance requirements identified (privacy, payments, authentication)
- [ ] User confirmed story list and priorities

### Common Pitfalls
- **Vague stories** — "User can manage data" → split into create/view/edit/delete, each with own AC
- **Missing non-functional requirements** — performance, security, accessibility don't need user stories but must be recorded as constraints
- **Over-designing requirements** — only write what v1.0 needs; future needs go to backlog

### Exit Criteria
- User confirmed stories and priorities
- Acceptance criteria cover all user stories
- Edge cases and compliance requirements documented

---

## Design Phase

### Checklist
- [ ] Tech selection has 2-3 options compared, each with pros/cons and trade-offs
- [ ] Architecture covers: system context, container, component diagrams (C4 at least Level 3)
- [ ] Database schema covers all entities and relationships
- [ ] API contract in OpenAPI 3.0 with request/response examples
- [ ] Frontend has component tree and route table (if applicable)
- [ ] Each design decision has a corresponding ADR
- [ ] User confirmed tech selection and architecture

### When to Write an ADR
The following types of decisions must have an ADR:
- Language / framework / database selection
- Communication protocol (REST vs GraphQL vs gRPC)
- Deployment model (monolith vs microservices)
- Authentication scheme
- Third-party service choice (payments, email, storage)
- Adopting or rejecting a core design pattern

### Exit Criteria
- All modules have clear technical approach
- Data structures, APIs, components defined
- User confirmed tech selection and architecture

---

## Development Phase

### Dispatch Order (bottom-up)
1. **Data layer** — DB migrations, models, configuration
2. **Service layer** — Business logic, domain services
3. **API layer** — Controllers, middleware
4. **Frontend layer** — Components, pages, routing, state management
5. **Integration layer** — Third-party integrations, scheduled jobs

### Standard Sub-Task Workflow
1. Create feature branch
2. Dispatch sub-agent (input package: task + files + constraints + AC)
3. Sub-agent implements and returns structured report
4. Review diff, verify AC satisfaction
5. Commit → merge to develop
6. Update PROGRESS.md

### Code Review Triggers
- Auth / authorization / payment core modules → mandatory review
- Database schema changes → mandatory review
- Other modules → review as needed

### Common Pitfalls
- **Sub-agent modified off-limits files** → revert unrelated changes, strengthen constraints, re-dispatch
- **Two feature branches conflict** → the later merge resolves conflicts
- **Working but non-idiomatic output** → add convention requirements, re-dispatch

### Exit Criteria
- All development tasks in PROGRESS.md marked `[x]`
- All feature branches merged to develop
- No blocking remaining issues

---

## Testing Phase

### Checklist
- [ ] Test coverage matrix established (each AC × test type)
- [ ] Unit tests cover core business logic (target >80%)
- [ ] Integration tests cover all API endpoints
- [ ] E2E tests cover main user flows
- [ ] Edge case tests: null, zero, overflow, special chars, concurrency
- [ ] Performance baseline and bottleneck analysis
- [ ] Security scan passes OWASP Top 10
- [ ] Accessibility meets WCAG AA (frontend projects)
- [ ] User confirmed security scan results

### Security Scan Coverage
SQL/NoSQL injection, XSS (stored/reflected/DOM), CSRF, authentication bypass, IDOR, sensitive data exposure, insecure deserialization, known vulnerable dependencies, insufficient logging/monitoring, SSRF

### Exit Criteria
- Test coverage matrix all passing
- No critical/high severity security issues (medium/low must be documented with remediation plan)
- Performance metrics within acceptable range

---

## Deployment Phase

### Checklist
- [ ] Infrastructure as Code (environment rebuildable with one command)
- [ ] Application containerized (Dockerfile + compose)
- [ ] CI/CD pipeline operational (build → test → deploy)
- [ ] Monitoring dashboard: QPS, latency, error rate, resource usage
- [ ] Alert rules: 5xx spike, latency threshold, disk full, service down
- [ ] Release runbook: step sequence, per-step verification, rollback triggers and procedure
- [ ] User approved release

### Release Runbook Contents
1. Pre-release checks (DB migration rollback-ability, dependency readiness)
2. Backup current state
3. Execute deployment steps (each with verification command)
4. Post-deployment smoke test
5. Confirm monitoring metrics normal
6. Rollback plan (trigger conditions + steps + estimated time)

### Exit Criteria
- Production environment accessible and functional
- Monitoring and alerts active
- Release runbook and rollback plan documented

---

## Project Management (Ongoing)

### Daily Report Template
```
## Daily Report — YYYY-MM-DD
### Completed
- [task name] — [summary]
### In Progress
- [task name] — [current progress] — [ETA]
### Blocked
- [task name] — [blocker] — [who/what needed]
### Next
- [planned next actions]
```

### Tech Debt Log (maintained in CLAUDE.md)
| ID | Description | Introduced | Expires | Priority |
|----|-------------|-----------|---------|----------|
| TD-001 | [description] | [date/version] | [when it must be addressed] | [high/medium/low] |

### Change Impact Analysis
Before modifying key files (schema, API contract, shared utilities):
1. Search for all references to the file/function
2. List affected modules
3. If impact spans >3 modules, report to user and confirm before proceeding
4. Note impact scope in commit message
