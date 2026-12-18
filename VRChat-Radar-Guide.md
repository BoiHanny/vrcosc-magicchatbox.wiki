# VRChat Radar

Show your world, who arrives and leaves, and your photos in the chatbox, by reading VRChat's own log.

![The VRChat radar Lines page](images/app/int-radar-lines.webp)

## What it does

The **VRChat radar** keeps an eye on what happens in your VRChat session. It can show:

- Which world you are in, how many people are there, the instance type and the region.
- When someone arrives or leaves.
- When you take a photo.
- How far a world has loaded.
- When someone you met before is here again.
- A warning when the performance shield blocks an avatar.
- Session totals when you change world.

It can also flash a parameter on your avatar when you take a photo.

## Set it up

1. Open the **Integrations** page and find the **VRChat radar** tile.
2. Switch it **ON**. The radar needs the **VRChat Log Reader** permission. Choose **Allow and turn on** if asked. You can change this under **Privacy and safety**.
3. Click **Settings**. There are four tabs: **Start**, **Lines**, **People** and **Session**.
4. On **Lines**, choose **Which line to show** and what to say when something happens.
5. Start VRChat. The radar reads the end of VRChat's newest log file to find out where you are.

## Settings

![Options, VRChat radar: lines](images/app/set-radar-lines.webp)

### Start

| Setting | What it does |
| --- | --- |
| VRChat radar | The same switch as on the tile. |
| Turn the radar on / Turn the radar off | Start or stop the radar. |
| Reset the radar… | Restores every radar option, duration, wording and route to defaults. The tile switch is kept. |

### Lines

| Setting | What it does |
| --- | --- |
| Which line to show | **Always show where I am**, **Only speak up when something happens**, **Show where I am, and interrupt for events** (default), **Only speak up when people come and go**, or **Just the world name and how many people**. |
| Say whether the room is public, private or a group | On by default. |
| Say which part of the world the room is hosted in | On by default. |
| Start from a ready-made layout | **Detailed**, **With Owner**, **Compact**, **Full Stats**, **Session**, **Multi-line**, **Minimal**, **World Host**, **Host Stats** or **Event Host**. Picking one fills in the world line. Editing the wording clears the choice. |
| Say when someone walks in | On by default. Their name goes above your head for a few seconds, where everyone in the room can read it. |
| Say when someone leaves | On by default. |
| Say when I take a photo | On by default. |
| Show how far a world has loaded | On by default. |
| Warn when the performance shield blocks an avatar | On by default. |
| Set off a camera flash when I take a photo | Off by default. See "What gets sent". |
| Name the avatar listens for | The parameter to flash. Default `/avatar/parameters/CameraFlash`. Ask the avatar's maker or check its controls for the exact name. |
| How long each notice stays up | Seconds on the line before the world line comes back. Defaults: arrival or departure 4, screenshot notice 4, world download progress 8, "here again" notice 5, session totals 15, blocked-avatar warning 6. |
| Wording | Your own words for each notice, and **Mark in front of the instance master** (default 👑). |

Default wording:

| Notice | Default |
| --- | --- |
| The world line | `{master}🌎 {world} \| 👥 {count} \| {type} {region}` |
| Someone arrived | `👋 {user} joined!` |
| Someone left | `🏃 {user} left` |
| You took a photo | `📸 *Click!* Just took a picture!` |
| World download progress | `⏳ Loading world... {size}MB @ {speed}MB/s` |
| Somebody is here again | `👀 {user} is here again!` |
| Session totals | `📊 {worlds} worlds \| {players} players met \| Peak: {peak_session}` |
| Avatar blocked | `⚠️ Avatar blocked by performance shield` |

### People

| Setting | What it does |
| --- | --- |
| Notice people who turn up in more than one room with me | Off by default. |
| Only count it if it happens within | Minutes. Default 5. |
| Say when somebody is here again | On by default. Needs the setting above. |
| Keep a list of them here while I play | Off by default. Nothing is sent anywhere. The list is cleared when you close MagicChatbox. |
| Only list people I have met at least | Times. Default 2. |

The list shows **Who**, **Last seen in**, **Times met** and **Time together**.

### Session

| Setting | What it does |
| --- | --- |
| Also check whether VRChat is still open | On by default. Helps MagicChatbox notice when you quit. |
| Call it a night after nothing happens for | Minutes. Default 15. After this long with no activity the session ends and counters restart next time. |
| Put the session totals in the chatbox each time I change world | Off by default. |
| How much of VRChat's log to read back through at startup | In MB. Default 10. Reading further back knows your world at start. Reading less is lighter. |

## What gets sent

**Chatbox text.** The notices above. Note that other people's display names appear in the join and leave notices. VRChat shows your chatbox to everyone in the instance.

**Avatar OSC parameter.** Only if you turn on **Set off a camera flash when I take a photo**. When you take a photo, the radar sets your chosen parameter (default `/avatar/parameters/CameraFlash`) to true for about 150 milliseconds, then back to false. It shows nothing in the chatbox, and does nothing on avatars that do not listen for that name.

**What is read:** VRChat's newest log file, read-only. From it come the world and instance, who joins and leaves, photos you take, world downloads and avatars VRChat refused to load. Other players' names and IDs, your list of people met again and the counters stay in memory only. A small session record is saved about every 30 seconds without encryption.

## Tips

- If your chatbox gets crowded, switch to **Only speak up when people come and go**, or **Just the world name and how many people**.
- Check **Say when someone walks in** before a private hangout. Their name is visible to everyone in the room.
- Pick a ready-made layout first, then edit the wording.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Nothing shows | Check that the radar is on and the VRChat Log Reader permission is allowed. |
| The world is wrong at start | Raise **How much of VRChat's log to read back through at startup**. |
| The camera flash does nothing | Check the parameter name with the avatar's maker. Only avatars that listen for it react. |
| A session never ends | Lower **Call it a night after nothing happens for**, and keep **Also check whether VRChat is still open** on. |

See also: [Integrations overview](Integrations-Guide).
