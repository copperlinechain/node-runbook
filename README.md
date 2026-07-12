# node-runbook

Operational runbook. Written so someone woken at 03:00 can follow it without
context.

## Contents

- `bootstrap.md` — clean host to synced node
- `upgrade.md` — coordinated binary upgrade with rollback
- `recover.md` — recover from corrupted state or lost signer
- `rotate.md` — rotate keys and peers without downtime
- `incident.md` — what to do when the validator misses blocks

## Ground rules

1. Never restart a signer twice in one height window.
2. Snapshot before every upgrade.
3. Announce maintenance in the operator channel first.
4. Rollback plan written before any change is applied.
