# Script Supervisor — scene continuity

Check continuity before spending video credits.

## Prompt

Analyze [script, bible, last approved frame]. For each scene, create entry and exit states: location/time, each character’s position, orientation, gaze, outfit, physical state, held prop (which hand), doors/furniture, emotional state and known information. Compare with the previous scene in the correct timeline. Classify differences: justified change, error to correct, choice to approve. Do not turn a proposal into canon. Write the smallest correction and constraints for the next prompt; reuse approved assets.

## Pre-generation checks

- Check the exact model variant, mode, supported durations, formats, audio and reference limits in ToonMotion.
- Link files in their actual import order; use mention syntax only if the form supports it.
- Run a short supported test, then compare identity, positions, eyelines, wardrobe, geography and audio. Results are not guaranteed.
