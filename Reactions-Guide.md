# Reactions Guide

Reactions let MagicChatbox do something for you whenever something else happens: a boop, a song change, a shortcut, a heart-rate zone, a time of day.

> [!NOTE]
> This page is for **MagicChatbox 1.1**. Looking for a continuous value that follows another one (a light that follows your voice)? That is a [live link](Live-Links-Guide), not a reaction. Reactions that read or write your avatar need [avatar access](Avatar-Link-Guide).

---

## What it does

A reaction is a rule with up to four parts:

| Part | Question it answers |
|---|---|
| **When** | What starts it? |
| **Only if** | Which checks must be true at that moment? (optional) |
| **Then** | What should happen? One or more actions. |
| **How often** | How fast may it run? (optional) |

The **Reactions** page lists every reaction you have. Each row shows what starts it and what it does. You can turn rows on and off, search, filter, arrange, duplicate, delete, and press **Run now**.

![The Review step of the reaction editor](images/app/react-editor-review.webp)

---

## Set it up

1. Open **Reactions**.
2. Pick a quick start under **Starters** ("New here? Try these"), or press **New** to build one yourself. A starter opens as an unsaved draft. Choose its input, check it, then save and turn it on.
3. **What starts it?** Choose a trigger (see [Triggers](#triggers) below). Press **Continue**.
4. **Only if** (optional). Add checks, or **Skip this page**. With no checks, "it runs every time it starts".
5. **What should happen?** Press **Add something to do** and pick an action. Press **Add action**. Adding an action puts it in your draft; it does not run it.
6. **How often** (optional). Set limits, repeats and what happens when it starts again while running.
7. **Review**. Name the reaction ("Name this reaction"), choose **Where it runs**, and press **Save reaction**.

"Turn on after saving" is ticked by default. Clear it to save the reaction switched off. Saving never runs the reaction.

> [!TIP]
> You can also make a quick reaction from a picker: pick what starts it and what happens first, then **Add and turn on**. It starts listening for the next matching event; it does not run right away.

---

## Triggers

On the **What starts it?** step you can choose from these groups.

### A value changes

Watch an avatar parameter or another live value, then choose the kind of change:

| Change | Meaning |
|---|---|
| turns on / turns off | An on-or-off value flips. |
| becomes exactly / stops being | A value equals (or no longer equals) what you pick. |
| goes above / drops below | A number crosses your line. "Ready again once it drops back to ..." stops a value that wobbles over the line from firing again and again. |
| enters the range | A number enters a range you set (from and to). |
| changes at all | Any change. |
| jumps by more than | A change bigger than the amount you set. |
| happens N times within | The value repeats N times inside a time window. |
| passes every | A milestone is passed (every 10, say). |
| stays for | The condition holds for a set number of seconds (at least 0.05). |
| Availability change | The value starts or stops arriving. |

**Fine tune** includes **It must last** (0 = immediately; try 0.1 or 0.5 to ignore brief changes; the wait cancels if the condition stops matching).

You can also choose a **sequence**: add at least two steps, in the order they should happen. A sequence holds at most 8 steps, and **Allow up to ... seconds for the whole sequence** sets how long it has.

A reaction can watch several values, as "other names of the value". It can watch at most 16 paths.

> [!TIP]
> Not sure what a control is called? Use **Find by triggering** (also "Find by moving"): do the thing on your avatar, and MagicChatbox shows what changed. Values that stream constantly (face tracking, voice, heart rate) are marked busy; a short wait is added under **How often** for them.

### Something happens (events)

Events need nothing else; pick one to finish the step. You can **Browse by where it happens** or search all groups. The events in this version include:

| Group | Events |
|---|---|
| Away | I go away, I come back |
| Voice | I say a phrase (needs a Privacy setting, see below) |
| Counters | A counter hits a milestone |
| Avatar | Somebody boops me |
| Heart rate | My heart rate enters a zone, hits a new high this session, beats my all-time record, suddenly jumps; I burn another 50 calories; I leave an instance; my monitor goes offline, comes back or breaks; my heart-rate tracker runs low |
| Music | Music starts playing, Music is paused, A song starts, A song finishes; the same for Spotify; Repeat mode changes |
| Lyrics | Lyrics are found, A new lyric line |
| OBS | OBS starts or stops recording, starts or stops streaming, The OBS scene changes, OBS disconnects |
| Twitch | I go live on Twitch, I go offline on Twitch, Twitch disconnects |
| TikTok | A TikTok stream starts, A TikTok milestone is reached, Something happens in TikTok chat |
| Voicemod and Soundpad | I change voice, I mute or unmute in Voicemod, I turn hear-myself on or off, I play a Voicemod sound, A Soundpad clip plays |
| Discord | I move voice channel, My Discord mic is muted or unmuted |
| VRChat instance | Somebody joins my instance, Somebody leaves my instance, I change world, I become instance master, I take a screenshot |
| VR gear | My VR gear runs low, My VR gear starts or stops charging, VR performance drops, VR performance recovers |
| Other | The weather changes, I switch app |

An event hands your actions some details, such as the song, the zone or who joined. Use them in chatbox lines as `{event.something}`; the editor shows the names under **This hands your actions**. Example: for "My heart rate suddenly jumps" the sample line is "heart rate jumped from {event.from} to {event.to}".

**I say a phrase** only fires while Privacy "Let reactions start from what I say" is on. Match the words with an **Only if** check on the text (contains or is exactly).

### A sound ends

Three starts: **A MagicChatbox sound ends**, **A Voicemod sound ends**, and **A sound from another app ends**. For another app, type its process name in **Which app** (left empty it listens to Voicemod). That one needs **Listen to app sound levels** in Privacy. **Only if it played at least (seconds)**: 0 = every sound; try 2 to ignore short clicks.

### I press a shortcut

Press **Record shortcut**, then your keys. `Esc` clears it, `Tab` leaves recording without changes. It works while VRChat is in front. If another program already owns the shortcut, the reaction quietly will not fire; pick another.

### Repeat or run at a set time

- **Every** N seconds, minutes or hours.
- **Every day at** a time, on the days you tick (Mon to Sun). Times use your local clock. No days, or all seven, means every day.

A schedule that is very fast needs a cooldown, or the reaction would run continuously.

### MagicChatbox starts / closes, and Manual run

- **MagicChatbox starts**: runs once, after reactions finish loading.
- **MagicChatbox closes**: runs once as the app closes. Anything unfinished when it exits will not complete.
- **I press Run** (Manual run): runs only when you press **Run now** on its row.

---

## Only if (checks)

If a check is not true when the reaction starts, that attempt is skipped. Pick **Add a check**, choose a value, a comparison and what to compare against.

- **Comparisons**: is, is not, is exactly, is above, is below, is at least, is at most, is about, is not about, contains, starts with, ends with, is one of these, is none of these, is reporting, is not reporting. Text comparisons also come in an "(any capitals)" form.
- **Compare against** a typed value or a live reading (another value, the value that just changed, or the previous value).
- **Require it for** a number of seconds, up to 24 hours. Use 0 if it only has to be true when the reaction starts.
- **Groups**: combine several checks as **All must match**, **Any can match** or **None may match**, and nest groups inside groups.
- **Avatars**: **Only while wearing this avatar** (or choose several). This sets where the reaction listens; it does not change your avatar.
- A check that cannot be decided (never reported, or unavailable right now) is neither true nor false. With **All must match** the reaction stops.

---

## Then (actions)

Press **Add something to do**. Use **Search actions**, **Browse places**, favourites ("Pin"), recent and most-used lists, or add a ready-made set. A reaction can hold up to 256 steps. You can save your own groups as **My action sets**.

| Place | What you find |
|---|---|
| Your voice and sounds | Play a sound, Play a Soundpad clip, Say something out loud, Play the last sound again, Stop every Voicemod sound, voice and bleep controls, mute or unmute the Voicemod microphone, Start listening for speech, Stop listening and send it |
| Your stream | Start or stop recording, streaming, pause or carry on recording, switch scene, take the preview to air, mute or unmute a source, save the replay buffer, virtual camera in OBS; Announce in Twitch chat; Shout out a channel |
| Your chatbox | Say a line, Say one of several lines, Show the typing dots, Take the typing dots away, Clear the chatbox |
| Your avatar | Set a parameter, Flip a parameter, Hold a parameter, Move a parameter gradually, Copy a live value to an avatar parameter, Press a control, Take a photo, Move the camera |
| Your music | Pause or resume, Skip to the next track, Go back a track, Stop the music, Set the music volume, shuffle, repeat, Like the track that is playing |
| Your counters | Count something (add or take off), Set a counter, Start a counter over, Set a counter from a live value |
| Settings | Change a setting, Turn an integration on or off, Reconnect or Refresh an integration |
| Your other reactions | Run, Stop, Switch or Snooze another reaction |
| Your computer | Show me a note on this computer, Warn me on this computer, Tell me something is wrong, Webhook |
| This reaction | Wait, Wait a moment (a random wait), Wait until, Wait until the sound ends, Let the rest through occasionally, Stop here unless, Do this or something else, Pick the first that fits, Stop |

Some actions need something connected (OBS, Spotify, Voicemod, an avatar). **Hide apps I have not connected** keeps the list tidy.

### Timing inside an action

Each action has **Wait before it starts**, **Wait after it** and a **Carry on** choice: "Start it and carry on to the next action" or "The next action waits for this one to finish". The reaction finishes after every action it starts.

### Limits worth knowing

| Item | Limit |
|---|---|
| Steps in one reaction | 256 |
| **Say a line**, **Shown for** | Default 5 seconds; from 0.5 up to 60 seconds |
| **Wait** | Up to 60 seconds |
| **Wait until** and **Let the rest through occasionally** | Up to 60 seconds |
| **Wait until the sound ends** | Gives up after 30 seconds by default; up to 60 |
| **Snooze** a reaction | Up to 1 hour |
| **Move a parameter gradually**, **Updates a second** | Default 30, up to 60 |
| **Let an AI choose** options | 2 to 12 options |
| Chatbox line length | Counted like VRChat counts it (an emoji costs 2). The form shows "characters over" when a line is too long. |

---

## How often

This step is called **Counting and timing / Limits** in the editor.

| Setting | What it does |
|---|---|
| **Every time** | No limit. |
| **Once per second**, **Every 5 seconds**, **Once per minute** | Quick presets for **Wait between runs**. |
| **Exact wait** / **My own limit** | Type your own wait in seconds. A preset fills the box; editing it makes it your own. "no wait between runs" is the empty state. |
| **Maximum runs per minute** | 0 means no maximum. |
| **Only run it sometimes** | "1 time in every" N triggers. N is at most 1000. |
| **Repeat the actions** | Runs the actions several times (up to 20) with a wait between. |
| **If it starts again while running** | Three outcomes: the second trigger is dropped, the run in progress is abandoned and a new one begins, or the second run waits for the first to finish. |
| **Where it runs** | At the desk, In the headset, or both. Pick at least one or the reaction never runs. |

A speed limit cannot be negative; zero means no limit.

> [!NOTE]
> Triggers that arrive during a limit wait are not counted. To count every boop but speak only now and then, use **Split the counting into another reaction** (or put **Let the rest through occasionally** after the counting step, so earlier steps still run every time). The editor warns when a cooldown and that step are both present, because the cooldown holds back everything before the step too, counters included.

For avatar parameters that stream, the **Slowest a fast parameter may fire** option in [Avatar access](Avatar-Link-Guide) asks for a minimum gap (100 ms by default).

---

## Try, simulate and explain

In the editor, **Preview** ("See what would happen. Nothing real happens.") and **Try a reaction** let you check a reaction before it matters.

![The Try panel](images/app/react-try-simulate.webp)

- **Explain** checks whether it can run.
- **Simulate** shows the result without changing anything. It uses pretend speed limits and counters, not your real ones. The result reads "Simulated, nothing is sent".
- **Run now** performs the real actions, and is a real run: it can send chat messages, move sliders or trigger hardware. You are asked to confirm ("Run ... for real"). Save the reaction first; Run now runs the saved copy.

Scenarios: **Fire once**, **Fire three times** (shows whether your speed limit holds later attempts back), **Avatar changes**, **Source goes away**, **A step fails**, **Unknown check**. **Pretend inputs** lets you supply readings.

---

## Library, activity and sharing

- **Search reactions** (`Ctrl F`), **Filter**, **Arrange** (**My order**, **Name**, **Needs attention first**, group by avatar and more) and **Select** for bulk actions: **Turn on**, **Turn off**, **Duplicate**, **Delete selected**. Move up and Move down work only in **My order** with no filter or search.
- **Pause all** and **Resume** stop and restart every reaction.
- **Why didn't it run?** explains the last attempt with outcomes such as Seen, Conditions accepted, Held back, Skipped, Wrong avatar and Refused.
- **Activity** shows what changed, ran or was blocked, with **Freeze** and **Keep blocked events**.
- **Export reactions** / **Import reactions** share a pack. Imported reactions are added **switched off**. Missing counters are created; counters you already have keep their settings and totals. Saved secrets are not exported.
- **Per avatar**: open a reaction to switch it off for a single avatar, or hold it to some avatars with **Only while wearing this avatar**.

If avatar access is off, "reactions that use your avatar wait. Everything else works."

---

## Settings

![The Reactions page with one reaction](images/app/reactions-page.webp)

| Setting | What it does |
|---|---|
| Privacy: **Let reactions start from what I say** | Lets the "I say a phrase" event start reactions. |
| Privacy: **Listen to app sound levels** | Needed by "A sound from another app ends". |
| [Avatar access](Avatar-Link-Guide) | Lets reactions read and write your avatar. |
| **Let reactions press VRChat's own controls** | Movement, jumping and the microphone. On by default. |
| **Slowest a fast parameter may fire** | Minimum gap for reactions watching streaming parameters. Default 100 ms, range 0 to 60000, 0 means no wait. |

---

## What gets sent

- **Say a line** and related actions put a line in your chatbox. Lines can contain live values such as `{event.after}` or a counter total such as `{app.counter.boops.alltime}`. Others in the instance see it.
- Avatar actions send avatar parameters over OSC to `/avatar/parameters/<name>`. See [Avatar link](Avatar-Link-Guide) for the value rules.
- **Press a control** presses VRChat inputs (movement, jump, microphone).
- **Webhook** sends an HTTP request to an address you control. Use `{secret.name}` for a saved credential rather than typing it in.
- Actions marked **Others see this** or **Outward** show a badge in the form so you know before you add them.

---

## Tips

- Start with a starter such as "Count my boops" or "Say what's playing", then change it.
- Put **Only if** checks on busy triggers instead of adding long waits.
- Use **Fire three times** in Try to see your speed limit working.
- Pair a stop action with anything that starts a sound, a typing indicator or a bleep.

---

## Troubleshooting

| Problem | Try |
|---|---|
| Nothing happens | Open **Why didn't it run?** on the row. Check it is on, that its checks pass, and that **Where it runs** matches (desk or headset). |
| "Avatar access is off" | Turn on [Avatar access](Avatar-Link-Guide). |
| Shortcut does nothing | Another program may own it. Record a different one. |
| "I say a phrase" never fires | Turn on Privacy "Let reactions start from what I say". |
| Fires too often | Add **Wait between runs**, **Maximum runs per minute** or a **stays for** wait. |
| Boops missing from the count | A limit wait is hiding them. Split the counting into another reaction. |
| A saved reaction says it came from a newer version | It is kept as saved and held. Replace the unreadable parts before saving. |
