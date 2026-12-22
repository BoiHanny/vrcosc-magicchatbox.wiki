# Twitch

[Home](Home) › [All guides](Guide-Directory) › Voice and streaming

> **In short:** Shows your stream status (live marker, game, viewers, followers, title) in the VRChat chatbox, and lets you post announcements and shoutouts to your Twitch chat. Twitch setup is manual: your own Twitch app and an access key.

| You need | Time | Account |
|---|---|---|
| A Twitch channel, a Twitch app Client ID and an access key | 10 minutes the first time | Twitch ([see Accounts and keys](Accounts-and-Keys-Guide#twitch)) |

![The Twitch page, Chatbox line tab](images/app/int-twitch-preview.webp)

## Quick start
1. **Integrations**, then the **Twitch** page, **Connect** tab. Turn on **Twitch on or off** and allow Internet Access if asked.
2. Type your **Channel name**.
3. In the [Twitch Developer Console](https://dev.twitch.tv/console/apps) open your app with **Manage**, copy the **Client ID**, paste it in **Client ID** and press **Save Client ID**.
4. Press **Open the token page**. It opens twitchtokengenerator.com, a third-party site that is not Twitch and handles your token. Request `moderator:read:followers` (follower count) and, if wanted, `moderator:manage:announcements` and `moderator:manage:shoutouts`.
5. Paste the token into **Access key** and press **Save access key**.
6. Press **Check and connect**.
7. Done: go live and the chatbox shows `LIVE | playing <game> | viewers <n>`.

If you see "The token works, but it is missing the follower permission, so the follower count will not show.", make a new token that includes `moderator:read:followers`.

Your Client ID and access key are saved encrypted for your Windows account and never shown again. **Paste** reads your clipboard only when you press it.

## What you can do with it
- **Live marker, game and viewers** in the chatbox while you stream.
- **Followers, title and channel name** as optional parts. [See Chatbox line](#chatbox-line).
- **Your own wording** for every part, small text, big numbers shortened (1.2K).
- **Custom layout** with `{viewers}`, `{followers}` and `{followersWithLabel}`.
- **Announcements** to your Twitch chat, five colours. [See Post to chat](#post-to-chat).
- **Shoutouts** to another channel, with an optional announcement.
- **Reactions** can send announcements and shoutouts for you.

## Settings, tab by tab

<details>
<summary><b>Connect</b>: channel, Client ID and access key</summary>

[![Twitch settings in MagicChatbox](images/app/settings-twitch.png)](images/app/settings-twitch.png)

| Setting | What it does | Default |
|---|---|---|
| Twitch on or off | Master switch, also the tile. Off means nothing from Twitch reaches the chatbox. | Off |
| Client ID / Save Client ID | Your Twitch app's Client ID, saved encrypted. | Not saved |
| Access key / Save access key | Your user access token, saved encrypted. | Not saved |
| Channel name | Your Twitch channel. | Empty |
| Check and connect | Tests the Client ID and access key with Twitch. | |
| Open the token page | Opens the token site in your browser. | |
| Disconnect… | Forgets the saved Client ID and access key on this PC. Channel name and other choices stay. | |
| Ask Twitch for new numbers every | Seconds between refreshes (15 to 3600). | 60 |
| Reset Twitch… | Resets line options, wording, announcements, shoutouts and routes. Channel name, Client ID, access key and the tile switch are kept. | |

</details>

<a id="chatbox-line"></a>

<details>
<summary><b>Chatbox line</b>: what the line says</summary>

![Options, Twitch, Chatbox line](images/app/t-twitch--chatbox-line.webp)

Two preview boxes show the line with stand-in numbers: one while live, one for when the stream is over.

| Part | Shown by default | Word before it |
|---|---|---|
| Say that you are live | On | `LIVE` |
| What you are playing | On | `playing` |
| How many are watching | On | `viewers` |
| Your follower total | Off | `followers` |
| Your stream title | Off | `title` |
| Your channel name | Off | `channel` |

The part table has **Show**, **Word**, **Word before it** and **Shorten**. **Word** and **Shorten** apply to the viewer and follower rows. **Shorten** (default off) turns big numbers into forms like 1.2K.

| Setting | What it does | Default |
|---|---|---|
| Write the words small | Small text for the words. | On |
| What sits between each part | Separator. A custom layout overrides it. | ` \| ` |
| Write your own layout (optional) | Build the line yourself. Blank uses the switches. | Empty |
| Show this when the stream is over | What shows when you are not live. | Empty |

With **Show this when the stream is over** empty, Twitch drops out of the chatbox when the stream ends.

</details>

<a id="post-to-chat"></a>

<details>
<summary><b>Post to chat</b>: announcements and shoutouts</summary>

![Options, Twitch, Post to chat](images/app/t-twitch--post-to-chat.webp)

These go to your Twitch chat, not the chatbox.

| Setting | What it does | Default |
|---|---|---|
| Allow announcements | Highlighted messages in Twitch chat. Needs the announcements permission. | Off |
| Message | What the announcement says. | Empty |
| Send now | Sends it. | |
| Colour | Primary (Twitch purple), Blue, Green, Orange or Purple. | Primary (Twitch purple) |
| Allow shoutouts | Points viewers to another streamer. Needs the shoutouts permission. | Off |
| Channel to shout out | The channel to point at. | Empty |
| Also post an announcement | Posts an announcement with the shoutout. | On |
| What that message says | `{user}` is their name, `{url}` their link. | `Go follow {user} at twitch.tv/{user}` |
| Colour (shoutout) | Colour of that announcement. | Purple |

</details>

Twitch comes back by itself after an outage. If your access key is no longer accepted, connect Twitch again.

## What gets sent
<details>
<summary>Chatbox line and network</summary>

**Chatbox**, live, with defaults: `LIVE | playing Beat Saber | viewers 1234`. The live marker is written as typed; other parts are the word, a space, then the value. Parts you turn off are skipped.

**Network.** MagicChatbox talks to `api.twitch.tv` and `id.twitch.tv`. It sends your account details and any announcement or shoutout you send, or that a reaction sends for you.

</details>

## Recipes

<details>
<summary><b>A short, clean stream line</b></summary>

1. **Chatbox line** tab: turn off **What you are playing**.
2. Tick **Shorten** on the viewers row.
3. Set **What sits between each part** to ` · ` if you like.

</details>

<details>
<summary><b>Announce your world to Twitch chat with one press</b></summary>

1. **Post to chat** tab: turn on **Allow announcements**.
2. Type your **Message** (e.g. the world name) and a **Colour**.
3. Press **Send now**, or have a [Reaction](Reactions-Guide) send it for you.

</details>

<details>
<summary><b>Raid or guest shoutout</b></summary>

1. Turn on **Allow shoutouts**.
2. Put the friend's name in **Channel to shout out** and keep **Also post an announcement** on.
3. Press **Send now**.

</details>

## Troubleshooting

<details>
<summary><b>"Access token expired — please re-authenticate in settings."</b></summary>

Make a new token on the token page, save it as the **Access key**, then press **Check and connect**.

</details>

<details>
<summary><b>"Channel not found" or "Failed to refresh stream data."</b></summary>

Fix the **Channel name**, or check your internet connection and try again.

</details>

<details>
<summary><b>Follower count is missing</b></summary>

Your token lacks `moderator:read:followers`. Make a new token with it.

</details>

<details>
<summary><b>"Announcements are disabled." / "Shoutouts are disabled."</b></summary>

Turn on **Allow announcements** or **Allow shoutouts**. "Enter a message first." / "Enter a channel name." means the field is empty.

</details>

<details>
<summary><b>Nothing shows in the chatbox</b></summary>

Check **Twitch on or off**, that you are actually live, and the Twitch tile.

</details>

## Related
[Discord](Discord-Guide) · [OBS](OBS-Guide) · [TikTok Live](TikTok-Live-Guide) · [Reactions](Reactions-Guide) · [Accounts and keys](Accounts-and-Keys-Guide#twitch)

---

← [OBS](OBS-Guide)  ·  **[Streamer.bot](Streamer-bot-Guide) →**
