# Product specification

Status: **draft v0.1** (2026-12-14). The open points are in `QUESTIONS.md`. Where this document says *(default, Qn)*, the behaviour is a proposed default that is waiting for an answer to question n.

---

## 1. Goal

One system for running a single restaurant:

- **POS**: a fast, very light desktop app (Rust + GPUI) for day-to-day service: login, tables, tabs, ordering, bills, wastage, the daily report and floor-plan editing. It must run smoothly on weak hardware.
- **Admin**: a React web app for the owner and managers covering the menu and recipes, stock ("magazine" / warehouse), invoices and costs, sales history, profit and loss, staff and hours.
- **Server + PostgreSQL**: one source of truth. The admin defines the data (menu, recipes, prices). The POS reads that data and writes the sales back. On payment, the server deducts ingredients from stock.

Out of scope for now: multiple restaurants, online ordering, delivery platforms, customer loyalty, and table reservations.

---

## 2. Users and roles

| Role | Where | Summary |
|---|---|---|
| **Owner** | Admin + POS | Everything. |
| **Manager** | POS + Admin (limited, Q7) | Runs the shift: overrides, voids, staff, floor plan, daily report. |
| **Waiter** | POS | Takes orders and handles bills for tables. |
| **Bartender** | POS | Same as waiter (can be differentiated later). |
| **Trainee ("Guest")** | POS | Practices the waiter flow. By default their tabs are **training tabs**: they are not counted in revenue or stock *(default, Q8)*. |

### 2.1 Permission matrix (POS)

`✓` allowed · `M` needs a manager to approve on the spot (manager enters their PIN) · `–` not allowed

| Action | Owner | Manager | Waiter/Bartender | Trainee |
|---|---|---|---|---|
| Log in to POS | ✓ | ✓ | ✓ | ✓ |
| Open tab, add items, add notes on **own** tables | ✓ | ✓ | ✓ | ✓ (training) |
| Act on **another waiter's** table | ✓ | ✓ | M *(default, Q10)* | – |
| Transfer table to another waiter | ✓ | ✓ | M | – |
| Remove an item **not yet sent** | ✓ | ✓ | ✓ | ✓ |
| Void an item **already sent** (requires a reason) | ✓ | ✓ | M | – |
| Change price when adding an item | ✓ | ✓ | M *(default, Q11)* | – |
| Discount on a bill | ✓ | ✓ | M | – |
| Print the bill, take payment, close the table | ✓ | ✓ | ✓ | ✓ (training) |
| Reopen a closed tab | ✓ | ✓ | – | – |
| Record wastage | ✓ | ✓ | ✓ *(default, Q12)* | – |
| Edit floor plan (rooms/tables) | ✓ | ✓ | – | – |
| Add/edit/deactivate staff profiles | ✓ | ✓ (not owners/managers) | – | – |
| View/print daily report, close business day | ✓ | ✓ | – | – |
| Clock in / clock out (own) | ✓ | ✓ | ✓ | ✓ |

Permissions are a **fixed matrix in code** (`crates/domain/src/permissions.rs`), not configurable in the UI *(default, Q9)*.

---

## 3. POS: screens and flows

Main path: **Login → Floor (choose room) → Table → Tab → Add items → Bill → Pay & close.**

### 3.1 Login
- A full-screen numeric keypad. Staff enter their personal **PIN** (6 digits by default, Q6). The PIN alone identifies the person.
- Wrong PIN: shake and clear. After 5 failures the keypad locks for 30 s.
- **Auto-logout** after N seconds idle (configurable, default 60 s) and on an explicit "Lock" button. The device keeps running, and only the staff session ends.
- If the staff member is not clocked in, offer **Clock in** after login (Q5).

