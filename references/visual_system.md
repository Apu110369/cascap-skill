# Cascap Skill — Visual System & Motion Reference

Extracted from all 13 Pinterest reference pins + 8 uploaded screenshots (Motimore-style USA illustrated finance storytelling, Dark Financial HUD, Vox-style Grid Paper & Money Collage, Trading/Candlestick Explainers, and Apple-style 2.5D UI Widgets).

## 1. Color Tokens

### World A — Illustrated USA 2D Environments
- Office Walls: `#2F6F7E` / `#3D8391` (cool teal) contrasting against warm desk wood `#8C5E3C` & amber lamp glow `#F59E0B`
- Living Room: `#4D8A8C` teal walls, twilight skyline `#2D3A4B`, warm wood `#B07D52`, cozy gold lamp `#FBBF24`
- USA Suburban Exterior: cream siding `#F3E7C9`, dark charcoal roof `#2B3038`, teal front door `#2A6F68`, lawn green `#5E9B47`, red mailbox `#B9443A`, golden sunlight `#FDE68A`
- Outlines: `#111827` (crisp comic dark outline, subtle cel shading)

### World B — Vox Light Grid Paper
- Canvas: `#F8F5EE` (warm cream off-white) · Grid: `#E6E0D3` (1px square grid, ~36px spacing at 1080p)
- Ink: `#111827` · Highlight Marker: `#FFD43B` · Cards: `#FFFFFF` with crisp dark border & soft shadow

### World C — Dark Financial HUD
- Canvas: `#070B12` (obsidian-navy) / `#06130E` (emerald-black)
- Grid: `rgba(56, 189, 248, 0.08)` or `rgba(34, 197, 94, 0.08)`
- Profit / Up / Growth: `#22C55E` · Loss / Debt / Crash: `#EF4444` · Neutral Analytics: `#38BDF8` · Wealth Gold: `#F59E0B`
- HUD Text: `#F8FAFC`

### World D — 2.5D Floating UI Widgets
- Light Card: `#FFFFFF`, border `rgba(17,24,39,0.12)`, radius `24px`
- Dark Card: `#111827`, border `rgba(255,255,255,0.14)`, radius `24px`
- Highlight Rows: Debit `rgba(239,68,68,0.18)` / `#EF4444` · Credit `rgba(34,197,94,0.18)` / `#22C55E`

## 2. Subtitle Spec (Locked)
- Font: Extra-bold geometric sans (`Inter Black`, `Montserrat Black`, or `Arial Black`)
- Fill: **Bold Yellow** `#FFD43B` (or `#FFE600`)
- Border: **Thick Black Outline** `#000000` (`3–5px` at 1080p) + soft drop shadow
- Max words per line: **3–4 words**
- Safe zone (`9:16`): `1320px–1540px` vertical · Safe zone (`16:9`): bottom `80px–160px` margin

## 3. Character Styling & Anti-Hoodie Policy
- V2 clean stickman proportions: round white head, crisp black outline, tapered stick limbs, small neat shoes, expressive eyes/brows/mouths.
- **USA-based outfits:** button-down shirts, blazers, ties, bowties, baseball caps, knit vests, smart-casual jackets/dresses, realtor suits, postal uniforms, glasses.
- **NO hoodies** on any character.
- Character Registry file per channel: `characters/registry.json` (stores ID, name, role, age group, hair, outfit, colors, glasses/hat, default props).

## 4. Motion & Transition Easing
- Enter / Card Pop: `cubic-bezier(0.16, 1, 0.3, 1)` with subtle `1.0 → 1.07 → 1.0` settle
- Camera Drift: continuous gentle `2%–6%` push or pan per shot
- Transitions: `0.18s–0.32s` whip pan, zoom burst, grid wipe, 3D card tilt-in, or day→night light sweep
- Counters: `tabular-nums` so rolling dollar amounts never jitter sideways
- Multi-currency: render exact currency symbol mentioned in the script (`$`, `€`, `£`, `৳`, `₹`, `¥`, etc.)
