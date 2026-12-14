# Restaurant Manager: instructions for Claude

This file is loaded at the start of every session. It holds the rules. The detail lives in `docs/`.

## What this project is

A restaurant system made of three programs that share one PostgreSQL database:

| Part | Folder | Tech | Who uses it |
|---|---|---|---|
| **POS** (point of sale) | `crates/pos` | Rust + GPUI desktop app | Waiters, bartenders, managers, trainees, on the floor |
| **Server** (API) | `crates/server` | Rust + axum + sqlx | Both front-ends. It is the only thing that talks to Postgres |
| **Admin** (back office) | `web/` | React + TypeScript + Vite | Owner and managers, in a browser |
| Shared types | `crates/domain` | Rust | Server and POS. TS types are generated from it for `web/` |

## Read before you work

| Doc | Read it when |
|---|---|
| `docs/SPEC.md` | Always, for the feature you are touching. It is the product spec and covers features, flows and permissions |
| `docs/ARCHITECTURE.md` | You touch the code structure, data model, API, sync or performance |
| `docs/DECISIONS.md` | Before you make a choice that may already be settled |
| `docs/QUESTIONS.md` | Before you build something that depends on an open question |
| `docs/ROADMAP.md` | To find out what milestone we are in and what comes next |

## Ground rules

1. **The spec is the source of truth.** If a request contradicts `docs/SPEC.md` or `docs/DECISIONS.md`, say so before you code. Then, if the user confirms, update the doc in the same change.
2. **Open questions.** If a task depends on an *open* item in `docs/QUESTIONS.md`, use the "Proposed default" written there and tell the user you did. Never silently invent a different answer.
3. **Record decisions.** When the user settles something, add an entry to `docs/DECISIONS.md` and mark the question answered in `docs/QUESTIONS.md`. When you find a new problem or ambiguity, add it to `docs/QUESTIONS.md`.
4. **Keep the docs current.** A change that alters behaviour, schema, API or the roadmap status updates the matching doc in the same change.
5. **Code, comments, docs, commits and identifiers are in English.** UI strings go through the i18n layer (see SPEC §10).

## Non-negotiable technical rules

### Everywhere
- **Money is an integer of minor units** (`i64` in Rust, `bigint` in SQL, `number` in TS, e.g. 12.50 PLN = `1250`). Never `f32`/`f64`/`float`. Ingredient quantities and unit costs use `NUMERIC` in SQL and `rust_decimal` in the server. The POS never deals with costs.
- **Time.** Timestamps are `timestamptz`, stored in UTC. A "business day" is computed in the restaurant time zone with the day-cutoff hour (see SPEC §8).
- **IDs** are UUID v7. Tabs, tab items, payments and waste entries get their IDs **on the client**, so every write is idempotent and safe to retry.
- **Writes go through the server only.** Nothing else writes to Postgres directly, because the server is what emits change events.
- **Every multi-row business write is one SQL transaction.** For example, paying a bill inserts payments, closes the tab and writes stock movements in a single transaction.
- **Anything that money or stock depends on is append-only, with an audit trail.** Voids, price overrides, discounts and stock adjustments record who did it, when and why. Nothing is deleted outright.

### POS (`crates/pos`): performance is the top priority
- Never block the UI thread. All network and file I/O runs on GPUI's background executor or the dedicated sync thread. `render()` must not do I/O, sorting of large data or heavy allocation.
- Use `SharedString` / `Arc` for menu data that is rendered many times. Don't clone `String`s in render paths.
- Long lists use virtualized lists (`uniform_list` / `list`).
- Optimistic UI: apply the change locally, queue it in the outbox, sync in the background (ARCHITECTURE §4).
- **Dependency budget.** No async runtime (no tokio) in the POS. HTTP goes through blocking `ureq` on background threads. Adding any new crate to the POS needs a one-line justification in the PR/commit message and in `docs/DECISIONS.md` if it is significant. Prefer std.
- Keep to the performance budgets in ARCHITECTURE §5. If a change could affect them, measure.
- No images in the POS (text and colour only) unless a decision says otherwise.

### Server (`crates/server`)
- axum + sqlx with compile-time checked queries (`query!` / `query_as!`). Migrations go in `migrations/` (sqlx migrate). They are append-only: never edit a migration that has been applied.
- Business logic lives in Rust service functions, not in DB triggers. Constraints such as FKs, CHECKs and unique indexes do belong in the DB.
- Permission checks happen on the server for every endpoint. Client-side checks are only there for the UI.

### Admin web (`web/`)
- TypeScript `strict`. API types are generated from `crates/domain` (`ts-rs`). Don't hand-write duplicates.
- Data fetching uses TanStack Query. Don't add a global state library unless a decision says to.

## Commands
_(Fill these in as the project is scaffolded in milestone M0.)_
- `cargo build --release -p pos`: POS release build
- `cargo test --workspace`: Rust tests (server DB tests need `DATABASE_URL`)
- `cd web && npm run dev` / `npm test`

## Working style for every task
1. Identify the milestone and spec sections involved, and read them.
2. Check `docs/QUESTIONS.md` for blockers. Use the proposed defaults and say so.
3. Implement with tests: domain logic gets unit tests, server endpoints get sqlx DB tests.
4. Update docs (SPEC / ARCHITECTURE / DECISIONS / ROADMAP status) in the same change.
5. Summarise what changed and which proposed defaults you assumed.
