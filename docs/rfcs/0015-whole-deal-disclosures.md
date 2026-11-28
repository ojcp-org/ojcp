---
name: RFC Proposal
about: Propose a substantive change to the OJCP specification
labels: rfc
---

## RFC: Whole-deal disclosures — worker status, upfront costs, pay timing, recommender benefit and fact freshness on JobPosting

- **Author:** David Morales (heydavidmorales.com)
- **Status:** Proposed
- **Created:** 2026-11-28
- **Resolves:** —
- **Related:** RFC 0006 (Eligibility gates), RFC 0007 (Provider-derived attribution), RFC 0012 (Signed job postings)

## Summary

An OJCP agent can find a role, check fit and start an application. But it can't reliably tell the person five things that decide whether they should apply at all, because today they live only in free text:

1. **Employee or contractor?** W-2 vs. 1099 changes taxes, benefits and legal protections.
2. **Do they have to pay anything up front,** and do they get it back?
3. **When does pay actually arrive?**
4. **Does whoever is recommending this listing benefit** if the person applies?
5. **When were these facts last checked?**

This RFC adds five OPTIONAL members to JobPosting so an agent can answer each question from data, and a few SHOULDs on how agents pass them on.

For example: a remote customer service listing says "$14–$20/hr". With these fields, an agent can also say: "You'd be a 1099 contractor, not an employee. There's a $40 background check fee, paid back after 100 hours. Pay is weekly, but the first payment comes about two weeks after you start. The site showing you this earns a referral bonus if you're hired. These facts were confirmed on November 27."

## Motivation

- **Agents need to tell real jobs from scams.** Upfront fees are the classic warning sign of job scams. But many legitimate roles also have them: background checks, licensing, equipment. Without a structured field, an agent has two bad choices. It can flag every fee, which wrongs honest employers, or ignore fees, which wrongs job seekers. A field that names the fee, its amount and whether it's refunded lets the agent tell the person plainly. This is the same reasoning as RFC 0006: decide what an application costs the person before they spend time on it.
- **Contract and gig work is a large share of the jobs agents will be asked about.** `employmentType: "contract"` doesn't say whether the person will be a 1099 contractor, and that is what determines taxes and protections.
- **Attribution needs a candidate-facing counterpart.** RFC 0007 lets providers credit the source of an application, because distribution is paid on outcome. The matching disclosure to the person, "whoever showed you this may be paid if you apply", keeps agent recommendations trustworthy. It is also what consumer-protection rules on endorsements already expect.
- **Freshness of terms, not just postings.** `datePosted` and `dateModified` (RFC 0012) say when a posting went up or changed. Neither says when its pay and costs were last confirmed. Data Freshness already warns about volatile job data; a dedicated date lets agents prefer listings with recent facts and say when facts are old.

## Proposal

### 1. New OPTIONAL JobPosting members

Absent means "not stated". Agents MUST NOT read an absent member as "none" (the same rule as `eligibility`).

```json
{
  "worker_classification": "independent_contractor",
  "upfront_costs": [
    {
      "name": "Background check",
      "amount": 40,
      "currency": "USD",
      "required": true,
      "refundable": true,
      "refund_condition": "Paid back after 100 productive hours."
    }
  ],
  "payment_timing": {
    "frequency": "weekly",
    "first_payment_after_days": 14,
    "notes": "Each Monday-to-Sunday week is paid about 10 days after it ends."
  },
  "recommender_disclosure": {
    "provider_benefits": true,
    "description": "The apply link is the listing author's referral link; the author may be paid a referral bonus if the person is hired."
  },
  "facts_verified_at": "2026-11-27"
}
```

