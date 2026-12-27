# Multishot Framework — manga / 2D anime

An original animated manga-inspired sequence.

## Prompt

Act as director and cinematographer. From [script], [art direction], [characters and references], [location], [model/version/mode], [total duration], [aspect ratio], prepare the scene without generating it. Start with the narrative goal and numbered reference list (ID, role, version, import order), then an entry and exit state for each character and location. Create a shot table: timecodes, duration, composition, camera axis/position, action and acting, exact dialogue/sound, entry/exit continuity. Then write a standalone copy-ready video prompt, or one prompt per clip if the mode requires separate shots. Do not invent available references or model capabilities.

Crisp outlines, cel-shaded colors, drawn shadows, expressive poses and economical movement. Alternate establishing shot, gaze, symbolic detail and strong pose. Speed lines only support action; preserve face, hair, costume, scale and axis. No speech bubbles or panels on screen unless requested for a still page.

If the mode supports multiple shots, use hard cuts at the stated timecodes. Otherwise write a standalone prompt for each shot and assemble in editing. Timecodes must sum to the selected duration. Dialogue: [speaker, exact line, language], one speaker at a time; ambient sound only if supported. No background music or added subtitles. No clones, outfit changes, morphing between shots or unjustified relocation of set elements.

## Example shot breakdown

Illustrative 15-second example; adapt to supported durations or split into clips.

- 0–3 s: wide setting shot.
- 3–6 s: close-up of gaze, tension.
- 6–9 s: hand or prop insert.
- 9–12 s: decisive pose/action.
- 12–15 s: tight reaction shot.

## Pre-generation checks

- Check the exact model variant, mode, supported durations, formats, audio and reference limits in ToonMotion.
- Link files in their actual import order; use mention syntax only if the form supports it.
- Run a short supported test, then compare identity, positions, eyelines, wardrobe, geography and audio. Results are not guaranteed.
