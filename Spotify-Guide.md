# Spotify Guide

Connect your own Spotify account to show what you are playing, with extras Windows does not know: liked songs, explicit marks, shuffle, repeat and the speaker.

![The Spotify line in the chatbox](images/app/int-spotify-line.webp)

## What it does

- Reads your Spotify playback and writes a line in your chatbox from a template you can edit.
- Shows details only Spotify has: whether you liked the track, whether it is explicit, shuffle, repeat, volume and the device.
- Gives you a Spotify panel inside MagicChatbox with the cover, progress, volume and playback buttons.
- Lets you choose exactly which details may leave your PC.

> [!NOTE]
> The app says: "Spotify needs a Spotify Premium account and your own Client ID." No Premium? Use Media link instead. It follows whatever Windows is playing and needs no sign-in. See the [Music and Media Guide](Music-and-Media-Guide).

## Set it up

MagicChatbox does not ship with a Spotify login, so you make a free Spotify app of your own. The setup has three steps and appears on the **Connect** tab.

1. Open **Options** and then **Spotify**. Turn on the Spotify tile in **Integrations** if it is off.
2. Allow **Internet Access** in **Privacy and safety**. The Spotify account connection is separate from this permission. If it is off, the page says "Internet access is off, so Spotify was not asked."
3. Under **Return address**, press **Copy**. The address is `http://127.0.0.1:7387/callback/`.
4. Open the Spotify Developer Dashboard and create an app. Paste the return address into **Redirect URIs** exactly as shown. Keep `127.0.0.1` and the slash at the end, then press **Add** and **Save**.
5. Copy your app's **Client ID**. It is not a password.
6. Back in MagicChatbox, paste it into **Client ID** and press **Connect Spotify**.
7. Your browser opens. Say yes to the permission request.
8. Return to MagicChatbox. The page shows **Connected** and "Your Spotify account is connected." If you do nothing, the connection stops waiting after two minutes and nothing changes.
9. Press **Check connection** to confirm playback access. It reports **Verified** when it works.

Spotify asks for permission to read your playback and what is playing, change playback, and read and change your saved tracks. The sign-in tokens are stored encrypted for your Windows account.

## The Spotify panel

Open the Spotify tile to see **Now playing**: cover, title, artist, progress, volume and these buttons. The playback buttons need Spotify Premium.

- **Previous**, **Play** / **Pause**, **Next**
- **Shuffle** and **Repeat** (repeat off, repeat all, repeat one)
- **Like**, to like or unlike the track
- **Open in Spotify** and **Refresh**
- A volume slider. Volume changes when you release the slider.

## Settings

![Options, Spotify: the line](images/app/set-spotify-line.webp)

![Options, Spotify: connect](images/app/set-spotify.webp)

Find these under **Options** and then **Spotify**. The page has four tabs: **Connect**, **The line**, **What it may say** and **Panel and timing**. Changes save as you make them.

### Connect

| Setting | What it does | Default |
|---|---|---|
| Client ID | The Client ID of your Spotify app. | Empty |
| Connect Spotify | Starts the sign-in in your browser. | |
| Check connection | Confirms Spotify playback access. | |
| Disconnect Spotify | Signs out, forgets the saved key and turns off the Spotify line. Your Client ID is kept. It asks first. | |
| Connect again by itself when MagicChatbox starts | Reuses the key Spotify already gave, so you do not press Connect each time. | On |

### The line

| Setting | What it does | Default |
|---|---|---|
| What to do (when Spotify and Media link are both on) | **Use Spotify and skip Media link**, or **Allow both**. | Use Spotify and skip Media link |
| The line | Your template. Words in curly brackets change as the song plays. Everything else is sent as typed. | `{play_icon} {artist} - {title} {liked_icon} {explicit_icon}` |
| Put in | Buttons that add `{title}`, `{artist}`, `{album}`, `{play_icon}`, `{progress}`, `{queue}` and `{separator}` to the line. | |
| Or start from a ready-made line | Fills the line with a preset you can edit. | |
| And when Party mode is on | The template used in Party mode. | `{play_icon} DJ: {title} - {artist} {queue}` |
| Playing: {play_icon} | The icon for a playing song. | ▶ |
| Paused: {play_icon} | The icon for a paused song. | ⏸ |
| Explicit: {explicit_icon} | The explicit mark. | 🅴 |
| Liked / Not liked: {liked_icon} | The marks for liked and not liked. | ♥ and ♡ |
| Between pieces: {separator} | The text between the pieces. | |
| Say this when not connected | Takes the place of the song while Spotify is not connected. Blank says nothing. | Blank |
| ...when nothing is playing | Text for no playback. | Spotify: nothing playing |
| ...when paused | Replaces the song details while paused. | Spotify paused |
| ...when hiding what you play | Text used while privacy hiding is on. | Hidden |

