# Multi-Scene Video Assembly Check

## Lock continuity before generating scenes

- Fix the character or product reference image first and reuse that exact reference in every scene prompt.

- State in each scene prompt what must stay identical, such as shape, color, proportions, label and distinguishing features.

- Extract the last frame of each finished scene and use it as the starting image for the next scene when the story continues across scenes.

- Keep a sample or demo clearly labeled as a sample when it is not a real client result.

## Assemble from real motion

- Build the delivered video from actual motion clips for every scene.

- Never present a slideshow of still images as the finished video.

- Label a stills version as an animatic or preview and say which motion clips are still missing.

- Match clip order, duration and aspect ratio to the agreed scene plan before adding text or audio.

## Place text and transitions

- Keep on-screen text to two short lines unless the user asks for more.

- Keep every line inside the safe area of the final frame size so no word touches or crosses an edge.

- Use smooth crossfade transitions between scenes and crossfade the audio with them unless the user asks for hard cuts.

- Check that no transition freezes, jumps or cuts the music abruptly.

## Verify the final render

- Extract and view frames from the start, middle and end of every scene in the final rendered file.

- View a frame on each side of every transition and confirm the character or product still matches the locked reference.

- Confirm in the rendered file that text is fully visible, motion is real in every scene and transitions are smooth.

- Fix and re-render before delivery when any check fails instead of delivering and waiting for the user to spot it.

- State the checks performed when delivering, naming the scenes and transitions verified.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use the talking-head editing skill for recorded presenter videos, since this skill covers assembled multi-scene clips.

- Use the picture prompt skill for still poster prompts, since this skill starts once scene clips exist.

- Render one short test scene first when the character design is new, so continuity problems surface before the full assembly.
