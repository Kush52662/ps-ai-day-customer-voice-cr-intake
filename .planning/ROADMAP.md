# Roadmap: Customer Voice CR Intake

## Overview

Build a thin end-to-end hackathon demo for a voice-led, context-aware change request intake agent. The roadmap is MVP-mode: each phase must leave the demo more runnable than before.

## Phases

### Phase 1: Demo Context Foundation

**Goal:** Establish credible Peloton SFMC implementation context and fallback data.
**Mode:** mvp

**Requirements:** CTX-01, CTX-02, CTX-03

**Success Criteria**:
1. Seeded context includes in-scope items, out-of-scope items, timeline, risks, and evidence.
2. Context can be rendered without any live Nitro or Rocketlane access.
3. Evidence labels make clear what the agent is using to decide scope.

**UI hint:** yes

### Phase 2: Scope Delta and Impact Engine

**Goal:** Convert the customer request and context into structured Claude impact analysis.
**Mode:** mvp

**Requirements:** IMPACT-01, IMPACT-02, IMPACT-03, IMPACT-04, VOICE-01, VOICE-02

**Success Criteria**:
1. Demo accepts the inactive-member winback request transcript.
2. Claude or a compatible local stub returns structured JSON with scope delta, estimates, risks, recommendation, and Rocketlane payload.
3. UI shows the difference between current scope and the requested CR.
4. Recommendation clearly says human approval is required.

**UI hint:** yes

### Phase 3: ElevenLabs Clarification Loop

**Goal:** Make voice central by having ElevenLabs ask targeted clarifying questions.
**Mode:** mvp

**Requirements:** VOICE-03, VOICE-04

**Success Criteria**:
1. ElevenLabs asks the three required questions about channel, thresholds, and discount timing.
2. User answers are reflected in the final impact analysis.
3. A typed or pre-recorded fallback keeps the demo moving if ElevenLabs access or latency fails.

**UI hint:** yes

### Phase 4: Rocketlane Pending CR Output

**Goal:** Create or convincingly simulate the Rocketlane pending approval record.
**Mode:** mvp

**Requirements:** RL-01, RL-02, RL-03

**Success Criteria**:
1. Pending CR/task/form includes title, source, transcript, scope delta, estimate, risk, owner, and evidence.
2. Live Rocketlane writeback is used if available.
3. Fallback shows the exact create payload and a local Pending Human Approval state.
4. No path auto-approves the CR.

**UI hint:** yes

### Phase 5: Demo Polish and Rehearsal

**Goal:** Make the 3-minute judging demo tight, resilient, and tool-relevant.
**Mode:** mvp

**Requirements:** DEMO-01, DEMO-02, DEMO-03

**Success Criteria**:
1. Demo can be completed in 3 minutes.
2. Presenter can explain Nitro, Rocketlane, Claude, ElevenLabs, and Lovable roles in one sentence each.
3. Fallback mode is rehearsed and does not look like a failure.
4. Final story maps to hackathon scoring: impact, build quality, creativity, presentation.

**UI hint:** yes

## Requirement Coverage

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

## Validation

- v1 requirements covered: 17/17
- Unmapped requirements: 0
- Recommended next command: `$gsd-plan-phase 1`
