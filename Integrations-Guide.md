# Integrations

[Home](Home) › [All guides](Guide-Directory) › First steps

Find a service, show its tile and decide what it can do. Some integrations display text, others control a tool or supply events for Reactions. Showing a tile does not start it.

| You need | Time | Account |
|---|---|---|
| Nothing for the page itself. Some tiles need an app or an account (see the table below) | 1 minute per tile | Depends on the tile |

![The Integrations page: each integration with its state, chips, Outputs, Settings and switch](images/app/integrations-current.png)

## Quick start
1. Open **Integrations**.
2. Find the tile you want (type in **Search integrations**, or use the **All**, **On**, **Needs setup** and **Hidden** filters).
3. If it shows **Set up {name}**, **Connect {name}** or **{name} needs access**, do that first. For a permission, choose **Allow and turn on**.
4. Flip the switch to **ON**.
5. Open **Outputs**. Choose **Desktop** or **VR** to share a line in the chatbox. Choose **Orb** for a private card or **Reactions** for automation where supported.
6. If a chatbox line is missing, check the selected mode and [Composer layout](Chatbox-Guide). An integration can run without sending anything to VRChat.

The nine experimental tools, including YouTube Live and Stream Deck, require Preview 5 or later. Look under **Hidden** to choose which ones appear.

## All integrations

