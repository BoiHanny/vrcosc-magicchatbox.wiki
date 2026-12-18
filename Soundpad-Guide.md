# Soundpad Guide

Show the sound you are playing in Soundpad in your chatbox, and control Soundpad from MagicChatbox.

## What it does

- Reads which sound Soundpad is playing and shows its name in your chatbox, so the room can see what you just played.
- Gives you playback buttons for Soundpad on its tile and panel.
- Needs no setup beyond a permission. There is nothing to configure.

## Set it up

1. Install Soundpad and start it. MagicChatbox never starts Soundpad for you.
2. Open **Integrations** and find the **Soundpad** tile.
3. Turn the tile's switch on.
4. If the tile says **Soundpad access is off**, press **Open Privacy and safety** and allow **Soundpad Bridge**. It "connects to Soundpad on this PC through its named pipe to control playback."
5. Play a sound in Soundpad. The tile shows **Playing** and the name, and the line appears in your chatbox.

Use the tile's **Desktop** and **VR** chips to choose where the line appears.

## The Soundpad panel

Open the tile to see the playback state: **Playing**, **Paused**, **Stopped**, **Not running**, or **No sound playing**. The buttons are:

- **Previous** and **Next** sound
- **Play**, **Pause** and **Stop**
- **Random**, which plays a random Soundpad sound

If Soundpad is closed, the panel says "Soundpad is not running" and "Open Soundpad on this PC to use its playback controls."

## Settings

Soundpad has no options page of its own. The only setting is the permission.

| Setting | What it does |
|---|---|
| Soundpad tile switch | Turns the integration on or off. |
| Desktop and VR chips | Choose where the Soundpad line appears. |
| Soundpad Bridge (Privacy and safety) | Lets MagicChatbox talk to Soundpad. If you decline or revoke it, the bridge pauses. |

## What gets sent

**Chatbox.** The name of the sound playing, in single quotes, for example `'airhorn'`. The line can start with a 🎶 icon.

**Avatar parameters.** None. Soundpad only writes chatbox text.

**On your PC.** MagicChatbox talks to Soundpad through its named pipe (`sp_remote_control`). It reads the sound list (position, title and length) and what is playing, and it can play, pause and stop sounds. It also checks whether a process named Soundpad is running. If the pipe does not take a command, it runs the Soundpad that is already running with its remote-control option (`-rc`), hidden. Nothing is stored on disk: the sound list and what is playing are held in memory and dropped when it stops.

## Tips

- Keep Soundpad running before you turn the tile on.
- Revoke **Soundpad Bridge** any time in **Privacy and safety** to stop MagicChatbox from reading or controlling Soundpad.
- For voice effects and a Voicemod soundboard instead, see the [Voicemod Guide](Voicemod-Guide).

## Troubleshooting

| What you see | What to do |
|---|---|
| Soundpad is not running. | Open Soundpad, then try again. |
| Soundpad access is off | Allow **Soundpad Bridge** in **Privacy and safety**. |
| Soundpad bridge paused: privacy consent revoked. | You turned the permission off. Allow it again to resume. |
| Cannot read Soundpad. Remote control is unavailable and its window is in the tray. | Updating Soundpad usually fixes this. |
| Soundpad connection lost. Reconnecting… | Keep Soundpad open. MagicChatbox reconnects by itself. |
| Soundpad rejected the command / did not confirm the command. | Try the button again. |
| Soundpad integration disabled after repeated errors. Re-enable it to retry. | Turn the tile off and on again. |
| Could not update Soundpad state. | Make sure Soundpad is running and try again. |
