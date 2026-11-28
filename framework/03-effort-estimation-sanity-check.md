
# 03 — Effort Estimation Sanity Check

[Home](../README.md) | [Previous: Execution Red Flags](02-execution-red-flags.md)

A scope can be technically correct and still be impossible to deliver within the proposed timeline.

This section helps determine whether estimated effort is realistic based on scope complexity, testing depth, and operational constraints.

The objective is not perfect estimation.

The objective is identifying estimates that are obviously too small, too large, or based on missing information.

---

## Step 1: Validate Scope Before Estimating

Never commit to a final estimate against undefined scope.

### Questions

- [ ] Are all assets identified?
- [ ] Are environments identified?
- [ ] Are APIs documented?
- [ ] Are authentication requirements understood?
- [ ] Are user roles known?
- [ ] Are testing constraints documented?

If any applicable answer is no, estimation should be considered provisional.

See: [Pre-Engagement Gap Checklist](01-pre-engagement-gap-checklist.md)

---

## Step 2: Identify Complexity Drivers

Not all assets require the same effort.

A single web application may require more effort than ten static websites.

### Questions

- [ ] Is authentication present?
- [ ] Are multiple user roles involved?
- [ ] Are administrative functions included?
- [ ] Are APIs included?
- [ ] Are file upload capabilities present?
- [ ] Are financial transactions present?
- [ ] Are approval workflows present?
- [ ] Are third-party integrations present?
- [ ] Is multi-tenancy present?

Each applicable complexity driver should be considered when estimating effort.

The number of checked items is not an automatic effort multiplier.

---

## Step 3: Identify Assessment Depth

Many estimation failures occur because nobody defined the expected depth of testing.

### Questions

Is the objective:

- [ ] Vulnerability validation?
- [ ] Security review?
- [ ] Compliance assessment?
- [ ] Deep manual testing?
- [ ] Business logic testing?
- [ ] Authorization testing?
- [ ] Abuse-case testing?

These activities require different levels of effort.

Document which activities are expected and how deeply they must be performed.

---

## Step 4: Identify Execution Friction

Execution effort is not only testing effort.

### Questions

- [ ] Will accounts need provisioning?
- [ ] Is IP whitelisting required?
- [ ] Are testing windows restricted?
- [ ] Are multiple stakeholders involved in coordination?
- [ ] Are approvals required before testing?
- [ ] Is production testing restricted?

These factors consume project time even when no testing occurs.

Distinguish active work from dependency-related waiting time.

---

## Step 5: Sanity Check the Estimate

Can the assigned tester realistically:

- Understand the system?
- Enumerate assets?
- Map authentication flows?
- Test authorization?
- Test business logic?
- Validate findings?
- Produce a report?

Within the proposed duration and agreed assessment depth?

If the answer feels rushed, revisit the estimate.

---

## Common Estimation Warning Signs

| Warning sign | What to challenge |
|---|---|
| Web application + APIs + multiple roles + 3-day estimate | Does complexity exceed allocated effort? |
| Large scope with no discovery time | Does the estimate assume perfect knowledge? |
| Multiple environments counted as one asset | Has environment-specific effort been considered? |
| Deep business logic testing included by default | Is workflow understanding accounted for? |
| Unlimited retesting included | Is future effort undefined? |
| Assessment duration matches budget, not scope | Are commercial constraints driving technical estimates? |

These are warning signs, not universal rules.

A defensible estimate depends on the actual engagement.

---


## Effort, Capacity & Duration

These three are not interchangeable.

- **Effort:** How much work is required?
- **Capacity:** How much working time is available?
- **Duration:** How long will delivery take?

### Example

An assessment requires an estimated 20 man-days of effort.

Two testers are assigned for 10 working days.

Assuming full-time allocation and an 8-hour working day:

- Available capacity: 20 man-days (160 hours)
- Planned duration: 10 working days

On paper, the capacity matches the estimated effort.

But does that make the timeline realistic?

Consider:

- Can both testers work independently?
- Do some activities depend on the completion of others?
- Are both testers exclusively allocated to this engagement?
- Are meetings, coordination, reporting, and review accounted for?
- Are there restrictions on when testing can occur?
- What happens if access is delayed?

Assigning two testers does not necessarily halve the delivery duration.

Similarly, eight working hours do not necessarily mean eight hours of hands-on testing.

Estimate the work first, establish available capacity, and then determine a realistic delivery timeline.

Do not confuse resource allocation with delivery feasibility.


## Estimation Worksheet

| Activity | Estimated man-days | Assigned resources | Dependencies | Assumptions |
|---|---|---|---|---|
| Kickoff and prerequisites | | | | |
| Discovery and familiarization | | | | |
| Assessment execution | | | | |
| Findings validation | | | | |
| Reporting and review | | | | |
| Findings presentation | | | | |
| Retest, if included | | | | |

## Estimation Decision

- [ ] Estimate is defensible.
- [ ] Estimate is provisional pending clarification.
- [ ] Estimate requires revision.

Reason:

Unresolved assumptions:

Responsible party:

---

## Final Estimation Question

Before approving any estimate, ask:

> If I were responsible for delivering this assessment myself, would I be comfortable committing to this timeline?

If the answer is no, revisit the scope, assumptions, or estimate before signing.

## Practice

- [Worked Estimation Example](../examples/web-and-mobile-estimation-review.md)
- [Try It Yourself](../examples/try-it-yourself.md)

---

[Home](../README.md) | [Next: Scope Template](../templates/security-assessment-scope.md)
