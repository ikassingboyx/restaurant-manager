# Roadmap

Status markers: ⬜ not started · 🟨 in progress · ✅ done. Claude updates this file as work completes.

**Current milestone: M0.**

## M0: Foundations and the GPUI spike ⬜
- ⬜ Cargo workspace (`domain`, `server`, `pos`), `web/` scaffold, `deploy/docker-compose.yml` with Postgres
- ⬜ `CLAUDE.md` Commands section filled in
- ⬜ **GPUI spike on target hardware (Q4):**
  - login keypad, scrollable list of 1,000 fake items with live search, a draggable rectangle;
  - measure cold start, RSS, idle CPU and frame time, and test touch input;
  - record the results in ARCHITECTURE §5 and DECISIONS
- ⬜ Server skeleton: config, `/health`, sqlx migrations runner, error type, tracing
- ⬜ First migration: staff, rooms, tables, categories, menu_items, vat_rates, sync_versions, settings
- ⬜ Seed script with demo data (rooms A–C, ~60 menu items, 5 staff)

## M1: Core service flow (POS + server) ⬜
- ⬜ Terminal registration and PIN login/logout, auto-logout
- ⬜ Snapshot load, local snapshot cache, SSE events, version resync
- ⬜ Floor view (rooms, tables, states)
- ⬜ Tabs: open, add items (search + categories + item sheet), notes, qty, remove
- ⬜ Command outbox with crash-safe replay, offline badge
- ⬜ Domain search with unit tests (diacritics, multi-word, ranking)

## M2: Bills, payment, stock deduction ⬜
- ⬜ Send to kitchen/bar (tickets, Q2), void with manager approval
- ⬜ Pre-bill printing (ESC/POS), Pay & close, training mode
- ⬜ Ingredients and recipes tables. Stock movements on payment (transaction + tests)
- ⬜ Daily report (server-computed), print, close day

## M3: Manager features in the POS ⬜
- ⬜ Floor-plan editor (rooms/tables, grid, save → floor.changed)
- ⬜ Wastage (menu item / ingredient)
- ⬜ Staff management, clock in/out
- ⬜ Table transfer, discounts, price override with approval

## M4: Admin web: menu and stock ⬜
- ⬜ Admin auth, layout, generated TS types
- ⬜ Categories, menu items, recipes with food-cost %
- ⬜ Ingredients, movements ledger, stocktake + variance, low stock
- ⬜ Suppliers, invoices with lines → deliveries + average cost

## M5: Admin web: money and people ⬜
- ⬜ Bills history, daily reports, CSV/PDF export
- ⬜ P&L by day/week/month with charts
- ⬜ Staff, hourly rates, shifts editing, labour cost
- ⬜ Settings, terminals, printers

## M6: Hardening ⬜
- ⬜ Fiscal printing (Q1)
- ⬜ Backups and restore drill, deployment docs
- ⬜ Performance pass on target hardware against the ARCHITECTURE §5 budgets
- ⬜ Security review (auth, rate limits, HTTPS)
