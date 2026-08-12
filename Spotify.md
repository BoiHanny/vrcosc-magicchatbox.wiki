# **Spotify**
## A dedicated Spotify integration with a template you write yourself.

The **Spotify** integration connects to your Spotify account directly, so it knows things the Windows media session never exposes — whether a track is liked, whether it is explicit, your shuffle and repeat state, the active device, the volume, and the queue.

<br>

> [!NOTE]  
> If you only want "what is playing", [🎼 MediaLink](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/%F0%9F%8E%BC-Music-Display) does that with no account at all. Use this integration when you want the extra Spotify-only detail or the templating.

<br>

---

## `What do I need?`

  1. A **Spotify account**.
  2. The 🌐 **Internet Access** permission, which MagicChatbox asks for when you enable the integration.
  3. Nothing else — MagicChatbox handles the login.

<br>

> [!IMPORTANT]  
> Spotify needs the 🌐 **Internet Access** permission. Decline it and the integration switches itself back off. You can grant it later under **Options → Privacy**.

<br>

---

## `How do I connect it?`

  1. Enable **Spotify** on the **Integrations** tab.
  2. Click **Connect**. A browser window opens for Spotify's login.
  3. Approve access. You are redirected back and MagicChatbox reports it is connected.

<br>

- **Auto-connect on startup** is on by default, so this is a one-time step.

<br>

> [!TIP]  
> If the browser handoff fails, it is almost always a local port problem rather than a Spotify one — MagicChatbox has to listen briefly for the redirect. Close anything else using the port and try again.

<br>

---

## `Privacy choices`

- The first time you connect, MagicChatbox asks what it may put in the chatbox. These are separate from the display toggles: they are a hard allow-list.

  1. **Track title**, **artist**, **album**, **device** and **volume** can each be allowed or denied.
  2. **Playback state** controls whether the play/pause icon is shown at all.
  3. **Privacy mode** replaces the text with **Hidden** instead of removing it, so the line keeps its shape without revealing what you are listening to.

<br>

> [!CAUTION]  
> A denied field is never printed, even if the matching display toggle is on and even if you put its placeholder in your template. If something refuses to appear, check here first.

<br>

---

## `What appears in the chatbox`

- These decide which pieces are available to your template.

  1. **Show title** — on by default.
  2. **Show artist** — on by default.
  3. **Show album** — off by default.
  4. **Show device** — off by default.
  5. **Show volume** — on by default.
  6. **Show progress** — off by default.
  7. **Show explicit / liked / shuffle / repeat** — the four status icons, all on by default.

<br>

---

## `The output template`

- The line is built from a template you control. Anything in braces is replaced; everything else is printed literally.

<br>

**Default:** `{play_icon} {artist} - {title} {liked_icon} {explicit_icon}`

<br>

| Placeholder | What it becomes |
| ------------- | ------------- |
| `{play_icon}` | Play or pause icon, depending on state |
| `{title}` | Track title |
| `{artist}` | Artist name |
| `{album}` | Album name |
| `{device}` | Active playback device |
| `{volume}` | Volume as a percentage |
| `{progress}` | Progress in your chosen display mode |
| `{seekbar}` | The character-based seek bar |
| `{elapsed}` | Time played so far |
| `{duration}` | Total track length |
| `{remaining}` | Time left |
| `{percent}` | Progress as a percentage |
| `{liked_icon}` | Liked or unliked heart |
| `{explicit_icon}` | Explicit marker |
| `{shuffle_icon}` | Shuffle on or off |
| `{repeat_icon}` | Repeat off, context or track |
| `{queue}` | Upcoming tracks, party mode only |
| `{separator}` | Your configured separator |

<br>

> [!NOTE]  
> Use `\n` anywhere in a template to insert a line break.

<br>

