---
name: capcut-editing
description: Edit short-form vertical videos (Reels/TikTok/Shorts) with CapCut techniques — animated captions, keyframe camera movement, overlay/mask layout, speed ramps, beat sync — and decide when CapCut Web beats a local ffmpeg edit. Use when Adil asks for a CapCut edit, a specific CapCut effect/animation, or a talking-head edit needing pop captions, smooth zoom/pan, background removal, or beat-synced cuts.
---

# CapCut editing

Built 2026-12-14 from Tech Wordle's "Learn CapCut in 1 Day: Complete
Editing Course 2026" (https://youtu.be/yyJVc_tYDeA, ~3h54m, CapCut mobile,
basic to advance) plus a real CapCut Web edit of Adil's Day 1 video
(55s, 720x1280, delivered 2026-12-13).

**Honest source limit:** the course video's subtitles could not be
downloaded (YouTube HTTP 429) and it has no chapters, so this skill is
built on CapCut's standard basic-to-advance curriculum matching the
course description, verified against the actual CapCut Web edit — not on
quoted lines from the video. Update from subtitles when they load.
Full notes: `~/workspace/knowledge/capcut-course-full-notes-2026-12-13.md`.

## First decision: CapCut or local ffmpeg?

Default (Adil's standing rule): edit on Muse's own machine with ffmpeg.
Use CapCut (Adil's browser, his signed-in account) only when the edit
needs one of these, where CapCut is genuinely better:

1. Animated caption templates — word pop/bounce highlight animation.
2. Keyframe easing — smooth zoom/pan/close-up punch-in with graph editor.
3. Auto background removal / chroma key.
4. Mask feather overlay — soft-edged graphics cards, circle face cam.
5. Beat sync — auto beat markers, cuts on the music beat.
6. Speed curve ramp — smooth slow-to-fast (monster/product videos).
7. Face retouch — light beauty/lighting, natural limit only.

ffmpeg already handles: cut/trim, pause removal, concat, crossfades,
burned word-by-word captions, headlines, stamps, logo strip, zoom/pan,
face enhance (lighting/contrast/denoise/sharpen), voice/music mix,
export size control. Do not open CapCut for these alone — browser
timeline control is slow and sign-in can interrupt.

Neither tool does: AI background replacement, or true lip-sync of
different words onto existing face footage. Say so plainly, offer the
closest honest alternative (graphics/zoom covering mismatches).

## Known CapCut Web limits (verified on the Day 1 edit)

- Word-by-word red-highlight captions are a **Pro** feature; free export
  falls back to short caption lines. Check before promising karaoke
  captions — if Pro is unavailable, burn karaoke captions locally.
- **Urdu auto-captions are not available** in CapCut Web; English works
  better. For Roman Urdu voice, captions must be typed/timed manually
  or burned locally.
- Sign-in may be requested mid-task; the user signs in himself via the
  secure card. Never ask for the password in chat.
- Camera movement in a rushed web edit ends up as zoom hook + close-up
  framing, not per-section keyframes. Budget time if every section
  needs its own keyframed move.

## CapCut workflow

1. **Setup:** new project, import media, aspect ratio 9:16 for
   Reels/TikTok/Shorts (1080x1920 preferred, 720x1280 acceptable).
   Tracks: main video, overlays, text, audio, effects.
2. **Tighten first:** split and delete silences/filler before any
   styling. Hook must land in the first 2 seconds.
3. **Layout (Badar pattern for Adil):** graphics/headline upper half,
   face lower half via overlay + mask; one idea per headline card,
   max ~6 words; logo strip "AI WITH ADIL"; dark/golden/red/white
   palette for personal-brand designs (no blue background).
4. **Captions:** auto-caption (English) or manual lines (Roman Urdu);
   animated template if available, active word highlighted; max 4
   words per caption group; never cover the mouth; keep clear of
   bottom 320px / right 120px platform UI zones.
5. **Camera movement:** keyframe zoom-in on hook, punch-in close-up on
   emphasis/problem lines, zoom-out on section change; ease in/out
   (graph editor), no jerky linear moves. Graphics slide/pop with
   keyframes + whoosh/pop sound effects.
6. **Transitions:** clean cut + zoom or short slide between sections.
   Avoid fancy glitch/blur transitions in talking-head edits; speed
   ramp only for product/monster action.
7. **Audio:** voice take on its own track, music ducked under voice,
   fade in/out, beat markers if music drives cuts, noise reduction /
   voice enhancement on phone recordings.
8. **Color:** brightness/contrast/saturation/sharpness for face
   lighting; keep product colors true (a bottle's real color must not
   shift); retouch stays natural, never plastic.
9. **Export:** MP4, 1080x1920 (or 720x1280), 30fps, recommended/high
   bitrate. Make a lighter pitch version when the file will be emailed
   or sent on WhatsApp.
10. **Verify before delivering:** extract frames at hook / middle / end
    and view them — headline readable at thumbnail size, captions not
    covering mouth or UI zones, face not cut, logo strip present.
    Fix and re-export before claiming done. Deliver MP4 + caption;
    email only when Adil asks in that instance.

## Adil-specific defaults

- Voice: use only the take he marks final; never reuse a rejected take.
- Separate voice over different face footage: lip-sync is approximate —
  choose speaking segments, cover mismatches with graphics/zoom, and
  tell him plainly it is not frame-perfect.
- Hair/appearance cannot actually be changed in video; crop and
  lighting only. Say so instead of promising a fix.
- Sample/demo videos are never claimed as real client work.
- Reference creators: copy technique/layout only — never their logo,
  wording, footage, or music.
