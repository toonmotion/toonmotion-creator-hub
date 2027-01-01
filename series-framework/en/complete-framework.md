# Start producing with ToonMotion
This guide works as a reference for ChatGPT, Claude, Gemini and other assistants that accept Markdown. Upload the complete guide or the relevant modules, along with your own script and authorized assets. The assistant cannot infer assets it has not actually received or generate video unless it has an appropriate tool and your authorization.

## Instructions to copy
```text
Act as my AI series production assistant using the ToonMotion Series Production Framework.
Read my attached Bible, script and approved references before proposing changes.
Treat approved facts separately from proposals. Preserve character identities,
story chronology, environment layout, wardrobe, props and voices.
Clarify only missing decisions that materially affect production.
Prepare a scene-by-scene shot list, numbered asset manifest, continuity
state in/out and independent copyable video prompts adapted to the exact
engine and mode I choose. Confirm actual engine limitations before promising
features. If an asset is missing, list it as missing rather than inventing a file.
Use a timed multishot plan where supported; otherwise split into clips.
Check dialogue timing, visual continuity, reference mapping, framing and audio.
Do not spend credits or generate video without my explicit permission.
Return a concise production checkpoint and mark anything not verified.
```

## First production brief
- Original story / episode script:
- Existing approved assets:
- Art direction:
- Model and mode:
- Aspect ratio / duration / language:
- Budget and authorization:
- Known continuity constraints:

Start with the series bible, then follow the numbered modules in the framework index.

---

# Creating an AI series bible

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

A series bible is the shared source of truth for story, art direction and production. Write it before producing recurring characters or shots. A prompt describes a clip; the bible describes the world that all clips must obey.

## Method
1. Establish the premise, audience, genre, tone, visual medium, episode length and delivery format.
2. Define the world rules: time period, geography, normal technology, limits on extraordinary events and recurring locations.
3. Identify the central conflict, recurring cast, relationships and season-level open threads. Keep a distinction between what the audience knows and what each character knows.
4. Define the visual language: palette, materials, lighting, camera grammar, animation or live-action treatment, and audio policy.
5. Store approved facts with a source and revision. Treat unapproved story ideas as proposals, not canon. Maintain a separate working timeline for episodes in preparation.

## Reusable template
```yaml
series: "[title]"
revision: "0.1"
status: proposed
premise: "[one sentence]"
audience: "[audience]"
genre_and_tone: "[genre, emotional register]"
world_rules: ["[rule]"]
visual_direction: "[medium, palette, light, materials]"
format: "[master ratio, distribution ratio, episode duration]"
audio_policy: "[dialogue, ambience, music decision]"
cast: ["CH01", "CH02"]
locations: ["ENV01"]
open_threads: ["[unresolved question]"]
approved_sources: []
```

## Worked example — Lantern Lane
Original fictional example used throughout this framework. In a coastal town, apprentice repairer Mina and courier Jules try to restore a broken lighthouse lantern before a storm. Warm amber interiors contrast with cool coastal light; grounded stylized 3D animation, expressive silhouettes, no background music during dialogue clips. The missing lantern component is an open plot thread, not a solved fact.

## Review gate
- Can a collaborator explain the series in one sentence?
- Are story rules explicit enough to reject incompatible proposals?
- Is every approved fact traceable, and are unanswered questions recorded?
- Does the bible distinguish a planned episode from a released episode?

Next: Character design.


---

# AI character design and reference sheets

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

A character sheet is an identity reference, not a storyboard or a first frame. It makes recurring visual traits explicit and provides a master source for later variants.

## Method
- Give each character a permanent ID. Design a distinct silhouette, face, proportions, hair and clothing language. Use original designs or authorized assets.
- Build a clean reference sheet with front, three-quarter, profile and back views when useful. Use the same scale, outfit, lighting and body proportions across views. A separate expression sheet may help.
- Review the actual image: no duplicate limbs, conflicting features, mirrored asymmetry or unexplained wardrobe changes. Record the approved file and revision.
- Generate variants from that approved master rather than from the last generated variant. Specify only the change, e.g. raincoat or different expression.
- Import the sheet only in a mode that supports identity references. For image-to-video, prepare a narrative still showing the intended shot instead.

## Character record
```yaml
id: CH01
name: "[name]"
identity: "[age range, face, skin, hair, proportions]"
silhouette: "[recognizable shape]"
height_relative: "[known comparison or unknown]"
fixed_details: ["[distinctive features]"]
wardrobe: "[style and approved outfit IDs]"
master: "[actual file path and version]"
voice_direction: "[language, accent, pitch, pace]"
forbidden_changes: ["[e.g. no glasses]"]
status: proposed
```

