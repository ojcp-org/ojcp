---
name: RFC Proposal
about: Propose a substantive change to the OJCP specification
labels: rfc
---

## RFC: Upfront costs on JobPosting

- **Author:** David Morales (heydavidmorales.com)
- **Status:** Proposed
- **Created:** 2026-11-28 (narrowed 2026-12-02)
- **Resolves:** —
- **Related:** RFC 0006 (Eligibility gates), RFC 0012 (Signed job postings)

## Summary

Adds one OPTIONAL JobPosting member, `upfront_costs`: what an applicant has to pay before or in order to start a job, and whether they get it back. It follows the same rule as `eligibility`: absent means "not stated", never "none".

This RFC is narrowed from an earlier five-field draft. Worker status is proposed instead as an `employmentType` value, in a separate PR. Pay timing, recommender disclosure and fact freshness stay in the author's provider extension for now.

## Motivation

Upfront fees are one of the clearest signs of a job scam. But many legitimate roles have them too: background checks, licensing, equipment, a required headset. Today a fee shows up, if at all, only in `description` or `agent_notes`, so an agent has two bad choices. It can treat every mention of a fee as a warning, which wrongs honest employers, or miss fees entirely, which wrongs job seekers.

A structured member that names each cost, its amount and whether it is refunded lets an agent tell a real background-check fee apart from a vague "training fee" on its own terms. It also lets a provider say plainly that a role has **no** upfront costs, which free text can't do in a way an agent can rely on.

This is the same reasoning as RFC 0006: an agent should be able to work out what an application will cost the person before they put time into it.

## Proposal

### New OPTIONAL JobPosting member: `upfront_costs`

An array of objects, one per cost the applicant must pay before or in order to start.

| Member | Type | Meaning |
|---|---|---|
| `name` | string, **required** | What the cost is for, e.g. "Background check". |
| `amount` | number | The amount the applicant pays. |
| `currency` | string | ISO 4217 code. REQUIRED when `amount` is present. |
| `required` | boolean | Whether the applicant must pay it to start. `false` means optional (for example, a recommended but not required certification). |
| `refundable` | boolean | Whether the applicant gets it back. |
| `refund_condition` | string | When or how it is refunded, e.g. "Paid back after 100 hours worked." |

Every member other than `name` is OPTIONAL, and an absent member means "not stated". In particular, an absent `refundable` does not mean "not refundable".

```json
{
  "upfront_costs": [
    {
      "name": "Background check",
      "amount": 40,
      "currency": "USD",
      "required": true,
      "refundable": true,
      "refund_condition": "Paid back after 100 hours worked."
    }
  ]
}
```

A provider that states the role has no upfront costs sends an empty array:

```json
{ "upfront_costs": [] }
```

### Reading it

- An **absent** `upfront_costs` means the posting does not say. Agents MUST NOT read it as "no upfront costs".
- An **empty array** means the provider states there are no upfront costs.
- Agents MUST ignore members of a cost object they don't recognise, per the existing extensibility rules.

How an agent uses or presents the data is up to the agent. This RFC defines what the member means, not what an agent says to a person.

### Signed postings

`upfront_costs` is part of the posting, so a posting `signature` (RFC 0012) covers it when there is one. A relay can't drop a cost from a signed posting without breaking the signature.

## Security and privacy considerations

- **No candidate data.** The member describes the job, not the person.
- **Honesty incentives.** A provider that omits a cost is no worse off than today. A provider that states one gives agents data instead of a guess. The absent-is-not-none rule stops an agent from turning silence into a claim.
- **Not a trust signal on its own.** A scam posting can lie in this field as easily as in free text. The field makes honest postings legible; it doesn't make dishonest ones safe. Provider trust (OJCP Trust) still decides how much weight a posting gets.

## Affected areas

- *JobPosting* (spec section and `schemas/job-posting.json`): one OPTIONAL member, added to the list of OJCP-specific extension fields.
- Conformance suite: optional schema check for the member's shape.

## Alternatives considered

- **Free text in `description` / `agent_notes`.** What providers do today; agents can't rely on it, and it can't express "no costs".
- **Keep it in a provider extension.** That is where the author's other fields stay for now. Upfront costs are proposed for core because they matter to every job seeker, whatever the kind of work, and the field is useful only if agents can expect it under one name across providers.
- **A boolean `has_upfront_costs`.** Simpler, but it can't tell a refunded $40 background check from a non-refundable $300 "starter kit", which is the distinction that matters.

## Breaking changes

None. The member is optional and the JobPosting schema already permits additional properties.

## Open questions

1. Should a cost object say who is paid (`payee`: the employer, the provider, or a named third party such as a screening vendor)? Paying the hiring company directly is itself a common scam pattern, but it adds a member.
2. Should `required: false` costs be allowed at all, or should the array hold only costs the applicant must pay?

## Interests

I publish an OJCP provider for one third-party listing (`https://heydavidmorales.com/.well-known/ojcp.json`: remote customer service work with ShyftOff, where I work as an Operations Manager; the apply link is my referral link). That listing has a $40 background-check fee, paid back after 100 productive hours, that covers every program but one; that higher-paying program needs its own $199 background check ($299 after December 15, 2026), offset by a $300 bonus, which is how I ran into this. I also edit Jobs & Staffing v1 (`https://heydavidmorales.com/ext/jobs/v1/`, CC BY 4.0), whose `costs[]` maps one-to-one to this member and which carries the other fields from the earlier draft in `x_jobs_staffing`. I propose this as an individual, not on behalf of ShyftOff.

## For maintainers — comment period and resolution

Comment period opens: 2026-12-02 (narrowed version)

Comment period closes: 2027-01-01 (30 days)

Resolution: —
