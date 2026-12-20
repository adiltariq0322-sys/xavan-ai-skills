---
name: badar-style-editing
description: Edit Adil's talking-head Shorts/Reels/TikToks in Badar Munir pattern — big animated headline/graphics upper half, face lower half, word-by-word Roman Urdu captions with gold active word, fast cuts, comment-keyword CTA. Use when Adil sends a raw recording to edit, asks Badar jaisi editing, or Build in Public video edit.
---

# Badar-style editing (Adil / AI WITH ADIL)

Pattern studied 2026-12-09 from Badar Munir @makefirstmillion-j1 Shorts:
face lower half, big animated text/graphics upper half on light grid canvas,
word-by-word captions, numbered steps, hook first 2s, comment-keyword CTA.
Copy technique only — never his logo, wording, footage, music. Adil brand:
navy #04254f, gold #c6a15b, cream #faf8f3, "AI WITH ADIL".

## Workflow
1. Get raw video from Adil (phone recording). Confirm script (he records from
   kit in ~/workspace/content-creation/). No script = transcribe first
   (whisper; Roman Urdu check by eye — never trust auto captions blind).
2. Tighten: remove silences >0.35s and filler repeats with ffmpeg
   silencedetect + trim/concat. Keep breaths short, pace dense.
3. Write plan.json: headlines = 3-5 upper-panel cards timed to beats
   (hook card 0-3s, numbered step cards, CTA card last 3s);
   lines = script lines with start/end (word timings estimated) or
   words = real word timestamps if transcribed.
4. Render: `python3 scripts/edit_badar.py raw.mp4 plan.json out.mp4`
   Output 1080x1920: cream grid top panel (820px) + face below +
   ASS headlines + karaoke captions (active word gold).
5. Verify: extract frames at 1s / mid / end, view them — face not cut,
   headline readable at thumbnail size, captions not covering mouth,
   safe zones (nothing critical bottom 320px / right 120px for platform UI).
   Fix and re-render before delivering.
6. Deliver MP4 + caption + pinned comment. Email if Adil asks.

## Taste rules
- Hook text on frame 1, full sentence, numbers where true.
- One idea per card; max 6 words headline, max 4 words caption group.
- No fake stats/users, no AI glow slop, no default music bed.
- Punch-in zoom 1.0->1.12 on emphasis lines when re-rendering segments.
- End card: comment keyword (DEMO etc.) + Day X follow line.

## Upgrade path (researched 2026-12-09, not installed)
- davidtvrdon/video-motion-graphics-ai-editor (MIT, Remotion + WhisperX,
  has match-video-style skill = "copy editing style" properly): best full
  engine, but ~6GB WhisperX/PyTorch + Pexels key + new repo (22 stars).
  Install only if Adil wants b-roll/motion scenes beyond this pipeline.
- AgriciDaniel/claude-shorts, haidrrrry/claude-remotion-skill: caption/
  motion skills, similar weight. remotion-dev/skills: official Remotion.
- The Instagram "copy anyone's editing style 1 click" Claude skill claim
  (talhareviews.ai) is UNVERIFIED lead-gen; no public repo found for it.
