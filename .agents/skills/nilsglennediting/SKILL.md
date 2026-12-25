---
name: nilsglennediting
description: Edit long-form editorial essays and talking-head documentaries (16:9 primary, 9:16 vertical cuts) using the Scholarly Talking-Head Documentary grammar extracted from Nils Glenn's top outlier videos (70-80% clean talking head, 1.15x-1.18x centered punch-in zooms, left-third artifact PiP overlays, dark-scrim color-coded parallel quote plates, annotated maps, minimalist on-camera term definitions, and restrained warm documentary audio/SFX), styled to the creator's Terracotta Paper design system. Use when editing a video, building a HyperFrames timeline, generating an edit plan / spotting sheet, or cutting a talking-head documentary essay.
---

# `nilsglennediting` — Editorial Documentary Video Editor

Edit talking-head documentary essays so they feel intimate, scholarly, visually purposeful, and bingeable—never noisy or over-edited. Every visual cut earns its screen time by clarifying a text, artifact, map, or parallel.

> **Identity rule**: Reuse only the *editing grammar, pacing, typography, framing, zooms, and sound design* below. Never reuse any reference creator's face, voice, footage, logo, or show name. Always apply the creator's own brand tokens from `frame.md` / `brand/tokens.css` (Terracotta Paper by default).

## When to read bundled references
- Exact frame-by-frame measurements & what is measured vs inferred: `references/measured-grammar.md`
- Copy-pasteable HyperFrames HTML + GSAP scene/overlay snippets: `references/templates-hyperframes.html`
- Sound effects spotting sheet, LUFS mix levels & local audio calibrator: `references/sfx-spotting-guide.md`

---

## 1. Visual Architecture & Screen-Time Budget

Pick the mode based on whether talking-head footage is supplied (`1920×1080`):

### Mode A — Talking-Head Documentary (Host on Camera)
| Layer / Shot Type | Target Share | Purpose & Placement |
|---|---|---|
| **Talking-Head A-Roll (Wide `1.00x`)** | ~50–60% | Medium chest-up shot, eye-level, host centered/slightly right, visible mic acceptable, calm warm/cool studio depth. **Zero burned-in word-by-word captions on 16:9 talking head.** |
| **Talking-Head Punch-In (`1.15x–1.18x`)** | ~15–20% | Hard cut to `scale: 1.175` (centered on eyes/upper chest) on key thesis lines, paradoxes, or dry comedic punchlines; hard cut back to `1.00x`. |
| **Full-Screen Art, Maps & Quote Plates** | ~15–23% | Classical oil paintings, monochrome engravings, ancient maps with drawn highlight circles, and dark-scrim primary-source quote plates (single or side-by-side comparison). |
| **Left-Third Artifact PiP Overlays** | ~5–12% | Clean archival cutouts (portraits, artifacts, scroll fragments, manuscripts) placed in the **left third (`x: 8%–38%, y: 12%–72%`)** while the host keeps talking—never covering the speaker's face or mic. |
| **Minimal On-Camera Term Callouts** | As needed (2–5s) | Unboxed bold text directly over A-roll when defining a foreign, historical, or technical term (`term: plain definition`). |

### Mode B — Voiceover-Only / Faceless Documentary (e.g., Google Flow Clips + Production Table)
- **Strict 7–10 Second Scene Cadence**: Without a talking head on screen, **NEVER hold a static still for 20–40 seconds**. Change scenes every **7–10 seconds** (~200–250 scenes per 30–35 min video), monotonically word-aligned to the exact spoken narration line in the production table.
- **Mute Source Clip Audio (`-an`)**: Always strip AI-generated clip audio from Google Flow / Veo clips so only the mastered `-14 LUFS` voiceover and spotted documentary SFX play.
- **Gentle Speed-Fit**: Trim clips cleanly when spoken duration ≤ clip length; apply subtle `1.05x–1.35x` cinematic slow-motion (`setpts`) when a spoken beat slightly exceeds an 8–10s clip.
- **Mandatory Visual QA on Duplicates & AI-Text Clips**: Before rendering, visually inspect a contact sheet of duplicate takes AND every typography, quote, chart, map, timeline, or end-card AI clip. Automatically replace any clip with garbled spelling, broken numbers, wrong citations, or off-brand visuals (e.g., bright-blue cartoon icebergs) with crisp **Terracotta Paper 1920×1080 HTML/SVG plates**.
- **Non-Interruptive Chapter Ribbons**: Overlay sleek 4-second **Terracotta Paper Chapter Lower-Third Ribbons** (`CHAPTER 01 / 07`) over the opening clip of each part so pacing never stalls.

---

## 2. Pacing, Rhythm & Narrative Flow

