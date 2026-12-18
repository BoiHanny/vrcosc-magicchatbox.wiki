# Music and Media Guide

Show the song playing on your PC in your chatbox. Media link reads whatever Windows says is playing, so it works with most players and browser tabs and needs no account.

![The Media link tile](images/app/int-media-link-tile.webp)

## What it does

- Reads the media session Windows already has: the player, the title, the artist and where you are in the song.
- Writes a music line in your chatbox, for example "Listening to" the title and the artist, with the times or a progress bar.
- Follows whichever player started playing last, or the one you pick.
- Lets you press Previous, Play, Pause and Next, and seek, from MagicChatbox.
- Cleans up messy titles and shortens long ones so the line fits.

Want more Spotify detail (liked songs, shuffle, the device)? See the [Spotify Guide](Spotify-Guide). Want the words of the song? See the [Lyrics Guide](Lyrics-Guide).

## Set it up

1. Open **Integrations** and find the **Media link** tile.
2. Turn the tile's switch on.
3. If the tile says **Media access is off**, press **Open Privacy and safety** and allow **Media Session**. Opening the panel alone does not grant it.
4. Start something in a player or a browser tab. The tile shows it, and the line appears in your chatbox.
5. Open **Options** and then **Media link** to change the wording, icons and progress bar.

> [!NOTE]
> **Media Session** is the permission that lets MagicChatbox read the title, artist and play state from Windows. It does not read your media files.

## The Media link panel

Open the tile to see the **Sources** list. Every player that reports to Windows gets a row with its cover picture, title, artist and a seek bar.

- **Use this player** picks the source whose song goes to your chatbox. The one in use is marked **In use**.
- **Previous**, **Play**, **Pause** and **Next** control that player. Drag or click the bar to seek. Streams with no position show **LIVE · no seek position**.
- Open **Source controls** for the per-player switches under **Show in your chatbox**: **Title**, **Artist**, **Video**, **Auto-switch** and **Remember this source**.
- If you see **No player is selected**, choose **Use this player** next to the source you want to share.
- If you see **Nothing is playing on this PC**, start media in a player or a browser tab.

## Settings

![Options, Media link: progress bar](images/app/set-media-progress.webp)

Find these under **Options** and then **Media link**. The page has two tabs, **Basics** and **Progress bar**. Changes save as you make them.

### Basics

| Setting | What it does | Default |
|---|---|---|
| Only show the song when it changes | Shows the line briefly, then hides it. Off keeps it up while something plays. | Off |
| Hide it again after | Seconds the line stays up after the song changes. Only used when the switch above is on. | 25 seconds |
| Follow whichever player starts playing | Switches to a player the moment it starts. Media link must also be on in Integrations. | On |
| Start following a player the moment it opens | Also switches to a player when it first opens. Needs the switch above. | On |
| Forget a player after it closes | How many seconds Media link keeps that player's settings (1 to 60). | 3 seconds |
| Show a music icon in front | Puts a music icon before the line. | |
| Swap it for a pause icon while paused | Shows a pause icon when the music is paused. Needs the music icon on. | On |
| Show a stop icon when music has stopped | Shows a stop icon when nothing is playing. | On |
| Playing, Paused, Stopped (under Advanced) | The icon used for each state. Leave blank to use the built-in one. | Blank, ⏸, ⏹️ |
| Between song and artist (under Advanced) | The text between the title and the artist. Blank joins them directly. | ` ᵇʸ ` |
| Words while playing (under Advanced) | The words in front of the song. | Listening to |
| Words while paused (under Advanced) | The words used while paused. Also shown when no player is running. | Paused |
| Write the whole line in capitals | Makes the whole music line upper case. | Off |
| Shorten instead of dropping the song | Trims guest credits and extra artists first when the line is too long. | On |
| Tidy up video titles | Drops upload noise such as "(Official Video)" and repeated artist names. | On |
| Reset Media link… | Puts Media link settings and its switches back to defaults. Your custom progress bars are kept. | |

### Music text

