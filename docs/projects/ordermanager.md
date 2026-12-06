# OrderManager: online orders tracked from the mailbox

*Private repo. Python, Flask, SQLAlchemy, Postgres, HTMX + Alpine.js, Railway.*

Online orders from several retailers arrive as a stream of emails: confirmation, dispatch, ready to collect, delivered, cancelled. OrderManager reads those emails from the mailboxes you connect, turns each one into an order with a status, and shows them all on one page that keeps itself current. It also follows parcels on the carriers' own tracking and sends notifications when something needs you.

## Design
- **One parser per retailer** behind a shared registry (Argos, Amazon, Pokémon Center, John Lewis, Hamleys, Miniso), each pinned by golden-file tests on real email layouts. A shared amount reader handles details such as prices of £1,000 and over.
- **Status as progress:** every status falls into one of five groups (waiting, on the way, arrived, needs you, cancelled). The Orders page is built around those groups, and an order still waiting to ship after two weeks is flagged as "gone quiet".
- **Multi-user and safe to host:** each user sees only their own orders and mailboxes. Mailbox passwords are encrypted at rest, and logins to internal mail servers are refused. Sign-ins are throttled, logout ends every session, and CSRF protection, a Content-Security-Policy and security headers are on. CSV exports escape cells a spreadsheet would run as formulas.
- **Reliable background work:** mailbox polling and parcel tracking run as separate pollers. One failing poller doesn't stop the others, each takes its turn, and work is fenced to the lease holder. Orders are versioned on every change, so the page refreshes only what moved.
- **Split shipments:** an order counts as delivered only when every parcel has arrived.

## How it was built
Built with Claude Code and reviewed by Codex, slice by slice. CI runs the test suite and headless browser checks before the deploy image is built, and pushes are scanned for committed secrets. The suite has **588 tests** (585 passed, 3 skipped on the last run).

Some newer work was done by a **local 27B model**: tests for the Orders page helpers, and a bug fix. The bug was that "Today / Yesterday" labels counted 24-hour periods instead of UK calendar days, BST included. Claude picks a narrow task and writes a precise brief, checking the expected values against the real code first; for the bug, that includes cases the old code fails. The local model does the work in an isolated git worktree. Claude reviews it, checks that the tests fail on the old or deliberately broken code, and Codex approves before anything is committed. See [Local AI](../local-ai.md).

## What it shows
Turning messy, retailer-specific email into reliable structured data. A multi-user web app hardened for hosting. Background workers that recover on their own. And a working division of labour between cloud and local AI models.
