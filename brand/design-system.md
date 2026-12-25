# Terracotta Paper — Video Brand Design System

*Locked: 2026-12-24*  
*Machine-readable HyperFrames spec:* [`frame.md`](../frame.md) · *CSS variables:* [`brand/tokens.css`](./tokens.css)

---

## 1. Brand Foundation
- **Genre**: Editorial Essay, Storytelling & Documentary
- **Aesthetic**: Warm Minimalist / Human Documentary — tactile, calm, organic, understated
- **Canvas Polarity**: Warm editorial light (`#F5F1E8`) paired with footage-first dark warm scrims (`rgba(28, 25, 23, 0.78)`)
- **Primary Formats**:
  - **YouTube Long-Form**: `1920×1080` (`16:9`), `30 fps`
  - **Shorts / Reels**: `1080×1920` (`9:16`), `30 fps`

---

## 2. Color System — Terracotta & Espresso

> **Rule**: Never use sterile `#FFFFFF` or harsh `#000000`. Every neutral carries a subtle warm paper or espresso undertone.

| Token | Role | Value | Usage |
|---|---|---|---|
| `--color-ground` | Warm Paper | `#F5F1E8` | Full-bleed title plates, archival mattes, stat cards |
| `--color-ground-elevated` | Warm Stone | `#ECE6D8` | Hairline bar tracks, quiet secondary surfaces |
| `--color-dark-plate` | Deep Espresso | `#1C1917` | Contrast dark plates, deep ink |
| `--color-ink` | Primary Ink | `#1C1917` | Headlines, body titles, strong borders |
| `--color-ink-muted` | Warm Umber | `#57514B` | Body copy, subtitles on light, citations |
| `--color-ink-light` | Warm Taupe | `#8A8178` | Archival tags, timestamps, quiet labels |
| `--color-accent` | **Burnt Terracotta** | `#C2593F` | Focal emphasis: chapter index, stat numerals, active caption word, lower-third accent bar |
| `--color-secondary` | **Muted Sage** | `#5E6B52` | Secondary comparison bars, subtle supporting accent |
| `--color-rule` | Warm Hairline | `rgba(28, 25, 23, 0.22)` | Dividers, archival photo borders, card outlines |
| `--color-rule-strong` | Structural Hairline | `rgba(28, 25, 23, 0.72)` | Chapter divider rules, stat header rules |
| `--color-scrim` | Espresso Scrim | `rgba(28, 25, 23, 0.78)` | Text-fitted backing for captions & lower-thirds over footage |

---

## 3. Typography — Literary Documentary

All three families are **natively bundled in HyperFrames** (zero missing-font render surprises):

1. **Display & Editorial Voice — `Playfair Display`**
   - Chapter titles (`700`), section headings (`600`), pull-quotes (`500 italic`), giant stat numerals (`700` in Terracotta).
2. **Body, Context & Captions — `Inter`**
   - Concise stat context (`500`), lower-third names (`600`), 16:9 subtitles (`500`, 42px), 9:16 vertical captions (`600`, 58px).
3. **Metadata & Provenance — `IBM Plex Mono`**
   - Chapter numbers (`01 / 04`), uppercase eyebrows (`0.09em` tracking), source citations, archival years & photo labels.

---

## 4. Surfaces & Framing — Paper & Hairlines
- **Hairlines**: `1.5px` warm ink rules define structure (`scaleX: 0 → 1` reveal from left).
- **Corners**: Crisp `4px` on frames, cards, and caption scrims (`2px` on data bars).
- **Shadows**: **None (`none`)**. Depth comes from paper contrast, typography scale, and whitespace.
- **Negative Space**: Respect `90%` action-safe and `80%` title-safe boundaries; keep graphic frames breathing and uncluttered.

---

## 5. The 5 Signature Documentary Components

1. **Chapter Title Plate**
   - Full-bleed `#F5F1E8` warm paper plate.
   - `IBM Plex Mono` index (`01 / 04`) in Terracotta + `1.5px` structural hairline draw-in + `Playfair Display` title (≤ 8 words).
2. **Pull-Quote & Citation Card**
   - Warm paper container with `1.5px` rule border, oversized translucent Terracotta `“` mark, `Playfair Display` italic quote, and `IBM Plex Mono` source citation beneath a hairline rule.
