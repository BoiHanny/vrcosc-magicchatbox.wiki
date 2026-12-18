# Updates and Settings Guide

Keep MagicChatbox up to date, and find the settings for language, the tray, shortcuts, notifications, privacy, backups and resets.

## What it does

![Options, Backup and recovery](images/app/set-backup.webp)

![Options, Appearance: the app looks](images/app/set-appearance.webp)

![Options, General: language, chatting, window and tray](images/app/set-general.webp)

Everything on this page lives in **Options**. The pages in the list are **General**, **VRChat connection**, **Appearance**, **Hotkeys**, **Privacy and safety**, **Backup and recovery** and **Updates**, plus the pages for the chatbox and the integrations.

Press **Ctrl+F** in Options (or use **Search settings**) to find a setting by name. Try a word like `language`, `tray`, `update` or `hotkeys`.

## Updates

### Set it up

1. Open **Options**, then **Updates**.
2. Press **Check for updates**. The page shows **Installed version**, **Latest on GitHub** and the **Last successful check**.
3. When a newer version is ready, the header also shows an **Update available** badge.
4. Press **Update and restart**. MagicChatbox saves your changes and restarts. If the new version fails to start, the previous version is restored.

Before installing you can press **Read release notes** (or **View downloads on GitHub**) to see what changed.

> [!NOTE]
> Nothing is installed without your say-so. The check and the download are part of the Terms you accept, and they work even if Internet Access is not allowed. They only talk to this project's own releases on GitHub.

### Settings

| Setting | What it does |
|---|---|
| **Check automatically** | Checks at startup and while the app is open. Turn it off to check only when you press **Check for updates**. On by default. |
| **Stable releases** | **Ignore** ignores updates from this channel. **Tell me** lets you know when a new version is available and you choose when to update. **Auto-install** downloads and verifies updates in the background, then waits for you to restart. The default is **Auto-install**. |
| **Test versions** | The same three choices for early builds. These get new features first and may have rough edges. |
| **Create support report** | Makes a ZIP with diagnostics you can share with a developer. |
| **Download Windows Setup** | For a portable copy, or if you are coming from 0.9. Run Setup once to get Windows shortcuts and automatic updates. Your old copy stays in place. |
| **Go back to the previous version** | Restores the previous version, after you confirm in **Restore the previous version?**. Your saved settings are kept. |
| **Choose signed EXE or ZIP…** | Installs a signed update from a file you downloaded. |
| **Reset Updates…** | Resets the stable channel, the test channel and the startup check to their defaults. Saved sign-ins, backup retention and other preferences are kept. |

A **Show developer options** switch at the bottom reveals developer-only switches. Nothing changes unless you turn one on.

### What gets sent

The update check asks GitHub for the list of releases. Downloads come from this project's own releases (GitHub may hand the download on to its own download servers). Before it installs anything, MagicChatbox checks the file's size and fingerprint against what was offered. The new file is put next to the old one, the app restarts, and the old file is kept as a recovery copy. No administrator permission is asked. If the folder cannot be written to, the update is refused.

### Troubleshooting

- **The update is refused.** The folder the file sits in cannot be written to. Move the file to a folder your account can write to.
- **The new version does not start.** The previous version is put back, and the next start warns you. Open **Options**, **Updates** to see the details.
- **Update status is not available.** The check has not run yet. Press **Check for updates**.

## App settings

Open **Options**, then **General**.

### Settings

| Setting | What it does |
|---|---|
| **Language** | **Same as Windows**, **English**, or one of the shipped languages. Restart MagicChatbox to apply a new language. Your own text and names stay as you wrote them. Other languages are machine-made and may sound awkward in places. |
| **Start hidden in the tray** | Opens by the clock in the tray. Chatbox output follows its on/off setting. Off by default. |
| **Keep running when you close the window** | Closing hides the window to the tray. Otherwise closing stops chatbox output. Off by default. |
| **Hide to the tray when you minimise** | Sends the window to the tray when you minimise it. Off by default. |
| **Show tray notifications while you are in another window** | Shows tray notifications while you are in another window. On by default. |
| **Remind me that MagicChatbox is still running** | One reminder each time the window goes to the tray. On by default. |
| **Open the quick message with Alt+X** | Alt+X opens the quick message from anywhere. On by default. |
| **Warn me about hidden integrations** | Warns you when an enabled integration is hidden in the current mode. On by default. |
| **Keep the window in front of other windows** | Always on top. Off by default. |
| **Avoid repeats** and **Avoid repeats in status lines** | How hard random picks avoid repeating recent sounds and lines. The list resets when MagicChatbox restarts. |
| **Start MagicChatbox when SteamVR starts** | Opens straight to the tray when SteamVR starts. Off by default. |
| **Close it again when SteamVR closes** | Exits when SteamVR does. Only available when the previous switch is on. Off by default. |
| **Use VRChat's VR mode to detect VR** | While VRChat runs, it tells MagicChatbox whether you play in VR or on the desktop. On by default. |
| **Count the Oculus software as VR (experimental)** | Decides which VR or desktop integrations show when Oculus runs without SteamVR. On by default. |
| **Show the box at the bottom of the live panel** | The VRChat connection box view: **Full**, **Compact**, **Minimal** or **Hidden**. |
| **Reset General…** | Restores the switches and repeat choices on this page to their defaults. Language, OSC settings, credentials and other features are kept. |

