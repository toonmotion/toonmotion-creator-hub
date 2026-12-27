# Multishot Framework — universal

The shared framework for any genre.

## Prompt

Act as director and cinematographer. From [script], [art direction], [characters and references], [location], [model/version/mode], [total duration], [aspect ratio], prepare the scene without generating it. Start with the narrative goal and numbered reference list (ID, role, version, import order), then an entry and exit state for each character and location. Create a shot table: timecodes, duration, composition, camera axis/position, action and acting, exact dialogue/sound, entry/exit continuity. Then write a standalone copy-ready video prompt, or one prompt per clip if the mode requires separate shots. Do not invent available references or model capabilities.

Build five beats: orientation, intention, action, consequence, final continuity. Cut only to reveal information, a reaction or a new scale. Preserve eyelines and geography on a stable axis; establish an axis change with a neutral shot.

If the mode supports multiple shots, use hard cuts at the stated timecodes. Otherwise write a standalone prompt for each shot and assemble in editing. Timecodes must sum to the selected duration. Dialogue: [speaker, exact line, language], one speaker at a time; ambient sound only if supported. No background music or added subtitles. No clones, outfit changes, morphing between shots or unjustified relocation of set elements.

## Example shot breakdown

Illustrative 15-second example; adapt to supported durations or split into clips.

- 0–3 s: wide shot, location and positions.
- 3–5 s: medium shot, intent.
- 5–9 s: main action.
- 9–12 s: reaction or consequence.
- 12–15 s: exit state.

## Pre-generation checks

- Check the exact model variant, mode, supported durations, formats, audio and reference limits in ToonMotion.
- Link files in their actual import order; use mention syntax only if the form supports it.
- Run a short supported test, then compare identity, positions, eyelines, wardrobe, geography and audio. Results are not guaranteed.
