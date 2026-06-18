# Feature Research: Customer Voice CR Intake

## Table Stakes

- Project context screen showing current scope, out-of-scope items, timeline, and risks.
- Voice capture for the customer change request.
- Clarifying questions before impact analysis.
- Scoped-vs-new comparison.
- Time, cost, milestone, and risk estimate.
- Pending human approval output in Rocketlane or Rocketlane-shaped fallback.
- Demo fallback mode with seeded data.

## Differentiators

- Agent challenges the customer request instead of blindly recording it.
- Impact estimate changes based on clarifying answers.
- Evidence panel ties every conclusion back to Nitro-style project context.
- Final output is approval-ready for the PM, not just a transcript.

## Anti-Features

- Auto-approval of CRs.
- Generic voice form without project context.
- Long setup or authentication ceremony in the demo.
- Overly theatrical roleplay that hides the Rocketlane workflow.

## Feature Dependencies

- Project context must exist before scope comparison.
- Clarifying questions depend on the initial Claude scope-delta analysis.
- Rocketlane payload depends on the final impact JSON.
