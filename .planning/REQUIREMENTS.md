# Requirements: Customer Voice CR Intake

**Defined:** 2026-06-18
**Core Value:** Turn casual customer change requests into scoped, estimated, approval-ready Rocketlane CRs without letting scope creep slip through email or calls.

## v1 Requirements

### Demo Context

- [ ] **CTX-01**: User can view the Peloton SFMC implementation context with project phase, go-live timing, scoped items, explicit exclusions, risks, and prior context.
- [ ] **CTX-02**: User can see which Nitro-style evidence supports the current project context.
- [ ] **CTX-03**: User can run the demo from seeded context if live Nitro access is unavailable.

### Voice Intake

- [ ] **VOICE-01**: User can start a customer voice CR intake flow.
- [ ] **VOICE-02**: User can capture or load the inactive-member winback request transcript.
- [ ] **VOICE-03**: ElevenLabs asks clarifying questions about channel, inactivity thresholds, and discount launch requirement.
- [ ] **VOICE-04**: User can use a typed or pre-recorded fallback if ElevenLabs is unavailable.

### Impact Analysis

- [ ] **IMPACT-01**: Claude compares the customer request against current scope and identifies the scope delta.
- [ ] **IMPACT-02**: Claude returns structured JSON containing clarifying questions, estimates, risks, recommendation, and Rocketlane payload.
- [ ] **IMPACT-03**: User can view estimated time impact for email-only batch, real-time discount logic, and SMS/push variants.
- [ ] **IMPACT-04**: User can view a recommendation that the CR requires human approval before launch inclusion.

### Rocketlane Output

- [ ] **RL-01**: User can create a pending approval CR/task/form with title, source, transcript, scope delta, estimate, risks, owner, and evidence.
- [ ] **RL-02**: User can see an exact Rocketlane create payload if live writeback is unavailable.
- [ ] **RL-03**: Created output is marked Pending Human Approval and never auto-approved.

### Demo Readiness

- [ ] **DEMO-01**: User can complete the full demo flow in 3 minutes.
- [ ] **DEMO-02**: User can show a fallback path for Nitro, ElevenLabs, and Rocketlane without changing the story.
- [ ] **DEMO-03**: User can explain how each hackathon tool is used and why it matters.

## v2 Requirements

### Expansion

- **EXP-01**: Support multiple CR scenarios beyond inactive-member winback.
- **EXP-02**: Pull real Nitro/Rocketlane data for arbitrary projects.
- **EXP-03**: Add configurable rate cards and margin rules.
- **EXP-04**: Add Slack/email ingestion for casual CR detection.
- **EXP-05**: Add approval workflow notifications after CR creation.

## Out of Scope

| Feature | Reason |
|---------|--------|
| Real Peloton production data | Not available and not needed for hackathon demo |
| Verified Peloton SFMC implementation claim | Publicly unverified; use fictionalized realistic scenario |
| Full CR lifecycle management | Hackathon scope is intake, impact analysis, and pending approval creation |
| Auto-approval | Violates trust boundary and weakens PS credibility |
| Generic multi-account support | One strong story beats a shallow generic product |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| CTX-01 | Phase 1 | Pending |
| CTX-02 | Phase 1 | Pending |
| CTX-03 | Phase 1 | Pending |
| VOICE-01 | Phase 2 | Pending |
| VOICE-02 | Phase 2 | Pending |
| VOICE-03 | Phase 3 | Pending |
| VOICE-04 | Phase 3 | Pending |
| IMPACT-01 | Phase 2 | Pending |
| IMPACT-02 | Phase 2 | Pending |
| IMPACT-03 | Phase 2 | Pending |
| IMPACT-04 | Phase 2 | Pending |
| RL-01 | Phase 4 | Pending |
| RL-02 | Phase 4 | Pending |
| RL-03 | Phase 4 | Pending |
| DEMO-01 | Phase 5 | Pending |
| DEMO-02 | Phase 5 | Pending |
| DEMO-03 | Phase 5 | Pending |

**Coverage:**
- v1 requirements: 17 total
- Mapped to phases: 17
- Unmapped: 0

---
*Requirements defined: 2026-06-18*
*Last updated: 2026-06-18 after initialization*
