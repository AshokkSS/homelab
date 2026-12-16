# OrderManager: online orders tracked from the mailbox

*Private repo. Python, Flask, SQLAlchemy, Postgres, HTMX + Alpine.js, Railway.*

Online orders from several retailers arrive as a stream of emails: confirmation, dispatch, ready to collect, delivered, cancelled. OrderManager reads those emails from the mailboxes you connect, turns each one into an order with a status, and shows them all on one page that keeps itself current. It also follows parcels on the carriers' own tracking and sends notifications when something needs you.

## Design
- **One parser per retailer** behind a shared registry (Argos, Amazon, Pokémon Center, John Lewis, Hamleys, Miniso), each pinned by golden-file tests on real email layouts. A shared amount reader handles details such as prices of £1,000 and over.
- **Status as progress:** every status falls into one of five groups (waiting, on the way, arrived, needs you, cancelled). The Orders page is built around those groups, and an order still waiting to ship after two weeks is flagged as "gone quiet".
- **Multi-user and safe to host:** each user sees only their own orders and mailboxes. Mailbox passwords are encrypted at rest, and logins to internal mail servers are refused. Sign-ins are throttled, logout ends every session, and CSRF protection, a Content-Security-Policy and security headers are on. CSV exports escape cells a spreadsheet would run as formulas.
- **Reliable background work:** mailbox polling and parcel tracking run as separate pollers. One failing poller doesn't stop the others, each takes its turn, and work is fenced to the lease holder. Orders are versioned on every change, so the page refreshes only what moved.
- **Split shipments:** an order counts as delivered only when every parcel has arrived.
- **A second mail source over an API:** besides direct mailbox logins, orders can come in through a hosted inbox service (AYCD Inbox) that only needs an API key. The user lists the addresses to watch and switches stores on one at a time. Each address is searched by a task the service runs, and the results are collected on a later pass. Network calls run outside database transactions, under a hard time budget. Each pass serves users in turn and caps how many tasks it sends. If a result can't be stored, that address isn't marked as done, so the email is found again later.
- **Drops by day:** every store except Amazon groups orders into one drop per purchase day. The day comes from the purchase date in the email, never later than the first email for the order. Dates written without a year take it from the email. Amazon keeps its invite waves.
- **Alerts for emails it can't read yet:** when a retailer sends a new kind of order email, such as a dispatch notice in a new layout, OrderManager doesn't guess. It leaves the order alone and sends one alert per kind of email, not one per order, with the full email attached as a sample to write the new parser from. Marketing with no order in it is ignored. On the inbox API, this runs as a separate search beside the order search, so a marketing email can't push past an order email.
- **Filling gaps from later emails:** when a later email mentions an order again, it fills in missing details such as product photos. Items are matched by SKU, then by name, and only then by position, so one product's details never land on another. Argos product photos are worked out from the SKU.

## How it was built
Built with Claude Code and reviewed by Codex, slice by slice. CI runs the test suite and headless browser checks before the deploy image is built, and pushes are scanned for committed secrets. The suite has **656 tests** (653 passed, 3 skipped on the last run).

Some newer work was done by a **local 27B model**: tests for the Orders page helpers, and a bug fix. The bug was that "Today / Yesterday" labels counted 24-hour periods instead of UK calendar days, BST included. Claude picks a narrow task and writes a precise brief, checking the expected values against the real code first; for the bug, that includes cases the old code fails. The local model does the work in an isolated git worktree. Claude reviews it, checks that the tests fail on the old or deliberately broken code, and Codex approves before anything is committed. See [Local AI](../local-ai.md).

## What it shows
Turning messy, retailer-specific email into reliable structured data. A multi-user web app hardened for hosting. Background workers that recover on their own. And a working division of labour between cloud and local AI models.
