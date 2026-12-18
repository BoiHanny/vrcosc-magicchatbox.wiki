# Lyrics Guide

Show the line being sung, in time with the song, in your chatbox.

![The Lyrics look](images/app/int-lyrics-look.webp)

## What it does

- Finds synced lyrics for the song you are playing and shows each line as it is sung.
- Follows Spotify, Media link, or both.
- Shows the next line below the current one when there is room (rolling lyrics).
- Shows a marker during intros and instrumental breaks, so the chatbox is never stuck on an old line.
- Lets you nudge the timing if the words run early or late.

## Set it up

1. Turn on a player for lyrics. Open **Options** and then **Lyrics**, and under **Which players to follow** turn on **Follow Spotify**, **Follow Media link**, or both. The same switches are on the Spotify and Media link tiles.
2. If you follow Spotify, connect it first. See the [Spotify Guide](Spotify-Guide). If you follow Media link, allow **Media Session** in **Privacy and safety**. See the [Music and Media Guide](Music-and-Media-Guide).
3. To look songs up online, allow **Internet Access** in **Privacy and safety**. Without it, only your own .lrc files work.
4. Play a song. The page shows **Now singing**. While it searches it says "Looking for the words…".
5. Under **Show the words while I am on**, choose **Desktop**, **VR** or both.

> [!NOTE]
> The Lyrics item's layout is set in the Chatbox editor. The Lyrics page says: "One row or two, and how the Lyrics item plays, are set on its More tab in the Chatbox editor." Press **Open the Lyrics item** to jump there.

## Where lyrics come from

MagicChatbox checks your own folder first, then asks LRCLIB, a free lyrics database.

- **Your own files.** Put .lrc files named `Artist - Title.lrc` in a folder, and point **Folder with my .lrc files** at it. Folders inside it are searched too.
- **LRCLIB.** MagicChatbox sends the track's title and artist, and the album and length when known, to look up synced lyrics. This needs **Internet Access**. If nothing matches well enough, nothing is shown.

## Settings

![Options, Lyrics: sources](images/app/set-lyrics-sources.webp)

![Options, Lyrics: how it looks](images/app/set-lyrics-look.webp)

Find these under **Options** and then **Lyrics**. The page has three tabs: **Players and timing**, **How it looks** and **Sources**. Changes save as you make them.

### Players and timing

| Setting | What it does | Default |
|---|---|---|
| Follow Spotify | Follows the track Spotify reports, with its own timing. | |
| Follow Media link | Follows whatever Windows is playing. | |
| Show the words while I am on | **Desktop** and **VR** switches for where the words show. | |
| Keep lyrics available for reactions while hidden | Keeps lyrics collecting for reactions while the words are not shown. | |
| −500 ms, −100 ms, +100 ms, +500 ms | Nudge the timing. − moves words earlier, + moves them later. | |
| Reset timing | Clears the offset. | |
| Break after silence | Silence this long counts as an instrumental break (1 to 120 seconds). | 8 seconds |
| Keep the last line for | How long the last line stays before the ♪ marker takes over (1 to 60 seconds). | 6 seconds |

If the hold time is not shorter than the break time, the break setting has no effect, and the page warns you.

### How it looks

| Setting | What it does | Default |
|---|---|---|
| Lyrics layout | **Automatic** fits or pages lyrics within your Composer layout. **Full width** gives lyrics their own row and wraps when they need more space. | |
| Rolling lyrics | Shows the next line below the current one when it fits. | On |
| When to show the next line | **As space allows**, **Last 3 seconds** or **Last 5 seconds**. Needs Rolling lyrics. | As space allows |
| Seconds until the next line | Shows a countdown here and on player cards. | On |
| Show a ♪ before the lyric | Adds a note and a space before each line. Those two characters take room from the words. | On |
| Raise backing vocals above the line | Removes the brackets around backing vocals and raises them, so the main line stays full size. | On |
| Show a marker during intros and instrumental breaks | Shows a marker while nobody is singing. Off leaves the line empty. | On |
| Which marker | **Single note ♪**, **Bouncing notes ♪ ♫ ♬**, **Trailing dots ♪ · · ·**, **Vinyl ◐ ◓ ◑ ◒**, **Pulse · • ●** or **Bouncing ball ·●··**. The animated ones step through their frames. | Trailing dots |
| Only show with room for | Hides lyrics below this much free space (0 to 144 characters). | 12 characters |
| When lyrics and the track title compete | **Hide the song title while a lyric shows**, or **Show both**. Decides which keeps the room in the line. | Hide the song title |

Long lines scroll across the space that is left. The page shows the same words with plenty of room and with almost none.

### Sources

| Setting | What it does | Default |
|---|---|---|
| Use my own .lrc files first | Looks in your folder for "Artist - Title.lrc" before asking LRCLIB. | On |
| Folder with my .lrc files | The folder searched first. Type the path or press **Browse**. | Empty |
| How sure the match must be | **Relaxed - more songs, more wrong guesses**, **Balanced - the usual choice** or **Strict - only confident matches**. Stricter shows nothing rather than the wrong words. | Balanced |
| Try a wider search | Tries simpler titles or artist credits when no match is found. Your matching rules still apply. | On |

## What gets sent

**Chatbox.** One lyric line at a time. In a break or before the first line, the marker you chose.

**Avatar parameters.** None. Lyrics only writes chatbox text.

**To LRCLIB.** The current track's title and artist, and the album and length when known, to look up synced lyrics. The cover picture is not used for the lookup. Nothing is written to disk: up to 128 lyric results are kept in memory.

**From your PC.** The track playing now (title, artist, album, length) from your media sessions and from Spotify. The cover is a small copy kept in memory only while the track plays, shown beside the line being sung. It is never saved or sent. If you use local files, MagicChatbox reads the `Artist - Title.lrc` files in your folder and the folders under it.

## Tips

- Lyrics early or late? Press **−100 ms** or **+100 ms** until it feels right. **Reset timing** clears it.
- Chatbox too busy? Raise **Only show with room for**, or turn off **Rolling lyrics**.
- Wrong words for a rare song? Use **Strict - only confident matches**. Missing words for a popular one? Try **Relaxed**.
- Songs LRCLIB does not have? Add your own `Artist - Title.lrc` file to your folder.

## Troubleshooting

| What you see | What to do |
|---|---|
| Lyrics is off until you follow Spotify or Media link. | Turn on **Follow Spotify** or **Follow Media link**. |
| Lyrics follows Spotify only. | Turn on the lyrics chip on the Media link tile to see lyrics for other players. |
| Lyrics needs Internet Access. Local .lrc files still work. | Allow **Internet Access** in **Privacy and safety**. |
| Lyrics needs access to the media on this PC. | Allow **Media Session** in **Privacy and safety**. |
| No synced words for this song. | Try **Relaxed**, **Try a wider search**, or add your own .lrc file. |
| Could not reach LRCLIB, trying again. | Check your connection. MagicChatbox retries by itself. |
| No room for Lyrics in the chatbox right now. | Lower **Only show with room for**, or free up space in the chatbox. |
| The folder window does not open | Choosing a folder is not available here. Type the folder path instead. |
