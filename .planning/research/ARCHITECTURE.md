# Architecture Research: Customer Voice CR Intake

## Components

1. **Demo Context Store**
   - Seeded Peloton SFMC project context.
   - Mirrors Nitro/Rocketlane payload shapes.

2. **Lovable UI**
   - Project context panel.
   - Customer voice intake.
   - Transcript and clarifying Q&A.
   - Impact analysis preview.
   - PM approval dashboard.

3. **Voice Layer**
   - ElevenLabs live agent if available.
   - Pre-recorded clip/transcript fallback if latency or access fails.

4. **Reasoning Layer**
   - Claude prompt and JSON schema.
   - Inputs: project context, request transcript, clarifying answers.
   - Outputs: scope delta, questions, estimates, risks, recommendation, Rocketlane payload.

5. **Rocketlane Action Layer**
   - Create real pending CR/task/form if credentials allow.
   - Otherwise render exact create payload and local created state.

## Data Flow

1. Lovable loads seeded or live project context.
2. Customer speaks request through ElevenLabs.
3. Transcript is sent to Claude with project context.
4. Claude returns clarifying questions.
5. Customer answers questions by voice or fallback typed input.
6. Claude returns final structured impact JSON.
7. Lovable displays impact and evidence.
8. PM clicks Create Pending CR.
9. Rocketlane receives the record or fallback payload is shown.

## Suggested Build Order

1. Seeded context and Claude schema.
2. Lovable UI with static states.
3. Claude analysis over seeded context.
4. ElevenLabs voice loop.
5. Rocketlane writeback/fallback.
6. Demo rehearsal and polish.
