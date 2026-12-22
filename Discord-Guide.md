# Discord

[Home](Home) › [All guides](Guide-Directory) › Tools

> **In short:** Shows who is in your Discord voice call (and who is talking) in your VRChat chatbox, and shows your VRChat world on your Discord profile. Your avatar can also react when you mute or someone speaks. Use one part or all of them.

| You need | Time | Account |
|---|---|---|
| The Discord desktop app running on this PC | 3 minutes | Your Discord account ([see Accounts and keys](Accounts-and-Keys-Guide#discord)) |

![The Discord page, Profile tab](images/app/int-discord-profile.webp)

## Quick start
1. Open the Discord desktop app on this PC and leave it running.
2. In MagicChatbox open **Integrations**, then the **Discord** page, **Connect** tab.
3. Turn on **Discord on or off**. If it says "Internet Access is off", choose **Open Privacy and safety** and allow Internet Access.
4. Press **Connect with Discord** and approve the sign-in in your browser.
5. Done: the status reads **Connected**, and "Discord voice access is available." means the voice line can work. Join a voice call and the line appears in your chatbox.

> [!NOTE]
> "Connected with basic authorization; voice details may be unavailable." means sign-in worked but Discord gave no voice access. Press **Disconnect…**, then **Connect with Discord** again.

## What you can do with it
- **Voice line.** Channel name, people in the call and who is speaking, e.g. `🔊 General (4) | 🎙️ Sam, Alex`. [See Chatbox line](#chatbox-line).
- **Presets.** Nine voice-line looks and 13 profile looks to start from.
- **Discord profile.** Your world, player count, how long you have been in, and more, on your Discord profile (Rich Presence). [See Profile](#profile).
- **Join button.** Let friends who see your profile ask to join your instance.
- **Mute and deafen icons** next to names in the line.
- **Hide names.** Show only how many people are in the call.
- **Avatar parameters.** Mute, deafen, in-call, call size and speaking. [See What gets sent](#what-gets-sent).
- **Your own Discord app** (optional, rarely needed). [See Connect](#connect).

## Settings, tab by tab

<a id="connect"></a>

<details>
<summary><b>Connect</b>: sign in and reset</summary>

![Options, Discord, Connect](images/app/t-discord--connect.webp)

| Setting | What it does | Default |
|---|---|---|
| Discord on or off | Master switch, also the Discord tile. Off stops the Discord and profile lines. | Off |
| Connect with Discord | Starts the browser sign-in. | |
| Cancel sign-in | Stops waiting for the browser ("Finish signing in in your browser."). | |
| Disconnect… | Removes the saved Discord sign-in from this PC. Your Application ID and options stay. | |
| Custom Discord app | Optional Application ID and redirect tools (below). | Bundled ID |
| Reset Discord Options… | Restores the 25 Discord settings and the Desktop and VR routes to defaults. The master switch, Application ID and sign-in are kept. Rich Presence is cleared. | |

**Custom Discord app** (most people never need it). The panel shows whether a custom Application ID is saved or "Using the bundled Application ID". It offers a link to the Discord developer site, **Copy redirect address** (add it in the Developer Portal under OAuth2, then Redirects), **Check redirect port** (tests that MagicChatbox can listen for the answer) and **Clear custom ID…** (back to the bundled ID, removes your saved sign-in).

While you sign in, MagicChatbox listens on your own PC only, at `http://localhost:7386/`, for the answer your browser sends back.

</details>

<a id="profile"></a>

<details>
<summary><b>Profile</b>: show VRChat on your Discord profile</summary>

![Options, Discord, Profile](images/app/t-discord--profile.webp)

Everything here is off until you turn on **Show VRChat on your Discord profile**.

| Setting | What it does | Default |
|---|---|---|
| Show VRChat on your Discord profile | Turns on Rich Presence. | Off |
| Start from a preset | Fills in the two lines from a ready-made look. | None chosen |
| Profile details | First line on your profile. | `In {world}` |
| Profile status | Second line. | `{count} players • {type}` |
| Offer a join button | Friends who see your profile can ask to join your instance. | Off |

Under **Advanced**:

| Setting | What it does | Default |
|---|---|---|
| Join-button label | Text on the join button. | `Join World` |
| Large-image label | Hover text for the large image. | `VRChat` |
| Large image key | Which large image Discord shows. | `vrchat_logo` |
| Small image key | Which small image Discord shows. | `magicchatbox` |
| Small-image label | Hover text for the small image. | `MagicChatbox` |
| Show how long you have been in | Timer on your profile. | On |
| Show whether you are in VR | Shows VR or desktop. | On |

The 13 presets: World Info, Minimal, Region, Social, World Host, Host Stats, Event Host, Now Playing, Full Status, Health, Gamer, Streamer, All Stats.

Tokens for either line (click a chip to insert it): `{world}` `{count}` `{type}` `{region}` `{status}` `{mode}` `{time}` `{media}` `{unique}` `{peak}` `{worlds}` `{heart_rate}` `{cpu}` `{window}` `{weather}` `{network}` `{viewers}` `{vr_battery}`. Some only have a value when the matching integration is on, e.g. `{heart_rate}` needs a heart-rate source and `{media}` needs a music or media source.

</details>

<a id="chatbox-line"></a>

<details>
<summary><b>Chatbox line</b>: the voice-channel line</summary>

![Options, Discord, Chatbox line](images/app/t-discord--chatbox-line.webp)

| Setting | What it does | Default |
|---|---|---|
| Start from a preset | Fills in the template from a ready-made look. | None chosen |
| Line template | The voice line. Empty means default behavior. | `🔊 {channel} ({count}) \| 🎙️ {speaking}` |
| Copy voice tokens | Copies the token list. | |
| Copy preview | Copies the preview shown on the page. | |
| When nobody is speaking | Replaces the names in `{speaking}` when it is quiet. | `Quiet...` |
| When you are not in a voice call | Leave empty to drop Discord from the chatbox outside a call. | Empty |
| How many speakers to name | Names that fit in the line (0 to 20). | 2 |
| Show mute and deafen icons | Icon next to a muted or deafened person. | On |
| Muted icon | Icon for muted people. | `ᵐᵘᵗᵉᵈ` |
| Deafened icon | Icon for deafened people. | `ᵈᵉᵃᶠᵉⁿ` |
| Leave yourself out of the speaker list | Your name is not listed when you talk. | Off |
| Show only how many people are in the call | A number instead of names. | Off |
| Wait before a speaker change counts | Milliseconds (0 to 5000). Raise it if names flicker. | 500 |
| Connect when this app starts | Links to Discord on launch. Discord must already be running. | Off |
| Send mute and deafen to your avatar | Sets avatar parameters when you mute or deafen. | Off |
| Send who is speaking to your avatar | Sets avatar parameters for call state and speaking. | Off |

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

The nine voice presets: Detailed, Compact, Minimal, Speaker Count, Count Only, Multi-line, Speaker Focus, Status Bar, Emoji Rich. Preset text is always English.

</details>

## What gets sent
<details>
<summary>Chatbox lines, avatar parameters and privacy</summary>

**Chatbox.** With the default template: `🔊 General (4) | 🎙️ Sam, Alex`. If more people speak than you chose to name, the line ends with `(+N)`. If the line is too long, MagicChatbox names fewer speakers first, then falls back to the count.

**Avatar parameters** (only when the two avatar toggles are on):

| Parameter | Type | Sent when |
|---|---|---|
| `/avatar/parameters/DiscordMuted` | Bool | **Send mute and deafen to your avatar** is on |
| `/avatar/parameters/DiscordDeafened` | Bool | same |
| `/avatar/parameters/DiscordInVC` | Bool | **Send who is speaking to your avatar** is on |
| `/avatar/parameters/DiscordVCCount` | Float | same |
| `/avatar/parameters/DiscordSpeaking` | Bool | same |

Mute and deafen reach the avatar at once. They go back to false or 0 when the module resets.

**Privacy.** Channel and speaker names can appear in your chatbox, where people in your instance can read them. Rich Presence sends your two profile lines to Discord.

</details>

## Recipes

<details>
<summary><b>Show a quiet "who's talking" line without naming anyone</b></summary>

1. **Chatbox line** tab: turn on **Show only how many people are in the call**.
2. Leave **When you are not in a voice call** empty so the line vanishes outside a call.
3. Optional: set **When nobody is speaking** to something short.

</details>

<details>
<summary><b>Show your heart rate and song on your Discord profile</b></summary>

1. Set up [Heart Rate](Heart-Rate-Guide) and [Spotify](Spotify-Guide) or [Music and Media](Music-and-Media-Guide).
2. **Profile** tab: turn on **Show VRChat on your Discord profile**.
3. Press **Start from a preset** and pick **Now Playing** or **Health**, or write your own line with `{media}` and `{heart_rate}`.

</details>

<details>
<summary><b>Make your avatar light up when you talk to friends</b></summary>

1. **Chatbox line** tab: turn on **Send who is speaking to your avatar**.
2. On your avatar, drive an animation from the `DiscordSpeaking` bool.
3. Optional: use `DiscordMuted` to show a mute badge. See [Avatar Link](Avatar-Link-Guide) for avatar setup.

</details>

## Troubleshooting

<details>
<summary><b>The Connect button is greyed out</b></summary>

Allow Internet Access in Privacy and safety first. See [Privacy and permissions](Privacy-and-Permissions).

</details>

<details>
<summary><b>Nothing appears in the chatbox</b></summary>

Check the status says Connected, you are in a voice call, and the Discord tile is on.

</details>

<details>
<summary><b>Names are missing</b></summary>

Check the status says "Discord voice access is available." If not, **Disconnect…** and connect again.

</details>

<details>
<summary><b>My profile does not show VRChat</b></summary>

Turn on **Show VRChat on your Discord profile** and keep Discord running on the same PC.

</details>

<details>
<summary><b>Connect on start does nothing, or the sign-in never finishes</b></summary>

Discord must already be running when MagicChatbox starts. For a stuck sign-in press **Cancel sign-in** and retry; with a custom app use **Check redirect port**.

</details>

## Related
[Twitch](Twitch-Guide) · [OBS](OBS-Guide) · [TikTok Live](TikTok-Live-Guide) · [Reactions](Reactions-Guide) · [Chatbox](Chatbox-Guide) · [Accounts and keys](Accounts-and-Keys-Guide#discord)

---

← [VRChat Radar](VRChat-Radar-Guide)  ·  **[Choose another guide →](Guide-Directory)**
