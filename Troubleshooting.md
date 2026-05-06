# Troubleshooting

## What does the coloured light on the Arduino mean?

The built-in RGB LED shows the current system state. See the [Status LED](Hardware-Setup#status-led) section of the Hardware Setup page for a full colour reference.

---

## The web interface isn't loading

- Make sure you're connected to the **TheEgoistLover** WiFi network
- Try navigating to `http://192.168.4.1` directly rather than using a saved bookmark
- If you've added a local network, try `http://the-egoist-lover.local`
- The WebSocket status dot in the top right corner of the interface turns green when connected and red when the connection is lost — if it's red, the page loaded but the device isn't responding

---

## The sensor isn't detecting anyone / detecting from too far away

Adjust **Min gate** and **Max gate** in the Sensor Parameters section of the Dashboard.

- Max gate controls how far the sensor looks. Lower it if it's picking up people who are too far away.
- Min gate creates a blind spot right in front of the sensor. Raise it if it's triggering from something stationary nearby (furniture, walls).

Each gate is roughly 20 cm. Changes take effect immediately after hitting Apply Settings.

---

## Animations are triggering too often / not often enough

- Adjust the **cooldown** values for each zone — higher values mean longer waits between triggers
- Adjust **Retrigger delay** — this controls how long to wait before playing again if the person is still present after cooldown
- Adjust the **zone boundaries** to change what counts as close, near and far

---

## The servo isn't moving

- Check that **Disable Servo** is not active in the nav bar (it turns red when muted)
- Check that the servo is wired to D9 and powered correctly
- Use the servo drag widget on the Animations page to test manual movement — if it moves there but not during animations, the issue is likely in the animation keyframes or zone assignments

---

## The system keeps playing the idle animation instead of zone animations

This happens when the sensor detects presence but can't get a stable distance reading within the Zone Check Timeout period. Try:

- Increasing **Zone check timeout** to give it more time
- Checking that the person is within the zone boundaries (someone just outside Far max will trigger presence but won't get a zone)
- Lowering **Max gate** to reduce the sensor's range to match your zone boundaries more closely

---

## Settings aren't persisting after reboot

Settings are saved automatically when you hit **Apply Settings**. If they're not sticking, try applying them again and checking the log panel (bottom of the page) for any error messages.
