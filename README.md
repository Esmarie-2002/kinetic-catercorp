# Kinetic — Catercorp Consumption Monitoring Portal

> Built for CaterCorp · November – December 2026  
> Developed by a team of two

Kinetic is a full-stack, role-based stock and consumption monitoring system built for CaterCorp. It tracks fuel and liquid stock across multiple sites — recording every movement in and out of tanks, flow bins, and generators through a supplier delivery note system, transfer workflow, equipment fill logging, and dip readings. Supervisors approve and sign off; managers get cross-site dashboards, monthly reports, and a Palladium cross-check; operators capture what happens on the floor.

---

## What it does

### Stock tracking — ledger-based, nothing stored directly

Stock is never stored as a single balance. Every change is written as a **StockMovement** row in a ledger table. The current level of any tank or flow bin is calculated on the fly from its full movement history:

```
current stock = latest READING + SUM(approved deltas after that reading)
```

Consumption between two readings is similarly calculated:
```
consumption = reading_A + SUM(approved deltas between A and B) − reading_B
```

This means nothing can be silently edited. Every delivery, transfer, fill, adjustment, or correction has a permanent record with a timestamp and the user who made it.

---

### Sites, resources, and containers

The system is multi-site. Each **Site** (physical location) contains a mix of three container types:

| Container | Description |
|-----------|-------------|
| **Tank** | Fixed storage tank |
| **Flow bin** | Portable container (1 000 ℓ or 2 000 ℓ) on wheels, stored in the same table as tanks — every stock formula, transfer, and sign-off works for it automatically |
| **Generator** | A small tank at its own site; diesel in it is stock until a reading during a run shows it was burned |

