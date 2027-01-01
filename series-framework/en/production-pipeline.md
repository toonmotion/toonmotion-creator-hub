# End-to-end AI series production workflow

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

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

Return to [Series bible](series-bible.md) for the next episode.
