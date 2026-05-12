# ledger-node-sqlite

A minimal double-entry bookkeeping ledger, persisted in SQLite via Node's built-in [`node:sqlite`](https://nodejs.org/api/sqlite.html) module — no third-party dependency, no ORM.

The whole repo exists to make one thing legible: the *Transaction Example* from the Wikipedia article on [Double-entry bookkeeping](https://en.wikipedia.org/wiki/Double-entry_bookkeeping#Transaction_Example). If you can read the test file and follow what the ledger does, the repo has done its job.

Requires **Node 22 or newer** — `node:sqlite` is built into Node from that release on.

## The scenario

Four accounts, four journal entries, one final state.

| # | Narrative | Debit | Credit | Amount |
|---|---|---|---|---|
| 1 | Buy inventory on credit | Inventory | Liabilities | 10 000 |
| 2a | Sell inventory for cash | Cash | Equity | 15 000 |
| 2b | Recognize relief of inventory | Equity | Inventory | 10 000 |
| 3 | Pay the vendor | Liabilities | Cash | 10 000 |

Final balances: **Cash = 5 000**, **Equity = 5 000**, Inventory = 0, Liabilities = 0.

(Wikipedia's example books the sale directly to `Equity` instead of going through temporary `Revenue` / `Cost of Goods Sold` accounts that close to equity at year-end. This repo follows Wikipedia's simplification exactly.)

## Core rules

Every journal entry names **exactly one debit account and one credit account** with the same amount — the schema enforces this (one row per entry, two FK columns). That makes `Σ debits == Σ credits` structurally true across the whole ledger; it can't drift.

The two remaining checks are:

1. `amount > 0`.
2. Every referenced account exists.

That's it. No periods, no audit trail, no VAT, no multi-currency, no reversal, no split entries. See the [orm-fight hub](https://github.com/orm-fight) for the GoB-compliant superset design.

## Running

```
npm install
npm test
```

Tests run on an in-memory SQLite database — nothing is written to disk. There are no runtime dependencies; `npm install` exists only to set up dev tooling (test runner is also built-in to Node, so the dep tree is essentially empty).

## Why node:sqlite

It is the only entry in the series with **zero third-party dependencies**. Useful as the supply-chain-security floor: anything that depends on more than `node` itself is choosing to expand its dependency graph.

## Units

Amounts are stored as **integer dollars** to keep the tests readable (`10000` means $10,000). A production ledger would use minor units (cents) to avoid any ambiguity; that is deliberately skipped here for the sake of a readable narrative.

## Siblings

This is one repo in the [orm-fight](https://github.com/orm-fight) series — the same scenario implemented over many TypeScript ORMs and SQL drivers, used to track release cadence, CVEs, and SBOM drift over time. This repo is the **zero-dependency baseline**.

- [`ledger-node-sqlite`](https://github.com/orm-fight/ledger-node-sqlite) (this repo) — Node 22+ built-in `node:sqlite`
- [`ledger-sqlite3`](https://github.com/orm-fight/ledger-sqlite3) — async no-ORM (`sqlite3`, callback-based, promisified)
- [`ledger-better-sqlite3`](https://github.com/orm-fight/ledger-better-sqlite3) — synchronous no-ORM (`better-sqlite3`)
- [`ledger-prisma`](https://github.com/orm-fight/ledger-prisma) — [Prisma](https://www.prisma.io/) ORM
- Additional ORMs (Drizzle, TypeORM, MikroORM, Kysely, Sequelize, Objection.js) planned
