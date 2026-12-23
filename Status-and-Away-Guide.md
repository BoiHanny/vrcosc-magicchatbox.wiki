> [!NOTE]
> This page is for **MagicChatbox 1.1**, the new Windows app. Looking for the Classic app (0.9.x)? See the [Wiki home](Home).

# Status and Away Guide

[Home](Home) › [All guides](Guide-Directory) › First steps

> **In short:** **Status** is a line of your own text in the chatbox. Save several, rotate through them, and let live values (song, time, heart rate) sit inside. **Away** swaps your status for an away message when you stop using the keyboard and mouse, or when VRChat says you are AFK.

| You need | Time | Account |
|---|---|---|
| The Chatbox switch on and a Status line in your Composer layout | 3 minutes | None |

![The Status tile on the Integrations page, showing the current status](images/app/cx-status.webp)

## Quick start
1. Open the **Status** page.
2. Type in **Write a new status...** and press **Enter**. It goes into the set you are in.
3. To rotate several, mark each with the heart (**In the rotation**), then turn **Auto-cycle** on.
4. For away: open **Options**, **Away**, check **Show an away message when I stop moving** is on, and set **Count me as away after** (default 120 seconds).
5. Done: your status shows in the chatbox. Stop touching the keyboard and mouse and your away message takes its place.

If you see "Your layout has no Status line yet.", add the Status line in the Composer first.

## What you can do with it
- **Sets**: group statuses by mood ("chill", "events"). A new profile has a set called "Start here" and a **Default** set.
- **Auto-cycle**: statuses take turns, in order or at random.
- **Live values**: **Add a value** puts the song, the time and more into the text. A value that is **not reporting** blanks that part, or skips the line.
- **Animated lines**: each set can choose how an animation and the status time work together.
- **Your own icon**: 💬 in front, or an icon from your own list that changes each time.
- **Import and export**: share statuses as `.json` or `.xml`.
- **Away messages**: built-in ways (Classic, Plain, Small caps, Back soon, Dozing off, Touching grass, At the gym, Coffee run, In the shower) or your own.
- **Follow VRChat's AFK**: headset off, system menu open or End pressed.
- **A theme of its own** for the status line: [Themes and Looks](Themes-and-Looks-Guide).

## Settings, tab by tab

<details>
<summary><b>Status page</b>: sets, statuses, timing</summary>

![The Status set card in the Live panel, with Auto-cycle on](images/app/ui-status-set-card.webp)

| Control | What it does | Default |
|---|---|---|
| **Write a new status...** | Type and press **Enter** (or **Create**). The count turns amber when the text needs a change. | n/a |
| **Status set** menu | Pick a set, or **All sets** to see everything (this also clears the one-set pin). | All sets |
| **Auto-cycle** | Takes turns showing the statuses in the rotation. | On in a new profile |
| **Playback order** / **Random order** | Top to bottom, or random. | Playback order |
| **New set** | Name it and choose how it cycles: **In the rotation**, **Only rotate this set** (Auto-cycle plays just this set until you choose another), or **Not in the rotation** (saved, skipped by Auto-cycle). | n/a |
| **Showing now** | Marks the status in the chatbox input. The Chatbox switch decides whether it reaches VRChat. | n/a |
| Drag, **Move earlier**, **Move later** | Rearrange. The buttons work only with random order off. | n/a |
| **Add a value** | Puts a live value into the text. | n/a |
| **Duplicate**, **Copy**, **Paste**, **Export**, **Import** | Import adds to the set you are in. | n/a |
| Delete | Asks first, and you can undo right after. The **Default** set cannot be renamed or deleted; deleting another set moves its statuses to Default. | n/a |

**Timing for animated lines.** Each set can use its own timing, or the default from Options, Chatbox editor, Editor, Advanced.

| Timing | What happens |
|---|---|
| Use the status time | Each line stays for the status time. The animation is cut short if it does not fit. |
| Follow the status time | The animation speeds up or slows down to end just before the line goes. |
| Finish the animation, then keep the status time | The animation always plays to the end, then the line stays for the status time or longer. |
| Go to the next when the animation ends | The next line comes as soon as the animation ends. The status time is only an upper limit. |

</details>

<details>
<summary><b>Options, Status</b>: icons and taking turns</summary>

![Options, Status](images/app/t-status.webp)

| Setting | What it does | Default |
|---|---|---|
| Put an icon in front of my status | Shows 💬 before your status unless your own icons are on. | On |
| Use my own icons, a different one each time | Uses an icon from your list instead of 💬. | Off |
| Keep changing the icon, even while the status stays the same | Off changes the icon only when a different status comes up. Needs your own icons on. | On |
| Change the icon every | Seconds, 0.7 to 30. Never faster than the chatbox update. | 2 |
| Your icons | Your list, separated by commas. Each icon gets a turn before any repeats. | Empty |
| Skip statuses with unavailable values | If a value has no data, the next eligible status is used. The skipped one is tried again on a later turn. | Off |
| Take turns showing every status marked 💛 | This is Auto-cycle. Without it, only the status you picked shows. | Off (a new profile starts with it on) |
| Pick them in a random order rather than top to bottom | Statuses not shown for a while are more likely next. | Off |
| Move to the next one every | Whole seconds. | 5 |
| Reset status options… | Restores icon switches, shuffle timing and turn-taking. Your icons, statuses and the Status on/off switch are kept. | n/a |

Flowers or other marks around your status come from the Composer theme or effect, not from these icons.

