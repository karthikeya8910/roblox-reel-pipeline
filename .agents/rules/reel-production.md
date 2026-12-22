---
trigger: always_on
description: Enforces high-retention short-form video (Reel/Shorts) structure, custom caption typography, SFX sync, and voiceover handling.
---

# Reel & Short-Form Video Production Rules

Whenever generating scripts, storyboards, or FFmpeg/Python rendering pipelines for a Reel or Short, strictly follow these standards:

## 1. Hook & Pacing (First 2 Seconds)
- **Immediate Hook:** Start on frame 1 with high stakes, a curiosity gap, or a striking visual—never use slow intros or greetings.
- **Cut Frequency:** Enforce visual changes, camera zooms, or scene cuts every **1.5 to 2 seconds** (unless executing a single continuous macro zoom explainer).

## 2. Visual & Tweaked Caption Typography
- **Aspect Ratio:** Always target **9:16 vertical (1080x1920)**.
- **Font Styling:** Use **Montserrat ExtraBold** (`Montserrat-ExtraBold.ttf`). If not present in `assets/fonts/`, automatically download it from Google Fonts GitHub into `assets/fonts/` before rendering.
- **Caption Design:** Render 1–3 word center-screen chunks in **uppercase**, pure white (`#FFFFFF`) with **bright yellow (`#FFD700`)** highlights on key action words. Add a heavy black outline (`stroke=4`) and soft drop shadow so text stays readable over bright backgrounds.
- **Pop Animation:** Apply a subtle scale-pop (105% -> 100%) on every new caption phrase.

## 3. Voiceover & Tweaked Sound Design
- **Voiceover Input:** Always check `assets/` (or the user-provided file/URL) for the primary narration track first. Normalize vocal loudness (`loudnorm`) and trim dead air/silences over 0.25s.
- **Layered Sound Effects (SFX):** Do not use flat background music alone. Sync sharp, distinct SFX to visual events:
  - **Transitions/Text Pops:** Crisp whoosh or subtle mechanical click (`-12dB` to `-15dB`).
  - **Story/Action Beats:** Diegetic foley (clock ticks, impacts, risers, or snips) timed directly to scene cuts.
  - **Background Bed:** Duck background music to `-22dB` under voiceover so narration stays crystal clear.
