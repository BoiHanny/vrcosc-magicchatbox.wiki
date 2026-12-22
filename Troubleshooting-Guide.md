# Troubleshooting

[Home](Home) › [All guides](Guide-Directory) › Help

> **In short:** Look at the **Preview** in the Live panel. Preview empty: the problem is on MagicChatbox's side, switch something on. Preview shows your line but VRChat does not: the problem is the link, so check OSC in VRChat and the **VRChat connection** box.

| You need | Time | Account |
|---|---|---|
| The app open and VRChat running | 2 to 5 minutes | None |

[![The Live panel on the right shows the chatbox preview, status set, Away and voice controls.](images/app/composer-simple.png)](images/app/composer-simple.png)

## Quick start
1. **VRChat**: Action Menu, **Options**, **OSC**, **Enabled** is on. Already on? Switch it off and on again.
2. **Header**: the **Chatbox** switch is on. If the Live panel says **Chatbox is off**, press **Turn Chatbox on**. If it says **Sending is paused.**, press **Resume sending**.
3. **Live panel**: if it says **Nothing is being sent right now**, switch on a status, an integration or a reaction.
4. **Connection box** at the bottom of the Live panel: read the table below and press the button it offers.
5. **Options**, **VRChat connection**, **Setup guide**: press **Send test message**, then answer **Did the message appear in VRChat?** with **I saw it** or **I didn't see it**.
6. Done: the test message shows above your head.

### What the VRChat connection box says

| It says | What it means | What to do |
|---|---|---|
| **Not running** | VRChat is not running. | Start VRChat. |
| **Running, not connected** | VRChat runs but there is no link yet. | Press **Connect**. If stuck, turn on OSC in VRChat. |
| **Connecting** | The link is being made. | Wait a moment. |
| **Connected** | The link works. | Nothing. |
| **Lost** | The link dropped. | Press **Reconnect** or **Try again**. |
| **Link off** | The link is switched off. | Press **Enable link**. |

