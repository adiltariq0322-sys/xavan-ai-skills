---
name: carousel-maker
description: >
  Build viral Instagram carousels with ChatGPT or Claude from competitor references:
  study what works in the niche, collect reference images, write a structured
  six-slide + CTA brief, generate 4:5 (1080x1350) slides, fix ratio/theme/colour
  problems, and save the result as a reusable skill you call with /carousel-maker.
  Method: Vivek Mishra, "How I Make Viral Instagram Carousels With ChatGPT &
  Claude" (youtu.be/glTI1d_mvlw). Tuned for Adil Tariq / InnoVex: EverShine
  cleaning products (real product photos only, navy/gold) and InnoVex AI services.
  Use when the user wants an Instagram carousel, a repeatable carousel system,
  or to turn a topic into a 7-slide post.
allowed-tools: Bash, Read, Write, Edit, AskUserQuestion, Skill
---

# carousel-maker

Turns one topic into a **7-slide Instagram carousel** (6 content slides + 1 CTA
slide) at **4:5, 1080x1350px**, using AI image generation guided by a system —
not by random prompts. The method is Vivek Mishra's: study what already works,
collect references, write one structured brief, generate, fix, then save the
choices as a reusable skill you call with /carousel-maker.

**The one rule that makes or breaks it:** the AI follows a system you control.
A carousel made from a single vague prompt looks random. A carousel made from
references + a written brief + a fixed theme looks designed. Never skip Steps 2–4
and go straight to generating.

**The EverShine hard rule:** on any slide showing an EverShine product, use the
**real product photo** — composite it onto the slide background. **Never
AI-redraw, re-render, or "improve" a product bottle.** An AI-drawn bottle is a
fake product photo and must be rejected at QA (Step 8), however good it looks.

---

## The method at a glance (Vivek Mishra)

1. **Study** competitor carousels in the niche; spot the patterns.
2. **Collect** reference images from Instagram (style, layout, colour).
3. **Break down** each reference: subjects, objects, text.
4. **Write** a structured six-slide brief, including the CTA slide.
5. **Generate** the slides — cover first (character/illustrative cover), then
   the rest in one go from the same master prompt.
6. **Fix** what comes back: wrong ratio, off-theme output, colour issues.
   Generate three variations per slide type; mix inspirations; add your own photo.
7. **Save** the final choices as a reusable skill, callable with /carousel-maker.

Tools: **ChatGPT** and/or **Claude** (the video uses Claude Opus 5.5; any
current Claude/ChatGPT image generation works). Reference images can come from
any Instagram account you can view.

---

## Step 0 — Setup

1. **Work folder** for the carousel: `$WORK/carousel-<topic>-<date>/` with
   subfolders `references/` (saved reference images), `slides/` (generated
   slides), `final/` (the 7 approved slides).
2. **Brand kit** — pick one before generating (themes in
   `references/themes.md`):
   - **EverShine:** navy `#04254f` / `#052c63`, champagne gold `#c6a15b`
     (light `#e3c98f`, dark `#a9853c`), cream background `#faf8f3`. Verified
     from the live site's `app/globals.css`.
   - **InnoVex:** dark navy background, white text, gold accent — sample the
     exact hexes from adil-tariq-ai.vercel.app before first use; do not guess.
   Record the palette as the **style preamble** — the same 3–4 lines reused
   verbatim in every slide prompt (this is what makes the set cohesive).
3. **Image tool:** ChatGPT or Claude image generation (paste the master prompt
   + attach reference images), or any image tool the user prefers. The skill
   does not depend on one tool — the brief and prompts are the portable part.

---

## Step 1 — Interview the user

Ask only what you can't sensibly default. Cover:

1. **Topic** (ask openly, not multiple-choice) — one sentence: what is this
   carousel about? A product, a service, a tip, a story?
2. **Use case** — EverShine product or InnoVex service? This picks the brand
   kit (Step 0.2) and the CTA (WhatsApp order vs. book-a-call / visit site).
3. **Goal** — sell / inform / grow followers? The goal picks the hook (Step 4).
4. **Audience** — who is reading: Lahore homeowners (EverShine) or SMB owners
   (InnoVex)?
