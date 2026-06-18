# AGENTS.md

Be concise. Less is more.

## Project Context

This repo is for PS AI Build Day.

Current project: Customer Voice CR Intake.

Core value: turn casual customer change requests into scoped, estimated, approval-ready Rocketlane CRs without letting scope creep slip through email or calls.

Selected demo: fictionalized Peloton Salesforce Marketing Cloud implementation. Do not claim Peloton actually ran this exact project.

## GSD Workflow

- Project context: `.planning/PROJECT.md`
- Requirements: `.planning/REQUIREMENTS.md`
- Roadmap: `.planning/ROADMAP.md`
- State: `.planning/STATE.md`
- Research: `.planning/research/`

Next command after initialization:

`$gsd-plan-phase 1`

## Build Constraints

- Build a thin end-to-end walking skeleton for the hackathon.
- Use Lovable as the interface layer if sandbox access is available: working web app, context panel, voice intake surface, impact preview, and PM approval action.
- Use Nitro as the context layer: project scope, exclusions, timeline, risks, and evidence.
- Use Claude as the reasoning layer: scope delta, estimate, risks, recommendation, and Rocketlane payload.
- Use seeded fallback data for Nitro, Rocketlane, and ElevenLabs if credentials are incomplete.
- ElevenLabs must ask clarifying questions, not just narrate.
- Rocketlane output must be Pending Human Approval, never auto-approved.
- Keep every screen tied to the single Peloton SFMC inactive-member winback CR scenario.

## Skill Routing

When the user's request matches an available skill, invoke it.

Key routing:
- Project lifecycle → `$gsd-*`
- Ideation/scoring/judging/pitch → hackathon skills in `.agents/skills/`
- Gmail checks/sending → Gmail connector
- Build planning → `$gsd-plan-phase`
- UI phase planning → `$gsd-ui-phase`
- Review → `$gsd-review` or `$gsd-code-review`
