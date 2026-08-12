# **Soundpad**
## Show the sound you are playing through Soundpad.

The **Soundpad** integration displays the name of the sound currently playing in [Soundpad](https://leppsoft.com/soundpad/), so the room can see what you just played instead of only hearing it.

<br>

---

## `What do I need?`

  1. **Soundpad**, installed and running.
  2. The 🔊 **Soundpad Bridge** permission, which MagicChatbox asks for when you enable the integration.

<br>

> [!IMPORTANT]  
> This integration needs the 🔊 **Soundpad Bridge** permission. Decline it and the integration switches itself back off. You can grant it later under **Options → Privacy**.

<br>

---

## `How it works`

- MagicChatbox talks to Soundpad over its **remote control pipe** — the interface Soundpad provides for exactly this purpose. It asks Soundpad directly for its playback state and the title of the current sound.

<br>

> [!NOTE]  
> Because it uses the remote control pipe rather than reading the window, it keeps working when Soundpad is **minimised to the tray**. Earlier approaches that scraped the window title could not do this.

<br>

- Soundpad reports one of four states: **PLAYING**, **PAUSED**, **SEEKING** or **STOPPED**. Output appears while a sound is actually playing.

<br>

---

## `Settings`

  1. **Soundpad location** — the path to your Soundpad installation, if it is not found automatically.
  2. **Prefix icon** — show a 🎶 in front of the sound name. On by default.

<br>

- The output is simply the sound title in quotes, with the icon if enabled:

<br>

`🎶 'airhorn.mp3'`

<br>

---

## `Nothing is showing`

- Work through these in order.

  1. **Is Soundpad running?** The integration has nothing to read otherwise.
  2. **Is a sound actually playing?** Nothing is printed when playback is stopped.
  3. **Was the permission granted?** Check **Options → Privacy** for the 🔊 Soundpad Bridge entry.
  4. **Is the install path right?** Set **Soundpad location** manually if auto-detection failed.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
