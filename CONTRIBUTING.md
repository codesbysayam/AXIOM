# Contributing to AXIOM

AXIOM is an operations-control-plane concept for governed agent workflows. Changes should preserve explicit policy boundaries, human authority over high-impact actions, and auditable execution state.

## Development setup

```bash
npm install
npm run dev
```

Use the local URL printed by Vite.

## Validation

```bash
npm run lint
npm run build
```

The lint script runs TypeScript type-checking; the build script creates the production Vite bundle. State clearly if a check was not run.

## Governance invariants

- Agent planning must not be conflated with permission to execute.
- High-impact actions must pass through the configured human approval gate.
- Policy decisions should expose the rule, observed value, threshold, and outcome.
- Use idempotency controls for retriable external mutations.
- Record failures and rollback outcomes explicitly; never label an unverified rollback successful.
- Treat audit hashes as integrity evidence, not proof that the underlying action was correct.
- Do not expose secrets, credentials, or sensitive payloads in logs or audit views.

## Pull request checklist

- [ ] Describe the workflow state or operator problem being addressed.
- [ ] Identify affected policy rules and risk tiers.
- [ ] Include the expected lifecycle transitions.
- [ ] Cover approval, rejection, timeout, failure, and retry paths where relevant.
- [ ] Add tests for policy decisions and state transitions.
- [ ] Run TypeScript checks and production build.
- [ ] Update threat-model, audit, or operator documentation when behaviour changes.

## Security and responsible operation

Keep credentials in environment variables or a managed secret store. Use test accounts and sandbox systems for development. Never use real financial, production, or customer data in fixtures. Any implementation that can trigger external side effects must make its authority boundary and failure behaviour explicit.
