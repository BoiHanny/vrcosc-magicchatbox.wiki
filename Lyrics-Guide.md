# Lyrics

[Home](Home) › [All guides](Guide-Directory) › Music and audio

> **In short:** Shows the line being sung, in time with the song, in your chatbox. It follows Spotify, Media link or both, and looks the words up for you.

| You need | Time | Account |
|---|---|---|
| Spotify or Media link already working | 2 minutes | None (words come from the free LRCLIB database or your own files) |

![The Lyrics look](images/app/int-lyrics-look.webp)

## Quick start
1. Open **Options**, **Lyrics**, **Players and timing**. Under **Which players to follow** check that **Follow Spotify**, **Follow Media link**, or both are on. Lyrics is on by default for both players. Updating to Preview 6 switches Lyrics on once, also if you had switched it off. Switch it off again and it stays off.
2. Spotify needs to be connected first ([Spotify](Spotify-Guide)). Media link needs **Media Session** allowed in **Privacy and safety** ([Music and Media](Music-and-Media-Guide)).
3. Allow **Internet Access** in **Privacy and safety** to look songs up online. Lyrics never allows a player or internet access for you. Without it no online lookup happens and only your own .lrc files work. A lookup sends the track title and artist, and the album and length when known, to LRCLIB.
4. Under **Show the words while I am on**, choose **Desktop**, **VR** or both.
5. Play a song. Done: the page shows **Now singing**; while it searches it says "Looking for the words…".

> Layout of the Lyrics item itself is set in the Chatbox editor. Press **Open the Lyrics item** to jump there.

