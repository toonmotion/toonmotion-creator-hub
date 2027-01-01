# World building and environment continuity

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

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

Next: [Episode writing](episode-writing.md).
