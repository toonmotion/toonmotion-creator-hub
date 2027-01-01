# How to maintain AI character consistency

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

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

Next: [World building](world-building.md).
