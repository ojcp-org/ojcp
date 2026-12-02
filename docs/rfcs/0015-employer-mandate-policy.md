---
name: RFC Proposal
about: Propose a substantive change to the OJCP specification
labels: rfc
---

## RFC: Employer mandate policy — let each employer on a shared job site decide how agents may apply to it

- **Authors:** Austin Anderson, Recruitics; Tom Chevalier, Tink
- **Status:** Draft
- **Created:** 2026-11-16 (revised 2026-12-02 to fold in RFC 0016, [#58](https://github.com/ojcp-org/ojcp/pull/58))
- **Resolves:** the follow-up recorded in [decision 0008](../decisions/0008-standing-mandates.md), raised by Tom Chevalier on [PR #40](https://github.com/ojcp-org/ojcp/pull/40)
- **Related:** RFC 0003 (action-bound user mandates), RFC 0004 (agent-scoped job visibility), RFC 0005 (inline rendering via MCP Apps), RFC 0008 (standing mandates), RFC 0009 (binding actions), RFC 0012 (signed job postings), RFC 0013 (wallet credential presentation)

## Summary

RFC 0008 lets a person give an AI agent a standing permission: "apply to jobs like these, at most two per company, until March." A job site can decide not to accept those permissions, but it decides for every employer it hosts at once. Many employers hire through the same applicant tracking system or job board, and one of them may not want automated applications at all while the others are happy to receive them.

This proposal lets **each employer** set its own rule, and makes the job site enforce it:

- **An employer can turn standing permissions off,** or limit them further than the site does (for example, one application per person instead of three).
- **An employer can ask that a person approve each application.** The agent sends the person to the job site's own approval page for that application. The page shows the employer, the job and any legal terms, and the person approves with a method the employer accepts: a passkey (Face ID, fingerprint or a security key) or a code texted to their own mobile number. The person can also say "skip this one".
- **The rule travels with the job,** so an agent knows before it starts an application, and a job board passing the job along can't quietly drop it.
- **The job site checks the rule itself** when an application starts and again when it's submitted. An agent that ignores the rule gets its application refused.

For example, Globex and Initech both hire through the same ATS. Initech accepts standing permissions. Globex has had a flood of low-quality automated applications and says "a person must approve each one." An agent working under a standing permission skips Globex's jobs, or asks its user whether to apply to this one. Jordan, a home-health aide without a passkey, gets a link to Globex's approval page on the ATS. It shows "Globex – Home Health Aide (Tampa)", texts a code to her phone, and she types it in. Initech's jobs are unaffected.

## Motivation

RFC 0008 §9 puts the standing-mandate policy in the provider's manifest (`auth.user_mandates`). A manifest describes a whole origin. On a multi-tenant ATS or a job board the origin serves many employers, so the manifest can only state the provider's rule, not each employer's.

Tom Chevalier asked on PR #40 that a provider be able to refuse standing mandates "either universally or per employer". The universal case is covered by RFC 0008. The per-employer case was deferred to this RFC because doing it properly needs more than a flag:

1. **The agent must not be the one enforcing it.** A field in a posting only tells a well-behaved agent what to do. The provider has to check the employer's policy from its own records.
2. **The fallback must not be automatable.** The natural fallback when an employer declines standing mandates is a one-time action mandate (RFC 0003). But RFC 0003 lets the provider admit "a user-controlled key", and nothing guarantees that key is held by the person rather than by the agent platform. An agent could mint one action mandate per job and auto-apply anyway. An employer that asks for per-application approval needs the approval to happen somewhere the agent doesn't control.
3. **One handoff, many methods.** Providers and employers will choose different approval methods. Passkeys are strong but unfamiliar to many job seekers, especially hourly and frontline workers, and need a passkey on each provider. SMS codes are familiar but weaker. If every provider invented its own handoff, agents would need custom code per provider. This RFC standardizes the handoff and leaves the method to the provider and employer.
4. **Approval is also a chance to decline.** Even a verified, qualified candidate may want to skip a role, for example at their current or a former employer. The approval page is where that happens before the agent sends anything.
5. **Some channels are out of reach.** An agent can still scrape an employer's career site and fill in its form like a browser. No protocol prevents that; this RFC covers applications made through OJCP, and says so.

## Proposal

### 1. Terminology

- **Employer mandate policy:** the rules one employer sets for applications made to it under user mandates. It can only be stricter than the provider's policy.
- **Effective policy:** the combination of the provider's policy (`auth.user_mandates` in the manifest) and the employer's policy for the job.
- **Approval page:** a page served by the provider, on the provider's origin, where the candidate reviews one application and approves or declines it.
- **Presence method:** a way of confirming on the approval page that the person approved. This RFC defines `webauthn` (§5) and `otp_sms` (§6).
- **Approval record:** the provider's stored record that a presence method succeeded for one application and one action statement.

### 2. The employer mandate policy object

An employer mandate policy uses the same members as the provider's `auth.user_mandates` block (RFC 0008 §9), plus new members under `action`:

```json
"user_mandates": {
  "types": ["action"],
  "standing": { "max_per_employer": 1, "max_breadth": "narrow" },
  "action": {
    "user_presence": "required",
    "presence_methods": ["webauthn", "otp_sms"]
  },
  "policy_id": "https://ats.example/globex/ojcp/mandate-policy/2026-11"
}
```

- `types`: the mandate types the employer accepts for applications. `["action"]` declines standing mandates.
- `standing.*`: maximums, with the same meaning as the provider's.
- `action.user_presence`: `required` or `optional`. When `required`, every application to this employer needs an approval on the approval page (§4) with an accepted presence method.
- `action.presence_methods`: the presence methods accepted. Absent means `["webauthn"]`. Agents and providers MUST ignore tokens they don't recognize.
- `policy_id`: OPTIONAL. A URL for the employer's human-readable policy.

The provider's manifest uses the same `action` members provider-wide, and declares the methods it can run:

```json
"auth": {
  "user_mandates": {
    "action": {
      "user_presence": "optional",
      "presence_methods_supported": ["webauthn", "otp_sms"],
      "presence_methods": ["webauthn"]
    }
  }
}
```

### 3. Effective policy

The provider computes the effective policy per job, member by member:

| Member | Effective value |
|---|---|
| `types` | intersection of the provider's and the employer's |
| `standing.max_*` | the lower of the two |
| `standing.max_breadth` | the narrower of the two |
| `required_for`, `action_mandate_required_for` | union of the two |
| `action.user_presence` | `required` if either says `required` |
| `action.presence_methods` | the employer's list if set, otherwise the provider's; in both cases only methods in the provider's `presence_methods_supported` |

Except for presence methods, an employer value that would loosen the provider's policy has no effect. An absent employer policy means the provider's policy applies unchanged, so every existing posting keeps today's behavior.

Presence methods are a choice, not a ranking: both confirm that a person approved this application, and the employer picks which it accepts. An employer cannot use a method the provider does not support. If the effective list would be empty, the provider MUST use its own `presence_methods`.

### 4. The approval handoff

The same handoff is used for every presence method, so an agent needs no per-method code.

1. The agent calls `begin_application`. When the effective `user_presence` is `required`, the response includes:

   ```json
   "user_presence": {
     "required": true,
     "methods": ["webauthn", "otp_sms"],
     "approval_url": "https://apply.example-ats.com/approve/app_7f3a",
     "ui_resource": "ui://apply.example-ats.com/approve/app_7f3a"
   }
   ```

   `approval_url` is REQUIRED; `ui_resource` is OPTIONAL (RFC 0005 inline rendering).
2. The agent prepares the final application and computes the action statement for `submit_application` (RFC 0003 §4).
3. The agent sends the person to `approval_url`, adding the SHA-256 digest of the action statement as the `action` query parameter, or renders `ui_resource`.
4. The page MUST show the employer, the job title and each binding action (RFC 0009) before the person approves. It MUST offer **Skip this application** as well as approve. The person picks a method, if more than one is offered, and completes it.
5. The provider writes an approval record, or records that the person declined.
6. The agent calls `submit_application` with its action mandate. The provider reconstructs the action statement from the request and its session state. The presence requirement is satisfied only by a valid approval for this `application_id` whose digest equals the reconstructed action statement: a WebAuthn assertion (§5) carried with the mandate, or an `otp_sms` approval record (§6) held by the provider.
7. If the person declined, the provider refuses the submission with `user_mandate_required` and `details.reason` `declined_by_candidate`, and the agent MUST NOT retry that application without asking the person again.

An action mandate issued by an issuer affiliated with the agent platform (RFC 0008 §2.3) does not satisfy `required` on its own; the approval is what shows a person approved.

### 5. Passkey method (`webauthn`)

A WebAuthn assertion with the *user verified* flag set, whose challenge is the SHA-256 digest of the action statement, made on the approval page. The credential is one the provider has bound to the candidate through its own process (*Mandate Admission*), as for RFC 0008's `jkt` candidate binding.

- The provider MUST verify the assertion against the reconstructed action statement and the candidate's registered credential.

### 6. SMS passcode method (`otp_sms`)

An `otp_sms` approval is valid only when all of the following hold.

**6.1 Bound to one application.** The code is bound to one `application_id` and to the action-statement digest it approves. It is single use and expires after 10 minutes.

**6.2 The candidate's own mobile number.** The provider sends the code to a mobile number the candidate enters or confirms on the approval page.

- The provider SHOULD refuse numbers whose carrier line type is not mobile (for example VoIP numbers), and numbers the agent platform supplies to its users.
- At `submit_application`, the normalized (E.164) number MUST equal the number recorded for the application's candidate. A submission whose number differs does not match the approval record.

**6.3 The message names the action.** The SMS MUST state the agent's name, the employer, the job title, whether the application includes binding actions, and how to stop it. For example:

> [Northstar] wants to submit your application to Globex – Home Health Aide (Tampa). It includes a background-check authorization. Code: 482913. Enter it only on the Globex application page. Not you? Reply STOP.

**6.4 Entered on the provider's page.** The candidate types the code on the approval page or its inline rendering. The code MUST NOT be accepted through any OJCP tool call.

**6.5 Automation signals.** Providers SHOULD treat these as signals and MAY refuse the approval: a code entered within a few seconds of being sent; rapid approvals for the same number; more approvals per number per day than the provider's published limit.

**6.6 Records.** Providers MUST NOT log codes. The approval record stores the `application_id`, the action-statement digest, the method, the normalized number (or a keyed hash of it) and the time.

**6.7 Email is not a presence method.** Email passcodes MUST NOT satisfy `user_presence`. Agent platforms routinely ask for mailbox access, can create and operate addresses at no cost, and forwarding rules make an inbox trivially automatable.

### 7. Where the policy is published

- **In the posting.** JobPosting gains OPTIONAL `employer.user_mandates`, holding the employer mandate policy object. A provider that hosts more than one employer and has an employer policy MUST publish it on that employer's postings.
- **In signed postings.** Under RFC 0012 the member is inside the signature, so a relay can't remove it without breaking the seal.
- **In search.** `search_jobs` gains `filters.accepts_standing_mandates` (boolean). A provider that applies it returns only jobs whose effective `types` includes (or, for `false`, excludes) `standing`.

The posting copy is advisory. §8 is what enforces it.

### 8. Enforcement by the provider

- At `begin_application` and at `submit_application`, the provider MUST compute the effective policy from its own records for the job's employer, not from any copy of the posting the agent holds.
- A request that the effective policy does not allow is refused with `user_mandate_required` and one of these `details.reason` values, which, like RFC 0008's, depend only on published policy or on the candidate's own choice:
  - `standing_not_accepted`: the employer declines standing mandates.
  - `user_presence_required`: no valid approval with an accepted method. The reason does not say which check failed.
  - `declined_by_candidate`: the person chose **Skip this application** (§4).
  - `exceeds_provider_policy`: as in RFC 0008, now measured against the effective policy.
- A policy change between `begin_application` and `submit_application` applies at submission. The provider MUST NOT accept a submission that the policy in force at that moment refuses.
- The provider MUST record, in what it delivers to the employer, which mandate type authorized the application and, where an approval was required, which presence method was used.

### 9. Agent obligations

- An agent acting under a standing mandate MUST NOT start an application to a job whose effective `types` excludes `standing`, where it has the posting's policy.
- It MAY instead ask the person for a one-time approval of that application through §4. It MUST NOT request approval for more than one application at a time.
- It MUST pass `approval_url` to the person unmodified apart from the `action` parameter, and MUST NOT host, proxy or frame the approval page in a way that alters what it shows.
- It MUST NOT complete a presence method on the person's behalf: it MUST NOT ask for, read, relay or fill in an SMS code by any means, including access to the person's messages, and MUST NOT trigger a passkey ceremony itself.

### 10. What this does not cover

This RFC governs applications made through OJCP tools. An agent that fills in an employer's web form like a browser is outside the protocol. Employers that want to restrict that channel need controls on their own form; OJCP's contribution there is that compliant agents identify themselves (RFC 0001) and are credited per agent (RFC 0007), so employers can tell them apart.

### 11. Conformance

New fixtures for the conformance suite:

| Fixture | Setup | Expected |
|---|---|---|
| `employer_declines_standing` | Provider admits standing; job's employer policy `types: ["action"]`; standing mandate presented | Reject, `standing_not_accepted` |
| `employer_cannot_loosen` | Provider `max_per_employer: 1`; employer says 3; second application | Reject, `exceeds_provider_policy` |
| `employer_policy_from_provider_records` | Agent presents a posting copy with the employer policy removed | Reject as if present |
| `policy_changed_mid_session` | Employer switches to `["action"]` after `begin_application` | Reject the standing submission |
| `approval_missing` | `user_presence: required`; no approval | Reject, `user_presence_required` |
| `approval_wrong_action` | Approval recorded for another `application_id`, or another action digest of the same application | Reject |
| `approval_changed_application` | Application data changed after approval | Reject |
| `approval_declined` | Person chose Skip | Reject, `declined_by_candidate` |
| `affiliated_issuer_no_approval` | Action mandate from an affiliated issuer, `user_presence: required`, no approval | Reject |
| `webauthn_valid` | Effective methods include `webauthn`; valid assertion over the action digest | Accept |
| `otp_expired_or_reused` | Code entered after 10 minutes; code used twice | Reject |
| `otp_number_mismatch` | Approved number differs from the application's candidate number | Reject |
| `otp_via_tool_call` | Code supplied in an OJCP tool call | Reject |
| `otp_valid` | `otp_sms` accepted; valid, matching approval | Accept |
| `method_not_accepted` | Effective methods `["webauthn"]` with an `otp_sms` approval, and the reverse | Reject, `user_presence_required` |
| `employer_selects_unsupported` | Provider supports only `webauthn`; employer selects `["otp_sms"]` | Effective methods fall back to the provider's; SMS approval rejected |

## Security and privacy considerations

- **Bypass by re-issuing.** Without §4, an agent platform with an affiliated issuer could mint one action mandate per job. The approval page closes that path for employers that require it, because the agent can't complete it.
- **What each method proves.** A passkey proves the person unlocked a device bound to their account at this provider. An SMS code proves someone with access to that mobile number approved on the provider's page. Neither proves the person is qualified or who they say they are; employers that need that use OJCP Candidate Verification.
- **Agent-controlled phones and numbers.** An agent that controls the candidate's phone, its messages, or a number it issued can defeat `otp_sms`. §9 forbids that, §6.2 asks providers to refuse non-mobile and platform-issued numbers, and §6.5 helps detect automation.
- **Number interception.** SIM swapping and SMS interception are known attacks. Binding each code to one application and action, a 10-minute lifetime and single use limit what an intercepted code can do.
- **Relay through the agent.** Requiring entry on the provider's page, and refusing codes in tool calls, keeps the code out of the agent's channel.
- **Stripping the policy.** Enforcement reads the provider's own records (§8), so removing the field from a relayed posting changes nothing.
- **Disclosure.** An employer's policy is published on its postings. That reveals the employer's stance on automated applications, which is the point. Recording the method used reveals nothing about the candidate beyond the application.
- **Phone numbers.** The provider learns the candidate's mobile number at approval, which it would usually receive in the application anyway. Approval records store the number or a keyed hash, and providers MUST NOT log codes.
- **Off-protocol channels.** §10 states the limit plainly so employers don't rely on this for a channel it doesn't govern.

## Affected areas

- [x] Tool definitions: `begin_application` response gains `user_presence` (`required`, `methods`, `approval_url`, `ui_resource`); `submit_application` presence check (§4); `search_jobs` `filters.accepts_standing_mandates`; new `details.reason` values.
- [x] Core schemas: JobPosting `employer.user_mandates` (core hook, `schemas/job-posting.json`); `schemas/tools/search-jobs-input.json`; `schemas/responses/begin-application.json`.
- [x] Manifest format: `auth.user_mandates.action` gains `user_presence`, `presence_methods` and `presence_methods_supported`.
- [x] Security / privacy model: *OJCP Mandates* gains *Employer Mandate Policy* (§§2–9); *Mandate Admission* notes that an affiliated issuer does not satisfy `user_presence: required`.
- [x] Other: conformance fixtures (§11).

Placement: normative text in the OJCP Mandates extension; core keeps the JobPosting member, the search filter and the `begin_application` response member as hooks.

## Alternatives considered

- **A list of declining employers in the manifest.** Publishes the provider's customer list and grows with every tenant.
- **One origin per employer.** Works where an ATS already gives each employer its own subdomain, but forcing it is a large change for providers that don't.
- **A posting flag that agents honor.** Unenforced; an agent can ignore it.
- **Requiring per-application approval everywhere.** Removes standing mandates for employers that want them.
- **Trusting action mandates without approval.** Leaves the re-issuing bypass open.
- **Passkeys only.** Excludes many candidates and requires a passkey on each provider before applying. Kept as one method rather than the only one.
- **SMS as a separate RFC (the original RFC 0016).** Each method would define its own handoff; agents would need code per method. Folded in so the handoff is shared.
- **Email passcodes.** Readable or operated by agents (§6.7).
- **Wallet presentations (RFC 0013) as a presence method.** Deferred. A wallet the agent platform distributes can sign per-job approvals without the person. A later RFC could admit wallets attested as independent of the agent platform, attested to require user verification on every signature, and required to display and sign the employer, job and binding actions.
- **Authenticator-app codes (TOTP).** Need enrollment per provider, with adoption no better than passkeys.
- **Ranking SMS below passkeys.** Adds a hierarchy employers must interpret, when both serve the same purpose.

## Breaking changes

None. Every addition is OPTIONAL. Providers with no employer policies behave as under RFC 0008. An absent `presence_methods` means `["webauthn"]`. Agents that predate this RFC are refused, fail-closed, only where an employer has set a stricter policy.

## Open questions

1. Should employers be able to allow standing mandates only from agents they name (RFC 0004's agent allowlist), rather than all or none?
2. Should the per-employer count window (RFC 0008 open question 5) be settable per employer here?
3. Should voice-call delivery of the same code be accepted for candidates who cannot receive SMS?
4. Should the provider publish its daily cap on SMS approvals per number (§6.5) in the manifest?
5. Should employers be able to require verified identity (OJCP Candidate Verification) for standing-mandate applications, with the per-employer limit counted per verified person rather than per contact?

Resolved during the comment period: user presence can be set provider-wide in the manifest (§2); wallet presentations are deferred to a later RFC (*Alternatives considered*).

## Interests

Recruitics, Austin Anderson's employer, operates an OJCP provider and a job-distribution business that earns revenue per application, and holds Seat 1 on the steering committee. This RFC lets employers reduce applications made under standing mandates, which bears on that revenue.

Tink, Tom Chevalier's company, works with job candidates and employers and has an interest in approval methods candidates can complete. Tom Chevalier holds Seat 7.

Both authors will recuse from the resolution vote under the Conflict of Interest rules in GOVERNANCE.md. Co-sponsors are invited, particularly from employers, ATS vendors and agent platforms. The shared approval handoff follows a suggestion by Karol Gwaj on PR #58.

## For maintainers — comment period and resolution

Comment period opens: 2026-12-02 (restarted on the revision that folded in RFC 0016; originally opened 2026-11-16)

Comment period closes: 2027-01-01 (30 days)

Resolution:

Decision record:
