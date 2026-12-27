# AI Video Acceptance

## Lock the character before generating the film

- Build one character reference first and reuse it in every shot that shows the character. Fix face shape, hair, wardrobe colour and style, and signature props in that reference and in a repeated text description.

- Generate one or two test shots and compare them side by side before generating the rest. Independently generated shots drift into different people, and finding that after a full film wastes the whole generation budget.

- Count the shots, likely retries and any polish pass against the actual generation limit before starting. Keep video generation limits, platform credits and general usage allowance separate in the estimate, because one does not cover another.

- Save the prompt and assembly plan for any shot a limit blocks. State plainly which shot is missing and that the current cut is unchanged, so work can resume without rebuilding the plan.

## Check every join before calling it finished

- Extract frames from every segment and compare the character across segments, not only inside one segment. Check face, hair, wardrobe and props, and name any segment that reads as a different person.

- Inspect the audio waveform and loudness at every segment join for music restarting, sudden drops and broken ambience. Prefer one continuous music track laid across the joins over per segment music stitched together.

- Fix a named flaw at its named timestamps and leave the rest of the cut alone. Report the timestamps checked so the user can listen to exactly those points.

- Separate what frame and waveform checks prove from what only the user can judge. Say which qualities still need their eyes and ears instead of claiming the film is flawless.

## Keep edits to the scope asked for

- Treat a resize request as crop and resize of the existing image only. Do not regenerate, recolour or recompose unless the user asks for that change.

- Confirm the full request when it arrives in fragments before acting on the first fragment. A later fragment often narrows the scope, and acting early creates work the user then has to undo.

- Overwrite or clearly supersede the earlier file when a corrected version replaces it. Keep one obvious current version so the user does not open a stale cut or cover.

## Deliver something the recipient can open

- Export a small playable version beside the original, with fast start playback, and probe both files for duration, dimensions and audio before sending. A large original alone can fail to open on the recipient device.

- Give a clear download path with the playable version. Say the file name, size and format in plain words when the user has to find it on a computer or desktop.

- Treat sent as different from received and opened. Confirm the recipient got it when the channel allows, and switch to a fallback channel such as email or a direct download link when a relay, chat attachment or zip does not arrive or will not open.

- State any link expiry when delivery uses a download link. Include a checksum only when the recipient will actually verify it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use the pre-production and prompt skills the user already has for script, storyboard and shot prompts, then apply this acceptance pass to what they produce. This skill is the gate before delivery, not a replacement for those workflows.

- Hand a blocked or local rendering step to the agent on the user's machine when that route can do it sooner. Agree the same character, join and delivery checks for its result before accepting it.
