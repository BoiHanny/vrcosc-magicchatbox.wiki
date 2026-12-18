# Twitch Guide

Show your stream status in the chatbox, and post announcements and shoutouts to your Twitch chat from inside VRChat.

![The Twitch page, Chatbox line tab](images/app/int-twitch-preview.webp)

## What it does

- Writes a line in your chatbox while you are live. It can show a live marker, the game, viewer count, follower total, stream title and channel name.
- Posts highlighted announcements to your Twitch chat.
- Sends shoutouts to another channel.

Twitch setup is manual. You make your own Twitch app and a token, then save both in MagicChatbox. It takes a few minutes the first time.

## Set it up

1. Open **Integrations** and open the **Twitch** page.
2. On the **Connect** tab, turn on **Twitch on or off**. Allow Internet Access if MagicChatbox asks.
3. Type your **Channel name**.
4. Create a Twitch app in the Twitch Developer Console (https://dev.twitch.tv/console/apps). In the console, click **Manage** on your app and copy its **Client ID**.
5. In the private fields at the top of the page, paste the Client ID and press **Save Client ID**.
6. Press **Open the token page**. It opens twitchtokengenerator.com, a third-party site that is not Twitch. It makes your access token, so it handles that token. Request these permissions:
   - `moderator:read:followers` (needed for the follower count)
   - `moderator:manage:announcements` (optional, for announcements)
   - `moderator:manage:shoutouts` (optional, for shoutouts)
7. Paste the token into **Access key** and press **Save access key**.
8. Press **Check and connect**. MagicChatbox checks the token with Twitch.
9. If you see "The token works, but it is missing the follower permission, so the follower count will not show.", make a new token that includes `moderator:read:followers`.

Your Client ID and access key are saved encrypted for your Windows account and are never shown again. The page only says whether they are saved. The **Paste** buttons read your clipboard only when you press them.

## Settings

![Options, Twitch: chatbox line](images/app/set-twitch-line.webp)

![Options, Twitch: connect](images/app/set-twitch.webp)

### Connect tab

| Setting | What it does |
|---|---|
| Twitch on or off | Master switch. It also controls the tile. Off means nothing from Twitch reaches the chatbox. |
| Channel name | Your Twitch channel. |
| Check and connect | Tests your Client ID and access key with Twitch. |
| Open the token page | Opens the token site in your browser. |
| Disconnect… | Forgets the saved Client ID and access key on this PC. Your channel name and other Twitch choices stay. |
| Ask Twitch for new numbers every | How often MagicChatbox asks Twitch for fresh numbers, from 15 to 3600 seconds. Default 60. |
| Reset Twitch… | Resets the line options, wording, announcements, shoutouts and routes to defaults. Channel name, Client ID, access key and the tile switch are kept. |

### Chatbox line tab

Two preview boxes show the line with stand-in numbers, one while you are live and one for when the stream is over.

| Part | Default | Word before it |
|---|---|---|
| Say that you are live | On | `LIVE` |
| What you are playing | On | `playing` |
| How many are watching | On | `viewers` |
| Your follower total | Off | `followers` |
| Your stream title | Off | `title` |
| Your channel name | Off | `channel` |

The table has columns **Show**, **Word**, **Word before it** and **Shorten**. **Word** and **Shorten** apply to the viewer and follower rows. **Shorten** turns big numbers into forms like 1.2K. It is off by default.

| Setting | What it does | Default |
|---|---|---|
| Write the words small | Writes the words in small text. | On |
| What sits between each part | The separator between parts. A custom layout overrides it. | ` \| ` |
| Write your own layout (optional) | Build the line yourself. Leave blank to use the switches above. | Empty |
| Show this when the stream is over | What the chatbox shows when you are not live. | Empty |

With **Show this when the stream is over** empty, Twitch drops out of the chatbox when the stream ends.

In a custom layout you can use `{viewers}`, `{followers}` and `{followersWithLabel}`.

### Post to chat tab

These go to your Twitch chat, not the VRChat chatbox.

| Setting | What it does | Default |
|---|---|---|
| Allow announcements | Lets you send highlighted messages to Twitch chat. Needs the announcements permission. | Off |
| Message | What the announcement says. | |
| Send now | Sends the announcement. | |
| Colour | Primary (Twitch purple), Blue, Green, Orange or Purple. | Primary (Twitch purple) |
| Allow shoutouts | Points viewers to another streamer. Needs the shoutouts permission. | Off |
| Channel to shout out | The channel to point viewers to. | |
| Also post an announcement | Posts an announcement with the shoutout. | On |
| What that message says | Use `{user}` for their name and `{url}` for their link. | `Go follow {user} at twitch.tv/{user}` |
| Colour (shoutout) | Colour of the shoutout announcement. | Purple |

## What gets sent

**Chatbox.** While you are live, with the defaults:

`LIVE | playing Beat Saber | viewers 1234`

The live marker is written as typed. The other parts are written as the word, a space, then the value. Parts you turn off are skipped.

**Twitch.** MagicChatbox talks to `api.twitch.tv` and `id.twitch.tv`. It sends your account, and any announcement or shoutout you send, or that a reaction sends for you.

## Tips

- The default of 60 seconds for **Ask Twitch for new numbers every** is a good balance. The lowest allowed is 15.
- Want a shorter line? Turn off **What you are playing** and turn on **Shorten** for viewers.
- A reaction can send announcements and shoutouts for you. See the reactions page in the app.

## Troubleshooting

- **"Access token expired — please re-authenticate in settings."** Make a new token on the token page, save it as the Access key, then press **Check and connect**.
- **"Channel not found — check your channel name in settings."** Fix the **Channel name**.
- **"Failed to refresh stream data."** Check your internet connection, then try again.
- **Follower count is missing.** Your token lacks `moderator:read:followers`. Make a new token with it.
- **"Announcements are disabled." or "Shoutouts are disabled."** Turn on **Allow announcements** or **Allow shoutouts** first.
- **"Enter a message first." / "Enter a channel name."** Fill in the field, then press **Send now**.
- **Nothing shows in the chatbox.** Check **Twitch on or off**, that you are live, and the Twitch tile.

Next: [Discord Guide](Discord-Guide), [OBS Guide](OBS-Guide), [TikTok Live Guide](TikTok-Live-Guide).
