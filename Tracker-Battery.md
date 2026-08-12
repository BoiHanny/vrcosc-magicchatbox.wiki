# **Tracker Battery**
## Know your trackers are dying before they die.

**Tracker Battery** shows the battery level of your VR hardware — controllers, headset and full-body trackers — in the chatbox. In full body, a tracker dying mid-session is the difference between carrying on and recalibrating everything, so seeing it coming matters.

<br>

---

## `What do I need?`

  1. **SteamVR running**, with your devices connected.
  2. The 🎮 **VR Tracker Battery** permission, which MagicChatbox asks for when you enable the integration.

<br>

> [!IMPORTANT]  
> This integration needs the 🎮 **VR Tracker Battery** permission. Decline it and the integration switches itself back off. You can grant it later under **Options → Privacy**.

<br>

---

## `Which devices to show`

  1. **Controllers** — on by default.
  2. **Headset** — on by default.
  3. **Trackers** — off by default, since not everyone runs full body.
  4. **Disconnected devices** — off by default. Turn on if you want to see devices that are powered down rather than having them silently vanish.

<br>

---

## `The template`

- Each device is rendered with a template you control.

<br>

**Default:** `{icon} {name} {batt}%`

<br>

| Placeholder | What it becomes |
| ------------- | ------------- |
| `{icon}` | The device's icon |
| `{name}` | The device name |
| `{batt}` | Battery percentage |

<br>

- Around that you can set:

  1. **Prefix** and **suffix** — text before and after the whole block.
  2. **Separator** — between devices. Default ` | `.

<br>

---

## `Text and labels`

  1. **Offline battery text** — shown when a level cannot be read. Default `N/A`.
  2. **Online text** / **Offline text** — the words used for connection state. Defaults `Online` and `Offline`.
  3. **Low tag** — appended to a device running low. Default `LOW`.

<br>

---

## `Sorting and overflow`

  1. **Sort mode** — **As detected**, **Name (A-Z)**, **Battery low to high**, or **Battery high to low**.
  2. **Rotate overflow** — when there are too many devices to fit, cycle through them across successive updates instead of cutting the list off.

<br>

> [!TIP]  
> **Battery low to high** puts whatever is about to die first in the line — which is exactly what you want to see, and what survives if the line gets trimmed.

<br>

---

## `Emergency mode`

  1. **Global emergency** — surface a device that has reached a critical level regardless of your other display settings.

<br>

> [!NOTE]  
> This is the setting that makes it safe to turn most devices off in the normal display. You keep a clean line, and still get told when something is about to go flat.

<br>

---

## `Formatting`

  1. **Compact whitespace** — squeeze out extra spacing. On by default.
  2. **Use small text** — render in small characters to save room.

<br>

---

## `Device list`

- Detected devices are remembered, so you can name them and decide individually which ones appear. Useful when "Tracker 3" means "left foot".

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
