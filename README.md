## NoobLyf, LLC

We make **[AccLyf Books](https://acclyfbooks.com)**, cloud double-entry accounting for US small businesses:
invoicing, bills, bank feeds and review, reconciliation, inventory, projects, a client portal and 400+ reports,
with setups for specific kinds of business and a workspace for accounting firms.

It runs the books of three real businesses close to home and is open to other businesses for early access.
You can try a sample company without signing up: https://acclyfbooks.com/try

### How it's built

An accountant sets the rules and reviews every change; AI coding agents (Claude, through Claude Code) write the code
under those written rules. A separate reviewer on a different model checks every pull request, and the ledger's rules
(balanced entries, integer cents, append-only history, locked periods, audit rows) are enforced again inside Postgres.

**Next.js · TypeScript · PostgreSQL · Prisma · Vercel · Stripe · Vitest · Playwright**

### Pinned

- **[acclyf-books-showcase](https://github.com/NoobLyfLLC/acclyf-books-showcase)**: the story, architecture diagrams
  and short illustrative snippets. The product's source code is private.
