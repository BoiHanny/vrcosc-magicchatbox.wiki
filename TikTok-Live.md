# **TikTok Live**
## Show your TikTok profile, and react to your live stream as it happens.

The **TikTok Live** integration has two halves. The **profile** half shows your follower count and updates when it changes. The **live** half connects to an ongoing TikTok live stream and announces follows, gifts, comments and viewer milestones as they arrive.

<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-tiktok.png" alt="The TikTok section in Options" width="900" />

<sub>The TikTok section in Options.</sub>

<details>
<summary><b>See the rest of this section</b></summary>
<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-tiktok-2.png" alt="The TikTok section in Options (continued)" width="900" />

</details>

<br>

---

## `What do I need?`

  1. A **TikTok username** for the profile half.
  2. A **live stream** in progress for the live half.
  3. The 🌐 **Internet Access** permission, which MagicChatbox asks for when you enable the integration.

<br>

> [!IMPORTANT]  
> TikTok Live needs the 🌐 **Internet Access** permission. Decline it and the integration switches itself back off. You can grant it later under **Options → Privacy**.

<br>

---

## `Profile summary`

- The lightweight half. It needs only a username and polls occasionally.

  1. **Profile username** — whose profile to show.
  2. **Show profile summary** — on by default.
  3. **Profile template** — default `TikTok @{profile} | {followers} followers`.
  4. **Refresh interval** — how often to check, in minutes. Default **30**.

<br>

- And when your follower count moves:

  1. **Show follower change events** — on by default.
  2. **Follower change template** — default `TikTok +{change} followers | {followers} total`.
  3. **Event duration** — how long it stays up. Default **8 seconds**.

<br>

---

## `Live connector`

- The live half connects to an active broadcast.

  1. **Enable live connector** — off by default.
  2. **Host username** — whose stream to follow.
  3. **Auto-connect on startup** — on by default, once the connector is enabled.
  4. **Experimental** — enables experimental behaviour in the connector.

<br>

> [!NOTE]  
> The live connector only works while a stream is actually live. Outside a broadcast there is nothing to connect to, and only the profile half produces output.

<br>

---

## `Live summary`

  1. **Summary template** — default `LIVE @{host} | {viewers} viewers | {likes} likes`.
  2. **Compact viewer count** and **compact like count** — shorten large numbers. Both on by default.

<br>

---

## `Live events`

- Each event type can be turned on independently and has its own template.

<br>

| Event | Default | Default template |
| ------------- | ------------- | ------------- |
| **Follow** | On | `➕ {user} followed` |
| **Gift** | On | `🎁 {user} sent {gift} x{count}` |
| **Comment** | Off | `💬 {user}: {message}` |
| **Like** | Off | `❤️ {user} +{count} likes` |
| **Viewer milestone** | Off | `👀 {viewers} viewers` |

<br>

  1. **Event duration** — how long an event stays up. Default **6 seconds**.
  2. **Viewer milestone duration** — default **4 seconds**.
  3. **Like burst threshold** — how many likes must arrive together before a like event fires. Default **25**.
  4. **Viewer milestone step** — announce every this many viewers. Default **100**.

<br>

> [!CAUTION]  
> **Comment events are off by default for a reason.** Your viewers' comments would be printed into a VRChat instance, in front of people who never agreed to that and cannot see the context. Turn it on only if you understand that.

<br>

> [!TIP]  
> The like burst threshold exists because likes arrive in floods. Without it, a busy stream would fill your chatbox with nothing else.

<br>

---

## `Display and layout`

  1. **Display mode** — how events are shown. **Event overlay** by default.
  2. **Combine profile and live** — show both halves in one segment. On by default.
  3. **Output order** — **Profile then live**, or the reverse.
  4. **Combined separator** — between the two halves. Default ` | `.

<br>

---

## `Connection handling`

  1. **Reconnect delay** — how long before retrying a lost connection. Default **6 seconds**.
  2. **Connection timeout** — how long to wait when connecting. Default **15 seconds**.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
