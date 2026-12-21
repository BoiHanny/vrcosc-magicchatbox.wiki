# osu!

[Home](Home) › [All guides](Guide-Directory) › Tools

> **In short:** Shows your current map and live score in the chatbox while you play osu!, in one of eight styles. MagicChatbox reads the game through tosu, a free helper app.

| You need | Time | Account |
|---|---|---|
| osu! (stable or lazer) and the free tosu app | 5 minutes | None |

![The osu! Style tab](images/app/t-osu--style.webp)

## Quick start
1. Install and start tosu. On the osu! page, **Open the tosu releases** takes you to the official downloads.
2. Start osu! and leave tosu running while you play.
3. On **Integrations** switch the **osu!** tile on. If asked, choose **Allow and turn on** (the permission is **osu! Live Play** in **Privacy and safety**).
4. Click **Settings**. On **Style** pick a style under **Pick a chatbox style**.
5. Done: while you play, the line shows in your chatbox. Until then the tile says **Waiting for osu! and tosu**; it reconnects by itself when tosu or osu! starts later.

## What you can do with it
- **Eight styles**: from a one-line scoreline to your own custom line. [See Style](#style)
- **Live numbers**: score, grade, accuracy, combo, PP, misses, health and time left.
- **Map info**: title, difficulty, mods, star rating, BPM and creator.
- **Progress bar** in Song + stats and PP chase, with the same bars as Media link and Spotify.
- **Results screen**: show your finish or fail result.
- **Song select**: optionally show the map you are about to play.
- **Tile panel**: current map and your performance.

## Settings, tab by tab
Open **Settings** on the osu! tile. Three tabs. Changes save as you make them.

### Connect
<details>
<summary><b>Connect</b>: switch and tosu port</summary>

![Options, osu!, Connect](images/app/t-osu--connect.webp)

| Setting | What it does | Default |
|---|---|---|
| osu! on | Same switch as the tile. Turns the osu! line on or off. | Off |
| Open the tosu releases | Opens tosu's official releases. | |
| Local tosu port | Port of tosu's local feed. MagicChatbox connects only to 127.0.0.1 on this PC. | 24050 |

</details>

### Style
<details>
<summary><b>Style</b>: pick the chatbox line</summary>

![Options, osu!, Style](images/app/t-osu--style.webp)

| Style | What it shows |
|---|---|
| Scoreline | Song and live stats on one line (default). |
| Song + stats | Song above progress and score. |
| Seekbar | Song, a MediaLink-style bar with times, then score. |
| PP chase | Current PP and full-combo projection. |
| Hit tally | Grade, accuracy and hit judgments. |
| Map lab | BPM, map difficulty and creator. |
| Minimal | Song, time and PP in less space. |
| Custom | Your own line with live parameters. |

| Setting | What it does | Default |
|---|---|---|
| Preview the sample as | Shows the sample line for another screen. Only the preview changes. | Playing |
| Write your own line | Jumps to the Custom line editor. | |
| Browse live parameters | Lists live values in three groups: **Map and player**, **Performance and map numbers**, **Hit details**. | |

The sample line shows a character count out of 144. The default custom line is `🎯 {title} [{difficulty}] · ⏱{remaining} · {ppstyled} · {combostyled} · {missesstyled}`. Unknown names stay as typed, so check the sample for typos.

</details>

### Fine-tune
<details>
<summary><b>Fine-tune</b>: what the line includes and when it appears</summary>

![Options, osu!, Fine-tune](images/app/t-osu--fine-tune.webp)

| Setting | What it does | Default |
|---|---|---|
| Include the artist when there is room | Adds the artist when the layout has room. | On |
| Include the map difficulty when there is room | Adds the difficulty when the layout has room. | On |
| Prefer song names in their original script | Uses the song's own script when tosu provides it. | On |
| Show active mods beside the map | Mods in the built-in layouts. | On |
| Show the map's star rating | Stars in the built-in layouts. | On |
| Use raised labels for PP, combo, misses and hits | Units as small raised labels. | On |
| Show a progress bar in Song + stats and PP chase | The eight-step strip in those two layouts. | On |
| Bar style | Pick the bar (same as Media link and Spotify). Always shows its bar. | Built-in |
| Put the time before and after the bar | Times at the real speed of the mods; drops the countdown. | On |
| Keep the line while a play is paused | Keeps the line with a pause icon. | On |
| Show a finish or failed play on the results screen | Shows the result while osu! is on the results screen. | On |
| Show the selected map before playing | Shows the map on the song select screen. | Off |

</details>

## What gets sent
<details>
<summary>Chatbox lines and avatar parameters</summary>

**Chatbox.** Text only, in the style you chose (for example song, difficulty, mods, stars, time left, PP, combo and misses). No avatar parameters. The line is limited to 144 characters, shared with every integration.

**From your PC.** From tosu on this PC (ws://127.0.0.1, port 24050 unless changed): song, difficulty, mods, mode, your player name during a run, and live numbers such as score, grade, accuracy, combo and health. It never connects anywhere else.

</details>

## Recipes
<details>
<summary><b>Crowded chatbox while you play</b></summary>

1. On **Style** pick **Minimal**.
2. On **Fine-tune** turn off **Include the artist when there is room**.
3. Done: just song, time and PP.

</details>

<details>
<summary><b>Show off a map before you start</b></summary>

1. On **Fine-tune** turn on **Show the selected map before playing**.
2. Browse maps in osu!.
3. Done: song select shows the map; the live line takes over when you play.

</details>

<details>
<summary><b>Your own scoreboard line</b></summary>

1. On **Style** pick **Custom** and press **Write your own line**.
2. Add values from **Browse live parameters**.
3. Check the sample line for typos and the 144 count.

</details>

## Troubleshooting
<details>
<summary><b>Waiting for osu! and tosu</b></summary>

Start tosu and osu! on this PC and keep tosu running while you play.

</details>

<details>
<summary><b>osu! is off</b></summary>

Turn on the switch to read the game. Your saved setup stays.

</details>

<details>
<summary><b>Allow osu! telemetry</b></summary>

Allow **osu! Live Play** in **Privacy and safety** to read the game through tosu.

</details>

<details>
<summary><b>Nothing connects</b></summary>

Check **Local tosu port** matches the port tosu uses.

</details>

## Related
[Music and Media](Music-and-Media-Guide) · [Integrations](Integrations-Guide) · [Privacy and permissions](Privacy-and-Permissions)

---

← [LiveSplit](LiveSplit-Guide)  ·  **[Window Activity](Window-Activity-Guide) →**
