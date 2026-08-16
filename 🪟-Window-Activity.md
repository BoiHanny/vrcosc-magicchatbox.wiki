# **Window Activity**
## Show whether you are in VR or on desktop, and which app you are focused on.

**Window Activity** tells the room whether you are in VR or at your desk, and can name the application you currently have focused. It is the integration people use to explain why they are quiet — you are in Unity, or Blender, or a game.

<img alt="Window Activity overview" src="https://github.com/user-attachments/assets/ba03f9c5-9358-44bd-88f2-c65c8b41d9ab" />

<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-window-activity.png" alt="The Window activity section in Options" width="900" />

<sub>The Window activity section in Options.</sub>

<details>
<summary><b>See the rest of this section</b></summary>
<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-window-activity-2.png" alt="The Window activity section in Options (continued)" width="900" />

</details>

<br>

---

## `What do I need?`

- Nothing external. It reads the focused window locally.

  1. Enable **Window Activity** on the **Integrations** tab.
  2. Approve the 📋 **Window Activity** permission when MagicChatbox asks for it.

<br>

> [!IMPORTANT]  
> This integration needs the 📋 **Window Activity** permission, because it reads the titles of windows you have open. If you decline, the integration switches itself back off. You can grant it later under **Options → Privacy**.

<br>

> [!CAUTION]  
> Window titles frequently contain more than an app name — document names, video titles, private channels. Before enabling this in public instances, read the **Privacy** and **Content filter** sections below. They exist for exactly this reason.

<br>

---

## `Mode text`

- What gets shown for each mode. All four strings are editable.

  1. **VR mode style** — the text used when you are in VR. Default `In VR`.
  2. **Desktop mode style** — the text used at your desk. Default `On desktop`.
  3. **VR focus title** and **Desktop focus title** — the small connecting text placed before the app name, so the line reads naturally.
  4. **Show focused app** — the master toggle for naming the app at all.

<br>

<img alt="Window Activity options" src="https://github.com/user-attachments/assets/5f198aa6-aded-4a8d-9b48-ada7cf0f4424" />

<br>

---

## `App display options`

  1. **Enhanced hook** — capture application names more accurately, giving a cleaner, more descriptive name than the raw window title.
  2. **Title scan** — read the window title in addition to the process name.
  3. **Auto show title on new app** — when you switch apps, show the new title automatically instead of keeping it hidden.
  4. **Show info in VR mode** — also name the focused app while you are in VR, not just on desktop.
  5. **Limit title length** — cap how much of the title is printed. Default maximum is **35 characters**.

<br>

---

## `Privacy`

- Per-app privacy is the point of this section. Any app can be marked private, and it will never reveal its title.

  1. **Private** — mark an app private. Its real title is replaced by a placeholder.
  2. **Private name** — the placeholder shown on desktop. Default `🔒 App`.
  3. **Private name (VR)** — the placeholder shown in VR. Default `🔒 App`.
  4. **Hide output when private app** — instead of showing a placeholder, print nothing at all while a private app is focused.
  5. **Custom app name** — display a name you choose in place of the real one, for any app.

<br>

> [!TIP]  
> **Hide output when private app** is the stricter option. A placeholder still tells the room you switched to something you are hiding; hiding the output says nothing at all.

<br>

---

## `Content filters and regex`

- Filters clean up noisy titles — stripping the ` - YouTube` or ` — Visual Studio` suffixes so only the useful part remains.

  1. **Enable title filters** — turn the filter system on.
  2. **Content filter** — per-app include or exclude rules.
  3. **Custom regex** — a per-app regular expression, for when one app needs special handling.
  4. **Use global regex** — apply one rule to every app instead of configuring them individually.
  5. **Global regex** — the shared rule. Global rules can be added, disabled individually, or removed.
  6. **Show regex column** — reveal the regex column in the app list so you can see what is applied where.

<br>

> [!NOTE]  
> Global rules use a `pattern => replacement` form, where `$1` and `$2` are the captured groups. The shipped default strips trailing ` - Something` segments from titles, which is what turns `My Document - Word` into `My Document`.

<br>

---

## `App management`

- The app list holds everything Window Activity has seen, so you can tune each entry.

  1. **Filter apps** — search by process name or by the custom name you gave it.
  2. **Min focused** — only list apps you have focused at least this many times, to hide one-off noise.
  3. **Focused** — how many times each app has been focused.
  4. **Cleanup action** — clear out the list, with **Keep apps with settings** so your configured apps survive the cleanup.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