5. **Language** — copy in English by default; Roman Urdu hook/CTA where it
   sounds natural. Never mix both on one slide.
6. **CTA** — what should the reader do: WhatsApp 0301 6721825 (EverShine),
   visit evershines.shop, visit adil-tariq-ai.vercel.app, or DM? One CTA only.

If the user hands you a topic and a brand, skip the rest and default: English
copy, goal = sell, CTA = the brand's standard one.

---

## Step 2 — Study competitors and collect references

1. Find **3–5 carousels** in the same niche that performed well (high saves /
   shares, not just likes). Instagram search, Explore, or competitor accounts.
2. Save each reference image to `$WORK/references/` as `ref-01.png`,
   `ref-02.png`, … (screenshot or download — whatever the tool allows).
3. For each one, note in one line: **what pattern makes it work** — e.g.
   "big number on cover", "one tip per slide", "dark background, yellow
   highlight", "product photo bottom-right on every slide".
4. Stop at 5. More references dilute the style instead of sharpening it.

**Reference-collection checklist:**

- [ ] 3–5 references saved in `$WORK/references/`
- [ ] At least one reference from the same niche (cleaning / AI services)
- [ ] At least one reference whose *layout* you want (not just its topic)
- [ ] One line per reference: the pattern it proves
- [ ] No reference is a direct copy target — style and structure only, never
      another brand's words, name, or product

---

## Step 3 — Break down the references

For each reference, write down — in the brief file, not in your head:

| Element | What to record |
|---|---|
| Subject | Who/what is on the slide (person, character, product, none) |
| Objects | Props, icons, background shapes |
| Text | Headline style (short punch vs. sentence), words per slide, font weight |
| Layout | Where the headline sits, where the image sits, margins |
| Colour | Background, text, accent — name them, don't guess hexes |
| Rhythm | How slides connect (numbered tips, story beats, before/after) |

The breakdown is what turns "I like this" into a prompt the AI can follow.
If a reference can't be broken down in this table, it isn't a reference — it's
just a pretty picture. Drop it.

---

## Step 4 — Write the six-slide brief

Fill in `references/brief-template.md` and save it as
`$WORK/brief-<topic>.md`. The structure is fixed: **6 content slides + 1 CTA
slide = 7 slides**. The last slide is always the CTA; the first slide is
always the hook/cover.

**Copy rules (not optional):**

- One idea per slide. Headline ≤ 8 words, body ≤ 15 words.
- Every factual claim must be **true and public**: real prices, real sizes,
  real contact details. Never invent a price, a review count, a statistic, or
  an efficacy claim ("kills 99.9% germs", "500+ happy customers").
- EverShine facts you may use (verified, public): Toilet Cleaner 500ml
  Rs 299 (regular Rs 370, save Rs 71); Lahore delivery Rs 150; Cash on
  Delivery in Lahore; WhatsApp 0301 6721825; evershines.shop;
  Instagram @evershinesofficail. Other products: use only the price/size
  from the official list — if unsure, ask the user, don't guess.
- InnoVex facts you may use: services are business websites, AI agents
  (voice receptionist, chat agents), business automation, SEO; site
  adil-tariq-ai.vercel.app. No prices unless the user states them.
- Roman Urdu only as an *alternative* hook/CTA line, never mixed with English
  on the same slide.

---

## Step 5 — Generate the slides

Prompts live in `references/prompt-templates.md`. The shape:

1. **One master prompt** for the whole carousel: format lock (4:5, 1080x1350,
   7 slides) + style preamble (Step 0.2) + the brief (Step 4) + reference
   images attached. Generate the cover first, approve it, then generate the
   rest in one go from the same master prompt — only the *style portion*
   changes between variations, never the facts.