The ready-made lines are **Compact**, **Rich**, **MediaLink style**, **Compact Seekbar**, **Album**, **Controls**, **Party/DJ** and **Minimal**. The two with a progress bar need the progress bar mode.

The **Music text** card on this tab is shared with Media link. It sets the music layout, one or two lines, and what happens when a line is full. See the [Music and Media Guide](Music-and-Media-Guide).

### What it may say

The table has two columns. **May leave my PC** is the consent switch. **In my line** is whether the line uses it. For rows with two switches, both must be on. "No switch" means that column has no separate setting.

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

The speaker is off by default because the device name can reveal where you are.

| Setting | What it does | Default |
|---|---|---|
| Hide it all for now, and say the words above instead | Swaps the song name, artist, album and speaker for the hidden words. | Off |
| Only show the song when it changes | Shows the line briefly after each song change. | Off |
| Hide it again after | Seconds each new song stays on the line. | 25 seconds |
| Use the Party mode line instead, for when you are the one picking the music | Uses the Party template and also asks Spotify what is coming up next, so `{queue}` can name it. | |
| How to show it | **Nothing**, **The times, as plain text**, **Just the times, in small raised digits** or **A progress bar**. | Small raised digits |
| Which progress bar | Spotify shares its progress bars with Media link. Needs the progress bar mode. | |
| Use a shorter progress bar when the line runs out of room | Shrinks the times and bar before any song details are dropped. | On |

### Panel and timing

These change the panel inside the app. They do not change your chatbox.

| Setting | What it does |
|---|---|
| Show how far through | Shows the times and bar in the panel. |
| Show which speaker or phone | Shows the device in the panel. |
| Show the play and skip buttons | Shows the transport buttons. They need Premium. |
| Show the volume slider | Shows the volume slider. It needs Premium. |
| While something is playing, every | How often Spotify is asked while music plays. 2 to 120 seconds. Default 5. |
| Otherwise, every | How often it asks when nothing plays. 5 to 600 seconds. Default 30. |

**Reset Spotify...** restores the Spotify settings. Your sign-in, Client ID, keys and settings shared with Media link are kept.

## What gets sent

**Chatbox.** Your template, filled in with the pieces you allowed. The placeholders you can use are `{title}`, `{artist}`, `{album}`, `{device}`, `{play_icon}`, `{explicit_icon}`, `{liked_icon}`, `{shuffle_icon}`, `{repeat_icon}`, `{progress}`, `{seekbar}`, `{elapsed}`, `{duration}`, `{remaining}` and `{queue}`.

**Avatar parameters.** None. Spotify only writes chatbox text.

**To Spotify.** Sign-in requests, then reads of your playback, profile, queue, library and devices. When you press a button, playback commands, volume, shuffle and repeat, and track IDs for liking. While you sign in, MagicChatbox listens on this PC only (127.0.0.1, port 7387) for the answer your browser sends back.

**Saved.** Your Client ID and your sign-in tokens, encrypted for your Windows account.

## Tips

- Want a media-link look? Pick the **MediaLink style** preset.
- Streaming to others? Use **Hide it all for now, and say the words above instead** to hide the song with one switch.
- Fewer requests to Spotify: make the two check intervals longer.
- The tile's **Desktop** and **VR** chips choose where its line appears.

## Troubleshooting

| What you see | What to do |
|---|---|
| Enter your Spotify Client ID first. | Paste your Client ID, then press **Connect Spotify**. |
| Spotify rejected the redirect URI | Add the return address exactly as shown, with `127.0.0.1` and the slash at the end. Remove any older `localhost` entry. |
| Spotify doesn't recognise this Client ID | Copy it again from your app in the Spotify Developer Dashboard. |
| Your browser did not open | Open it and press **Connect Spotify** again. |
| Spotify approval wasn't finished in time | Finish it in the tab that opened, then try again. |
| Couldn't open the local callback | Another program may use port 7387. Close other copies of MagicChatbox and try again. |
| Spotify's redirect failed the security check | Close other pending Spotify approval tabs and try again. |
| You declined the Spotify permission request | Press **Connect Spotify** and accept it this time. |
| Internet access is off | Allow **Internet Access** in **Privacy and safety**, then connect again. |
| Spotify token expired. Reconnect Spotify. | Press **Connect Spotify** again. |
| Playback needs Spotify Premium | The buttons need Premium. The line still works without them. |
| No active Spotify device found. | Open Spotify on a device and start a song. |
| Spotify rate limited this action. | Wait a moment. Sync pauses briefly and then retries. |
| Spotify is temporarily unreachable. | MagicChatbox retries by itself shortly. |
| Last known track, not a live reading. | Check the connection on the Connect tab. |
