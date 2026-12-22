# Updates and Settings

[Home](Home) › [All guides](Guide-Directory) › Help

> **In short:** Everything about the app itself lives in **Options**: updates, language, tray, VRChat connection, looks, shortcuts, permissions and backups. Updates are never installed without your say-so, and **Back up now** takes five seconds before you change a lot.

| You need | Time | Account |
|---|---|---|
| Nothing extra | 2 minutes per page | None (update checks talk only to this project's releases on GitHub) |

![Options, General](images/app/t-app-preferences.webp)

## Quick start
1. Open **Options**. Press **Ctrl+F** (or use **Search settings**) and type a word like `language`, `tray`, `update` or `hotkeys` to jump to a setting.
2. **Options**, **Updates**: press **Check for updates**, then **Update and restart** if one is offered.
3. **Options**, **Backup and recovery**: press **Back up now** before any big change.
4. **Options**, **General**: pick your **Language** and decide whether the app keeps running in the tray.
5. Done: the Options pages below are your map.

## What you can do with it
- **Update safely**: check, read the release notes, install, or go back to the previous version. [See Updates](#updates).
- **Run in the tray**: start hidden, keep running when you close the window, start and stop with SteamVR. [See General](#general).
- **Fix the VRChat link**: Quest or second PC, fallback address, microphone control. [See VRChat connection](#vrchat-connection).
- **Change how the app looks**: 16 looks, your own saved looks, size, effects, transparency. [See Appearance](#appearance).
- **Set shortcuts**: mic, quick message, dictation, captions, stop speaking, clear chatbox. [See Hotkeys](#hotkeys).
- **Decide what the app may read**: one permission per feature. [See Privacy and safety](#privacy-and-safety).
- **Back up, inspect, restore and reset**. [See Backup and recovery](#backup-and-recovery).
- **See what changed on your avatar** when you build a reaction. [See the Changes tab](#the-changes-tab).

## General

Open **Options**, **General**. It has three tabs: **App and tray**, **VR and SteamVR** and **Connection box**. Changes save as you make them.

<details>
<summary><b>App and tray</b>: language, window and tray</summary>

![Options, General, App and tray](images/app/t-app-preferences.webp)

| Setting | What it does | Default |
|---|---|---|
| **Language** | **Same as Windows**, **English** or one of the shipped languages. Restart to apply. Your own text and names are never translated. Other languages are machine-made and may read oddly. | English |
| **Disable AI and speech** | After a restart, text chat only: no dictation, AI editing, translation or spoken replies. Microphone pass-through and the Soundboard stay available. Your profiles are kept. | Off |
| **Start hidden in the tray** | Opens by the clock. Chatbox output follows its own on/off setting. | Off |
| **Keep running when you close the window** | Closing hides to the tray. Otherwise it stops chatbox output. | Off |
| **Hide to the tray when you minimise** | Minimising sends the window to the tray. | Off |
| **Show tray notifications while you are in another window** | Tray notifications while another window is in front. | On |
| **Remind me that MagicChatbox is still running** | One reminder each time the window goes to the tray. | On |
| **Advanced**: **Open the quick message with Alt+X** | Alt+X opens the quick message from anywhere. | On |
| **Advanced**: **Warn me about hidden integrations** | Warns when an integration is on but hidden in the mode you are in. | On |
| **Advanced**: **Keep the window in front of other windows** | Always on top. | Off |
| **Advanced**: **Avoid repeats** | How hard random picks (such as sounds) avoid repeating: **Rarely** (half the list is held back), **Freely**, or only after everything else has had a turn. Not saved; starts fresh with the app. | Rarely |
| **Advanced**: **Avoid repeats in status lines** | The same choice for status lines, plus **Same as everywhere else**. Only applies while status lines are in random order. | Same as everywhere else |
| **Reset General…** | Restores the switches and repeat choices on these tabs. Language, AI and speech and the connection box stay as they are. | n/a |

The tray icon opens **Magic Tray**: open the app, send a quick message, switch chatbox output on or off, mark yourself away, cycle your status and control the music.

**Quick message.** Press Alt+X anywhere, type in **Message for the chatbox**, press **Enter** to send or **Esc** to close.

</details>

<details>
<summary><b>VR and SteamVR</b>: start with SteamVR and detect VR</summary>

| Setting | What it does | Default |
|---|---|---|
| **Start MagicChatbox when SteamVR starts** | Opens straight to the tray when SteamVR starts. It registers a small file called `magicchatbox.vrmanifest` with SteamVR; turning the switch off removes it. | Off |
| **Close it again when SteamVR closes** | Exits when SteamVR does. Needs the switch above. | Off |
| **Use VRChat's VR mode to detect VR** | While VRChat runs, it tells MagicChatbox whether you play in VR or on the desktop. Off: only a running SteamVR or Oculus counts as VR. | On |
| **Count the Oculus software as VR (experimental)** | Decides which VR or desktop integrations show when Oculus runs without SteamVR. | On |

</details>

<details>
<summary><b>Connection box</b>: the VRChat box at the bottom of the Live panel</summary>

| Setting | What it does | Default |
|---|---|---|
| **Show the box at the bottom of the live panel** | **Full**: state, button, message rates and a small graph. **Compact**: the state and the one button it calls for. **Minimal**: only a small dot. **Hidden**: nothing. Reset does not change it. | Full |

</details>

## VRChat connection

Open **Options**, **VRChat connection**. MagicChatbox finds VRChat by itself; this page is for when it cannot.

<details>
<summary><b>VRChat connection</b>: live checks, fallback address, microphone</summary>

![Options, VRChat connection](images/app/t-vrchat-connection.webp)

| Setting | What it does | Default |
|---|---|---|
| **VRChat is running on another device** | Turn on only if you launch VRChat directly on a Quest or on another PC. Changes reconnect automatically. | Off |
| Live rows: **VRChat client**, **Avatar Link permission**, **Connected to VRChat**, **Avatar access** | Read-only checks, in order. A row that needs a fix shows one button. Avatar access is optional for the chatbox and the microphone. | n/a |
| **Setup guide** | Steps to connect VRChat, with **Where did you launch VRChat?** (**On this PC** or **On Quest itself or another PC**), **Send test message** and **Did the message appear in VRChat?** (**I saw it** / **I didn't see it**). Opening it changes no permissions. | n/a |
| **Reconnect** | Searches for VRChat again. | n/a |
| **Fallback address** (under **Advanced**) | Used when discovery finds nothing, and always once you change it. A bad value shows **Enter a valid IP address.** | 127.0.0.1 |
| **Fallback output port** (under **Advanced**) | The port VRChat listens on. Whole number from 1024 to 65535; **Use port 9000** fixes a bad one. | 9000 |
| **Let MagicChatbox mute and unmute your VRChat microphone** | When off, the mic button, V key and speech reading cannot change VRChat's microphone. | On |
| **Reset connection settings…** | Restores the fallback address, output port and microphone permission. | n/a |

Standalone Quest or second PC: same home network, no guest Wi-Fi, no router port forwarding. If it is not found, check OSC in VRChat, that the headset is awake, and that Windows treats the network as Private. **Fix firewall access…** needs administrator approval; **Open Windows Firewall** does not.

</details>

## Appearance

Open **Options**, **Appearance**. Three tabs.

<details>
<summary><b>Pick a look</b>: 16 ready-made looks and your own</summary>

![Options, Appearance, Pick a look](images/app/t-appearance--pick-a-look.webp)

| Setting | What it does | Default |
|---|---|---|
| Looks: **Midnight**, **Deeper**, **Neon**, **Lagoon**, **Abyss**, **Ember**, **Moss**, **Rose**, **Velvet**, **Graphite**, **Sakura**, **Vapor**, **Daylight**, **Paper**, **Mint**, **Clarity** | Click one to try it. Nothing is kept until you press **Save theme** in the bar that appears. **Midnight** is how MagicChatbox has always looked; **Clarity** is built to be read; **Daylight**, **Paper** and **Mint** are light. | Midnight |
| **Name for this look** + **Save this look** | Keeps your current look under a name. Names use 1 to 24 characters; `=` is not allowed. | Empty |
| **Your looks** | Up to 24 saved looks. Select one to try it; the delete button removes only that look. | None saved |

</details>

<details>
<summary><b>Fine-tune</b>: colour, light or dark, vividness</summary>

![Options, Appearance, Fine-tune](images/app/t-appearance--fine-tune.webp)

| Setting | What it does | Default |
|---|---|---|
| **Colour** | Hue of the whole window, 0 to 360 degrees. | Midnight's hue (290 in the screenshot) |
| **Light or dark** | Moves the surfaces between dark and light, -1 to 1. | 0.00 |
| **Vividness** | Colour strength, 0 to 1.6. | 1.00 |
| **Advanced** (switch) | Simple keeps the three sliders most people want. Advanced shows the rest. | Off |
| Advanced: accent controls | **Follow the main colour**, accent colour or **Accent shift**, **Accent vividness**, **Accent brightness**. The accent is the one colour allowed to disagree with the room. | Follows the look |
| Advanced: **Surface contrast**, **Panel depth** | Surface contrast runs -0.5 to 0.5. | Follows the look |
| Advanced: **Tint the success, warning and error colours** | Off by default so red keeps meaning trouble. | Off |
| Advanced: **Share it** | The look as a short text you can paste in a chat; paste one to apply it, then save it. | n/a |
| **Readability** | A readout of your weakest text contrast with a label from **Hard to read** to **Very easy to read**. Push the text contrast higher if it says hard. | n/a |

</details>

<details>
<summary><b>Performance</b>: size, effects, transparency</summary>

![Options, Appearance, Performance](images/app/t-appearance--performance.webp)

| Setting | What it does | Default |
|---|---|---|
| **Interface size** | Changes this app's size on top of Windows display scaling. Choose a size, press **Apply size**. **Reset to 100%** goes back. | 100% |
| **Effects** | **Rich** adds glows and shadows. **Subtle** keeps motion and crisp edges without glows, sheen or blurred shadows. **Off** also stops motion. Reduced visuals and VR override this. | Rich |
| **Colourful highlights** | A coloured sweep on menus, lists and hovered cards. Needs Rich effects; hidden in high contrast. | Off |
| **Reduced visuals** | Turns off glows, shadows, fades and animations. Hardware readings update at most every 2 seconds; OSC sends at the usual rate. | Off |
| **Turn it on by itself while VR is running** | Reduced visuals switches on while VR runs, when the graphics card is busiest. | On |
| **Window transparency** | On shows a **Window opacity** slider for how see-through the window is. | Off |

</details>

## Hotkeys

Open **Options**, **Hotkeys** (no screenshot here: it is a short list). Click a shortcut, press the keys you want, **Esc** cancels, moving focus away cancels. If another app holds the keys, the page says **Blocked by another app**: pick other keys.

| Shortcut | What it does | Default |
|---|---|---|
| **Toggle VRChat mic** | Turns your microphone's voice line in VRChat on or off. | Alt+V |
| **Open the quick message** | Opens the quick message card from any app. | Alt+X |
| **Start or stop dictating** | Starts or stops dictating into your chatbox. | Not set |
| **Turn live captions on or off** | Toggles live captions. | Not set |
| **Stop speaking** | Stops what is being spoken right now. | Not set |
| **Clear my chatbox now** | Clears what your chatbox shows in VRChat right now. | Not set |

Shortcuts that are not set do nothing until you pick a key. **Reaction shortcuts** are listed below the app shortcuts. **Reset Hotkeys…** returns the app shortcuts to their defaults and keeps reaction shortcuts. If Alt+X does nothing, check **Open the quick message with Alt+X** in [General](#general).

## Privacy and safety

Open **Options**, **Privacy and safety** (no screenshot: it is a list). Each permission shows **Not set**, **Allowed** or **Blocked**; **Allow** or **Block** shows a short review first. Allowing a permission never starts an integration: you still switch each one on. **Reset app permissions…** returns all to **Not set** and keeps Avatar Link choices, integration switches and saved credentials. Terms of Service and Software License are linked at the bottom of every Options page and shown in English.

| Permission | What it lets MagicChatbox do |
|---|---|
| **Internet Access** | Contact services used by enabled integrations and your reaction webhooks. Update checks and downloads work without it. |
| **Hardware Monitor** | Read CPU, memory, GPU and VRAM usage on this PC. |
| **Window Activity** | Read the name and title of the focused window through Windows accessibility. No screenshots. |
| **Media Session** | Read title, artist and playback state of media playing in Windows. |
| **AFK Sensor** | Tell when you last used the keyboard or mouse. Never records keystrokes. |
| **VR Tracker Battery** | Read headset, controller and tracker battery through SteamVR. |
| **Network Statistics** | Measure upload and download speed. Never reads packet contents. |
| **Soundpad Bridge** | Control Soundpad on this PC. |
| **VRChat Log Reader** | Read VRChat's local log for world, player and session events. Stays on this PC. |
| **VR Performance** | Read SteamVR frame timing and dropped frames. |
| **Voicemod Control** | Control Voicemod on this PC. |
| **OBS Studio** | Read OBS status and control scenes, recording and streaming. |
| **Avatar Link** | Read your worn avatar's parameters and use the controls you approve. Chatbox text and microphone presses are separate. |

## Updates

Open **Options**, **Updates** (no screenshot here).

1. Press **Check for updates**. The page shows **Installed version**, **Latest on GitHub** and the last check.
2. Optional: **Read release notes** opens the change list in your browser.
3. Press **Update and restart** (also shown as **Update now**). MagicChatbox saves your changes, downloads and checks the new version, restarts, and goes back to the old file by itself if the new one does not start. A slow download may take up to an hour. An update that could not start is not offered again by itself.

| Setting | What it does | Default |
|---|---|---|
| **Check automatically** | Looks for a newer version at startup and while open. Off: only when you press **Check for updates**. | On |
| **Stable releases** | **Ignore**, **Tell me** (you are told; installed only when you click **Update now**) or **Auto-install** (downloaded and verified in the background, applied on your next start). | Auto-install |
| **Test versions** | The same three choices for early builds. They get new features first and may have rough edges. | Tell me |
| **Create support report** | Makes a ZIP of diagnostics you can share with a developer. | n/a |
| **Download Windows Setup** | For a portable copy, or if you come from 0.9. Run Setup once for Windows shortcuts and automatic updates. | n/a |
| **Go back to the previous version** | Restores the previous version after you confirm. Saved settings are kept. | n/a |
| **Choose signed EXE or ZIP…** | Installs a signed update from a file you downloaded. | n/a |
| **Reset Updates…** | Resets stable channel, test channel and startup check. Sign-ins, backup retention and other preferences are kept. | n/a |

A **Show developer options** switch at the bottom reveals developer-only switches. Nothing changes unless you turn one on.

Settings that cannot be read are kept, not replaced, and you get a notice. If MagicChatbox cannot restore a backup, you can choose **Cancel the restore and start** and keep the data you have.

<details>
<summary><b>What the update check sends</b></summary>

The check asks GitHub for the list of releases. Downloads come from this project's own releases. Before installing, MagicChatbox checks the file's size and fingerprint against what was offered. The new file goes next to the old one, the app restarts, and the old file is kept as a recovery copy. No administrator permission is asked. If the folder cannot be written to, the update is refused.

</details>

## Backup and recovery

Open **Options**, **Backup and recovery**. Four tabs. Backups stay on this PC and can include sign-in details, so keep them private.

<details>
<summary><b>Backups</b>: make, inspect, restore, delete</summary>

![Options, Backup and recovery, Backups](images/app/t-recovery--backups.webp)

| Setting | What it does | Default |
|---|---|---|
| **Open data folder** | Opens your data folder in Windows. | n/a |
| **Technical details** | Details about the saved data. | Closed |
| **Backup note** + **Back up now** | Backs up saved settings, statuses and reactions. Manual backups stay until you delete them; the note tells them apart. | Empty note |
| **Inspect** | Looks inside a backup, read-only. Only redacted values are shown. | n/a |
| **Restore** | Replaces current saved data with the backup. A safety backup is made first and MagicChatbox tries to restart. | n/a |
| **Delete** | Permanently deletes one backup. Cannot be undone. | n/a |
| **Previous backups** / **Next backups** | Page through the list. | n/a |

</details>

<details>
<summary><b>Storage</b>: keep backups tidy and open folders</summary>

![Options, Backup and recovery, Storage](images/app/t-recovery--storage.webp)

| Setting | What it does | Default |
|---|---|---|
| **Automatic backups to keep** | A whole number from 1 to 100. | 10 |
| **Apply retention** | Saves the number. | n/a |
| **Review cleanup plan…**, **Clean up…** | Shows what would go, then removes old automatic backups. Cleanup never removes manual, safety, import or the newest verified backups. | n/a |
| **Open config folder**, **Open log folder**, **Open backups folder** | Opens the folder in Windows. | n/a |

</details>

<details>
<summary><b>History</b>: what recovery did before</summary>

A read-only list of saved-data events with dates, for example when older settings were moved into the current format after an import from a previous version. Nothing here can be changed.

</details>

<details>
<summary><b>Reset statuses</b>: put the starter statuses back</summary>

![Options, Backup and recovery, Reset statuses](images/app/t-recovery--reset-statuses.webp)

| Setting | What it does | Default |
|---|---|---|
| **Reset all saved statuses** | Deletes all saved statuses and brings back the built-in ones. Asks first. Cannot be undone. Settings, sign-ins and credentials are kept. | n/a |

</details>

## The Changes tab

When you build a reaction and need to pick an avatar value, the value picker has a **Changes** tab (Alt+C), also called **Find by triggering**. Press **Record**, move a control on your avatar, press **Stop**, and click the row that changed. **Search values** filters, **By value** and **Event log** switch the view, **Clear** empties it. **VRChat built-ins** (velocity, gestures, visemes, tracking, scale) are hidden until you show them. Rows are grouped as **Touch**, **Gestures & face**, **PhysBones** and **Menu toggles & sliders**. It needs **Avatar Link** allowed under **Privacy and safety**. See the [Reactions Guide](Reactions-Guide) and [Avatar Link Guide](Avatar-Link-Guide).

## Notifications pane

The bell in the header shows how many are unread. **Needs attention** lists things that want a decision, **Earlier** older ones. **Mark all read** clears the count, **Clear all** removes everything, **Dismiss** removes one. Tray notifications are a separate switch in [General](#general).

## Where your data lives

- **Settings and data**: your Windows roaming AppData, folder `MagicChatbox` (a custom profile uses `MagicChatbox-profile-N`). Settings, statuses, histories and reactions are in one database file. Sign-in tokens and keys inside it are encrypted for your Windows account.
- **Backups**: a **Backups** folder next to it. Backup files are not encrypted.
- **Logs**: a **Logs** folder. Exceptions can include local file paths that show your Windows account name; check a log before sharing.
- **Crash report**: after an unexpected close, the next start says **MagicChatbox closed unexpectedly last time**. The report is saved on your PC and nothing is sent. **Copy report** or **Open log folder** to share it.
- **Coming from 0.9**: the first start copies your data from the older `Vrcosc-MagicChatbox` folder and leaves it in place (**Your data was carried over**).

## Resetting

Every Options page has its own reset, asks first and says what it resets and keeps.

| Page | Button | What it resets |
|---|---|---|
| General | **Reset General…** | Switches and repeat choices. |
| Updates | **Reset Updates…** | Stable channel, test channel, startup check. |
| Hotkeys | **Reset Hotkeys…** | App shortcuts. Reaction shortcuts kept. |
| VRChat connection | **Reset connection settings…** | Fallback address, output port, microphone permission. |
| Privacy and safety | **Reset app permissions…** | Permissions back to **Not set**. |
| Backup and recovery | **Reset all saved statuses** | Saved statuses only. |

## Recipes

<details>
<summary><b>Try a new look without losing the old one</b></summary>

1. **Options**, **Appearance**, **Pick a look**: click a look to try it.
2. **Fine-tune**: nudge **Colour**, **Light or dark** and **Vividness**. Check **Readability** says comfortable.
3. Type a **Name for this look**, press **Save this look**. It joins **Your looks**.
4. Not happy? Select **Midnight** and do not save, or select your earlier saved look.

</details>

<details>
<summary><b>Keep the app light while you play VR</b></summary>

1. **Options**, **Appearance**, **Performance**: leave **Turn it on by itself while VR is running** on, or switch on **Reduced visuals** yourself.
2. Set **Effects** to **Subtle** or **Off** for a calmer window.
3. **Options**, **General**, **VR and SteamVR**: switch on **Start MagicChatbox when SteamVR starts** so it opens straight to the tray.

</details>

<details>
<summary><b>Experiment with settings, then undo everything</b></summary>

1. **Options**, **Backup and recovery**, **Backups**: type a **Backup note** such as "before experiments", press **Back up now**.
2. Change what you like.
3. To go back: find that backup in the list, press **Inspect** to check it, then **Restore**. A safety backup of the current state is made first and the app restarts.

</details>

<details>
<summary><b>Update on your own terms</b></summary>

1. **Options**, **Updates**: set **Stable releases** to **Tell me**.
2. When the **Update available** badge shows, press **Read release notes**.
3. Press **Back up now** on **Backup and recovery**, then **Update now**.
4. If something feels off, **Go back to the previous version** keeps your settings.

</details>

## Troubleshooting

<details>
<summary><b>The language did not change</b></summary>

Restart MagicChatbox. Use **Restart now** when the page offers it.

</details>

<details>
<summary><b>A shortcut does nothing</b></summary>

Another app may hold it: the page says **Blocked by another app**. Pick other keys. For Alt+X also check **Open the quick message with Alt+X**.

</details>

<details>
<summary><b>The update is refused or the new version does not start</b></summary>

Refused: the folder cannot be written to; move the file somewhere your account can write. Not starting: the previous version is put back automatically and the next start warns you.

</details>

<details>
<summary><b>MagicChatbox could not start</b></summary>

The screen says why and offers **Open data folder**, **Open logs** and **Try again**. Common causes: a read-only data folder, or the folder in use by another program. If it says to close MagicChatbox (classic), close the earlier app first.

</details>

## Related
[Getting Started](Getting-Started-Guide) · [Troubleshooting](Troubleshooting-Guide) · [FAQ](FAQ-Guide) · [Themes and Looks](Themes-and-Looks-Guide) · [Reactions](Reactions-Guide) · [Accounts and keys](Accounts-and-Keys-Guide)

---

← [Accounts and keys](Accounts-and-Keys-Guide)  ·  **[Troubleshooting](Troubleshooting-Guide) →**
