# Architecture

Status: **draft v0.1** (2026-12-14). Questions are referenced as Qn (see `QUESTIONS.md`).

## 1. Overview

```
 ┌──────────────┐  HTTPS JSON + SSE   ┌──────────────────────┐   sqlx    ┌────────────┐
 │ POS (GPUI)   │ ───────────────────▶│ server (axum)        │──────────▶│ PostgreSQL │
 │ × N terminals│ ◀── change events ──│  - REST /api/v1      │           └────────────┘
 └──────────────┘                     │  - SSE  /api/v1/events│
 ┌──────────────┐  HTTPS JSON         │  - serves web/ build │──▶ receipt / kitchen printers
 │ Admin (React)│ ───────────────────▶│                      │    (ESC/POS over TCP 9100)
 └──────────────┘                     └──────────────────────┘
```

- **Only the server talks to Postgres.** The POS and Admin never get DB credentials. Reasons:
  - it keeps secrets off the terminals;
  - permissions are enforced in one place;
  - the business logic (stock deduction, reports) lives in one place;
  - the server knows about every write, so it can push change events.
- **Deployment (default, Q19):** an on-premise mini-PC runs the `server` binary and Postgres, using Docker Compose or native services. The POS terminals sit on the same LAN, so service works without internet. Remote Admin access goes through a VPN or tunnel, and backups go off-site nightly.
- The server serves the built React app as static files, so there is one thing to deploy.

## 2. Repository layout

```
restaurant-menager/
├── CLAUDE.md
├── Cargo.toml              # workspace
├── docs/                   # SPEC, ARCHITECTURE, DECISIONS, QUESTIONS, ROADMAP
├── migrations/             # sqlx migrations (append-only)
├── crates/
│   ├── domain/             # shared types: Money, ids, DTOs, permissions, search normalisation
│   │                       #   no I/O, few deps (serde, uuid, ts-rs behind a feature)
│   ├── server/             # axum app: routes/, services/, db/, events/, printing/, reports/
│   └── pos/                # GPUI app: app.rs, state/, views/, sync/, ui/ (own small components)
├── web/                    # React + TS + Vite admin
│   └── src/api/generated/  # TS types generated from crates/domain (do not edit)
└── deploy/                 # docker-compose, systemd units, backup scripts
```

## 3. Tech stack

| Area | Choice | Notes |
|---|---|---|
| Rust | stable, edition 2024 | Workspace with a shared `Cargo.lock` |
| POS UI | `gpui`, pinned to an exact version/rev | Upgrades are deliberate, logged in DECISIONS |
| POS HTTP | `ureq` (blocking, rustls) | No tokio in the POS |
| POS serialization | `serde` + `serde_json` | Payloads are small. JSON is shared with the Admin |
| Server | `axum`, `tokio`, `sqlx` (postgres, macros), `tower-http` | |
| Auth hashing | `argon2` (admin passwords), HMAC-SHA256 with a server pepper (PIN lookup) | See §8 |
| DB | PostgreSQL 17+ | |
| Admin | React 19, TypeScript strict, Vite, React Router, TanStack Query + Table, Recharts | |
| Types bridge | `ts-rs` on `crates/domain` DTOs, which generates `web/src/api/generated` | |
| Printing | ESC/POS over raw TCP from the server | Fiscal printing: see Q1 |

## 4. Data flow and sync (the key design)

### 4.1 What the POS loads, and when

The data the POS needs to read is small: a few hundred menu items, a few dozen tables and staff, and the open tabs. **It loads all of it at startup and keeps it in memory.** Everything the user does then reads from RAM, which makes it instant. Fetching per screen would add network latency to every tap for no benefit.

| Dataset | Loaded | Refreshed |
|---|---|---|
| **Catalog**: categories, active items (id, name, price, VAT, station, category ids, popularity rank) | at startup | on `catalog.changed`. Refetched **whole** (tens of KB), which is simpler and safer than diffs |
| **Floor**: rooms, tables | at startup | on `floor.changed` (whole) |
| **Staff directory**: id, display name, role, initials. **No PIN data** | at startup | on `staff.changed` |
| **Open tabs**, with their items | at startup | per tab on `tab.changed {tab_id, version}`. Only that tab is refetched |
| **Ingredients** (id, name, unit), for wastage only | lazily, the first time the wastage screen opens | on `catalog.changed` |
| Reports | never cached; requested on demand, computed by the server | |

