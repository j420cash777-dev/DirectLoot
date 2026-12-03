# DirectLoot Logo, Iconography & UI Motifs

## Logo Usage Rules
- **Two-Tone Integrity:** Always render `"Direct"` in Legendary Amber (`#FE9A00`) and `"Loot"` in Ancient Parchment (`#E1D3BC`). Never flatten into a single monochrome color.
- **Clear Space:** Maintain a minimum clear space equal to the height of the keyhole icon (`1x`) on all four sides of the full wordmark.
- **Approved Backgrounds:** Place the full logo only on `#0B0C0E` (Abyssal Obsidian), `#131519` (Forged Basalt), or dark gunmetal/stone gradients.
- **Prohibited Treatments:** Never place the logo on white/light backgrounds or add blurry outer drop-shadows that soften the blackletter serifs.

## Favicon & Social Monogram
- **Glyph:** Isolate the orange keyhole `"D"` (`#FE9A00` face, `#C06800` bevel rim, `#673C03` inner shadow).
- **Container:** Center inside a `#0B0C0E` rounded-square container (`border-radius: 22%`) with a `1px solid #673C03` inner stroke and `14%` internal padding.

## UI Motifs & Component Language
- **Keyhole Motif:** Use the keyhole silhouette in login/auth flows (`"Unlock Your Vault"`), order completion states (`"Loot Unlocked"`), and VIP tier indicators.
- **Chamfered Geometry:** Use `4px`–`6px` corners or subtle angled corner clips (`clip-path`) on primary CTA buttons and featured banners to echo the chiseled serifs of the wordmark. Never use `border-radius: 9999px` pill buttons.
- **Loot-Beam Card Borders:** Add a `2px` top border to product cards matching the item tier (`--color-brand-primary` for Featured, `--color-rarity-currency` for Currency, `--color-rarity-service` for Boosting).
- **Section Dividers:** Separate major sections with a `1px` horizontal gradient (`transparent -> #2A2E38 -> #673C03 -> #2A2E38 -> transparent`) with a small centered diamond glyph.
