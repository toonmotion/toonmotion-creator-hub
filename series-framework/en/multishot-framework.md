# AI video multishot prompting framework

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

Multishot prompting describes a sequence of editorially distinct shots within one clip when the selected model supports it. Otherwise generate independent shots and assemble them in editing. Timecodes express intent, not a guarantee of exact cuts.

## Method
- Establish a single dramatic objective and define starting and ending states.
- Choose a small number of meaningful shots. Assign non-overlapping time ranges that sum to the target duration.
- For each shot specify framing, angle, camera movement, actor blocking, visible action, exact dialogue if needed and edit type.
- Establish geography before close-ups. Use hard cuts where appropriate; avoid asking for continuous morphs across unrelated camera angles or locations.
- Place the reference mapping before the shots. Include identity and audio constraints at the end.
- If multi-shot or audio features are unavailable, split and keep an edit list. Never use a character sheet as a narrative start frame.

## Copyable prompt — 10 seconds
Illustrative text for an engine whose 10-second duration, references, audio and multishot capabilities have already been checked. Attach your real assets, not nonexistent filenames.
```text
LANTERN LANE | EP01-S01 | 10 s | 16:9 | AUDIO: English dialogue and natural ambience only
REFERENCE ORDER
01 = Mina (character identity)
02 = Jules (character identity)
03 = repair workshop (environment)
Use references as scene content; do not display the sheets themselves.

0–3 s — Wide establishing shot, eye level, restrained push-in.
Mina leans over the lantern on the bench. Jules enters from the left.
3–7 s — Hard cut to medium two-shot on the established axis.
Jules stops beside the bench: "Did you find the part?"
Mina looks up: "Not yet."
7–10 s — Hard cut to insert of the incomplete lantern, then hold.
Mina points at the empty socket; the lantern stays on the bench.
End on an unresolved problem, not a repair.

Stylized tactile 3D animation, warm workshop light, cool window light.
Maintain distinct faces, proportions and outfits; one Mina, one Jules.
No clones, no identity swaps, no mirror duplicates, no morph transitions,
no reference grid, no text overlays or watermark.
Natural room tone, footsteps and the exact dialogue; no background music.
```

## Check
Intervals cover 0–10 s with no gap or overlap. Speaker and direction are clear. The prop remains on the bench. If the dialogue does not fit a timed read, split the shot before generating. Inspect the delivered opening frames, cuts, ending state and soundtrack.

Next: [Camera direction](camera-direction.md).
