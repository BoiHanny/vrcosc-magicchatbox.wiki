# Soundpad

[Home](Home) › [All guides](Guide-Directory) › Music and audio

> **In short:** Shows the name of the sound you play in Soundpad in your chatbox, and gives you playback buttons for Soundpad inside MagicChatbox. Nothing to configure beyond one permission.

| You need | Time | Account |
|---|---|---|
| Soundpad installed and running | 2 minutes | None |

## Quick start
1. Install Soundpad and start it. MagicChatbox never starts Soundpad for you.
2. Open **Integrations** and find the **Soundpad** tile.
3. Turn the tile's switch on.
4. If the tile says **Soundpad access is off**, press **Open Privacy and safety** and allow **Soundpad Bridge**.
5. Play a sound in Soundpad.
6. Done: the tile shows **Playing** and the name, and the line appears in your chatbox.

The tile's **Desktop** and **VR** chips choose where the line appears.

## What you can do with it
- **Show what you played**: the sound's name in your chatbox, so the room sees what you just played.
- **Control Soundpad**: **Previous**, **Next**, **Play**, **Pause**, **Stop** and **Random** from the tile panel.
- **Pick the screen**: Desktop, VR or both.
- **Stay in control**: revoke **Soundpad Bridge** any time to stop MagicChatbox from reading or controlling Soundpad.

## The Soundpad panel
Open the tile to see the state: **Playing**, **Paused**, **Stopped**, **Not running** or **No sound playing**.

- **Previous** and **Next** sound
- **Play**, **Pause**, **Stop**
- **Random** plays a random Soundpad sound

If Soundpad is closed the panel says "Soundpad is not running" and "Open Soundpad on this PC to use its playback controls."

## Settings, tab by tab
<details>
<summary><b>Soundpad has no Options page</b>: the only settings are on the tile</summary>

| Setting | What it does | Default |
|---|---|---|
| Soundpad tile switch | Turns the integration on or off. | Off |
| Desktop and VR chips | Where the Soundpad line appears. | |
| Soundpad Bridge (Privacy and safety) | Lets MagicChatbox talk to Soundpad through its named pipe. If you decline or revoke it, the bridge pauses. | Not allowed until you allow it |

</details>

## What gets sent
<details>
<summary>Chatbox lines and avatar parameters</summary>

**Chatbox.** The name of the sound playing in single quotes, for example `'airhorn'`. The line can start with a 🎶 icon.

**Avatar parameters.** None. Soundpad only writes chatbox text.

**On your PC.** MagicChatbox talks to Soundpad through its named pipe (`sp_remote_control`). It reads the sound list (position, title, length) and what is playing, and can play, pause and stop sounds. It also checks whether a process named Soundpad runs. If the pipe does not take a command, it runs the already-running Soundpad with its remote-control option (`-rc`), hidden. Nothing is stored on disk.

</details>

## Recipes
<details>
<summary><b>Show your soundboard hits in the chatbox</b></summary>

1. Turn on the **Soundpad** tile and allow **Soundpad Bridge**.
2. Set the **Desktop** and **VR** chips to where you want the line.
3. Play sounds in Soundpad.
4. Done: each sound name appears as you play it.

</details>

<details>
<summary><b>Song and sound effects together</b></summary>

1. Turn on [Media link](Music-and-Media-Guide) for your music.
2. Turn on the Soundpad tile.
3. Done: the chatbox shows the song, and the effect name while you play one.

</details>

## Troubleshooting
<details>
<summary><b>Soundpad is not running</b></summary>

Open Soundpad, then try again.

</details>

<details>
<summary><b>Soundpad access is off, or the bridge paused: privacy consent revoked</b></summary>

Allow **Soundpad Bridge** in **Privacy and safety**.

</details>

<details>
<summary><b>Cannot read Soundpad. Remote control is unavailable and its window is in the tray.</b></summary>

Updating Soundpad usually fixes this.

</details>

<details>
<summary><b>Connection lost, or Soundpad rejected / did not confirm the command</b></summary>

Keep Soundpad open: MagicChatbox reconnects by itself. Try the button again.

</details>

<details>
<summary><b>Soundpad integration disabled after repeated errors</b></summary>

Turn the tile off and on again.

</details>

## Related
[Voicemod](Voicemod-Guide) · [Music and Media](Music-and-Media-Guide) · [Integrations](Integrations-Guide) · [Privacy and permissions](Privacy-and-Permissions)

---

← [Lyrics](Lyrics-Guide)  ·  **[Voicemod](Voicemod-Guide) →**
