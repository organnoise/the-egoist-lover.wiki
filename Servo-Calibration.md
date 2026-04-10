# Servo Calibration

## Servo limits

Before running animations, set the **min and max angle** on the Dashboard to match what the sculpture can physically do. Any animation keyframe or manual movement outside this range will be clamped to the limit automatically — the servo won't try to go beyond it.

The default minimum is **40°** because the mechanism doesn't function correctly below that angle. Adjust to suit your specific build.

![Servo Limits settings showing min angle of 40° and max angle of 180°](dashboard-servo-limits.png)

---

## Testing servo movement

To move the servo manually without triggering animations:

1. Go to the **Animations** page
2. The servo diagram at the top of the Build Animation card is a live control — drag the arm to move the servo in real time
3. You can also type an angle directly into the number field below the diagram

This automatically pauses presence detection while you're using it. Hit **Resume Tracking System** in the nav bar when you're done.

---

## Testing an animation

To test an animation without waiting for someone to walk into the sensor:

1. Find the animation in the library and hit the play button on its card
2. The servo runs the animation immediately
3. A progress bar on the card shows playback progress

Use the **Build Animation** card to test animations you're still working on — the Play, Pause, Stop and Loop buttons let you run through it as many times as you need.

---

## Checking servo limits visually

The servo diagram shows the permitted range as an orange shaded zone. Areas outside the min/max limits are highlighted — if you try to drag into them, the arm stops at the boundary.

![Servo widget showing orange restricted zone on the left where min angle is set to 40°](servo-widget-restricted-zone.png)

In the example above, the minimum angle is set to 40°. The orange wedge covers 0°–40° — the arm cannot be dragged into that area and no animation will move the servo there.

If min is 0° and max is 180° (full range, no restriction), no orange zone appears.
