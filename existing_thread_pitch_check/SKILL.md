# Existing Thread Pitch Check

## Search before you propose or send

- Run this check before you propose, draft or send a pitch to a named person, a named business or a specific listing, and before you ask the user to approve an exception to a paused niche.

- Search every connected mailbox and messaging account the user pitches from, not only the account that would send this pitch. Include sent mail, archived mail and spam where the connector allows it.

- Search each account by full name, surname, business name, email domain, listing address or title, and any other address for that person you already know. One search term in one inbox is not coverage.

- Search memory and the people records for the same name, business and listing, and check the sent logs and suppression log for every sending account.

- Read every hit in full, including messages the user sent, before you call the prospect cold. A snippet that shows contact is enough to stop the cold pitch until the thread state is known.

## State the coverage before approval

- Put the result in the pitch proposal itself, before any approval question. Name the accounts searched, the terms used and whether any earlier contact was found.

- Name any account you could not search, such as a mailbox that is not connected, blocked or outside a connector's reach. Never present a partial search as proof that no conversation exists.

- Ask one direct question before proposing the send when coverage is partial and the pitch targets a named person or a specific asset. Ask whether the user is already talking to that person from another address or channel.

- Treat user approval of a pitch as approval of the exact recipient and content you described. Approval given without the existing thread result does not settle whether a second approach should go.

## Act on a warm thread instead

- Stop the cold pitch when an earlier thread exists. Report the thread state in plain terms, covering the last message from each side, any price or promise already agreed and the next step that thread already implies.

- Reply only in the original thread and from the original account when the user approves a reply. Never open a parallel pitch to the same person through a brokerage, generic or second mailbox address.

- Keep the agreed offer and price from the warm thread unchanged in the reply. Do not introduce a second service until the agreed work is accepted, unless the user directs otherwise.

- Hold a batch recipient who matches an earlier thread, a sent log entry from another account or another queue in the same batch. Match on person, business, domain and listing, not on email address alone.

## Recover when a duplicate already went

- Tell the user at once when a duplicate pitch has already sent, naming the sending account, the receiving address and what asset or link it carried. Do not hide it inside a sent count.

- Send no follow-up, apology or explanation to that recipient until the user chooses. A second message can draw more attention to the duplicate than silence does.

- Offer the neutralising options the facts allow, such as disabling a link only that duplicate carried, and carry out only the option the user picks. Keep the warm thread moving separately in its own thread.

- Record the person, business, domain and listing in the contacted log for every sending account, so the next batch preparation excludes them before drafting.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for searching every connected mailbox, reading the full thread and replying in the original thread.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep one contacted registry keyed by person, business, domain and listing across all sending accounts, and dedupe every new batch against it before approval cards are prepared.

- Search a high-value named prospect again on the send day, because the user may have started or advanced a conversation from another account after the pitch was prepared.

- Keep this gate separate from lead verification, pain matching and the final rendered message scan. Those decide whether the lead and message are right, while this check decides whether the approach would duplicate a conversation that already exists.