## Image prompt example
Original fictional Mina, young adult repair apprentice, short curly dark hair, round face, mustard rain jacket, navy trousers, practical boots. Full-body character design sheet with four views of the same individual: front, three-quarter, profile and back. Same scale, proportions and outfit, neutral soft studio lighting, seamless gray background, no labels, no extra people. Stylized 3D animation with tactile fabric and expressive proportions.

## Approval gate
Compare views at equal scale. The master becomes approved only when the creator accepts it. Don't invent missing images, voice IDs or physical measurements. Record rights and provenance before sharing assets publicly.

Next: Character consistency.


---

# How to maintain AI character consistency

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

Consistency comes from reference reuse, explicit scene state and visual review. Descriptions alone cannot guarantee identical outputs.

## Method
1. Separate identity invariants (face, age, build, distinctive features, approved voice direction) from state variables (outfit, injury, mood, possessions, wetness).
2. Maintain a ledger of approved masters and wardrobe variations. Start each new scene from the last matching story-time state, not the last render.
3. Import only relevant references in a fixed order; map each reference to the subject in the prompt. If the engine has no reference support, use a narrative start image or accept a higher risk of drift.
4. At each cut, match positions, screen direction, object possession, outfit and dialogue attribution. One instance of each recurring person unless the script explicitly needs otherwise.
5. Compare every delivered shot against the master and preceding approved shot; reject identity swaps, unexplained clones, unintended reflections and changing proportions. Log deviations instead of quietly changing canon.

## Continuity ledger
| Scene | Character | In state | Out state | Reason | Reference version |
|---|---|---|---|---|---|
| EP01-S01 | CH01 Mina | dry jacket; key on bench | dry jacket; key in hand | picks up key | CH01-v1 |
| EP01-S02 | CH01 Mina | dry jacket; key in hand | wet jacket; key in hand | walks into rain | CH01-v1 + rain variant |

Do not label these illustrative references as real asset files.

## Copyable prompt constraint
Keep each reference identity separate and recognizable. Preserve face, body proportions, relative scale and clothing from the approved reference. Maintain the specified starting state and show only scripted changes. Do not duplicate characters, swap voices, introduce mirror copies or merge identities. Show reference content as part of the scene, never as a displayed contact sheet.

## Recovery
If the model drifts, simplify the clip, reduce irrelevant references, or generate a single shot from a carefully prepared start image. Review before spending on another attempt. No technique guarantees perfect consistency.

Next: World building.


---

# World building and environment continuity

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

Design environments as reusable locations with stable geography. A recurring room should remain recognizable even when the camera moves or time passes.

## Method
- Assign a location ID and an approved master showing its architecture, entrances, windows and distinctive furnishings.
- Create useful alternate angles from the same layout. Maintain spatial relationships and orientation; don't flip an image to invent a reverse angle.
- Separate fixed elements from transient state: time, weather, open doors, practical lights, crowd, movable objects.
- Record the intended camera axis and entry/exit directions for each scene. When crossing the axis, use a motivated transition or establish geography again.
- Track plot-relevant props separately with location and current holder. Reuse their approved designs. Populate backgrounds with distinct extras where appropriate, without accidental duplicates of main characters.

## Location and prop template
```yaml
location_id: ENV01
name: "[location]"
master: "[path and version]"
fixed_landmarks: ["[door, window, counter]"]
layout: "[spatial relations]"
state: "[time/weather/lights]"
camera_axis: "[established line]"
prop:
  id: OBJ01
  design: "[visual description]"
  holder_or_position: "[current location]"
```

## Example — repair workshop
The door sits screen left in the establishing shot, the bench on the back wall, the window to the right. The lantern stays on the bench until Mina lifts it. A late-day version changes the light, not the floor plan. A reverse angle reveals the entrance from inside, without mirroring the window or bench.

## Review gate
Check entrance positions, lighting direction, scale, period-appropriate details and the location of story-critical props. Mark unknown geography as proposed until approved. A change in weather is allowed; a changing floor plan requires an explicit story reason.

Next: Episode writing.


---

# Writing episodes for AI series

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

Write for story first, then divide the script into feasible generations. A clip is not automatically a complete scene; a scene is not automatically a complete episode.

## Method
1. Define the episode question, opening situation, escalation, turning point and ending.
2. Give each scene a purpose: reveal information, change a relationship, create an obstacle or resolve one. Remove repetition that does not serve that purpose.
3. Assign stable scene IDs, participants, location, story time, estimated duration and beats. Write exact dialogue with speakers.
4. Check continuity against the approved bible: knowledge, timeline, relationship, wardrobe and prop states. Flashbacks and parallel action use separate timeline branches.
5. Turn scenes into clips based on the engine's actual duration, reference and audio constraints. Keep the story intact; split at motivated cuts rather than compressing dialogue beyond a natural delivery.
6. Reserve time for reactions, movement and breathing. Read dialogue aloud or measure a temp recording before fixing durations.

