# Customer Voice CR Intake

## What This Is

Customer Voice CR Intake is a PS AI Build Day hackathon demo for professional services implementation teams using Rocketlane. A customer asks for a change by voice during a Salesforce Marketing Cloud implementation, and the agent checks Nitro project context, asks clarifying questions with ElevenLabs, analyzes impact with Claude, and creates a pending human-approval change request in Rocketlane.

The demo account is a realistic, fictionalized Peloton Salesforce Marketing Cloud lifecycle migration. Do not claim Peloton actually ran this exact implementation.

## Core Value

Turn casual customer change requests into scoped, estimated, approval-ready Rocketlane CRs without letting scope creep slip through email or calls.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Show clean project context for the Peloton SFMC implementation, including what is in scope and out of scope.
- [ ] Capture a customer voice request for an inactive-member winback journey.
- [ ] Ask clarifying questions before estimating or logging the CR.
- [ ] Compare the request against current scope and explain the scope delta.
- [ ] Generate a time, cost, risk, and milestone impact estimate.
- [ ] Create or simulate a Rocketlane pending approval CR with evidence and structured fields.
- [ ] Provide fallback paths for Nitro, ElevenLabs, and Rocketlane access gaps.
- [ ] Support a 3-minute hackathon demo with a clear judge-facing narrative.

### Out of Scope

- Real Peloton production data — not available and not needed for a credible fictionalized demo.
- Claiming verified Peloton SFMC implementation history — not publicly verified.
- Auto-approving change requests — human approval is the trust boundary.
- Building a full CR management product — the hackathon deliverable is a thin end-to-end walking skeleton.
- Real-time production integrations for all systems — fallbacks are acceptable if payloads match live shapes.

## Context

PS AI Build Day expects a thin end-to-end demo using Nitro, Rocketlane Platform, Claude API, ElevenLabs, and Lovable. Judging weights are Impact 40%, Build Quality 30%, Creativity 20%, and Presentation 10%.

The selected idea came from rejecting generic hackathon concepts and focusing on a realistic PS delivery pain: customers ask for changes casually, PMs miss impact, and vague CRs create scope creep. The demo should prove the agent is not a voice transcription form. It should check project truth, probe for missing details, estimate impact, and stop at human approval.

Demo project:
- Customer account: Peloton, fictionalized for the demo.
- Delivery project: Salesforce Marketing Cloud Lifecycle Migration.
- Phase: UAT prep.
- Go-live: 9 business days away.
- In scope: migrated email lists, onboarding journey, weekly workout recommendation email, milestone emails, nightly batch sync, email only, basic preference center, three templates, UAT for scoped journeys.
- Out of scope: real-time app triggers, SMS/push, discount decisioning, churn prediction, new event streams, extra template variants, legal/finance promo workflows.

Customer voice request:

> Before go-live, can we also add a winback journey? If a member has not taken a class in 14 days, send them a personalized message from their favorite instructor, recommend a live class, and if they are inactive for 30 days, offer a one-month discount. We need it in this launch.

Expected impact analysis:
- Email-only batch journey: +24-36 hours, +3-5 business days.
- Real-time app behavior plus discount logic: +48-80 hours, +7-12 business days.
- SMS/push included: +16-24 hours.
- Recommendation: create a pending CR; do not include in launch scope without approval.

## Constraints

- **Timeline**: Same-day hackathon demo — must prioritize the walking skeleton over polish.
- **Tooling**: Lovable is preferred for the UI, but access may be delayed; local app fallback is acceptable.
- **Nitro Access**: May be incomplete — seeded Nitro-style context JSON must be available.
- **Rocketlane Access**: Account may be incomplete — create a real record if possible, otherwise show the exact create payload and local created state.
- **ElevenLabs**: Must be used for clarifying voice interaction, not decorative narration.
- **Trust Boundary**: CRs must be pending human approval, not automatically approved.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Use Approach B from office-hours | Best balance of hackathon relevance, stack coverage, and feasibility | — Pending |
| Use Peloton SFMC as fictionalized demo account | Realistic lifecycle marketing scenario; public evidence supports Peloton email segmentation behavior but not this exact SFMC implementation | — Pending |
| Model Rocketlane output as pending CR/task/form if no native CR object exists | Keeps the system-of-record action credible despite API uncertainty | — Pending |
| Preserve seeded fallback payloads for Nitro/Rocketlane/ElevenLabs | Prevents live credential issues from blocking the demo | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `$gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `$gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-06-18 after initialization*
