
# Security Assessment Scope Template

[Home](../README.md)

Use this template when creating a new scope or reviewing an existing one.

The goal is clarity. A good scope should allow a delivery team, a client, and a project manager to answer the same questions in the same way.

Do not include actual credentials, confidential client information, or sensitive asset inventories in a public repository.

---

## 1. Engagement Overview

| Field | Details |
|---|---|
| Client | |
| Assessment type | |
| Assessment objective | |
| Primary contact | |
| Assessment dates | |
| Assessment owner | |
| Scope version | |
| Approval status | |

Confirm that assessment dates were established after scope review.

Reference: [Execution Red Flag 7](../framework/02-execution-red-flags.md)

## 2. Business Objective

Why is this assessment being performed?

- [ ] Regulatory compliance
- [ ] Annual security assessment
- [ ] Pre-production review
- [ ] M&A due diligence
- [ ] Customer requirement
- [ ] Internal risk reduction
- [ ] Application release readiness
- [ ] Other:

### Success Criteria

How will the client determine the assessment was successful?

Response:

Reference: [Execution Red Flag 10](../framework/02-execution-red-flags.md)

## 3. In-Scope Assets

| Asset ID | Asset type | Identifier / inventory reference | Environment | Owner |
|---|---|---|---|---|
| | Web application | | | |
| | API | | | |
| | Mobile application | | | |
| | Infrastructure | | | |
| | Cloud service | | | |

Use additional rows where necessary.

If an asset cannot be identified specifically, document the missing information before finalizing the scope.

Reference: [Gap Checklist — Asset Identification](../framework/01-pre-engagement-gap-checklist.md)

## 4. Environments

Testing permitted against:

- [ ] Production
- [ ] Staging
- [ ] UAT
- [ ] Development

| Environment | Permitted activities | Restrictions | Authorization reference |
|---|---|---|---|
| | | | |

Environment-specific restrictions:

Reference: [Execution Red Flag 4](../framework/02-execution-red-flags.md)

## 5. Authentication & Access

### Testing Type

- [ ] Authenticated
- [ ] Unauthenticated

### User Roles Required

- [ ] Standard user
- [ ] Power user
- [ ] Administrator
- [ ] Custom roles

| Role | Accounts required | Environment | Provisioning owner | Delivery date |
|---|---|---|---|---|
| | | | | |

### Authentication Requirements

| Requirement | Details |
|---|---|
| Test accounts required | |
| MFA enabled | |
| SSO present | |
| Account delivery date | |
| Access verification date | |
| Account removal after engagement | |

Reference: [Execution Red Flags 1 and 5](../framework/02-execution-red-flags.md)

## 6. Connectivity Requirements

| Requirement | Required? | Responsible party | Completion date |
|---|---|---|---|
| IP whitelisting | | | |
| VPN access | | | |
| Firewall changes | | | |
| Geographic restrictions | | | |
| Other network access | | | |

An unowned dependency is an unresolved dependency.

Reference: [Gap Checklist — Connectivity](../framework/01-pre-engagement-gap-checklist.md)

## 7. Assessment Activities

Included:

- [ ] Web application testing
- [ ] API testing
- [ ] Mobile testing
- [ ] Authorization testing
- [ ] Business logic testing
- [ ] Configuration review
- [ ] Cloud security review
- [ ] Identity & access review
- [ ] Other:

### Assessment Depth

| Activity | Expected testing depth | Applicable assets |
|---|---|---|
| | | |

The activities selected above must match the agreed assessment depth and effort estimate.

Reference: [Effort Estimation Sanity Check](../framework/03-effort-estimation-sanity-check.md)

## 8. Operational Constraints

| Field | Details |
|---|---|
| Permitted testing hours and time zone | |
| Blackout periods | |
| Restricted activities | |
| Critical systems | |
| Monitoring expectations | |
| Escalation contacts | |
| Stop-testing conditions | |
| Restart authorization | |

## 9. Deliverables

- [ ] Technical report
- [ ] Executive summary
- [ ] Remediation guidance
- [ ] Findings workshop
- [ ] Compliance mapping
- [ ] Retest
- [ ] Other:

### Retest Terms

| Field | Details |
|---|---|
| Retest included | |
| Eligible findings | |
| Retest window | |
| Maximum retest duration | |
| Number of retest rounds | |
| Retest deliverable | |

Reference: [Execution Red Flag 6](../framework/02-execution-red-flags.md)

## 10. Explicit Exclusions

The following activities are excluded unless explicitly authorized in the agreed scope:

- [ ] Social engineering
- [ ] Physical security testing
- [ ] Wireless testing
- [ ] Denial-of-Service testing
- [ ] Third-party assets
- [ ] Cloud control plane review

Additional excluded assets or activities:

An unchecked exclusion does not constitute permission to test.

## 11. Assumptions

| Assumption | Impact if incorrect | Validation owner |
|---|---|---|
| Required accounts will be available at kickoff. | | |
| Whitelisting will be completed before testing. | | |
| Provided APIs represent the agreed inventory. | | |
| | | |

Every assumption is a place where the estimate could be wrong if the assumption does not hold.

## 12. Commercial Alignment

| Field | Details |
|---|---|
| Pricing model | |
| Agreed effort | |
| Assigned resources | |
| Planned duration | |
| Discovery included | |
| Change Order contact | |

## 13. Change Order Process

Any addition to in-scope assets, testing activities, environments, user roles, or deliverables requires review, additional estimation where applicable, and client approval before execution.

Document the impact on effort, cost, timeline, and deliverables.

Use the [Change Order Template](change-order.md).

## 14. Approval

| Party | Name | Approval reference | Date |
|---|---|---|---|
| Client representative | | | |
| Assessment provider | | | |

Before signing, return to:

- [Final Readiness Check](../framework/01-pre-engagement-gap-checklist.md#final-readiness-check)
- [Final Estimation Question](../framework/03-effort-estimation-sanity-check.md#final-estimation-question)

If either remains unresolved, revisit the scope before approval.

---

This template supports scope definition and review. It does not replace contractual agreements or formal testing authorization.

[Return to Home](../README.md)
