# Music and Media

[Home](Home) › [All guides](Guide-Directory) › Music and audio

> **In short:** Shows the song playing on your PC in your chatbox, with the artist and a progress bar. It reads whatever Windows says is playing, so it works with most players and browser tabs.

| You need | Time | Account |
|---|---|---|
| A player or browser tab playing something | 1 minute | None |

![The Media link tile](images/app/int-media-link-tile.webp)

## Quick start
1. Open **Integrations** and find the **Media link** tile.
2. Turn the tile's switch on.
3. If the tile says **Media access is off**, press **Open Privacy and safety** and allow **Media Session**. Opening the panel alone does not grant it.
4. Play something in a player or a browser tab.
5. Done: the tile shows the song and the music line appears in your chatbox.

> **Media Session** lets MagicChatbox read the title, artist and play state from Windows. It does not read your media files.

## What you can do with it
- **Show the song**: player, title, artist and where you are in it, as one music line. [See Basics](#basics)
- **Progress bar**: plain times, small raised digits, or a bar you design. [See Progress bar](#progress-bar)
- **Pick the player**: follow whichever player started last, or lock one in with **Use this player**.
- **Control playback**: **Previous**, **Play**, **Pause**, **Next** and seek, from the tile panel.
- **Show briefly**: show the line for a short time after each new song, then hide it.
- **Tidy titles**: drops noise such as "(Official Video)" and shortens long lines.
- **Your own words**: change "Listening to", the icons and the text between title and artist.
- **Lyrics and Spotify extras** come from their own pages: [Lyrics](Lyrics-Guide), [Spotify](Spotify-Guide).

## The Media link panel
Open the tile to see the **Sources** list. Every player that reports to Windows gets a row with cover, title, artist and a seek bar.

- **Use this player** picks the source that goes to your chatbox. The one in use is marked **In use**.
- **Previous**, **Play**, **Pause**, **Next** control that player. Drag or click the bar to seek. Streams with no position show **LIVE · no seek position**.
- **Source controls** holds per-player switches under **Show in your chatbox**: **Title**, **Artist**, **Video**, **Auto-switch** and **Remember this source**.
- **No player is selected** means: press **Use this player** on the source you want.
- **Nothing is playing on this PC** means: start media in a player or tab.

## Settings, tab by tab
Open **Options** then **Media link**. Two tabs, **Basics** and **Progress bar**. Changes save as you make them.

### Basics
<details>
<summary><b>Basics</b>: the music text, when it shows, which player, and the wording</summary>

![Options, Media link, Basics](images/app/t-media-link--basics.webp)

| Setting | What it does | Default |
|---|---|---|
| Music layout (Music text card) | **Automatic** fits music into your Composer layout. **Full width** gives song text and an enabled bar their own rows. Shared with Spotify. | Automatic |
| Song text | **One line**, or **Two lines** (own row, wraps to a second line). | One line |
| When one line is full | **Scroll**, **Keep still** or **Reveal**. Needs One line. | Scroll |
| Playback details | Whether the time and play icon **Keep visible** or **Scroll with text**, where a pinned time sits (**Left** or **Right**), and what goes first when space is tight (**Keep time**, **Keep icon**, **Drop both**). | |
| Only show the song when it changes | Shows the line briefly, then hides it. Off keeps it up while something plays. | Off |
| Hide it again after | Seconds the line stays after a song change. Needs the switch above. | 25 seconds |
| Follow whichever player starts playing | Switches to a player the moment it starts. Media link must also be on in Integrations. | On |
| Start following a player the moment it opens | Also switches when a player first opens. | On |
| Forget a player after it closes | How long (1 to 60 seconds) Media link keeps that player's settings. | 3 seconds |
| Show a music icon in front | Puts a music icon before the line. | On |
| Swap it for a pause icon while paused | Pause icon while paused. Needs the music icon on. | On |
| Show a stop icon when music has stopped | Stop icon when nothing plays. | On |
| Playing, Paused, Stopped (Advanced) | The icon for each state. Blank uses the built-in one. | Blank, ⏸, ⏹️ |
| Between song and artist (Advanced) | Text between title and artist. | ` ᵇʸ ` |
| Words while playing (Advanced) | Words in front of the song. | Listening to |
| Words while paused (Advanced) | Words while paused. Also shown when no player runs. | Paused |
| Write the whole line in capitals | Upper-cases the whole music line. | Off |
| Shorten instead of dropping the song | Trims guest credits and extra artists first when the line is too long. | On |
| Tidy up video titles | Drops upload noise such as "(Official Video)". | On |
| Reset Media link… | Restores Media link settings and switches. Your custom progress bars are kept. | |

If the Composer item for music is missing or off, a warning with **Open Composer** appears. Enable it there to see changes in the chatbox.

</details>

### Progress bar
<details>
<summary><b>Progress bar</b>: times, a bar, or nothing</summary>

![Options, Media link, Progress bar](images/app/t-media-link--progress-bar.webp)

| Setting | What it does | Default |
|---|---|---|
| What to show | **Just the times, in small raised digits**, **A progress bar**, or **Nothing**. | Small raised digits |
| When space runs out, shorten the times first, then hide them | Keeps the line from overflowing. Needs **A progress bar**. | On |
| Which progress bar | Pick a bar from the gallery. Built-in bars are locked. | Built-in |
| Make my own | Copies the selected bar so you can edit it. | |
| Import / Export | Loads bars from a file or saves your custom bars to one. | |
| Delete this bar | Deletes a custom bar. **Undo** brings it back. | |
| Played / Where you are / Still to go | The characters for the played part, your position marker (may be blank) and the rest. Custom bars only (Advanced). | |
| Opening mark, Closing mark | Marks around the times and bar. | |
| How many characters wide | Bar length. | |
| Show the times as well as the bar | Adds times next to the bar. | |
| Put the marks around the bar only, not around the times as well | Controls what the marks wrap. | |
| Write the times in small raised digits | Small raised digits for the times. | |
| Put a space between the times and the bar | Adds spacing. | |
| Put a space next to the marks | Adds spacing beside the marks. | |
| Put the bar on the line above the song name | Moves the bar above the title. | |

Fill in all three bar characters to see the bar. If the bar does not fit its row in Composer, it shows as small numbers instead: give the music item its own row.

![Media link, Progress bar tab, with the bar choice and a sample bar](images/app/int-media-link-bars.webp)

</details>

## What gets sent
<details>
<summary>Chatbox lines and avatar parameters</summary>

**Chatbox.** One music line from the pieces you allow: icon, words ("Listening to"), title, artist, and times or bar. When too long, times shrink first and the song is shortened before it is dropped.

**Avatar parameters.** None. Media link only writes chatbox text.

**On your PC.** MagicChatbox reads each program's media session through Windows: program name, title, artist, album, play state, position, length and the cover the program offers. The cover is a small in-memory copy while the track plays and is never saved or sent. It also sends play, pause, next, previous and seek to other players.

**Saved.** The players you pinned (ID and your choices) and your progress bar styles. No titles, artists, albums or covers.

</details>

## Recipes
<details>
<summary><b>A quiet chatbox that only mentions new songs</b></summary>

1. Open **Options**, **Media link**, **Basics**.
2. Turn on **Only show the song when it changes**.
3. Set **Hide it again after** to 10 to 25 seconds.
4. Turn on **Shorten instead of dropping the song** and **Tidy up video titles**.
5. Done: each new song shows once, then your chatbox is free again.

</details>

<details>
<summary><b>Song with a progress bar and the words</b></summary>

1. On **Progress bar**, set **What to show** to **A progress bar**.
2. Give the music item its own row in Composer so the bar fits.
3. Turn on **Follow Media link** on the [Lyrics](Lyrics-Guide) page.
4. Done: song, bar and the line being sung.

</details>

<details>
<summary><b>Lock one player while another plays in the background</b></summary>

1. Turn off **Follow whichever player starts playing**.
2. Open the tile panel and press **Use this player** on the one you want to share.
3. Done: other players no longer take over your chatbox.

</details>

## Troubleshooting
<details>
<summary><b>Media access is off</b></summary>

Allow **Media Session** in **Privacy and safety**.

</details>

<details>
<summary><b>Nothing is playing on this PC</b></summary>

Start media in a player or browser tab.

</details>

<details>
<summary><b>Media link could not start / is not available</b></summary>

Turn the Media link tile off and on.

</details>

<details>
<summary><b>The wrong song shows</b></summary>

Pick the player with **Use this player**, or turn off **Follow whichever player starts playing**.

</details>

<details>
<summary><b>The progress bar shows as small numbers</b></summary>

It did not fit its row. Give the music item its own row in Composer.

</details>

## Related
[Spotify](Spotify-Guide) · [Lyrics](Lyrics-Guide) · [Soundpad](Soundpad-Guide) · [Integrations](Integrations-Guide) · [Privacy and permissions](Privacy-and-Permissions)

---

[← Home](Home)  ·  **[Spotify](Spotify-Guide) →**
