# Discord Guide

Show who is in your Discord voice call in your VRChat chatbox, and show your VRChat world on your Discord profile.

![The Discord page, Profile tab](images/app/int-discord-profile.webp)

## What it does

Discord does two separate jobs. You can use one or both.

- **Voice line.** Your chatbox shows your voice channel, how many people are in it, and who is speaking right now.
- **Discord profile.** Discord shows what you are doing in VRChat (your world, player count and more) on your Discord profile. Discord calls this Rich Presence.
- **Avatar parameters (optional).** Your avatar can react when you mute, deafen, or when someone speaks.

## Set it up

1. Open the Discord desktop app on your PC and leave it running.
2. In MagicChatbox, open **Integrations** and open the **Discord** page.
3. On the **Connect** tab, turn on **Discord on or off**.
4. If MagicChatbox says "Internet Access is off", choose **Open Privacy and safety** and allow Internet Access. You cannot sign in without it.
5. Press **Connect with Discord**. Your browser opens a Discord sign-in page.
6. Approve the sign-in in your browser. MagicChatbox shows "Finish signing in in your browser." while it waits. Press **Cancel sign-in** to stop waiting.
7. When the status reads **Connected**, you are done. "Discord voice access is available." means the voice line can work.
8. Open the **Chatbox line** tab to pick how the voice line looks, or the **Profile** tab to turn on your Discord profile.

> [!NOTE]
> If the status says "Connected with basic authorization; voice details may be unavailable.", sign-in worked but Discord did not give voice access. Try **Disconnect…** and then **Connect with Discord** again.

### Optional: use your own Discord app

Most people never need this. Open **Custom Discord app** on the Connect tab. It shows whether a custom Application ID is saved or whether MagicChatbox is "Using the bundled Application ID".

- **Discord Developer Portal** opens the Discord developer site.
- **Copy redirect address** copies the address to add in the Developer Portal under OAuth2, then Redirects.
- **Check redirect port** tests that MagicChatbox can listen for the answer.
- **Clear custom ID…** goes back to the bundled ID and removes your saved sign-in. You then connect again.

While you sign in, MagicChatbox listens on your own PC only, at `http://localhost:7386/`, for the answer your browser sends back.

## Settings

![Options, Discord: profile](images/app/set-discord-profile.webp)

![Options, Discord](images/app/set-discord.webp)

### Connect tab

| Setting | What it does |
|---|---|
| Discord on or off | Master switch. It also controls the Discord tile. Off stops the Discord and profile lines. |
| Connect with Discord | Starts the browser sign-in. |
| Cancel sign-in | Stops waiting for the browser. |
| Disconnect… | Removes the saved Discord sign-in from this PC. Your Application ID and options stay. |
| Custom Discord app | Optional Application ID and redirect tools, described above. |
| Reset Discord Options… | Restores the 25 Discord settings and the Desktop and VR routes to their defaults. The master switch, Application ID and sign-in are kept. Rich Presence is cleared. |

### Profile tab

Everything here is off until you turn on **Show VRChat on your Discord profile**.

| Setting | What it does | Default |
|---|---|---|
| Show VRChat on your Discord profile | Turns on Rich Presence. | Off |
| Start from a preset | Fills in the two lines below from a ready-made look. | None chosen |
| Profile details | The first line on your Discord profile. | `In {world}` |
| Profile status | The second line. | `{count} players • {type}` |
| Offer a join button | Lets friends who see your Discord profile ask to join your instance. | Off |

Under **Advanced**:

| Setting | What it does | Default |
|---|---|---|
| Join-button label | Text on the join button. | `Join World` |
| Large-image label | Text shown when someone hovers the large image. | `VRChat` |
| Large image key | Which large image Discord shows. | `vrchat_logo` |
| Small image key | Which small image Discord shows. | `magicchatbox` |
| Small-image label | Text for the small image. | `MagicChatbox` |
| Show how long you have been in | Shows a timer on your profile. | On |
| Show whether you are in VR | Shows if you are in VR or on desktop. | On |

The 13 profile presets are World Info, Minimal, Region, Social, World Host, Host Stats, Event Host, Now Playing, Full Status, Health, Gamer, Streamer and All Stats.

You can put these tokens in either profile line. Click a token chip to insert it.

`{world}` `{count}` `{type}` `{region}` `{status}` `{mode}` `{time}` `{media}` `{unique}` `{peak}` `{worlds}` `{heart_rate}` `{cpu}` `{window}` `{weather}` `{network}` `{viewers}` `{vr_battery}`