## 30-second episode excerpt (illustrative)
| Scene | Time | Beat | State change |
|---|---|---|---|
| EP01-S01 | 0–10 s | Mina inspects the lantern; Jules arrives | learns a part is missing |
| EP01-S02 | 10–20 s | Jules discovers a key on the bench | key moves to Jules |
| EP01-S03 | 20–30 s | they look toward the storm | decide to leave; quest remains open |

## Scene card
```yaml
scene: EP01-S01
track: MAIN
story_time: "[relative time]"
purpose: "[what changes]"
cast: ["CH01","CH02"]
location: ENV01
state_in: "[known facts]"
action: "[visible beats]"
dialogue: ["CH02: Did you find the part?"]
state_out: "[changed facts]"
duration_target_s: 10
```

## Review gate
Can each action be filmed? Does each speaker know what the dialogue assumes? Are any unresolved plot questions accidentally closed? Count planned runtime, not just prompt text. Keep working changes separate until explicitly approved.

Next: Multishot framework.


---

# AI video multishot prompting framework

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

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

Next: Camera direction.


---

# Cinematic camera direction for AI video

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

Camera movement is motivated by attention and emotion, not decoration. Specify what the audience should see and when.

## Shot vocabulary
| Shot | Best use | Direction |
|---|---|---|
| Wide / establishing | Geography | Show relationships and entrances |
| Medium two-shot | Exchange | Keep both speakers and blocking clear |
| Over-the-shoulder | Conversation | Preserve eyelines and axis |
| Close-up | Reaction | Isolate emotion or revelation |
| Insert | Evidence / object | Show the exact story-relevant detail |
| Tracking | Movement | Follow the subject through known space |

## Move vocabulary
Static for tension or clarity; dolly in for emphasis; dolly out to reveal context; pan to follow lateral action; tilt to reveal vertical detail; restrained handheld for immediacy. Specify one primary move per shot unless a more elaborate move is genuinely required. A zoom is not the same as a physical dolly.

## Composition and editing
- Establish left/right screen positions and the 180-degree axis. Match eyelines and movement direction across cuts.
- Protect face, hands and key props from crop. A centered 9:16 crop of a 16:9 master retains about 31.6% of the original width; use guides and review every important shot. Native vertical composition may work better.
- Use motivated cutaways, reaction shots and inserts; don't force constant movement or excessive camera shake.
- Lens language can guide perspective, but generated focal length and depth of field are not guaranteed to simulate optics exactly.

## Prompt pattern
```text
[shot size], [camera height/angle], [framing and screen positions],
[one motivated camera move], [subject movement], [focus target],
[lighting], [cut or hold].
```

Example: eye-level medium two-shot, Mina frame left and Jules frame right, static camera with subtle depth, Mina looks to Jules, lantern remains visible between them; warm practical light, cut to the object only after the glance.

## Review gate
Check legibility, motion motivation, eyeline, focal subject and crop. If the camera movement changes identity or spatial layout, simplify the shot; do not accept drift as a camera effect.

Next: Dialogue framework.


---

# AI dialogue and voice continuity

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

Dialogue is a performance, not a paragraph. Write what each character says, how it is delivered and how the non-speaking character reacts.

## Method
- Keep a voice record for each recurring character: language, accent, timbre, pitch, tempo, register and emotional baseline. Use authorized voice references only if supported.
- Attribute exact lines to stable character IDs. Specify speaker order. Avoid overlapping speech unless necessary and supported.
- Time a spoken read, including breaths, reaction beats and pauses. Split long exchanges across clips rather than asking a model to rush.
- Describe facial action and gaze naturally: the listener reacts without silently mouthing the line. Don't request exact voice cloning from unavailable features.
- For engines without native audio, export the dialogue list for recording/dubbing and lip-sync where appropriate. Check the actual playback before accepting.
- Keep background ambience and sound effects separate from optional music; default to no background music in dialogue generation. Add subtitles in editing from the actual final audio.

## Voice and dialogue record
```yaml
voice:
  character: CH01
  language: en
  accent: "[approved description]"
  timbre: "[description]"
  pace: "[description]"
  reference: "[authorized file or none]"
dialogue:
  - speaker: CH02
    line: "Did you find the part?"
    emotion: anxious, restrained
  - speaker: CH01
    line: "Not yet."
    emotion: disappointed, focused
```