3. **Minimal Lower-Third**
   - Anchored bottom-left inside 80% title-safe zone.
   - `3px` Burnt Terracotta vertical bar + compact warm espresso scrim (`4px` radius) + `Inter 600` name + `IBM Plex Mono` role/date line.
4. **Data & Stat Callout**
   - One hero number per frame. Giant `Playfair Display 700` Terracotta numeral + single concise `Inter 500` context line (≤ 12 words) + clean hairline bar track (`#ECE6D8` track, `#C2593F` fill, `#5E6B52` comparison).
5. **Archival Framing**
   - Documentary photo, clipping, or B-roll inset inside a warm paper matte (`#F5F1E8` padding, `1.5px` inner ink rule) with an `IBM Plex Mono` caption bottom-left and year/archive reference bottom-right.

---

## 6. Split-Personality Motion Grammar

| Dimension | 16:9 YouTube Long-Form | 9:16 Shorts / Reels |
|---|---|---|
| **Enter Duration** | `0.50s – 0.65s` (`power3.out`) | `0.25s – 0.35s` (`power3.out`) |
| **Exit Duration** | `0.28s – 0.35s` (`power2.in`) | `0.14s – 0.18s` (`power2.in`) |
| **Reading Hold** | `1.5s – 2.5s` deliberate holds | `0.9s – 1.4s` brisk holds |
| **Text Entrance** | Subtle `+14px → 0` slide + opacity fade | Crisp `+10px → 0` slide + opacity fade |
| **Hairline Reveal** | `scaleX: 0 → 1` (`0.60s`) | `scaleX: 0 → 1` (`0.30s`) |
| **Footage Cuts** | Clean hard cuts; subtle `1.00 → 1.03` Ken Burns on archival stills | Tight rhythmic cuts synced to sentence beats |

---

## 7. Hybrid Caption Rules
- **16:9 Long-Form**: Bottom-anchored `96px` from bottom edge, centered, `4–6` calm words per group in `Inter 500` (`42px`, `#F5F1E8`) inside a tight text-fitted espresso scrim (`rgba(28,25,23,0.78)`, `4px` radius).
- **9:16 Shorts / Reels**: Bottom edge `≥ 672px` from bottom (`y ≤ 1248` in `1080×1920`, clearing platform UI), `3–5` conversational words per group in `Inter 600` (`58px`). The active spoken word highlights in Burnt Terracotta (`#C2593F` text inside dark scrim, or `#C2593F` pill fill with `#F5F1E8` ink when extra contrast is needed).

---

## 8. Audio & Sound Design — Intimate & Warm
- **Voice**: Close-mic, warm narration leading the mix (`-14 LUFS` integrated, peaks `-16` to `-12 dB`).
- **Music Bed**: Restrained acoustic piano, warm strings, or gentle ambient bed sitting at `-26` to `-22 dB`, softly ducked under voice.
- **Foley**: Subtle organic cues only — soft paper rustle on chapter plate cuts, continuous quiet room tone, low-level cloth/air breath on hairline reveals. No harsh synthetic risers or EDM hits.

---

## 9. Explicit Brand Bans (Never Do This)
1. **No neon / AI purple-blue glows or synthetic gradients** — keep all colors tactile, matte, and grounded.
2. **No dense slides** — strict limit of **one clear idea / ≤ 12 words** per graphic frame.
3. **No drop shadows** — hierarchy comes from paper tones, `1.5px` hairlines, and typographic contrast.
4. **No bouncy / overshoot eases** — calm editorial deceleration only.

---

## 10. Workspace Folder Map
```text
Antigravity-Video-Editing-Skills/
├── frame.md                  # Normative HyperFrames design spec (auto-loaded)
├── brand/
│   ├── design-system.md      # This brand manual
│   ├── tokens.css            # CSS custom properties & HyperFrames variables
│   ├── about_me/             # Creator profile, voice, bullseye, competitors
│   └── assets/               # fonts/, logos/, luts/, music/, sfx/
├── research/                 # downloads/, frames/, thumbnails/, notes/
├── templates/                # Reusable HyperFrames scenes & caption skins
├── projects/                 # Individual video compositions
├── exports/                  # Rendered 16:9 & 9:16 exports
└── tools/                    # yt.py, reel_fetch.py, thumbs.py, script_check.py
```