### 3.2 Floor view
- A room selector (tabs **A, B, C…**) with the room's floor plan below it.
- Each table is drawn at its position and size, labelled with its **code** (`A1`, `C5` = room code + table number).
- Table states and colours:
  - **Free**: neutral.
  - **Open (mine)**: accent.
  - **Open (someone else's)**: muted accent, with the waiter's initials.
  - **Bill printed**: warning colour. The table is waiting for payment.
- Each open table shows its total and the minutes since it was opened. These values come from the in-memory tab state, so drawing them is cheap.
- Tapping a free table opens a new tab (optionally asking for the guest count, Q13). Tapping an open table opens its tab.
- A **"Mine" filter** shows only my open tables, across all rooms.

### 3.3 Floor-plan editor (manager)
- Enter it with **Edit floor**. Room actions: create (next free letter), rename, delete (only when it has no tables with open tabs), and resize (drag corner handles).
- Table actions inside a room: add, delete (not if it has an open tab), move (drag), resize, set shape (rect/round), set seats, and set number (must be unique within the room; defaults to the next free number).
- Positions use **grid units**, not pixels: a 1-unit grid, with each room an integer W × H. This way the same plan renders on any screen size and snaps neatly.
- Changes are saved explicitly (**Save** / **Cancel**). Saving bumps the floor version, and every terminal refreshes.
- Table **codes are snapshotted onto tabs**, so renaming later doesn't rewrite history.

### 3.4 Tab view
- Header: table code, waiter, time opened, guest count.
- **Item list**: name, qty, unit price, line total, a note icon, and a status (`new` / `sent` / `void`).
- Tapping a line opens line actions: change qty, edit note, remove (new) / void (sent, with reason), and change price (permission).
- Buttons: **Add items**, **Send** (sends `new` items to the kitchen/bar, Q2), **Print bill**, **Pay & close**, **Transfer**, **Back**.
- The running total is always visible.

### 3.5 Add-items view
Layout:
```
┌────────────────────────────────────────────┐
│ [ search: mar|                         ✕ ] │
│ [Popular][Starters][Pizza][Pasta][Drinks]… │  ← categories (toggle filter)
├────────────────────────────────────────────┤
│ Margarita pizza            32.00   [ + ]   │
│ Margarita (drink)          28.00   [ + ]   │  ← results, update on every keystroke
│ Marinara                   29.00   [ + ]   │
│ …                                          │
└────────────────────────────────────────────┘
```
- **The search runs on every keystroke** over the in-memory menu (ARCHITECTURE §6). It ignores case and diacritics (`zur` matches `Żurek`), and multi-word queries match word prefixes (`mar piz` matches `Margarita pizza`).
- Selecting a category filters the results. A category with an empty search lists all its items. Search together with a category = search within that category.
- **[+]** adds 1 × item immediately, with no note. If an identical `new` line already exists (same item, same price, no note), its qty goes up instead.
- **Tapping the item row** opens the item sheet: qty stepper, note field (free text plus quick-note chips such as "no gluten", "no onion", "allergy!", which are configurable later), and price override (permission). Then **Add**.
- A toast or counter confirms each add. The view stays open for fast multi-adding, and **Done** returns to the tab.
- Categories are managed in the Admin. An item can belong to several categories. **Popular** is a built-in virtual category: the top N items by sales over the last 30 days, recomputed by the server *(default, Q14)*.

### 3.6 Bill and payment
- **Print bill** prints a non-fiscal pre-bill (all lines, qty, prices, VAT summary, total) on the receipt printer and marks the tab **bill printed**. Adding items after this is allowed but un-marks it. See Q1 for fiscal receipts.
- **Pay & close**: choose the payment method (cash / card, more later; Q15), enter an optional tip, and confirm. The server records the payment, closes the tab and deducts stock (ARCHITECTURE §4.4). The table becomes **free**.
- Split bills, partial payments and merging tables are **not in v1** (Q15). The data model allows them.

### 3.7 Wastage
- From the main menu: **Wastage → choose a menu item** (deducts its recipe) **or a raw ingredient** (deducts directly). Enter the qty and a reason (dropped, expired, mistake, staff meal, other) and confirm.
- Voids of items already sent to the kitchen also count as wastage automatically (reason "void").

### 3.8 Staff management (manager)
- List the staff. Add (name, role, generate a PIN or let them choose one; PINs must be unique), edit the role or name, reset the PIN, and deactivate (no hard delete, because history references staff).
- Hourly rates are set in the Admin only (sensitive data).

### 3.9 Daily report (manager)
- For the current or a past business day: gross and net revenue, VAT per rate, revenue by payment method, number of bills, average bill, guests (if recorded), top items, revenue per waiter, voids (count, value, who), discounts, waste (cost), **COGS** (theoretical ingredient cost of what was sold), **gross margin** (net revenue − COGS), and labour cost for the shifts clocked that day (Q5, Q17).
- Shown on screen and printed on the receipt printer (80 mm layout).
- **Close day**: allowed only when there are no open tabs, or the manager confirms moving them to the next day. It locks the day's figures. The report is computed by the server, so the POS does no aggregation.

---

## 4. Admin web app: features

### 4.1 Menu
- Categories: CRUD, order and colour (the colour is reused as the POS button colour).
- Menu items: name, categories, gross price, VAT rate, station (kitchen / bar), active flag, and sort order.
- **Recipe** per item: a list of (ingredient, quantity in the ingredient's base unit). The page shows the **theoretical cost** and **food-cost %** at the current ingredient costs.
- Saving bumps the catalog version, and terminals refresh within seconds.

### 4.2 Stock ("magazine")
- Ingredients: name, base unit (g, ml or pcs), low-stock threshold, current quantity on hand, and current average unit cost.
- Movements ledger per ingredient: deliveries (+), sales (−), waste (−), stocktake adjustments (±), with filters.
- **Stocktake**: enter the counted quantities. The system records adjustments and shows the **variance** (theoretical vs counted), which is the key report for spotting losses.
- Low-stock list.
- Usage report: how much of each ingredient was used in a period, split into sales, waste and variance.

### 4.3 Invoices and costs
- Suppliers: CRUD.
- Invoices: supplier, number, date, net/gross, category (ingredients / utilities / rent / equipment / other), paid flag, and an attachment (PDF/photo, Q18).
- Ingredient invoices have **lines** (ingredient, qty, unit price). Saving creates delivery stock movements and updates the weighted-average cost (Q16).

### 4.4 Sales
- Bills history: filter by day, waiter, table or amount. Open a bill to see its lines, voids, payments and notes.
- Daily reports (same as the POS §3.9), viewable and exportable (CSV/PDF).

### 4.5 Profit and loss
- A period picker: day / week / month / custom, with comparison to the previous period.
- Lines: net revenue, COGS, gross profit, labour, other costs (non-ingredient invoices, Q17), and **net profit**. Charts of the trend over time.

### 4.6 Staff and hours
- Staff list with role, hourly rate and active flag. Create and edit (a PIN can be reset here too).
- Shifts: the clock-in/out records per person, editable by a manager with an audit trail (forgotten clock-outs).
- Hours and labour cost per person per period. Labour feeds into P&L.

### 4.7 Settings
- Restaurant name and address (for bill headers), currency, time zone, day-cutoff hour, VAT rates, auto-logout seconds, printers, registered POS terminals (Q19).

---

## 5. Inventory logic (shared by POS and server)

- Each ingredient has a **base unit**, and all quantities are stored in it.
- Selling *n* × item creates one `sale` stock movement per recipe line: `−n × recipe_qty`. This is written **when the tab is paid** (Q3).
- Wastage of a menu item = the same movements with kind `waste`. Wastage of an ingredient = one movement.
- **COGS** for a sale = the sum of (qty × the ingredient's average unit cost **at the time of sale**). It is snapshotted on the movement so later cost changes don't rewrite history.
- Stock can go negative, because the recipe is only a theory. The negative number is a signal shown in the Admin and never blocks a sale.

---

## 6. Money and tax
- Prices in the menu are **gross** (VAT included), stored in minor units.
- Each item has a VAT rate. Bills and reports show net, VAT and gross per rate. Rounding happens per line, then sums.
- Currency is a single setting (default PLN, Q20).

## 7. Training mode
- Tabs opened by a Trainee have `is_training = true`. They render with a "TRAINING" stripe, print "TRAINING – NOT A BILL", and are excluded from revenue, stock and reports *(default, Q8)*.

## 8. Business day
- Business day = the date of the moment of sale, in the restaurant's time zone, shifted by the **day-cutoff hour** (default 04:00). A sale at 01:30 on the 15th belongs to the 14th.
- Every tab stores its `business_day` when it is opened.

## 9. Offline behaviour (POS)
- If the server becomes unreachable, the POS keeps working: changes go into the local outbox and sync when the connection returns. A clear "offline" badge is shown.
- While offline: login works only for staff who logged in on this terminal during the current business day (cached verifier, Q6). Payments are queued, and the daily report and floor editing are unavailable.

## 10. Language
- The UI is translatable. The default language is set by Q20. The POS uses a compile-time string table (no runtime i18n library). The Admin uses a lightweight i18n library.
