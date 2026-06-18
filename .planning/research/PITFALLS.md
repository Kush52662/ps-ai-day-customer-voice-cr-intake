# Pitfalls Research: Customer Voice CR Intake

## Pitfall: Generic AI Intake Form

Warning sign: the demo mostly captures a transcript and summarizes it.

Prevention: show in-scope/out-of-scope evidence before the CR is created.

## Pitfall: Tool Stuffing

Warning sign: ElevenLabs or Lovable appear only because the hackathon requires them.

Prevention: ElevenLabs must ask clarifying questions; Lovable must be the operating console.

## Pitfall: Unverified Real-World Claim

Warning sign: saying Peloton implemented Salesforce Marketing Cloud exactly this way.

Prevention: label Peloton/SFMC as realistic fictionalized demo context.

## Pitfall: Live Credential Failure

Warning sign: no demo if Nitro, Rocketlane, Lovable, or ElevenLabs access breaks.

Prevention: seeded JSON and exact fallback payloads for every external dependency.

## Pitfall: Overbuilding

Warning sign: building auth, database, admin, settings, and generic CR workflows.

Prevention: build one end-to-end CR scenario only.
