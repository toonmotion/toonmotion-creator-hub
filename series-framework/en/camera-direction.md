# Cinematic camera direction for AI video

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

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

Next: [Dialogue framework](dialogue-framework.md).
