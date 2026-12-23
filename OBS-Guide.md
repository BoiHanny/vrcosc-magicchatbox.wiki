# OBS

[Home](Home) › [All guides](Guide-Directory) › Voice and streaming

> **In short:** Shows your OBS streaming or recording status (live, REC, scene, timer) in the VRChat chatbox, and lets reactions control OBS (switch scenes, mute a mic, start recording). It talks to OBS Studio's built-in WebSocket server.

| You need | Time | Account |
|---|---|---|
| OBS Studio with its WebSocket server on | 5 minutes | None ([see Accounts and keys](Accounts-and-Keys-Guide#obs)) |

![The OBS page](images/app/int-obs-page.webp)

**Known issue:** on the OBS settings page some titles sit above the wrong card. The switches do what their own text says. The settings for a caption text file or caption web page do not show. Capture the caption window in OBS instead.

## Put your voice on stream

For captions alone, choose the floating caption window under **Live speech** and add it as a **Window Capture** source in OBS. You can try this without connecting the OBS controls. [Choose a theme and test the result](Voice-and-AI-Guide#choose-a-look-for-obs).

[![Caption appearance with a preview of the translated line](images/app/captions-appearance.png)](images/app/captions-appearance.png)

## Quick start
1. In OBS Studio open **WebSocket Server Settings** and turn the server on. Note the **Server Port** and password.
2. In MagicChatbox open **Integrations**, then the **OBS** page, and turn on **OBS Studio on or off**.
3. If it says "OBS Studio is not allowed", allow OBS Studio in **Privacy and safety**.
4. Paste the OBS password into **Password** and press **Save password** (saved encrypted on this PC).
5. Press **Check connection**.
6. Done: status reads **Connected** ("OBS connected") and shows the current **Scene**. Start recording and the chatbox shows `⏺ REC`.

Same PC and default port? Nothing else to change.

## What you can do with it
- **Live marker:** `🔴 Live` while streaming.
- **Recording marker:** `⏺ REC`, and `Paused` when paused.
- **Scene name** in the line (dropped first when space runs out).
- **Timer:** stream time when live, otherwise recording time.
- **Reactions control OBS:** scenes, start/stop recording or streaming, pause, replay buffer, virtual camera, muting inputs, studio-mode transition.
- **Read-only mode:** turn off reaction control and OBS is never changed.
- **OBS on another PC** with its address and port.
- **Live captions** for stream, with the caption window (Window Capture, no OBS password needed).

## Settings
One page, no tabs.

<details>
<summary><b>The OBS page</b>: connection, control and what the line says</summary>

[![OBS settings in MagicChatbox](images/app/settings-obs.png)](images/app/settings-obs.png)

| Setting | What it does | Default |
|---|---|---|
| OBS Studio on or off | Master switch, also the tile. Off means nothing from OBS reaches the chatbox. | Off |
| Where OBS is | Address of the PC running OBS. Leave it unless OBS is on another PC. | `127.0.0.1` |
| Password | Your OBS WebSocket password. **Paste**, then **Save password**. | None |
| Clear saved password… | Removes the saved password from this PC only. | |
| Check connection | Tests the connection. | |
| Let a reaction control OBS | Off means reactions can read OBS but never change it. | On |
| The port OBS listens on | Number beside Server Port in OBS (1 to 65535). Under **Advanced**. | 4455 |
| How often to ask OBS for its numbers | Milliseconds between checks (500 to 10000). Under **Advanced**. | 2000 |
| Only say something while recording or streaming | Turn off to show the scene even when idle. | On |
| Say when I am live | Shows 🔴 Live while streaming. | On |
| Say when I am recording | Shows ⏺ REC, and Paused when paused. | On |
| Put the scene name in the chatbox | Dropped first when the line runs out of room. | On |
| Show how long it has been running | Timer: stream when live, otherwise recording. | Off |
| Reset OBS… | Restores the nine OBS preferences and three OBS routes. Saved password and the tile switch are kept. | |

**Advanced** opens by itself when the port or check interval is not the default.

</details>

With OBS Studio Mode on, a scene switch waits in preview.

## What gets sent
<details>
<summary>Chatbox line and what goes to OBS</summary>

**Chatbox.** `🔴 Live`, `⏺ REC`, `Paused`, the scene name and a timer, depending on your switches.

**To OBS.** MagicChatbox connects to `ws://` plus your host and port, e.g. `ws://127.0.0.1:4455`. It sends the login answer (never your password itself) and, when **Let a reaction control OBS** is on and a reaction fires, control requests: switching scenes, starting or stopping recording or streaming, pausing recording, saving the replay buffer, the virtual camera, muting inputs and the studio-mode transition. The link is a plain WebSocket and is not encrypted.

OBS Studio needs your permission in **Privacy and safety** before MagicChatbox reads or controls it.

</details>

## Recipes

<details>
<summary><b>Switch OBS scene when you enter a new world</b></summary>

1. Leave **Let a reaction control OBS** on.
2. In [Reactions](Reactions-Guide) pick a trigger (for example the world changing) and the OBS scene action.
3. Use **Try** in the editor, then test in VRChat.

</details>

<details>
<summary><b>Chatbox "I'm live" notice only</b></summary>

1. Turn **Let a reaction control OBS** off so nothing is ever changed.
2. Keep **Say when I am live** on and turn off **Put the scene name in the chatbox**.

</details>

<details>
<summary><b>Stream chat and live status together</b></summary>

1. Set up [Twitch](Twitch-Guide) so the chatbox shows viewers.
2. Here, turn on **Show how long it has been running** for a stream timer.

</details>

## Troubleshooting

<details>
<summary><b>"OBS Studio is not allowed"</b></summary>

Allow OBS Studio in Privacy and safety.

</details>

<details>
<summary><b>Not connected / "Could not reach OBS"</b></summary>

Make sure OBS is open and its WebSocket server is on. Check the port and password, then press **Check connection**.

</details>

<details>
<summary><b>OBS refused</b></summary>

OBS refused the request and nothing changed. Check the password and try again.

</details>

<details>
<summary><b>The line is empty</b></summary>

**Only say something while recording or streaming** is on and OBS is idle. Start recording or turn that switch off.

</details>

## Related
[Discord](Discord-Guide) · [Twitch](Twitch-Guide) · [TikTok Live](TikTok-Live-Guide) · [Reactions](Reactions-Guide) · [Voice and AI](Voice-and-AI-Guide) · [Privacy and permissions](Privacy-and-Permissions) · [Accounts and keys](Accounts-and-Keys-Guide#obs)

---

← [Voice & AI](Voice-and-AI-Guide)  ·  **[Twitch](Twitch-Guide) →**