- **Spoken cadence**: Target **130–187 WPM** conversational or documentary narration. Preserve brief human breaths (`0.85s` between major parts).
- **Cold open (0:00–0:30)**: Zero "Hey guys welcome back" intro. Open directly *in media res* on a concrete scene, riddle, or paradox; drop the first visual proof within **5–15 seconds**.
- **Chapter rhythm**: Divide essays into **7–10 chapters** (~2.5–5 minutes each).
- **Hold discipline**:
  - **Voiceover-only / Flow mode**: Strictly **7–10s** average per scene cut.
  - **Talking-head mode**: Left-Third PiP artifacts hold **3.0–5.5s**; full-screen paintings/maps hold **4.0–8.0s** with slow subtle drift (`scale: 1.00 → 1.04`); quote plates hold **0.5s + 0.3s/word**.

---

## 3. Zooms & Camera Motion Grammar

1. **Talking-Head Punch-In (Signature Move)**:
   - **Scale**: `1.00` → **`1.15` to `1.18`** (measured benchmark: **`1.175`**).
   - **Transform origin**: `50% 42%` (locks eye line so the viewer never feels a vertical jump).
   - **Cut type**: **Hard cut** (0-frame jump) on a sentence boundary or rhetorical pivot. Do NOT use sluggish 1-second zooms on talking head, and NEVER use bouncy/overshoot eases.
   - **Frequency**: Every 15–35 seconds during dense talking-head stretches to reset visual attention without frantic energy.
2. **Slow Archival Drift (Full-Screen Art & Maps)**:
   - Linear or gentle `power1.inOut` scale from `1.00` → `1.035–1.05` (or subtle 2–3% horizontal pan) over the shot's full duration (`4–8s`).
3. **Overlay Entrances (Split-Personality by Format)**:
   - **16:9 Long-Form**: `0.35s–0.55s` `power3.out` (`y: +14px → 0`, `opacity: 0 → 1`) for PiP artifacts & quote plates; exits 40% shorter (`0.22s–0.30s` `power2.in`).
   - **9:16 Vertical Cuts**: Tighter `0.25s–0.30s` `power3.out` entrances; `0.14s–0.18s` exits; active-word captions above `672px` from bottom edge.

---

## 4. Typography & Color System

Bridge the **editorial documentary quote/highlight mechanics** directly with the creator's locked **`Terracotta Paper`** tokens (`frame.md` / `brand/tokens.css`):

| Role | Font Family (HyperFrames Bundled) | Color Token | Usage |
|---|---|---|---|
| **Chapter / Display Titles** | `Playfair Display` (700) | `#1C1917` on `#F5F1E8` paper (or `#F5F1E8` on dark plate) | Chapter openers, pull-quotes (`500 italic`), giant stat numerals |
| **Quote Plates & Term Callouts** | `Inter` (600–700) | `#F5F1E8` over `#21150C` (`rgba(28,25,23,0.72)`) dark painting scrim | Primary-source quotes, side-by-side text comparisons, unboxed on-camera term definitions (`term: meaning`) |
| **Metadata / Citations / Chapters** | `IBM Plex Mono` (500, uppercase, `0.09em` tracking) | `#C2593F` or `#ECE6D8` | Chapter index (`01 / 07`), verse/book citations, archival dates |
| **Highlight 1 — Primary Parallel** | `Inter` (700) | **Warm Gold `#E5A93B`** | Column headers & first matching phrase pair on side-by-side text comparisons |
| **Highlight 2 — Secondary Parallel** | `Inter` (700) | **Muted Archival Cyan `#5CA8C4`** | Second matching structural parallel across compared texts |
| **Highlight 3 — Tension / Focal** | `Inter` (700) | **Burnt Terracotta `#C2593F`** | Climax parallel highlight, map highlight circles, 9:16 active caption word, lower-third accent bar |

**Bans**: Zero neon purple/cyan AI glows, zero drop shadows on flat paper cards (use fine `1.5px` ink hairlines on light paper; subtle dark text-shadow ONLY on unboxed white text directly over footage/paintings), zero dense walls of bullet text (except when reading a real primary-source quote aloud with animated phrase highlighting).

---

## 5. The 5 Core Edit Beats (Build Every Timeline From These)

