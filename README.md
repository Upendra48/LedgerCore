# LedgerCore

An event-sourced, double-entry ledger, modeled the way real banks do it: as an **immutable stream of events**, never a mutable balance column.

> **Status:** 🚧 In development. See the [roadmap](#roadmap).

## Why this project

A CRUD `accounts` table with a `balance` column loses history and invites bugs such as lost updates, partial transfers, and silent corruption. LedgerCore takes the opposite approach:

- **History is the source of truth.** Every balance change is an append-only event.
- **Balances are derived.** Current and point-in-time balances are computed from events.
- **Money is conserved.** Every transaction has matching debits and credits that sum to zero.
- **Invalid transactions are rejected atomically.** No partial transfers.
- **Everything is auditable.** Any balance can be explained from its event history.

## Core features

1. Immutable, append-only event store (enforced at the database level)
2. Double-entry bookkeeping with zero-sum validation
3. Derived balances, rebuildable from events
4. Point-in-time queries ("balance as of last Tuesday")
5. Atomic invariant enforcement (e.g. no overdraft on non-credit accounts)
6. Audit-trail endpoint with a running balance per event
7. Safe concurrent transfers, with no lost updates
8. Idempotent writes via `Idempotency-Key`

**Stretch goals:** balance snapshotting and multi-currency ledgers with exchange-rate-aware transfers.

## Tech stack

- **API:** Python, FastAPI
- **Database:** PostgreSQL
- **Containerization:** Docker / Docker Compose

## Getting started

> Setup instructions will be added once the Phase 0 skeleton lands.

```bash
git clone https://github.com/<Upendra48>/ledgercore.git
cd ledgercore
docker compose up --build
```

Once running, interactive API docs will be at `http://....../docs`.

## Design principles

- Money is stored as **integer minor units**, never floats.
- Corrections are **compensating events**, never edits or deletes.
- The domain layer is pure logic with no I/O, which keeps it fast to test.
- Correctness is proven with property-based and concurrency tests, not just examples.

## Roadmap

- [ ] Phase 0: Project skeleton, Docker Compose, CI
- [ ] Phase 1: Append-only event store
- [ ] Phase 2: Double-entry domain core
- [ ] Phase 3: Derived balances and replay
- [ ] Phase 4: Point-in-time queries and audit trail
- [ ] Phase 5: Concurrency safety and idempotency
- [ ] Phase 6: Hardening and reversals
- [ ] Stretch: Snapshots, multi-currency

## Documentation

- Product Requirements Document: 
- Architecture Decision Records: `docs/adr/` (coming soon)

## License

MIT (or your preferred license)
