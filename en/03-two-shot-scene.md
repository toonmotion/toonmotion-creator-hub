# Two-shot scene: test a continuity cut

Write a short test to see whether an action, gaze or object matches across a cut before producing the entire scene.

### Prompt

Total duration: **[supported duration]**. Aspect ratio: **[ratio]**. Location and time: **[place, time, lighting]**. Character: **[reference 1: identity and outfit]**. Location or prop: **[reference 2: exact role, if useful]**. Preserve these identities and positions across shots.

Shot 1: **[start to cut]**, **[framing]**: **[observable action]**. At the cut: **[hand position, gaze direction or state of object]**.

Shot 2: **[cut to end]**, **[different framing on consistent side of the action axis]**: start in that exact state; **[observable consequence]**. Hard cut; no transition that merges the two shots.

Dialogue if needed: **[single speaker, exact line, language]**. Ambient and action sounds only, if audio is supported; no music, added subtitles or visible reference grid.

### Before generating

Match each reference to its correct file in import order and check the engine and mode limits. If the mode does not support cuts, prepare two single-shot clips and cut them in editing. Check the opening frames and the cut: face, outfit, hand, gaze and object position. Keep a usable result instead of regenerating by default.