## What you can do with it
- **Synced words**: each line shows as it is sung. [See Players and timing](#players-and-timing)
- **Rolling lyrics**: the next line appears below when there is room. [See How it looks](#how-it-looks)
- **Markers** during intros and instrumental breaks, so the chatbox never sticks on an old line.
- **Timing nudge** if the words run early or late.
- **Your own .lrc files** first, then LRCLIB. [See Sources](#sources)
- **Strictness**: choose more songs or fewer wrong guesses.

## Lyrics in VR and by the desktop Orb

The line being sung can also float above the wrist panel in VR and beside the Orb on your desktop. The text grows to fit long lines and has no box behind it. Clicks go through the lyrics by the desktop Orb.

[![Two lines of floating lyrics: the line being sung in large white text and the next line smaller below it](images/app/lyrics-floating.png)](images/app/lyrics-floating.png)

- **Desktop:** **Options → Orb**, **Lyrics by the orb**: **Show lyrics by the orb** (on), **Place** (**Automatic**, **Above**, **Below**), **Text size** (**Small**, **Normal**, **Large**) and **Background** (**None**, **Light**, **Soft**, **Solid**; default **None**). It needs the Lyrics feature on.
- **VR:** **Options → Wrist panel**: **Show lyrics with the panel** (on), **Place** (**Above**, **Right**, **Left**), **Text size** and **Box behind the text** (off).

When there are no words, MagicChatbox says why. Lyrics is also added to your Composer layout for desktop and VR. While Spotify is in privacy mode or a private session, the song and its lyrics are hidden from others. This is only complete when you play in the Spotify desktop app, not in a browser.

## Settings, tab by tab
Open **Options** then **Lyrics**. Three tabs. Changes save as you make them.

### Players and timing
<details>
<summary><b>Players and timing</b>: who to follow, where to show, sync</summary>

![Options, Lyrics, Players and timing](images/app/t-lyrics--players-and-timing.webp)

| Setting | What it does | Default |
|---|---|---|
| Follow Spotify | Follows the track Spotify reports, with its own timing. Same switch as on the Spotify tile. | On |
| Follow Media link | Follows whatever Windows is playing. Same switch as on the Media link tile. | On |
| Show the words while I am on | **Desktop** and **VR** chips: where the words show. | |
| Keep lyrics available for reactions while hidden | Keeps lyrics collecting for reactions while the words are not shown. | |
| −500 ms, −100 ms, +100 ms, +500 ms | Nudge timing. + shows words earlier, − shows them later. The page shows the current offset or "in sync". | In sync |
| Reset timing | Clears the offset. | |
| Break after silence | Silence this long counts as an instrumental break (1 to 120 seconds). | 8 seconds |
| Keep the last line for | How long the last line stays before the ♪ marker takes over (1 to 60 seconds). | 6 seconds |

If the hold time is not shorter than the break time, the break setting has no effect and the page warns you.

</details>

### How it looks
<details>
<summary><b>How it looks</b>: layout, next line, markers, room</summary>

![Options, Lyrics, How it looks](images/app/t-lyrics--how-it-looks.webp)

| Setting | What it does | Default |
|---|---|---|
| Lyrics layout | **Automatic** fits or pages lyrics in your Composer layout. **Full width** gives lyrics their own row and wraps. | Automatic |
| Rolling lyrics | Next line below the current one when it fits. | On |
| When to show the next line | **As space allows**, **Last 3 seconds**, **Last 5 seconds**. Needs Rolling lyrics. | As space allows |
| Seconds until the next line | Countdown here and on player cards. | On |
| Show a ♪ before the lyric | A note and a space before each line (they take room from the words). | On |
| Raise backing vocals above the line | Removes brackets around backing vocals and raises them. | On |
| Show a marker during intros and instrumental breaks | Marker while nobody sings. Off leaves the line empty. | On |
| Which marker | **Single note ♪**, **Bouncing notes ♪ ♫ ♬**, **Trailing dots ♪ · · ·**, **Vinyl ◐ ◓ ◑ ◒**, **Pulse · • ●**, **Bouncing ball ·●··**. | Trailing dots |
| Only show with room for | Hides lyrics below this free space (0 to 144 characters). | 12 characters |
| When lyrics and the track title compete | **Hide the song title while a lyric shows**, or **Show both**. | Hide the song title |

Long lines scroll across the space left. The preview at the top shows your settings; **More layout examples** shows the same words with plenty of room and with almost none.

</details>

### Sources
<details>
<summary><b>Sources</b>: your own files and how sure a match must be</summary>

![Options, Lyrics, Sources](images/app/t-lyrics--sources.webp)

| Setting | What it does | Default |
|---|---|---|
| Use my own .lrc files first | Looks in your folder for `Artist - Title.lrc` before asking LRCLIB. | On |
| Folder with my .lrc files | Folder searched first (folders inside it too). Type the path or press **Browse**. | Empty |
| How sure the match must be | **Relaxed - more songs, more wrong guesses**, **Balanced - the usual choice**, **Strict - only confident matches**. Strict shows nothing rather than wrong words. | Balanced |
| Try a wider search | Tries simpler titles or artist credits when nothing matches. Your matching rules still apply. | On |

</details>

## What gets sent
<details>
<summary>Chatbox lines and avatar parameters</summary>

**Chatbox.** One lyric line at a time. In a break or before the first line, the marker you chose.

**Avatar parameters.** None. Lyrics only writes chatbox text.

**To LRCLIB.** The current track's title and artist, and the album and length when known. The cover is not used. Nothing is written to disk; up to 128 results are kept in memory.

**From your PC.** The track playing (title, artist, album, length) from media sessions and Spotify, and your .lrc files if you use a folder. The cover is an in-memory copy, never saved or sent.

</details>

## Recipes
<details>
<summary><b>Karaoke-style two-line lyrics</b></summary>

1. Turn on **Follow Spotify** or **Follow Media link**.
2. On **How it looks**, set **Lyrics layout** to **Full width** and keep **Rolling lyrics** on.
3. Set **When to show the next line** to **Last 3 seconds**.
4. Done: the current line, and the next one just before it starts.

</details>

<details>
<summary><b>A rare song with your own words</b></summary>

1. Save an `Artist - Title.lrc` file in a folder.
2. On **Sources**, type the folder path and keep **Use my own .lrc files first** on.
3. Done: your file wins over LRCLIB.

</details>

<details>
<summary><b>Lyrics next to a progress bar</b></summary>

1. Show the bar as described in [Music and Media](Music-and-Media-Guide#progress-bar).
2. Keep **Hide the song title while a lyric shows** so lyrics get the room.
3. Raise **Only show with room for** if the line is too cramped.

</details>

## Troubleshooting
<details>
<summary><b>Lyrics is off, or follows Spotify only</b></summary>

Check that **Follow Spotify** or **Follow Media link** is on. Online lookups also need **Internet Access**. For other players, also turn on the lyrics chip on the Media link tile.

</details>

<details>
<summary><b>Needs Internet Access or access to media</b></summary>

Allow **Internet Access** (local .lrc files still work without it) or **Media Session** in **Privacy and safety**.

</details>

<details>
<summary><b>No synced words for this song</b></summary>

Try **Relaxed**, keep **Try a wider search** on, or add your own .lrc file.

</details>

<details>
<summary><b>Could not reach LRCLIB, trying again</b></summary>

Check your connection. MagicChatbox retries by itself.

</details>

<details>
<summary><b>No room for Lyrics in the chatbox right now</b></summary>

Lower **Only show with room for**, or free up space in the chatbox.

</details>

<details>
<summary><b>Words early or late</b></summary>

Press **−100 ms** or **+100 ms** until it feels right. **Reset timing** clears it.

</details>

## Related
[Spotify](Spotify-Guide) · [Music and Media](Music-and-Media-Guide) · [Reactions](Reactions-Guide) · [Privacy and permissions](Privacy-and-Permissions)

---

← [Spotify](Spotify-Guide)  ·  **[Soundpad](Soundpad-Guide) →**
