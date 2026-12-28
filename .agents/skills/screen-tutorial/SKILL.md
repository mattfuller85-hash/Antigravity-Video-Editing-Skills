---
name: screen-tutorial
description: Turn a raw screen recording into a tight, step-by-step how-to tutorial video—trimming opening navigation and dead pauses, keeping every key UI action, label, click, and confirmed result clearly visible, adding a short opening title card and end result hold styled to the creator's Terracotta Paper design system, and always preserving the original recording untouched as a source asset. Use when the creator asks to edit a screen recording, create a step-by-step tutorial, product demo, or how-to walkthrough video.
---

# `screen-tutorial` — Step-by-Step How-To Video Editor

Turn any raw screen recording into a clear, self-contained step-by-step tutorial that is easy to follow even without sound—without overwriting or losing the original footage.

> **Source preservation rule (non-negotiable):** Always keep the original raw recording untouched as a read-only source asset. Never overwrite, re-encode in place, or delete the source file. Build trims, zooms, titles, and end-holds non-destructively inside a HyperFrames project (or write exports to a separate output path).

---

## 1. Intake & Scene Plan (Before Building)

1. Read `brand/about_me/` and `brand/design-system.md` / `brand/tokens.css` (Terracotta Paper tokens).
2. Confirm the essentials—ask only for what is missing:
   - **Source recording** (file path, e.g. `recording.mp4`)
   - **Single clear task / outcome** the viewer should learn (1 short phrase)
   - **Active source time window** (`start` to `end`, e.g. `00:18`–`00:46`) — if not provided, inspect the recording first using `ffprobe` + sampled frames (`ffmpeg` contact sheet or `hyperframes measure frames`) to identify where opening navigation ends, where dead pauses occur, and where the final confirmed state lands
   - **Must-stay-visible UI beats** (e.g., menu/filter choice, typed name/input, button click, confirmed reopened result)
   - **Output aspect ratio** (`1920×1080` 16:9 default, or `1080×1920` 9:16 for Shorts/Reels)
3. **Never invent UI controls, labels, or results** that are not actually visible in the recording. If a requested step is missing from the footage, flag it immediately before editing.
4. Present a concise **timestamped scene plan** (source time ranges, cuts/pauses removed, intro title copy, must-keep UI states, and end-hold duration) and wait for approval if anything is ambiguous.

---

## 2. Editorial & Pacing Rules

| Segment | Target Duration | Rules |
|---|---|---|
| **Opening Title Plate** | `2.0s – 3.5s` | Full-bleed Warm Paper (`#F5F1E8`) plate from `brand/tokens.css` with `IBM Plex Mono` eyebrow (e.g., `HOW TO`) in Burnt Terracotta (`#C2593F`), `1.5px` hairline rule, and `Playfair Display` title (≤ 8 words) naming the exact task. |
| **Trimmed Action Sequence** | Exact task window | Cut opening navigation, window switching, setup fumbling, and dead pauses (`> 1.0–1.5s`) that do not explain the task. Keep transitions crisp and natural so continuity is never lost. |
| **UI Visibility & Framing** | Throughout action | Keep every key selection, typed label/name, click, and confirmation state legible. If zooming/cropping gently toward an active control, retain enough surrounding UI context so viewers know where they are, and never place captions or callouts over the cursor or active controls. Pause movement while a label/name must be read. |
| **Final Result Hold** | `2.5s – 4.0s` | Hold cleanly on the confirmed end state (e.g., the reopened/saved result) long enough for viewers to verify the outcome. Optionally add a concise Terracotta Paper accent callout or next-step line (`≤ 10 words`) clear of the main UI. |

---

## 3. Build, QA & Render Workflow (HyperFrames)

Run HyperFrames CLI via the workspace launcher:
```bash
node .agents/skills/hyperframes/scripts/plugin-cli.mjs <command>
```

1. **Preserve the source asset:** Copy or reference the raw recording read-only inside the project's `assets/` folder while leaving the original file untouched.
2. **Compose non-destructively in HyperFrames** (`hyperframes` skill):
   - Use `brand/tokens.css` (`#F5F1E8` ground, `#1C1917` ink, `#C2593F` terracotta accent, `Playfair Display`, `Inter`, `IBM Plex Mono`, `0` drop shadows, crisp `4px` corners).
   - Slice the source recording using exact clip source offsets/trims (`data-start` / clip media trims) rather than modifying the original file.
   - Make the sequence understandable without sound (short, plain-language callouts only when they clarify a step—never cluttering the UI).
3. **Validate & visually inspect before rendering:**
   - Run `lint` and `check --json` until all errors are resolved.
   - Run `snapshot` on the **opening title**, each **key UI action beat**, and the **final result hold**, and inspect the PNGs to confirm labels are readable even in a small player window and no controls are clipped or covered.
4. **Render & verify:**
   - Render with `render --quality delivery -o <output-name>.mp4` (or `--quality draft` while iterating).
   - Verify duration, resolution, and audio with `ffprobe`, and confirm the original source recording's checksum/file is unchanged.

---

## 4. Reference Example Prompt

Use this as the canonical example of the tutorial structure this skill implements:

> "Create a short tutorial from `save-view-recording.mp4`. Use the action from source `00:18` to `00:46`. Remove the opening navigation and pauses that do not explain the task. Keep the filter choice, view name, Save click, and reopened result visible. Add a short title before the action and hold the result at the end. Preserve the original recording as a source asset."