> [!NOTE]
> **Start MagicChatbox when SteamVR starts** adds a small file called `magicchatbox.vrmanifest` to the SteamVR folder of the data folder and registers it with SteamVR. Turning the switch off removes the registration.

### Tray

The tray icon opens **Magic Tray**. It lets you open MagicChatbox, send a quick message, switch the chatbox output on or off, mark yourself away, cycle your status and control the music that is playing.

### Quick message

Press Alt+X from anywhere, type in the **Message for the chatbox** field, then press **Enter** to send or **Esc** to close it. If VRChat is not running, it tells you the message will not reach a chatbox yet.

## Hotkeys

Open **Options**, then **Hotkeys**.

![App shortcuts](images/app/trust-hotkeys-shortcuts.webp)

1. Click the shortcut you want to change.
2. Press the keys you want. **Esc** cancels. Moving focus away also cancels.
3. If another app already holds those keys, MagicChatbox says so. Pick other keys, or free them in that app.

| Shortcut | Default |
|---|---|
| **Toggle VRChat mic** | Alt+V |
| **Open the quick message** | Alt+X |
| **Start or stop dictating** | Not set |
| **Turn live captions on or off** | Not set |
| **Stop speaking** | Not set |
| **Clear my chatbox now** | Not set |

Shortcuts that are not set do nothing until you pick a key. Reaction shortcuts are listed under **Reaction shortcuts**. **Reset Hotkeys…** returns the app shortcuts to their defaults and keeps your reaction shortcuts.

> [!TIP]
> If Alt+X does nothing, check that **Open the quick message with Alt+X** is on in **General**.

## Notifications pane

The bell in the header shows how many notifications are unread (**{0} unread**, or **No unread notifications**). Open it to see them.

- **Needs attention** lists things that want a decision. **Earlier** lists older ones.
- **Mark all read** clears the unread count. **Clear all** removes everything. **Dismiss** removes one.
- **You're all caught up.** means there is nothing to show.

Tray notifications (while you are in another window) are a separate switch in **General**.

## The Changes tab

When you build a reaction and need to pick an avatar value, the value picker has a **Changes** tab (shortcut Alt+C), also called **Find by triggering**. It shows your avatar's values as they change, newest on top. Move a control on your avatar, then click the row that changed.

- **Search values** filters the list. **By value** and **Event log** switch the view.
- **Record** starts recording, **Stop** ends it, **Clear** empties it. Press Record, do the thing on your avatar, then Stop, and only what changed shows.
- **VRChat built-ins** are values VRChat sends for every avatar (velocity, gestures, visemes, tracking, scale). They are hidden until you show them.
- Rows are grouped as **Touch**, **Gestures & face**, **PhysBones** and **Menu toggles & sliders**.

This needs **Avatar Link** to be allowed in **Privacy and safety**. See the [Reactions Guide](Reactions-Guide).

## Terms, privacy and permissions

At the bottom of Options, the app reminds you that by using MagicChatbox you agree to the **Terms of Service** and the **Software License**. Both are shown in English, and the English text applies.

Open **Options**, then **Privacy and safety**.

- Each permission shows **Not set**, **Allowed** or **Blocked**. Use **Allow** or **Block** to change it. You are shown a short review of what changes first.
- Allowing or blocking a permission does not start an integration. You still turn each integration on yourself.
- The permissions include: **Internet Access**, **Hardware Monitor**, **Window Activity**, **Media Session**, **AFK Sensor**, **VR Tracker Battery**, **Network Statistics**, **Soundpad Bridge**, **VRChat Log Reader**, **VR Performance**, **Voicemod Control**, **OBS Studio** and **Avatar Link**.
- **Reset app permissions…** returns the permissions to **Not set**. Avatar Link choices, integration switches and saved credentials are kept.

