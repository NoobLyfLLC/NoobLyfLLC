## NoobLyf, LLC

I'm an accountant, and I got tired of fixing the same problems in client books: entries that don't balance, edits that
erase history, bank lines nobody reviewed. So I built **[AccLyf Books](https://acclyfbooks.com)**, double-entry accounting
software for US small businesses: invoicing, bills, bank feeds, reconciliation, inventory, projects, a client portal and
400+ reports.

It runs the books of three real businesses close to home and is open to other businesses for early access.
You can try a sample company without signing up: https://acclyfbooks.com/try

### How it's built

I write the accounting rules and approve every change; AI coding agents (Claude, through Claude Code) write the code
under those rules. A reviewer on a different model checks every pull request, and the ledger rules (balanced entries,
integer cents, no edits to posted entries, locked periods, an audit row for every change) are enforced again inside Postgres.

**By the numbers:** 24 days from first commit to a pilot-ready build · 500+ pull requests reviewed and approved · 400+ reports

**Next.js · TypeScript · PostgreSQL · Prisma · Vercel · Stripe · Vitest · Playwright**

### Pinned

- **[acclyf-books-showcase](https://github.com/NoobLyfLLC/acclyf-books-showcase)**: the story, architecture diagrams
  and short illustrative snippets. The product's source code is private.
