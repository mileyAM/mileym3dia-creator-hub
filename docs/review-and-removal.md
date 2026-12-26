# Creator Hub — Your Control Loop (plain language)

The machine keeps moving on its own. You just check in and remove anything
you don't like. Nothing needs your approval to *keep running* — approval is
only for the borderline stuff.

## What happens automatically (Mon + Thu)

1. The bot checks ~45 sources (music, video, design, AI, creator business).
2. It throws out duplicates, junk, and anything on your blocklist.
3. **High-confidence finds go straight into the live directory**: trusted
   source + real description + link actually works.
4. Everything else waits in the **review queue** — it is NOT on the site.
5. The site redeploys itself. You get a **digest issue** on GitHub listing
   exactly what was added and what is queued.

## Where to see what was added

- **GitHub → Issues**: the digest issue (e.g. "Creator Hub digest
  2026-12-28: 6 added, 11 queued"). Close it when you've looked.
- **The live site**: new tools carry the tag `auto` until you verify them.
- **`data/proposals/review-queue.json`**: everything waiting on you.

## Removing a tool (3 ways, easiest first)

1. **Blocklist (permanent, recommended):** open `data/blocklist.json` on
   GitHub, tap the pencil, add the name or domain, commit:
   ```json
   { "names": ["Spammy Tool"], "domains": ["spammy.example"], "urls": [] }
   ```
   Next run deletes it from the directory and never re-adds it.
2. **Delete the entry:** remove its block from `data/resources.json`.
   (It may come back if rediscovered — that's what the blocklist prevents.)
3. **Tell Gritz / your other AI:** "remove X from the Creator Hub" and it
   does the blocklist edit for you.

## Approving queued tools

Open `data/proposals/review-queue.json`, pick the good ones, and either
move them into `data/resources.json` by hand or tell Gritz "promote these
from the queue." Delete the rest from the queue file — or just leave them;
they never reach the site on their own. Queue entries older than ~60 days
can be bulk-deleted safely.

## Quality gates (why junk mostly stays out)

- Source trust: only 10 curated sources can auto-add; Reddit, launch sites
  and newsletters are review-only, always.
- Relevance score: at least 2 creator keywords, 2 in the winning category
  (existing rule in `discover.py`); auto-add needs score ≥ 3.
- Description must be at least 60 characters (no empty/placeholder cards).
- Link must respond live at promote time.
- Reject list already blocks crypto/casino/news/obituary-type content.
- Blocklist is checked before everything, every run.

## Spam protection

- No public submission form in this pipeline — only feeds/APIs you chose.
- Community submissions (future WordPress side) stay pending-review and
  never mix with this auto pipeline.
- If a source starts sending junk, flip its `"trust"` to `"review"` in
  `scripts/discovery/sources.json`, or delete the source. One-line change.

## Your rhythm

Twice a week the digest lands. Skim it (2 minutes), blocklist anything bad,
promote anything great from the queue, close the issue. That's it.