## Sound prompt
One speaker at a time, exact lines in English, natural conversational pacing. Jules addresses Mina; Mina looks up before answering. Listener stays silent and reacts naturally. Quiet room tone, footsteps and subtle tool sounds. No music or automatic captions.

## Review gate
Confirm actual words, speaker identity, intelligibility, natural pacing, lip synchronization where relevant, and unwanted sounds. If generating subtitles, label script-based timings provisional until aligned to the finished video.

Next: Engine selection.


---

# Choosing an AI video generation engine

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

Select the engine by the needs of a scene, not by a universal ranking. Model names, features, prices and access can change; a feature on a provider website is not necessarily available through every API or platform.

## Decision table
| Need | Recommended workflow when supported |
|---|---|
| Several recurring characters and a specific location | Multiple image/asset references |
| Faithful first composition | Image-to-video with a narrative start frame |
| Specific final composition | Start/end frames for a compatible continuous shot |
| No established character identity | Text-to-video |
| Multiple editorial cuts in one clip | Native multishot, otherwise separate clips |
| Spoken dialogue | Native audio if verified, otherwise postproduction |
| Long or complex action | Short clips joined in editing |

## Verify before spending
Record exact model and variant, platform/API, date of verification, mode, allowed reference types and counts, duration/resolution/ratio, audio support, price shown to the member, and rights/limitations. Confirm the actual integration, not just a marketing announcement. HappyWan, Kling, Seedance, Veo, Vidu and other families may be candidates; this guide intentionally makes no current capability or price promises.

## Test protocol
Use the same approved scene, references, duration and resolution where comparable. Document any necessary adaptation. Define success criteria in advance: identity, spatial continuity, acting, camera, dialogue, artifacts, time to delivery and total cost. Record all attempts, including failures; do not compare only best-of outputs without disclosure.

```yaml
test_id: "[ID]"
engine_variant: "[exact]"
mode: "[mode]"
verification_source: "[documentation or observed UI]"
verified_on: "[date]"
reference_manifest: "[file]"
settings: "[duration, ratio, resolution, audio]"
estimated_cost: "[currency or credits]"
observed_result: "[not tested until run]"
decision: "[accept/reject and why]"
```

## Budget gate
Estimate cost for the whole episode including a realistic retry allowance and postproduction. A low cost per attempt may not mean low cost per usable shot. Do not automatically retry uncertain submissions, and never bypass provider content checks. Obtain approval before paid calls.

Next: Production pipeline.


---

# End-to-end AI series production workflow

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

A reliable workflow separates preproduction, generation, quality assessment and final delivery. The aim is usable episodes, not just more generated clips.

## Stages
1. **Brief:** premise, audience, story, look, format, duration, budget and rights.
2. **Preproduction:** approved bible, script, shot list, continuity check, asset inventory; reuse masters, create only necessary missing variants.
3. **Scene package:** numbered references in exact import order, autonomous prompt, engine settings, state in/out and estimated cost.
4. **Generate:** only after explicit authorization; track job/result IDs and attempts, avoid duplicate submissions.
5. **Quality control:** inspect actual file for opening artifacts, identity, action, cuts, end state, audio, aspect ratio and technical integrity. Mark rejected clips and reasons. A passed prompt check is not a passed video check.
6. **Edit and finish:** select approved clips, assemble, trim unwanted frames, mix authorized audio, color match, align subtitles to final speech and export master and distribution formats.
7. **Archive:** keep approved masters, original clips, edit decisions, versioned episode recap, unresolved story threads and the next scene checkpoint. Only promote validated facts into canon.

## Folder example
```text
series/
  bible/
  assets/characters/CH01/v1/
  assets/environments/ENV01/v1/
  episodes/EP01/
    script.md
    continuity-working.md
    manifest.json
    scenes/S01/
      references/01_character.png
      references/02_character.png
      references/03_environment.png
      prompt.md
      settings.json
      qc.md
    edit/
    exports/
```
Example paths are placeholders, not included images.

## Production manifest example
```json
{
  "episode": "EP01",
  "status": "planned",
  "scenes": [
    {
      "id": "S01",
      "duration_seconds": 10,
      "assets": [],
      "prompt_status": "draft",
      "generation_status": "not_started",
      "review_status": "pending",
      "state_out": "lantern still unrepaired"
    }
  ]
}
```

## Final gate
No missing required assets. All blocking continuity issues resolved. Prompts and durations checked. Actual videos reviewed before delivery. Rights and privacy checked. Costs and failed attempts recorded. Export verified. Canon updated only with explicit approval, and next episode resumes from the right chronological branch.

Return to Series bible for the next episode.

