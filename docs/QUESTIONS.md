# Open questions and problems

How to use this file:
- Answer inline under **Answer:**, or just tell Claude in a prompt.
- When a question is answered, it moves to `DECISIONS.md` and is marked ✅ here.
- Until then, Claude builds with the **Proposed default**.

---

## Part A: Problems I see in the original description

Each problem has a proposed fix, already reflected in SPEC and ARCHITECTURE unless it says otherwise.

**P1. Writing to the DB only when the bill is paid is risky.** If tabs lived only in the POS until payment:
- a crash or power cut would lose every open tab;
- a second terminal (or the manager's) couldn't see which tables are taken;
- the kitchen would never receive orders.

→ Fix: every change (add/remove item, note…) is sent to the server immediately as a tiny command, with a local outbox so nothing is lost if the network drops. Stock deduction still happens **at payment**. This is also the fastest option overall: each write is a ~1 KB request that the UI never waits for. (ARCHITECTURE §4.3)

**P2. There is no path to the kitchen.** Notes are "for the back of the house", but nothing in the description shows how orders reach the kitchen or bar. → Proposed: a **Send** button that prints tickets on kitchen/bar printers, split by station (see Q2).

**P3. Legal/fiscal receipts.** In Poland (and many other countries) every sale must be registered on a certified **fiscal cash register or fiscal printer** (kasa fiskalna / online). A bill printed by our app is only a non-fiscal pre-bill. → This must be solved before real use (see Q1). It can strongly affect the POS (drivers, protocols, certified devices).

**P4. GPUI risks.**
- GPUI is pre-1.0 and built mainly for the Zed editor. Its API changes between versions, the documentation is thin, and there is **no stock widget library**: text input, buttons and the keypad have to be built by us. We will pin the version and keep our own small `ui/` components.
- It renders on the **GPU** (Metal, Vulkan or DirectX). "Weak machines" with old or no GPU drivers, especially old Intel graphics on Linux with Vulkan, may fail to start or run badly.
- **Touchscreen** support (typical for a POS) is limited: touch mostly arrives as mouse events, and there are no gestures or kinetic scrolling.

→ Milestone M0 is a **spike on your real target hardware** (Q4) that checks startup time, memory, touch input and scrolling *before* we build features. If it fails, there is a fallback discussion (for example `iced` or `slint`), but GPUI stays the plan.

**P5. Stock from recipes is only theoretical.** Real stock drifts because of portion sizes, theft and unrecorded waste. Also, ingredients are bought in units (crate, kg, bottle) that differ from how recipes use them (g, ml). → Fixes:
- stocktake with a **variance report**;
- every ingredient has one base unit;
- invoice entry converts purchase units to base units (Q16).

**P6. Profit needs ingredient costs.** "Profit" requires knowing what each ingredient cost. → Weighted-average cost updated from invoices (Q16), with COGS snapshotted at the time of sale.

**P7. A daily "profit" is approximate.** Labour is only known after clock-out, and rent and utilities are monthly invoices. → The daily report shows **gross margin** (revenue − ingredient cost) and labour. Full **net profit** lives in the Admin P&L, by period (Q17).

**P8. Hours worked are never captured.** The admin needs hours, but nothing records them. → Clock in/out in the POS (Q5).

**P9. Removing items is abuse-prone.** Removing items, or changing prices, after an order is sent to the kitchen is a classic way to steal. → Items already sent are **voided** (never deleted) with a reason, need manager approval, are logged and appear in the daily report. Price changes also need approval (Q11).

**P10. PIN-only login.** A short code that is the only identifier can be guessed, and two people can't share a PIN. → 6-digit unique PINs, lockout after failed attempts, auto-logout when idle (Q6).

**P11. Many common restaurant situations are unspecified:**
- split bill, paying in parts, merging tables, moving guests to another table;
- several separate tabs at one table (the bar!);
- tips, discounts, payment methods;
- a waiter's shift ends while their tables are still open.

→ Defaults are in Q10, Q13 and Q15.

**P12. Business day vs midnight.** A bar open until 2 AM must count after-midnight sales in the previous day. → Day-cutoff hour (default 04:00), plus a "close day" step (SPEC §8, §3.9).

**P13. Editing the floor during service.** Deleting a table or room that has an open tab, or renaming a room while bills reference "A5", would corrupt state or history. → Blocked while a tab is open, and table codes are snapshotted onto tabs.

**P14. What happens when the server or network goes down.** → Offline outbox in the POS, a local server on the LAN, and limited offline login (SPEC §9, Q19).

**P15. Training ("guest") profile.** If trainee orders were real orders, they would pollute revenue and stock. If they were fake, they couldn't serve real guests. → Default: training-only (Q8).

**P16. VAT.** Restaurants usually charge different VAT rates (for example food vs alcohol). Profit must be calculated on **net** revenue. → A VAT rate per menu item, and net/VAT/gross in reports.

**P17. Sensitive data.** Hourly rates and staff data are personal data (GDPR). The Admin needs real authentication and HTTPS, and probably shouldn't be exposed to the internet directly. → Q19.

**P18. Repository setup. ✅ Resolved (D-009).** The git repository is currently your **whole home folder** (`/Users/werd`), not `restaurant-menager/`. Committing from here could pick up private files. → Proposed: `git init` inside `restaurant-menager/` (and remove or ignore the home-folder repo). This needs your OK.

---

## Part B: Questions

| # | Question | Why it matters | Proposed default | Answer |
|---|---|---|---|---|
| Q1 | Which country, and how will fiscal receipts work? (a) we integrate a fiscal printer (which model/protocol?), (b) a separate cash register is used next to our POS, (c) not needed. | Legal requirement, and it can be a big POS feature | (b) for now: we print non-fiscal pre-bills only and add fiscal integration later | |
| Q2 | How do orders reach the kitchen/bar? Printers per station, a kitchen display screen, or nothing (waiter walks there)? | Defines the "Send" feature and the item status flow | Network ESC/POS printers per station (kitchen, bar), triggered by **Send** | |
| Q3 | When are ingredients deducted: at payment, or when the item is sent to the kitchen? | Stock timing; voided items after cooking | At payment. Items voided after Send are recorded as waste | |
| Q4 | Target hardware for the POS: OS (Windows / Linux / macOS)? CPU, RAM, GPU? Touchscreen? Screen resolution? | GPUI feasibility, performance budgets, input design | Windows or Linux touchscreen all-in-ones, 4 GB RAM, integrated GPU, 1366×768 minimum | |
| Q5 | How are working hours recorded? Clock in/out in the POS, or entered manually in the Admin? | Labour cost, P&L | Clock in/out in the POS, editable by a manager in the Admin | |
| Q6 | PIN length? Should staff be able to log in while the server is offline? | Security vs convenience | 6 digits, unique. Offline login only for people who logged in on that terminal that business day | |
| Q7 | Do managers get Admin access? To everything, or not P&L and wages? | Permissions | Managers: Admin access to menu, stock, invoices and sales. P&L and wages are owner only | |
| Q8 | Trainee ("guest") profile: training-only (not counted), or real orders under supervision? | Revenue and stock correctness | Training-only (flagged, excluded from everything) | |
| Q9 | Are fixed roles enough, or do you need custom roles with configurable permissions? | Complexity | Fixed roles (owner, manager, waiter, bartender, trainee) | |
| Q10 | Can a waiter work on another waiter's table? | Accountability | Only with manager approval, or after a manager transfers the table | |
| Q11 | Who can change an item's price when adding it, and should it be limited (e.g. only down)? | Abuse risk | Managers freely; waiters need manager approval. Logged | |
| Q12 | Who can record wastage? | Accountability | Everyone except trainees. Logged with name and reason | |
| Q13 | Only one tab per table, or several (separate groups, bar seats)? Record guest count? | Floor model | One open tab per table. Bar seats are separate "tables" (e.g. room `B` = bar). Guest count optional | |
| Q14 | "Popular" category: automatic (top sellers) or hand-picked? | Menu UX | Automatic: top 20 by quantity over the last 30 days | |
| Q15 | Payment methods? Tips? Discounts? Split bill / partial payment in v1? | Bill flow | Cash and card, optional tip, discounts with manager approval. No split in v1 (the model supports it later) | |
| Q16 | How should ingredient cost be calculated: weighted average, last purchase price, or FIFO? Do you enter invoices in purchase units (crate, kg) needing conversion? | COGS, profit, invoice UX | Weighted average. Each ingredient has a base unit plus optional purchase units with a conversion factor | |
| Q17 | In P&L, are monthly invoices (rent, utilities) counted on the invoice date, or spread over the period they cover? | P&L accuracy | Counted on the invoice date in v1. Spreading over a period comes later | |
| Q18 | Do you want to attach invoice scans or photos in the Admin? | Storage | Yes, stored on the server disk (path in DB), up to 10 MB each | |
| Q19 | Where does the server run: a small computer in the restaurant, or a cloud server? Do you need Admin access from outside the restaurant? | Offline resilience, security | On-premise mini-PC. Remote Admin access through a VPN/tunnel. Nightly off-site DB backup | |
| Q20 | UI language(s) and currency? | i18n, formatting | Polish UI with English available. PLN. Time zone Europe/Warsaw | |
| Q21 | One restaurant only, or could there be several locations later? | Data model (`restaurant_id` everywhere) | One restaurant. No `restaurant_id` | |
| Q22 | Do items need structured **modifiers** (size, extra cheese +3 zł, doneness), or are free-text notes enough? | Data model and add-items UX | Notes only in v1. Modifiers are a later feature | |
| Q23 | How many POS terminals and printers, roughly? | Capacity, setup | 1–5 terminals, 1 receipt printer + 1 kitchen + 1 bar printer | |
| Q24 ✅ | OK to create a fresh git repository inside `restaurant-menager/` (see P18)? | Safety of your home folder | Yes | Yes, done (D-009) |
