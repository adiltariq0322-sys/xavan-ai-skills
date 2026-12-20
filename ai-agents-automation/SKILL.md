---
name: ai-agents-automation
description: Build AI agents, n8n automations, RAG chatbots and vibe-coded AI SaaS the structured way — model/token economics, prompt frameworks (CRISP/IDEA/RACE/7-Step), Claude Skills, n8n workflow/agent patterns, RAG pipeline with Pinecone/pgvector. Use when Adil asks to build/design/price an AI agent, chatbot, automation, RAG system, n8n workflow, prompt, skill, or AI SaaS/MVP for InnoVex clients, school system, or EverShine.
---

# AI agents & automation (Vivek Mishra course)

Built 2026-12-15 from Vivek Mishra's playlist "Master AI in One Video"
(https://youtube.com/playlist?list=PLaUavr9qKBLw): Part 1
https://youtu.be/dd_Zil42iP8 (10:31:34) + Part 2
https://youtu.be/0Mv6YsRf0No (5:20:37). Mindset shift the course sells:
"AI is a chatbot" → "AI is a builder" — move from chatting to systems
that work for you.

**Honest source limit:** English subtitles hit YouTube HTTP 429, but
both videos' Hindi auto-captions (hi-orig) downloaded and were read in
full, plus descriptions/chapters. Auto-captions garble model names and
prices — anything marked caption-uncertain must be verified live before
quoting a client. Creator money claims are UNVERIFIED.
Full notes: `~/workspace/knowledge/vivek-mishra-ai-automation-course-notes-2026-12-15.md`.

## Core mental model

- AI is a **system component** next to human + software + data, not a
  magic tool. LLM = probability-driven next-token prediction trained on
  massive data; no meaning, truth, or consciousness — hence
  hallucination is structural, not a bug to prompt away.
- **Tokens** ≠ words (~4 chars/token). Cost, latency, and context
  limits are all token-metered. Context window = short-term memory;
  forgetting outside it is exactly why RAG + external agent memory exist.
- **Embeddings** = text → meaning vectors; semantic search/RAG retrieve
  by similarity, not keywords.
- Don't host GPUs for client work: rent intelligence via API, add the
  client's own docs as a RAG knowledge base, white-label it. One API
  aggregator (OpenRouter) beats juggling provider keys; free tiers exist
  for testing, paid key for production (free Gemini 429s mid-demo in
  the course itself — always have a fallback model).
- Model churn rule: new model ≠ rebuild. Check benchmark + pricing docs
  yourself; cheap model for structuring/classification, strong model
  only where judgement matters. Verify every price live — course prices
  are caption-garbled/dated.
- **Task decomposition is the core skill.** Automate only repetitive,
  rule-based, pattern-heavy, low-judgement work. Ethics, strategy,
  accountability stay human. Human-in-the-loop before any public step
  (send, publish, charge). AI drafts/analyses/executes; human
  approves/decides/owns.
- Workflow mapping before building: Input → Transformation →
  Validation → Output → Feedback. Sketch on paper first.

## Prompt engineering

Frameworks turn vague intent into predictable instructions. Pick by job:

- **CRISP** (multi-variable/decision tasks): Context, Role,
  Instruction, Steps, Purpose. Write Role first.
- **IDEA** (data-supported content): Instruction, Data, Examples,
  Adjustments.
- **RACE** (fast professional output): Role, Action, Context,
  Expectation.
- **7-Step** (controlled, repeatable output): Objective, Role,
  Audience, Format, Process, Constraints, Evaluation.
- **Domain framework**: "You are [role]. Apply [framework]. Context…
  Task… Output format…"

Meta-techniques that matter more than the template:

1. Paste the template into the AI and let it generate/personalise the
   prompt; answer its missing-info questions; verify/edit; then run the
   final prompt and compare outputs across models.
2. Refinement loop: select-text fixes, 5+ hook/variant options, honest
   /10 rating with breakdown, push to 10/10, cross-model critique
   (Critic–Creator: generate → critique → improve).
3. **10/10 scorecard** before trusting a prompt: role, objective,
   context, constraints, format, audience, examples, verification,
   hallucination control, reusability. 0–4 unreliable, 5–7
   inconsistent, 8–9 strong, 10 production.
4. Hallucination control: limit sources explicitly, force assumption
   disclosure, add a verification instruction, allow refusal when data
   is missing. Ask for sources; cross-check with a second model via a
   portable prompt. Never assume neutrality.
5. Multi-step: Research → Structure → Draft → Review → Optimise;
   planner prompt first, executor prompt second. Split big asks
   (research/persona/funnel), human synthesises.
6. Keep a versioned prompt library (v1/v2, index). A proven prompt
   used twice becomes a Skill (below), not another copy-paste.

Image prompts: subject/style/composition/lighting/mood/aspect +
camera/lens/texture/atmosphere terms; ask the AI which terms are
missing. (Adil's Pinterest-first rule still governs picture prompts.)

## Claude Skills

Skill = upgrade from copy-paste prompt/Project. Folder with mandatory
`SKILL.md` (front matter `name` + `description`, body = workflow, best
practices, output format) + optional `references/`, `templates/`,
`scripts/`, `assets/` loaded only when needed (token saving).

- **The description is the trigger.** The model scans all descriptions,
  matches the request against trigger phrases, loads SKILL.md, then
  only needed references. Write the exact phrases/synonyms the user
  will actually say. Slash-invoke to force.
- Build routes: convert a proven chat into a skill (with examples/
  references, mimic style), skill-creator Q&A, manual writing, upload
  `.skill`/`.zip`, GitHub import.
- **Security: read third-party skills before installing** — they can
  leak data. API keys live in `.env` outside the shareable skill,
  never inside it. Dedicated/rotatable keys, allow-once permissions.
- Test loop: run test cases → compare vs spec → update skill → retest.
- Compose skills into pipelines with approval gates between steps
  (course mega-example: YouTube → analyse → caption [approve] → image
  [approve] → post → live URL). Plugins = multiple skills + connectors
  + slash commands.

## n8n automation

Three levels — sell/build the lowest level that solves the pain:

1. **Plain automation**: Trigger → fixed actions. No LLM.
2. **AI-enhanced workflow**: an LLM step ("Message a Model") inside a
   fixed path (e.g. questionnaire → AI report → email).
3. **Agentic**: AI Agent node decides which tools to call.
   Agent = Chat Model + Memory + Tools + system prompt.

**3R test** before automating: Repetitive + Rule-based + Regular
(tasks done 3+/week, if-this-do-that logic, app-to-app data moves).
Custom/personal work (e.g. bespoke pitches) = don't automate.

Build rules:

- Triggers: Form / Webhook / Schedule / Manual / Chat. Normalise fields
  immediately with Edit Fields/Set (`lowercase_underscore` names,
  drag-drop mapping) — field-name mismatch (`phone` vs `phone_number`)
  was the course's own live bug.
- Branch with IF (validation-first ordering, AND/OR) and Switch (named
  routes). Merge and Loop Over Items + Wait + Limit for rate-limit-safe
  batching. Code node JS can be AI-generated; give the AI exact JSON.
- **Error handling is not optional**: On Error → Continue using error
  output, with fallback store + admin alert, so a lead is never lost.
  Default "Stop Workflow" silently drops business.
- Test vs production webhook URL; **Publish or nothing runs**; pin test
  data while building, unpin before go-live; debug via Executions →
  Copy to Editor.
- Agent tools: tool name + description + system-prompt lines decide
  whether the agent calls the tool — write them like instructions to a
  new employee. Let the model define tool parameters. System message
  is mandatory in real builds (course skipped it in demo only).
- Memory: Simple Memory window (e.g. 5). Without it the agent forgets
  your name; with it, history resend inflates tokens every turn
  (course demo: 22 → 42 → 218 tokens) — size the window to the job.
- Self-host n8n (VPS/Hostinger queue mode) for data ownership +
  unlimited executions when client volume grows; cloud for speed of
  start. Prices in course are dated — verify live.

Course projects = reusable client offers:

1. **Lead capture + qualify**: website form → webhook → normalise →
   code qualifies Genuine/Fake (email pattern + phone digits) → Sheets
   append with status → dynamic Gmail confirmation. (Clinic/restaurant
   lead system — pair with project 2 as one offer.)
2. **Daily lead report**: Schedule 10pm → Sheets rows filtered
   date=today (set timezone) → count → Slack/email summary.
3. **Questionnaire → AI report lead magnet**: form → LLM with dynamic
   prompt demanding HTML-only report → emailed report. Add storage +
   safety disclaimer the course omitted.
4. **Agentic ops chatbot**: Chat Trigger → Agent + Memory + Sheets tool
   + Gmail tool; answers counts, emails formatted reports. **Two-bot
   rule: internal lead/business data must never sit on a public
   homepage widget.** Public bot = RAG over public docs; private ops
   assistant = authenticated/internal only.

## RAG chatbot

Why RAG: hallucination, no access to company data, outdated knowledge,
token waste of stuffing whole docs into the prompt (course demo: 8,444
tokens whole-doc vs ~2,559 RAG vs ~132 narrow question —
demo-specific, UNVERIFIED as a general figure).

Pipeline:

1. **Ingest**: source docs (Drive folder → search → download by ID) →
   loader with metadata (`file_name`) → chunk → embed → vector store.
2. **Chunking**: meaningful chunks, don't cut mid-sentence; ~200–500
   words (course final suggestion 500–800 units — captions
   inconsistent), overlap ~100–150. Recursive Character Text Splitter
   for custom size/overlap.
3. **Embeddings**: e.g. OpenAI `text-embedding-3-small`. **Index
   dimension must match the embedding model** (1536 for that model) —
   top beginner mistake.
4. **Vector store**: Pinecone (managed, beginner/production) vs
   Supabase pgvector (open-source, cost/control — fits Adil's existing
   Supabase/Vercel stack).
5. **Retrieve**: Chat Trigger → AI Agent + "Answer Questions with
   Vector Store" tool (same embeddings for query as ingestion);
   top results only go to the LLM, ranked by relevance.
6. **System prompt**: strict no-assumptions — answer only from retrieved
   context, say so when the answer isn't there. Generate it, then
   tighten by hand.
7. **Front it anywhere**: web widget, Telegram/Slack/WhatsApp, webhook.
8. **Freshness**: price/menu/policy change = re-ingest; stale vectors
   confidently quote old prices. Plan update/delete of vectors from
   day one (course doesn't teach it).

Not taught in course — add for client work: webhook security/auth,
RAG evaluation + reranking/hybrid search, top-k tuning, PII/consent,
persistent cross-session memory, citations in answers (NotebookLM
style = chunks shown as sources).

## Vibe coding an AI SaaS

- **Validate before build**: browse revenue-proven products (course used
  TrustMRR + research requiring MRR proof), rank by saturation/ease,
  then **niche down** a broad proven product for one vertical — don't
  build a random wrapper. MVP = must-haves only; know churn/ARPU/LTV/
  CAC basics before pricing.
- **Docs before code**: PRD.md + architecture.md + security/
  responsiveness/payments guardrail docs; design references
  (Dribbble/Pinterest) before UI prompts.
- Stack from course: Cursor (Plan mode first; parallel agents with
  fenced scopes) + Next.js/React/TypeScript/Tailwind + Supabase (Auth,
  DB, Storage; **Supabase MCP** so the coding agent creates tables via
  SQL) + OpenAI/OpenRouter API + payments (Razorpay in course; Adil:
  Payoneer/Stripe route per client country) + GitHub private repo →
  Vercel/Hostinger deploy. Watch platform limits (Vercel Hobby cron
  blocked the course deploy).
- Mechanics: env-var hygiene (never frontend/GitHub), screenshot/URL/
  element-selection prompting, voice dictation for long prompts,
  plan-mode debugging, iterate by using the product yourself.
- Monetisation: subscription + credits cap + upgrade popup; users via
  content + ads; AdSense discouraged.
- Expect and budget for: AI-slop UI, auth/email rate limits, extraction
  misses, payment plan-ID failures, deployment failures, heavy-model
  usage burn. Cheap model for structuring, paid model only where it
  shows.

## Apply to Adil's projects

- **InnoVex agents**: pain-point rule first, then pick the lowest level
  (automation → AI-enhanced → agentic) that fixes it. Restaurant
  booking pain = RAG/chat agent over menu/hours + booking tool +
  human handoff; lead pain = Project 1+2 lead capture/qualify/daily
  report as one offer; missed-call pain = voice/chat receptionist with
  memory window sized small and fallback model for 429s. Price from
  token economics: estimate tokens/conversation × volume, verify model
  prices live, never quote course prices.
- **EverShine Self-RAG chatbot**: audit chunking/overlap, metadata, and
  the strict no-assumptions prompt; re-ingest on every price/pack
  change (stale-vector risk is real with Rs price updates); add
  citations; keep public bot public-data-only.
- **School system**: fee reminders/diary broadcast = plain automation
  level (trigger + template + human send) until WhatsApp Business API
  justifies agentic; parent Q&A bot = RAG over school notices/rules
  with strict scoping (privacy fixes already live must not regress);
  arrival notification already shipped = trigger→action done right.
- **Content**: proven prompt used twice → make it a skill with trigger
  phrases Adil actually says; compose repurpose pipelines with approval
  gates (his voice/sample approval rules stay).
- **New SaaS ideas**: validate + niche-down first (school/academy
  vertical is his proven wedge — course SaaS was literally for coaching
  academies), PRD/architecture docs before code, MVP must-haves only.

## Hard rules carried over

- Never invent prices, model names, or capabilities from captions —
  verify live before client quotes. Money claims UNVERIFIED.
- API keys in `.env`/vault only, never in skill folders, frontend, or
  GitHub. Read third-party skills before installing.
- Human approval before public sends/posts/charges; error output +
  fallback on every lead-touching workflow.
- Public bot ≠ private data. Scope every agent's tools to the minimum.
