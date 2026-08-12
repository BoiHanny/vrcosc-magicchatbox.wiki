# **Discord**
## Show your voice channel, who is talking, and set your Discord status from VRChat.

The **Discord** integration does two separate things: it puts your voice channel state into the VRChat chatbox, and it can set your Discord Rich Presence from what MagicChatbox knows about VRChat.

<br>

---

## `What do I need?`

  1. The **Discord desktop app**, running and logged in.
  2. Nothing else — MagicChatbox talks to the local Discord client.

<br>

> [!NOTE]  
> This connects to the Discord app on your PC, not to Discord's servers on your behalf. If Discord is closed, there is nothing to read.

<br>

---

## `How do I connect it?`

  1. Enable **Discord** on the **Integrations** tab.
  2. Click **Connect** and approve the request in Discord.

<br>

- **Auto-connect on startup** is off by default. Turn it on to reconnect automatically each time.

<br>

---

## `Voice channel output`

- The chatbox line is built from a template.

<br>

**Default:** `🔊 {channel} ({count}) | 🎙️ {speaking}`

<br>

| Placeholder | What it becomes |
| ------------- | ------------- |
| `{channel}` | Voice channel name |
| `{count}` | How many people are in it |
| `{speaking}` | Who is currently talking |
| `{mute_state}` / `{mute_emoji}` | Your mute and deafen state |
| `{voice_state}` | Combined voice state |
| `{speaking_count}` | Number of people speaking |

<br>

  1. **Empty speaking text** — shown when nobody is talking. Default `Quiet...`.
  2. **Not in VC text** — shown when you are not in a voice channel. Empty by default, which hides the integration entirely.
  3. **Max speaking users to show** — cap the name list. Default **2**.
  4. **Show user count only** — replace names with a count.
  5. **Hide self from speakers** — leave your own name out of the talking list.

<br>

---

## `Mute and deafen`

  1. **Show mute/deafen emoji** — on by default.
  2. **Mute emoji** — default `ᵐᵘᵗᵉᵈ`.
  3. **Deafen emoji** — default `ᵈᵉᵃᶠᵉⁿ`.

<br>

---

## `Speaker detection`

  1. **Speaker debounce** — how long a voice must settle before the display updates, in milliseconds. Default **500**.

<br>

> [!TIP]  
> Debounce is what stops the line flickering on every syllable in a busy channel. Raise it if names are changing too fast to read.

<br>

---

## `OSC output`

- Discord state can drive avatar parameters as well as the chatbox.

  1. **Send mute/deafen OSC** — off by default.
  2. **Send voice state OSC** — off by default.

<br>

- Available parameters: `DiscordInVC`, `DiscordMuted`, `DiscordDeafened`, `DiscordSpeaking` and `DiscordVCCount`.

<br>

> [!TIP]  
> `DiscordSpeaking` is the interesting one for avatar creators — a boolean that flips while you talk, which is enough to drive a mouth flap or an indicator without any extra setup.

<br>

---

## `Rich Presence`

- The reverse direction: show your VRChat activity on your Discord profile.

  1. **Enable Rich Presence** — off by default.
  2. **Details** — the first line. Default `In {world}`.
  3. **State** — the second line. Default `{count} players • {type}`.
  4. **Show elapsed** — display how long you have been in the session. On by default.
  5. **Show VR/desktop mode** — indicate which mode you are in. On by default.
  6. **Large text / image key** and **small text / image key** — the artwork and its tooltips. Defaults `VRChat` / `vrchat_logo` and `MagicChatbox` / `magicchatbox`.
  7. **Show join button** and **Join button label** — off by default, labelled `Join World`.

<br>

> [!CAUTION]  
> Rich Presence is visible to everyone who can see your Discord profile, not just people in VRChat with you. `{world}` will publish the name of the world you are in, including private ones.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
