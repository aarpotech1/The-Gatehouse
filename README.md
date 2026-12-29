# THE GATEHOUSE

**By AARPOTECH 1** — The Ledger merged with the Grok Transfer road, in one program.

One line: *Every store on one page, every dollar counted, zero counted as zero — and every file on its road.*

## What it is

The Gatehouse is the meeting of two houses on one face:

- **The Ledger** — Captain Rick's store monitor and wallet (design paper in `THE-LEDGER-DESIGN.md`, brief in `PROJECT-BRIEF.md`).
- **Grok Transfer** — the single-page road that moves files between Grok, FluidMilk (FreeMilk) and Muse AI as one Markdown bundle, with the Vault and GitHub on the same page.

The whole program is one self-contained `index.html` — styles, scripts, credits and diagnostics combined inside it — and runs entirely on the device. Nothing is uploaded.

## Tabs

- **To Grok / From Grok** — bundle files into one Markdown document and split a bundle back into files, each fingerprinted with SHA-256.
- **Stores** — the store watch: listings with the duplicate-listing alarm, traffic, sales, fees shown plain, payouts and their gates in plain words, and store health (a store that cannot take money is flagged CANNOT SELL, never silently counted). Every figure prints its source and the time it was read, and a figure that could not be read is labeled NOT READ, never guessed.
- **Wallet** — the money screen: every store's balance and pending payout rolled into one total; money in by day / week / month / all time; **sales and donations in separate columns, always**; fees shown, never buried; owner-entered cash positions in their own marked row, labeled OWNER-ENTERED with the date.
- **GitHub / Vault** — the Grok Transfer road's repository work, local backups and memory panel, carried over whole. The Vault also holds named backups of the ledger book (stores, sale records, cash positions and the change report), restored from the Vault tab; the Stores tab exports and imports the same book as a JSON file. Owner-entered figures stay marked OWNER-ENTERED and nothing is uploaded.

## The watch, the bell and the report

- **Master ON/OFF switch on the face** — OFF means no store is read, no sweep runs, the book simply rests.
- **The watch** — a full read whenever the program opens and a scheduled check daily at 08:46.
- **Report on change only** — silence when nothing moved, a report the moment something does. Every reported line is kept in the change report.
- **The first sale bell** — the first order on any store rings loud; every sale after rings softer.
- **Each alert its own sound** — the loud first-sale bell, the softer sale chime, a dull thud when a store's gate shuts, a rising ring when a gate opens, and a double tick for a duplicate listing. A switch on the Stores tab chooses between all sounds, the bell only, or silence.
- **Alerts** — payout landed or changed · a store's gate changed · duplicate listing found · a store's health changed · figures corrected downward.
- **Sweeps kept** — every sweep is recorded with its time and what moved in a Sweeps table on the Stores tab, filtered by store, with a clear button for old sweeps.

## Keys live in The Handshake

The Gatehouse holds no passwords of its own: it asks The Handshake (the house vault) for the key it needs, uses it, and keeps nothing. A key entered on the Stores tab lives in memory for this session only and is let go when the page closes — never written to disk. **Hand the keys back** forgets them at once.

## Readers

Gumroad, eBay and itch.io are read live through their official APIs (Gumroad products and sales; eBay active listings from the Inventory API and orders with their fees from the Fulfillment API; itch.io published games, health, and earnings/purchases as itch.io reports them), used at ordinary rates, stopping dead on any rate-limit answer. An eBay key is either an access token or `client_id:client_secret`, which is exchanged for an application token at the identity endpoint; an itch.io key is the API key from the account's API keys page. On itch.io the fee and the donation split are not in the API, so they are labeled NOT READ and entered by hand; its health check flags a store with no published, buyable game as CANNOT SELL with the reason said plainly. The other stores standing today — Meta payouts, Stripe / KUJO, Microsoft Store, Google Play, Apple App Store — are entered by hand for now, always labeled OWNER-ENTERED; new readers slot in store by store.

## House law carried in this repo

Master ON/OFF switch on the face · readable source · FCC NOTICE — RECEIVE-ONLY SOFTWARE in the paperwork (`FCC-NOTICE.txt`) · share-cookie with `COOKIE-CONSENT.txt` (an invitation, never data — no figure or key ever travels) · every maker thanked in `CREDITS.txt` · written for AI and human learning, to harm neither. The Gatehouse only READS the owner's own stores; it places no orders, moves no money, changes no listing.

## One file, updatable

The app shows its version in the footer (currently `3.0.0`). Releases are declared in `updates.json`; **Check for updates** reads it and offers **Reload to update**.

## Diagnostics

*Run diagnostics* in the footer runs the built-in self-test on the device — the Grok Transfer checks (fence escaping, bundle round trip, fingerprints, zip, path safety, vault, memory, cache cleaner, shared sign-in) and the Ledger's (wallet keeps sales and donations apart, counts every figure once, flags duplicate listings, labels an unread checkout NOT READ) — and reports PASS/FAIL per check. Nothing is sent anywhere.