The **Music text** card at the top of Basics is shared with Spotify. It says "Applies to Spotify and Media Link."

| Setting | What it does |
|---|---|
| Music layout | **Automatic** fits music into your Composer layout. **Full width** gives song text and an enabled progress bar their own rows. |
| Song text | **One line**, or **Two lines** to give the song its own row and wrap onto a second line. |
| When one line is full | **Scroll**, **Keep still** or **Reveal** (types longer text out a section at a time). Needs One line. |
| Playback details | Choose whether the time and play icon stay **Keep visible** or **Scroll with text**, where a pinned time sits (**Left** or **Right**), and what goes first when space is tight (**Keep time**, **Keep icon** or **Drop both**). |

### Progress bar

![Progress bar styles](images/app/int-media-link-bars.webp)

| Setting | What it does |
|---|---|
| What to show | **Just the times, in small raised digits**, **A progress bar**, or **Nothing**. Default: small raised digits. |
| When space runs out, shorten the times first, then hide them | Keeps the line from overflowing. Needs **A progress bar**. Default: on. |
| Which progress bar | Pick a bar from the gallery. Built-in bars cannot be edited or deleted. |
| Make my own | Makes an editable copy of the selected bar. |
| Import / Export | Brings bars in from a file or saves your custom bars to one. |
| Delete this bar | Deletes a custom bar. **Undo** brings it back. |
| Played | The character repeated for the part already played. |
| Where you are | The marker for your position. You can leave it blank. |
| Still to go | The character repeated for the part still to come. |
| Opening mark and Closing mark | Marks placed around the times and the bar. |
| How many characters wide | The bar's length. Values below 1 still show one character. |
| Show the times as well as the bar | Adds the times next to the bar. |
| Put the marks around the bar only, not around the times as well | Controls what the marks wrap. |
| Write the times in small raised digits | Uses small raised digits for the times. |
| Put a space between the times and the bar | Adds spacing. |
| Put a space next to the marks | Adds spacing beside the marks. |
| Put the bar on the line above the song name | Moves the bar above the title. |

The Played, Where you are, Still to go, marks, length and spacing settings sit under **Advanced** and only work on a custom bar. Fill in all three bar characters to see the bar.

If the bar does not fit on its own row in Composer, it shows as small numbers instead. Give the music item a row of its own, or more room, to keep the bar.

## What gets sent

**Chatbox.** One music line built from the pieces you allow: an icon, the words (such as "Listening to"), the title, the artist, and the times or the progress bar. When the line is too long, the times shrink first and the song is shortened before it is dropped.

**Avatar parameters.** None. Media link only writes chatbox text.

**On your PC.** MagicChatbox reads each program's media session through Windows: the program name, title, artist, album, play state, position, length and the cover picture the program offers. The cover is a small copy kept in memory only while the track plays and is never saved or sent. MagicChatbox also controls other players through Windows: play, pause, next, previous and seek.

**Saved.** Which players you pinned (their ID and your choices) and your progress bar styles. No titles, artists, albums or covers are saved. A styles file is written only when you export one.

## Tips

- Two players at once? Turn off **Follow whichever player starts playing** and use **Use this player** to lock one in.
- Chatbox crowded? Turn on **Only show the song when it changes** so the line appears only for a while after each new song.
- Line too long? Keep **Shorten instead of dropping the song** and **Tidy up video titles** on.
- Built-in bars are locked. Press **Make my own** to copy one and change it.

## Troubleshooting

| What you see | What to do |
|---|---|
| Media access is off | Allow **Media Session** in **Privacy and safety**. |
| Nothing is playing on this PC | Start media in a player or browser tab. |
| Media link could not start / is not available | Turn the Media link tile off and on. |
| The wrong song shows | Open the panel and pick the player with **Use this player**, or turn off **Follow whichever player starts playing**. |
| The progress bar shows as small numbers | It did not fit its row. Give the music item its own row in Composer. |
| Importing or exporting bars does nothing | It needs a file chooser, which is not available here. |
