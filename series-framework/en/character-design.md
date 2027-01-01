# AI character design and reference sheets

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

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

Next: [Character consistency](character-consistency.md).