- **Startup:** the POS reads the last snapshot from a local cache file (`snapshot.json`), so the login screen appears immediately even before the network answers. It then fetches fresh data in the background and swaps it in.
- **Versions:** the server keeps monotonically increasing `catalog_version`, `floor_version` and `staff_version` (table `sync_versions`), plus `tabs.version` per tab. Each event carries the new version. On (re)connect the POS asks for `GET /pos/versions` and refetches only the datasets that changed.

### 4.2 Live updates: Server-Sent Events
- `GET /api/v1/pos/events` is a long-lived SSE stream. The POS reads it on **one dedicated thread** (blocking `ureq` reader), parses the small JSON events, and posts them to the GPUI main thread.
- On the server, the events come from an in-process `tokio::sync::broadcast` channel, published after each committed write transaction. Postgres LISTEN/NOTIFY isn't needed because all writes go through this one server.
- Heartbeat comment every 15 s. If there is no data for 45 s, reconnect with backoff (1, 2, 5, 10 s max), then resync the versions.

### 4.3 How the POS writes: small commands, written immediately, through an outbox

Each user action becomes one small **command** that is applied optimistically to local state, appended to the **outbox**, and sent at once:

```
OpenTab{tab_id, table_id, guests}          AddItem{item_line_id, tab_id, menu_item_id, qty, unit_price?, note?}
ChangeQty{item_line_id, qty}               SetNote{item_line_id, note}
RemoveItem{item_line_id}                   VoidItem{item_line_id, reason, approved_by?}
SendTab{tab_id}                            PrintBill{tab_id}
PayAndClose{tab_id, payment_id, method, amount, tip}
TransferTab{tab_id, to_staff_id, approved_by?}
RecordWaste{waste_id, menu_item_id|ingredient_id, qty, reason}
```

- `POST /api/v1/pos/commands` takes a **batch** of commands, applied in order and each one idempotent by its client-generated UUID. In normal operation each batch holds one command.
- **The outbox** is in memory plus an append-only `outbox.jsonl` file, flushed on each append. It is trimmed once the server acknowledges. After a crash or power loss nothing is lost, and on restart the POS replays whatever was not acknowledged.
- **Why write every change immediately instead of only at payment:**
  - a terminal crash loses nothing;
  - other terminals see the table as taken;
  - the kitchen gets the orders;
  - each write is a tiny single-row insert, far cheaper than anything the UI does.
- **Conflicts:** item operations act on item IDs, so two terminals adding to the same tab never collide. The server rejects operations that are no longer valid, for example adding to a tab that is already paid. The POS then shows the error and refetches that tab. There is no merge logic on the client.
- Server responses include the new `tab.version`. The POS ignores events whose version is ≤ the one it already has.

### 4.4 What happens on `PayAndClose` (one server transaction)
1. Lock the tab row (`SELECT … FOR UPDATE`) and check that it is open and the total matches.
2. Insert the `payments` row and set the tab to `status = 'closed'`, with `closed_at` and `closed_by`.
3. Unless `is_training`: for each non-void line, expand the recipe and insert `stock_movements(kind='sale', qty_delta = −qty×recipe_qty, unit_cost = ingredient.avg_cost)`. Update `ingredients.on_hand` (a cached column) by the same amounts in the same statement.
4. Commit, then publish `tab.changed`.

Stock and costs are never touched by the POS. Reports are SQL aggregates over `tab_items`, `payments` and `stock_movements`, computed on request (with an index on `business_day`). If they ever get slow, add a `daily_summaries` table that is filled at day close.

## 5. POS performance budgets and rules

Measure these on the **target hardware** (Q4) in milestone M0, and adjust the numbers below once there is a baseline.

