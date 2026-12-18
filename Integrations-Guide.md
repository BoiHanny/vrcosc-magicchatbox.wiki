# Integrations

Every integration in MagicChatbox 1.1 in one place: what it does, and where to read more.

![A tile on the Integrations page](images/app/int-weather-live.webp)

## What it does

![The Integrations page: each integration with its state, chips, Outputs, Settings and switch](images/app/integrations-page.webp)

An integration feeds something into your chatbox: the song you play, your clock, your heart rate, the world you are in. The **Integrations** page shows one tile for each. You switch tiles on, choose where their text appears, and open their settings.

All integrations share the same chatbox line (144 characters). If the line is too long, items lower in your layout are left out first.

## All integrations

| Integration | What it does | Guide |
| --- | --- | --- |
| Status | Save messages in sets, cycle through them, and set an Away message. | [Status](Status-and-Away-Guide) |
| Avatar link | Reads and writes your avatar's parameters in VRChat over OSC. It sends nothing to the chatbox. | [Avatar link](Avatar-Link-Guide) |
| Voicemod | Choose a voice, play a sound or use microphone controls. | [Voicemod](Voicemod-Guide) |
| Window activity | Shows the app in front and whether you are on Desktop or in VR. | [Window activity](Window-Activity-Guide) |
| Twitch | Shows live status, viewer count and category. | [Twitch](Twitch-Guide) |
| OBS | Shows stream, recording and scene activity. The panel has scene, recording, streaming and audio controls. | [OBS](OBS-Guide) |
| TikTok | Shows profile followers, follower gains and optional live activity. | [TikTok](TikTok-Live-Guide) |
| Discord | Shows who is talking in your Discord voice channel. Can also show VRChat activity on your Discord profile. | [Discord](Discord-Guide) |
| Spotify | Shows the track, artist and chosen playback details. The panel has playback, progress, volume and the queue. | [Spotify](Spotify-Guide) |
| osu! | Live scorecard for the song you play, using tosu. | [osu!](Osu-Guide) |
| VRChat radar | Reads VRChat's log for your world, arrivals, departures and photos. | [VRChat radar](VRChat-Radar-Guide) |
| Heart rate | Shows your pulse from Pulsoid. Can also send heart-rate values to your avatar over OSC. | [Heart rate](Heart-Rate-Guide) |
| PC stats | Shows CPU, GPU, memory and other hardware readings. | [PC stats](PC-Stats-Guide) |
| VR performance | Shows SteamVR frame time, reprojection and spare performance. Runs only in VR. | [VR performance](VR-Guide) |
| VR gear battery | Shows headset, controller and tracker charge. Runs only in VR. | [VR gear battery](VR-Guide) |
| Network speed | Shows upload and download rates, session peaks and totals. | [Network speed](PC-Stats-Guide) |
| Weather | Shows temperature, feels-like, wind and humidity for your chosen location. | [Weather](Time-and-Weather-Guide) |
| Time | Shows local time and time zone. | [Time](Time-and-Weather-Guide) |
| Soundpad | Shows the Soundpad clip that is playing. | [Soundpad](Soundpad-Guide) |
| Scoreboard | Pins chosen totals and rotates the rest through the chatbox. | [Scoreboard](Scoreboard-Guide) |
| Media link | Uses media playing on your PC, from supported browsers and music apps. | [Media link](Music-and-Media-Guide) |
| Lyrics | Shows the lyric of the song that is playing. It is a switch on the Spotify and Media link tiles. | [Lyrics](Lyrics-Guide) |

## How the Integrations page shows state

Each tile has a name, an **i** button for an explanation, a status line, and a switch.

**The switch.** **ON** or **OFF** starts or stops the integration. **Hide** only removes the tile. It does not switch the integration off.

**The status line** says what the integration is doing. You may see **Off**, **Starting**, **Turning on**, **Stopping**, **Waiting to start**, **Waiting to stop**, **Request refused** with a reason, or **Couldn't save** if a change did not stick. A hidden tile says **Hidden · switched on** or **Hidden · switched off**. Many tiles show a live value instead, such as the current time.

**The chatbox badge.**

| Badge | Meaning |
| --- | --- |
| In chatbox | The integration has a place in your chatbox layout. |
| Not in layout · Add | It is on, but not in your layout yet. Click it to add it. |
| Off in VR / Off in Desktop | It is in your layout, but its text is switched off for the mode you are in. Use **Turn on for VR** or **Turn on for Desktop**. |
| Works in VR only | The integration runs only in VR. |

**Where its text appears.** Open **Outputs** on a tile for **Desktop chatbox** and **VR chatbox**. These choose when the text appears. They do not start or stop the integration. **Reactions** makes readings available to statuses and reactions, separate from the text lines.

**Chips and buttons.**

| Chip or button | Meaning |
| --- | --- |
| VR ONLY | Available in VR mode. |
| NEW | The tile arrived since you last looked. |
| Set up {name} | The integration needs setup. |
| Fix {name} | Something needs fixing. |
| Connect Spotify, Connect Twitch, Connect OBS, Connect Discord, Connect Pulsoid, Add a Voicemod key | Sign in or add the key it needs. |
| {name} needs access, with **Allow and turn on** and **Not now** | It needs a permission. **Allow and turn on** records the permission and starts it. **Not now** changes nothing. |
| Open Privacy and safety | Go to the permission settings. |
| Settings, Panel | Open its options or its live panel. |

**Finding things.** Use **Search integrations**, or filter by **All**, **On**, **Needs setup** and **Hidden**. Each filter shows its count. **Arrange** lets you set the order of tiles and of your chatbox line, hide tiles in bulk, and undo. Hiding never changes a switch.

## Tips

- Permissions can be changed at any time under **Privacy and safety**.
- Switch off tiles you do not use. They free up room on your chatbox line.
- If a tile says it cannot run in your mode, nothing is wrong. Your saved choices are kept.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| A tile is on but nothing shows in the chatbox | Check the badge. It may say **Not in layout · Add** or **Off in VR** or **Off in Desktop**. |
| A tile says it needs access | Choose **Allow and turn on**, or open **Privacy and safety**. |
| A tile is missing | It may be hidden. Use the **Hidden** filter and **Unhide**. |
| The line is too long | Items lower in your **Arrange** order are left out first. Reorder them or switch some off. |
