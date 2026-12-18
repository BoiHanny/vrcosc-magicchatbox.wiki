> [!NOTE]
> This page is for **MagicChatbox 1.1**, the new Windows app. Looking for the Classic app (0.9.x)? See [Chatbox & Chatting](Chatbox-and-Chatting).

# Chatbox Guide

How MagicChatbox builds the text above your head, and how you send your own messages.

## What it does

Everything you see in your VRChat chatbox comes from MagicChatbox. It joins your integrations, your status and your own messages into one chatbox message and sends it to VRChat.

- VRChat allows **144 characters** and **9 lines** in one chatbox message. MagicChatbox counts the way VRChat does: an emoji counts as 2.
- You pick what goes in the message on the **Composer** timeline. Each integration gets a lane.
- The Composer is **live**. Changes you finish go out with the next send. There is no Save button for it.
- The **chat bar** lets you type your own message and send it.

![The composer timeline with two lanes](images/app/core-composer-lanes.webp)

## Set it up

1. Open VRChat and turn on OSC (Action Menu, Options, OSC, Enabled).
2. In MagicChatbox, turn the **Chatbox** switch on. Off stops only the text sent to the chatbox. Integrations and reactions keep running.
3. Open the Composer. Add the things you want to show from the **Add to the message** strip. Use **+ Your text** for a line of your own.
4. Watch the size line above the timeline. It says things like "Worst case: fits. 67 of 144 characters, 2 of 9 rows".
5. Use the chat bar to send a message of your own (see below).

> [!TIP]
> In the Composer, the **Live** badge means "This is what other people see right now." **Pause** stops sending and freezes what you see. **Resume** carries on from there.

## How a message is built

### Lanes and the timeline

Each lane is one thing in your message, such as Spotify or Heart rate. Each lane has a window on a repeating loop. Windows are set in seconds inside a 60 second cycle. A lane can show the whole time, or only for a part of it (a start and a length).

Select a lane to change its **Effect**, **Align**, **Timing**, **Order** and **Priority**. Double-click it to type exact numbers and text.

- **Order** moves a lane up or down (**Move up**, **Move down**).
- **Group** or **Merge with next** shows two or three lanes together as one group.
- **Header** and **Divider** lines can go before or after a lane.

### Priority and what gets cut

When the message is too long, MagicChatbox shortens the least important parts first. Each lane has a **Priority**: Essential, High, Normal, Low or Decor. A more important lane gives way later.

For each lane that has to give way, it tries these steps in order, one at a time:

1. **Shrink**: use the short form.
2. **Truncate**: cut it short with an ellipsis.
3. **Hold slot**: keep an empty space.
4. **Disable**: leave the part out.

You can choose which steps a lane allows. The **Fits** button shows what was shortened or left out and why (over 144 characters, over 9 rows, something more important needed the room, or it did not fit its space).

### Desktop and VR

Your layout can look different when you play on desktop and when you play in VR. **Editing** lets you choose which one you are working on. While **Advanced timeline profiles** is off, one timeline drives both. Turn it on to give Desktop and VR a profile each.

### Speed

**Speed (all setups)** sets how fast effects move for every lane that has no speed of its own. **Calm** is one step every 2.1 seconds. **Smooth** is one step every 1.05 seconds with a start burst. **Custom** uses the step and burst you set under Options, Composer.

## The chat bar and your own messages

![The chat bar](images/app/core-chat-bar.webp)

1. Click the box that says **Send a chat message** and type.
2. Look at the counter (for example 0/144). If you are over, the bar tells you by how much.
3. Press **Enter** or click **Send**.
4. Your message is added to the history. Use **Resend** to send it again. Use **Edit** to change it. **Enter** saves an edit and **Esc** cancels.
5. Use **Stop message** to take your message out of the chatbox.

Other keys: **Tab** accepts a grey suggestion. **Esc** clears it.

Your text is kept if a send fails, so you can try again.

### Modes

The **Mode** menu has four choices: **Send to my VRChat chatbox**, **Speak in VRChat**, **Type for me** and **Captions in VRChat**. This page covers the first one. The others are for voice.

### Translate or restyle when you send

The **On send** menu (**When I send...**) can **Translate** into a language you pick, or **Restyle** your text with a style you pick. **Send the original too** sends your line first, then the result. Both need a connected OpenAI account. If it is not connected, nothing is sent and your text is kept. If it fails, your original is sent.

### Long messages

Turn on **Send a long message as pages** to send a long message in parts, one after another. With it off, a message that is too long is not sent.

### Typing indicator

