---
name: RFC Proposal
about: Propose a substantive change to the OJCP specification
labels: rfc
---

## RFC: ESCO and ISCO-08 occupation code sets: classify jobs outside the United States

- **Author:** Ligia Adam, ReLoop.me (ZORRI S.R.L.)
- **Status:** Proposed
- **Created:** 2026-12-12
- **Resolves:** RFC 0009, Open question 2
- **Related:** RFC 0008 (standing mandates), RFC 0009 (occupation codes and binding actions)

## Summary

RFC 0009 lets a posting say what job it is, using a code from one code set: O\*NET-SOC 2019, the U.S. Department of Labor's taxonomy. Its Open question 2 asks whether ISCO-08 or ESCO should be a second code set for postings outside the United States, and how a consumer chooses between them. This RFC answers that question.

It adds two code sets:

1. **ESCO occupations**, the European Commission's multilingual classification, for detailed codes. EU public employment services already exchange job vacancies in it.
2. **ISCO-08 unit groups**, the International Labour Organization's four-digit groups, for a coarser code where the detailed ESCO occupation is uncertain, and for countries that use ISCO-08 directly.

A posting can then carry the same occupation in more than one code set. Each consumer uses the code set it recognizes. Codes are never translated from one code set to another for any decision that narrows results or authorizes an action.

*Example.* Ana, in Lisbon, asks her agent to apply to general-care nursing jobs in Portugal and Spain under a standing mandate. A Spanish hospital's posting carries the ESCO occupation "nurse responsible for general care". Ana's mandate scope is written in ESCO, so the provider can check it exactly. A U.S. hospital's posting on the same board carries only an O\*NET-SOC code. It sits outside Ana's ESCO scope, and the agent doesn't guess that the two are the same job.

## Motivation

### O\*NET-SOC alone leaves most of the world unclassified

O\*NET-SOC describes the U.S. labour market. Its titles, groupings and definitions follow U.S. practice, and it's published in English. A provider listing jobs in Romania, Germany or Poland would have to classify local roles into U.S. categories, or omit the field. Under RFC 0009's "no guessing" rule (§1.2.3), it will usually omit it. Those jobs then sit outside occupation filters and outside every standing-mandate occupation scope (RFC 0008). For non-U.S. job seekers, the field becomes effectively empty.

### ESCO is already the EU's code set for job vacancies

- **It's the legal reference.** Article 19 of the EURES Regulation (EU) 2016/589 obliges Member States to adopt ESCO, or to map their national occupation classifications to it, for vacancies and job seeker profiles exchanged through the EURES portal. Mapping tables for national classifications are published on the ESCO portal.
- **It's multilingual.** ESCO v1.2 has about 3,039 occupations, published in 28 languages: the 24 official EU languages plus Icelandic, Norwegian, Ukrainian and Arabic. A posting in Romanian and an agent working in English can refer to the same concept.
- **It's maintained.** The current version, v1.2.1, was published in December 2025. Each concept has a persistent URI.
- **It's open.** Under Commission Decision 2011/833/EU, ESCO can be downloaded, used, reproduced and reused free of charge, for any purpose. The conditions are attribution and marking any modified version as modified.

### ISCO-08 is the shared backbone

ISCO-08 classifies jobs into 436 four-digit unit groups and is the international standard that national classifications map to. ESCO is built on it: each ESCO occupation is assigned to exactly one ISCO-08 unit group, and ESCO adds the more detailed levels below. That gives a coarse code a provider can assign honestly when the detailed occupation is uncertain, and it covers countries that use ISCO-08 directly rather than ESCO.

### A bridge to O\*NET already exists, but only for discovery

The European Commission and the U.S. Department of Labor published an official ESCO to O\*NET crosswalk, built with machine-learning suggestions and human validation. Its matches are typed (exact, narrow, broad, close). It's useful for search and deduplication. It isn't a basis for a scope check, because a "close" or "broad" match isn't the same occupation. This RFC keeps that distinction explicit.

## Proposal

### 1. Code set: ESCO occupations

**Identifier.** `inCodeSet` is the string `http://data.europa.eu/esco/concept-scheme/occupations` followed by `#v` and the ESCO version, for example:

```
http://data.europa.eu/esco/concept-scheme/occupations#v1.2.1
```

The part before `#` is ESCO's own URI for its occupation concept scheme. The fragment names the edition, because RFC 0009 requires the identifier to name an edition and consumers compare it as an exact string. (Open question 1.)

