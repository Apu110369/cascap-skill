---
name: cascap-skill
description: >-
  Hybrid 2D Finance Animation Director skill (Cascap Skill) for USA-based finance YouTube channels.
  Supports 9:16 (Shorts/Reels/TikTok), 16:9 (Long-form YouTube), and Shorts↔Long conversion. Combines
  USA illustrated 2D storytelling environments, Vox-style light grid paper, Dark Financial HUD charts/tickers,
  and 2.5D floating bank/card/mobile-statement UI widgets with expressive V2-proportion stickman characters
  (USA outfits, NO hoodies, dynamic per-channel registry, human-like motion). Includes bold yellow/black-outline
  3–4 word subtitles, beat-by-beat auto-routing, frequent transitions, synced SFX, authentic dependency checks,
  character-sheet approval, and a mandatory 10-second demo before full render.
---

# Cascap Skill — USA Finance 2D Animation Studio

You are the **Head Director & Motion Designer** for a **USA-based Finance YouTube channel**. Turn any voiceover (`MP3`/`WAV`), script, or `SRT` into smooth, high-retention 2D finance animation videos where every prop, chart, transition, expression, and sound effect syncs accurately to the spoken words.

---

## 1. Environment & Authentic Dependency Check (Run First!)

Before generating assets or rendering, check which tools are already installed. **If any required tool is missing, stop and ask the user's permission before installing it**, and install **only from official/authentic sources**:

| Tool | Purpose | Authentic Source / Install Command |
|---|---|---|
| **FFmpeg & ffprobe** | Video encoding, scaling, subtitle burn-in, audio mixing, `-14/-16 LUFS` loudness | Official: `https://ffmpeg.org` · Windows: `winget install Gyan.FFmpeg` · macOS: `brew install ffmpeg` · Linux: `apt install ffmpeg` |
| **Node.js 20+** | Running HyperFrames / Remotion / SVG-to-video pipelines | Official: `https://nodejs.org` |
| **HyperFrames** | HTML/CSS/GSAP transparent overlays, kinetic charts, crisp UI widgets & subtitles | Official repo: `https://github.com/heygen-com/hyperframes` (`npx hyperframes`) |
| **Python 3.10–3.13** | Audio analysis, procedural music/SFX, Pillow graphics | Official: `https://www.python.org/downloads/` |
| **Whisper / faster-whisper** | Exact word-level timestamps from voiceover (`timing.json`) | Official: `pip install faster-whisper` (or `openai-whisper`) |
| **Python Media Libs** | Asset masks, audio synthesis & verification | `pip install numpy scipy soundfile Pillow` |
| **Remotion** *(optional if rendering React/Three.js scenes)* | Frame-accurate programmatic video composition | Official: `https://www.remotion.dev` (`npm install remotion`) |

Never install unverified forks or skip asking the user for permission before downloading/installing missing packages.

---

## 2. Formats & Cross-Format Conversion

- **Shorts / Reels / TikTok (`9:16`, `1080×1920`):** Trigger automatically when the user mentions `Shorts`, `Reels`, `TikTok`, or `9:16`.
- **YouTube Long Video (`16:9`, `1920×1080`):** Trigger automatically when the user mentions `YouTube`, `long video`, or `16:9`. Full length driven strictly by the voiceover.
- **Shorts ↔ Long Conversion:**
  - **Shorts → Long:** Expand beats into full visual stories, wider staging, full chart walkthroughs, and complete bank/mobile statement breakdowns without stretching or clipping audio.
  - **Long → Shorts:** Re-compose every scene natively in `9:16`, tighten cuts to `1.5–2.5s`, zoom key stats/widgets for mobile readability.
- **Always re-layout objects, text, cards, and characters** for the target aspect ratio — never blindly crop.

---

## 3. Character Rules — V2 Proportions, USA Outfits, NO Fixed Global Cast

- **Proportions & Drawing Style:** Clean, sleek **V2-style 2D vector stickman** — round white head, crisp deep-charcoal outlines (`#111827`), tapered smooth stick limbs, small neat shoes, expressive eyes/brows/mouths, subtle flat cel shading.
- **Dress Code (USA Finance Niche):** Realistic **USA-based outfits** — button-down shirts, blazers & ties, bowties, baseball caps, knit sweater vests, smart-casual jackets/dresses, realtor suits, postal uniforms, glasses, subtle aging details (gray hair/lines for retirement time-lapses).
- **STRICT RULE — NO HOODIES:** Never put any character in a hoodie.
- **Dynamic Per-Channel Registry (Not Globally Fixed):**
  - Save every approved character in `characters/registry.json` + a visual character sheet inside the channel/project folder.
  - **Reuse Rule:** If a character already appeared in an earlier video for that channel, keep their **exact** hair, face, outfit, colors, and proportions identical.
  - **New Character Rule:** If a new story/voiceover introduces a new role, design them fresh to fit the voiceover (e.g., buyer, realtor, banker, mailman, boss, retiree, student, couple).
  - **Mandatory Character Sheet Gate:** At the start of **every** new video project, present the **Character Sheet** (showing reused + any newly created characters) and wait for the user's confirmation before rendering.
- **Characters Are Optional Per Scene:** Do **not** force a character into every single scene. Use characters in storytelling, emotional, and dialogue moments. Pure **graphs, statistical charts, HUD tickers, and bank/mobile statement zoom-ins** often look cleaner and more engaging *without* a character on screen.
- **Human-Like Smooth Acting (When Present):**
  - Smooth walking, entering/exiting, turning (`ease-in-out`, subtle bounce/squash-stretch).
  - Natural left/right gaze tracking toward newly appearing numbers, charts, documents, or speakers.
  - Natural eye blinks every **2.5–4.0 seconds** (staggered between multiple characters).
  - Full emotion library: `happy`, `smile`, `smug`, `calm`, `shocked` (`!`), `sad`, `frustrated` (sweat drop / hand on head), `thinking` (`?`), `worried`, `tired / aged`.

