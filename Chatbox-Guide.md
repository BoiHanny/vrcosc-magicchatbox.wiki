> [!NOTE]
> This page is for **MagicChatbox 1.1**, the new Windows app. Looking for the Classic app (0.9.x)? See [Chatbox & Chatting](Chatbox-and-Chatting).

# Chatbox Guide

[Home](Home) › [All guides](Guide-Directory) › First steps

> **In short:** Everything above your head in VRChat is one chatbox message that MagicChatbox builds for you: your integrations, your status and anything you type. You choose what goes in on the **Composer** timeline, and you send your own words from the **chat bar**.

| You need | Time | Account |
|---|---|---|
| VRChat with OSC turned on | 2 minutes | None for chat. [Voice and AI](Voice-and-AI-Guide#choose-your-providers) includes local and online options. |

[![Easy Composer with the Live panel showing a track, a dance night status, heart rate and frame rate](images/app/composer-simple.png)](images/app/composer-simple.png)

## Quick start
1. In VRChat open the Action Menu, **Options**, **OSC**, and set it to **Enabled**.
2. In MagicChatbox turn the **Chatbox** switch on. Off stops the chatbox text, avatar values and microphone presses sent to VRChat; integrations and reactions keep running.
3. Open the **Composer**. Add what you want from the **Add to the message** strip. Use **+ Your text** for a line of your own.
4. Read the size line above the timeline, for example "Worst case: fits. 67 of 144 characters, 2 of 9 rows".
5. Click the box that says **Send a chat message**, type, and press **Enter**.
6. Done: your line shows above your head, and the **Live** badge in the Composer says "This is what other people see right now."

## What you can do with it
- **Mix many things in one message**: each integration gets a lane on the timeline. See **How a message is built** below.
- **Keep it inside VRChat's limits**: 144 characters and 9 lines. An emoji counts as 2. See **How a message is built** below.
- **Type your own messages**: Enter sends, **Resend** sends again, **Edit** changes it, **Stop message** takes it out.
- **Live typing**: let people nearby watch your words appear as you type (see **Chatting options** below).
- **Suggestions**: a grey suggestion finishes your sentence; **Tab** accepts it.
- **Translate or restyle** a message as you send it (needs OpenAI).
- **Long messages as pages**: send a long text in parts instead of refusing it.
- **Different layouts for desktop and VR**: one timeline for both, or a profile each.
- **Hide words and worlds**: turn chosen words into `***` and keep the chatbox quiet in chosen worlds.
- **Dress it up** with a frame and effects: [Themes and Looks](Themes-and-Looks-Guide).

> [!TIP]
> **Pause** in the Composer stops sending and freezes what you see. **Resume** carries on from there. Changes are live, so there is no Save button.

## Settings, tab by tab

Three places hold chatbox settings. In the app: **Options**, **Chatting**, and **Options**, **Chatbox editor** with its tabs **Sending** and **Editor**.

<details>
<summary><b>Chatting options</b>: how your typed messages go out</summary>

![Chat & Voice with the microphone and live captions button below the draft](images/app/voice-chat.png)

The page has five cards. Changes save as you make them.

**How your message goes out**

| Setting | What it does | Default |
|---|---|---|
| Put an icon in front of my messages | Adds 💬 before your messages. | Off |
| Use my own icons in chat messages | Uses your own icon list instead of 💬. Needs the switch above. | Off |
| How long a message stays up | Seconds VRChat keeps the line before it clears. | 15 |
| Keep a sent message on screen | 0 uses the time above. Otherwise 2 to 60 seconds. | 0 |

**Live typing**

| Setting | What it does | Default |
|---|---|---|
| Show my words while I am still typing them | People nearby see the line as it appears. | Off |
| Count it as sent when I stop typing or click away | Adds the visible line to history and starts its countdown. | On |
| Count it as finished after | Milliseconds, 2000 to 20000. Too short and the line can clear mid-sentence. | 6000 |
| Update the chatbox at most every | Milliseconds, 1000 to 3000. VRChat drops messages that arrive too fast. | 1200 |

**Finishing your sentences**

| Setting | What it does | Default |
|---|---|---|
| Suggest the rest of what I am typing | Shows a grey suggestion. Press **Tab** to accept. | Off |
| Where suggestions come from | **Words you have typed before** (matched on this PC, no OpenAI request) or **OpenAI** (uses your connected account and may be billed). | Words you have typed before |
| Which OpenAI model | The model used for suggestions. Only when the source is OpenAI. | A model from your list |
| Start suggesting after | Characters you type first, 2 to 32. | 4 |
| Longest suggestion | Most words one suggestion can add, 1 to 8. | 2 |
| Wait after I stop typing | OpenAI only. Milliseconds, 250 to 5000. | 900 |

**Sound**

| Setting | What it does | Default |
|---|---|---|
| Play the VRChat notification sound when I send a message | Everyone nearby hears it, not just you. | On |
| Play it again when I resend the same message | Off: **Resend** puts the message back without another sound. | On |

**Sending**

| Setting | What it does | Default |
|---|---|---|
| Pause briefly before sending | Helps when VRChat drops a message sent right away on Enter. | On |
| How long to pause | 0.1 to 10 seconds. | 1.4 |
| Keep my message on screen instead of letting it time out | Off also turns off editing a sent message. | On |
| Send it again every | Refreshes the visible message every 1 to 10 seconds. | 3 |
| Let me change a message after it has been sent | Needs the keep-on-screen switch. | On |
| Show each edit as I type it | Off: others see the replacement when you finish editing. | On |
| While my message shows | **Only my message**, **Keep my other lines above** or **Keep my other lines below**. Other lines are fitted to the limit; your message is never cut. | Only my message |
| Send a long message as pages | A message that is too long goes out in parts, one after another. Off keeps the single-message limit. | Off |
| Reset Chatting options… | Restores the visible options. Your AI model choice, messages and credentials are kept. | n/a |

</details>

<details>
<summary><b>Chatbox editor, Sending</b>: rhythm, pace and display time</summary>

![Options, Chatbox editor, Sending](images/app/t-composer-options--sending.webp)

VRChat takes about one chatbox update per second. Animations share the 60 updates a minute, with two kept for reactions.

| Setting | What it does | Default |
|---|---|---|
| Send mode | **Automatic**: the app picks the rhythm, steady beats plus a short burst where a change needs one. **Steady**: one send on every beat at your pace, never a burst. | Automatic |
| Send pace | Time between two sends, 1.00 to 1.10 seconds. Drag towards **Laggy VR** for a gentler pace on a slow VR session. | 1.00 s |
| Between items | **New line**: every item starts on its own line. **Separator ┆**: items share a line with ┆ between them; text longer than its place is paged. | New line |
| How long VRChat shows a message | Match VRChat's Chatbox Display Duration, 2 to 60 seconds. An unchanged line is sent again a few seconds before VRChat hides it. | 30 s |
| Advanced: Always keep one send free for chat | Keeps one send free so typed messages never wait for an animation. Off: a send is reserved only while you type or chat. | Off |

</details>

<details>
<summary><b>Chatbox editor, Editor</b>: how the Composer behaves</summary>

![Options, Chatbox editor, Editor](images/app/t-composer-options--editor.webp)

| Setting | What it does | Default |
|---|---|---|
| Add new integrations automatically | A newly enabled integration gets a lane in your saved layout. Turning it off later only dims the lane. Off: it waits as a chip you can drag in. | On |
| Fewer moving things | The Composer shows still text and the playhead moves once a second. What is sent to VRChat does not change. | Off |
| Manage setups and automations | Opens your layouts, themes and rules that change them when you switch to VR, change avatar, at a time of day, for a status set or a program. | n/a |
| Advanced: Motion | **Calm**: larger, less frequent steps. **Smooth**: smaller steps about once a second. **Custom**: you set the time between steps. | Smooth |
| Advanced: Time between steps | For Custom motion only, 1050 to 4000 ms. An item can override it on its own chip. | 1050 ms |
| Advanced: How long a status stays | The default for every status set: **Status time**, **Follow status time**, **Finish animation** or **Next when done**. See [Status and Away](Status-and-Away-Guide). | Finish animation |
| Advanced: How long a finished animation stays | After a status animation ends, its full text stays this many seconds (0 to 30). | 3 s |
| Restore earlier layout and templates… | Brings back the layout and templates set aside when this version started. What they replace is kept as a copy. | n/a |
| Reset Composer options… | Restores only this page. Saved layouts, themes and status sets are kept. | n/a |

</details>

<details>
<summary><b>The chat bar</b>: sending, editing, modes</summary>

![Dictating into a chat draft](images/app/voice-dictate.png)

| Control | What it does |
|---|---|
| **Send a chat message** box | Type here. A counter beside it shows the length against the limit, and tells you by how much you are over. |
| **Enter** / **Send** | Sends. Your text is kept if a send fails. |
| **Resend** / **Edit** / **Stop message** | Send a past message again, change it (**Enter** saves, **Esc** cancels), or take it out of the chatbox. |
| **Tab** / **Esc** | Accept or clear a grey suggestion. |
| **Mode** | **Send to my VRChat chatbox** (this page), **Speak in VRChat**, **Type for me**, **Captions in VRChat**. The last three are voice features: see [Voice and AI](Voice-and-AI-Guide). |
| **On send** (**When I send...**) | **Translate** into a language you pick, or **Restyle** with a style you pick. **Send the original too** sends your line first, then the result. Needs a connected OpenAI account ([how](Accounts-and-Keys-Guide#openai)). Not connected: nothing is sent and your text is kept. If it fails, your original is sent. |

While you have text in the box, VRChat's typing dots show. They stop when the box is empty. With live typing on, your words show instead.

</details>

<details>
<summary><b>How a message is built</b>: lanes, priority, desktop and VR, speed</summary>

**Lanes and the timeline.** Each lane is one thing in your message, such as Spotify or Heart rate. A lane has a window on a repeating 60 second loop: the whole time, or a start and a length. Select a lane to change its **Effect**, **Align**, **Timing**, **Order** and **Priority**; double-click to type exact numbers and text. **Move up** and **Move down** change the order. **Group** or **Merge with next** shows lanes together. **Header** and **Divider** lines can go before or after a lane.

**Priority and what gets cut.** When the message is too long, the least important parts give way first. Each lane has a priority: Essential, High, Normal, Low or Decor. A lane that must give way is tried in this order, one step at a time:

1. **Shrink**: use the short form.
2. **Truncate**: cut it short with an ellipsis.
3. **Hold slot**: keep an empty space.
4. **Disable**: leave the part out.

You choose which steps a lane allows. The **Fits** button shows what was shortened or dropped and why (over 144 characters, over 9 rows, something more important needed the room, or it did not fit its space).

**Desktop and VR.** **Editing** picks which layout you are working on. While **Advanced timeline profiles** is off, one timeline drives both. Turn it on to give Desktop and VR a profile each.

**Speed.** **Speed (all setups)** sets how fast effects move for every lane without its own speed. **Calm** is one step every 2.1 seconds. **Smooth** is one step every 1.05 seconds with a start burst. **Custom** uses the values under Options, Chatbox editor.

</details>

<details>
<summary><b>Hide words and worlds</b></summary>

Under **Options**, **Privacy and safety**, the **Hidden words and worlds** tab holds two lists. **Words to hide** turns a listed word into `***` before it reaches VRChat; match **Whole word**, **Part of a word** or **Pattern**. **Worlds where the chatbox is off** stops any chatbox text in the worlds you add. If you use this list and your world is not known, nothing is sent and you see why. MagicChatbox needs VRChat on this PC and **VRChat Log Reader** allowed in Privacy. Both lists stay on your PC.

</details>

## What gets sent
<details>
<summary>Chatbox lines and OSC addresses</summary>

| Address | What |
|---|---|
| `/chatbox/input` | The message text, sent with the "send now" flag and the notification sound flag. |
| `/chatbox/input` (empty text) | Clears the chatbox. |
| `/chatbox/typing` | The typing dots, on or off. |

Limits: 144 characters (an emoji counts as 2) and 9 lines. VRChat lets only a few chatbox messages through at once and drops the rest; MagicChatbox paces its sends to stay under that. The chatbox sends no avatar parameters.

</details>

## Recipes

<details>
<summary><b>Song and heart rate that always fit</b></summary>

1. Turn on [Spotify](Spotify-Guide) and [Heart rate](Heart-Rate-Guide) so each has a lane in the Composer.
2. Select the heart-rate lane and set its **Priority** to High. Set Spotify to Normal.
3. Press **Fits**. If the song is shortened, that is the priority at work.
4. Keep your status short ([Status and Away](Status-and-Away-Guide)) so both lanes have room.

</details>

<details>
<summary><b>Rehearse a new layout without showing it</b></summary>

1. In the Composer menu choose **Hold my changes**.
2. Rearrange lanes, change priorities and try a [theme](Themes-and-Looks-Guide).
3. VRChat keeps showing the version it already has until you send.

</details>

<details>
<summary><b>Chat in two languages</b></summary>

1. Connect OpenAI ([Accounts and keys](Accounts-and-Keys-Guide#openai)).
2. In the chat bar open **On send**, choose **Translate** and pick the language.
3. Turn on **Send the original too** so friends see both lines.
4. For a long reply turn on **Send a long message as pages** under Options, Chatting.

</details>

<details>
<summary><b>Say something without losing your song line</b></summary>

1. Open **Options**, **Chatting**, **Sending**.
2. Set **While my message shows** to **Keep my other lines above** (or below).
3. Send your message. Other lines are fitted around it; your message is never cut.

</details>

## Troubleshooting

<details>
<summary><b>"The chatbox is off, so it was not sent."</b></summary>

Turn on the **Chatbox** switch.

</details>

<details>
<summary><b>"It is too long for the chatbox."</b></summary>

Shorten it, or turn on **Send a long message as pages**.

</details>

<details>
<summary><b>"VRChat did not take it" or "Not sent: open VRChat..."</b></summary>

Check VRChat is open and OSC is on. Use **Setup guide** if it still cannot connect. See [VRChat connection](Troubleshooting-Guide).

</details>

<details>
<summary><b>"Sending too fast: VRChat limits how often the chatbox can change."</b></summary>

Wait a second and send again. Raising **Send pace** towards Laggy VR also helps on a slow session.

</details>

<details>
<summary><b>"Chatbox is turned off in this world" or "Not sent: a word on your hide list"</b></summary>

Remove the world from **Worlds where the chatbox is off**, or the word from **Words to hide** (Options, Privacy and safety).

</details>

<details>
<summary><b>A lane shows "Doesn't fit" or "Nothing to show"</b></summary>

Raise its priority, shorten something else, or check its integration is on.

</details>

<details>
<summary><b>Words keep disappearing mid-sentence in live typing</b></summary>

Raise **Count it as finished after**.

</details>

## Related
[Status and Away](Status-and-Away-Guide) · [Themes and Looks](Themes-and-Looks-Guide) · [Scoreboard](Scoreboard-Guide) · [Counters](Counters-Guide) · [Voice and AI](Voice-and-AI-Guide) · [Accounts and keys](Accounts-and-Keys-Guide#openai)

---

← [Getting Started](Getting-Started-Guide)  ·  **[Status and away](Status-and-Away-Guide) →**