**Code value.** `codeValue` is the occupation's ESCO concept URI, for example `http://data.europa.eu/esco/occupation/8d3e8aaa-791b-4c75-a465-f3f827028f50` (nurse responsible for general care).

- The URI MUST identify an occupation listed in the named ESCO version.
- Providers MUST NOT use ESCO's dotted occupation codes (such as `2221.2`) as `codeValue`. They are display aids, not persistent identifiers.
- `name` (OPTIONAL) is the occupation's preferred term in that version, in the posting's language or in English.

```json
"occupationalCategory": [
  {
    "@type": "CategoryCode",
    "codeValue": "http://data.europa.eu/esco/occupation/8d3e8aaa-791b-4c75-a465-f3f827028f50",
    "inCodeSet": "http://data.europa.eu/esco/concept-scheme/occupations#v1.2.1",
    "name": "nurse responsible for general care"
  }
]
```

### 2. Code set: ISCO-08 unit groups

**Identifier.** `inCodeSet` is the string `https://isco.ilo.org/en/isco-08`, the taxonomy authority's own page for this edition, following RFC 0009's pattern.

**Code value.** `codeValue` is a four-digit ISCO-08 unit group code, such as `2221` (Nursing professionals). Major, sub-major and minor group codes (one to three digits) MUST NOT appear in postings. They are allowed only as filters (§5).

**When to use it.** A provider SHOULD use ESCO where it can place the posting in one ESCO occupation, and MAY use ISCO-08 where it can place the posting in a unit group but not in one ESCO occupation. RFC 0009 §1.2 applies unchanged: classify the work, not the title; no default, fallback or title-only codes.

### 3. Several code sets on one posting

RFC 0009 allows one to three entries, all for different occupations the requisition hires into. This RFC amends that rule:

1. **Primary per code set.** For each code set, the first entry in that code set is the posting's primary classification in that code set.
2. **Equivalent codes allowed.** A posting MAY carry the same occupation in more than one code set, for example an ESCO occupation and an O\*NET-SOC code. Each entry MUST be the provider's own classification of the work in that code set, made under RFC 0009 §1.2. It MUST NOT be derived from an entry in another code set through a crosswalk.
3. **Limit.** At most three entries per code set, as in RFC 0009, and at most three code sets per posting.
4. **Same requisition rule.** Within one code set, further entries are still allowed only when the requisition hires into each listed occupation (RFC 0009 §1.1).

### 4. How a consumer chooses

1. A consumer uses the primary entry in a code set it recognizes, and ignores entries in code sets it doesn't recognize (RFC 0009 §1.1, unchanged).
2. Where a decision is stated in a code set, such as a standing-mandate scope (RFC 0008) or an occupation filter, the consumer uses only entries in that same code set.
3. **No translation for decisions.** A consumer MUST NOT translate a code from one code set to another (through the ESCO to O\*NET crosswalk, the ESCO to ISCO-08 assignment, or any other mapping) to decide whether a posting falls within a mandate scope, or to authorize an action. A posting with no entry in the scope's code set is unclassified for that scope.
4. **Translation for discovery.** A consumer MAY use a published crosswalk to suggest postings, rank them or deduplicate them, provided it doesn't present a crosswalked match as the posting's own classification.

### 5. Filtering in `search_jobs`

`filters.occupational_category` accepts, in addition to RFC 0009's O\*NET-SOC and SOC group codes:

- an ESCO occupation URI, which matches a job whose ESCO entry equals it or is a narrower ESCO occupation under it;
- an ISCO-08 group code at any level (`2`, `22`, `222`, `2221`), which matches a job whose ISCO-08 entry falls under it, or whose ESCO entry is assigned to an ISCO-08 unit group under it in the ESCO version the posting names.

The last case uses ESCO's own assignment of each occupation to one ISCO-08 unit group. That assignment is part of the ESCO classification, not a crosswalk, so it's allowed for filtering. It isn't allowed for scope checks (§4.3): a mandate scope in ISCO-08 matches only ISCO-08 entries.

Filters are values, not code-set-qualified objects, so the provider tells them apart by form: a URI starting `http://data.europa.eu/esco/occupation/`, a one- to four-digit number, or an O\*NET-SOC pattern.

### 6. Schemas and examples

- `schemas/job-posting.json`: `occupationalCategory[].codeValue` accepts an ESCO occupation URI and a four-digit ISCO-08 code. No pattern is enforced on `inCodeSet`.
- `examples/job-posting.json`: add a posting carrying both an ESCO entry and an O\*NET-SOC entry for the same occupation.
- `examples/responses/search-response.json`: add a job with only an ISCO-08 entry.

