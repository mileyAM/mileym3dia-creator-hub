# Creator Hub — Sleek Redesign Spec (match mileym3dia.com staging)

Goal: the hub stops looking like a separate lavender/slate app and reads as
the same site as staging. Most of this is variable + font swaps in
`website/src/style.css` and one font link in `website/index.html` — the
current CSS already has brand vars (`--m3-red` etc.), so this is a reskin,
not a rewrite.

## Brand tokens (single source of truth)

```css
:root{
  --m3-red:#EF252C; --m3-purple:#8B38DC; --m3-blue:#258DFF;
  --m3-lime:#D4F329; --m3-offwhite:#F5F5F0;
  --bg-canvas:#080808;          /* was slate #0F1017 */
  --bg-surface:#101014;         /* cards */
  --bg-surface-hover:#16161C;
  --bg-surface-elevated:#1A1A21;
  --bg-surface-sunken:#0C0C0F;
  --header-bg:rgba(8,8,8,.92);
  --border-subtle:rgba(255,255,255,.10);
  --border-medium:rgba(255,255,255,.18);
  --text-primary:#F5F5F0; --text-secondary:#C9C9D1; --text-muted:#8E8E99;
}
```
Rules: **no yellow anywhere** (check star/favorite + pricing chips), lime is
the only yellow-green, red is primary action, purple/blue are category
accents only. Light theme: keep, but re-tint to off-white `#F5F5F0` canvas,
white cards, same accents; eyebrow text on light = dark red `#C81E24`
(lime on white is unreadable — same fix as staging).

## Typography

- `website/index.html`: replace Plus Jakarta Sans with **Bebas Neue**
  (headings) + keep Inter (body) + JetBrains Mono (chips/labels):
  `family=Bebas+Neue&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500`
- `style.css`: every `font-family:'Plus Jakarta Sans'` → `'Bebas Neue'`
  with `letter-spacing:.02em; text-transform:uppercase;` on `.hero-title`,
  section titles, `.tool-card` titles can stay Inter 600 (Bebas at card
  size is hard to read — headings only).
- Hero title scale up: `clamp(3rem,7vw,5.5rem)`, tight leading .95.
- Eyebrows/kickers: JetBrains Mono, 11px, letter-spacing .18em, lime on
  dark / dark-red on light, no dot markers.

## Header (`.site-header`, `.header-inner`)

- Big logo top-left like staging: logo mark + wordmark **MILEYM3DIA** in
  Bebas, white, **only the 3 red** (`MILEYM<span class="three">3</span>DIA`,
  `.three{color:var(--m3-red)}`). Check `renderHeader()` in
  `website/src/main.js` for current wordmark markup.
- Sticky, blur backdrop, 1px bottom border `--border-subtle`, height ~72px,
  logo constrained so it never clips (max-height 56px).
- Nav/actions: outline buttons, red filled primary (Submit/Start).

## Hero (`.hero-section`, `.hero-title`, `.hero-pill`)

- One header only — no duplicate title band. Eyebrow, Bebas headline with
  one accent word (red or lime, not both), plain subcopy, big search.
- `.hero-pill`: mono, lime border/text on dark.
- Stats row: tools count, categories, "updated automatically Mon + Thu".

## Search + chips (`.search-input`, category tabs, `.chip-tag`, `.subcat-pill`)

- Search: dark sunken field, 56px tall, lime focus ring, mono placeholder.
- Category chips: pill outline, active = red fill white text; counts in mono.
- Subcategory pills: smaller, active = purple tint. Horizontal scroll on
  mobile with fade edge, no wrapping mess.

## Cards (`.tool-card`, `.original-card`)

- `--bg-surface`, 1px border, radius 16px, hover: lift 2px + border-accent
  (category color) + shadow. Top accent bar via existing `--card-accent`.
- Category accent map: music purple, video red, design blue, AI lime
  (text dark on lime), business off-white, tools grey.
- Pricing chip: Free = lime tint, Paid = outline, Unknown = muted (hide
  "unknown" label entirely — 239 tools show it; silence looks cleaner).
- Favorite star: lime when active, never yellow.
- Description: 2-line clamp; placeholder "discovered in…" descriptions
  should be hidden until enriched (data fix, noted in README).

## Buttons, modal, footer

- Primary red, secondary outline, ghost text. Radius 10px, Inter 600.
- Modal matches card surface; footer mirrors staging (logo, CREATE.
  CAPTURE. ELEVATE. with ELEVATE lime, columns, no coming-soon copy).

## File-level checklist

1. `website/index.html` — font link swap; title/meta count 320→333+ (or
   drop the number: "300+ creator tools" so it never goes stale).
2. `website/src/style.css` — `:root` + light-theme vars, font-family swaps,
   hero/card/chip/search tweaks above. Search/replace is most of it.
3. `website/src/main.js` — wordmark 3-red span in `renderHeader()`,
   hide unknown-pricing chip in `getPricingLabel()`, category accent map
   in `getAvatarColors()` aligned to palette.
4. Verify mobile 390px + desktop, dark + light, keyboard focus visible.
