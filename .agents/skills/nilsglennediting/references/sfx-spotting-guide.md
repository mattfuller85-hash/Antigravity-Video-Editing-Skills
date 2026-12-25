# Audio, Music & Sound Effects Spotting Guide

> **Provenance note**: On 2026-12-24, YouTube blocked raw audio downloads (`HTTP 403`) and browser video playback (bot verification) on the remote VM. Transcript tags (`[music]`, `[snorts]`, `[clears throat]`) confirmed a voice-forward mix with restrained music and preserved human delivery. The exact SFX palette and dB targets below are **inferred documentary craft specifications** aligned with your locked **Intimate & Warm** audio brand (`frame.md`). When you supply a local reference `.mp4`/`.mp3`, run the calibration snippet at the bottom to replace inferred targets with exact measured values.

---

## 1. Master Loudness & Mix Targets

| Stem | Target Level | Notes |
|---|---|---|
| **Close-Mic Narration (A-Roll Voice)** | **`-14 LUFS`** integrated (`-16` to `-12 dB` speech peaks, `-1 dBTP` ceiling) | Always leads the mix. Light high-pass (~80 Hz), gentle compression (3:1), warm presence—never over-gated or robotic. |
| **Ambient / Acoustic Music Bed** | **`-26` to `-22 dB`** (`~0.12–0.15` volume under voice) | Sparse warm piano, cello/chamber strings, or restrained atmospheric pad. Enter on a clean bar; fade smoothly under outro. |
| **Intentional Silence Drops** | Mute bed for **1.0–2.5s** | Drop music cleanly right before a deadpan comedic line, an awkward historical twist, or a major thesis reveal—instantly recaptures attention. |
| **Micro-SFX Lane** | **`+3` to `+6 dB`** above music bed (still well below voice) | Always subtle, organic, and tactile. **Never** use harsh EDM risers, loud bass drops, or cartoon boings. |

---

## 2. Event-to-SFX Spotting Matrix

Place every SFX transient **1 frame (~33 ms at 30fps) AFTER** the visual cut (`light arrives before sound`). Rotate **2–3 distinct takes** of repeated sounds so edits never sound templated.

| Visual Event | Sound Effect (Organic Only) | Volume vs Voice | Rule |
|---|---|---|---|
| **Talking-Head `1.175x` Punch-In** | **NONE (Silent)** | — | Clean visual cut only. Adding whooshes to jump cuts ruins editorial prestige. |
| **Left-Third Artifact PiP Enter** | Soft paper card pop / muted tactile tap (`0.12s`) | `-16 dB` | Crisp, warm, barely felt—gives weight to the archival cutout. |
| **Left-Third Artifact PiP Exit** | Silent or ultra-soft brush | `-20 dB` | Often silent so the ear stays locked on the narrator. |
| **Full-Screen Painting / Engraving Cut** | Low warm cloth/air swell or quiet book-page turn | `-18 dB` | Signals a shift from studio to historical world. |
| **Quote Plate Text Highlight** | Soft muted pencil tick / gentle page highlight cue | `-18 dB` | Only on the 2–3 major color-coded parallel reveals—not every word. |
| **Annotated Map Circle Draw** | Soft charcoal/pen stroke (`0.55–0.65s`) | `-16 dB` | Matches exact duration of `stroke-dashoffset` animation. |
| **Chapter Title Plate (`01 / 07`)** | Soft paper turn + subtle acoustic chord swell | `-14 dB` | Clean chapter breath before the next 3-minute movement. |
| **Minimal Term Callout (`gibbor: ...`)** | Soft subtle click or silent | `-20 dB` | Keep voice completely dominant. |

---

## 3. HyperFrames Audio Contract
- Put all music and SFX on separate `<audio id="...">` elements at the root `index.html` (never omit `id`, never set `crossorigin`).
- Keep talking-head `<video>` audio with `data-has-audio="true"`; mute any visual B-roll `<video>`.
- Align SFX transients using `npx hyperframes audio <sfx-file> --json` (`onsets.events` with `strength >= 0.5`) and trim silent lead-ins via `data-media-start`.

---

## 4. Local Audio Calibration (When You Have a Local Reference `.mp4`)
Drop any reference `.mp4` into `research/<id>/video.mp4` on your machine and run:
```bash
# 1. Measure exact integrated LUFS & true peak
ffmpeg -i research/<id>/video.mp4 -af loudnorm=I=-14:TP=-1:LRA=11:print_format=json -f null -

# 2. Detect silence drops (music cut-outs / dramatic pauses)
ffmpeg -i research/<id>/video.mp4 -af silencedetect=noise=-38dB:d=0.45 -f null -

# 3. Extract 60s hook audio for direct transient & SFX inspection
ffmpeg -ss 0 -t 60 -i research/<id>/video.mp4 -vn -acodec libmp3lame -b:a 192k research/<id>/hook_audio.mp3
```
