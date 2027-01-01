# AI dialogue and voice continuity

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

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

Next: [Engine selection](engine-selection.md).
