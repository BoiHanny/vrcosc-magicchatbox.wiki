# FAQ Guide

Quick answers to the questions people ask most about MagicChatbox.

## What it does

This page answers short questions. For step-by-step help, use the [Getting Started Guide](Getting-Started-Guide), the [Updates and Settings Guide](Updates-and-Settings-Guide) and the [Troubleshooting Guide](Troubleshooting-Guide).

## Set it up

New here? Download the app, accept the first-run choices, turn on OSC in VRChat, then switch on something to show. The [Getting Started Guide](Getting-Started-Guide) walks through it in about five minutes.

## Questions

### Getting started

**Do I need a VR headset?**
No. MagicChatbox works on the desktop. It also follows whether you play in VR or on the desktop, and shows the integrations set for that mode.

**What do I download?**
The single MagicChatbox `.exe` from the [Releases page](https://github.com/BoiHanny/vrcosc-magicchatbox/releases). Keep it in a folder your account can write to, so updates can replace it.

**Why does Windows warn me when I start it?**
Windows SmartScreen can show **Windows protected your PC** for apps it has not seen many times. Choose **More info**, then **Run anyway**. You can check the file's signature in **Properties**, **Digital Signatures**.

**What is OSC, and why must it be on?**
OSC is how MagicChatbox talks to VRChat. In VRChat, open the Action Menu, go to **Options**, then **OSC**, and switch on **Enabled**. MagicChatbox cannot do this for you.

**I skipped the setup. What now?**
Nothing is lost. Open **Options**, **VRChat connection** to finish the connection, and **Options**, **Privacy and safety** to decide your permissions. If you left permissions undecided, the app asks again next time.

**Does MagicChatbox run on a headset?**
MagicChatbox is a Windows app. It runs on your Windows PC. If you launch VRChat directly on a Quest, MagicChatbox on your PC can still connect to it over your home network: turn on **VRChat is running on another device** in **Options**, **VRChat connection**.

**Can I run it next to the earlier app (0.9)?**
No. They share the same settings, so the app asks you to close the earlier one first. Your data is copied from the older folder the first time, and the older folder is left in place.

### The chatbox

**How long can a message be?**
144 characters and 9 lines. An emoji counts as more than one character. The counter in the Live panel shows what you have used.

**Why did a line not show up?**
VRChat drops chatbox messages that arrive too quickly. Also check the **Chatbox** switch in the header, and that you are not looking at an integration set for the other mode (Desktop or VR). See the [Troubleshooting Guide](Troubleshooting-Guide).

**What does the Chatbox switch turn off?**
Only the text sent to the VRChat chatbox. Reactions and integrations keep running.

**How do I send a quick message without opening the app?**
Press Alt+X. Type your message, then press **Enter**. You can change the shortcut under **Options**, **Hotkeys**.

**What is the Preview?**
The line as it will be sent, shown in the Live panel. If the Preview is empty, nothing is being sent.

### Settings and updates

**How do I change the language?**
**Options**, **General**, **Language**. Pick **Same as Windows**, **English** or another language, then restart MagicChatbox. The other languages are machine-made and may sound awkward in places.

**How do I keep it running in the background?**
In **Options**, **General**, turn on **Keep running when you close the window**. You can also turn on **Start hidden in the tray** and **Hide to the tray when you minimise**.

**Can it start with SteamVR?**
Yes. Turn on **Start MagicChatbox when SteamVR starts** in **Options**, **General**. It opens straight to the tray. Turn on **Close it again when SteamVR closes** if you want it to exit with SteamVR.

**How do I update?**
Open **Options**, **Updates**, press **Check for updates**, then **Update and restart**. The app also checks by itself unless you turn off **Check automatically**. Nothing installs unless you choose it.

**An update went wrong. Can I go back?**
Yes. Press **Go back to the previous version** in **Options**, **Updates**. If a new version fails to start, the previous one is put back for you. Your saved settings are kept.

**Where are my settings stored?**
In a folder called `MagicChatbox` in your Windows roaming AppData. Backups and logs are in folders next to it. **Options**, **Backup and recovery** has buttons to open each folder.

**How do I make a backup, or go back to one?**
Open **Options**, **Backup and recovery**. Press **Back up now**. To go back, choose **Restore** on a backup. A safety backup is made first and MagicChatbox restarts.

**How do I reset a page to defaults?**
Each Options page has its own reset button, such as **Reset General…** or **Reset Hotkeys…**. Each one tells you what it resets and what it keeps.

### Privacy

**What does MagicChatbox read on my PC?**
Only what you allow. Open **Options**, **Privacy and safety** to see every permission and its plain-language description. Each shows **Not set**, **Allowed** or **Blocked**. Allowing a permission does not start an integration.

**Does it take screenshots?**
No. **Window Activity** reads only the name and title of the focused window through Windows accessibility.

**Does it record my keystrokes?**
No. **AFK Sensor** only checks when you last used the keyboard or mouse.

**Does it read my internet traffic?**
No. **Network Statistics** measures only upload and download speeds.

**Does it need Internet Access to update?**
No. Checking for a new version and downloading an update you choose to install work whether or not Internet Access is allowed. **Internet Access** is for online integrations and your reaction webhooks.

**Does a crash report get sent anywhere?**
No. It is saved on your PC and nothing is sent. You can copy it and share it if you want help.

**Where are the Terms?**
At the bottom of **Options**, next to the **Terms of Service** and **Software License** links. They are shown in English, and the English text applies.

### Shortcuts and notifications

**Which shortcuts are there?**
**Toggle VRChat mic** (Alt+V by default), **Open the quick message** (Alt+X), and four that start unset: **Start or stop dictating**, **Turn live captions on or off**, **Stop speaking** and **Clear my chatbox now**.

**A shortcut does not work.**
Another app may hold those keys. **Options**, **Hotkeys** says **Blocked by another app**. Pick other keys.

**Where do my notifications go?**
The bell in the header opens the notifications pane. Use **Mark all read**, **Clear all** or **Dismiss**. Tray notifications for when you are in another window are a separate switch in **General**.

## Settings

| Setting | Where | What it does |
|---|---|---|
| **Language** | Options, General | Changes the app language after a restart. |
| **Check automatically** | Options, Updates | Checks for new versions at startup and while open. |
| **Stable releases** | Options, Updates | **Ignore**, **Tell me** or **Auto-install**. |
| **Open the quick message with Alt+X** | Options, General | Turns the quick-message shortcut on or off. |
| **Chatbox** | Header | Turns chatbox text on or off. |

## What gets sent

MagicChatbox sends chatbox text to `/chatbox/input` and the typing indicator to `/chatbox/typing` on VRChat's OSC port. Avatar parameters are written under `/avatar/parameters/` when a feature you turn on needs them. Microphone presses use `/input/Voice`.

## Tips

- Open the **Preview** first when something is missing.
- Use **Send test message** on **Options**, **VRChat connection** to check the link.
- Keep a **Back up now** copy before big changes.

## Troubleshooting

Not on this list? Start at the [Troubleshooting Guide](Troubleshooting-Guide).