| Member | Type | Meaning |
|---|---|---|
| `worker_classification` | enum: `employee`, `independent_contractor`, `temporary_agency_worker`, `volunteer`, `unspecified` | The worker's legal relationship to whoever pays them. Complements `employmentType`, which describes schedule and term. |
| `upfront_costs` | array of objects | Anything the applicant must pay before or in order to start: `name` (string, required), `amount` (number), `currency` (ISO 4217), `required` (boolean), `refundable` (boolean), `refund_condition` (string), `applies_to` (string, e.g. "every program except one"). An **empty array** means the provider states there are no upfront costs; an absent member means it doesn't say. |
| `payment_timing` | object | `frequency` (`weekly`, `biweekly`, `semimonthly`, `monthly`, `per_task`, `other`), `first_payment_after_days` (typical days from start to first payment), `notes`. |
| `recommender_disclosure` | object | `provider_benefits` (boolean): whether the provider serving this posting benefits if the person applies or is hired (a referral bonus, an affiliate fee, paid placement); `description`. |
| `facts_verified_at` | date | When the provider last confirmed the pay, costs and terms. |

### 2. Agent guidance (spec text)

- When recommending a posting with `upfront_costs`, agents SHOULD tell the person each required cost, its amount and whether it is refunded, before suggesting they apply.
- Agents SHOULD NOT describe a posting as having no upfront costs unless `upfront_costs` is present and empty.
- When `recommender_disclosure.provider_benefits` is true, agents SHOULD tell the person who benefits. An agent that itself benefits from a recommendation SHOULD say so too.
- Agents MAY rank postings with recent `facts_verified_at` above stale ones, and SHOULD say when the facts are more than 90 days old.
- When `worker_classification` is `independent_contractor`, agents SHOULD say so plainly; "contract" alone is often misread as a fixed-term employee contract.

### 3. Relation to signed postings (RFC 0012)

All five members are part of the posting and are covered by a posting `signature` when there is one. A relay can't remove an upfront cost or a recommender disclosure from a signed posting without breaking the seal.

## Security and privacy considerations

- **No candidate data.** The members describe the job, not the person.
- **Honesty incentives.** A provider that omits a cost is no worse off than today. A provider that states one gives agents what they need to explain it fairly instead of guessing. The absent-is-not-none rule stops agents from turning silence into a claim.
- **Disclosure of commercial interest.** `recommender_disclosure` covers the provider serving the posting. It doesn't replace an agent's own disclosure when the agent benefits.

## Affected areas

- *JobPosting* (spec section and `schemas/job-posting.json`): five OPTIONAL members as in §1.
- *Data Freshness*: a sentence pointing to `facts_verified_at`.
- *Agent obligations* or guidance: the SHOULDs in §2.
- Conformance suite: optional schema checks for the new members (see open question 1).

## Alternatives considered

- **Free text in `description` / `agent_notes`.** This is what providers do today, and agents can't rely on it.
- **A separate extension spec.** Possible, but these facts decide whether a person should apply at all. That makes them core to OJCP's goal of evaluating a match before an application is submitted, like eligibility gates.
- **Put `recommender_disclosure` only in the manifest.** It's often provider-wide, but some providers mix referral and non-referral postings. Per-posting is the precise place; see open question 2.

## Breaking changes

None. All members are optional and the JobPosting schema doesn't forbid additional properties.

## Open questions

1. Should a required, non-refundable upfront cost produce a conformance-suite warning, or only agent guidance?
2. Should `recommender_disclosure` also be allowed in the manifest (provider-wide), with the posting value taking precedence?
3. Is `worker_classification` too US-centric as named? The values are meant to be jurisdiction-neutral; `temporary_agency_worker` covers EU-style agency work.

## Interests

I publish an OJCP provider for one third-party listing (`https://heydavidmorales.com/.well-known/ojcp.json`: remote customer service work with ShyftOff, where I work as an Operations Manager; the apply link is my referral link). I also edit Jobs & Staffing v1, an open format for describing work to agents, which has these fields today (`https://heydavidmorales.com/ext/jobs/v1/`, CC BY 4.0). They map one-to-one: `employment.workerType`, `costs[]`, `pay.frequency` and `firstPaymentDelayDays`, `disclosures[]`, `source.updated`. A worked example is live at `https://heydavidmorales.com/ojcp/jobs.json`. It carries these facts in `description` and `agent_notes`, and links the structured version in `x_jobs_staffing`. I propose this as an individual, not on behalf of ShyftOff.

## For maintainers — comment period and resolution

Comment period opens: (date the PR is opened)

Comment period closes: (30 days later)

Resolution: —
