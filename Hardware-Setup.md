# Hardware Setup

## Components

| Component | Purpose |
|---|---|
| Arduino Nano ESP32 | Main controller — runs the web interface, reads the sensor, drives the servo |
| HMMD S3KM1110 mmWave radar sensor | Detects presence and measures distance |
| Servo motor | The moving element of the sculpture |

*Photos of the components to be added.*

---

## Wiring

| Connection | Pin |
|---|---|
| Servo signal | D9 |
| mmWave sensor RX | D2 |
| mmWave sensor TX | D3 |

*Connection diagram to be added.*

---

## Status LED

The Arduino Nano ESP32 has a built-in RGB LED that shows the current system state at a glance.

| Colour | State | What it means |
|---|---|---|
| **Blue** | Idle | Waiting for someone to enter the detection zone |
| **Yellow** | Zone Check | Presence detected — confirming distance before choosing an animation |
| **Green** | Animating | An animation is currently playing |
| **Cyan** | Cooldown | Animation finished — pausing before scanning again |
| **White** | Retrigger | Person is still present after cooldown — waiting before replaying |
| **Magenta** | Test Mode | Manual control is active via the web interface |
| Off | Initialising | Device is starting up |

---

## Power

The Arduino is powered via USB. The servo should be powered from a stable 5V supply — powering a servo directly from the Arduino's 5V pin can cause resets under load. If the Arduino is rebooting unexpectedly during servo movement, a separate power supply for the servo is the likely fix.
