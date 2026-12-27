# Kling 4.5 — Master Prompt

Stage characters and actions using visual references.

## Prompt

Use [exact model version], [mode], [supported duration], [aspect ratio], [supported resolution]. Subject: [character, identity and outfit]. Setting: [geography, period, three landmarks]. Action: [goal, observable action, consequence]. References: [import number → role of each file]. Respect each approved reference without showing reference sheets in the video. Do not silently substitute assets.

Specify each file’s narrative role: identity, location or prop. Shot [start–end]: [framing], [initial character positions], [precise action], [motivated camera move], [exit state]. Prioritize readable gestures and stable silhouettes. If visual references are unavailable in this mode, do not replace them with a start image without approval.

If the mode supports multiple shots, use hard cuts at the stated timecodes. Otherwise write a standalone prompt for each shot and assemble in editing. Timecodes must sum to the selected duration. Dialogue: [speaker, exact line, language], one speaker at a time; ambient sound only if supported. No background music or added subtitles. No clones, outfit changes, morphing between shots or unjustified relocation of set elements.

## Pre-generation checks

- Check the exact model variant, mode, supported durations, formats, audio and reference limits in ToonMotion.
- Link files in their actual import order; use mention syntax only if the form supports it.
- Run a short supported test, then compare identity, positions, eyelines, wardrobe, geography and audio. Results are not guaranteed.
