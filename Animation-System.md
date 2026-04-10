# Animation System

## How it works

Each animation is a sequence of keyframes. A keyframe tells the servo where to move, how long to take getting there, and how long to stay. When presence is detected, the system picks a random animation from the pool assigned to that zone and plays it.

Animations are stored on the device as JSON and can be created, edited and deleted entirely through the web interface — no reflashing required.

---

## Zones

Each animation is assigned to one or more zones: **close**, **near**, **far**. When someone is detected in a zone, the system picks randomly from that zone's animations. Once all animations in a pool have played, the pool reshuffles before repeating.

An animation can belong to multiple zones. An animation with no zones assigned will never be triggered by presence detection — this is intentional for the idle animation (see below).

---

## The idle animation

One animation is designated as the **idle animation**. This plays when presence is detected but no valid zone reading comes through — for example, if someone is detected at an ambiguous distance or right at the edge of the sensor's range.

The idle animation is set in the JSON as:
```json
"idle_animation": "home"
```
where `"home"` is the name of the animation to use. The animation itself should have no zones assigned so it doesn't compete with normal zone animations.

---

## Keyframe format

Each keyframe is three numbers:

```
position, travel_ms, hold_ms
```

| Value | What it means |
|---|---|
| position | Servo angle in degrees (0–180) |
| travel_ms | Time in milliseconds to move from the previous position. 0 snaps instantly. |
| hold_ms | Time in milliseconds to hold at this position once arrived |

**Example:**
```
90, 0, 200
60, 150, 300
90, 150, 400
```
This starts at 90°, holds for 200ms, moves to 60° over 150ms, holds 300ms, then returns to 90° over 150ms and holds 400ms.

![Keyframe textarea showing three keyframes with the parsed frame list below](animation-build-test.png)

---

## Building an animation

Go to the **Animations** page and use the **Build Animation** card.

1. Give the animation a name
2. Check which zones it should play in
3. Type keyframes into the text area — one per line
4. The servo diagram updates as you type — drag the arm to set positions
5. Hit **Play** to test it on the servo in real time
6. Hit **Add to Library** when it's ready

Changes to the library are held in memory until you hit **Save & Reload** in the JSON Editor — that's when they're written to the device permanently.

![Build Animation card showing servo diagram, keyframe input, playback controls, and JSON preview](animation-build-tool.png)

---

## Editing and deleting animations

![Playing an animation from the library — progress bar shows playback](play-animation.gif)

Each card in the Animation Library has an edit button (pencil icon) and a delete button (bin icon).

- **Edit** — populates the Build Animation form with that animation's data. Saving with the same name overwrites it.
- **Delete** — removes the animation from the library. You'll be asked to confirm. Hit Save & Reload to make it permanent.

![Animation Library showing all animations with their zone tags and action buttons](animation-library.png)



---

## JSON Editor

The raw JSON for all animations is visible and editable in the JSON Editor card. This is useful for bulk edits — copying animations, reordering, or changing zone assignments across multiple animations at once. The format is standard JSON and the editor will warn you if there are syntax errors before saving.

![JSON Editor showing the full animation JSON with idle_animation key and Save & Reload button](animation-json-editor.png)