**Resources** (liquids) are configurable: each has a name, color (shown on charts), sort order, and two special flags:
- `usedForEquipmentFills` — which resource is diesel (so fills deduct from the right stock)
- `usedForPalladium` — which resource is oil (so renaming it in settings doesn't break the Palladium check)

---

### Dip readings

Readings establish the absolute stock level and anchor all consumption calculations. Three dip methods are supported:

| Method | How it works |
|--------|-------------|
| **LITRE** | Dipstick reads litres directly |
| **CENTIMETRE** | Dipstick reads depth in cm; a **DipChart** (from the tank supplier's PDF) converts cm → litres; readings can't be captured without an active chart |
| **PERCENT** | Gauge shows % full (used for generators); litres = % × capacity ÷ 100 |

**Usage sources** — how consumption is measured per resource:

| Source | Used for | How it works |
|--------|----------|-------------|
| **READINGS** | Paraffin, oil | Nobody records fills one by one; the difference between two readings *is* the usage |
| **MOVEMENTS** | Diesel | Every fill is captured individually; readings then act as a cross-check — the unexplained difference is variance |

---

### Delivery notes and stock receiving

Stock is received against a **supplier delivery note (DN)**. The system supports split deliveries where the same truck delivers to multiple sites:

1. The first site looks up the DN number, fills in the supplier, expected quantity, and its own readings (before → after tank fill), and optionally marks that the remaining load goes to another site.
2. That second site sees a banner, looks up the same DN number (details pre-filled and locked), enters only its readings, and submits.
3. When all expected sites have submitted, the note closes automatically:
   - Within tolerance → **COMPLETE**
   - Outside tolerance → **FLAGGED** (supervisor must review and add a note → **CHECKED**)

**Paper units:** oil is bought and invoiced in kilograms; the system converts at the door using the resource's `kgPerLitre` density. Operators type kg (shown on the receipt); all internal calculations stay in litres.

**Receipts** can be emailed to the supplier directly from the app, shared via the phone's share menu (WhatsApp, email app), or downloaded as a PDF.

A configurable **backdate limit** controls how many days back an operator can date a receipt (to handle late data entry without corrupting historical stock).

---

### Stock transfers

One transfer = **two StockMovement rows**, saved together and always sharing the same status:

- Row A: `TRANSFER_OUT`, source tank, quantity −1 000
- Row B: `TRANSFER_IN`, destination tank, quantity +1 000, linked to Row A

Approving or rejecting either row applies to both. This means every tank sees only its own delta, and no stock formulas needed to change to support transfers.

**Flow bin transfers between sites** (`BinTransfer`) are tracked separately with their own status workflow: IN_PROGRESS → WAITING_SIGN_OFF → SIGNED_OFF (or REJECTED for audit). Stock moves at capture; rejection is audit-only.

---

### Equipment fills

Equipment (forklifts, trucks, generators) is filled from diesel tanks. Each fill is logged against the equipment record and immediately deducted from the source tank.

Equipment types have a measurement method:
- **HOURS** — hour meter → litres per hour (forklifts, generators)
- **KILOMETRES** — odometer → litres per 100 km (trucks)

Equipment types are a configurable list in Settings (not hardcoded), so CaterCorp can add new equipment types without a code change.

Equipment fills are **auto-approved** — no supervisor sign-off needed. The deduction appears in the stock balance immediately.

---

### Approval workflow

| Movement type | Captured by | Auto-approved? | Supervisor action |
|---------------|------------|---------------|-------------------|
| DELIVERY | Operator | Yes — stock counts at once | Signs off later (audit trail only) |
| TRANSFER | Operator | Yes — stock counts at once | Signs off later (audit trail only) |
| READING | Operator | Yes | — |
| EQUIPMENT_FILL | Operator | Yes | — |
| ADJUSTMENT | Supervisor | No — PENDING | Supervisor approves or rejects |

---

### Adjustments and problems

**Operators** report problems (missing stock, discrepancies, damage) via the Problems module. Each problem is OPEN until a supervisor resolves it.

**Supervisors** resolve problems by creating an adjustment movement. Adjustments have a category (tracked separately on the manager dashboard):
- **LOSS** — stock really disappeared (theft, leak, unknown)
- **CORRECTION** — the books were wrong (measuring error, missed delivery, meter reset)
- **OPENING** — a tank's first ever stock figure

Adjustment reasons are a configurable list in Settings (not an enum), so CaterCorp can add or rename reasons after handover without a code change.

---

### Palladium cross-check

Palladium is CaterCorp's external production system. It tracks the total oil used per day at each site. Kinetic compares Palladium's daily totals against what the oil meter recorded — a cross-check that surfaces unexplained differences.

Tolerance limits (how much difference is acceptable before the check turns red) are configurable:
- **Global defaults** in Settings → Stock & Reporting
- **Per-site overrides** (because a 50 ℓ difference is small at a large site but significant at a smaller one)

If the comparison shows an unexplained discrepancy, the supervisor can open an investigation, which creates a Problem in the system.

---

### Supplier price history

Each resource's supplier prices are tracked in a **SupplierPrice** table. Records are **never edited or deleted** — a new price is a new row, so the full price history is preserved. The price used for any delivery is the latest row with an effective date at or before the delivery's timestamp (so a late-captured delivery still gets the correct historical price, not today's price).

Managers (with the SET_PRICES permission) can enter new monthly supplier prices.

---

### Reports and exports

Managers generate Excel and PDF reports server-side:

- **Daily consumption report** per site per resource
- **Monthly report** (dashboard view with pre-calculated MonthlyHistory for speed)
- **History screen** (full movement history with filters)
- **Palladium comparison** report
- **Delivery receipt PDFs** (sent directly to suppliers)

Reports are produced using ExcelJS (Excel) and pdfmake (PDF). Monthly history is pre-calculated and stored in `MonthlyHistory` rows so the dashboard loads instantly without scanning the full ledger.

---

### QR codes

Every tank, flow bin, generator, and piece of equipment has a QR code. Operators scan QR codes in the browser (`qr-scanner`) to open the correct record immediately — no searching or typing required. QR codes are generated server-side (`qrcode` npm).

---

### Notifications

Key events trigger web push notifications to relevant users:
- A movement is pending approval
- A problem has been reported
- A delivery note is flagged
- A Palladium investigation is opened

Push subscriptions are managed per user via the Web Push API (`web-push` npm).

---

## User roles and permissions

There are four roles. Permissions are granted **per role** as a starting point, then can be **individually toggled per user** in the Admin panel.

| Role | Description |
|------|-------------|
| **OPERATOR** | Captures readings, deliveries, transfers, equipment fills |
| **SUPERVISOR** | Signs off on movements, approves/rejects adjustments, resolves problems |
| **MANAGER** | Read-only across all sites; generates reports |
| **ADMIN** | Full system access — manages users, tanks, equipment, settings |

**Individual permissions:**

`ENTER_READINGS` · `RECEIVE_STOCK` · `TRANSFER_STOCK` · `EQUIPMENT_FILL` · `SIGN_OFF` · `ADJUST_STOCK` · `SOLVE_PROBLEMS` · `MANAGE_TANKS_EQUIPMENT` · `VIEW_DASHBOARD` · `ENTER_PALLADIUM` · `SET_PRICES` · `VIEW_MONTHLY_REPORT` · `VIEW_HISTORY`

Operators and supervisors are assigned to specific sites. Managers and admins see all sites.

---

## Security

- **PIN-based login** (not password) — fits the operational environment
- **Token versioning**: every PIN change increments `tokenVersion`; all existing tokens for that user stop working immediately
- **Brute-force protection**: failed login counter with configurable lockout (`lockedUntil`)
- **Temp PIN expiry**: new user accounts have a temporary PIN that expires after 7 days; until changed, the system only allows the PIN-change endpoint
- **Username change notifications**: in-app banner (stays until dismissed) + push notification on username change
- **Account deactivation** instead of deletion — history is always preserved

---

## Tech stack

### Frontend

| Layer | Technology |
|-------|-----------|
| Framework | React 18 + TypeScript |
| Build tool | Vite |
| Component library | shadcn/ui (Radix UI primitives) |
| Styling | Tailwind CSS |
| Font | Geist Variable (`@fontsource-variable/geist`) |
| Charts | Recharts |
| Form validation | Zod |
| QR scanning | `qr-scanner` |
| QR generation | `qrcode` |
| Routing | React Router |
| Icons | Lucide React |

### Backend

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js |
| Framework | Express + TypeScript |
| Validation | Zod (schemas shared between routes and service layer) |
| Auth | JWT (`jsonwebtoken`) + per-user permission middleware |
| Rate limiting | `express-rate-limit` |
| File uploads | Multer (delivery note photos) |
| PDF parsing | `unpdf` |
| Excel generation | ExcelJS |
| PDF generation | pdfmake |
| Push notifications | `web-push` |

### Database

| Layer | Technology |
|-------|-----------|
| Database | PostgreSQL |
| ORM | Prisma ORM v7 |
| Adapter | `@prisma/adapter-pg` |

### Infrastructure

| Layer | Technology |
|-------|-----------|
| Containerisation | Docker + Docker Compose |
| Reverse proxy / HTTPS | Caddy (automatic HTTPS) |
| Cloud server | DigitalOcean Droplet |
| Backups | Daily encrypted backups to Backblaze B2 |

---

## Data model (simplified)

```
Site ──< Tank (kind: TANK | FLOW_BIN | GENERATOR)
     └──< BinTransfer (flow bins between sites)
     └──< PalladiumEntry (daily oil cross-check)
     └──< Shift
     └──< MonthlyHistory (pre-calculated for dashboard speed)

Resource (liquid type) ──< Tank
                       └──< DeliveryNote
                       └──< SupplierPrice (append-only history)

StockMovement (the ledger — every stock event)
  type:     READING | DELIVERY | TRANSFER_OUT | TRANSFER_IN
          | EQUIPMENT_FILL | ADJUSTMENT
  status:   PENDING | APPROVED | REJECTED
  Linked fields (by type):
    tankId | flowBinId
    linkedMovementId (TRANSFER_IN links to its TRANSFER_OUT)
    adjustmentReasonId (ADJUSTMENT only)
    equipmentId (EQUIPMENT_FILL only)

DeliveryNote ──< DeliveryReceipt (one per site in a split delivery)
             └──< DeliveryNoteCheck
             └──< ReceiptSend (email / share / download audit trail)

BinTransfer (links two StockMovements: OUT at source, IN at destination)

Equipment ──< StockMovement (fills)
          └──< EquipmentAlert

User ──< UserSite (which sites the user has rights on)
     └──< Permission[] (individual overrides)
     └──< SupplierPrice (set by)

Problem (open issue) → resolved by → StockMovement (ADJUSTMENT)
AuditLog (every significant action)
AdjustmentReason (configurable list in Settings)
EquipmentType (configurable list in Settings)
DipChart (cm → ℓ conversion table, from supplier PDF)
AppSetting (key-value settings, with last-changed-by user)
```

---

## API structure

The backend exposes a REST API mounted under `/api`.

| Route group | Purpose |
|-------------|---------|
| `/api/auth` | Login, PIN change, temp PIN flow, token refresh |
| `/api/sites` | Site management |
| `/api/resources` | Resource (liquid type) management |
| `/api/tanks` | Tank, flow bin, and generator records; stock levels |
| `/api/movements` | Readings, deliveries, transfers, fills, adjustments, approvals, sign-offs |
| `/api/bin-transfers` | Flow bin transfers between sites |
| `/api/delivery-notes` | Delivery note lookup, receive, split delivery handling |
| `/api/receipts` | Receipt records and PDF sending |
| `/api/equipment` | Equipment records and fill history |
| `/api/suppliers` | Supplier management and price history |
| `/api/palladium` | Palladium daily totals, comparison view, investigations |
| `/api/readings` | Dip readings (also handled via `/api/movements`) |
| `/api/problems` | Problem reporting and resolution |
| `/api/users` | User management, permissions, site assignments |
| `/api/settings` | App settings (stock, reporting, equipment types, adjustment reasons) |
| `/api/qr` | QR code generation for tanks, equipment, flow bins |
| `/api/notifications` | Push notification subscriptions |
| `/api/home` | Per-role dashboard data (operators and supervisors) |
| `/api/manager` | Manager-specific dashboards, monthly report, history |
| `/api/capture` | Capture workflow helpers |
| `/api/uploads` | File upload handling |

---

## Project process

The project ran from 1 November to 4 December 2026 and covered the full delivery lifecycle:

1. **Discovery** — On-site visits to CaterCorp. Interviews with stock operators, supervisors, and the operations manager to understand the existing manual process and where stock was being lost or miscounted.
2. **Data modelling** — Designed the ledger-based data model in Prisma. The ledger approach was chosen specifically because it makes the audit trail a first-class feature rather than an afterthought.
3. **UI/UX design** — Designed all role interfaces in Figma before writing a line of code.
4. **Development** — Built backend API and frontend in parallel. TypeScript used throughout for end-to-end type safety, with Zod schemas defined once and used for both API validation and TypeScript types.
5. **Cloud deployment** — Configured Docker Compose, Caddy (automated HTTPS), DigitalOcean Droplet, and Backblaze B2 for daily encrypted database backups.
6. **Handover** — Delivered a complete handover package: per-role user guide (PDF), a restart and restore guide for CaterCorp's IT contact, and in-person training sessions for each role group.

---

## Code ownership

All source code is the property of CaterCorp and is not publicly available. This repository is not open for contributions.

---

## Contact

Built by **Esmarie Hoffmann** (and one colleague) during employment at CaterCorp.  
For questions about this system, contact CaterCorp directly.
