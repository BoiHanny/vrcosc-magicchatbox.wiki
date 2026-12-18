# TikTok Live Guide

Show your TikTok follower count, and optionally your live room's viewers, likes, comments and gifts, in the VRChat chatbox.

## What it does

TikTok has two parts that you can use together or on their own.

- **Your follower count.** MagicChatbox checks your public TikTok profile and shows your followers. It can also say something when your count goes up.
- **Your live room (optional LIVE connector).** While you are live on TikTok, the chatbox can show viewers and likes, plus short messages for follows, comments, gifts, fast likes and viewer milestones.

> [!WARNING]
> The LIVE connector is experimental. TikTok does not officially offer this route and it may stop working without warning. No TikTok password is requested.

## Set it up

### Follower count

1. Open **Integrations** and open the **TikTok Live** page.
2. On the **Profile** tab, turn on **TikTok on or off**.
3. Allow Internet Access in **Privacy and safety** if asked.
4. Leave **Show my follower count in the chatbox** on.
5. Type **Your TikTok name** (`@name`, a name, or a TikTok profile address).
6. Press **Check now**. The follower line shows a dash until the first successful check.

### Live room

1. On the **Live room** tab, turn on **Enable the optional LIVE connector**.
2. Read the warning, then turn on **I understand this may break at any time**.
3. Type **Name of the live-room host** (`@host`). Leave it blank to use your profile name.
4. Start your TikTok live, then press **Connect**.
5. Use the **Chatbox** and **Events** tabs to choose what appears.

## Settings


![Options, TikTok Live](images/app/set-tiktok.webp)

### Profile tab

| Setting | What it does | Default |
|---|---|---|
| TikTok on or off | Master switch. It also shows on the tile. It collects only with Internet Access and a Desktop, VR or REACTIONS route. | |
| Show my follower count in the chatbox | Adds your follower line. | On |
| Your TikTok name | Whose profile to check. Blank uses the LIVE host name. | Empty |
| Check now | Checks the public profile right away. | |
| Check again every | Minutes between checks (15 to 720). | 30 |
| How the follower line reads | The line template. | `TikTok @{profile} \| {followers} followers` |
| Say something when I gain followers | Shows a message when a check finds more followers. TikTok does not identify who followed. | On |
| How the follower-gain line reads | The message template. | `TikTok +{change} followers \| {followers} total` |
| Keep the follower-gain message on screen for | Seconds (2 to 30). | 8 |
| Show both on one line | Puts the profile and LIVE parts on one line. | On |
| Which one comes first | Profile, then LIVE, or LIVE, then profile. | Profile, then LIVE |
| What goes between them | The separator. Type `\n` for a new line. An empty part drops its separator. | ` \| ` |

A failed check keeps the last good count.

Follower line tokens: `{profile}` `{display_name}` `{followers}` `{follower_count}` `{updated}`

Follower-gain tokens: `{change}` `{followers}` `{follower_count}` `{profile}` `{display_name}` `{change_count}` `{updated}`

### Live room tab

| Setting | What it does | Default |
|---|---|---|
| Connect / Disconnect | Starts or stops the live-room link. | |
| Enable the optional LIVE connector | Turns on the LIVE route. It also needs the acknowledgement and Internet Access. | Off |
| I understand this may break at any time | The acknowledgement. | Off |
| Name of the live-room host | The TikTok host to watch. Blank uses your profile name. | Empty |
| Give up after | Seconds to wait for a connection (5 to 60). | 15 |
| Try again after | Seconds before a retry (3 to 60). | 6 |
| Connect to the live room when MagicChatbox starts | Only applies when LIVE is enabled and acknowledged. | On |

### Chatbox tab

| Setting | What it does | Default |
|---|---|---|
| What to show | LIVE summary only, LIVE events then summary, or LIVE events only. | LIVE events, then summary |
| Shorten large viewer and follower counts | For example, 12300 becomes 12.3k. | On |
| Shorten the like count | For example, 15600 becomes 15.6k. | On |
| How the LIVE summary reads | The summary template. | `LIVE @{host} \| {viewers} viewers \| {likes} likes` |

Summary tokens: `{live}` `{host}` `{viewers}` `{viewer_count}` `{likes}` `{like_count}` `{room}`

### Events tab

Events briefly replace the TikTok part of the chatbox line. Then the display mode decides what comes back.

| Setting | What it does | Default |
|---|---|---|
| How long each event stays | Seconds (2 to 30). | 6 |
| Say when someone follows you | Follow message. Template `➕ {user} followed`. | On |
| Show comments from the live room | Comment message. Template `💬 {user}: {message}`. | Off |
| Say when someone sends a gift | Gift message. Template `🎁 {user} sent {gift} x{count}`. | On |
| Say when the likes come in fast | Reports a burst from one viewer. Template `❤️ {user} +{count} likes`. | Off |
| Minimum likes in one burst | Likes at once to count as a burst (5 to 5000). | 25 |
| Say when the viewer count reaches another step | Milestone message. Template `👀 {viewers} viewers`. | Off |
| Every this many viewers | Viewers per step (10 to 10000). | 100 |
| Keep the milestone on screen for | Seconds (2 to 30). | 4 |

Event tokens: `{user}` `{unique_id}` `{message}` `{gift}` `{count}` `{amount}` `{total}` `{host}` `{viewers}` `{viewer_count}`. Each event uses only the tokens shown beside its template in the app.

## What gets sent

**Chatbox.** The follower line, the LIVE summary and event messages, for example:

Example: `TikTok @name | 1234 followers`

Example: `LIVE @name | 120 viewers | 3.4k likes`

**Network.** The follower check reads your public TikTok profile. LIVE connects to TikTok's live servers and to a third-party signing service, `tiktok.eulerstream.com`. That service receives the live host name and this PC's IP address.

> [!IMPORTANT]
> Comments, follows and gifts can appear above your head in VRChat, where nearby people can read them. Viewers' usernames and comments go out through your templates. Follow and gift messages are on by default. Turn them off if you do not want that.

## Tips

- Turn off **Show comments from the live room** (the default) unless you want comments shown in VRChat.
- Raise **How long each event stays** if messages vanish too fast.
- Use **What to show** set to **LIVE events only** for a minimal line.

## Troubleshooting

| What you see | What to do |
|---|---|
| "Internet Access is not allowed. Allow it in Privacy and safety." | Allow Internet Access. |
| "Turn TikTok on at the top of this page before checking its public profile." | Turn on **TikTok on or off**. |
| "Enter a profile name, or enter the LIVE host name used as the fallback." | Fill in **Your TikTok name**. |
| "Enter the host's TikTok name, or use your profile name as the fallback." | Fill in **Name of the live-room host**. |
| "Enable the optional LIVE connector first." / "Acknowledge the LIVE warning before connecting." | Turn those on in the Live room tab. |
| "LIVE is already connected." / "A LIVE connection attempt is already running." | Wait, or press **Disconnect** first. |
| "Some saved values are outside the available range. They stay unchanged until you edit them." | Re-enter the value inside its range. |
| The follower line shows a dash | No successful check yet. Press **Check now**. |
| LIVE stops working | The connector is experimental and can break without notice. |

Next: [Discord Guide](Discord-Guide), [Twitch Guide](Twitch-Guide), [OBS Guide](OBS-Guide).
