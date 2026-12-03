# DirectLoot Brand Guidelines (`brand-guidelines.md`)

## 1. System Context & Objective
- **Brand:** DirectLoot (`DirectLoot.com`)
- **Domain:** Digital gaming storefront selling in-game currency, items, accounts, and boosting services for *Path of Exile 2*, *Diablo 4*, *Diablo II: Resurrected*, and *Path of Exile*.
- **Target Audience:** Time-strapped ARPG players (ages 24–42) who understand endgame mechanics and want fast, safe, zero-friction build enablement.
- **Core Aesthetic:** "Dark Luxury Armory" — combining gritty, dark-fantasy ARPG motifs (keyholes, forged iron, obsidian stone, loot beams) with modern, trustworthy fintech/e-commerce UX.

---

## 2. Hard Constraints (MUST / NEVER)
- **MUST** default to dark mode across all UI surfaces (`#0B0C0E` canvas, `#131519` cards).
- **MUST** preserve the two-tone logo colors: Legendary Amber (`#FE9A00`) for `"Direct"` and Ancient Parchment (`#E1D3BC`) for `"Loot"`.
- **MUST** use `tabular-nums` (`JetBrains Mono`) for all prices, stock counts, and delivery timers.
- **MUST** specify exact delivery methods (`Face-to-Face Trade`, `In-Game Mail`, `Self-Play Carry`) and live stock numbers on product listings.
- **NEVER** use light-mode/white backgrounds (`#FFFFFF`) for pages, cards, or logo placement.
- **NEVER** use bubbly pill shapes (`border-radius: 9999px`) on buttons or cards; keep corners sharp/chamfered (`4px`–`6px`).
- **NEVER** use spammy "gold-seller" copy (ALL-CAPS sentences, excessive exclamation marks, vague claims like `"100% SAFE CHEAPEST ONLINE"`).
- **NEVER** flatten the two-tone logo into a single monochrome color or add blurry outer drop-shadows.

---

## 3. Design Tokens

### CSS Custom Properties
```css
:root {
  /* Brand Core (Extracted from Logo SVG) */
  --color-brand-primary: #FE9A00;      /* RGB: 254, 154, 0   | "Direct", Primary CTAs, Keyhole face */
  --color-brand-parchment: #E1D3BC;    /* RGB: 225, 211, 188 | "Loot", Display headings, High-emphasis text */
  --color-brand-amber-dark: #C06800;   /* RGB: 192, 104, 0   | Keyhole bevel, Primary button hover */
  --color-brand-umber: #673C03;        /* RGB: 103, 60, 3    | Keyhole inner shadow, Metallic borders */

  /* Dark UI Surfaces */
  --color-bg-canvas: #0B0C0E;          /* RGB: 11, 12, 14    | Main page background (9.2:1 contrast with #FE9A00) */
  --color-bg-surface: #131519;         /* RGB: 19, 21, 25    | Product cards, Sidebars, Checkout panels */
  --color-bg-elevated: #1C1F26;        /* RGB: 28, 31, 38    | Hover states, Dropdowns, Inputs, Modals */
  --color-border-subtle: #2A2E38;      /* RGB: 42, 46, 56    | 1px structural borders, Table dividers */
  --color-text-muted: #98948C;         /* RGB: 152, 148, 140 | Secondary metadata, Flavor text, Breadcrumbs */

  /* Semantic & Item Rarity Accents */
  --color-status-verified: #10B981;    /* RGB: 16, 185, 129  | In Stock, Online Seller, Verified Escrow */
  --color-rarity-unique: #AF6025;      /* RGB: 175, 96, 37   | PoE Uniques / Diablo Mythic tags */
  --color-rarity-currency: #F5D08A;    /* RGB: 245, 208, 138 | Orbs, High Runes, Gold, Summoning Mats */
  --color-rarity-service: #38BDF8;     /* RGB: 56, 189, 248  | Boosting, Boss Carries, Mirror Services */

  /* Game Category Accents */
  --color-game-poe2: #F59E0B;          /* Path of Exile 2 */
  --color-game-d4: #DC2626;            /* Diablo 4 */
  --color-game-d2r: #3B82F6;           /* Diablo II: Resurrected */
  --color-game-poe1: #E11D48;          /* Path of Exile 1 */

  /* Typography */
  --font-display: 'Cinzel', Georgia, serif;
  --font-sans: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
  --font-mono: 'JetBrains Mono', monospace;

  /* Geometry */
  --radius-sm: 4px;
  --radius-md: 6px;
}
