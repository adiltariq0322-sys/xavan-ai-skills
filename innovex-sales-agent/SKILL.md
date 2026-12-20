# InnoVex Sales Agent (Muse as the brain)

## Run the pipeline with Muse as the brain

- Run every stage yourself from the fork at `~/workspace/innovex-sales-agent/`.

- Call the fork only through its wrapper script `~/workspace/innovex-sales-agent/innovex-agent`.

- Never run `innovex-agent run` because it needs a Claude Pro or ChatGPT Plus login and Adil has neither.

- Keep the fork internal to Adil's own outreach and never offer the agent itself as a client service, because the code is licensed AGPL-3.0.

- Read `~/workspace/innovex-sales-agent/FORK-NOTES.md` before changing the fork, because it records what was changed and what is still blocked.

- Read `~/workspace/innovex-sales-agent/sellbird.local.yaml` for the persona, product, offer, ICP and limits before you start a batch.

## Find companies

- Confirm signals once per fresh data directory with `./innovex-agent signals --confirm free` run from the fork directory.

- Do not rely on `./innovex-agent discover` for Adil's niches because OpenStreetMap has no category for any of his eight industries and a verified run on 2026-11-29 returned zero companies across all 24 queries.

- Find companies yourself with `browser.search` and the Places connector, using the ICP niches and geography in `sellbird.local.yaml`.

- Check each company is real and currently operating before you record it, and skip large enterprises, franchise head offices and businesses with a modern site plus active automation.

- Load found companies with `./innovex-agent import <file>.csv --dry-run` first and only import for real after the dry run count looks right.

- Run `./innovex-agent status` to see the pipeline state before and after each stage.

## Verify emails and write drafts

- Take each email only from the business's own official website or a listing the business itself publishes, and never guess an address.

- Mark every fact you could not verify as unverified instead of filling the gap.

- Write each draft by following `~/workspace/innovex-sales-agent/skills/email_rules.md` and keep it under 75 words with the recipient's problem alone in the subject line.

- Save drafts as one file per batch under `~/workspace/innovex-sales-agent/data/drafts/<batch>.md` with the business name, city, category, need signal, public contact, service fit and opening angle for each lead.

- Do not load drafts into Sellbird's outbox because there is no supported path for it, and do not write rows directly into the database.

## Approve and send

- Show every draft to Adil and send only after his one-tap approval on each batch, and never auto-send.

- Send through Muse's Gmail send with approval, because the fork has no mailbox connected yet.

- Do not connect a mailbox in the fork until Adil chooses Gmail OAuth or Hostinger SMTP.

- Put Adil's postal address verbatim in the footer of every cold email, exactly as it stands in `sellbird.local.yaml`.

- Log every sent email, approval and reply in the fork's data directory so the batch stays traceable.

## Handle replies and opt-outs

- Check the connected Gmail for replies on the same schedule as the existing reply checks and report new replies in Roman Urdu.

- Never reply to a prospect on your own and never auto-reply.

- Add anyone who asks to stop to `do_not_contact` in `sellbird.local.yaml` at once and never contact them again.

- Keep `[redacted-email]` on the do-not-contact list because that person already opted out forever.

## Facebook + LinkedIn groups — warm channel (manual only)

Cold email ke saath doosra channel: groups mein active rehna. Poori instruction `~/workspace/custom-skills/facebook-linkedin-groups-active/SKILL.md` mein hai, ye us ka sales hissa hai.

- Sirf buyer walay groups: restaurant owners, dental practice owners, small business owners, e-commerce sellers, Pakistan school principals. Facebook 3–5, LinkedIn 3–5. Competitor walay groups se client nahi aata.
- Group mein pitch nahi, madad hai. Roz 20 minute: "recommend / looking for / need help / website / booking / missed calls" search karo, naye sawal par value-first jawab do — asal jawab pehle, apna zikr aakhir mein ek line sirf jab relevant ho, link comment mein nahi.
- Pehla hafta sirf suno, rules parho, koi post nahi. Phir hafta mein 2–3 value/story posts, ad kabhi nahi.
- Client aise banta hai: jawab kaam ka → profile visit → follow/connection → wo khud DM kare → problem pehle, demo link, short call. Baghair mange DM kabhi nahi.
- Engage karne walon ko list mein note karo (naam, group, problem, date) aur cold-email suppression se mila kar rakho — jo group mein baat kar raha hai usay cold email nahi jana chahiye.
- **Automation kabhi nahi.** LinkedIn User Agreement 8.2 bots/scraping/cookies mana karta hai, saza restriction se account band tak hai. Facebook par ek hi post kai groups mein tez dalna spam flag hai, 1/3/7/30 din restriction lag sakti hai.
- Muse ka kaam: jawab aur posts draft karna, group research. Post/comment/DM Adil khud karega apne account se — Muse login kar ke kuch nahi karega.
- Hafta ka hisaab: jawab, profile views, DM baatein, calls. 4 hafta signal na aye to group badlo.

## What still needs Adil

- Ask Adil to choose the sending mailbox, Gmail OAuth or Hostinger SMTP, before any sending moves off Muse's Gmail.

- Ask Adil for an email verifier such as Reoon free tier, because without one found addresses stay guesses and are never sent.

- Treat a ChatGPT Plus subscription as the optional future step that would unlock the autonomous `run` loop, and do not promise it until he buys it.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for sending approved cold email and reading replies.

- [Places](/opt/hatch/connectors/places/CONNECTOR.md) for finding real businesses with addresses, hours, ratings and public contact details.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a paid search provider such as DataForSEO for discovery when Muse's own search runs thin, because the free OpenStreetMap path has no category for Adil's niches.

- Offer Adil the ChatGPT Plus route when he wants the agent to run on its own schedule instead of through Muse.
