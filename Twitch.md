# **Twitch**
## Show your stream status in the chatbox, and talk back to your channel.

The **Twitch** integration displays whether you are live, what you are playing, your viewer count and your follower count. It can also send announcements and shoutouts to your own channel from inside VRChat.

<br>

---

## `What do I need?`

  1. A **Twitch account** and your channel name.
  2. The 🌐 **Internet Access** permission, which MagicChatbox asks for when you enable the integration.

<br>

> [!IMPORTANT]  
> Twitch needs the 🌐 **Internet Access** permission. Decline it and the integration switches itself back off. You can grant it later under **Options → Privacy**.

<br>

---

## `How do I connect it?`

  1. Enable **Twitch** on the **Integrations** tab.
  2. Enter your **channel name**.
  3. Authorize MagicChatbox with Twitch.

<br>

---

## `What to show`

  1. **Live indicator** — mark that you are streaming. On by default.
  2. **Live prefix** — the text used. Default `LIVE`.
  3. **Viewer count** — on by default.
  4. **Game name** — what you are playing. On by default.
  5. **Stream title** — off by default, since titles are long and the chatbox is short.
  6. **Channel name** — off by default.
  7. **Follower count** — off by default.
  8. **Offline message** — what to show when you are not live. Empty by default, which hides the integration.

<br>

---

## `Labels and prefixes`

- Every label is editable, so you can shorten anything that costs too many characters.

  1. **Game prefix** — default `playing`.
  2. **Channel prefix** — default `channel`.
  3. **Stream title prefix** — default `title`.
  4. **Viewer label** — default `viewers`, and can be hidden entirely.
  5. **Follower label** — default `followers`, and can be hidden entirely.
  6. **Separator** — between values. Default ` | `.

<br>

---

## `Number formatting`

  1. **Compact viewer count** — shorten large numbers, so 12,400 becomes something like 12.4k.
  2. **Compact follower count** — the same for followers.
  3. **Use small text** — render in small characters. On by default.

<br>

---

## `Custom template`

- Leave the **template** empty and the line is assembled from the toggles above. Fill it in and you control the layout completely, using placeholders such as `{viewers}`, `{game}`, `{followers}`, `{channel}`, `{title}` and `{live}`.

<br>

---

## `Announcements`

- MagicChatbox can post an announcement to your own Twitch chat.

  1. **Enable announcements** — off by default.
  2. **Announcement message** — the text to send.
  3. **Announcement colour** — Primary by default.

<br>

---

## `Shoutouts`

- Send a shoutout to another streamer without leaving VR.

  1. **Enable shoutouts** — off by default.
  2. **Shoutout target** — the channel to shout out.
  3. **Also announce** — post an announcement alongside the shoutout. On by default.
  4. **Announcement template** — default `Go follow {user} at twitch.tv/{user}`.
  5. **Announcement colour** — Purple by default.

<br>

> [!NOTE]  
> Shoutouts and announcements post to **your own** channel using your own credentials. They are not messages to other people's chats.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
