<p align="center">
  <img src="./assets/banner.svg" alt="Richard Effah Yeboah — reliable commerce software and systems that recover" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/richyeff">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="https://kintampoafricanmarket.com">Live store</a>
  &nbsp;·&nbsp;
  <a href="https://prince-inventory-manager.vercel.app">POS demo</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/richardeyeboah/resume">Resume</a>
</p>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="420" />
</p>

I build software that money and inventory have to trust.

Computer Science at **Grambling State University** (May 2028). Most of my time goes into production commerce: server-authoritative checkout, Stripe fulfillment that stays idempotent, and native apps that share the same API contracts. On the systems side: Raft, durable recovery, and tests that prove failure modes—not just happy paths.

---

## Selected work

### QuantaFs
**Distributed key-value store · Java · Raft · gRPC · RocksDB · Kubernetes**

Majority-committed writes, retry-safe sequential sessions, snapshots, and persistent recovery after leader replacement.

- **526 automated tests** plus a repeatable local Kubernetes failure/recovery demo
- Leader Pod replaced, persistent volume reused, saved data verified
- Majority-loss refusal demonstrated; benchmark methodology published

[70s demo](https://github.com/user-attachments/assets/dc12ddce-c965-4ef6-9ab4-46bf61bf3366) · [Repository](https://github.com/richardeyeboah/QuantaFs) · [Benchmarks](https://github.com/richardeyeboah/QuantaFs/blob/main/docs/benchmarks.md)

https://github.com/user-attachments/assets/dc12ddce-c965-4ef6-9ab4-46bf61bf3366

---

### Kintampo African Market
**Production grocery commerce · Next.js · TypeScript · PostgreSQL · Stripe · SwiftUI**

Live storefront for an African & Caribbean grocery retailer: catalog, accounts, pickup, shipping, staff tools, and native customer/manager apps.

- Server-owned prices, tax classes, frozen checkout quotes
- Idempotent Stripe webhook fulfillment + atomic inventory RPCs
- **68 Playwright tests** · SwiftUI customer + staff targets

[Live store](https://kintampoafricanmarket.com) · [Repository](https://github.com/richardeyeboah/ecommerce-order-management) · [Architecture](https://github.com/richardeyeboah/ecommerce-order-management/blob/main/docs/architecture/SYSTEM_OVERVIEW.md)

---

### Prince Auto — Inventory & POS
**Mechanic-shop operations · React · TypeScript · PostgreSQL · Supabase**

Shared stock, parts and labor sales, customer balances, receipts, and reporting—wired so sales, inventory, and money move together.

- Atomic database operations for sale + stock + ledger
- Offline sales sync with idempotent retries

[Demo](https://prince-inventory-manager.vercel.app) · [Repository](https://github.com/richardeyeboah/prince-inventory-manager)

---

### Emergency Department Simulator
**Java 21 · Swing · priority triage**

Ten rooms, live timers, priority queues, and automated tests around intake and room assignment.

[Repository](https://github.com/richardeyeboah/Emergency-Department-Simulator)

---

## Stack

| Layer | Tools |
|------|--------|
| Languages | TypeScript · Java · Swift · Python · SQL |
| Applications | React · Next.js · SwiftUI · Node.js |
| Data & payments | PostgreSQL · Supabase · Stripe · RocksDB |
| Cloud & pipelines | Vercel · Docker · Kubernetes · GitHub Actions |
| Systems | gRPC · Raft |
| Verification | Playwright · Vitest · JUnit |

---

## Elsewhere

- ColorStack & NSBE — peer study groups, workshops, interview prep
- Headstarter fellowship — shipped multiple full-stack products under tight deadlines

---

<p align="center">
  <strong>Seeking software engineering internships</strong><br />
  Full-stack · backend · systems<br /><br />
  <a href="https://www.linkedin.com/in/richyeff">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="mailto:kkras5050@gmail.com">Email</a>
</p>
