---
name: background-removal-video-edit
description: Remove/replace background in Adil's talking-head videos with clean hair edges and no halo, using rembg u2net_human_seg + edge despill cleanup installed on this machine. Use when Adil asks background change/remove, hair theek, halo na ho, professional background, or re-edit of Build in Public videos.
---

# Background removal video edit (Adil / AI WITH ADIL)

Installed 2026-12-19 after Claude.ai edit left a white halo around hair.
Tool: **rembg** (open source, MIT) with **u2net_human_seg** model, in a
dedicated venv — system Python untouched, no account, no upload, runs fully
local. Models cached in `~/.rembg/models/` (u2net_human_seg, isnet-general-use,
u2netp). birefnet-general-lite OOM-killed on this VM — do not use.

- Venv: `~/workspace/tools/matting/venv` (`pip install "rembg[cpu]"`)
- Halo cleanup: `~/workspace/tools/matting/clean.py` — `clean_rgba()`
- Batch matte: `~/workspace/tools/matting/matte_frames.py <frames> <out> <worker> <nworkers>`

## Why halo happens and the fix (proven on Day 1 video)
u2net alone keeps wall-coloured pixels between flyaway hairs and a bright
fringe on hair edges — on a dark navy background it reads as a white halo.
`clean_rgba()` fixes it: alpha tighten (kill faint fringe), 2px edge-band
darken, despill bright low-saturation pixels in a 7px band, plus enclosed
wall patches in the top 15% of the person bbox (hair zone only — wider
darkens forehead/face, tested). Result: hair complete incl. curls, no halo,
face natural, no beauty filter. u2netp is faster but hair edge rough;
isnet similar quality to u2net_human_seg but ~2.5x slower.

## Workflow
1. Extract person-region frames: `ffmpeg -i in.mp4 -vf crop=W:H:X:Y frames/f%04d.png`
   (crop out old graphics/captions/strip; keep head margin).
2. Test matte on 3-4 sample frames first, composite on navy, zoom hair —
   check halo/hair/face before full render. Never skip.
3. Matte every 2nd frame (15fps) single worker — VM has ~1.5 CPU, parallel
   workers thrash and go slower. ~1.4s/frame, 49s video ≈ 17 min.
   Odd frames: alpha = average of neighbour mattes, RGB from current frame,
   run `clean_rgba()` — smoother, no flicker.
4. Composite 1080x1920: cream graphics panel top, gold divider, person on
   navy gradient + soft glow bottom, word-by-word captions pill above head
   (never over mouth), AI WITH ADIL gold strip bottom, DAY badge, progress bar.
5. Voice: highpass 70Hz + afftdn + loudnorm I=-14.5. Use the audio track
   synced to the face; a separate raw voice file may be longer/unsynced —
   check duration before muxing.
6. Frame-check image: samples at several timestamps + hair zoom. Verify
   hair edges, no halo, captions, face not cut, sticker/wall gone.
7. Original file untouched; save new version with new filename.
