---
version: 1.0
name: Terracotta Paper — Editorial Documentary Frame System
description: >
  Video-first brand design system for warm minimalist editorial essays and human documentaries.
  Unified across 16:9 (1920x1080) YouTube long-form and 9:16 (1080x1920) Shorts/Reels.
  Warm paper canvas (#F5F1E8), deep espresso ink (#1C1917), burnt terracotta (#C2593F) primary accent,
  muted sage (#5E6B52) secondary accent. Playfair Display + Inter + IBM Plex Mono.
  Paper & Hairlines geometry: fine 1.5px warm ink rules, generous negative space, crisp 4px corners,
  zero drop shadows. Split-personality motion and hybrid format captions.
unit: 1920x1080 @ 30fps primary (16:9); 1080x1920 @ 30fps vertical (9:16)
principle: warm tactile restraint · one idea per frame · atoms are sacred

colors:
  bg: "#F5F1E8"
  bg-elevated: "#ECE6D8"
  bg-dark-plate: "#1C1917"
  text: "#1C1917"
  text-muted: "#57514B"
  text-light: "#8A8178"
  text-on-dark: "#F5F1E8"
  primary: "#C2593F"
  primary-soft: "rgba(194, 89, 63, 0.14)"
  secondary: "#5E6B52"
  secondary-soft: "rgba(94, 107, 82, 0.14)"
  rule: "rgba(28, 25, 23, 0.22)"
  rule-strong: "rgba(28, 25, 23, 0.72)"
  scrim: "rgba(28, 25, 23, 0.78)"
  positive: "#4F6B48"
  negative: "#A63A2B"

radii:
  frame: "4px"
  card: "4px"
  scrim: "4px"
  bar: "2px"
  rule: "0px"

typography:
  # Display & Editorial Headlines (Playfair Display — bundled in HyperFrames)
  h1:           { fontFamily: "Playfair Display", cqw: 4.6, weight: 700, lineHeight: 1.08, tracking: "-0.02em", color: "text" }
  h2:           { fontFamily: "Playfair Display", cqw: 3.1, weight: 600, lineHeight: 1.14, tracking: "-0.015em", color: "text" }
  pull-quote:   { fontFamily: "Playfair Display", cqw: 2.6, weight: 500, style: "italic", lineHeight: 1.32, color: "text" }
  stat-num:     { fontFamily: "Playfair Display", cqw: 6.2, weight: 700, lineHeight: 0.96, tracking: "-0.02em", color: "primary" }
  quote-mark:   { fontFamily: "Playfair Display", cqw: 7.5, weight: 700, lineHeight: 0.55, color: "primary", opacity: 0.28 }
  # Body, Context & Captions (Inter — bundled in HyperFrames)
  body:         { fontFamily: "Inter", cqw: 1.35, weight: 400, lineHeight: 1.5, color: "text-muted" }
  stat-context: { fontFamily: "Inter", cqw: 1.55, weight: 500, lineHeight: 1.35, color: "text" }
  lower-name:   { fontFamily: "Inter", cqw: 1.6, weight: 600, lineHeight: 1.2, color: "text-on-dark" }
  caption-16x9: { fontFamily: "Inter", px: 42, weight: 500, lineHeight: 1.25, color: "text-on-dark" }
  caption-9x16: { fontFamily: "Inter", px: 58, weight: 600, lineHeight: 1.18, color: "text-on-dark" }
  # Metadata, Chapters, Citations & Archival Tags (IBM Plex Mono — bundled in HyperFrames)
  chapter-idx:  { fontFamily: "IBM Plex Mono", cqw: 0.95, weight: 500, tracking: "0.10em", upper: true, color: "primary" }
  eyebrow:      { fontFamily: "IBM Plex Mono", cqw: 0.85, weight: 500, tracking: "0.09em", upper: true, color: "text-muted" }
  citation:     { fontFamily: "IBM Plex Mono", cqw: 0.9, weight: 400, tracking: "0.06em", upper: true, color: "text-muted" }
  archival-tag: { fontFamily: "IBM Plex Mono", cqw: 0.85, weight: 500, tracking: "0.08em", upper: true, color: "text-light" }

spacing:
  pad-x-16x9: "6cqw"
  pad-y-16x9: "5.5cqw"
  pad-x-9x16: "8cqw"
  pad-y-9x16: "10cqw"
  rule-weight: "1.5px"
  rule-gap: "20px"
  safe-action: "90%"
  safe-title: "80%"
  caption-bottom-16x9: "96px"
  caption-bottom-9x16: "672px"

components:
  chapter-title-plate:
    backgroundColor: "{colors.bg}"
    border: "none"
    rule: "1.5px solid {colors.rule-strong} (draws left-to-right)"
    typography: "{typography.chapter-idx} (e.g. '01 / 04') + {typography.h1}"
    shadow: "none"
    description: "Full-bleed warm paper chapter opener. Max 1 short title line (<= 8 words). Generous whitespace."
  pull-quote-card:
    backgroundColor: "{colors.bg}"
    border: "1.5px solid {colors.rule}"
    rounded: "{radii.card}"
    accent: "Oversized {typography.quote-mark} + 1.5px {colors.primary} top/left rule"
    typography: "{typography.pull-quote} + {typography.citation}"
    shadow: "none"
    description: "Editorial quotation card with Playfair italic text and IBM Plex Mono source attribution."
  minimal-lower-third:
    backgroundColor: "{colors.scrim}"
    borderLeft: "3px solid {colors.primary}"
    borderBottom: "1.5px solid {colors.rule}"
    rounded: "{radii.frame}"
    typography: "{typography.lower-name} + {typography.eyebrow} (role / date in #ECE6D8)"
    shadow: "none"
    description: "Anchored bottom-left inside 80% title-safe box. Crisp hairline reveal; zero drop shadow."
  data-stat-callout:
    backgroundColor: "{colors.bg}"
    borderTop: "1.5px solid {colors.rule-strong}"
    borderBottom: "1.5px solid {colors.rule}"
    barTrack: "{colors.bg-elevated}, 10px height, {radii.bar}"
    barFill: "{colors.primary} (secondary comparison: {colors.secondary})"
    typography: "{typography.stat-num} + {typography.stat-context} (<= 12 words) + {typography.citation}"
    shadow: "none"
    description: "One hero metric per frame. Giant terracotta Playfair numeral, concise Inter context, clean hairline bar."
  archival-frame:
    matteColor: "{colors.bg}"
    mattePadding: "24px 24px 52px 24px"
    innerBorder: "1.5px solid {colors.rule}"
    rounded: "{radii.frame}"
    typography: "{typography.archival-tag} pinned bottom-left & year bottom-right inside matte"
    shadow: "none"
    description: "Documentary photo, article, or B-roll framing on warm paper matte with mono source/year tag."
  caption-16x9:
    backgroundColor: "{colors.scrim}"
    rounded: "{radii.scrim}"
    padding: "10px 20px"
    typography: "{typography.caption-16x9}"
    grouping: "4-6 calm words per group, centered, 96px from bottom edge"
  caption-9x16:
    backgroundColor: "{colors.scrim}"
    rounded: "{radii.scrim}"
    padding: "12px 22px"
    typography: "{typography.caption-9x16}"
    activeWordColor: "{colors.primary}"
    activeWordPillBg: "{colors.primary}"
    activeWordPillText: "{colors.text-on-dark}"
    grouping: "3-5 conversational words per group, bottom >= 672px from frame bottom (y <= 1248)"

motion:
  pace: "split-personality"
  landscape-16x9:
    enterDuration: "0.50s - 0.65s"
    exitDuration: "0.28s - 0.35s"
    easeEnter: "power3.out"
    easeExit: "power2.in"
    readingHold: "1.5s - 2.5s"
    footageCuts: "clean hard cuts; occasional subtle 1.00 -> 1.03 archival drift on stills"
  vertical-9x16:
    enterDuration: "0.25s - 0.35s"
    exitDuration: "0.14s - 0.18s"
    easeEnter: "power3.out"
    easeExit: "power2.in"
    readingHold: "0.9s - 1.4s"
    footageCuts: "tight rhythmic cuts; crisp hairline draw-in"
  hairlineReveal: "scaleX: 0 -> 1 from transformOrigin left center"
  textReveal: "y: +14px -> 0, opacity: 0 -> 1 (subtle, never bouncy)"

audio:
  mood: "intimate-and-warm"
  voiceTargetLUFS: "-14 LUFS integrated (-16 to -12 dB speech peaks)"
  musicBed: "subtle acoustic piano, nylon guitar, or warm chamber strings at -26 to -22 dB (ducked under speech)"
  foley: "organic micro-foley only — soft paper rustle on chapter plates, gentle room tone bed, understated cloth/air brush on reveals"
---

# Terracotta Paper — Brand Design System (`frame.md`)

## Creative Intent
**Terracotta Paper** is a warm minimalist visual language for editorial video essays and human documentaries. Every frame should feel like a thoughtfully printed essay or curated archival monograph brought gently to life on screen. The camera, the human voice, and the idea always lead; graphics provide quiet structure, provenance, and punctuation.

## Sacred Rules (Do's)
1. **Stay warm, never sterile**: Use `#F5F1E8` (Warm Paper) instead of `#FFFFFF`, and `#1C1917` (Deep Espresso) instead of `#000000`.
2. **One idea per frame**: Every graphic plate, stat card, or quote card communicates **one** clear idea in **under 12 words** (excluding citations). If a point needs more words, split it across two beats.
3. **Hairlines over shadows**: Separate hierarchy with `1.5px` warm ink rules (`rgba(28, 25, 23, 0.22)` / `0.72`) and generous negative space. Keep corners crisp at `4px`. **Never use drop shadows.**
4. **Terracotta is earned**: Reserve Burnt Terracotta (`#C2593F`) for the focal point of a frame — a chapter index, hero stat numeral, active caption word, lower-third bar, or key emphasis. Use Muted Sage (`#5E6B52`) only as a secondary comparative accent.
5. **Respect split-personality pacing**:
   - **16:9 YouTube**: Unhurried editorial glides (`0.45–0.65s`, `power3.out`) and generous `1.5–2.5s` reading holds.
   - **9:16 Shorts/Reels**: Snappy editorial reveals (`0.25–0.35s`, `power3.out`) with zero bounce and tight pacing.
6. **Respect hybrid captions & safe areas**:
   - **16:9**: Calm 4–6 word `Inter 500` subtitles over a text-fitted warm espresso scrim (`96px` above bottom).
   - **9:16**: 3–5 word `Inter 600` phrases positioned above `672px` from the bottom edge, with the active spoken word highlighted in Terracotta (`#C2593F` text on light/clean scrim, or terracotta fill + warm paper ink over bright/busy footage).
7. **Intimate, organic sound**: Keep narration warm and close-mic. Pair with restrained acoustic/ambient beds (`-26` to `-22 dB`) and subtle real-world micro-foley (paper turns, room tone).

## Strict Bans (Don'ts)
- **BANNED — Neon / AI Purple-Blue Glows & Synthetic Gradients**: Never use cyan/magenta/purple glows, glassmorphism neon borders, or full-screen dark linear gradients (which also band under H.264).
- **BANNED — Dense Text Slides**: Never build bullet-list walls of text or cram more than one concept (~12 words) onto a graphic frame.
- **BANNED — Drop Shadows & Heavy Boxes**: Zero `box-shadow` or `drop-shadow` filters on cards, captions, or frames.
- **BANNED — Bouncy / Cartoon Eases**: Never use `elastic`, `bounce`, or `back.out` overshoots.
- **BANNED — Pure Black / Pure White**: No `#000000` or `#FFFFFF` fills.
