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

## Power

The Arduino is powered via USB. The servo should be powered from a stable 5V supply — powering a servo directly from the Arduino's 5V pin can cause resets under load. If the Arduino is rebooting unexpectedly during servo movement, a separate power supply for the servo is the likely fix.