> [!IMPORTANT]  
> **When the line is too long, fields are dropped in a fixed order** — not truncated mid-word. The order is:
>
> `queue` → `volume` → `device` → `album` → `seekbar` → `progress` → `remaining` → `elapsed` → `duration` → `percent` → `liked_icon` → `explicit_icon` → `shuffle_icon` → `repeat_icon` → `artist`
>
> Title and the play icon are never dropped. So put the things you care least about early in that list, and know that `{artist}` is the last thing to go before the title stands alone.

<br>

---

## `Party mode`

- Party mode swaps in a second template built around the queue, for when you are the one picking the music.

  1. **Enable party mode** — on by default.
  2. **Party template** — default `{play_icon} DJ: {title} - {artist} {queue}`.

<br>

> [!NOTE]  
> `{queue}` only resolves while party mode is enabled, and MagicChatbox only requests queue data when your template actually contains it — so an unused `{queue}` costs nothing.

<br>

---

## `Progress display`

  1. **Display mode** — **None**, **Text only**, **Small numbers** or **Seekbar**.
  2. **Progress bar length** — how many characters wide the bar is. Default **8**.
  3. **Filled / middle / non-filled characters** — the three characters the bar is drawn from. Defaults `▒`, `▓`, `░`.
  4. **Show time** — print elapsed and total alongside the bar.
  5. **Time in superscript** — render the time small so it takes less room.
  6. **Bar on top** — put the bar above the time instead of beside it.
  7. **Spacing options** — control the spaces around the bar, between prefix/suffix and time, and whether the time prefix and suffix sit inside or outside.
  8. **Time prefix / suffix** — your own characters around the time.
  9. **Auto downgrade progress** — on by default. When space runs short, the bar drops to a compact form rather than pushing other integrations out.

<br>

---

## `Icons and text`

- Every icon and every piece of state text is editable.

  1. **Playing** `▶` and **Paused** `⏸`.
  2. **Explicit** `🅴`.
  3. **Liked** `♥` and **Unliked** `♡`.
  4. **Shuffle on** `🔀`, shuffle off blank by default.
  5. **Repeat context** `🔁` and **repeat track** `🔂`, repeat off blank by default.
  6. **Separator** — default ` - `.

<br>

- And the fallback messages:

  1. **Disconnected** — `Spotify: connect account`
  2. **Nothing playing** — `Spotify: nothing playing`
  3. **Paused** — `Spotify paused`
  4. **Privacy hidden** — `Hidden`

<br>

---

## `Behaviour`

  1. **Pause output mode** — what happens when you pause: **Hide** the output, show the **pause text**, or keep showing the **last track**.
  2. **Transient mode** — only show the track for a short time after it changes, then release the space.
  3. **Polling interval** — how often MagicChatbox asks Spotify for an update. Default **5 seconds**.
  4. **Idle polling interval** — a slower rate used when nothing is playing. Default **30 seconds**.

<br>

> [!TIP]  
> The idle interval exists to be gentle on the API when you are not listening. There is no benefit to lowering either value below the defaults — Spotify does not update faster than that.

<br>

---

## `Working alongside MediaLink`

- Both integrations can see the same track, so **MediaLink coexistence** decides what happens:

  1. **Ask me once** — MagicChatbox prompts you the first time it notices the overlap. This is the default.
  2. **Prefer dedicated Spotify** — the Spotify integration owns the line and MediaLink stays quiet for it.
  3. **Allow both outputs** — both print, which is usually not what you want.

<br>

---

## `The in-app widget`

- The Integrations tab shows a live Spotify card with controls.

  1. **Widget mode** — **Compact** or **Detailed**.
  2. **Show progress**, **device**, **controls** and **volume** on the widget, each independently. These affect the app's own UI only, never the chatbox.

<br>

---

## `Can I show lyrics with it?`

- Yes. Enable **Lyrics** on the Spotify card for synced lyrics that follow Spotify's own playback position. See [🩵 Lyrics](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Lyrics).

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
