# Window Activity

[Home](Home) › [All guides](Guide-Directory) › Tools

> **In short:** Tells your chatbox which app is in front, for example `On desktop ⁱⁿ Firefox`, and, only if you turn titles on, what that window is called. You decide about titles, private apps and rewrite rules.

| You need | Time | Account |
|---|---|---|
| The **Window Activity** permission | 3 minutes | None |

![What people see](images/app/t-window-activity--what-people-see.webp)

## Quick start
1. Open **Integrations** and find the **Window activity** tile. Switch it **ON**. If asked, choose **Allow and turn on**.
2. Click **Settings**. On **What people see**, decide about titles first (see the note below).
3. Switch between a few windows. They show up on **Apps you have used**.
4. For each chat or private app, turn on **Private** in its row.
5. Done: the chatbox shows `On desktop ⁱⁿ <app>`, and private apps show `🔒 App`.

> [!NOTE]
> Window titles can reveal file names and who you chat with. Check what the line shows before going into a busy instance. On the tile, **APP IN VR** includes the app name while you are in VR. Page titles only show for normal Microsoft Edge windows. Private Edge windows and all other browsers, such as Chrome and Firefox, show only the app name, because MagicChatbox cannot tell if their window is private.

## What you can do with it
- **Friendly app names**: Discord, not its file name. [See What people see](#what-people-see).
- **Titles on or off**, per app or for all. [See Apps you have used](#apps-you-have-used).
- **Private apps** that show a stand-in, or nothing at all.
- **Your own wording** for the desktop and VR lines. [See How the line reads](#how-the-line-reads).
- **Rewrite titles** with a rule, or cut out words. [See Hide and rewrite](#hide-and-rewrite).
- **Name your own MagicChatbox page** while the app is in front.
- **Clean the app list** with Smart, keep-changed or empty.

## Settings, tab by tab

<a id="what-people-see"></a>

<details>
<summary><b>What people see</b>: names and titles</summary>

![Options, Window activity, What people see](images/app/t-window-activity--what-people-see.webp)

| Setting | What it does | Default |
|---|---|---|
| Look up friendlier app names | Shows the app's real name, like Discord, not its file name. | On |
| Show the window title as well as the app name | Adds the window title. Titles can reveal file names and who you chat with. | On |
| Turn the title on by itself for apps you have not used before | New apps show their title. Apps already in the list keep their setting. | Off |
| Show which MagicChatbox page you are on | While MagicChatbox itself is in front, the line names its own page. | On |
| Show titles while you are in VR too | Off means only the app name shows in VR, whatever the list says. | Off |
| Shorten long titles | Cuts long titles. | On |
| Cut titles after this many characters | How long a title may be before it is cut. | 35 |
| Name the app, not just 'On desktop' | Adds the app name and the joining word to the desktop line. | On |

</details>

<a id="how-the-line-reads"></a>

<details>
<summary><b>How the line reads</b>: your own words</summary>

![Options, Window activity, How the line reads](images/app/t-window-activity--how-the-line-reads.webp)

Live examples are shown, such as **On desktop, with an app called Firefox:**.

| Setting | What it does | Default |
|---|---|---|
| Opening words (desktop) | The start of the desktop line. | `On desktop` |
| Joining word (desktop) | Shown only while the app is named. | `ⁱⁿ` |
| Private app name | What a private app shows instead of its name. | `🔒 App` |
| Name the app while you are in VR | Adds the app name to the VR line. | Off |
| In VR (opening words) | The start of the VR line. | `In VR` |
| Focusing in (VR joining word) | A small raised "focusing in", shown with the app name. | Small raised "focusing in" |

</details>

<a id="hide-and-rewrite"></a>

<details>
<summary><b>Hide and rewrite</b>: protect your titles</summary>

![Options, Window activity, Hide and rewrite](images/app/t-window-activity--hide-and-rewrite.webp)

| Setting | What it does | Default |
|---|---|---|
| Show a per-app rewrite box in the list below | Adds the **Rewrite** column to the app list. | Off |
| Rewrite every window title with one rule | One find-and-replace over every title before it is shown. | On |
| Rewrite rule | A regex pattern, or `pattern => replacement`. Empty keeps titles as they are. A built-in rule is filled in. | Built-in rule |
| Hide or cut parts of window titles | Turns on your own rules. | Off |
| Add a rule | Adds a rule for every app. Each has **Rule on**, **What the rule does** and **Words to match**. Choices: **Hide the whole title**, **Only show titles that match**, **Cut out the matching words**. | None |
| Show nothing at all for apps marked private | Hides a private app completely instead of showing your stand-in name. | Off |

Words that you cut stay cut, also when a rewrite rule changes the title. If the rewrite would bring them back, only the app name is shown. If a rule takes too long to finish, the title is hidden.

</details>

<a id="apps-you-have-used"></a>

<details>
<summary><b>Apps you have used</b>: the list</summary>

![Options, Window activity, Apps you have used](images/app/t-window-activity--apps-you-have-used.webp)

Apps appear here after you switch between a few windows. Find them with **Find an app**, **Important only** and **Used at least** (times).

| Column or action | What it does | Default |
|---|---|---|
| Focused | How often you focused the app. | n/a |
| Friendly name | The app's name as found. | n/a |
| Show title | Per-app switch for titles. | Follows your general choice |
| Private | Marks the app private. | Off |
| Call it instead | A name you choose. | Empty |
| What to hide / Rewrite… / Edit | Per-app hide mode (**Show as-is**, **Hide title**, **Only matches**, or cut words), words to hide, and a regex. | **Show as-is** |
| Remove rarely used apps (**Smart**) | Forgets apps switched to fewer than 15 times, unless private or renamed. | Button |
| Keep only the ones I changed | Forgets every app except private or renamed ones. | Button |
| Empty the app list | Forgets every app, with their private marks and names. It cannot be undone. Settings stay. | Button |

</details>

## What gets sent
<details>
<summary>Chatbox line and what is read</summary>

Chatbox text only: an opening word, a joining word and the app name (or your private stand-in). No avatar parameters.

Read: the title of the front window and the program that owns it (name, file path and file description). The app list is saved on your PC without encryption: for each app its name, how often you focused it, the title it had the first time and any custom name or filter. Nothing removes entries until you clean the list yourself.

</details>

## Recipes

<details>
<summary><b>Go public without leaking chats</b></summary>

1. On **Apps you have used**, mark Discord, browsers and chat apps **Private**.
2. On **Hide and rewrite**, turn on **Show nothing at all for apps marked private**.
3. Result: no trace of those apps in the chatbox.

</details>

<details>
<summary><b>App names only, no titles</b></summary>

1. On **What people see**, turn off **Show the window title as well as the app name**.
2. Keep **Look up friendlier app names** on.
3. Result: `On desktop ⁱⁿ Firefox` and nothing more.

</details>

<details>
<summary><b>Short, tidy titles for a stream</b></summary>

1. Keep **Shorten long titles** on and set **Cut titles after this many characters** to 20.
2. On **Hide and rewrite**, add a rule that cuts the matching words (for example a trailing app name).
3. Result: titles stay short and clean.

</details>

<details>
<summary><b>Show titles in VR for one app</b></summary>

1. Turn on **Show titles while you are in VR too**.
2. On **Apps you have used**, switch **Show title** off for every app except the ones you want shown.
3. Result: only chosen apps reveal a title in VR.

</details>

## Troubleshooting

<details>
<summary><b>The app list is empty</b></summary>

Apps appear after you switch between a few windows.

</details>

<details>
<summary><b>Titles do not show in VR</b></summary>

Turn on **Show titles while you are in VR too**.

</details>

<details>
<summary><b>The title is cut short</b></summary>

Raise **Cut titles after this many characters**, or turn off **Shorten long titles**.

</details>

<details>
<summary><b>A rewrite rule does nothing</b></summary>

Check the pattern. An empty rule keeps titles as they are.

</details>

<details>
<summary><b>An app shows its file name</b></summary>

Turn on **Look up friendlier app names** or use **Call it instead**.

</details>

## Related
[Integrations](Integrations-Guide) · [Status and Away](Status-and-Away-Guide) · [Privacy and permissions](Privacy-and-Permissions)

---

← [osu!](Osu-Guide)  ·  **[VRChat Radar](VRChat-Radar-Guide) →**