1. **Left-Third Artifact PiP**: Crisp archival cutout/portrait/scroll in `left: 7%; top: 14%; width: 29%` over A-roll; `4px` radius, `1.5px` warm ink border (or paper archival matte + mono date tag). Stack 2–3 slightly offset (`+28px x, +22px y`) for rapid historical name-drops.
2. **Dark-Scrim Primary Quote Plate (Single & Side-by-Side Comparison)**: Full-bleed dramatic painting/library dimmed to ~42–52% (`rgba(33,21,12,0.68)` overlay). Reveal text cleanly in sync with narration. When proving a parallel between two texts, split into **2 columns** (`44% / 44%`) with Warm Gold headers and animate color-coded highlights (`#E5A93B`, `#5CA8C4`, `#C2593F`) right as the narrator reads each matching phrase.
3. **Annotated Historical Map**: Parchment or topographic map with slow `1.00 → 1.04` drift + animated SVG **Terracotta/Crimson hand-drawn oval or route path** (`stroke-dashoffset` draw-in over `0.65s`).
4. **Minimalist On-Camera Term Callout**: Unboxed `Inter 600` (`#F5F1E8` with soft `0 2px 10px rgba(28,25,23,0.85)` readability shadow) at top-left or lower-center chest (`word: plain definition`) holding 3–5s while narrator defines a term.
5. **Chapter Title Plate / Pull-Quote Beat**: Full-bleed `#F5F1E8` Warm Paper plate with `IBM Plex Mono` index (`02 / 07`), `1.5px` hairline draw-in (`scaleX: 0 → 1`), and `Playfair Display` title (≤ 8 words) for major structural transitions.

See `references/templates-hyperframes.html` for copy-pasteable HyperFrames + GSAP implementations of all 5 beats.

---

## 6. Sound Design & Audio Mix (`references/sfx-spotting-guide.md`)

> *Note: Specific SFX choices below are calibrated from transcript cues and documentary craft (`inferred` because YouTube blocked direct raw audio downloads on the remote VM); refine with `references/sfx-spotting-guide.md` whenever a local `.mp4` reference clip is supplied.*

- **Voice-first mix**: Close-mic narration at **`-14 LUFS`** integrated (`-1 dBTP` true peak max).
- **Music bed**: Warm minimal ambient piano / low strings / subtle historical drone at **`-26` to `-22 dB`** (`~0.12–0.15` volume), gently ducked under voice. **Drop music to silence** for 1–2s right before a deadpan joke or major thesis twist.
- **Restrained micro-SFX** (transient placed **1 frame after** visual cut; rotate 2–3 takes; `3–6 dB` over bed):
  - **Left-Third PiP enter**: Soft paper pop / tactile card tap (never loud cartoon pop)
  - **Quote reveal / Term callout**: Ultra-subtle soft pen/key tick or quiet paper brush
  - **Map circle draw**: Soft pencil/chalk stroke (`0.6s`)
  - **Full-screen painting / Chapter plate**: Low warm cloth/air swell or quiet room-tone page turn
  - **Talking-head `1.175x` punch-in**: **SILENT** (clean visual cut only—no annoying whoosh on every jump cut!)

---

## 7. Editing Workflow (Step-by-Step)

When the user asks to edit a video or build an edit plan with this skill:
1. **Read context**: Check `frame.md`, `brand/tokens.css`, and `brand/about_me/` first.
2. **Transcribe & chapter the A-roll**: Get word-level timestamps (`npx hyperframes transcribe` or `tools/yt.py transcript`) and mark **7–10 chapter beats**, every **quote/citation**, every **foreign/technical term**, every **named person/artifact/location**, and every **punchline/thesis turn**.
3. **Generate the Beat & Spotting Sheet**: Map every 10–25s window to one of the 5 visual beats + `1.175x` punch-ins + music-drop / SFX cues—verifying talking head stays ~70–80% on 16:9 so visuals feel intentional, not chaotic.
4. **Build in HyperFrames (or export NLE edit guide)**: Use `references/templates-hyperframes.html` with root `data-composition-variables` pointing at `Terracotta Paper` tokens; follow `/hyperframes` contract (`check --json` + `snapshot --review`).
5. **Cut 9:16 Vertical Teasers**: Pull the cold open (0:00–0:35) and sharpest side-by-side quote or map reveal into a `1080×1920` composition with `0.30s` reveals and Terracotta active-word captions above `y = 1248`.
6. **Pre-Delivery QA Checklist**:
   - Cold open hooks in ≤ 5s with zero welcome filler?
   - Punch-ins locked at `1.15x–1.18x` centered on eyes (`50% 42%`) with silent hard cuts?
   - Zero PiP overlays covering speaker's face/mic?
   - Side-by-side quote highlights synced cleanly to spoken phrases?
   - All text inside 80% title-safe (`y ≤ 1248` on 9:16), zero neon glows, zero pure `#000000`/`#FFFFFF`?
   - Audio normalized to `-14 LUFS`, music bed `-26` to `-22 dB`, SFX transients aligned +1 frame after cuts?
