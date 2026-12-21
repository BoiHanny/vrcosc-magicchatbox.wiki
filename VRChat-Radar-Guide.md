# VRChat Radar

[Home](Home) › [All guides](Guide-Directory) › Tools

> **In short:** Shows your world, how many people are there, who arrives or leaves and when you take a photo, in your chatbox, by reading VRChat's own log. It can also flash a parameter on your avatar when you take a photo.

| You need | Time | Account |
|---|---|---|
| The **VRChat Log Reader** permission and VRChat on this PC | 3 minutes | None |

![The VRChat radar Lines tab](images/app/t-vrc-radar--lines.webp)

## Quick start
1. Open **Integrations**, find the **VRChat radar** tile and switch it **ON**. If asked, choose **Allow and turn on**.
2. Click **Settings**. The tabs are **Start**, **Lines**, **People** and **Session**.
3. On **Lines**, pick **Which line to show** and a **ready-made layout**.
4. Start VRChat. The radar reads the end of VRChat's newest log file to learn where you are.
5. Done: the chatbox shows a line such as `👑 🌎 Sample World | 👥 7 | Friends+ EU`.

## What you can do with it
- **World line**: world, people count, instance type and region. [See Lines](#lines).
- **Join and leave notices**. Their names go above your head for a few seconds.
- **Photo notice** when you take a picture.
- **World loading progress**.
- **"Here again" notice** for people you have met before. [See People](#people).
- **Performance shield warning** when an avatar is blocked.
- **Session totals** each time you change world. [See Session](#session).
- **Camera flash parameter** on your avatar when you take a photo.
- **Your own wording** for every notice.

## Settings, tab by tab

<details>
<summary><b>Start</b>: switch and reset</summary>

![Options, VRChat radar, Start](images/app/t-vrc-radar--start.webp)

| Setting | What it does | Default |
|---|---|---|
| VRChat radar on or off | The same switch as on the tile. | Off |
| Turn the radar on / Turn the radar off | Start or stop the radar. | Buttons |
| Reset the radar… | Restores every radar option, duration, wording and route to defaults. The tile switch is kept. | Button |

</details>

<a id="lines"></a>

<details>
<summary><b>Lines</b>: what the radar says</summary>

![Options, VRChat radar, Lines](images/app/t-vrc-radar--lines.webp)

| Setting | What it does | Default |
|---|---|---|
| Which line to show | **Always show where I am**, **Only speak up when something happens**, **Show where I am, and interrupt for events**, **Only speak up when people come and go**, or **Just the world name and how many people**. | Show where I am, and interrupt for events |
| Say whether the room is public, private or a group | Adds the instance type. | On |
| Say which part of the world the room is hosted in | Adds the region. | On |
| Start from a ready-made layout | **Detailed**, **With Owner**, **Compact**, **Full Stats**, **Session**, **Multi-line**, **Minimal**, **World Host**, **Host Stats** or **Event Host**. Fills in the world line. Editing the wording clears the choice. | Detailed |
| Say when someone walks in | Their name goes above your head for a few seconds, where everyone in the room can read it. | On |
| Say when someone leaves | Leave notice. | On |
| Say when I take a photo | Photo notice. | On |
| Show how far a world has loaded | Loading progress. | On |
| Warn when the performance shield blocks an avatar | Warning line. | On |
| Set off a camera flash when I take a photo | Sets an avatar parameter briefly. See "What gets sent". | Off |
| Name the avatar listens for | The parameter to flash. Ask the avatar's maker for the exact name. | `/avatar/parameters/CameraFlash` |
| How long each notice stays up | Seconds before the world line returns. | Arrival or departure 4, screenshot 4, world download 8, "here again" 5, session totals 15, blocked avatar 6 |
| Wording | Your own words for each notice, plus **Mark in front of the instance master**. | See below; mark 👑 |

Default wording:

| Notice | Default |
|---|---|
| The world line | `{master}🌎 {world} \| 👥 {count} \| {type} {region}` |
| Someone arrived | `👋 {user} joined!` |
| Someone left | `🏃 {user} left` |
| You took a photo | `📸 *Click!* Just took a picture!` |
| World download progress | `⏳ Loading world... {size}MB @ {speed}MB/s` |
| Somebody is here again | `👀 {user} is here again!` |
| Session totals | `📊 {worlds} worlds \| {players} players met \| Peak: {peak_session}` |
| Avatar blocked | `⚠️ Avatar blocked by performance shield` |

</details>

<a id="people"></a>

<details>
<summary><b>People</b>: running into the same people</summary>

![Options, VRChat radar, People](images/app/t-vrc-radar--people.webp)

| Setting | What it does | Default |
|---|---|---|
| Notice people who turn up in more than one room with me | Starts tracking repeat meetings. | Off |
| Only count it if it happens within | Minutes. Needs the switch above. | 5 |
| Say when somebody is here again | Needs the first switch on. | On |
| Keep a list of them here while I play | Nothing is sent anywhere. The list is cleared when you close MagicChatbox. | Off |
| Only list people I have met at least | Times. Needs the list switch. | 2 |

The list **People you keep running into** shows **Who**, **Last seen in**, **Times met** and **Time together**.

</details>

<a id="session"></a>

<details>
<summary><b>Session</b>: stopping and totals</summary>

![Options, VRChat radar, Session](images/app/t-vrc-radar--session.webp)

| Setting | What it does | Default |
|---|---|---|
| Also check whether VRChat is still open | Helps MagicChatbox notice when you quit. | On |
| Call it a night after nothing happens for | Minutes. After this long with no activity the session ends and counters restart next time. | 15 |
| Put the session totals in the chatbox each time I change world | Shows the totals line. | Off |
| How much of VRChat's log to read back through at startup | MB. Reading further back knows your world at start; reading less is faster and lighter. | 10 |

</details>

## What gets sent
<details>
<summary>Chatbox text, the avatar parameter and what is read</summary>

**Chatbox text.** The notices above. Other people's display names appear in join and leave notices, and VRChat shows your chatbox to everyone in the instance.

**Avatar OSC parameter.** Only if you turn on **Set off a camera flash when I take a photo**. When you take a photo, the radar sets your chosen parameter (default `/avatar/parameters/CameraFlash`) to true for about 150 milliseconds, then back to false. It shows nothing in the chatbox and does nothing on avatars that do not listen for that name.

**What is read:** VRChat's newest log file, read-only: world and instance, joins and leaves, photos, world downloads and avatars VRChat refused to load. Other players' names and IDs, your list of people met again and the counters stay in memory only. A small session record is saved about every 30 seconds without encryption.

</details>

## Recipes

<details>
<summary><b>A photo flash on your avatar</b></summary>

1. On **Lines**, turn on **Set off a camera flash when I take a photo**.
2. Ask the avatar's maker for the parameter name and put it in **Name the avatar listens for**.
3. Take a photo in VRChat.
4. Result: the parameter pulses for about 150 ms, so a flash on your avatar can react. Avatars without that parameter ignore it. See [Avatar Link](Avatar-Link-Guide) for how parameters reach the avatar.

</details>

<details>
<summary><b>A quiet private hangout</b></summary>

1. On **Lines**, turn off **Say when someone walks in** and **Say when someone leaves**.
2. Set **Which line to show** to **Just the world name and how many people**.
3. Result: no names above your head, only the world and the head count.

</details>

<details>
<summary><b>Spot the people you keep meeting</b></summary>

1. On **People**, turn on **Notice people who turn up in more than one room with me** and **Keep a list of them here while I play**.
2. Leave **Say when somebody is here again** on.
3. Result: a `👀 <name> is here again!` notice, and a list of repeat visitors that clears when you close MagicChatbox.

</details>

<details>
<summary><b>An end-of-night summary</b></summary>

1. On **Session**, turn on **Put the session totals in the chatbox each time I change world**.
2. Lower **Call it a night after nothing happens for** if sessions linger.
3. Result: a totals line such as `📊 3 worlds | 12 players met | Peak: 18` each world change.

</details>

## Troubleshooting

<details>
<summary><b>Nothing shows</b></summary>

Check that the radar is on and the **VRChat Log Reader** permission is allowed. See [Privacy and permissions](Privacy-and-Permissions).

</details>

<details>
<summary><b>The world is wrong at start</b></summary>

Raise **How much of VRChat's log to read back through at startup**.

</details>

<details>
<summary><b>The camera flash does nothing</b></summary>

Check the parameter name with the avatar's maker. Only avatars that listen for it react.

</details>

<details>
<summary><b>A session never ends</b></summary>

Lower **Call it a night after nothing happens for** and keep **Also check whether VRChat is still open** on.

</details>

<details>
<summary><b>My chatbox is too crowded</b></summary>

Switch **Which line to show** to **Only speak up when people come and go**, or **Just the world name and how many people**.

</details>

## Related
[Integrations](Integrations-Guide) · [Avatar Link](Avatar-Link-Guide) · [Counters](Counters-Guide) · [Privacy and permissions](Privacy-and-Permissions)

---

← [Window Activity](Window-Activity-Guide)  ·  **[Discord](Discord-Guide) →**
