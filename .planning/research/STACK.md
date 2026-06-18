# Stack Research: Customer Voice CR Intake

## Recommended Stack

- **Lovable**: primary app surface for customer voice intake, Nitro evidence, impact preview, and PM approval dashboard.
- **Claude API**: reasoning layer for scope comparison, clarifying question generation, structured impact JSON, and Rocketlane payload creation.
- **ElevenLabs**: voice agent for customer request capture, clarification loop, and summary readback.
- **Nitro**: context layer for meeting summaries, email summaries, company context, project signals, company signals, and documentation pages.
- **Rocketlane Platform**: system of record for pending CR/task/form creation, project context, milestones, owners, and risks.
- **Seeded JSON fallback**: required for Nitro/Rocketlane/ElevenLabs account gaps during the live hackathon.

## What Not To Use

- Do not build a generic multi-tenant SaaS app.
- Do not build a full change-request workflow engine.
- Do not hand-roll voice infrastructure beyond the ElevenLabs integration/fallback.
- Do not depend on live credentials for the only demo path.

## Confidence

High. This stack comes directly from the hackathon guide and the selected office-hours design.
