# TikTok Live

[Home](Home) › [All guides](Guide-Directory) › Voice and streaming

> **In short:** Shows your TikTok follower count in the VRChat chatbox. Optionally it also shows your live room (viewers, likes) plus short messages for follows, comments and gifts. The live part is experimental.

| You need | Time | Account |
|---|---|---|
| Your TikTok name (follower count needs nothing else) | 2 minutes; 5 for the live room | None to sign in. No TikTok password is ever asked ([see Accounts and keys](Accounts-and-Keys-Guide#tiktok)) |

![The TikTok Live page, Profile tab](images/app/settings-tiktok-live.png)

> [!WARNING]
> The LIVE connector is experimental. TikTok does not officially offer this route and it may stop working without warning.

## Quick start

**Follower count**
1. **Integrations**, then the **TikTok Live** page, **Profile** tab. Turn on **TikTok on or off** and allow Internet Access in **Privacy and safety** if asked.
2. Leave **Show my follower count in the chatbox** on.
3. Type **Your TikTok name** (`@name`, a name, or a profile address).
4. Press **Check now**.
5. Done: the chatbox shows `TikTok @name | 1234 followers`. A dash means no successful check yet.

**Live room (optional)**
1. **Live room** tab: turn on **Enable the optional LIVE connector**, then **I understand this may break at any time**.
2. Type **Name of the live-room host** (blank uses your profile name).
3. Start your TikTok live and press **Connect**.

## What you can do with it
- **Follower line** in the chatbox, refreshed every 30 minutes by default. [See Profile](#profile).
- **Follower-gain message** when your count goes up (TikTok does not say who followed).
- **LIVE summary:** viewers and likes. [See Chatbox](#chatbox).
- **Event messages:** follows, comments, gifts, fast likes and viewer milestones. [See Events](#events).
- **One line or two:** profile and LIVE parts together, in the order you pick.
- **Shorter numbers:** 12300 becomes 12.3k.
- **Your own wording** for every line with tokens.

## Settings, tab by tab

<a id="profile"></a>

<details>
<summary><b>Profile</b>: follower count</summary>

| Setting | What it does | Default |
|---|---|---|
| TikTok on or off | Master switch, also the tile. Collects only with Internet Access and a Desktop, VR or REACTIONS route. | Off |
| Show my follower count in the chatbox | Adds your follower line. | On |
| Your TikTok name | Whose profile to check. Blank uses the LIVE host name. | Empty |
| Check now | Checks the public profile right away. | |
| Check again every | Minutes between checks (15 to 720). | 30 |
| How the follower line reads | Line template. | `TikTok @{profile} \| {followers} followers` |
| Say something when I gain followers | Message when a check finds more followers. | On |
| How the follower-gain line reads | Message template. | `TikTok +{change} followers \| {followers} total` |
| Keep the follower-gain message on screen for | Seconds (2 to 30). | 8 |
| Show both on one line | Profile and LIVE parts on one line. | On |
| Which one comes first | Profile, then LIVE, or LIVE, then profile. | Profile, then LIVE |
| What goes between them | Separator. `\n` is a new line. An empty part drops its separator. | ` \| ` |

A failed check keeps the last good count.

Follower line tokens: `{profile}` `{display_name}` `{followers}` `{follower_count}` `{updated}`. Follower-gain tokens: `{change}` `{followers}` `{follower_count}` `{profile}` `{display_name}` `{change_count}` `{updated}`.

</details>

<details>
<summary><b>Live room</b>: connect to your live</summary>

![Options, TikTok Live, Live room](images/app/t-tiktok-live--live-room.webp)

| Setting | What it does | Default |
|---|---|---|
| Connect / Disconnect | Starts or stops the live-room link. | |
| Enable the optional LIVE connector | Turns on the LIVE route. Also needs the acknowledgement and Internet Access. | Off |
| I understand this may break at any time | The acknowledgement. | Off |
| Name of the live-room host | Host to watch. Blank uses your profile name. | Empty |
| Give up after | Seconds to wait for a connection (5 to 60). | 15 |
| Try again after | Seconds before a retry (3 to 60). | 6 |
| Connect to the live room when MagicChatbox starts | Only when LIVE is enabled and acknowledged. | On |

</details>

<a id="chatbox"></a>

<details>
<summary><b>Chatbox</b>: what the LIVE line shows</summary>

| Setting | What it does | Default |
|---|---|---|
| What to show | LIVE summary only, LIVE events then summary, or LIVE events only. | LIVE events, then summary |
| Shorten large viewer and follower counts | 12300 becomes 12.3k. | On |
| Shorten the like count | 15600 becomes 15.6k. | On |
| How the LIVE summary reads | Summary template. | `LIVE @{host} \| {viewers} viewers \| {likes} likes` |

Summary tokens: `{live}` `{host}` `{viewers}` `{viewer_count}` `{likes}` `{like_count}` `{room}`.

</details>

<a id="events"></a>

<details>
<summary><b>Events</b>: follows, comments, gifts, likes, milestones</summary>

Events briefly replace the TikTok part of the line; then **What to show** decides what comes back.

| Setting | What it does | Default |
|---|---|---|
| How long each event stays | Seconds (2 to 30). | 6 |
| Say when someone follows you | Template `➕ {user} followed`. | On |
| Show comments from the live room | Template `💬 {user}: {message}`. | Off |
| Say when someone sends a gift | Template `🎁 {user} sent {gift} x{count}`. | On |
| Say when the likes come in fast | One viewer's burst. Template `❤️ {user} +{count} likes`. | Off |
| Minimum likes in one burst | Likes at once to count (5 to 5000). | 25 |
| Say when the viewer count reaches another step | Template `👀 {viewers} viewers`. | Off |
| Every this many viewers | Viewers per step (10 to 10000). | 100 |
| Keep the milestone on screen for | Seconds (2 to 30). | 4 |

Event tokens: `{user}` `{unique_id}` `{message}` `{gift}` `{count}` `{amount}` `{total}` `{host}` `{viewers}` `{viewer_count}`. Each event uses only the tokens shown beside its template in the app.

</details>

TikTok comes back by itself after an outage or a short pause that TikTok asks for.

## What gets sent
<details>
<summary>Chatbox lines and network</summary>

**Chatbox:** `TikTok @name | 1234 followers` and `LIVE @name | 120 viewers | 3.4k likes`, plus event messages.

**Network.** The follower check reads your public TikTok profile. LIVE connects to TikTok's live servers and to a third-party signing service, `tiktok.eulerstream.com`, which receives the live host name and this PC's IP address.

> [!IMPORTANT]
> Comments, follows and gifts can appear above your head in VRChat, where nearby people can read them. Viewers' usernames and comments go out through your templates. Follow and gift messages are on by default; turn them off if you do not want that.

</details>

## Recipes

<details>
<summary><b>A minimal stream line</b></summary>

1. **Chatbox** tab: set **What to show** to **LIVE events only**.
2. **Profile** tab: turn off **Show my follower count in the chatbox**.
3. Keep only the events you want on the **Events** tab.

</details>

<details>
<summary><b>Celebrate a follower goal</b></summary>

1. **Profile** tab: keep **Say something when I gain followers** on and raise **Keep the follower-gain message on screen for**.
2. Add an avatar or sound response with a [Reaction](Reactions-Guide) when the count changes.

</details>

<details>
<summary><b>Show chat comments in VRChat (carefully)</b></summary>

1. **Events** tab: turn on **Show comments from the live room**.
2. Raise **How long each event stays** so people can read it.
3. Remember nearby people read these. Turn it off for public instances.

</details>

## Troubleshooting

<details>
<summary><b>It says something is not allowed or not turned on</b></summary>

"Internet Access is not allowed. Allow it in Privacy and safety." Allow it. "Turn TikTok on at the top of this page before checking its public profile." Turn on **TikTok on or off**.

</details>

<details>
<summary><b>It asks for a name</b></summary>

"Enter a profile name, or enter the LIVE host name used as the fallback." Fill in **Your TikTok name**. "Enter the host's TikTok name, or use your profile name as the fallback." Fill in **Name of the live-room host**.

</details>

<details>
<summary><b>LIVE will not connect</b></summary>

"Enable the optional LIVE connector first." / "Acknowledge the LIVE warning before connecting." Turn both on in the Live room tab. "LIVE is already connected." / "A LIVE connection attempt is already running." Wait or press **Disconnect**. LIVE is experimental and can break without notice.

</details>

<details>
<summary><b>The follower line shows a dash</b></summary>

No successful check yet. Press **Check now**.

</details>

<details>
<summary><b>"Some saved values are outside the available range."</b></summary>

They stay unchanged until you edit them. Re-enter the value inside its range.

</details>

## Related
[Discord](Discord-Guide) · [Twitch](Twitch-Guide) · [OBS](OBS-Guide) · [Reactions](Reactions-Guide) · [Privacy and permissions](Privacy-and-Permissions) · [Accounts and keys](Accounts-and-Keys-Guide#tiktok)

---

← [YouTube Live](YouTube-Live-Guide)  ·  **[VTube Studio](VTube-Studio-Guide) →**
