# Plan Batch Sends Around Approval Cards

## Settle availability before the send window

- Ask whether the user will be present for the full approval window before you finalize a batch that needs one approval card per email.

- State the number of cards, the planned send time with its timezone and that the cards arrive one by one and can expire unanswered.

- Treat a batch approval in chat as approval of the exact recipients and content only. Never treat it as proof that later approval cards have been approved.

- Move the approval work earlier or change the channel split when the user will be busy, instead of queueing cards into a window nobody will watch.

## Rank and split the batch

- Order the approval queue with the strongest verified leads first, so an expired card costs the weakest remaining lead rather than a top lead.

- Put the highest priority emails in the route most likely to complete, and keep the overflow list explicit with names and counts.

- Check the current scheduled-send limit and the alternate mailbox limit before you promise a split. Treat any limit seen in an earlier batch as a value to recheck, not a permanent rule.

- Route overflow only to a mailbox and sending method the user has approved for this batch, and keep every channel inside its own daily limit.

## Approve early to cut the send window load

- While the user is present, schedule each ready email for the send time through the sending connector and let the user allow each scheduled email then.

- Treat a terse request to take some approvals now, schedule the emails or reduce the load at send time as an early approval request when a batch is already in context. Start the early cards or scheduled sends and state how many you are taking now, instead of asking which work the user means.

- Stop at the current scheduled-send limit and move the rest to the approved alternate route or the next approval window. Name anything that will not go in this batch.

- Never assume a scheduled task can pre-approve its own sends. Use a pre-approval only when the connector doc supports it for the exact recipients and message, and confirm that support before you rely on it.

- Recheck eligibility on the send day before the final list is frozen, and drop stale or unverifiable entries instead of padding the batch.

- Use `cron.add` for the recheck and the heads-up before the send window, with each job carrying the frozen counts and channel split. Put the approval sequence itself in a scheduled job only when its cards have been verified visible to the user.

## Surface cards where the user can tap them

- Run the approval sequence from the chat the user is watching whenever card visibility from a scheduled or background run has not been verified with the user. A pending card the user cannot see sends nothing.

- Confirm the first card is visible to the user before you say the batch has started. Name the group size, the total card count and the count already sent.

- Believe the user at once when they say no card has arrived. Stop the invisible run, move the sequence into the watched chat and resume at the exact unsent count, instead of insisting a pending card exists or sending the user to hunt through notifications.

- Keep one approval sequence running at a time. Stop or supersede the earlier run before you restart the same batch, and check what already sent so the restart cannot duplicate an email.

## Pace groups and resume after a timeout

- Send cards in small groups the user has agreed to tap through, and confirm the user is ready to tap each card at once before you start a group. Eight at a time worked when the user was present and tapping immediately.

- Report the sent count at group boundaries during a long sequence, so the user never has to ask whether the batch went.

- Pause the batch when a card times out. Report the exact sent count, the recipient where it stopped and the remaining count by channel, then offer one restart choice that resumes at that recipient with earlier sends skipped.

- Resume only after the user confirms they will tap at once. Restate the resume recipient and remaining count in the restart message.

## Report what actually went

- Report sent, expired and missed counts separately for each channel after the window closes.

- Name every missed lead that was in the top group, and say whether it moves to the next batch after a fresh eligibility check.

- Check the sent folder before any retry when a send outcome is uncertain, and retry an expired approval only when the user asks.

- Record the expired-card count and any top lead missed for approval timing in the batch log, so the next batch plan starts from measured losses.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for approved sends, scheduled sends and checking what actually went out.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Shrink the batch to the number of cards the user can realistically approve in the window when no alternate route is approved.

- Split a large batch across two approval windows with the strongest leads in the first window when channel limits block a single send.
