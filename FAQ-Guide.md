# FAQ

[Home](Home) › [All guides](Guide-Directory) › Help

> **In short:** Short answers about downloading, OSC, the chatbox, updates, backups, privacy and shortcuts. Open a question to read its answer. Nothing showing? Look at the **Preview** in the Live panel first.

| You need | Time | Account |
|---|---|---|
| Windows PC and VRChat | 5 minutes to get going | None to start |

![The MagicChatbox main window](images/app/main-window.webp)

## Quick start
1. Download the `.exe` from the [Releases page](https://github.com/BoiHanny/vrcosc-magicchatbox/releases).
2. Accept the first-run choices in the **Welcome to MagicChatbox** wizard.
3. In VRChat: Action Menu, **Options**, **OSC**, **Enabled**.
4. Switch on a status or an integration.
5. Done: the line shows in the **Preview** and in VRChat. Full steps: [Getting Started](Getting-Started-Guide).

## What you can do with it
- **Find an answer fast**: questions are grouped below, from getting started to shortcuts.
- **Jump to the long guides**: [Getting Started](Getting-Started-Guide), [Updates and Settings](Updates-and-Settings-Guide), [Troubleshooting](Troubleshooting-Guide).
- **Check privacy facts**: what each permission reads and does not read.

## Questions

### Getting started

<details>
<summary><b>Do I need a VR headset?</b></summary>

No. MagicChatbox works on the desktop. It also follows whether you play in VR or on the desktop, and shows the integrations set for that mode.

</details>

<details>
<summary><b>What do I download?</b></summary>

The single MagicChatbox `.exe` from the [Releases page](https://github.com/BoiHanny/vrcosc-magicchatbox/releases). Keep it in a folder your account can write to, so updates can replace it.

</details>

<details>
<summary><b>Why does Windows warn me when I start it?</b></summary>

Windows SmartScreen can show **Windows protected your PC** for apps it has not seen many times. Choose **More info**, then **Run anyway**. Every new release is signed by MagicChatbox, so check the file's signature in **Properties**, **Digital Signatures**. [Why closed source, and how to trust a download](Why-Closed-Source-and-Security).

</details>

<details>
<summary><b>What is OSC, and why must it be on?</b></summary>

OSC is how MagicChatbox talks to VRChat. In VRChat, open the Action Menu, go to **Options**, then **OSC**, and switch on **Enabled**. MagicChatbox cannot do this for you.

</details>

<details>
<summary><b>I skipped the setup. What now?</b></summary>

Nothing is lost. Open **Options**, **VRChat connection** to finish the connection, and **Options**, **Privacy and safety** to decide your permissions. If you left permissions undecided, the app asks again next time.

</details>

<details>
<summary><b>Does MagicChatbox run on a headset?</b></summary>

MagicChatbox is a Windows app. It runs on your Windows PC. If you launch VRChat directly on a Quest, MagicChatbox on your PC can still connect to it over your home network: turn on **VRChat is running on another device** in **Options**, **VRChat connection**.

</details>

<details>
<summary><b>Can I run it next to the earlier app (0.9)?</b></summary>

No. They share the same settings, so the app asks you to close the earlier one first. Your data is copied from the older folder the first time, and the older folder is left in place.

</details>

<details>
<summary><b>Do I need an account to use it?</b></summary>

Not to start. The chatbox, statuses, time and PC stats need none. Integrations that talk to an online service (Spotify, Twitch, Discord, Pulsoid heart rate and others) need that service's account. See the [Accounts and Keys Guide](Accounts-and-Keys-Guide).

</details>

### The chatbox

<details>
<summary><b>How long can a message be?</b></summary>

144 characters and 9 lines. An emoji counts as more than one character. The counter in the Live panel shows what you have used.

</details>

<details>
<summary><b>Why did a line not show up?</b></summary>

VRChat drops chatbox messages that arrive too quickly. Also check the **Chatbox** switch in the header, and that you are not looking at an integration set for the other mode (Desktop or VR). See the [Troubleshooting Guide](Troubleshooting-Guide).

</details>

<details>
<summary><b>What does the Chatbox switch turn off?</b></summary>

The chatbox text, avatar values and microphone presses sent to VRChat. Reactions and integrations keep running.

</details>

<details>
<summary><b>How do I send a quick message without opening the app?</b></summary>

Press Alt+X. Type your message, then press **Enter**. You can change the shortcut under **Options**, **Hotkeys**.

</details>

<details>
<summary><b>What is the Preview?</b></summary>

The line as it will be sent, shown in the Live panel. If the Preview is empty, nothing is being sent.

</details>

### Settings and updates

<details>
<summary><b>How do I change the language?</b></summary>

**Options**, **General**, **Language**. Pick **Same as Windows**, **English** or another language, then restart MagicChatbox. The other languages are machine-made and may sound awkward in places.

</details>

<details>
<summary><b>How do I keep it running in the background?</b></summary>

In **Options**, **General**, turn on **Keep running when you close the window**. You can also turn on **Start hidden in the tray** and **Hide to the tray when you minimise**.

</details>

<details>
<summary><b>Can it start with SteamVR?</b></summary>

Yes. Turn on **Start MagicChatbox when SteamVR starts** in **Options**, **General**. It opens straight to the tray. Turn on **Close it again when SteamVR closes** if you want it to exit with SteamVR.

</details>

<details>
<summary><b>How do I update?</b></summary>

Open **Options**, **Updates**, press **Check for updates**, then **Update and restart**. The app also checks by itself unless you turn off **Check automatically**. Nothing installs unless you choose it.

</details>

<details>
<summary><b>An update went wrong. Can I go back?</b></summary>

Yes. Press **Go back to the previous version** in **Options**, **Updates**. If a new version fails to start, the previous one is put back for you. Your saved settings are kept.

</details>

<details>
<summary><b>Where are my settings stored?</b></summary>

In a folder called `MagicChatbox` in your Windows roaming AppData. Backups and logs are in folders next to it. **Options**, **Backup and recovery** has buttons to open each folder.

</details>

<details>
<summary><b>How do I make a backup, or go back to one?</b></summary>

Open **Options**, **Backup and recovery**. Press **Back up now**. To go back, choose **Restore** on a backup. A safety backup is made first and MagicChatbox restarts.

</details>

<details>
<summary><b>How do I reset a page to defaults?</b></summary>

Each Options page has its own reset button, such as **Reset General…** or **Reset Hotkeys…**. Each one tells you what it resets and what it keeps.

</details>

### Privacy

<details>
<summary><b>What does MagicChatbox read on my PC?</b></summary>

Only what you allow. Open **Options**, **Privacy and safety** to see every permission and its plain-language description. Each shows **Not set**, **Allowed** or **Blocked**. Allowing a permission does not start an integration.

</details>

<details>
<summary><b>Does it take screenshots?</b></summary>

No. **Window Activity** reads only the name and title of the focused window through Windows accessibility.

</details>

<details>
<summary><b>Does it record my keystrokes?</b></summary>

No. **AFK Sensor** only checks when you last used the keyboard or mouse.

</details>

<details>
<summary><b>Does it read my internet traffic?</b></summary>

No. **Network Statistics** measures only upload and download speeds.

</details>

<details>
<summary><b>Does it need Internet Access to update?</b></summary>

No. Checking for a new version and downloading an update you choose to install work whether or not Internet Access is allowed. **Internet Access** is for online integrations and your reaction webhooks.

</details>

<details>
<summary><b>Does a crash report get sent anywhere?</b></summary>

No. It is saved on your PC and nothing is sent. You can copy it and share it if you want help.

</details>

<details>
<summary><b>Where are the Terms?</b></summary>

At the bottom of **Options**, next to the **Terms of Service** and **Software License** links. They are shown in English, and the English text applies.

</details>

### Shortcuts and notifications

<details>
<summary><b>Which shortcuts are there?</b></summary>

**Toggle VRChat mic** (Alt+V by default), **Open the quick message** (Alt+X), and four that start unset: **Start or stop dictating**, **Turn live captions on or off**, **Stop speaking** and **Clear my chatbox now**.

</details>

<details>
<summary><b>A shortcut does not work.</b></summary>

Another app may hold those keys. **Options**, **Hotkeys** says **Blocked by another app**. Pick other keys.

</details>

<details>
<summary><b>Where do my notifications go?</b></summary>

The bell in the header opens the notifications pane. Use **Mark all read**, **Clear all** or **Dismiss**. Tray notifications for when you are in another window are a separate switch in **General**.

</details>

## Settings, at a glance

<details>
<summary><b>The settings these answers mention</b></summary>

| Setting | Where | What it does | Default |
|---|---|---|---|
| **Language** | Options, General | Changes the app language after a restart. | English |
| **Keep running when you close the window** | Options, General | Closing hides to the tray. | Off |
| **Start MagicChatbox when SteamVR starts** | Options, General | Opens straight to the tray with SteamVR. | Off |
| **Open the quick message with Alt+X** | Options, General | Turns the quick-message shortcut on or off. | On |
| **VRChat is running on another device** | Options, VRChat connection | For VRChat on a Quest or another PC. | Off |
| **Check automatically** | Options, Updates | Checks for new versions at startup and while open. | On |
| **Stable releases** | Options, Updates | **Ignore**, **Tell me** or **Auto-install**. | Auto-install |
| **Automatic backups to keep** | Options, Backup and recovery, Storage | How many automatic backups stay. | 10 |
| **Chatbox** | Header | Turns chatbox text on or off. | On |

Details for every tab: [Updates and Settings](Updates-and-Settings-Guide).

</details>

## What gets sent

<details>
<summary>Chatbox lines and avatar parameters</summary>

MagicChatbox sends chatbox text to `/chatbox/input` and the typing indicator to `/chatbox/typing` on VRChat's OSC port. Avatar parameters are written under `/avatar/parameters/` when a feature you switch on needs them. Microphone presses use `/input/Voice`.

</details>

## Recipes

<details>
<summary><b>Set it and forget it for VR nights</b></summary>

1. **Options**, **General**: switch on **Start MagicChatbox when SteamVR starts** and **Close it again when SteamVR closes**.
2. Switch on **Keep running when you close the window**.
3. Use Alt+V for the mic and Alt+X for a quick message while you play.

</details>

<details>
<summary><b>Take a safety copy before a big change</b></summary>

1. **Options**, **Backup and recovery**, **Backups**: add a **Backup note**, press **Back up now**.
2. Make your changes.
3. To undo: **Inspect** the backup, then **Restore**.

</details>

<details>
<summary><b>Update only when you are ready</b></summary>

1. **Options**, **Updates**: set **Stable releases** to **Tell me**.
2. Press **Read release notes** when the badge shows.
3. Press **Update and restart** when it suits you. **Go back to the previous version** is there if needed.

</details>

## Troubleshooting

<details>
<summary><b>My question is not here</b></summary>

Start at the [Troubleshooting Guide](Troubleshooting-Guide). Nothing showing in VRChat is almost always OSC, the **Chatbox** switch, or an empty Preview.

</details>

## Related
[Getting Started](Getting-Started-Guide) · [Updates and Settings](Updates-and-Settings-Guide) · [Troubleshooting](Troubleshooting-Guide) · [Accounts and keys](Accounts-and-Keys-Guide)

---

← [Troubleshooting](Troubleshooting-Guide)  ·  **[Choose another guide →](Guide-Directory)**
