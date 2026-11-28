
# 01 — Pre-Engagement Gap Checklist


[Home](../README.md) | [Next: Execution Red Flags](02-execution-red-flags.md)

Most security assessment delivery issues do not begin during testing. They begin during scoping.

This checklist is designed to identify gaps, assumptions, dependencies, and ambiguities before an engagement starts.

Use it to review an existing scope or build one from scratch.

## How to use this checklist

A checked item means the requirement has been addressed, not merely discussed.

For requirements that do not apply, document why.

For unresolved items, identify who is responsible for resolving them and when.

---

## 1. Asset Identification

Ensure all in-scope assets are clearly identified and documented.

### Checklist

- [ ] In-scope assets defined
- [ ] Domains and subdomains listed
- [ ] IP ranges identified
- [ ] APIs identified and documented
- [ ] Administrative portals included or excluded
- [ ] Third-party integrations identified
- [ ] Cloud services identified
- [ ] Mobile applications identified

### Common warning signs

- "Test our platform."
- APIs are mentioned but no inventory exists.
- Assets are referred to generally rather than explicitly.

---

## 2. Environment Clarity

Ensure testing environments are clearly understood.

### Checklist

- [ ] Production environment identified
- [ ] Staging environment identified
- [ ] UAT environment identified
- [ ] Development environment identified
- [ ] Testing permissions documented
- [ ] Environment ownership identified
- [ ] Environment-specific restrictions documented

### Common warning signs

- Production testing assumed but never confirmed.
- Multiple environments treated as a single target.
- Environment ownership unclear.

---

## 3. Access & Authentication

Confirm testing access requirements before kickoff.

### Checklist

- [ ] Authenticated vs. unauthenticated testing defined
- [ ] Required test accounts identified
- [ ] Test accounts available at kickoff
- [ ] Required user roles available
- [ ] Administrative roles available where required
- [ ] MFA considerations documented
- [ ] SSO considerations documented
- [ ] Account provisioning ownership identified

### Common warning signs

- "Credentials will be provided later."
- Access process not defined.
- Multiple roles exist but only one account is provided.

---

## 4. Connectivity & Access Requirements

Identify infrastructure dependencies before testing begins.

### Checklist

- [ ] IP whitelisting requirements identified
- [ ] Required IP whitelisting completed before kickoff
- [ ] VPN requirements documented
- [ ] Firewall exceptions identified
- [ ] Geographic restrictions documented
- [ ] Escalation contacts identified
- [ ] Network access requirements documented

### Common warning signs

- Whitelisting not completed before start date.
- VPN process undefined.
- Infrastructure team unaware testing is scheduled.

---

## 5. Operational Constraints

Identify restrictions that may impact testing activities.

### Checklist

- [ ] Testing windows defined
- [ ] Blackout periods documented
- [ ] Critical systems identified
- [ ] Monitoring and alerting expectations defined
- [ ] Denial-of-Service restrictions documented
- [ ] Social engineering restrictions documented
- [ ] Escalation procedures documented

### Common warning signs

- Critical systems not identified.
- No escalation path exists.
- Restrictions only communicated verbally.

---

## 6. Deliverables & Success Criteria

Ensure all parties agree on expected outputs and outcomes.

### Checklist

- [ ] Report format defined
- [ ] Executive summary requirements defined
- [ ] Compliance mapping requirements defined
- [ ] Retest inclusion or exclusion confirmed
- [ ] Retest boundaries defined
- [ ] Sign-off authority identified
- [ ] Remediation guidance expectations defined

### Common warning signs

- Deliverables not documented.
- Retest included without limitations.
- No agreed definition of success.

---

## 7. Explicit Exclusions

Document what will not be tested.

### Checklist

- [ ] Out-of-scope assets identified
- [ ] Third-party asset exclusions documented
- [ ] Physical testing exclusions documented
- [ ] Wireless testing exclusions documented
- [ ] Social engineering exclusions documented
- [ ] Cloud control plane exclusions documented
- [ ] Additional exclusions documented

### Common warning signs

- No exclusions section exists.
- Assumptions replace written exclusions.
- Verbal exclusions are not reflected in the scope.

---

## 8. Commercial Alignment

Ensure pricing and scope change processes are defined before pricing is finalized.

### Checklist

- [ ] Pricing model defined (Fixed Fee / T&M / Hybrid)
- [ ] Scope fully documented before pricing finalized
- [ ] Discovery phase included if scope is uncertain
- [ ] Change Order process documented
- [ ] Client understands Change Order process

### Common warning signs

- Fixed price quoted before asset inventory is complete.
- "We'll figure out scope details during kickoff."
- No Change Order clause in the contract.
- Client assumes additions are included.

See: [Change Order Template](../templates/change-order.md)

---

## Record unresolved items

| Gap | Impact on assessment | Responsible party | Resolution date | Status |
|---|---|---|---|---|
| | | | | |

## Final Readiness Check

Before approving the scope, ask:

- [ ] What is being tested?
- [ ] What is not being tested?
- [ ] How will access be provided?
- [ ] What dependencies exist?
- [ ] What could delay kickoff?
- [ ] What does success look like?

**If any answer is unclear, the scope is not ready.**

---

[Home](../README.md) | [Next: Execution Red Flags](02-execution-red-flags.md)
