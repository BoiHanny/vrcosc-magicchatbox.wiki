# osu!

Show your current map and live score in the chatbox while you play osu!.

![The osu! page with the Style tab](images/app/int-osu-style.webp)

## What it does

The **osu!** tile shows a live scorecard for the song you play: the map, your score, accuracy, combo and more, depending on the style you pick. The tile's panel shows the current map and your performance.

MagicChatbox reads the game through **tosu**, a separate, free app that runs on your PC.

## Set it up

1. Install and start tosu from its official releases. On the osu! page, **Open the tosu releases** takes you there.
2. Start osu! (stable or lazer). Leave tosu running while you play.
3. On the **Integrations** page, switch the **osu!** tile **ON**. If it asks for access, choose **Allow and turn on**. (The permission is called **osu! Live Play** under **Privacy and safety**.)
4. Click **Settings**. The page has three tabs: **Connect**, **Style** and **Fine-tune**.
5. On **Style**, pick a chatbox style under **Pick a chatbox style**.

MagicChatbox reconnects when tosu or osu! starts later. While it waits the tile says **Waiting for osu! and tosu**.

## Settings

![Options, osu!: style](images/app/set-osu-style.webp)

### Connect

| Setting | What it does |
| --- | --- |
| osu! on | The same switch as the tile. |
| Local tosu port | Usually 24050. MagicChatbox connects only to 127.0.0.1 on this PC. Enter a port if tosu uses another. |

### Style

| Style | What it shows |
| --- | --- |
| Scoreline | Song and live stats on one line. This is the default. |
| Song + stats | Song above progress and score. |
| Seekbar | Song, a Media link-style bar with times, then score. |
| PP chase | Current PP and full-combo projection. |
| Hit tally | Grade, accuracy and hit judgments. |
| Map lab | BPM, map difficulty and creator. |
| Minimal | Song, time and PP in less space. |
| Custom | Your own line with live parameters. |

**Preview the sample as** shows the sample line for another screen. Only the preview changes.

Under **Write your own line**, **Browse live parameters** lists live values in three groups: **Map and player**, **Performance and map numbers** and **Hit details**. The default custom line is `🎯 {title} [{difficulty}] · ⏱{remaining} · {ppstyled} · {combostyled} · {missesstyled}`. Unknown names stay as typed, so check the sample for typos.

### Fine-tune

| Setting | What it does |
| --- | --- |
| Prefer song names in their original script | Uses the song's own script when tosu provides it. On by default. |
| Include the artist when there is room | On by default. |
| Include the map difficulty when there is room | On by default. |
| Show active mods beside the map | On by default. |
| Show the map's star rating | On by default. |
| Use raised labels for PP, combo, misses and hits | Writes units as small raised labels. On by default. |
| Show a progress bar in Song + stats and PP chase | The eight-step strip. On by default. |
| Bar style | The same bars as Media link and Spotify. |
| Put the time before and after the bar | On by default. |
| Keep the line while a play is paused | Keeps the line with a pause icon. On by default. |
| Show a finish or failed play on the results screen | On by default. |
| Show the selected map before playing | Shows the map on the song select screen. Off by default. |

## What gets sent

Chatbox text only, in the style you chose. For example, a Scoreline can look like the sample in the picture above: song, difficulty, mods, star rating, time left, PP, combo and misses. No avatar parameters are sent.

What is read: from tosu on your own PC (ws://127.0.0.1, port 24050 unless you change it), the song, difficulty, mods and mode, your player name while a run is on, and live numbers such as score, grade, accuracy, combo and health. It connects to this PC only.

## Tips

- Pick **Minimal** if your chatbox is already full.
- Turn on **Show the selected map before playing** if you like to show what you are about to play.
- The chatbox line is shared by every integration (144 characters).

## Troubleshooting

| Problem | What to try |
| --- | --- |
| "Waiting for osu! and tosu" | Start tosu and osu! on this PC and keep tosu running while you play. |
| "osu! is off" | Turn on the switch to read the game. Your saved setup stays. |
| Allow osu! telemetry | Allow it in **Privacy and safety** to read the game through tosu. |
| Nothing connects | Check **Local tosu port** matches the port tosu uses. |

See also: [Integrations overview](Integrations-Guide).
