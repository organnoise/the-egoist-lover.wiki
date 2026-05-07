# WiFi & Network Setup

There are two ways to connect to the device:

- **Direct connection** — connect to the WiFi network broadcast by the device itself. Simple and always available, but while you're connected to it your phone or laptop won't have internet access.
- **Shared network** — add your existing WiFi credentials to the device so it joins your local network. You can then reach the interface while staying connected to the internet.

Both methods give you full access to the web interface. Which you use is a matter of convenience.

---

## Option 1 — Direct connection

The device always creates its own WiFi access point called **TheEgoistLover**. This is available even without an internet connection or a local network. Connect to it from any phone, tablet or laptop — no password required — then open a browser and go to:

```
http://192.168.4.1
```

---

## Option 2 — Shared network

If you want to access the device over your existing WiFi without giving up your internet connection, you can add your network credentials through the dashboard.

1. Connect to **TheEgoistLover** and open the dashboard
2. Scroll to **WiFi Networks** at the bottom of the page
3. Enter your network name and password, then tap **+ Add Network**
4. Restart the device

On the next boot it will connect to your network. The IP address it gets will be printed to the serial monitor — or you can try:

```
http://the-egoist-lover.local
```

If that doesn't resolve on your network, check your router's connected devices list for the IP.

---

## Multiple networks

You can save more than one network. The device tries them in order at startup and connects to the first one that works. This is useful if the sculpture moves between venues.

![WiFi Networks card showing saved networks with remove buttons and an Add Network form](wifi-settings.png)
*Examples of networks the system has memorized and will try to connect to on boot*