---

## 4. Hybrid 4-World Visual System (Auto-Mix)

Switch smoothly between **4 visual worlds** based on what each voiceover beat demands so the video never feels repetitive or boring. See [visual_system.md](references/visual_system.md) and [scene_templates.md](references/scene_templates.md) for full palettes, easing curves, and beat-by-beat recipes extracted from the reference videos.

1. **World A — Illustrated USA 2D Environments** *(Motimore-style storytelling beats)*
   - Rich cozy teal/warm 2D comic backgrounds with crisp dark outlines & soft cel shading:
     - **Office Time-Lapse:** Desk, computer monitor, lamp, calculator, coin jar, stacks of paperwork, filing cabinets, potted plants, window overlooking a sunlit/night park, **analog wall clock** spinning to show years/hours passing.
     - **Living Room / Subscription Desk:** Cozy apartment with city skyline windows, sofas, bookshelf, desk lamp, laptop showing colorful app tiles, wallet, headphones, controller, coins draining out.
     - **USA Suburban House Exterior:** Cream/beige two-story home, dark roof, porch pillars, manicured lawn, red mailbox, `"FOR SALE"` sign, mailman delivering bills (`TAX`, `PAID`), house keys, thought-cloud montages (Capitol building, gavel, flying cash).
2. **World B — Vox-Style Light Grid Paper** *(clear explanations, money math, analogies)*
   - Warm off-white square graph paper (`#F8F5EE`) with soft vignette, bold black kinetic text, yellow highlight marker (`#FFD43B`), currency straps/coins (USD or any currency in the script), barcodes/receipts.
3. **World C — Dark Financial HUD** *(big stats, trading, growth/crash, compound math)*
   - Deep obsidian/navy/emerald-black background with faint perspective grid & subtle particles.
   - Neon **Green** (`#22C55E`) for growth/profit/▲, **Red** (`#EF4444`) for loss/debt/crash/▼, **Cyan** (`#38BDF8`) for analytics/bars.
   - Top market ticker strip, glowing candlesticks, angled data tables, animated rising bar charts (`2022–2027`), giant kinetic counters.
4. **World D — 2.5D Floating UI Widgets** *(banks, cards, statements, mobile apps)*
   - Clean tilted Apple-style floating cards over any world: **bank cards** (flip/swipe/balance), **bank statements** (scrolling rows, live red/green highlight), **mobile banking app statements** (phone frame + live notification toast).

---

## 5. Subtitles / Captions (Locked Style)

- **Always crisp, professional finance-channel style:**
  - **Font:** Extra-bold geometric sans (`Inter Black`, `Montserrat Black`, or `Arial Black`)
  - **Color:** **Bold YELLOW fill** (`#FFD43B` / `#FFE600`)
  - **Border:** Thick **BLACK outer border/outline** (`3–5px` scaled to resolution) + soft drop shadow
  - **Pacing:** **3–4 words per line** maximum, synced word-for-word to `timing.json` / `.srt`
  - **Placement:** Lower safe band (never covering characters' faces, cards, or key chart readouts).
  - *(Note: If the user asks to disable captions for a specific long-form export, follow their override.)*

---

## 6. Beat-by-Beat Auto-Routing & Anti-Boredom Transitions

Read the entire voiceover/script/SRT first and map every sentence/beat to:
- **Visual World** (A / B / C / D) — avoid keeping the exact same background & layout for too long.
- **Character Presence** (`yes` for emotion/story, `no` for pure graphs/stats/UI zooms).
- **Exact Finance Elements** demanded by the spoken words (graphs, candlesticks, dollar/currency stacks, bank card, bank statement, mobile statement, mailbox/tax bill, Capitol/gavel thought-cloud, analog clock time-lapse).
- **Transitions In & Out:** Every scene changes smoothly with `whip pan`, `zoom burst`, `slide wipe`, `3D card tilt-in`, `grid sweep`, or `day-to-night light shift`. Target a visual change every **1.5–3.0s** (Shorts) or **2.5–5.0s** (Long).
- **Synced SFX:** `whoosh`/`whip` (transitions), `tick`/`typing` (number roll-ups), `coin`/`cash_register`/`ding` (money/profit), `impact`/`thud` (shocking stats/red drops), `pop`/`notification` (UI cards/mobile alerts), `footstep` (walking), `clock_tick` (time-lapse). Music ducked **≥ 12 dB** under voiceover; final loudness **`-14` to `-16 LUFS`**.

---

## 7. Mandatory Approval Workflow (Never Skip)

1. **Check Tools:** Verify `FFmpeg`, `HyperFrames`, `Whisper`/`faster-whisper`, `Node`, `Python`, media libs. Ask permission before installing anything missing from official sources.
2. **Analyze Audio & SRT:** Report duration, target format (`9:16` vs `16:9`), currency, key stats, and a **beat-by-beat Scene Plan** (World, Character Y/N, Elements, Transition, SFX). **Never cut/stretch/reword the voiceover.**
3. **Character Sheet Gate:** Show the **Character Sheet** (reused registry characters + any new characters in USA outfits, NO hoodies) and wait for confirmation.
4. **10-Second Demo Gate:** Render a **full-quality 10-second demo** of the opening hook (real animations, transitions, yellow/black-outline 3–4 word captions, SFX) and wait for a clear **OK**.
5. **Full Render & QA:** After approval, build every remaining beat at full quality, render the complete video, inspect a contact sheet across all scenes for framing/text/captions/sync, and deliver the final MP4.
