# Troubleshooting Guide

Nothing showing, or something not working? Work down this page in order. Most problems are solved in the first two sections.

## What it does

MagicChatbox shows you where a line stops on its way to VRChat. A line goes through three places:

1. **Something has to be switched on** to produce text.
2. **MagicChatbox** builds the line and shows it in the **Preview** in the Live panel.
3. **VRChat** receives it over OSC and shows it in the chatbox.

If the Preview is empty, the problem is on MagicChatbox's side. If the Preview shows your line but VRChat does not, the problem is between the two.

![The Live panel](images/app/live-panel.webp)

## Set it up

Check these in order. They are listed by how often they turn out to be the cause.

1. **Is OSC on in VRChat?** Open the Action Menu, go to **Options**, then **OSC**, and make sure **Enabled** is on. If it was already on, switch it off and on again.
2. **Is the Chatbox switch on?** The **Chatbox** switch in the header must be on. If the Live panel says **Chatbox is off**, press **Turn Chatbox on**. If it says **Sending is paused.**, press **Resume sending**.
3. **Is anything switched on?** If the Live panel says **Nothing is being sent right now**, turn on a status, an integration or a reaction.
4. **Look at the VRChat connection box** at the bottom of the Live panel (see the table below).
5. **Use the built-in test.** Open **Options**, then **VRChat connection**, open your VRChat view, and press **Send test message**. Then answer **Did the message appear in VRChat?** with **I saw it** or **I didn’t see it**.

### What the VRChat connection box says

| It says | What it means | What to do |
|---|---|---|
| **Not running** | VRChat is not running. | Start VRChat. |
| **Running, not connected** | VRChat is running, but MagicChatbox has no link yet. | Press **Connect**. If it stays stuck, turn on OSC in VRChat. |
| **Connecting** | The link is being made. | Wait a moment. |
| **Connected** | The link works. | Nothing. |
| **Lost** | The link dropped. | Press **Reconnect**, or **Try again**. |
| **Link off** | The link is switched off. | Press **Enable link**. |

If the box says **VRChat logging is off, so MagicChatbox cannot see what the game does**, turn logging on in VRChat.

If you changed the box view, it may show only a dot (**Minimal**) or nothing (**Hidden**). Change it under **Options**, **General**.

## Settings

![Options, VRChat connection: live connection checks](images/app/set-vrchat-connection.webp)

| Setting | Where | What to check |
|---|---|---|
| **VRChat is running on another device** | Options, VRChat connection | Leave it **off** for PC VRChat, including Quest Link, Air Link and Virtual Desktop. Turn it on only if you launch VRChat directly on a Quest or on another PC. |
| **Where did you launch VRChat?** | Options, VRChat connection | **On this PC** or **On Quest itself or another PC**. It must match where VRChat really runs. |
| **Fallback address** | Options, VRChat connection, Advanced | Defaults to 127.0.0.1 (this PC). Used when discovery finds nothing. If it is not a valid address, the page says **Enter a valid IP address.** |
| **Fallback output port** | Options, VRChat connection, Advanced | Defaults to 9000, which VRChat normally listens on. Use a whole number from 1024 to 65535. |
| **Reset connection settings…** | Options, VRChat connection | Restores the fallback address, output port and the microphone permission. |

> [!NOTE]
> If a saved port is outside 1024 to 65535, the page says the chatbox cannot send. Set the port again, or press **Use port 9000**.

## What gets sent

- Chat text goes to `/chatbox/input` and the typing indicator to `/chatbox/typing`.
- A chatbox message is at most 144 characters and 9 lines. An emoji uses more than one character, and text over the limit is cut. The counter in the Live panel shows how close you are.
- VRChat drops chatbox messages that arrive too quickly. If you use fast live typing, a line may be skipped.
- Microphone presses use `/input/Voice`.
- Avatar parameters use `/avatar/parameters/<name>`.

## Common problems

### Nothing appears in VRChat at all

Go through "Set it up" above. If the Preview shows your line and the test message does not arrive, the problem is the connection. Check the VRChat connection page.

