> [!NOTE]
> This page is for the **Classic app (0.9.x)**. Using MagicChatbox 1.1? See the [new app guides](Home).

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

  1. **Look up friendlier app names** — a cleaner, more descriptive name than the raw process name.
  2. **Show the window title as well as the app name** — this one gates everything below it.
  3. **Turn the title on by itself for apps you have not used before** — new apps show their title straight away instead of staying hidden.
  4. **Show titles while you are in VR too**.
  5. **Shorten long titles**, with **Cut titles after this many characters**. Default **35**.
  6. **Name the app, not just 'On desktop'**.
  7. **Name the app while you are in VR**.

<br>

- Two boxes set the wording itself, each with its own live preview:

  1. **What the line says on desktop** — default `On desktop`.
  2. **What the line says in VR** — default `In VR`.

<br>

---

## `Privacy`

- Per-app privacy is the point of this section. Any app can be marked private, and it will never reveal its title.

  1. **Private** — mark an app private in the list below. Its real title is replaced.
  2. **Private name** and **Private name (VR)** — what is shown instead. Default `🔒 App`.
  3. **Show nothing at all for apps marked private** — instead of showing a stand-in, print nothing while a private app is focused.
  4. **Call it instead** — display a name you choose in place of the real one, for any app.

<br>

> [!TIP]  
> **Show nothing at all for apps marked private** is the stricter option. A stand-in still tells the room you switched to something you are hiding; showing nothing says nothing at all.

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

- The app list holds everything Window Activity has seen, so you can tune each entry. It is sortable by **App**, **Focused**, **Friendly name**, **Show title**, **Private** and **Call it instead**.

<br>

  1. **Find an app** — search by process name or by the name you gave it.
  2. **Important only** — show just the apps you have changed settings for, or used more than once.
  3. **Used at least** — hide apps you have only focused a handful of times.

<br>

- **Forget apps you have used** offers three different clean-ups, and the difference matters:

<br>

  | Button | What it removes |
  | ------------- | ------------- |
  | **Smart** | Apps focused fewer than 15 times that you never configured. The safe everyday option. |
  | **Keep only the ones I changed** | Everything you never configured, however often you used it. |
  | **Reset** | The entire list, including your private marks and custom names. Asks first. |

<br>

> [!CAUTION]  
> **Reset** throws away your per-app privacy settings along with the list. If you have marked apps private, use one of the other two.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
