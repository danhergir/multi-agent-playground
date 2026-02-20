# AGENTS.md — Project Playbook (StarCart)

This file is the **single source of truth** for project-specific context.  
All agents must follow their generic role rules, and use this document for scope, constraints, and milestones.

---

## 1) Project Summary

**StarCart** is a “SpaceX-style” e-commerce web app for **hobby model rocketry products** and optional **launch-related services** (simulations, training, consultation).  
It is **NOT** for real rockets, weapons, or regulated launch systems.

**Core user goal:** browse products, configure a “mission”, add to cart, apply a coupon, checkout via Stripe (test mode), and view orders.  
**Admin goal:** view orders and basic status.

---

## 2) Tech Stack

- **Next.js** (App Router) + TypeScript
- **Prisma** ORM
- **SQLite** for local dev (Postgres optional later)
- **Stripe** in **test mode**
- **Zod** for input validation
- **Vitest** for unit tests (and optional Playwright later)

---

## 3) Safety & Compliance Constraints

- Product language must clearly indicate **model rocketry / hobby use only**.
- Include **safety notes** on every product page.
- Do not provide instructions or features that enable purchase/procurement of real rockets or weaponizable systems.
- Checkout sells only the catalog items defined as hobby products/services.

---

## 4) Non-Functional Requirements (Quality Bar)

- **Idempotency:** pricing/coupon calculations must be safe to re-run without double-applying discounts.
- **AuthZ correctness:** users must not access other users’ carts/orders (prevent IDOR).
- **Input validation:** all user-facing mutations must validate with Zod.
- **Minimal dependencies:** avoid adding new libraries unless necessary.
- **Testability:** pricing/coupon logic must have unit tests.

---

## 5) Local Dev: How to Run (Target)

> Update this section once implemented.

Expected commands:
- Install deps: `npm install`
- Prisma migrate: `npx prisma migrate dev`
- Seed: `npx prisma db seed` (if configured)
- Run dev: `npm run dev`
- Run tests: `npm run test` (Vitest)

---

## 6) Data Model (Conceptual)

Entities (minimum):
- **Product**
  - type: `MODEL_ROCKET | LAUNCH_SERVICE | ADD_ON`
  - name, slug, description, priceCents, currency, imageUrl
  - safetyNotes
  - optional specs: kitLevel, altitudeClass, payloadGrams, engineClass, recoveryType
- **Cart**
  - anonymous or user-linked
  - items (productId, qty)
  - applied coupon (optional)
- **Coupon**
  - code, percentOff, active, redemptions tracking (optional)
- **Order**
  - items snapshot (name, priceCents, qty)
  - subtotal, discount, total
  - status, stripeSessionId

---

## 7) Route Map (Target)

Pages:
- `/` — home / featured products
- `/products` — catalog with filters
- `/products/[slug]` — product detail
- `/mission-builder` — configurator
- `/cart` — cart view/edit
- `/checkout` — checkout start
- `/orders` — user orders (optional v1)
- `/admin/orders` — admin dashboard

API / Route Handlers (examples):
- `POST /api/cart/items` — add item
- `PATCH /api/cart/items` — update qty
- `DELETE /api/cart/items` — remove item
- `POST /api/cart/apply-coupon` — apply coupon
- `POST /api/checkout/create-session` — Stripe session creation
- `POST /api/stripe/webhook` — webhook (optional in v1)
- `GET /api/admin/orders` — list orders (admin only)

---

## 8) Checkout Flow (Target)

1. User builds cart (anonymous cart stored via cookie token).
2. User optionally applies coupon (stored on cart).
3. User starts checkout → server calculates totals from cart **idempotently**.
4. Server creates Stripe Checkout Session (test mode).
5. On success:
   - either via Stripe webhook (preferred) **or**
   - via return URL verification (MVP fallback)
   Create Order record and mark `PAID`.

**Important:** Totals are computed server-side; client cannot override price.

---

## 9) Coupon Logic Spec (Strict)

- Coupon is `percentOff` from 0 to 100.
- **discountCents = floor(subtotalCents * percentOff / 100)**
- totalCents = subtotalCents - discountCents
- discount must be applied **exactly once** per pricing computation.
- Coupon application must be **idempotent**:
  - Re-applying same coupon does not stack.
  - Refreshing checkout must not apply coupon twice.

---

## 10) Seeded Bug (for Debugger Agent)

**Bug name:** Double-applied coupon on checkout refresh.

**Definition:** When user refreshes checkout (or re-runs create-session), the system applies the coupon discount twice (e.g., stores `discountCents += computedDiscount` instead of recomputing from subtotal).

**Where it should occur (intentionally):**
- In checkout session creation path, discount is incorrectly accumulated.
- Or in cart model, discount stored as mutable number and applied multiple times.

**Expected detection:**
- Unit test simulates calling pricing/checkout twice and asserts totals unchanged.
- Regression test ensures idempotent totals.

**Fix expectation:**
- Refactor pricing to a pure function:
  - `computePricing(cartItems, coupon) -> {subtotal, discount, total}`
- Never store discount as a cumulative mutable value.

---

## 11) Milestones (Execution Plan)

### Milestone 1 — Catalog & Product Pages
Acceptance:
- `/products` lists products from DB
- Filters: kit level, altitude class, payload min/max
- `/products/[slug]` shows specs + safety notes

### Milestone 2 — Cart (Anonymous)
Acceptance:
- Add/remove/update qty works
- Cart persists via cookie token (anonymous cart id)
- Server validates inputs with Zod

### Milestone 3 — Coupons & Pricing (with tests)
Acceptance:
- Apply coupon by code
- Pricing computed server-side
- Unit tests cover pricing, rounding, idempotency

### Milestone 4 — Stripe Checkout (Test Mode)
Acceptance:
- Create Stripe session from server
- Total equals computed totals
- Return page indicates success/failure
- Order record created at least via MVP confirmation path

### Milestone 5 — Admin Orders Dashboard
Acceptance:
- `/admin/orders` lists orders
- Protected by simple admin gate (env-based email allowlist is OK for MVP)

---

## 12) Agent Working Rules (Project-Specific)

- Always read this file before acting.
- Stay inside MVP scope and milestones.
- Prefer smallest viable implementation.
- Add/adjust tests whenever touching pricing, coupons, checkout, or auth.
- Never introduce features related to real rockets or regulated weapons.

---

## 13) Notes / TODO

- Postgres support can be added later; start with SQLite.
- Webhooks can be added later; MVP can use return URL verification but must be clearly marked.
- Add Playwright e2e tests later if needed.
