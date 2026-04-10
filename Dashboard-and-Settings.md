# Dashboard & Settings

Open the web interface and you'll land on the Dashboard. The top half shows live system status. The bottom half is where you tune the behaviour.

Hit **Apply Settings** after making any changes — they take effect immediately and are saved so they survive a reboot.

---

## Navigation bar

The nav bar is visible on every page and gives you quick access to the two main system controls.

![Navigation bar cycling through its different states](navbar-states.gif)

| Control | What it does |
|---|---|
| **Pause Tracking System** | Stops presence detection so you can work on animations or adjust the servo without the system reacting to people in the space. The servo finishes its current animation first. Click **Resume Tracking System** to restart. |
| **Disable Servo** | Stops the servo from physically moving — animations still run internally so the system state is preserved. Useful for silencing the mechanism without interrupting the logic. Click **Enable Servo** to restore movement. |
| **● dot** (top right) | WebSocket connection indicator. Green means the page is live-connected to the device. Red means the connection dropped — the page will reconnect automatically. |

---

## Status panel

| Field | What it means |
|---|---|
| State | What the system is currently doing — see below |
| Presence | Whether the sensor sees someone, and their distance |
| Zone | Which zone the detected person is in |
| Animation | The name of the animation currently playing |
| Countdown | Seconds remaining in cooldown or retrigger wait |

**States:**
- **Idle** — waiting for someone to appear
- **Zone Check** — presence detected, waiting for a stable distance reading
- **Animating** — an animation is playing
- **Cooldown** — animation finished, waiting before it can trigger again
- **Retrigger** — person is still present after cooldown, waiting before playing again
- **Test Mode** — manual control mode, presence detection is paused

![Status panel showing ANIMATING state, presence YES 49cm, zone CLOSE, animation boogie](dashboard-status-panel.png)

---

## Zone Boundaries

The sensor's range is divided into three zones based on distance from the sculpture. Each zone has its own pool of animations.

| Zone | Default range |
|---|---|
| Close | 0 – 80 cm |
| Near | 80 – 125 cm |
| Far | 125 – 180 cm |

Anyone beyond the Far max is ignored entirely. Adjust these to match the physical space.

![Zone Boundaries settings card](dashboard-zone-boundaries.png)

---

## Cooldowns

How long the system waits after an animation before it can trigger again. Each zone has a separate cooldown.

- **Close / Near / Far cooldown** — waiting period after that zone's animation plays
- **Retrigger delay** — if the person is still present after cooldown, how long to wait before playing another animation
- **Zone check timeout** — if presence is detected but no valid distance reading comes through within this time, the idle animation plays instead

All values are in milliseconds.

![Cooldowns settings card](dashboard-cooldowns.png)

---

## Sensor Parameters

These are sent directly to the mmWave radar sensor. In most setups you won't need to touch these — the defaults work well and the zone boundaries are the more practical way to tune detection behaviour.

| Parameter | What it does |
|---|---|
| Min gate | Creates a blind spot directly in front of the sensor. Targets closer than this distance are ignored. Each gate is roughly 20 cm. |
| Max gate | How far the sensor looks for presence. Targets beyond this are ignored entirely. |
| Absence delay | How many seconds after someone leaves before the sensor reports them as gone. Higher values prevent flickering if someone briefly steps out of range. |

![Sensor Parameters settings card](dashboard-sensor-params.png)

---

## Servo Limits

A hard clamp on how far the servo can physically move. All animations and manual controls are restricted to this range — the servo will never move outside it regardless of what an animation asks for.

Set these to match the mechanical constraints of the sculpture. The default minimum is 40° because the mechanism doesn't function correctly below that angle.

![Servo Limits settings showing min angle of 40° and max angle of 180°](dashboard-servo-limits.png)

---

## Log

The log panel sits at the bottom of every page. It records system events in real time — state transitions, zone detections, animations playing, cooldown ticks.

Click the **LOG** bar to expand or collapse it. The number in brackets is the total message count.

![Log bar collapsed, showing message count](dashboard-log-bar.png)

When expanded, the latest messages appear at the bottom. Use the autoscroll button (↓) to keep the view pinned to the newest entry. Hit **Clear** to empty the log.

![Log panel expanded showing state and cooldown messages](dashboard-log-open.png)

![Log controls showing autoscroll and clear buttons](dashboard-log-controls.png)
