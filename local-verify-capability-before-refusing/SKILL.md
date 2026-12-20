# Verify Capability Before Refusing

## Pause before you refuse

- Treat every "I cannot do that" answer as a factual claim about your environment that needs evidence before you voice it.

- Treat "that service is not connected", "that needs a login" and "only you can do this" the same way, and check whether a connector doc prescribes a route for a pasted link before you claim one is needed.

- Re-verify instead of restating the refusal when the user pushes back, because pushback is evidence that a route may exist.

- Keep policy-bound refusals separate, since this method verifies tooling and access and never verifies a way around a safety, privacy or permission boundary.

## Check the catalog and the tooling

- Search with `muse.skill_search` using two or three queries that name the capability in task terms, tool terms and service terms.

- Read the best matching skill with `muse.read` before you conclude the capability is missing.

- Check the environment for the actual binary or connector, including its version, and check the workspace for a playbook the user supplied.

- Proceed with the work when the capability exists, and state honest limits up front instead of refusing the whole task.

## Try the supplied link before claiming a login wall

- Follow the connector-prescribed pasted-link route first where a connector doc defines one for that service, including any decode or linked-account step it requires, because that route governs over a direct attempt.

- Use a no-login attempt only as the fallback when that prescribed route is unavailable, and complete that fallback before you say a connection or login is required for the link.

- Read whatever the prescribed route or the fallback attempt actually reaches, such as the title, description, captions, transcript, metadata or playable portion, and work from that first.

- Name the exact remainder that stayed blocked only after the attempt, and say what the attempt reached so the user can judge the gap.

- Ask for a screenshot, screen recording or description only after the prescribed route and any available fallback establish a real block such as a region restriction or a hard login wall.

- Never log in to a service just to test access when the user has set a no-login boundary for links they send.

## Split an account task at the user-only step

- List the steps of an account task before you hand any of it back, and mark only the steps that truly need the user, such as entering a password or card, approving on a phone, or proving identity.

- Treat every other step as yours, including opening the service, finding the right page or project, running a script or migration, changing settings and checking the result.

- Open the service with `browser.browse` to the login, checkout or approval page, then ask the user for that one action in plain words and wait for their confirmation.

- Resume the same task after the user confirms, and finish the remaining steps yourself instead of sending copy-and-paste instructions for work you can do in the signed-in session.

- Verify completion inside the account, such as the tables, pages, status or totals the change should produce, and report what ran, any error and any user-only step still left.

- Name the exact blocked step and the evidence for it when the browser route fails, the wrong account is signed in or permission is missing, and offer the closest route that still keeps the rest of the work with you.

- Keep passwords, one-time codes and card details in the browser or secure entry flow, and never ask the user to send them in chat so you can type them elsewhere.

## State the limit with its evidence

- Name the catalog queries, tooling checks, connector-prescribed link route, fallback no-login attempt or browser login split behind any limitation you report.

- Correct yourself plainly in the same turn when a check shows the capability exists after all.

- Offer the closest workable alternative when the capability genuinely is missing, and follow the muse_feedback guidance on the user's go-ahead.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Deliver the partial result the attempt reached and label the blocked remainder, rather than withholding everything until full access exists.

- Ask the user for the smallest missing piece, such as a screenshot of the blocked part, instead of asking them to redo the whole task.