## Security and privacy considerations

- **Scope widening through crosswalks.** If agents could treat a "close" crosswalk match as a scope match, a mandate for one occupation could authorize applications to another. §4.3 forbids this.
- **Code set shopping.** A provider might add an entry in a second code set to reach agents or mandates it wouldn't otherwise reach. RFC 0009 §1.2.6 ("never as a lever") applies to every code set, and §3.2 requires each entry to be the provider's own classification.
- No candidate data is involved. The change concerns posting data only.

## Affected areas

- Core spec (`spec/ojcp.bs`): the `occupationalCategory` section added by RFC 0009 gains the two code sets and §3 to §5.
- RFC 0008's scope check: "primary code" becomes "primary code in the scope's code set".
- Conformance suite: new fixtures for a crosswalked scope match (fails), an ESCO dotted code used as `codeValue` (fails), an ISCO-08 minor group in a posting (fails), and a posting with ESCO and O\*NET-SOC entries matched against a scope in each (passes in each).
- Further fixtures, so that the rules can be tested rather than read:
  - a posting whose ESCO entry names an older edition than the consumer supports (the consumer ignores the entry unless it recognises that edition);
  - an entry in an unknown code set (ignored, never an error);
  - a posting with both an ESCO and an ISCO-08 entry (each code set is read on its own);
  - a consumer that recognises only one of the code sets (uses its own, ignores the other);
  - an ESCO entry whose occupation is valid but whose ISCO-08 entry on the same posting names a different unit group than ESCO assigns (the ISCO-08 filter uses the ISCO-08 entry; neither entry is corrected from the other);
  - a standing mandate scoped in ESCO meeting a posting with only an ISCO-08 entry (outside the scope: unclassified for that mandate).

## Alternatives considered

- **ISCO-08 only.** Simpler, and global. Rejected as the only addition: 436 unit groups are too coarse for many searches and mandates ("nursing professionals" covers specialist nurses and advanced practitioners), and ISCO-08 titles aren't published in all EU languages by the ILO.
- **ESCO only.** Rejected: countries outside the EU that use ISCO-08 directly would gain nothing, and providers would lose an honest coarse code.
- **National classifications** (such as COR in Romania, KldB in Germany). Rejected for now. There are dozens, and EURES already maps them to ESCO.
- **Require O\*NET-SOC alongside ESCO.** Rejected: it would push non-U.S. providers to classify local roles into U.S. categories, which RFC 0009's "no guessing" rule is designed to prevent.

## Breaking changes

- None for providers. Both code sets are optional, and postings with only O\*NET-SOC entries are unaffected.
- Consumers that assumed a single entry is always O\*NET-SOC must check `inCodeSet`, as RFC 0009 already requires.
- RFC 0009's limit of three entries in total becomes three per code set.

## Open questions

1. **ESCO identifier.** Is `…/concept-scheme/occupations#v1.2.1` the right form, or should OJCP use a resolvable URL for the version page?
2. **ESCO versions.** When ESCO publishes v1.3, should consumers accept codes from earlier versions for a transition period? ESCO concept URIs are persistent, so most codes carry over unchanged.
3. **ISCO-08 licensing.** The ILO publishes ISCO-08 under its own copyright. Does OJCP need written confirmation that four-digit codes and titles can be carried in postings, or is ESCO's bundled ISCO-08 hierarchy enough?
4. **ISCO-08 revision.** The ILO is revising ISCO-08. A later RFC would add the new edition as a separate identifier, as RFC 0009 does for SOC.
5. **Language of `name`.** Should `name` be in the posting's language, in English, or both (`name` plus an OPTIONAL `alternateName`)?
6. **Core or extension?** This draft places the code sets in core, next to RFC 0009's `occupationalCategory`. If the maintainers prefer an optional extension or a documented convention, the text can move without changing the rules.

## Interests

ReLoop.me, operated by ZORRI S.R.L., the author's company, reads job ads in several EU countries and uses ESCO in its products. Its Role Quick Check is listed in ADOPTERS.md as Evaluating. ESCO codes on postings would make that kind of reading easier. The author's company also publishes a free, illustrative classifier that applies these rules to one posting (Apache-2.0); it is not part of this proposal, and the RFC does not depend on it. The author invites co-sponsors, particularly from EU job boards, public employment services and candidate-side seats.

## For maintainers: comment period and resolution

Per CONTRIBUTING.md: open for community review for 30 days from the date the pull request is opened, then resolved by the steering committee.
