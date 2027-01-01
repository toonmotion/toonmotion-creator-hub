# Choosing an AI video generation engine

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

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

Next: [Production pipeline](production-pipeline.md).