### The Preview is empty

- **Nothing to send.** Turn on a status, an integration or a reaction. The Live panel says **Nothing to send yet** when the preview is empty.
- **Wrong mode.** Integrations can be set for Desktop, VR or both. The chip beside the Preview shows which mode it is for. If an integration is hidden in the current mode, the app warns you (**Warn me about hidden integrations** in **General**).
- **Needs a permission.** Some integrations need access first. Open **Options**, **Privacy and safety** and allow what the integration needs.

### I am on a Quest or another PC

1. In VRChat on that device, open **Options**, **OSC** and turn on **Enabled**. Keep a standalone headset awake.
2. In MagicChatbox, open **Options**, **VRChat connection** and turn on **VRChat is running on another device**.
3. Put both on the same home network. Avoid guest Wi-Fi and client isolation. No router port forwarding is needed. Ethernet on the PC and Wi-Fi on the headset is fine.
4. If the page says **VRChat on your other device has not been found**, check that OSC is on in VRChat, the headset is awake, and Windows treats the network as Private rather than Public. Or enter the headset's current IP address as the **Fallback address** under **Advanced**, then press **Reconnect**.
5. If other devices cannot reach MagicChatbox, use **Fix firewall access…** (it needs administrator approval) or **Open Windows Firewall**.

MagicChatbox itself still runs on your Windows PC.

### Avatar data or reactions do not work

Avatar data needs **Avatar Link** to be on and allowed in **Privacy and safety**. Avatar access is optional for the chatbox and the microphone, so the chatbox keeps working without it. Move or jump in VRChat to check fresh input. The first-run check shows **Receiving · fresh avatar parameters are reaching MagicChatbox** when it works, and **Skipped · Avatar link reading is off in your privacy choices** when it is off.

### The microphone button does nothing

Open **Options**, **VRChat connection** and check **Let MagicChatbox mute and unmute your VRChat microphone**. When it is off, the mic button, the V key and speech reading cannot change VRChat's microphone. Also check that the **Toggle VRChat mic** shortcut under **Hotkeys** is not blocked by another app.

### Away detection does not work

On the Away card, **Away detection is not running right now** means it is off. **Allow it in Options > Privacy to detect when you are away** means **AFK Sensor** is not allowed yet. **Paused while in VR** or **Waiting for VRChat** are shown while the app waits.

### A shortcut does nothing

The Hotkeys page says **Blocked by another app** when another program holds the keys. Pick other keys. For Alt+X, also check **Open the quick message with Alt+X** in **General**.

### An update will not install

See [Updates and Settings Guide](Updates-and-Settings-Guide). The most common cause is a folder that cannot be written to.

### MagicChatbox could not start

The screen explains why and gives you **Open data folder**, **Open logs** and **Try again**. Typical reasons:

- The data folder is read-only, or your account cannot change it.
- The data folder is in use by another program.
- The saved settings could not be updated to the current format. Your data was backed up first.

### A message says to close MagicChatbox (classic)

The earlier app uses the same settings, and running both at once can damage them. Close the earlier app, then start the new one.

### MagicChatbox closed by itself

At the next start you see **MagicChatbox closed unexpectedly last time**. A crash report was saved on your PC and nothing was sent anywhere. Press **Copy report** to copy it or **Open log folder** to find the file. Check a log before you share it: it can contain local file paths that show your Windows account name.

### Something in a language looks wrong

Languages other than English are machine-made and may sound awkward in places. Switch to **English** under **Options**, **General**, **Language**, then restart.

## Tips

- Use the **Preview** first. It tells you whether the problem is MagicChatbox or VRChat.
- **Send test message** is the quickest way to tell if the connection works.
- Press **Create support report** on **Options**, **Updates** to make a ZIP of diagnostics you can share.
- Use **Back up now** under **Backup and recovery** before you change a lot.

## Troubleshooting

Still stuck? Check the [FAQ Guide](FAQ-Guide), or the [Getting Started Guide](Getting-Started-Guide) from the beginning.
