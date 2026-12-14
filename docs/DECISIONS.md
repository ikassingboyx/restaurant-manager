# Decision log

Newest entries go at the bottom. Format: `D-nnn · date · status (accepted / proposed / superseded by D-xxx)`, then the decision and why.
"Proposed" means Claude chose it while drafting the spec and the user has not confirmed it yet. Treat it as the current plan anyway.

---

**D-001 · 2026-12-14 · accepted (user)**
Two front-ends, a Rust GPUI POS and a React Admin, on top of PostgreSQL.

**D-002 · 2026-12-14 · proposed**
A Rust **axum server** sits between both front-ends and Postgres, and no client gets DB credentials.
*Why:* it keeps secrets off the terminals, enforces permissions and business logic in one place, and can push change events.

**D-003 · 2026-12-14 · proposed**
The POS loads all the reference data (catalog, floor, staff, open tabs) at startup and keeps it in memory. It refreshes whole datasets on version-change events delivered over SSE.
*Why:* the data is tiny, every interaction becomes a RAM lookup, and whole-dataset refetching avoids fragile diff logic.

**D-004 · 2026-12-14 · proposed**
The POS sends every tab change to the server immediately as an idempotent command, through a crash-safe outbox (`outbox.jsonl`). Stock is deducted at payment, in one server transaction.
*Why:* this avoids losing open tabs, lets other terminals see busy tables, enables kitchen tickets, and the cost is negligible. See QUESTIONS P1.

**D-005 · 2026-12-14 · proposed**
No tokio in the POS. It uses blocking `ureq` on GPUI background threads, plus one SSE reader thread.
*Why:* it keeps the binary small and the memory and thread count low. The POS only makes a handful of concurrent requests.

**D-006 · 2026-12-14 · proposed**
Money is stored as `i64` minor units. Quantities and costs use `NUMERIC` / `rust_decimal`, server-side only.

**D-007 · 2026-12-14 · proposed**
`crates/domain` is shared by the server and the POS. TS types for the Admin are generated with `ts-rs`.
*Why:* one definition for each DTO, so the three apps stay in sync.

**D-008 · 2026-12-14 · proposed**
The specification lives in `CLAUDE.md` (rules, loaded every session) and `docs/*.md` (detail). No custom Claude skill for now.
*Why:* `CLAUDE.md` is loaded automatically in every session, which is exactly the "guide every prompt" need. A skill can be added later for repetitive procedures (e.g. "add a migration + endpoint + TS types") once those patterns exist in code.

**D-009 · 2026-12-14 · accepted (user)**
The project has its own git repository rooted at `restaurant-menager/` (branch `main`), separate from the git repository in the home folder. Answers Q24 / P18.
