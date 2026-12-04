# A personal cashback Chrome extension

*Private repo. JavaScript, Chrome Manifest V3.*

Cashback sites only pay out if you start your shopping trip from their link. This extension does that automatically: open a product page at a supported retailer, and it saves the URL, opens the cashback site's merchant link, lets the tracking redirects finish, then returns you to the product.

## Design
- **Opt-in, personal use:** it's an unpacked extension for my own Chrome profile. Automatic activation is a switch in the popup, a retailer is only added when I use the cashback site's own "Shop now" link for it (or add it by hand), and Activate / Retry can be pressed manually instead. It uses the cashback site's normal links and makes no claim on the programme's behalf.
- **Learns retailers:** use a cashback site's "Shop now" link once and that retailer is remembered. Mappings can be edited in the popup.
- **Doesn't get in the way:** home, basket, account and checkout pages never trigger it. After activation it stays quiet on that retailer for 30 minutes, including tabs opened from it.
- **Recovers from stalls:** stalled tracking pauses after about 90 s, with Activate / Retry / Return-to-product buttons. It never resubmits a purchase.
- **Privacy by allowlist:** settings live in local storage, and in-flight data in session storage (cleared when the tab or browser closes). The diagnostic log records only allowlisted fields: no cookie values, IDs, full URLs or form contents. Content scripts run top-frame only, and page scripts can't send commands to the extension.

## How it was built
Built with Claude Code from a recorded browser session (kept out of git, because it contained credentials), with **24 tests** around the activation state machine and URL handling.

## What it shows
A small, careful browser extension: least-privilege data handling, a clear state machine, and a UI that recovers well when things go wrong.
