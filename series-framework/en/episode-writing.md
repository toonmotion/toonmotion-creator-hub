# Writing episodes for AI series

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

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

Next: [Multishot framework](multishot-framework.md).
