# Multishot Framework — cinematic 3D animation

Expressive family-feature 3D animation with original art direction.

## Prompt

Act as director and cinematographer. From [script], [art direction], [characters and references], [location], [model/version/mode], [total duration], [aspect ratio], prepare the scene without generating it. Start with the narrative goal and numbered reference list (ID, role, version, import order), then an entry and exit state for each character and location. Create a shot table: timecodes, duration, composition, camera axis/position, action and acting, exact dialogue/sound, entry/exit continuity. Then write a standalone copy-ready video prompt, or one prompt per clip if the mode requires separate shots. Do not invent available references or model capabilities.

Original stylized shapes, believable materials, motivated soft lighting, readable silhouette and facial acting. Use anticipation, action and settling; preserve relative heights, features and prop locations. Comedy or emotion comes from performance, not a face changing shape between shots.

If the mode supports multiple shots, use hard cuts at the stated timecodes. Otherwise write a standalone prompt for each shot and assemble in editing. Timecodes must sum to the selected duration. Dialogue: [speaker, exact line, language], one speaker at a time; ambient sound only if supported. No background music or added subtitles. No clones, outfit changes, morphing between shots or unjustified relocation of set elements.

## Example shot breakdown

Illustrative 15-second example; adapt to supported durations or split into clips.

- 0–4 s: wide shot, establish actors.
- 4–7 s: medium shot, anticipation.
- 7–10 s: action or exchange.
- 10–13 s: reverse reaction.
- 13–15 s: settle and final pose.

## Pre-generation checks

- Check the exact model variant, mode, supported durations, formats, audio and reference limits in ToonMotion.
- Link files in their actual import order; use mention syntax only if the form supports it.
- Run a short supported test, then compare identity, positions, eyelines, wardrobe, geography and audio. Results are not guaranteed.