| Metric | Budget |
|---|---|
| Cold start to interactive login screen | < 1 s |
| Tap to visual feedback | next frame (< 16 ms) |
| Search: keystroke to results drawn | < 16 ms, with the search itself < 1 ms for 1,000 items |
| Idle CPU (no input, no events) | ~0% (no polling or animation loops; GPUI redraws only when notified) |
| Memory (RSS) | target < 120 MB. Confirm against the GPUI baseline in M0 |
| Release binary | target < 25 MB stripped |
| Network per action | 1 request, < 2 KB |

Rules:
- **State shape.** One `AppState` GPUI entity owns the catalog, floor, staff, tabs and session. Views hold small entities and subscribe, and they call `cx.notify()` only for the entity that changed. There are no global re-renders.
- **No work in `render`.** Derived data (search index, tables per room, tab totals) is computed when the source data changes, not on every frame.
- **Strings.** Catalog names are `SharedString`. Normalised search keys are precomputed once per catalog load.
- **Lists.** Results lists, tab lines and the staff list use `uniform_list`.
- **No animations** apart from a short press highlight. No images. Use the system font or one bundled font.
- Release profile: `opt-level = 3`, `lto = "fat"`, `codegen-units = 1`, `strip = true`, `panic = "abort"`.
- Every new crate in `pos` needs a justification (CLAUDE.md). Check `cargo tree -p pos` growth and binary size in review.
- A `--perf` flag logs frame times and startup phases, so the budgets can be checked on real machines.

## 6. Menu search algorithm (`crates/domain::search`)
- **Normalise** text (both query and names):
  - lowercase;
  - fold diacritics with a small built-in table (Polish + common Latin: ą→a, ł→l, ż/ź→z, é→e…);
  - turn non-alphanumerics into spaces;
  - split into words.
- **Precompute** for each item its normalised words and its whole normalised name.
- **Match:** each query token must be a **prefix of some word** in the name (in any order). If nothing matches that way, fall back to a **substring** match on the whole normalised name.
- **Rank:** first word starts with the first token > another word starts with it > substring match. Ties go to the popularity rank, then alphabetical order.
- A linear scan is enough (≤ a few thousand items, microseconds). No index structure and no debounce.
- The same function is used by the Admin through generated WASM, or a ported TS copy covered by shared test vectors (decide in M4).

## 7. Data model (PostgreSQL)

Conventions:
- `id uuid primary key` (v7);
- `created_at timestamptz not null default now()`;
- money as `bigint` minor units;
- quantities and costs as `numeric`;
- soft-delete through `active boolean` where history references the row.

### Staff and auth
- `staff(id, display_name, role text check in (owner,manager,waiter,bartender,trainee), pin_lookup bytea unique, email citext unique null, password_hash text null, hourly_rate_minor bigint null, active, created_at)`
- `shifts(id, staff_id, clock_in timestamptz, clock_out timestamptz null, edited_by null, edit_reason null)`
- `terminals(id, name, token_hash, active, last_seen_at)`: registered POS devices
- `sessions(id, staff_id, terminal_id null, kind pos|web, expires_at)`

### Floor
- `rooms(id, code text unique, name, w int, h int, sort int, active)`, where `code` is `A`, `B`, …
- `tables(id, room_id, number int, x int, y int, w int, h int, shape text, seats int, active, unique(room_id, number) where active)`

### Menu
- `categories(id, name, color text, sort int, active)`
- `menu_items(id, name, price_minor bigint, vat_rate_id, station text check in (kitchen,bar), active, sort int, updated_at)`
- `menu_item_categories(menu_item_id, category_id, primary key both)`
- `vat_rates(id, label, rate numeric(5,2))`
- `ingredients(id, name, unit text check in (g,ml,pcs), on_hand numeric(14,3), avg_cost numeric(14,6) /* per base unit */, low_stock numeric(14,3) null, active)`
- `recipe_lines(menu_item_id, ingredient_id, qty numeric(12,3), primary key both)`

