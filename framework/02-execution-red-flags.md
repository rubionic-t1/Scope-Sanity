
# 02 — Execution Red Flags

[Home](../README.md) | [Previous: Gap Checklist](01-pre-engagement-gap-checklist.md) | [Next: Effort Estimation](03-effort-estimation-sanity-check.md)

These are issues that often appear harmless during presales and scoping discussions but repeatedly create delivery problems during execution.

If you see any of the following, pause and challenge the scope before approval.

## Red Flag 1: "Credentials Will Be Provided Later"

### Why it matters

Authenticated testing cannot begin without access, yet account provisioning is often treated as an administrative task rather than a project dependency.

### Common outcomes

- Delayed kickoff
- Reduced testing time
- Rushed execution
- Incomplete coverage

### Push back

- Require account provisioning ownership.
- Confirm account delivery date.
- Verify accounts before kickoff.

---

## Red Flag 2: APIs Mentioned, Endpoints Unknown

### Why it matters

Many organizations know they have APIs but cannot accurately describe their inventory.

### Common outcomes

- Significant scope expansion
- Hidden functionality discovered during testing
- Inaccurate effort estimates

### Push back

- Request endpoint inventory.
- Request API documentation.
- Clarify authentication methods.

---

## Red Flag 3: "Test Everything"

### Why it matters

"Everything" is not a scope.

### Common outcomes

- Undefined expectations
- Scope creep
- Stakeholder disagreements
- Delivery disputes

### Push back

- Convert "everything" into named assets.
- Require inventory-based scoping.

---

## Red Flag 4: Production Testing Assumed but Never Discussed

### Why it matters

Production systems often carry restrictions that affect testing depth.

### Common outcomes

- Last-minute limitations
- Escalations
- Testing restrictions introduced mid-engagement

### Push back

- Confirm production testing permissions.
- Document prohibited activities.
- Define escalation contacts.

---

## Red Flag 5: Multiple User Roles, One Test Account

### Why it matters

Access control testing depends on visibility across privilege levels.

### Common outcomes

- Incomplete authorization testing
- Missed privilege escalation paths
- Reduced business logic coverage

### Push back

- Request representative user roles.
- Request multiple accounts where horizontal authorization testing requires them.
- Request administrative accounts when appropriate.

---

## Red Flag 6: Retest Included with No Boundaries

### Why it matters

Unlimited retesting creates undefined future obligations.

### Common outcomes

- Delivery delays
- Scope disputes
- Resource drain

### Push back

- Define the retest window.
- Define maximum retest duration.
- Define eligible findings.

---

## Red Flag 7: Timeline Fixed Before Scope Review

### Why it matters

The duration was decided before understanding what is being tested.

### Common outcomes

- Unrealistic expectations
- Reduced testing depth
- Quality trade-offs

### Push back

- Estimate after asset review.
- Justify effort based on scope complexity.

---

## Red Flag 8: Cloud Environment Mentioned as a Single Asset

### Why it matters

Cloud environments are collections of services, identities, permissions, integrations, and workloads.

### Common outcomes

- Underestimated effort
- Critical components overlooked

### Push back

- Identify services individually.
- Clarify identity providers.
- Clarify tenant and subscription or account boundaries.

---

## Red Flag 9: Third-Party Integrations Ignored

### Why it matters

Trust relationships can introduce high-impact security findings.

### Common outcomes

- Incomplete attack paths
- Missed authorization issues
- Missed business logic weaknesses

### Push back

- Identify integrations.
- Clarify testing permissions.
- Clarify ownership.

---

## Red Flag 10: Success Criteria Undefined

### Why it matters

Nobody agrees what "good delivery" means.

### Common outcomes

- Conflicting expectations
- Stakeholder dissatisfaction
- Disputes despite successful testing

### Push back

Ask:

> What outcome would make this assessment successful from your perspective?

Document the answer before testing begins.

---

## Record identified red flags

| Red flag | Expected impact | Clarification required | Owner | Status |
|---|---|---|---|---|
| | | | | |

A red flag is not automatically a reason to reject an engagement.

It is a reason to challenge an assumption before accepting the consequences of that assumption.

---

[Home](../README.md) | [Next: Effort Estimation](03-effort-estimation-sanity-check.md)