While you have text in the chat bar, MagicChatbox shows VRChat's typing dots. They go away when the box is empty. With **Show my words while I am still typing them** on, your words show in the chatbox as you type instead.

### Hide words and worlds

In the **Hidden words and worlds** options, **Words to hide** turns a word on your list into `***` before it reaches VRChat. Match **Whole word**, **Part of a word** or **Pattern**. **Worlds where the chatbox is off** stops any chatbox text in the worlds you add. Both lists stay on your PC.

## Settings

![Options, Chatbox editor](images/app/set-chatbox-editor.webp)

![Options, Chatting](images/app/set-chatting.webp)

These are on the **Chatting** options page.

| Setting | What it does |
|---|---|
| Put an icon in front of my messages | Adds 💬 before your messages, or your own icons. |
| Use my own icons in chat messages | Uses your custom icon list instead. |
| How long a message stays up | Seconds VRChat keeps the line before it clears. Default 15. |
| Keep a sent message on screen | 0 uses the automatic time. Otherwise 2 to 60 seconds. |
| Show my words while I am still typing them | People nearby see your line as you type. Off by default. |
| Count it as sent when I stop typing or click away | Finishes the live line. On by default. |
| Count it as finished after | Milliseconds, 2000 to 20000. Default 6000. |
| Update the chatbox at most every | Milliseconds, 1000 to 3000. Default 1200. VRChat drops messages that arrive too quickly. |
| Suggest the rest of what I am typing | A grey suggestion. Press Tab to accept. Off by default. |
| Where suggestions come from | **Words you have typed before** (stays on your PC) or **OpenAI** (may be billed). |
| Start suggesting after | Characters, 2 to 32. Default 4. |
| Longest suggestion | Words, 1 to 8. Default 2. |
| Wait after I stop typing | OpenAI only. Milliseconds, 250 to 5000. Default 900. |
| Play the VRChat notification sound when I send a message | Everyone nearby hears it. On by default. |
| Play it again when I resend the same message | On by default. |
| Pause briefly before sending | Helps when VRChat drops a message sent right away. On by default. |
| How long to pause | 0.1 to 10 seconds. Default 1.4. |
| Keep my message on screen instead of letting it time out | Off also turns off editing a sent message. On by default. |
| Send it again every | 1 to 10 seconds. Default 3. |
| Let me change a message after it has been sent | On by default. |
| Show each edit as I type it | On by default. |
| While my message shows | **Only my message**, **Keep my other lines above** or **Keep my other lines below**. Other lines are fitted to the limit. Your message is never cut. |
| Send a long message as pages | Sends in parts. Off by default. |
| Reset Chatting options… | Puts the visible options back to their defaults. |

## What gets sent

| Address | What |
|---|---|
| `/chatbox/input` | The message text. It is sent with the "send now" flag and the notification sound flag. |
| `/chatbox/input` (empty text) | Clears the chatbox. |
| `/chatbox/typing` | The typing dots, on or off. |

Limits: 144 characters (UTF-16, so an emoji counts as 2) and 9 lines.

VRChat only lets a few chatbox messages through at once, and drops the rest. MagicChatbox paces its sends to stay under that, so you do not have to.

No avatar parameters are sent by the chatbox itself.

## Tips

- Keep the timeline short. One or two lanes with a good priority read better than five that keep shrinking.
- Check **Fits** if something looks cut.
- Use **Hold my changes** in the Composer menu to rehearse. VRChat keeps the version it has until you send.
- A message you are holding or typing owns the chatbox, so nothing else is sent meanwhile.

## Troubleshooting

| You see | What to do |
|---|---|
| "The chatbox is off, so it was not sent." | Turn on the Chatbox switch. |
| "It is too long for the chatbox." | Shorten it, or turn on Send a long message as pages. |
| "VRChat did not take it. Try again." | Check VRChat is open and OSC is on. |
| "Sending too fast: VRChat limits how often the chatbox can change. Try again in a moment." | Wait a second and send again. |
| "Not sent: open VRChat, then use Setup guide if it still cannot connect." | Open VRChat. Use the Setup guide. |
| "Chatbox is turned off in this world" | The world is on your Worlds where the chatbox is off list. Remove it there. |
| "Not sent: a word on your hide list" | Remove the word from Words to hide. |
| A lane shows "Doesn't fit" or "Nothing to show" | Raise its priority, shorten something else, or check its integration is on. |
| Words keep disappearing mid-sentence in live typing | Raise Count it as finished after. |

See also: [Status and Away Guide](Status-and-Away-Guide), [Themes and Looks Guide](Themes-and-Looks-Guide), [Scoreboard Guide](Scoreboard-Guide), [Counters Guide](Counters-Guide).
