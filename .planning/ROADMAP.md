# Roadmap: Customer Voice CR Intake

## Overview

Hackathon build. One scenario. One end-to-end demo. No platform roadmap.

## Phases

### Phase 1: ElevenLabs Voice Agent

**Goal:** Prove the voice agent can clarify a customer change request and read back the CR summary.
**Mode:** mvp

**Requirements:** DEMO-04, DEMO-05

**Success Criteria**:
1. ElevenLabs voice agent asks the three clarifying questions.
2. ElevenLabs voice agent captures or accepts answers for each question.
3. ElevenLabs voice agent reads back the proposed CR summary and approval recommendation.
4. A typed or pre-recorded fallback exists if live ElevenLabs access fails.

**UI hint:** yes

### Phase 2: Build the Working Demo Flow

**Goal:** Wrap the voice agent in the Lovable demo app, add Nitro context, Claude impact analysis, and Rocketlane pending CR output.
**Mode:** mvp

**Requirements:** DEMO-01, DEMO-02, DEMO-03, DEMO-06, DEMO-07

**Success Criteria**:
1. Nitro-style seed data includes in-scope work, out-of-scope work, timeline, risks, and evidence.
2. Lovable app shell shows project context panel, voice intake surface, impact preview, and PM approval action.
3. Customer request is captured or loaded.
4. Claude impact panel shows scope delta, estimate, risks, and recommendation.
5. Create action produces a Pending Human Approval Rocketlane record or exact fallback payload.

**UI hint:** yes

### Phase 3: Rehearse and Fallback-Proof

**Goal:** Make the demo survive the room.
**Mode:** mvp

**Requirements:** DEMO-08

**Success Criteria**:
1. Full demo runs in 3 minutes.
2. Nitro, ElevenLabs, Lovable, and Rocketlane fallbacks are ready.
3. Presenter can explain each tool’s role in one sentence.

**UI hint:** yes

## Requirement Coverage

| Requirement | Phase | Status |
|-------------|-------|--------|
| DEMO-01 | Phase 2 | Pending |
| DEMO-02 | Phase 2 | Pending |
| DEMO-03 | Phase 2 | Pending |
| DEMO-04 | Phase 1 | Pending |
| DEMO-05 | Phase 1 | Pending |
| DEMO-06 | Phase 2 | Pending |
| DEMO-07 | Phase 2 | Pending |
| DEMO-08 | Phase 3 | Pending |

## Validation

- v1 requirements covered: 8/8
- Unmapped requirements: 0
- Recommended next command: `$gsd-plan-phase 1`