| Integration | What it does | Account or app needed? | Guide |
|---|---|---|---|
| Status | Save messages in sets, cycle through them, and set an Away message. | No | [Status and Away](Status-and-Away-Guide) |
| Avatar link | Reads and writes your avatar's parameters in VRChat over OSC. Sends nothing to the chatbox. | No | [Avatar link](Avatar-Link-Guide) |
| Voicemod | Choose a voice, play a sound or use microphone controls. | Voicemod app (your own key is optional) | [Voicemod](Voicemod-Guide) |
| Window activity | Shows the app in front and whether you are on Desktop or in VR. | No | [Window activity](Window-Activity-Guide) |
| Streamer.bot | Trigger a named action on the same PC or listen for selected stream events. | Streamer.bot | [Setup](Streamer-bot-Guide) |
| VTube Studio | Use a reaction to trigger a hotkey on the model you have loaded. | VTube Studio | [Setup](VTube-Studio-Guide) |
| Home Assistant | Activate an approved scene or follow the state of a single toggle helper. | Your server | [Setup](Home-Assistant-Guide) |
| Calendar countdown | Count down to your next event using an exported calendar file. | Local .ics file | [Setup](Calendar-Countdown-Guide) |
| LiveSplit | Show elapsed time, timer state and the current split while you play. | LiveSplit | [Setup](LiveSplit-Guide) |
| MIDI controls | Map a pad, pedal or knob to a reaction. | MIDI input | [Setup](MIDI-Controls-Guide) |
| Windows app audio | Lower the volume of one approved playback app without changing the master volume. | Playing Windows app | [Setup](Windows-App-Audio-Guide) |
| YouTube Live | Use selected public livestream events in Reactions. | YouTube Data API key | [Setup](YouTube-Live-Guide) |
| Stream Deck | See whether the chatbox is on from a Stream Deck key. | Stream Deck plugin | [Setup](Stream-Deck-Guide) |
| Twitch | Shows live status, viewers and category. Can post to your chat. | Twitch ([keys](Accounts-and-Keys-Guide#twitch)) | [Twitch](Twitch-Guide) |
| OBS | Shows stream, recording and scene. The panel has scene, recording, streaming and audio controls. | OBS Studio, no account ([setup](Accounts-and-Keys-Guide#obs)) | [OBS](OBS-Guide) |
| TikTok | Shows your followers, gains and optional live activity. | Your TikTok name, no sign-in ([details](Accounts-and-Keys-Guide#tiktok)) | [TikTok](TikTok-Live-Guide) |
| Discord | Shows who is talking in your voice channel. Can also show VRChat on your Discord profile. | Discord app and account ([keys](Accounts-and-Keys-Guide#discord)) | [Discord](Discord-Guide) |
| Spotify | Shows the track and artist. The panel has playback, progress, volume and the queue. | Spotify and your own developer app ([keys](Accounts-and-Keys-Guide#spotify)) | [Spotify](Spotify-Guide) |
| osu! | Live scorecard for the song you play, using tosu. | The tosu app | [osu!](Osu-Guide) |
| VRChat radar | Reads VRChat's log for your world, arrivals, departures and photos. | No | [VRChat radar](VRChat-Radar-Guide) |
| Heart rate | Shows your pulse from Pulsoid. Can send heart-rate values to your avatar. | Pulsoid ([keys](Accounts-and-Keys-Guide#pulsoid)) | [Heart rate](Heart-Rate-Guide) |
| System Stats | Choose PC readings, network speeds, SteamVR performance and device batteries. | SteamVR for VR data | [PC and network](PC-Stats-Guide) · [VR and battery](VR-Guide) |
| Weather | Shows temperature, feels-like, wind and humidity for your place. | No | [Weather](Time-and-Weather-Guide) |
| Time | Shows local time and time zone. | No | [Time](Time-and-Weather-Guide) |
| Soundpad | Shows the Soundpad clip that is playing. | The Soundpad app | [Soundpad](Soundpad-Guide) |
| Scoreboard | Pins chosen totals and rotates the rest through the chatbox. | No | [Scoreboard](Scoreboard-Guide) |
| Media link | Uses whatever Windows says is playing, from browsers and music apps. | No | [Media link](Music-and-Media-Guide) |
| Lyrics | Shows the line being sung. It is a switch on the Spotify and Media link tiles. | No | [Lyrics](Lyrics-Guide) |

All integrations share one chatbox line (144 characters). If the line is too long, items lower in your layout are left out first.

## What you can do with it
- **Turn things on and off** with the tile switch. [See the switch](#how-a-tile-shows-its-state).
- **Choose where the text appears** under **Outputs**: **Desktop chatbox** and **VR chatbox**.
- **Hide tiles you never use.** **Hide** only removes the tile; it never switches the integration off.
- **Search and filter** with **Search integrations** and the **All**, **On**, **Needs setup**, **Hidden** filters (each shows its count).
- **Reorder** tiles and your chatbox line with **Arrange**. You can hide tiles in bulk and undo.
- **Feed Reactions.** **Reactions** on a tile makes its readings available to statuses and reactions. See [Reactions](Reactions-Guide).
- **Read what a tile does** with its **i** button.

## How a tile shows its state

<details>
<summary><b>The switch and the status line</b></summary>

**ON** or **OFF** starts or stops the integration. The status line says what it is doing: **Off**, **Starting**, **Turning on**, **Stopping**, **Waiting to start**, **Waiting to stop**, **Request refused** with a reason, or **Couldn't save** if a change did not stick. A hidden tile says **Hidden · switched on** or **Hidden · switched off**. Many tiles show a live value instead, such as the current time.

</details>

<details>
<summary><b>The chatbox badge</b></summary>

| Badge | Meaning |
|---|---|
| In chatbox | The integration has a place in your chatbox layout. |
| Not in layout · Add | It is on, but not in your layout yet. Click it to add it. |
| Off in VR / Off in Desktop | It is in your layout, but its text is switched off for the mode you are in. Use **Turn on for VR** or **Turn on for Desktop**. |
| Works in VR only | The integration runs only in VR. |

</details>

<details>
<summary><b>Chips and buttons</b></summary>

![A tile with its chips: Media link with LYRICS and BRIEFLY](images/app/int-media-link-tile.webp)

| Chip or button | Meaning |
|---|---|
| VR ONLY | Available in VR mode. |
| NEW | The tile arrived since you last looked. |
| Set up {name} | The integration needs setup. |
| Fix {name} | Something needs fixing. |
| Connect Spotify, Connect Twitch, Connect OBS, Connect Discord, Connect Pulsoid, Add a Voicemod key | Sign in or add the key it needs. |
| {name} needs access, with **Allow and turn on** and **Not now** | It needs a permission. **Allow and turn on** records it and starts the tile. **Not now** changes nothing. |
| Open Privacy and safety | Go to the permission settings. |
| Settings, Panel | Open its options or its live panel. |

</details>

## Recipes

<details>
<summary><b>Show your music and the words, only in VR</b></summary>

1. Switch **Media link** (or **Spotify**) to **ON**.
2. On the same tile, switch the **LYRICS** chip on.
3. Open **Outputs** and turn **Desktop chatbox** off, **VR chatbox** on.
4. Check the badge says **In chatbox**. See [Lyrics](Lyrics-Guide).

</details>

<details>
<summary><b>Keep the chatbox short with a tidy order</b></summary>

1. Open **Arrange**.
2. Drag the one or two items you care about most to the top.
3. Hide the tiles you do not use.
4. Items at the bottom are cut first when the line is full.

</details>

<details>
<summary><b>Stream status plus a Discord call</b></summary>

1. Switch on **Twitch** (or **OBS**) and **Discord**. Connect each if the tile asks you to.
2. Set **Outputs** for each to **Desktop chatbox**.
3. See [Twitch](Twitch-Guide), [OBS](OBS-Guide) and [Discord](Discord-Guide).

</details>

<details>
<summary><b>React to a tile</b></summary>

1. Leave **Reactions** on for the tile you want (for example **Heart rate**).
2. Open [Reactions](Reactions-Guide) and make a rule that uses its reading.

</details>

## Troubleshooting

<details>
<summary><b>A tile is on but nothing shows in the chatbox</b></summary>

Check the badge. It may say **Not in layout · Add** or **Off in VR** or **Off in Desktop**. Fix that first.

</details>

<details>
<summary><b>A tile says it needs access</b></summary>

Choose **Allow and turn on**, or open **Privacy and safety**. You can change permissions at any time. See [Privacy and permissions](Privacy-and-Permissions).

</details>

<details>
<summary><b>A tile is missing</b></summary>

It may be hidden. Use the **Hidden** filter and **Unhide**.

</details>

<details>
<summary><b>The line is too long</b></summary>

Items lower in your **Arrange** order are left out first. Reorder them or switch some off.

</details>

<details>
<summary><b>A tile says it cannot run in your mode</b></summary>

Nothing is wrong. Some tiles run only in VR. Your saved choices are kept.

</details>

## Related
[Getting started](Getting-Started-Guide) · [Reactions](Reactions-Guide) · [Privacy and permissions](Privacy-and-Permissions) · [Accounts and keys](Accounts-and-Keys-Guide)

---

← [Themes and Looks](Themes-and-Looks-Guide)  ·  **[Choose another guide →](Guide-Directory)**
