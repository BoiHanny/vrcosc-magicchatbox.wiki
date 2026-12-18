# Getting Started Guide

Download MagicChatbox, open it for the first time, turn on OSC in VRChat and see your first line in the chatbox.

## What it does

MagicChatbox is a Windows app that puts text in your VRChat chatbox: your status, your music, your time, your heart rate, anything you switch on. It talks to VRChat over OSC, which is a message channel built into VRChat. You do not need a headset. It works on the desktop too.

This page covers the download, the first-run setup, the one VRChat setting you must switch on, and a tour of the main window.

![The Live panel](images/app/live-panel.webp)

## Set it up

### 1. Download

1. Open the [Releases page](https://github.com/BoiHanny/vrcosc-magicchatbox/releases) and download the MagicChatbox `.exe` file.
2. Put it in a folder of its own that your Windows account can write to. Updates replace the file in place, so pick a folder you will not delete by accident.
3. Double-click the file to start it.

> [!NOTE]
> If the folder cannot be written to, the app refuses to update itself. No administrator permission is ever asked for.

### 2. If Windows SmartScreen warns you

Windows may show a **Windows protected your PC** box the first time. Choose **More info**, then **Run anyway**. If you want to be sure, right-click the file, open **Properties**, go to **Digital Signatures** and check that a signature is listed.

### 3. First run

On the first start the app shows **Welcome to MagicChatbox**. There are three steps: **Your privacy**, **Your VRChat** and **Your connection**.

1. **Your privacy.** Read the choices under "Choose what MagicChatbox may use". Each one lets a feature work. Anything you leave unticked is blocked. Press **Accept & next**. This also accepts the Terms of Service and the Software License (you can open them from the same page).
2. **Your VRChat.** Pick where VRChat runs:
   - **VRChat PC version**: VRChat and MagicChatbox both run on this PC. Choose this for desktop, and for a headset playing PC VRChat (Quest Link, Air Link, Virtual Desktop or Steam Link).
   - **VRChat Quest version (standalone)**: VRChat runs directly on your Quest. MagicChatbox still runs on your Windows PC and connects over your home network.
3. **Your connection.** Follow "1. Open VRChat and turn on OSC" (next section), then press **Check connection**. The app tells you what it can see. You can press **Check again**, **Cancel check**, or **Skip setup** and finish later. No connection is needed to open the app.
4. Press **Open MagicChatbox**.

If you close the wizard without deciding, **Permissions left undecided** appears and the app asks again next time. You can also decide later in **Options**, then **Privacy and safety**.

> [!TIP]
> Your choice in step 2 is saved only when you press **Check connection**. **Skip setup** keeps what you saved before.

### 4. Turn on OSC in VRChat

This is the one step MagicChatbox cannot do for you.

1. Open VRChat. If you play in VR, put the headset on.
2. Open the Action Menu.
3. Go to **Options**, then **OSC**, then switch on **Enabled**.

With a standalone Quest, keep the headset awake while you check.

### 5. See your first line

1. Open the **Integrations** page.
2. Switch on an integration, or turn on a status on the **Status** page.
3. Look at the **Preview** in the Live panel. When the text shows there, it is going to VRChat. Open your VRChat view to see it above your head.

## The main window

Along the top (the header):

| Part | What it does |
|---|---|
| Page tabs | **Integrations**, **Composer**, **Status**, **Reactions**, **Chatting** and **Options**. |
| **Chatbox** switch | Turns chatbox text on or off. Off stops only the text sent to the VRChat chatbox. Reactions and integrations keep running. |
| **Microphone** | Your VRChat microphone. OFF means muted. It presses VRChat's microphone key for you. |
| Notifications bell | Opens the notifications pane (see [Updates and Settings Guide](Updates-and-Settings-Guide)). |
| **Help** | Help, the wiki and the community. |
| **Panel** | Shows or hides the Live panel. Drag its edge to resize it. |

An **Update available** badge appears in the header when a newer version is ready. Open **Options**, then **Updates** to review it.

### The Live panel

The Live panel shows what is going to VRChat right now.

- **Preview** is the line as it will be sent. A counter shows the characters used out of the chatbox limit (the screenshot shows 99/144).
- A chip beside it shows the mode the preview is for: **Desktop** or **VR**. Integrations can be set for Desktop, VR or both, and MagicChatbox follows whether you play in VR or on the desktop.
- **Status set** lets you pick which status set is active.
- **Pause Chatbox** stops sending to the chatbox. **Resume sending** starts again.
- **Nothing is being sent right now** means no status, integration or reaction is switched on.
- **Chatbox is off** means the header switch is off. Press **Turn Chatbox on**.
- **Setup guide** opens the connection steps.

At the bottom is the **VRChat connection** box. It shows **Not running**, **Running, not connected**, **Connecting**, **Connected**, **Lost** or **Link off**, with one button for what to do next (**Enable link**, **Connect**, **Try again** or **Reconnect**). You can change its size in **Options**, **General**: **Full**, **Compact**, **Minimal** or **Hidden**.

### The chat bar

Open **Chatting**. The bar at the bottom reads **Send a chat message**. Type and press **Enter** (or **Send**) and the message goes to your VRChat chatbox for a few seconds and appears in your history. A counter shows how much of the limit you use. For a message from anywhere, press Alt+X for the quick message (see the [Updates and Settings Guide](Updates-and-Settings-Guide)).

### Desktop and VR

MagicChatbox decides whether you are in VR or on the desktop and shows the matching integrations. With **Use VRChat's VR mode to detect VR** on (the default), VRChat tells MagicChatbox which mode you are in. You can change this under **Options**, **General**.

## Settings

![Options, VRChat connection: live connection checks](images/app/set-vrchat-connection.webp)

![The MagicChatbox main window: pages along the top, the Status list and the Live panel on the right](images/app/main-window.webp)

| Setting | What it does |
|---|---|
| **Chatbox** switch (header) | Turns chatbox text on or off. |
| **VRChat is running on another device** (Options, VRChat connection) | Turn on only if you launch VRChat directly on a Quest or on another PC. Leave off for PC VRChat. |
| **Fallback address** and **Fallback output port** (VRChat connection, Advanced) | Where the chatbox text is sent when discovery finds nothing. Defaults are 127.0.0.1 and 9000. |
| **Use VRChat's VR mode to detect VR** (General) | Lets VRChat report VR or desktop. On by default. |

## What gets sent

- **Chatbox text** goes to VRChat at `/chatbox/input`. The limit is 144 characters and 9 lines. Emoji count as more than one character, and text over the limit is cut.
- **The typing indicator** goes to `/chatbox/typing`.
- **Microphone presses** use VRChat's `/input/Voice` input.
- **Avatar parameters** are written under `/avatar/parameters/` only when you use a feature that needs them.

VRChat drops chatbox messages that arrive too quickly, so MagicChatbox spaces them out for you.

## Tips

- Everything you accept in step 1 can be changed later in **Options**, **Privacy and safety**.
- Some integrations need a permission first. The app tells you on the integration's page.
- Use the **Preview** to check a line before you look for it in VRChat.

## Troubleshooting

- **Nothing shows in VRChat.** Check that **Enabled** is on under **OSC**, that the **Chatbox** switch in the header is on, and that the Preview is not empty. See the [Troubleshooting Guide](Troubleshooting-Guide).
- **The wizard cannot find VRChat.** Open VRChat first, turn on OSC, then press **Check again**.
- **Questions.** See the [FAQ Guide](FAQ-Guide).

Next: [Updates and Settings Guide](Updates-and-Settings-Guide).