</details>

<details>
<summary><b>Options, Away: When I stop moving</b></summary>

![Options, Away](images/app/t-afk.webp)

| Setting | What it does | Default |
|---|---|---|
| Show an away message when I stop moving | The main switch. | On |
| Go away when VRChat says I am AFK | VRChat marks you AFK when you take off your headset, open its system menu or press End. You come back when VRChat says so, unless you set the away yourself. MagicChatbox cannot change your AFK state in VRChat. | On |
| When VRChat says I am away | **Keep showing**, **Pause the chatbox** or **Show a short away line**. Needs the VRChat switch above. | Keep showing |
| The short away line | The text for "Show a short away line". | 💤 AFK |
| Count keyboard and mouse idle time | Turn off to go by VRChat alone. | On |
| Do this while I am in VR too | You may look away in VR if you do not use the keyboard or mouse. | Off |
| Count me as away after | Seconds, 5 to 86400. | 120 |
| Write the h, m and s small, like 12ᵐ | Small letters for the time away. | On |
| Say I am away regardless | Shows the away message even while you are active. Resets when MagicChatbox closes. | Off |
| Reset away… | Restores the switches above and the timeout. Your ways of saying it, and the one in use, are kept. | n/a |

> [!NOTE]
> Away uses the **AFK Sensor** permission. It reads the time of your last keyboard or mouse input only. No keystrokes or mouse positions are recorded.

</details>

<details>
<summary><b>Options, Away: Your away messages</b>: pick, copy and write your own</summary>

![The away settings](images/app/core-away-settings.webp)

| Setting | What it does |
|---|---|
| The way in use | Pick one. The **With 12 minutes away** line shows how it will read. |
| Duplicate | Built-in ways cannot be edited. Duplicate one to make your own. |
| Call it | The name of your way. |
| Starts with / The text in front | An icon or text at the start. |
| With the time / The message with the time | The text shown with the time away. |
| Without the time | The text when no time is shown. |
| Delete… | Removes your way. Built-in ways stay. No Undo. |
| Save to a file / Load from a file | Share a way. |
| Make fancy text | Type text, pick a look and drag the result into a box above. Letters it cannot style stay as they are. Buttons: **Use it with the time**, **Use it without the time**, **Use it at the start**. |

Type `\n` for a new line. The Classic way reads like "ᶜᵘʳʳᵉⁿᵗˡʸ AFK ᶠᵒʳ 12ᵐ".

</details>

## What gets sent
<details>
<summary>Chatbox lines</summary>

- **Status**: one chatbox line (`/chatbox/input`) with the icon in front if you chose one. It counts toward the 144 character limit. See [Chatbox Guide](Chatbox-Guide).
- **Away**: your away message goes into the chatbox instead of your status.
- Neither sends avatar parameters.

</details>

## Recipes

<details>
<summary><b>A status that shows what you are listening to</b></summary>

1. On the Status page write a status, then choose **Add a value** and pick the song from [Spotify](Spotify-Guide).
2. Turn on **Skip statuses with unavailable values** under Options, Status, so the line is skipped when nothing plays.
3. Keep a plain status in the same set to show in those moments.

</details>

<details>
<summary><b>Moods: one set for chilling, one for events</b></summary>

1. Choose **New set**, name it "Events", and pick **Only rotate this set** when you are at one.
2. Add short statuses. Keep the other set for everyday.
3. Switch back with **All sets** when the event is over.

</details>

<details>
<summary><b>Counting your time away</b></summary>

1. Pick **Back soon** or **Coffee run** as **The way in use** under Options, Away.
2. Keep **Write the h, m and s small** on.
3. Turn on **Say I am away regardless** to test it, then turn it off.
4. Add a [counter](Counters-Guide) of "Times away" with a [reaction](Reactions-Guide) if you want a total.

</details>

<details>
<summary><b>Quiet chatbox while you are AFK in VRChat</b></summary>

1. Under Options, Away set **When VRChat says I am away** to **Pause the chatbox**.
2. Keep **Go away when VRChat says I am AFK** on.

</details>

## Troubleshooting

<details>
<summary><b>Status does not change</b></summary>

Check **Auto-cycle** is on and more than one status is in the rotation.

</details>

<details>
<summary><b>A status is skipped</b></summary>

It may use a value that is not reporting. Turn off **Skip statuses with unavailable values**, or fix the source.

</details>

<details>
<summary><b>"The action could not be completed. Your text was kept." or "The saved library is full."</b></summary>

Try again; your text stays in the box. If the library is full, delete statuses or sets you no longer need.

</details>

<details>
<summary><b>Away does not start</b></summary>

Check the timeout, that the AFK Sensor permission is allowed, and that **Count keyboard and mouse idle time** is on. If your away message never shows, check the Chatbox switch.

</details>

<details>
<summary><b>Away starts while I play in VR</b></summary>

Away counts keyboard and mouse only. Leave **Do this while I am in VR too** off, or lengthen the timeout.

</details>

<details>
<summary><b>Away never ends</b></summary>

Move the mouse or press a key. If you set it with **Say I am away regardless**, turn that off.

</details>

## Related
[Chatbox Guide](Chatbox-Guide) · [Themes and Looks](Themes-and-Looks-Guide) · [Counters](Counters-Guide) · [Reactions](Reactions-Guide) · [Spotify](Spotify-Guide)

---

← [Chatbox](Chatbox-Guide)  ·  **[Themes and Looks](Themes-and-Looks-Guide) →**
