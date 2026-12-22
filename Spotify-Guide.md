# Spotify

[Home](Home) › [All guides](Guide-Directory) › Music and audio

> **In short:** Shows what you play in Spotify in your chatbox, with extras Windows does not know: liked songs, explicit mark, shuffle, repeat and volume. You also get a Spotify panel with the cover and playback buttons.

| You need | Time | Account |
|---|---|---|
| Spotify, and a free Spotify developer app of your own (Premium needed for the playback buttons) | 10 minutes | [Spotify](Accounts-and-Keys-Guide#spotify) |

![The Spotify line](images/app/int-spotify-line.webp)

> No Premium, or no wish to sign in? Use **Media link** instead. It follows whatever Windows plays and needs no account. See [Music and Media](Music-and-Media-Guide).

## Quick start
1. Open **Options**, **Spotify**, **Connect**. Allow **Internet Access** in **Privacy and safety** first.
2. Under **Return address** press **Copy**. It is `http://127.0.0.1:7387/callback/`.
3. In the Spotify Developer Dashboard create an app. Paste the address into **Redirect URIs** exactly as shown (keep `127.0.0.1` and the final slash), then **Add** and **Save**.
4. Copy the app's **Client ID** (it is not a password). Paste it into **Client ID** in MagicChatbox.
5. Press **Connect Spotify** and say yes in your browser.
6. Press **Check connection**.
7. Done: the page says **Connected** and **Verified**, and the line appears in your chatbox while you play.

If you do nothing, the sign-in stops waiting after two minutes and nothing changes. Spotify asks to read your playback and what is playing, change playback, and read and change your saved tracks. Tokens are stored encrypted for your Windows account.

## What you can do with it
- **Edit the line**: a template with placeholders such as `{title}` and `{artist}`, or a ready-made preset. [See The line](#the-line)
- **Choose what may leave your PC**: every detail has its own consent switch. [See What it may say](#what-it-may-say)
- **Hide it with one switch** while streaming.
- **Party mode**: a separate line that can name the next song in the queue.
- **Progress bar**: times or a bar shared with Media link.
- **Spotify panel**: cover, progress, volume, **Previous**, **Play**/**Pause**, **Next**, **Shuffle**, **Repeat**, **Like**, **Open in Spotify**, **Refresh**. Playback buttons need Premium.
- **Lyrics** for the song: see [Lyrics](Lyrics-Guide).

## Settings, tab by tab
Open **Options** then **Spotify**. Four tabs: **Connect**, **The line**, **What it may say**, **Panel and timing**. Changes save as you make them.

### Connect
<details>
<summary><b>Connect</b>: sign in, check, sign out</summary>

![Options, Spotify, Connect](images/app/t-spotify--connect.webp)

| Setting | What it does | Default |
|---|---|---|
| Client ID | The Client ID of your Spotify app. | Empty |
| Connect Spotify | Starts the sign-in in your browser. | |
| Check connection | Confirms Spotify playback access. | |
| Disconnect Spotify | Signs out, forgets the saved key and turns off the Spotify line. Your Client ID is kept. Asks first. | |
| Connect again by itself when MagicChatbox starts | Reuses the key Spotify already gave, so you do not press Connect each time. | On |
| Reset Spotify... | Restores Spotify settings. Sign-in, Client ID, keys and settings shared with Media link are kept. | |

</details>

### The line
<details>
<summary><b>The line</b>: the template, icons and fallback texts</summary>

![Options, Spotify, The line](images/app/t-spotify--the-line.webp)

| Setting | What it does | Default |
|---|---|---|
| Music text card | Music layout, one or two lines, what happens when a line is full. Shared with Media link; see [Music and Media](Music-and-Media-Guide#basics). | |
| What to do (Spotify and Media link both on) | **Use Spotify and skip Media link**, or **Allow both**. | Use Spotify and skip Media link |
| The line | Your template. Words in curly brackets change as the song plays; the rest is sent as typed. | `{play_icon} {artist} - {title} {liked_icon} {explicit_icon}` |
| Put in | Buttons that add `{title}`, `{artist}`, `{album}`, `{play_icon}`, `{progress}`, `{queue}`, `{separator}`. | |
| Or start from a ready-made line | Fills the line with a preset: **Compact**, **Rich**, **MediaLink style**, **Compact Seekbar**, **Album**, **Controls**, **Party/DJ**, **Minimal**. The two with a bar need the progress bar mode. | |
| And when Party mode is on | Template used in Party mode. | `{play_icon} DJ: {title} - {artist} {queue}` |
| Playing: {play_icon} | Icon for a playing song. | ▶ |
| Paused: {play_icon} | Icon for a paused song. | ⏸ |
| Explicit: {explicit_icon} | The explicit mark. | 🅴 |
| Liked / Not liked: {liked_icon} | Marks for liked and not liked. | ♥ and ♡ |
| Between pieces: {separator} | Text between the pieces. | |
| Say this when not connected | Replaces the song while not connected. Blank says nothing. | Blank |
| ...when nothing is playing | Text for no playback. | Spotify: nothing playing |
| ...when paused | Replaces the song details while paused. | Spotify paused |
| ...when hiding what you play | Text while privacy hiding is on. | Hidden |

All placeholders: `{title}`, `{artist}`, `{album}`, `{device}`, `{play_icon}`, `{explicit_icon}`, `{liked_icon}`, `{shuffle_icon}`, `{repeat_icon}`, `{progress}`, `{seekbar}`, `{elapsed}`, `{duration}`, `{remaining}`, `{queue}`.

</details>

### What it may say
<details>
<summary><b>What it may say</b>: consent per detail, hiding, progress</summary>

![Options, Spotify, What it may say](images/app/t-spotify--what-it-may-say.webp)

Two columns: **May leave my PC** (consent) and **In my line** (use). For rows with two switches both must be on. "No switch" means that column has none.

| Row | May leave my PC | In my line |
|---|---|---|
| Song name | On | On |
| Artist | On | On |
| Album | On | Off |
| Which speaker or phone | Off | Off |
| Volume | On | On |
| Playing or paused | On | No switch |
| How far through | No switch | Off |
| Explicit mark, Whether you liked it, Shuffle mark, Repeat mark | No switch | On |

The speaker is off by default because a device name can reveal where you are.

| Setting | What it does | Default |
|---|---|---|
| Hide it all for now, and say the words above instead | Swaps song, artist, album and speaker for the hidden words. | Off |
| Only show the song when it changes | Shows the line briefly after each song change. | Off |
| Hide it again after | Seconds a new song stays on the line. | 25 seconds |
| Use the Party mode line instead, for when you are the one picking the music | Uses the Party template and also asks Spotify for the queue so `{queue}` can name the next song. | |
| How to show it | **Nothing**, **The times, as plain text**, **Just the times, in small raised digits** or **A progress bar**. | Small raised digits |
| Which progress bar | Shared with Media link. Needs the progress bar mode. | |
| Use a shorter progress bar when the line runs out of room | Shrinks times and bar before song details are dropped. | On |

</details>

### Panel and timing
<details>
<summary><b>Panel and timing</b>: the in-app panel and how often to ask Spotify</summary>

![Options, Spotify, Panel and timing](images/app/t-spotify--panel-and-timing.webp)

These change the panel inside the app, not your chatbox.

| Setting | What it does | Default |
|---|---|---|
| Show how far through | Times and bar in the panel. | On |
| Show which speaker or phone | Device in the panel. | On |
| Show the play and skip buttons | Transport buttons. Need Premium. | On |
| Show the volume slider | Volume slider. Needs Premium. Applies when you release it. | On |
| While something is playing, every | How often Spotify is asked while music plays (2 to 120 seconds). | 5 seconds |
| Otherwise, every | How often it asks when nothing plays (5 to 600 seconds). | 30 seconds |

</details>

Spotify comes back by itself after an outage. If your sign-in has expired, you are asked to sign in again. While Spotify is in privacy mode or a private session, the song and its lyrics are hidden from others. This is only complete when you play in the Spotify desktop app, not in a browser.

## What gets sent
<details>
<summary>Chatbox lines and avatar parameters</summary>

**Chatbox.** Your template filled with the pieces you allowed.

**Avatar parameters.** None. Spotify only writes chatbox text.

**To Spotify.** Sign-in requests, then reads of your playback, profile, queue, library and devices. When you press a button: playback commands, volume, shuffle, repeat, and track IDs for liking. While you sign in, MagicChatbox listens on this PC only (127.0.0.1, port 7387) for the answer your browser sends back.

**Saved.** Your Client ID and sign-in tokens, encrypted for your Windows account.

</details>

## Recipes
<details>
<summary><b>Stream-safe music in one switch</b></summary>

1. On **What it may say**, set the hidden words under **The line** (**...when hiding what you play**), for example "Hidden".
2. Turn on **Hide it all for now, and say the words above instead** when you go live.
3. Done: nothing about the song leaves your PC until you switch it off.

</details>

<details>
<summary><b>DJ line that names the next song</b></summary>

1. On **The line**, pick the **Party/DJ** ready-made line.
2. On **What it may say**, turn on **Use the Party mode line instead, for when you are the one picking the music**.
3. Queue songs in Spotify.
4. Done: the chatbox shows what plays and what comes next.

</details>

<details>
<summary><b>Song, seek bar and lyrics</b></summary>

1. On **What it may say**, set **How to show it** to **A progress bar** and pick one under **Which progress bar**.
2. Open [Lyrics](Lyrics-Guide) and turn on **Follow Spotify**.
3. Give the music and Lyrics items their own rows in Composer.
4. Done: title, bar and the line being sung.

</details>

## Troubleshooting
<details>
<summary><b>Enter your Spotify Client ID first.</b></summary>

Paste your Client ID, then press **Connect Spotify**.

</details>

<details>
<summary><b>Spotify rejected the redirect URI / does not recognise this Client ID</b></summary>

Add the return address exactly as shown, with `127.0.0.1` and the slash at the end, and remove any older `localhost` entry. Copy the Client ID again from your app in the dashboard.

</details>

<details>
<summary><b>The browser did not open, approval timed out, or the callback could not open</b></summary>

Press **Connect Spotify** again and finish in the tab that opens. If port 7387 is taken, close other copies of MagicChatbox. Close other pending Spotify approval tabs if you see the security check message.

</details>

<details>
<summary><b>You declined the permission request, or Internet access is off</b></summary>

Press **Connect Spotify** and accept. Allow **Internet Access** in **Privacy and safety**, then connect again.

</details>

<details>
<summary><b>Spotify token expired. Reconnect Spotify.</b></summary>

Press **Connect Spotify** again.

</details>

<details>
<summary><b>Playback needs Spotify Premium / No active Spotify device found</b></summary>

The buttons need Premium; the line works without them. Open Spotify on a device and start a song.

</details>

<details>
<summary><b>Rate limited, unreachable, or "Last known track, not a live reading"</b></summary>

Wait a moment: MagicChatbox retries by itself. Check the connection on the **Connect** tab. Longer check intervals mean fewer requests.

</details>

## Related
[Music and Media](Music-and-Media-Guide) · [Lyrics](Lyrics-Guide) · [Accounts and keys](Accounts-and-Keys-Guide#spotify) · [Privacy and permissions](Privacy-and-Permissions)

---

← [Music and Media](Music-and-Media-Guide)  ·  **[Lyrics](Lyrics-Guide) →**