## What you can do with it
- **Find where a line stops**: switched on, built (Preview), received (VRChat).
- **Test the link** with **Send test message**, without waiting for an integration.
- **Fix a Quest or second-PC link** with **VRChat is running on another device** and the fallback address.
- **Make a support report** (**Options**, **Updates**, **Create support report**) to share with a developer.
- **Undo a bad change** with **Back up now** and **Restore** ([Backup and recovery](Updates-and-Settings-Guide#backup-and-recovery)).

## Settings, tab by tab

<details>
<summary><b>VRChat connection</b>: the settings that decide whether text arrives</summary>

![Options, VRChat connection](images/app/t-vrchat-connection.webp)

| Setting | What it does | Default |
|---|---|---|
| **VRChat is running on another device** | Leave off for PC VRChat, including Quest Link, Air Link, Virtual Desktop and Steam Link. Turn on only if you launch VRChat directly on a Quest or on another PC. | Off |
| **Where did you launch VRChat?** (in the **Setup guide**) | **On this PC** or **On Quest itself or another PC**. Must match where VRChat really runs. | Matches the switch above |
| **Fallback address** (Advanced) | Used when discovery finds nothing. If it is not valid the page says **Enter a valid IP address.** | 127.0.0.1 |
| **Fallback output port** (Advanced) | The port VRChat listens on. Whole number from 1024 to 65535. A port outside that range stops sending: use **Use port 9000**. | 9000 |
| **Let MagicChatbox mute and unmute your VRChat microphone** | When off, the mic button, V key and speech reading cannot change VRChat's microphone. | On |
| **Reset connection settings…** | Restores the fallback address, output port and microphone permission. | n/a |

Full page reference: [Updates and Settings](Updates-and-Settings-Guide#vrchat-connection).

</details>

## What gets sent

<details>
<summary>What leaves MagicChatbox, and why a line can go missing</summary>

- Chat text goes to `/chatbox/input`, the typing indicator to `/chatbox/typing`.
- A chatbox message is at most 144 characters and 9 lines. An emoji uses more than one character and text over the limit is cut. The counter in the Live panel shows how close you are.
- VRChat drops chatbox messages that arrive too quickly. With fast live typing a line may be skipped.
- Microphone presses use `/input/Voice`. Avatar parameters use `/avatar/parameters/<name>`.

</details>

## Recipes

<details>
<summary><b>Prove the link works in 30 seconds</b></summary>

1. Open VRChat and turn on OSC.
2. **Options**, **VRChat connection**, **Setup guide**.
3. Press **Send test message** and look in VRChat.
4. Answer **I saw it**, or **I didn't see it** to get the next fix.

</details>

<details>
<summary><b>Set up a Quest or second PC and test it</b></summary>

1. On that device in VRChat: **Options**, **OSC**, **Enabled**. Keep a headset awake.
2. In MagicChatbox: switch on **VRChat is running on another device**.
3. Same home network, no guest Wi-Fi. Windows network set to Private.
4. Press **Reconnect**, then **Send test message**.
5. Still **VRChat on your other device has not been found**? Enter the headset's current IP address as the **Fallback address** under **Advanced**, then **Reconnect**.

</details>

<details>
<summary><b>Hand a developer what they need</b></summary>

1. **Options**, **Updates**, **Create support report** makes a ZIP of diagnostics.
2. If the app closed on its own, press **Copy report** on the next start, or **Open log folder**.
3. Read the log first: it can contain local file paths that show your Windows account name.

</details>

## Troubleshooting

<details>
<summary><b>Nothing appears in VRChat at all</b></summary>

Work through the Quick start. If the Preview shows your line and the test message does not arrive, the link is the problem: open **Options**, **VRChat connection** and read the live rows.

</details>

<details>
<summary><b>The Preview is empty</b></summary>

- **Nothing to send.** Switch on a status, an integration or a reaction. The Live panel says **Nothing to send yet**.
- **Wrong mode.** Integrations can be set for Desktop, VR or both. The chip beside the Preview shows the current mode. **Warn me about hidden integrations** in **General** warns you.
- **Needs a permission.** Allow it under **Options**, **Privacy and safety**.

</details>

<details>
<summary><b>I am on a Quest or another PC</b></summary>

1. In VRChat on that device: **Options**, **OSC**, **Enabled**. Keep a standalone headset awake.
2. In MagicChatbox: **Options**, **VRChat connection**, switch on **VRChat is running on another device**.
3. Same home network. Avoid guest Wi-Fi and client isolation. No router port forwarding. Ethernet on the PC and Wi-Fi on the headset is fine.
4. **VRChat on your other device has not been found**: check OSC, that the headset is awake, and that Windows treats the network as Private. Or enter the headset's IP as **Fallback address** under **Advanced** and press **Reconnect**.
5. If other devices cannot reach MagicChatbox, use **Fix firewall access…** (needs administrator approval) or **Open Windows Firewall**.

MagicChatbox itself still runs on your Windows PC.

</details>

<details>
<summary><b>The box says "VRChat logging is off"</b></summary>

Turn logging on in VRChat so MagicChatbox can see what the game does. If you changed the box view it may show only a dot (**Minimal**) or nothing (**Hidden**): change it under **Options**, **General**, **Connection box**.

</details>

<details>
<summary><b>Avatar data or reactions do not work</b></summary>

Avatar data needs **Avatar Link** on and allowed under **Privacy and safety**. It is optional for the chatbox and microphone, so the chatbox keeps working without it. Move or jump in VRChat to check fresh input. See the [Avatar Link Guide](Avatar-Link-Guide).

</details>

<details>
<summary><b>The microphone button does nothing</b></summary>

Check **Let MagicChatbox mute and unmute your VRChat microphone** under **Options**, **VRChat connection**. Also check the **Toggle VRChat mic** shortcut under **Hotkeys** is not **Blocked by another app**.

</details>

<details>
<summary><b>Away detection does not work</b></summary>

On the Away card: **Away detection is not running right now** means it is off. **Allow it in Options > Privacy to detect when you are away** means **AFK Sensor** is not allowed yet. **Paused while in VR** or **Waiting for VRChat** show while the app waits. See [Status and Away](Status-and-Away-Guide).

</details>

<details>
<summary><b>A shortcut does nothing</b></summary>

Another program holds the keys (**Blocked by another app**). Pick other keys under **Options**, **Hotkeys**. For Alt+X also check **Open the quick message with Alt+X** in **General**.

</details>

<details>
<summary><b>An update will not install</b></summary>

The most common cause is a folder that cannot be written to: move the file to one your account can write to. See [Updates and Settings](Updates-and-Settings-Guide#updates).

</details>

<details>
<summary><b>MagicChatbox could not start</b></summary>

The screen explains why and offers **Open data folder**, **Open logs** and **Try again**. Typical reasons: the data folder is read-only, the folder is in use by another program, or the saved settings could not be updated (your data was backed up first).

</details>

<details>
<summary><b>A message says to close MagicChatbox (classic)</b></summary>

The earlier app uses the same settings; running both can damage them. Close the earlier app, then start the new one.

</details>

<details>
<summary><b>MagicChatbox closed by itself</b></summary>

The next start says **MagicChatbox closed unexpectedly last time**. A report is saved on your PC and nothing is sent. **Copy report** or **Open log folder**. Check a log before sharing.

</details>

<details>
<summary><b>Text in another language looks wrong</b></summary>

Languages other than English are machine-made and may read oddly. Switch to **English** under **Options**, **General**, **Language** and restart.

</details>

## Related
[Getting Started](Getting-Started-Guide) · [Updates and Settings](Updates-and-Settings-Guide) · [FAQ](FAQ-Guide) · [Avatar Link](Avatar-Link-Guide) · [Status and Away](Status-and-Away-Guide) · [Accounts and keys](Accounts-and-Keys-Guide)

---

← [Settings](Updates-and-Settings-Guide)  ·  **[FAQ](FAQ-Guide) →**