Some tokens only have a value when the matching integration is on. For example, `{heart_rate}` needs a heart rate source and `{media}` needs a music or media source.

### Chatbox line tab

| Setting | What it does | Default |
|---|---|---|
| Start from a preset | Fills in the line template from a ready-made look. | None chosen |
| Line template | The voice line. Leave it empty for the default behavior. | `🔊 {channel} ({count}) \| 🎙️ {speaking}` |
| Copy voice tokens | Copies the list of voice tokens. | |
| Copy preview | Copies the preview shown on the page. | |
| When nobody is speaking | Replaces the speaker names in `{speaking}` when nobody is talking. | `Quiet...` |
| When you are not in a voice call | Leave empty to drop Discord from the chatbox when you are not in a call. | Empty |
| How many speakers to name | How many speaker names fit in the line (0 to 20). | 2 |
| Show mute and deafen icons | Adds an icon next to a name when that person is muted or deafened. | On |
| Muted icon | The icon for muted people. | `ᵐᵘᵗᵉᵈ` |
| Deafened icon | The icon for deafened people. | `ᵈᵉᵃᶠᵉⁿ` |
| Leave yourself out of the speaker list | Your own name is not listed when you talk. | Off |
| Show only how many people are in the call | Shows a number instead of naming anyone. | Off |
| Wait before a speaker change counts | Milliseconds to wait before a speaker change shows (0 to 5000). Raise it if names flicker. | 500 |
| Connect when this app starts | Links to Discord on launch. Needs Discord to be running. | Off |
| Send mute and deafen to your avatar | Sets avatar parameters when you mute or deafen in Discord. | Off |
| Send who is speaking to your avatar | Sets an avatar parameter while someone in the call is talking. | Off |

Voice tokens:

| Token | Meaning |
|---|---|
| `{channel}` | Voice channel name |
| `{count}` | People in the channel |
| `{speaking}` | Names of who is speaking |
| `{speaking_count}` | How many are speaking |
| `{mute_emoji}` | Your mute or deafen icon |
| `{mute_state}` | Your mute state as text |
| `{voice_state}` | Your voice state as text |
| `\n` | New line |

The nine voice presets are Detailed, Compact, Minimal, Speaker Count, Count Only, Multi-line, Speaker Focus, Status Bar and Emoji Rich. Preset text is always in English.

## What gets sent

**Chatbox.** With the default template, a call looks like this:

Example: `🔊 General (4) | 🎙️ Sam, Alex`

If more people are speaking than you chose to name, the line ends with `(+N)`. If the line is too long for the chatbox, MagicChatbox names fewer speakers first and then falls back to the count.

**Avatar parameters.** Only when the two avatar toggles are on:

| Parameter | Type | Sent when |
|---|---|---|
| `/avatar/parameters/DiscordMuted` | Bool | **Send mute and deafen to your avatar** is on |
| `/avatar/parameters/DiscordDeafened` | Bool | **Send mute and deafen to your avatar** is on |
| `/avatar/parameters/DiscordInVC` | Bool | **Send who is speaking to your avatar** is on |
| `/avatar/parameters/DiscordVCCount` | Float | **Send who is speaking to your avatar** is on |
| `/avatar/parameters/DiscordSpeaking` | Bool | **Send who is speaking to your avatar** is on |

These parameters go back to false or 0 when the module resets.

**Privacy.** Voice-channel names and speaker names can appear in your VRChat chatbox, where other people in your instance can read them. Rich Presence sends your profile lines to Discord.

## Tips

- Use **Show only how many people are in the call** if you do not want to show names to your instance.
- Names flicker? Raise **Wait before a speaker change counts**.
- Leave **When you are not in a voice call** empty so the Discord line disappears when you leave a call.
- Pair a Rich Presence preset with other integrations. **Now Playing** and **Health** use your music and heart rate.

## Troubleshooting

- **The Connect button is greyed out.** Allow Internet Access in Privacy and safety first.
- **Nothing appears in the chatbox.** Check that the status says Connected, that you are in a voice call, and that the Discord tile is on.
- **Names are missing.** Check that the status says "Discord voice access is available." If not, disconnect and connect again.
- **My profile does not show VRChat.** Turn on **Show VRChat on your Discord profile**. Make sure Discord is running on the same PC.
- **Connect on start does nothing.** Discord must already be running when MagicChatbox starts.
- **The browser sign-in never finishes.** Press **Cancel sign-in** and try again. With a custom app, use **Check redirect port**.

Next: [Twitch Guide](Twitch-Guide), [OBS Guide](OBS-Guide), [TikTok Live Guide](TikTok-Live-Guide).
