# OBS Guide

Show your OBS recording or streaming status in the chatbox, and let reactions control OBS.

![The OBS page](images/app/int-obs-page.webp)

## What it does

- Puts a short OBS line in your chatbox: that you are live, that you are recording, the scene name and a timer.
- Lets a reaction control OBS, for example switch scenes or mute a microphone. You can turn this off.
- Has a **Live captions and OBS** button for showing your words on stream using Window Capture. Captions do not need an OBS password.

## Set it up

1. Open OBS Studio. OBS has a built-in WebSocket server. Open its **WebSocket Server Settings** and turn the server on.
2. Note the **Server Port** and the password shown there.
3. In MagicChatbox, open **Integrations** and open the **OBS** page.
4. Turn on **OBS Studio on or off**.
5. If it says "OBS Studio is not allowed", allow OBS Studio in **Privacy and safety**.
6. Under **Password**, paste the password from OBS and press **Save password**. It is saved encrypted on this PC.
7. Press **Check connection**.
8. The status should read **Connected** with "OBS connected". It also shows the current **Scene**.

If OBS runs on the same PC and uses the default port, you do not need to change anything else.

## Settings

![Options, OBS](images/app/set-obs.webp)

| Setting | What it does | Default |
|---|---|---|
| OBS Studio on or off | Master switch. It also controls the tile. Off means nothing from OBS reaches the chatbox. | Off |
| Live captions and OBS | Opens the captions tools. | |
| Where OBS is | The address of the PC running OBS. Leave it alone unless OBS runs on another PC. | `127.0.0.1` |
| Password | Your OBS WebSocket password. Use **Paste** and **Save password**. | None |
| Clear saved password… | Removes the saved password from this PC only. Your OBS options stay. | |
| Check connection | Tests the connection to OBS. | |
| Let a reaction control OBS | Off means reactions can read OBS but never change it. | On |
| The port OBS listens on | The number beside Server Port in OBS WebSocket Server Settings (1 to 65535). Under **Advanced**. | 4455 |
| How often to ask OBS for its numbers | Milliseconds between checks (500 to 10000). Under **Advanced**. | 2000 |
| Only say something while recording or streaming | Turn off to show the scene even when OBS is idle. | On |
| Say when I am live | Shows 🔴 Live while OBS is streaming. | On |
| Say when I am recording | Shows ⏺ REC while recording, and Paused when you pause. | On |
| Put the scene name in the chatbox | The scene is dropped first when the line runs out of room. | On |
| Show how long it has been running | Shows the stream timer when live, otherwise the recording timer. | Off |
| Reset OBS… | Restores the nine OBS preferences and all three OBS routes to defaults. The saved password and the tile's OBS switch are kept. | |

The **Advanced** section opens by itself when the port or the check interval is not the default.

## What gets sent

**Chatbox.** The line can contain `🔴 Live`, `⏺ REC`, `Paused`, the scene name and a timer, depending on your switches.

**To OBS.** MagicChatbox connects to `ws://` followed by your host and port, for example `ws://127.0.0.1:4455`. It sends the login answer (never your password itself) and, when **Let a reaction control OBS** is on and a reaction fires, control requests such as switching scenes, starting or stopping recording or streaming, pausing recording, saving the replay buffer, the virtual camera, muting inputs and the studio-mode transition.

OBS Studio needs your permission in **Privacy and safety** before MagicChatbox reads or controls it.

## Tips

- Turn off **Let a reaction control OBS** if you only want the chatbox line.
- Chatbox too crowded? Turn off **Put the scene name in the chatbox**.
- Using OBS on a second PC? Put its address in **Where OBS is**, and use the port from that OBS.

## Troubleshooting

| What you see | What to do |
|---|---|
| Access off, "OBS Studio is not allowed" | Allow OBS Studio in Privacy and safety. |
| Not connected, "Check the OBS WebSocket server settings." | Make sure OBS is open and its WebSocket server is on. Check the port and password. |
| "Could not reach OBS. Check that OBS is open and its WebSocket server is on." | Same as above. |
| OBS refused | OBS refused the request, and the state is unchanged. Check the password and try again. |
| Unavailable, "Check OBS and its WebSocket settings." | Check OBS, then press **Check connection**. |
| The line is empty | **Only say something while recording or streaming** is on and OBS is idle. Start recording or turn that switch off. |

Next: [Discord Guide](Discord-Guide), [Twitch Guide](Twitch-Guide), [TikTok Live Guide](TikTok-Live-Guide).