| Permission | What it lets MagicChatbox do |
|---|---|
| **Internet Access** | Contact services used by enabled integrations and your reaction webhooks. Update checks and downloads work without it. |
| **Hardware Monitor** | Read CPU, memory, GPU and VRAM usage on this PC. |
| **Window Activity** | Read the name and title of the focused window through Windows accessibility. No screenshots. |
| **Media Session** | Read the title, artist and playback state of the media playing in Windows. |
| **AFK Sensor** | Tell when you last used the keyboard or mouse. It never records keystrokes. |
| **VR Tracker Battery** | Read headset, controller and tracker battery through SteamVR. |
| **Network Statistics** | Measure upload and download speed. It never reads packet contents. |
| **Soundpad Bridge** | Control Soundpad on this PC. |
| **VRChat Log Reader** | Read VRChat's local log for world, player and session events. The data stays on this PC. |
| **VR Performance** | Read SteamVR frame timing and dropped frames. |
| **Voicemod Control** | Control Voicemod on this PC. |
| **OBS Studio** | Read OBS status and control scenes, recording and streaming. |
| **Avatar Link** | Read your worn avatar's parameters and use the controls you approve. Chatbox text and microphone presses are separate. |

## Where your data lives

- **Settings and data.** In your Windows roaming AppData, in a folder called `MagicChatbox`. A custom profile uses `MagicChatbox-profile-N`. Your settings, statuses, histories and reactions are in one database file there. Sign-in tokens and keys inside it are encrypted for your Windows account.
- **Backups.** In a **Backups** folder next to it. The backups are not encrypted as files, so keep them private.
- **Logs.** In a **Logs** folder. Each line has a time, a level and a message. Exceptions include local file paths, which show your Windows account name. Check a log before you share it.
- **Crash report.** If MagicChatbox closes unexpectedly, the next start says **MagicChatbox closed unexpectedly last time**. A report is saved on your PC and nothing is sent anywhere. You can **Copy report** or **Open log folder** to share it with whoever is helping you.
- **Coming from 0.9.** The first start copies your data from the older `Vrcosc-MagicChatbox` folder and leaves it in place. You see **Your data was carried over**.

### Backup and recovery

Open **Options**, then **Backup and recovery**.

| Setting | What it does |
|---|---|
| **Back up now** | Makes a backup of your saved settings, statuses and reactions. Add a note to tell backups apart. Manual backups stay until you delete them. |
| **Automatic backups to keep** | How many automatic backups to keep (1 to 100). **Apply retention** applies it, and **Clean up** shows a plan first. Cleanup never removes manual, safety, import or the newest verified backups. |
| **Inspect** | Look inside a backup before you restore or delete it. It never changes the backup. |
| **Restore** | Replaces your saved data with the backup. A safety backup is made first and MagicChatbox restarts. |
| **Delete** | Permanently deletes one backup. This cannot be undone. |
| **Open data folder**, **Open backups folder**, **Open log folder** | Opens the folder in Windows. |
| **Reset all saved statuses** | Deletes all saved statuses and brings back the built-in ones. Settings, sign-ins and credentials are kept. It asks first and cannot be undone. |

## Resetting

Every Options page has its own reset and asks you to confirm. Each one says what is reset and what is kept.

| Page | Button | What it resets |
|---|---|---|
| General | **Reset General…** | The switches and repeat choices on the page. |
| Updates | **Reset Updates…** | Stable channel, test channel and startup check. |
| Hotkeys | **Reset Hotkeys…** | App shortcuts. Reaction shortcuts are kept. |
| VRChat connection | **Reset connection settings…** | Fallback address, output port and the microphone permission. |
| Privacy and safety | **Reset app permissions…** | Permissions go back to **Not set**. |

## Troubleshooting

- **The language did not change.** Restart MagicChatbox. Use **Restart now** when the page offers it.
- **A shortcut does nothing.** Another app may hold it. The Hotkeys page says **Blocked by another app**. Pick other keys.
- **MagicChatbox could not start.** The screen says why and offers **Open data folder**, **Open logs** and **Try again**. Common causes are a read-only data folder, or the data folder in use by another program.
- **A message says to close MagicChatbox (classic) first.** The earlier app uses the same settings. Close it, then start the new one.
- More help: [Troubleshooting Guide](Troubleshooting-Guide) and [FAQ Guide](FAQ-Guide).

Back: [Getting Started Guide](Getting-Started-Guide).