2. **Cover:** the hook slide. Either an **illustrative character/mascot**
   (drawn, not a real celebrity and not a real person's photo) or the **real
   product photo** (EverShine). Never a fake celebrity, never an AI bottle.
3. **Content slides:** same style preamble, same palette, same font weight.
   Text is rendered as part of the image — keep it short (Step 4 rules) so
   nothing overflows.
4. **CTA slide:** the action, large. WhatsApp number / site / handle — one
   CTA, no competing links.
5. **EverShine product slides:** generate the *background + layout* with AI,
   then composite the **real bottle photo** onto it (PIL, Canva, or any editor).
   If a generation returns a redrawn bottle, discard it — do not try to fix it
   with another prompt.

If the tool can't render text cleanly, generate the *visuals* with AI and add
the text in an editor (Canva / Figma / PIL). Text accuracy beats
all-in-one generation.

---

## Step 6 — Fix what comes back

Run `references/fix-it-checklist.md` on every slide. The common failures, in
the order Vivek hits them:

1. **Wrong ratio** — the slide is not 1080x1350 (4:5). Regenerate with the
   ratio in the prompt; never stretch a square/16:9 image to 4:5.
2. **Off-theme output** — colours or style drift from the preamble. Re-attach
   the approved cover as the style reference and re-roll.
3. **Colour issues** — accent colour wrong or background muddy. Name the exact
   hex in the prompt (Step 0.2) and re-roll.
4. **Text overflow / garbled text** — shorten the copy (Step 4 limits) or add
   text in an editor instead of in the generation.
5. **Wrong product** — AI-redrawn bottle (EverShine). Discard; composite the
   real photo.

Then improve, don't just fix: generate **three variations per slide type**
(cover, content, CTA), pick the best of each, **mix inspirations** (layout
from one reference, colour from another), and **add your own photo** where it
belongs (real product, real workspace, real face — never a stock stand-in for
your own product).

---

## Step 7 — Save it as a reusable skill (slash-command call)

Once a carousel is approved, its choices become the skill — so the next
carousel takes minutes, not an hour.

**What's stored inside the skill:**

- The brand kits (EverShine palette, InnoVex palette) and style preambles.
- The brief template (`references/brief-template.md`).
- The three prompt templates (`references/prompt-templates.md`).
- The theme set (`references/themes.md`) and the fix-it checklist.
- The worked example (below) as the reference implementation.
- Per-niche reference images the user saves under `references/library/`.

**How Adil calls it:**

- **Claude Code / agentic tools:** the skill fires as a slash command —
  type `/carousel-maker` + the topic (e.g. `/carousel-maker EverShine
  Floor Wash`). It can also fire on its own when a request matches the
  skill's description. There is no `#tag` — `#` does not route anything
  in Claude or ChatGPT, so typing `#carousel-maker` does nothing.
- **Claude.ai:** create a Project named **Carousel Maker** and paste this
  `SKILL.md` as the project instructions. The instructions are always on
  inside that project — in a new chat, just describe the carousel you want
  (e.g. "EverShine Floor Wash carousel"). No tag, no slash command needed.
- **ChatGPT:** same pattern — a GPT or a Project with these instructions
  pasted in; in a new chat, just describe the carousel. `#` does nothing
  in ChatGPT either.
- **Muse (this machine):** this skill file lives at
  `~/workspace/custom-skills/carousel-maker/` — ask for a carousel and the
  workflow in this file runs.

**Context limits (Vivek's rule):** start a **new chat per carousel**. The skill
file holds the system; the chat holds one carousel's references + brief. A long
chat carrying three carousels' worth of images degrades output — when the
replies start drifting, open a fresh chat and describe the carousel again.

**Updating the skill:** when a new theme or fix proves itself on a real post,
add it to `references/themes.md` or `references/fix-it-checklist.md` with one
line saying which post proved it. The skill grows from shipped work, not from
theory.

---

## Step 8 — QA, caption, export

1. **QA each final slide:** 1080x1350 exactly; text readable at phone size;
   no overflow, no garbled words; palette matches the brand kit; EverShine
   product slides show the real bottle photo; no invented claim anywhere.
2. **Caption:** one short paragraph + the CTA + 5–10 hashtags. English, or
   Roman Urdu if the audience reads it better. Hashtags from the niche
   (e.g. `#Lahore #Cleaning #HomeCare` for EverShine), never generic spam tags.
3. **Export:** save the 7 approved slides as `final/slide-01.png` …
   `final/slide-07.png` (PNG, 1080x1350). Keep the brief next to them
   (`final/brief-<topic>.md`) so the post can be rebuilt or varied later.
4. **Post from the phone** (Instagram app) — posting itself is the user's
   step; the skill delivers post-ready files + caption.

---

## Themes

Full options in `references/themes.md`: **Dark** (Vivek's dark theme),
**Purple** (Vivek's final purple theme), **EverShine brand-matched**
(navy/gold), **InnoVex brand-matched** (dark navy/gold accent). Pick one per
carousel and keep it for all 7 slides — never mix themes inside one carousel.

---

## Worked example — EverShine Toilet Cleaner carousel

*Brief only — every fact below is true and public. No reviews, no invented
claims, no invented prices. Slides 1–6 are content, slide 7 is the CTA.
Format: 4:5, 1080x1350. Theme: EverShine brand-matched (navy `#04254f`,
gold `#c6a15b`, cream `#faf8f3`). Copy: English, with one Roman Urdu
alternative hook.*

| Slide | Headline | Body (≤15 words) | Visual |
|---|---|---|---|
| 1 — Cover | Toilet Cleaner | 500ml · Rs 299 (Regular Rs 370) | Real Toilet Cleaner bottle photo, centred, on navy background, gold headline. Roman Urdu alt hook: "Saaf bathroom, har din." |
| 2 — Problem | Stains and smell build up fast. | A toilet needs cleaning every day, not once a week. | Clean, bright bathroom illustration; no fake dirty-toilet photo. |
| 3 — What it is | EverShine Toilet Cleaner | 500ml bottle for everyday bathroom cleaning. | Real bottle photo, small, next to the text. |
| 4 — How to use | Pour. Wait. Scrub. Flush. | Pour around the bowl, leave it a few minutes, scrub and flush. | Four small numbered icons, no photo needed. |
| 5 — Price | Rs 299 | Regular Rs 370 — you save Rs 71. | Large "Rs 299" in gold on navy; "Regular Rs 370" struck through. |
| 6 — Delivery | Cash on Delivery in Lahore | Delivery Rs 150. Pay when it arrives. | Simple delivery illustration (box / bike), navy + gold. |
| 7 — CTA | Order on WhatsApp | 0301 6721825 · evershines.shop · @evershinesofficail | Navy background, gold WhatsApp number large, bottle small at the side. |

**Caption (English):**
EverShine Toilet Cleaner — 500ml for Rs 299 (regular Rs 370). Cash on
Delivery in Lahore, delivery Rs 150. Order on WhatsApp: 0301 6721825.
#EverShine #Lahore #Cleaning #HomeCare #ToiletCleaner

**Why it works:** one idea per slide, the price appears once (slide 5) and the
CTA once (slide 7), the bottle is the real photo, and nothing on any slide is
a claim that can't be checked on evershines.shop.

---

## Gotchas (hard-won)

- **Random-looking slides** → you skipped Steps 2–4 and prompted cold. Go
  back: references first, brief second, generate third.
- **Style drift across slides** → the style preamble wasn't identical in every
  prompt. Copy it verbatim; never retype it from memory.
- **AI-redrawn bottle shipped as real** → the QA step was skipped. The
  product photo is the one thing that must be real. If in doubt, compare the
  slide against the real product photo side by side.
- **Text garbled or overflowing** → too many words, or text generated inside
  the image. Shorten to the Step 4 limits, or add text in an editor.
- **Theme mixing inside one carousel** → pick one theme at Step 0 and keep it
  for all 7 slides. A dark cover + purple middle + navy CTA reads as three
  different posts.
- **Chat degrading after several carousels** → context limit. New chat per
  carousel (Step 7); the skill file carries the system, not the chat.
- **Copying a competitor's words** → references are for style and structure
  only. Write your own headlines; never lift another brand's copy, name, or
  product.

---

*Method: Vivek Mishra, "How I Make Viral Instagram Carousels With ChatGPT &
Claude" (youtu.be/glTI1d_mvlw, 26 min). Skill built 2 December 2026 for Adil
Tariq / InnoVex. EverShine palette verified from the live site's
`app/globals.css`; prices and contacts from the public official list.*
