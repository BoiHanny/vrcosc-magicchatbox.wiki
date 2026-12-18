> [!NOTE]
> This page is for the **Classic app (0.9.x)**. Using MagicChatbox 1.1? See the [new app guides](Home).

# **Tracker Battery**
## Know your trackers are dying before they die.

**Tracker Battery** shows the battery level of your VR hardware — controllers, headset and full-body trackers — in the chatbox. In full body, a tracker dying mid-session is the difference between carrying on and recalibrating everything, so seeing it coming matters.

<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-tracker-battery.png" alt="The Tracker battery manager in Options" width="900" />

<sub>The Tracker battery manager in Options.</sub>

<details>
<summary><b>See the rest of this section</b></summary>
<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-tracker-battery-2.png" alt="The Tracker battery manager in Options (continued)" width="900" />

</details>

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
| `{status}` | Your wording for on or off |
| `{low}` | Your low-battery warning tag |
| `{kind}` | Headset, controller or tracker |
| `{model}` | The model name SteamVR reports |
| `{serial}` | The device's serial number |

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

  1. **List the devices by** — **As detected**, **Name (A-Z)**, **Battery low to high**, **Battery high to low**, or **Type, then name**.
  2. **Take turns when they will not all fit** — cycle through devices across successive updates instead of cutting the list off, with **Swap over every [N] seconds**.
  3. **Most devices to name at once**.
  4. **Longest one device may be, in characters** — `0` means no limit.

<br>

> [!TIP]  
> **Battery low to high** puts whatever is about to die first in the line — which is exactly what you want to see, and what survives if the line gets trimmed.

<br>

---

## `Per-device settings`

- Every device MagicChatbox has seen gets its own card, and the settings there override the global ones:

<br>

  1. **Icon** and **Call it** — your own icon and name. The original model name stays visible underneath so you can tell them apart.
  2. **Include this one** — leave a device out entirely.
  3. **Only when it is low** — a device that stays quiet until it needs attention.
  4. **Its own low point** — a different threshold for this device.

<br>

> [!TIP]  
> Set your controllers to **Only when it is low**. They charge often and you rarely need to see them — but you very much want to know before one dies mid-session.

<br>

- Three buttons sit at the top of the section: **Look for devices** to rescan now, **Start the wording over** to reset the templates, and **Forget my devices** to clear the saved list and start fresh.

<br>

> [!NOTE]  
> Devices are remembered by serial number, so your custom names and icons survive reconnects and reboots. Base stations are deliberately ignored. Anything that does not report a battery at all is shown as 100%.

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
