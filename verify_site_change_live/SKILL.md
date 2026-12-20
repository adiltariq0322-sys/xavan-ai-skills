# Verify a Site Change Live

## Check mobile at a true phone viewport

- Open the live site in a cloud browser task at a true phone viewport such as 360 pixels wide before you call a mobile fix done.

- Treat a desktop preview or a resized desktop window as a preview only and say so plainly when that is all you checked.

- Ask the user to confirm on a real phone when a true phone viewport cannot be opened and do not call the mobile check done until that confirmation arrives.

- Check the exact element the user reported such as the menu, the hero text or the product ring at phone width and name what you saw.

## Check the live deployment fully

- Open the live deployed URL after each deploy and check the changed page itself instead of trusting a build log or a deploy success message.

- Check every bundle chunk the page loads including code split chunks before you report that a project or feature is missing from the live site.

- Reload with a fresh cache or a hard refresh when a fix is not visible and say whether the miss was cache or a real gap.

- Check images, favicons and interactive controls such as quantity selectors on the live page because a placeholder or a default asset can survive a deploy.

## Test access across accounts before you call it safe or sellable

- Treat a surface pass over public pages and one logged in account as a smoke test only. Never turn it into a claim that privacy, access control or the product as a whole has no big problem.

- Seed a separate test tenant or workspace with many distinct records and accounts when the product holds other people's data, and keep real customer data untouched. Remove the test data after the run and say whether removal succeeded.

- Sign in as account A and try to reach account B data through every list page, search, export and notification view, not only through the screens the interface links to.

- Open account B record URLs directly while signed in as account A, including detail, print, receipt, report and download routes, and change record IDs and tenant, class or group identifiers in the URL and request.

- Repeat the cross account checks for each role that can sign in, such as parent, teacher and admin, and for signed out visitors on public lookup routes.

- Test wrong and mismatched identifiers at login and lookup, such as a correct phone number paired with another person's roll number, class or date of birth, and confirm access stays closed.

- Fix every leak the cross account pass finds, then rerun the full set including the routes that passed before, because one fix can expose another route.

## Describe login from the real form, not from a guess

- Read the live login form and the code behind it before you describe how a user gets access, and list every required field you actually saw.

- Check a simplified flow the user suggests against that form before you agree with it. Name any extra required field, such as a password or a roll number, instead of confirming the simpler version.

- Ask the user before you remove or add a required access field when that choice changes security or ease of use, and do not describe the new flow as live until the deploy check shows it.

## Match the photo to the real photo before you call it original

- Compare the deployed image with the real photo the user supplied before you call it original or real.

- Check the identifying details that distinguish the real product such as bottle shape and cap colour and label wording and do not rely on the file name or a deploy success message.

- Call an image AI made or AI regenerated only AI made and never present it as a real product photo even when it looks close.

- When the user sends a corrected real photo after your first claim, treat your first claim as wrong and recheck from the corrected photo instead of defending it.

- Ask the user for the real photo again when no supplied photo matches the deployed image and mark the photo unverified until it matches.

## Test video and motion under the user's real device setting

- Test a video or motion claim under the device setting the user actually uses such as reduced motion before you declare a video missing or broken.

- Check whether the page deliberately shows still photos when reduced motion is on and say so when that explains what the user sees.

- Run a controlled comparison when the result is unclear such as normal mode against reduced motion mode and report both results.

- Tell the user which device setting to change when that setting is the cause and do not change the engine to ignore it unless the user asks for that change.

## Report only what you checked

- Name the viewport, the live URL and the time of each check in your report so a later run can repeat it.

- Mark any part you could not open as unchecked instead of calling the whole change verified.

- Say preview only when you checked a preview and verified live only when you opened the live site at the stated viewport.

- State the access test scope in the report, including accounts and roles used, routes tried across accounts, leaks found and fixed, and any route left untested.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Re-check a mobile fix on the morning the user will use it because a layout can break again after a later deploy.

- Ask the user for a screenshot from their own phone when a viewport will not open and treat that screenshot as the check.

- When a bundle photo must combine several products, build it from the single real photos the user supplied and label the result as a composite instead of calling it a real photo.
