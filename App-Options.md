> [!NOTE]
> This page is for the **Classic app (0.9.x)**. Using MagicChatbox 1.1? See the [new app guides](Home).

# **App options**
## Where the text is sent, how the app behaves, and what wraps every line.

**App options** holds everything that is not tied to a single integration — where MagicChatbox sends OSC, how the window and tray behave, and the separators and prefixes applied to every chatbox line.

<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-app-options.png" alt="The App options section" width="900" />

<sub>The App options section.</sub>

<details>
<summary><b>See the rest of this section</b></summary>
<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-app-options-2.png" alt="The App options section (continued)" width="900" />

</details>

<br>

---

## `Window and tray`

  1. **Start hidden in the tray** — launch straight to the tray, with no window.
  2. **Keep running when you close the window** — the X button hides the app instead of quitting it.
  3. **Hide to the tray when you minimise**.
  4. **Show tray notifications while you are in another window**.
  5. **Remind me that MagicChatbox is still running** — a periodic nudge, so you do not forget it is on.
  6. **Open the tray menu with Alt+X** — a global hotkey for the tray menu.
  7. **Keep the window in front of other windows**.

<br>

> [!TIP]  
> If MagicChatbox "will not start", it is usually already running with the first two settings on. Check the tray next to your clock.

<br>

---

## `Where the text is sent`

- This is the part that matters most. If nothing appears in VRChat, it is almost always here or in VRChat's own OSC toggle.

<br>

  1. **Address** — where to send. Default `127.0.0.1`, your own machine.
  2. **Port** — the port VRChat listens on. Default **9000**.
  3. **Let MagicChatbox mute and unmute your VRChat microphone** — on by default. This is what lets text-to-speech open your mic while it speaks.

<br>

> [!IMPORTANT]  
> OSC must also be enabled **inside VRChat**: press <kbd>R</kbd>, go to **Options → OSC**, and switch it on. Nothing MagicChatbox sends will appear until you do.

<br>

> [!NOTE]  
> **Address** is the field you change for a Quest — set it to your headset's IP. See [Standalone](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Standalone).

<br>

### Sending to more than one place

- MagicChatbox can mirror everything to two more destinations, for other OSC applications or another machine.

<br>

  1. **Send the same text somewhere else as well** — off by default. Has its own **Address** and **Port**, default `127.0.0.1:9002`, and its own **Mute and unmute the microphone here too**.
  2. **And to a third place** — off by default. Default `127.0.0.1:9003`, with the same per-destination microphone option.

<br>

---

## `Every chatbox line`

- These apply to the whole line, after all the integrations have had their say.

<br>

  1. **How often the chatbox updates** — between **0.7** and **10** seconds. Default **1**.
  2. **Put each integration on its own line** — use line breaks instead of a separator.
  3. **Text between integrations** — the separator. Default ` ┆ `.
  4. **Text before every line** — a prefix.
  5. **Text after every line** — a suffix.

<br>

- A live preview beside these shows exactly what the wrapping looks like.

<br>

> [!CAUTION]  
> The prefix, suffix and separators all come out of your **144 characters**. A three-character separator with six integrations enabled costs you fifteen characters before any of them has said anything.

<br>

---

## `Other`

  1. **Treat the Oculus software as "in VR" (experimental)** — helps MagicChatbox notice VR mode on some Oculus setups.
  2. **Mute and unmute VRChat with the V key**.
  3. **Look for a newer version at startup (recommended)** — on by default.
  4. **Include test versions** — opt into pre-release builds.

<br>

---

## `Buttons at the bottom`

  | Button | What it does |
  | ------------- | ------------- |
  | **Go back to {version}** | Roll back to your previous version after a bad update. |
  | **Install from a ZIP file** | Update by hand from a ZIP you downloaded. |
  | **Reset Status** | Clear your saved status messages. |
  | **Open config folder** | Opens `%AppData%\Vrcosc-MagicChatbox`. |
  | **Open log folder** | Opens `%LocalAppData%\Vrcosc-MagicChatbox\logs`. |

<br>

> [!TIP]  
> Backing up the config folder backs up everything except connected accounts — those are encrypted to your Windows user and have to be reconnected on another machine.

<br>

---

## `Where units are set`

- There is **no global temperature unit.** Each integration that shows a temperature carries its own scale, because you may well want different ones in different places:

<br>

  1. **[Component Stats](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Component-Stats)** — five scales, individually toggleable, which can rotate.
  2. **[Weather](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Weather)** — its own **Temperature in** picker, plus a second scale in brackets.

<br>

---

## `VR and Desktop modes`

- Every integration can be enabled separately for VR and for desktop, using the two chips on its tile in the Integrations tab.

<br>

> [!NOTE]  
> This is why an integration can work on desktop but appear to do nothing in VR, or the reverse. If something is missing in one mode only, check its chips before anything else.

<br>

---

## `Integration order`

- **Reorder integrations** on the Integrations tab sets the order segments are printed in the line.

<br>

> [!IMPORTANT]  
> Reordering does **not** change which integration gets dropped when the line is too long. That order is fixed — see [Reading the Integrations page](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Reading-the-Integrations-page).

<br>

> [!NOTE]  
> Lyrics does not appear in that list. It has no independent position — it follows whichever music integration is playing, so it is anchored automatically.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