### Orders
- `tabs(id, table_id, table_code text /* snapshot */, opened_by, opened_at, guests int null, status text check in (open,billed,closed,void), business_day date, is_training bool, closed_at null, closed_by null, version bigint)`. Partial unique index: only one non-closed tab per table (Q13).
- `tab_items(id, tab_id, menu_item_id, name text /* snapshot */, unit_price_minor bigint /* snapshot or override */, vat_rate numeric(5,2) /* snapshot */, qty int, note text null, status text check in (new,sent,void), added_by, added_at, sent_at null, price_override_by null, void_by null, void_reason null, void_at null)`
- `discounts(id, tab_id, amount_minor, reason, approved_by, created_at)`
- `payments(id, tab_id, method text, amount_minor, tip_minor, staff_id, created_at)`. Several per tab are allowed (future split payments).

### Stock and costs
- `stock_movements(id, ingredient_id, kind text check in (delivery,sale,waste,adjustment), qty_delta numeric(14,3), unit_cost numeric(14,6), ref_type text, ref_id uuid, business_day date, staff_id null, created_at)`
- `waste_entries(id, menu_item_id null, ingredient_id null, qty numeric(12,3), reason, staff_id, business_day, created_at)`, with a check that exactly one of the two ids is set
- `suppliers(id, name, tax_id null, contact null, active)`
- `invoices(id, supplier_id, number, issue_date, category text, net_minor, gross_minor, paid bool, attachment_path null)`
- `invoice_lines(id, invoice_id, ingredient_id, qty numeric(14,3) /* base units */, unit_cost numeric(14,6))`
- `stocktakes(id, taken_at, staff_id)` / `stocktake_lines(stocktake_id, ingredient_id, counted numeric, expected numeric)`

### System
- `sync_versions(name text primary key, version bigint)`
- `business_days(day date primary key, closed_at null, closed_by null)`
- `settings(key text primary key, value jsonb)`
- `audit_log(id, staff_id, action, entity, entity_id, data jsonb, created_at)`, for overrides, voids, staff changes and floor edits

## 8. Security
- **POS terminals** are registered once by a manager in the Admin, which produces a device token stored on the terminal. Every POS request carries that token *and* (after login) a staff session.
- **PIN lookup:** `pin_lookup = HMAC-SHA256(server_pepper, pin)`, with a unique index, so login is a single indexed lookup and PIN uniqueness is enforced. The pepper lives in server config, not in the DB, so a leaked DB alone does not reveal PINs. Failed attempts are rate-limited per terminal.
- **Offline login (SPEC §9):** after a successful online login, the POS stores an argon2 hash of that PIN locally, valid until the end of the business day.
- **Admin:** email and password (argon2id), an HttpOnly SameSite=strict session cookie, and HTTPS.
- All endpoints check permissions with `domain::permissions`.

## 9. API outline (`/api/v1`)
- **POS:**
  - `POST pos/login`, `POST pos/logout`;
  - `GET pos/snapshot` (catalog + floor + staff + open tabs), `GET pos/versions`, `GET pos/catalog`, `GET pos/floor`, `GET pos/tabs/:id`;
  - `POST pos/commands`, `GET pos/events` (SSE);
  - `PUT pos/floor` (editor save);
  - `GET pos/reports/day/:date`, `POST pos/days/:date/close`;
  - `POST pos/shifts/clock-in|clock-out`;
  - `GET|POST|PATCH pos/staff`;
  - `GET pos/ingredients`.
- **Admin:** `POST auth/login|logout`, plus REST resources under `admin/`: `categories`, `menu-items` (with recipe), `ingredients`, `stock-movements`, `stocktakes`, `suppliers`, `invoices`, `tabs` (history), `reports/day`, `reports/pnl?from&to&group=day|week|month`, `staff`, `shifts`, `settings`, `terminals`.
- Errors: `{ "error": { "code": "TAB_CLOSED", "message": "…" } }`, with stable codes listed in `domain::errors`.

## 10. Printing
- The server sends ESC/POS jobs to network printers configured in Settings: a receipt printer per terminal, plus kitchen and bar printers.
- Jobs: pre-bill, kitchen/bar ticket (on `SendTab`, grouped by station, showing notes prominently), and the daily report.
- A job that fails to print is reported back to the POS as a warning, and can be reprinted.
- Fiscal receipts: see Q1. This may require a fiscal printer driver on the terminal side.
