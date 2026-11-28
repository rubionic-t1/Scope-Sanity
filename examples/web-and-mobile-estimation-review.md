
# Worked Example: Reviewing a Web and Mobile Assessment Estimate

[Home](../README.md) | [Estimation Framework](../framework/03-effort-estimation-sanity-check.md)

This example has been generalized from a real-world assessment estimate. Client-specific details have been removed.

The objective is not to produce a replacement estimate.

The objective is to determine whether the proposed estimate can be defended.

## Proposed Timeline

| Assessment Type | Days | Resources |
|---|---:|---:|
| Kickoff, requirements review, VM setup, prerequisites and permissions | — | — |
| Web Application Assessment (10 applications) | 15 | 2 |
| Mobile Application Assessment (4 applications) | 10 | 2 |

## Observation 1: The Unscoped Row

The kickoff and prerequisite activities have no estimated duration.

In practice, this means access setup, permissions, documentation review, and environment preparation may be treated as pre-work rather than planned work.

The risk is not that these activities take time.

The risk is that nobody has accounted for that time.

If access or permissions are delayed, the impact may be absorbed by the testing phase rather than the schedule itself.

### What I would ask

- Who owns account provisioning?
- When will connectivity be verified?
- Is prerequisite work included in the estimate?
- What happens to the timeline if prerequisites are delayed?

Before approving the estimate, I would assign an owner and confirm how delays affect the timeline.

## Observation 2: Application Count Is Not Complexity

Ten web applications are not automatically ten times the effort of one application.

### What I would ask

- Are these ten distinct applications?
- Do they have separate authentication mechanisms?
- Do they have different user roles?
- Do they contain unique business workflows?
- Do they share backend functionality?

If authentication and authorization differ per application, the estimate may leave limited room for deep authorization or business logic testing.

If applications share infrastructure, authentication, and backend functionality, the estimate may be reasonable.

## Observation 3: Testing Depth Is Undefined

The proposal does not specify the expected testing depth.

Is the client expecting:

- Vulnerability validation?
- Deep manual testing?
- Authorization testing?
- Business logic testing?
- Workflow analysis?
- Multi-role testing?

These are different commitments.

This ambiguity should be resolved before the estimate is approved, not discovered during execution.

## Observation 4: Days vs. Man-Days

The estimate lists days and resources but does not explicitly define whether days represent duration or total effort.

If days represent working duration and both resources are allocated full-time:

| Activity | Duration | Resources | Available man-days |
|---|---:|---:|---:|
| Web assessment | 15 | 2 | 30 |
| Mobile assessment | 10 | 2 | 20 |
| Total | | | 50 |

This would provide an average of:

- 3 man-days per web application
- 5 man-days per mobile application

These averages are not recommended estimation benchmarks.

They simply illustrate the available effort under the stated assumption.

If the listed days already represent total man-days, the calculation changes.

Clarify the estimation unit before approving the proposal.

## Observation 5: Can the Work Actually Be Delivered?

Can the assigned testers realistically:

- Understand the applications?
- Enumerate functionality?
- Map authentication flows?
- Test authorization?
- Validate findings?
- Produce reporting?

Within the proposed effort?

For simple applications, the estimate may be reasonable.

For complex applications with multiple roles, uploads, workflows, or financial transactions, the answer becomes less certain.

## Review Outcome

| Review area | Status |
|---|---|
| Asset quantities | Provided |
| Application complexity | Unverified |
| Prerequisite effort | Undefined |
| Authentication requirements | Unverified |
| Testing depth | Undefined |
| Estimation unit | Requires clarification |
| Reporting effort | Unverified |
| Final estimate | Provisional |

## Conclusion

This estimate is not necessarily wrong.

However, it is only defensible if:

- Application complexity is understood.
- Authentication requirements are known.
- Access dependencies are confirmed.
- Testing depth is clearly defined.
- Effort and duration are distinguished.

The estimate only becomes meaningful once the assumptions behind it are understood.

---

[Try It Yourself](try-it-yourself.md) | [Return to Home](../README.md)
