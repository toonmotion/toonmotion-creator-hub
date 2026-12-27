# Multishot Framework — dialogue comedy

Preserve comedic timing and speaker attribution.

## Prompt

Act as director and cinematographer. From [script], [art direction], [characters and references], [location], [model/version/mode], [total duration], [aspect ratio], prepare the scene without generating it. Start with the narrative goal and numbered reference list (ID, role, version, import order), then an entry and exit state for each character and location. Create a shot table: timecodes, duration, composition, camera axis/position, action and acting, exact dialogue/sound, entry/exit continuity. Then write a standalone copy-ready video prompt, or one prompt per clip if the mode requires separate shots. Do not invent available references or model capabilities.

Set up the situation, prepare the punchline, allow a reaction beat, then reveal the consequence. One speaker per interval, natural gestures and reverse shots of silent listeners. Avoid unnecessary effects or camera glances; the cut serves the joke.

If the mode supports multiple shots, use hard cuts at the stated timecodes. Otherwise write a standalone prompt for each shot and assemble in editing. Timecodes must sum to the selected duration. Dialogue: [speaker, exact line, language], one speaker at a time; ambient sound only if supported. No background music or added subtitles. No clones, outfit changes, morphing between shots or unjustified relocation of set elements.

## Example shot breakdown

Illustrative 15-second example; adapt to supported durations or split into clips.

- 0–3 s: situation and positions.
- 3–7 s: setup line.
- 7–10 s: reverse shot / punchline.
- 10–13 s: silence and reaction.
- 13–15 s: comic consequence.

## Pre-generation checks

- Check the exact model variant, mode, supported durations, formats, audio and reference limits in ToonMotion.
- Link files in their actual import order; use mention syntax only if the form supports it.
- Run a short supported test, then compare identity, positions, eyelines, wardrobe, geography and audio. Results are not guaranteed.
