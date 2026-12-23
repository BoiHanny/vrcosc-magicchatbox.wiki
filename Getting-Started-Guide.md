# Getting Started

[Home](Home) › [All guides](Guide-Directory) › First steps

> **In short:** MagicChatbox is a Windows app that puts your status, music, time, heart rate and more into your VRChat chatbox. Download one file, accept the first-run choices, switch on OSC in VRChat, then switch on something to show. No headset needed.

| You need | Time | Account |
|---|---|---|
| Windows PC and VRChat | About 5 minutes | None to start. Some integrations need their own account later (see [Accounts and keys](Accounts-and-Keys-Guide)) |

[![Easy Composer with a music and status example in the Live panel](images/app/composer-simple.png)](images/app/composer-simple.png)

## Quick start
1. Open the [Releases page](https://github.com/BoiHanny/vrcosc-magicchatbox/releases) and download the MagicChatbox Setup `.exe`. Or take the standalone `.exe` and keep it in a folder your Windows account can write to.
2. Double-click it. If Windows shows a warning, [check the publisher](Why-Closed-Source-and-Security) before continuing.
3. In the **Welcome to MagicChatbox** wizard, go through **Your privacy**, **Your VRChat** and **Your connection**. New profiles start with the Desktop Orb and the SteamVR Orb switched on in first setup. Eye tracking is not decided there: if your headset has it, the wrist panel asks you. If you never finished first setup, you see these choices again.
4. In VRChat: Action Menu, **Options**, **OSC**, switch on **Enabled**.
5. Back in MagicChatbox press **Check connection**, then **Open MagicChatbox**.
6. Turn on a status on the **Status** page, or an integration on the **Integrations** page.
7. Done: the line shows in the **Preview** in the Live panel and above your head in VRChat.

## What you can do with it
- **Status lines**: pick what you are doing and let the app rotate through your list ([Status and Away](Status-and-Away-Guide)).
- **Integrations**: music, time, weather, PC stats, heart rate, window activity and more, each one switch ([Integrations](Integrations-Guide)).
- **Chat bar**: type on the **Chat & Voice** page and send a message to the chatbox.
- **Quick message**: press Alt+X from any app, type, press **Enter**.
- **Microphone button**: mutes and unmutes your VRChat microphone (Alt+V by default).
- **Live panel**: always shows the exact line that is going out, with a character counter.
- **Desktop and VR**: the app follows which mode you play in and shows the integrations set for it.
- **Tray**: run quietly in the background ([Updates and Settings](Updates-and-Settings-Guide#general)).

## The main window

| Part | What it does |
|---|---|
| Page tabs | **Integrations**, **Composer**, **Status**, **Reactions**, **Chat & Voice** and **Options**. |
| **Chatbox** switch | Turns chatbox text on or off. Off also stops avatar values and microphone presses to VRChat. Reactions and integrations keep running. |
| **Microphone** | Your VRChat microphone. OFF means muted. |
| **Orb** | [Keep a floating shortcut](Desktop-Orb-Guide) when you minimize or close the main window. |
| **Help** | Help, the wiki and the community. |
| **Panel** | Shows or hides the Live panel. Drag its edge to resize it. |

An **Update available** badge appears in the header when a newer version is ready (see [Updates and Settings](Updates-and-Settings-Guide#updates)).



The Live panel shows what is going to VRChat right now:
- **Preview** is the line as it will be sent. The counter shows characters used.
- The chip beside it, **Desktop** or **VR**, shows which mode the preview is for.
- **Status set** picks the active status set. **Auto-cycle** rotates through it.
- **Pause Chatbox** stops sending. **Resume sending** starts again.
- **Nothing is being sent right now** means no status, integration or reaction is on. **Chatbox is off** means the header switch is off: press **Turn Chatbox on**.
- The **VRChat connection** box at the bottom shows **Not running**, **Running, not connected**, **Connecting**, **Connected**, **Lost** or **Link off**, with one button for the next step (**Enable link**, **Connect**, **Try again** or **Reconnect**).

## Settings, tab by tab

Getting started touches two Options pages. Both are explained in full in the [Updates and Settings Guide](Updates-and-Settings-Guide).

<details>
<summary><b>VRChat connection</b>: where VRChat runs and where the text is sent</summary>

![Options, VRChat connection](images/app/t-vrchat-connection.webp)

| Setting | What it does | Default |
|---|---|---|
| **VRChat is running on another device** | Turn on only if you launch VRChat directly on a Quest or on another PC. Leave off for PC VRChat, including Quest Link, Air Link, Virtual Desktop and Steam Link. | Off |
| **Fallback address** (Advanced) | Where text goes when discovery finds nothing. | 127.0.0.1 |
| **Fallback output port** (Advanced) | The port VRChat listens on. Whole number from 1024 to 65535. | 9000 |
| **Let MagicChatbox mute and unmute your VRChat microphone** | Lets the mic button, the V key and speech reading change VRChat's microphone. | On |

</details>

<details>
<summary><b>General</b>: language, tray and start-up</summary>

![Options, General](images/app/t-app-preferences.webp)

| Setting | What it does | Default |
|---|---|---|
| **Language** | App language. Restart to apply. | English |
| **Start hidden in the tray** | Opens by the clock instead of showing the window. | Off |
| **Keep running when you close the window** | Closing hides to the tray instead of stopping chatbox output. | Off |
| **Use VRChat's VR mode to detect VR** | VRChat tells the app if you play in VR or on the desktop. | On |

More in [Updates and Settings](Updates-and-Settings-Guide#general).

</details>

## First-run wizard, step by step

<details>
<summary><b>Your privacy</b>, <b>Your VRChat</b>, <b>Your connection</b></summary>

1. **Your privacy.** Read "Choose what MagicChatbox may use". Each choice lets a feature work. Anything you leave unticked is blocked. **Accept & next** also accepts the Terms of Service and the Software License.
2. **Your VRChat.** Pick **VRChat PC version** (desktop, or a headset playing PC VRChat) or **VRChat Quest version (standalone)**. With standalone, MagicChatbox still runs on your PC and connects over your home network.
3. **Your connection.** Switch on OSC in VRChat, then press **Check connection**. You can press **Check again**, **Cancel check** or **Skip setup**; no connection is needed to open the app.
4. **Open MagicChatbox.**

If you close the wizard without deciding, **Permissions left undecided** appears and the app asks again next time. Decide later under **Options**, **Privacy and safety**. Your VRChat choice is saved only when you press **Check connection**.

</details>

## What gets sent

<details>
<summary>Chatbox lines and avatar parameters</summary>

- Chatbox text goes to `/chatbox/input`. The limit is 144 characters and 9 lines. An emoji counts as more than one character, and text over the limit is cut.
- The typing indicator goes to `/chatbox/typing`.
- Microphone presses use `/input/Voice`.
- Avatar parameters are written under `/avatar/parameters/` only when a feature you switch on needs them.
- VRChat drops chatbox messages that arrive too quickly, so MagicChatbox spaces them out.

</details>

## Recipes

<details>
<summary><b>Run quietly in the background during VR</b></summary>

1. **Options**, **General**: switch on **Start MagicChatbox when SteamVR starts**.
2. Switch on **Close it again when SteamVR closes** so it leaves with SteamVR.
3. Switch on **Keep running when you close the window** so closing the window never stops output.
4. Use Alt+V to mute and unmute and Alt+X to send a quick message without opening the window.

</details>

<details>
<summary><b>Play VRChat on a standalone Quest, run MagicChatbox on your PC</b></summary>

1. In VRChat on the Quest: Action Menu, **Options**, **OSC**, **Enabled**. Keep the headset awake.
2. In MagicChatbox: **Options**, **VRChat connection**, switch on **VRChat is running on another device**.
3. Put the PC and the Quest on the same home network (no guest Wi-Fi). No router setup needed.
4. Press **Reconnect**, then switch on a status. Watch the connection box turn **Connected**.

</details>

<details>
<summary><b>A first status that stays live</b></summary>

1. Open the **Status** page.
2. Type a line in the box at the bottom and press **Create**. Use **Value** to insert a live value such as the time or your heart rate.
3. Press **Show now** on the line. The Preview updates at once.
4. Turn on **Auto-cycle** in the Live panel to rotate through your set. See the [Status and Away Guide](Status-and-Away-Guide).

</details>

## Troubleshooting

<details>
<summary><b>Nothing shows in VRChat</b></summary>

Check that **Enabled** is on under **OSC** in VRChat, that the **Chatbox** switch in the header is on, and that the Preview is not empty. More in the [Troubleshooting Guide](Troubleshooting-Guide).

</details>

<details>
<summary><b>The wizard cannot find VRChat</b></summary>

Open VRChat first, turn on OSC, then press **Check again**.

</details>

<details>
<summary><b>The app refuses to update itself</b></summary>

The folder the file sits in cannot be written to. Move the file to a folder your account can write to. No administrator permission is ever asked.

</details>

## Related
[Updates and Settings](Updates-and-Settings-Guide) · [Troubleshooting](Troubleshooting-Guide) · [FAQ](FAQ-Guide) · [Status and Away](Status-and-Away-Guide) · [Integrations](Integrations-Guide) · [Accounts and keys](Accounts-and-Keys-Guide)

---

[← Home](Home)  ·  **[Chatbox](Chatbox-Guide) →**
