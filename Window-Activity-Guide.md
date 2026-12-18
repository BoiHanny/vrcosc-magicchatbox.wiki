# Window Activity

Let your chatbox say which app you are using, without giving away what is inside it.

![The Window activity page](images/app/int-window-activity-page.webp)

## What it does

**Window activity** shows the app that is in front on your PC, for example `On desktop ⁱⁿ Firefox`. In VR it can show a line such as `In VR`, with or without the app name.

By default it shows the app name and trims window titles. You choose whether titles show at all, which apps are private, and how a title is cut. It shows the name of the app in front, never the page or the document, unless you turn titles on.

## Set it up

1. Open the **Integrations** page and find the **Window activity** tile.
2. Switch it **ON**. If it asks for access, choose **Allow and turn on**. (The permission is called **Window Activity** under **Privacy and safety**.)
3. Click **Settings**. There are four tabs: **What people see**, **How the line reads**, **Hide and rewrite** and **Apps you have used**.
4. On **What people see**, decide about titles first. See the tip below.
5. Switch between a few windows. Apps you use appear on **Apps you have used**.
6. For an app you want to keep private, turn on **Private** in its row.

On the tile, **APP IN VR** includes the app name while you are in VR.

> [!NOTE]
> Window titles can reveal file names and who you chat with. Check what the line shows before you go into a busy instance.

## Settings

![Options, Window activity](images/app/set-window-activity.webp)

### What people see

| Setting | What it does |
| --- | --- |
| Look up friendlier app names | Shows the app's real name, like Discord, not its file name. On by default. |
| Show the window title as well as the app name | Adds the window title. On by default. |
| Turn the title on by itself for apps you have not used before | New apps show their title. Apps already in the list keep their setting. Off by default. |
| Show which MagicChatbox page you are on | While MagicChatbox itself is in front, the line names its own page. On by default. |
| Show titles while you are in VR too | Off by default. Off means only the app name shows in VR, whatever the list says. |
| Shorten long titles | On by default. |
| Cut titles after this many characters | The default is 35. |
| Name the app, not just 'On desktop' | Adds the app name to the desktop line. On by default. |

### How the line reads

| Setting | What it does |
| --- | --- |
| Opening words (desktop) | Default `On desktop`. |
| Joining word (desktop) | Default `ⁱⁿ`. Shown only while the app is named. |
| Private app name | What a private app shows instead of its name. Default `🔒 App`. |
| Name the app while you are in VR | Adds the app name to the VR line. |
| In VR (opening words) | Default `In VR`. |
| Focusing in (VR joining word) | Default is a small raised "focusing in". |

The page shows a live example for each line, such as **On desktop, with an app called Firefox:**.

### Hide and rewrite

| Setting | What it does |
| --- | --- |
| Rewrite every window title with one rule | Runs one find-and-replace over every title. On by default, with a built-in rule you can see in **Rewrite rule**. |
| Rewrite rule | A regex pattern, or `pattern => replacement`. Empty keeps titles as they are. |
| Show a per-app rewrite box in the list below | Adds the **Rewrite** column to the app list. |
| Hide or cut parts of window titles | Turns on your rules. Off by default. |
| Add a rule | Adds a rule for every app. Each rule has **Rule on**, **What the rule does** and **Words to match**. Choices: **Hide the whole title**, **Only show titles that match** or **Cut out the matching words**. |
| Show nothing at all for apps marked private | Hides a private app completely instead of showing your stand-in name. Off by default. |

### Apps you have used

| Column or action | What it does |
| --- | --- |
| Show title | Per-app switch for titles. |
| Private | Marks an app private. |
| Call it instead | Gives the app a name you choose. |
| What to hide / Rewrite… / Edit | Per-app hide mode (**Show as-is**, **Hide title**, **Only matches**, or cut words), words to hide and a regex. |
| Find an app, Used at least | Filter the list. |
| Remove rarely used apps (**Smart**) | Forgets apps switched to fewer than 15 times, unless private or renamed. |
| Keep only the ones I changed | Forgets all but private or renamed apps. |
| Empty the app list | Forgets every app, including their private marks and names. It cannot be undone. Your settings stay. |

## What gets sent

Chatbox text only: an opening word, a joining word and the app name (or your private stand-in name). For example `On desktop ⁱⁿ Firefox`. No avatar parameters are sent.

What is read: the title of the window in front, and the program that owns it (name, file path and file description). The app list is saved on your PC without encryption. For each app it holds the name, how often you focused it, the title it had the first time and any custom name or filter. Nothing removes entries until you clean the list yourself.

## Tips

- Mark chat apps and anything private as **Private** before you stream or go into a public instance.
- If you want to be extra safe, turn on **Show nothing at all for apps marked private**.
- Leave **Show title** off in the app list for apps where the title gives too much away.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| The app list is empty | Apps appear after you switch between a few windows. |
| Titles do not show in VR | Turn on **Show titles while you are in VR too**. |
| The title is cut short | Raise **Cut titles after this many characters**, or turn off **Shorten long titles**. |
| A rewrite rule does nothing | Check the pattern. Empty keeps titles as they are. |
| An app shows its file name | Turn on **Look up friendlier app names** or use **Call it instead**. |

See also: [Integrations overview](Integrations-Guide).
