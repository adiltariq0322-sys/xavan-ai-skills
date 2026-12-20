# Pre-Send Pitch Content Check

## Scan the final rendered batch

- Run this check on the exact final text of every message in a pitch batch after personalisation and before approval cards, scheduling or sending.

- Search every subject, body and signature for unfinished template text such as bracketed fields, TODO, TBD, placeholder, insert link, example links and empty link text.

- Compare every message against the approved format for the batch and hold any message whose structure, greeting, offer or call to action differs without a deliberate reason.

- Check that each recipient name, business name, listing or other personalised fact belongs to that recipient and was not carried over from another draft.

## Verify every promised asset

- Open every link in the final batch and confirm it loads the promised video, sample, page or file rather than a login wall, an error page or the wrong asset.

- Confirm the linked asset matches the market and offer named in the message before the batch can send.

- Check every named attachment is actually attached and opens, and remove any promise of an attachment that is not present.

- Hold the whole affected message when a link or attachment cannot be verified, and never send it with a promise to follow up with the real asset later.

## Hold, repair and recheck

- Stop the send for any message that fails the scan, repair the final text, and run the full scan again on the repaired batch rather than checking only the edited line.

- Treat a correction email as a failure to report plainly, not as a routine second step, and name how many recipients received the faulty version.

- Keep this gate separate from lead verification and approval timing, which decide who may be pitched and when cards go out while this check decides whether the rendered message itself is fit to send.

## Report the check

- State in the batch report that the placeholder scan and link check ran on the final rendered text, and give the number of messages checked and held.

- Name any link that could not be verified and keep that message unsent until it can be.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for drafting and sending the checked batch through the connected mailbox.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Send one test message to the user first when a batch uses a new template, a new link host or a new attachment route, then scan the received copy before the rest go out.

- Keep one approved master copy of the batch format and diff each personalised draft against it, so format drift is visible before approval rather than after sending.
