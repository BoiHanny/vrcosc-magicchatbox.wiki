# Reactions

[Home](Home) › [All guides](Guide-Directory) › Avatar and events

> **In short:** A reaction is a rule: **when** something happens, **then** MagicChatbox does something for you. A boop counts a counter, a song change says its title, a shortcut mutes OBS. You build it in five steps and can test it before it ever runs.

| You need | Time | Account |
|---|---|---|
| Nothing for most reactions. Reactions that read or write your avatar need [Avatar access](Avatar-Link-Guide). Reactions about OBS, Spotify, Voicemod and so on need that integration connected. | 2 minutes for a starter, 10 for your own | None |

![The Reactions page with one reaction](images/app/reactions-page.webp)

## Quick start
1. Open **Reactions**. The tabs on top are **Reactions**, **Ideas** (the starters), **Counters** and **Live links**.
2. Open **Ideas** ("New here? Try these") and press **Add** on one, for example **Count my jumps** or **Say what is playing when the song changes**. Or press **New** to build one from scratch.
3. Walk the steps: **When** (what starts it), **Only if** (optional checks), **Then** (what happens), **How often** (optional limits), **Review**.
4. On **Review**, name it ("Name this reaction"), press **Simulate** to see what would happen, then **Save reaction**. **Turn on after saving** is ticked by default.
5. Done: the reaction shows in the list with a switch. Press **Run now** on its row to try it for real.

> **Tip:** Want something that keeps following a value, like a light that glows with your voice? That is a [live link](Live-Links-Guide), not a reaction.

## What you can do with it
- **Count things**: boops, jumps, songs played, milestones. See [Counters](Counters-Guide).
- **Say things in the chatbox** when something happens, with live values inside the line (`{event.after}`).
- **Change your avatar**: set, flip, hold or fade a parameter. Needs [Avatar access](Avatar-Link-Guide).
- **Control music**: pause, skip, volume, like, shuffle (Spotify, Windows media, Soundpad).
- **Control OBS and Twitch**: scenes, recording, streaming, mute a source, announce, shout out.
- **Play sounds and voices**: Voicemod, Soundpad, spoken lines, the bleep.
- **Chain reactions**: run, stop, switch or snooze another reaction.
- **Run on a clock**: every N seconds, or every day at a set time.
- **Start from a key**: a global shortcut that works while VRChat is in front.
- **Notify yourself**: a desktop note, warning or alarm, or call a webhook.
- **Test safely**: Explain, Simulate and "Why didn't it run?" before and after.

## Settings, tab by tab

Reactions have no Options tabs of their own. The page is a five-step editor, so the folds below follow the steps: first every kind of trigger, then the checks, then every group of actions, then the limits, then testing and the library.

### Step 1: When (what starts it)

<details>
<summary><b>A value changes</b>: watch an avatar parameter or a live app value</summary>

Choose the value (a toggle, slider, touch contact, PhysBone, heart rate and so on), then choose which change starts it.

| Setting | What it does | Default |
|---|---|---|
| **turns on** / **turns off** | An on-or-off value flips. | Pick one |
| **becomes exactly** / **stops being** | The value equals (or stops equalling) what you pick. | Pick one |
| **goes above** / **drops below** | A number crosses your line. | Pick one |
| **Ready again once it drops back to ...** | After firing, the value must come back across this level before it can fire again. Stops a wobbling value from firing over and over. "Show the ready moments" shows when that happens. | Off (every crossing counts) |
| **enters the range** | A number enters a range. Set **Range from** and **To**. | Pick one |
| **changes at all** | Any change. | Pick one |
| **jumps by more than** | A single change bigger than your amount. | Pick one |
| **happens N times within** | The change repeats **How many times** inside a time window. | Pick one |
| **passes every** | A milestone is passed (every 10, say). | Pick one |
| **stays for** | The condition holds for a number of seconds ("Stays this way for", at least 0.05). | Pick one |
| **Availability change** | The value starts or stops arriving. | Pick one |
| **It must last** (Fine tune) | How long the change must hold. 0 = immediately. Try 0.1 or 0.5 to ignore brief changes. The wait is cancelled if the condition stops matching. | 0 |
| **Compare with** / **It is a** | What to compare against, and how to read the value (for example whole number or decimal) when the avatar does not declare it. | Read from the avatar |
| **Avatar to match** | Limit the trigger to one avatar (see **Only while wearing this avatar** below). | Any avatar |
| **Other names of the value** (**Add another name**) | Watch the same control under other spellings. A reaction watches at most 16 paths. | None |
| **Sequence** | Add at least two steps in the order they must happen. **Allow up to ... seconds for the whole sequence** sets how long the whole thing may take. Up to 8 steps. | Off |

> **Tip:** Not sure what a control is called? Press **Find by moving** (also "Find by triggering"), do the thing on your avatar, and MagicChatbox shows what changed. Values that stream constantly (face tracking, voice, heart rate) are marked busy and a short wait is added under **How often** for them.

</details>

<details>
<summary><b>Something happens</b>: pick an event, no settings needed</summary>

Events need nothing else. Pick one, then use **Browse by where it happens** or **Search events** (covers every group). An event hands your actions some details; the editor lists them under **This hands your actions**, and you use them in lines as `{event.something}`.

| Group | Events you can pick |
|---|---|
| Away | I go away, I come back |
| Voice | I say a phrase (needs a Privacy switch, see Settings below) |
| Counters | A counter hits a milestone |
| Avatar | Somebody boops me |
| Heart rate | My heart rate enters a zone; hits a new high this session; beats my all-time record; suddenly jumps. I burn another 50 calories. I leave an instance. My monitor goes offline, comes back or breaks. My heart-rate tracker runs low |
| Music | Music starts playing, Music is paused, A song starts, A song finishes. The same for Spotify. Repeat mode changes |
| Lyrics | Lyrics are found, A new lyric line |
| OBS | OBS starts or stops recording, starts or stops streaming, The OBS scene changes, OBS disconnects |
| Twitch | I go live on Twitch, I go offline on Twitch, Twitch disconnects |
| TikTok | A TikTok stream starts, A TikTok milestone is reached, Something happens in TikTok chat |
| Voicemod and Soundpad | I change voice, I mute or unmute in Voicemod, I turn hear-myself on or off, I play a Voicemod sound, A Soundpad clip plays |
| Discord | I move voice channel, My Discord mic is muted or unmuted |
| VRChat instance | Somebody joins my instance, Somebody leaves my instance, I change world, I become instance master, I take a screenshot |
| VR gear | My VR gear runs low, My VR gear starts or stops charging, VR performance drops, VR performance recovers |
| Other | The weather changes, I switch app |

Example: for "My heart rate suddenly jumps" the sample line is "heart rate jumped from {event.from} to {event.to}".

**I say a phrase** needs **Words to match** and only fires while the Privacy switch **Let reactions start from what I say** is on. You can also match the words with an **Only if** check on the text (contains, or is exactly). The words cannot be longer than a signal can hold (the editor tells you the byte limit).

</details>

<details>
<summary><b>A sound ends</b>: start when speech, a clip or another app stops making sound</summary>

| Setting | What it does | Default |
|---|---|---|
| **A MagicChatbox sound ends** | Starts when speech or a soundboard clip that MagicChatbox plays finishes. | Pick one of the three |
| **A Voicemod sound ends** | Starts when the sound Voicemod is playing finishes. | Pick one of the three |
| **A sound from another app ends** | Starts when the app you listen to stops playing sound. Needs **Listen to app sound levels** in Privacy (only loudness is read). | Pick one of the three |
| **Which app** | The program, by its process name. Left empty it listens to Voicemod. Only one reaction can listen to a different app at a time. | Empty (Voicemod) |
| **Only if it played at least (seconds)** | 0 = every sound. Try 2 to ignore short clicks and blips. | 0 |

</details>

<details>
<summary><b>I press a shortcut</b>: a key combination that works in VRChat</summary>

| Setting | What it does | Default |
|---|---|---|
| **Record shortcut** | Press it, then press your keys. `Esc` clears the shortcut, `Tab` leaves recording without changes. | No shortcut chosen |

It works while VRChat is in front. If another program already owns the shortcut, the reaction quietly will not fire, so pick another.

</details>

<details>
<summary><b>Repeat or run at a set time</b>: a clock instead of an event</summary>

| Setting | What it does | Default |
|---|---|---|
| **Every** N seconds, minutes or hours | Repeats on a timer. | Pick a unit |
| **Every day at** | Runs once a day at the time you set (local clock). | Pick a time |
| Days **Mon** to **Sun** | Which days a daily run happens. No days, or all seven, means every day. | Every day |

A very fast timer needs a cooldown under **How often**, or the reaction would run nonstop.

</details>

<details>
<summary><b>MagicChatbox starts, MagicChatbox closes, Manual run</b>: no settings</summary>

| Start | What it does |
|---|---|
| **MagicChatbox starts** ("Run after MagicChatbox loads") | Runs once, after reactions finish loading. |
| **MagicChatbox closes** ("Run as MagicChatbox exits") | Runs once as the app closes. Anything unfinished when the app exits will not complete. |
| **I press Run** (Manual run) | Runs only when you press **Run now** on its row. Each press counts against the speed limit. |

</details>

### Step 2: Only if (checks)

<details>
<summary><b>Only if</b>: extra conditions, groups and avatars</summary>

If a check is not true when the reaction starts, that attempt is skipped. Pick **Add a check**, choose a value, a comparison and what to compare against, then press **Add this check**. Or press **Skip this page**: with no checks the reaction runs every time it starts.

| Setting | What it does | Default |
|---|---|---|
| **Value to check** | What the check looks at. | Pick one |
| **Comparison** | is, is not, is exactly, is above, is below, is at least, is at most, is about, is not about, contains, starts with, ends with, is one of these, is none of these, is reporting, is not reporting. Text comparisons also come in an "(any capitals)" form. | Pick one |
| **Compare against** | A typed value (**Value to compare against**), or a live reading: another value, the value that just changed, or the previous value. Lists are separated with semicolons. | Pick one |
| **Require it for** | The check must stay true this many seconds, up to 24 hours. 0 = only true at the moment it starts. | 0 |
| **All must match** / **Any can match** / **None may match** | How several checks join. You can nest groups inside groups (**Add a group**, **Add nested group**). | All must match |
| **Only while wearing this avatar** (**Choose avatars**) | Limits where the reaction listens, to one or several of your avatars. It does not change your avatar. | Any avatar |
| **If the value cannot be read** | A check that cannot be decided (never reported, or unavailable right now) is neither true nor false. With **All must match** the reaction stops. With **Any can match** it stops only if nothing else matched. | Not treated as false |

</details>

### Step 3: Then (actions)

Press **Add something to do**. Use **Search actions** (try "sound, count or scene"), **Browse places**, favourites (**Pin**), recent and most-used lists, or **Ready-made sets**. **Hide apps I have not connected** keeps the list tidy. Adding an action puts it in your draft; it does not run it. A reaction holds up to 256 steps, and you can save groups of steps as **My action sets**.

<details>
<summary><b>Your chatbox</b>: say a line, typing dots, status sets</summary>

| Action | Options | Default / range |
|---|---|---|
| **Say a line** | **Line** (can hold live values such as `{event.after}`, up to 144 characters counted like VRChat counts them). **How it joins**: among the others, on its own with a notification sound, or on its own replacing the line. **Shown for** (seconds). | Among the others. 5 s, from 0.5 to 60 |
| **Say one of several lines** | **Lines** (one per row, blank rows skipped; a different one each time), **How it joins**, **Shown for**. | 5 s, from 0.5 to 60 |
| **Show the typing dots** / **Take the typing dots away** | VRChat's typing indicator. A wait and a line after it reads like somebody thinking. | No options |
| **Clear the chatbox** | Empties the box now. | No options |
| **Switch status set** | **Set**: which set of status lines cycles. | Pick one |
| **Make a new status set** / **Rename a status set** / **Throw away a status set** | **Called**, **Set**, **New name**. Throwing away has no undo. | Pick one |

</details>

<details>
<summary><b>Your avatar</b>: parameters, VRChat controls, camera</summary>

Parameter actions have a **Spelled on the avatar** box (optional): type the parameter exactly as the avatar's author wrote it, capitals and all, when it is not listed.

| Action | Options | Default / range |
|---|---|---|
| **Set a parameter** | **Value**. | Required |
| **Flip a parameter** | **Flip behavior** (off: whole numbers switch between 0 and their maximum or 1, decimals between 0 and 1; on: choose your own pair), **First value**, **Other value**. | Off |
| **Hold a parameter** | **Value**, **Held for**. Keeps it there against an avatar that puts it back. Nothing stays held afterwards. | 0.1 s up to 60 s |
| **Move a parameter gradually** | **Ends at**: a value, or whichever end it is not near (alternates each run). **Value** or **One end** / **The other end**, **Over** (seconds), **Updates a second**. | **Over** 0.1 to 60 s. 30 updates a second, up to 60 |
| **Copy a live value to an avatar parameter** | **Source**, **The reading that means the bottom** / **the top**, **What to write at the bottom** / **the top**, **Stay inside the range**. Maps the reading each time the reaction runs; use a "value changes" trigger for repeated updates. | Required |
| **Press a control** | **Control** (move, jump, the microphone and the movements built out of them), **How far** (a movement takes it as speed), **Held for**. 0 taps it. Needs **Let reactions press VRChat controls**. | **How far** -1 to 1. **Held for** 0 to 5 s |
| **Take a photo** | **What to do**: the shutter, the timer, putting the camera away. | Required |
| **Move the camera** | **Control** (zoom, exposure, the green screen, the dolly) and **Value**. | Required |

</details>

<details>
<summary><b>Your voice and sounds</b>: spoken lines, Voicemod, Soundpad, soundboard</summary>

| Action | Options | Default / range |
|---|---|---|
| **Say something out loud** | **Phrase**. Spoken by the online voice you picked in Options; the line is sent to a text-to-speech server, so Internet access must be allowed. | Required |
| **Play a sound** | **Which sound**: this sound, a random sound from a board, a random favourite sound, any random sound. **Sound**, **Soundboard**. Choosing a sound does not play it. | Pick one |
| **Play the last sound again** | The last clip MagicChatbox played (a click, hotkey or another reaction). | No options |
| **Stop every Voicemod sound** | Cuts off the soundboard, including a clip a longer reaction started. | No options |
| **Mute the soundboard in your own ears** | **Which way**: mute, unmute, or mute or unmute (flips). Everyone else still hears the clips. | Pick one |
| **Switch to a Voicemod voice** | **Voice** (or No voice effect). The voice changer must be on in Voicemod to hear it. | Required |
| **Switch to a random voice you starred** / **Let Voicemod pick a voice** | Voicemod does the picking, so it may land on the same one twice. | No options |
| **Turn the voice changer / hear-myself / background effects the other way** | Flips the switch from where it is now. | No options |
| **Set a voice slider** | **Slider** (the ones Voicemod offers for the current voice), **Value** (clamped to the slider's range). | Required |
| **Mute or unmute the Voicemod microphone** | Voicemod's own mic, not your VRChat mute. | No options |
| **Start the bleep** / **Stop the bleep** | Voicemod's censor tone. Put a wait and a stop after it to bleep for a moment. | No options |
| **Play a Soundpad clip** | **Clip**. | Required |
| **Play a soundboard clip** | **Soundboard clip**: an imported clip played through the live audio mix. Turn on reaction clips in Options > Audio mixer first. | Required |
| **Generate with AI** | **Voice workflow** (a saved local workflow), **Prompt**, **Reply goes to**: Send to VRChat chatbox, Speak into the live mix, or Let an AI choose (the AI picks one of 2 to 12 options you list, and the reaction branches). After an AI pick a reaction may only say or play something. Online AIs need the matching Privacy switches. | Required |
| **Start listening for speech** / **Stop listening and send it** | Opens the microphone for voice typing, hands-free, and closes it to send what was heard. Pair them. | No options |

</details>

<details>
<summary><b>Your stream</b>: OBS and Twitch</summary>

| Action | Options | Default / range |
|---|---|---|
| **Start recording in OBS**, **Stop the OBS recording**, **Start or stop the recording**, **Pause the OBS recording**, **Carry on recording** | No options. Start does nothing if OBS is already recording. Pause keeps the file open. | No options |
| **Start streaming in OBS**, **Stop the OBS stream**, **Start or stop the stream** | No options. Stopping asks nothing, so put it behind something deliberate. | No options |
| **Switch the OBS scene** | **Scene**, exactly as OBS shows it (the list fills in once OBS is connected). In studio mode this selects the preview. | Required |
| **Take the preview to air** | Studio mode only. Runs the transition you set. | No options |
| **Mute a source in OBS**, **Unmute a source in OBS**, **Mute or unmute a source** | **Source**, exactly as OBS shows it in the audio mixer. | Required |
| **Save the replay buffer** | The replay buffer must already be running. | No options |
| **Turn the virtual camera the other way** | Flips it. | No options |
| **Announce in Twitch chat** | **Message**. A highlighted announcement in your own channel. | Required |
| **Shout out a channel** | **Channel**, as it appears in their Twitch address. | Required |

Letting reactions control OBS is a separate permission in the OBS options ("Let a reaction control OBS"). See [OBS](OBS-Guide) and [Twitch](Twitch-Guide).

</details>

<details>
<summary><b>Your music</b>: Spotify, Windows media, Soundpad</summary>

Every music action has a **Player** choice: "whatever is playing" (follows your music around), **Spotify**, **Windows media** or **Soundpad**.

| Action | Options | Notes |
|---|---|---|
| **Pause or resume the music** | **Player** | All players |
| **Skip to the next track** | **Player** | All players |
| **Go back a track** | **Player** | Windows media restarts the current track first |
| **Stop the music** | **Player** | Soundpad only; Spotify and Windows media can pause but not stop |
| **Set the music volume** | **Player**, **Volume** 0 to 100 | Spotify only, and only when the device lets it be set remotely. Put it after "Move a parameter gradually" to fade |
| **Turn shuffle the other way** | **Player** | Spotify only |
| **Change what repeats** | **Player** | Spotify only. Steps through off, the whole context, then the single track |
| **Like the track that is playing** | **Player** | Spotify only. Saves the track, or removes it if it was already saved |

</details>

<details>
<summary><b>Your counters</b>: count, set, start over</summary>

| Action | Options | Notes |
|---|---|---|
| **Count something** | **How many** (a negative number takes off), **Counter** | Pick or create a counter ("A name for a new counter" then **New counter**) |
| **Set a counter** | **Counter**, **The new figure** | Sets the all-time total. The only way to zero one. Today, session and per-avatar figures are left as they are |
| **Start a counter over** | **Counter** | Puts every total back to nothing: today, session, all time and each avatar's tally |
| **Set a counter from a live value** | **Counter**, **Read from** | Reads a number the app already knows (viewers, heart rate, people in the instance). Decimals are rounded |

See [Counters](Counters-Guide).

</details>

<details>
<summary><b>Settings and your integrations</b>: change a setting, turn things on or off</summary>

| Action | Options | Notes |
|---|---|---|
| **Change a setting** | **Setting**, **Set to** | Any of the app's own settings, under the headings Options uses |
| **Turn an integration on** / **Turn an integration off** | **Integration** | The same switch as its tile on the Integrations page |
| **Reconnect an integration** | **Integration** | Drops the connection and dials again. Useful when something has gone stale |
| **Refresh an integration** | **Integration** | Asks for fresh data now |

</details>

<details>
<summary><b>Your other reactions</b>: run, stop, switch, snooze</summary>

| Action | Options | Notes |
|---|---|---|
| **Run another reaction** | **Reaction** | Runs as though its own trigger fired. It still obeys its own cooldown, checks and on/off switch |
| **Stop another reaction** | **Reaction** | Cuts it short. It stays switched on |
| **Switch another reaction** | **Reaction**, **On or off** | Turns it on or off |
| **Snooze a reaction** | **Reaction**, **For** (1 s up to 1 hour) | Keeps it quiet, then it starts listening again by itself (always after a restart) |

</details>

<details>
<summary><b>Your computer</b>: notes, warnings, webhook</summary>

| Action | Options | Notes |
|---|---|---|
| **Show me a note on this computer** | **Message** | A desktop notification. Becomes a tray balloon when MagicChatbox is not in front |
| **Warn me on this computer** | **Message** | The same, coloured as a warning |
| **Tell me something is wrong** | **Message** | The loudest of the three |
| **Mark a moment** | **Label (optional)** | Saves a timestamp on this computer. Empty label saves "Moment" |
| **Webhook** | **HTTP method** (POST, GET, PUT, PATCH, DELETE), **URL**, **Request body**, **Headers (JSON)** | Sends an HTTP request to a service you control. A reaction with only a webhook step sends too, also if you had it switched on before Preview 6. Use `{secret.name}` for a saved credential and `{event.after:json}` or `{event.after:url}` to insert values safely |

</details>

<details>
<summary><b>This reaction</b>: waits, gates and branches</summary>

| Action | Options | Range |
|---|---|---|
| **Wait** | **Seconds** | 0.02 to 60 |
| **Wait a moment** | **At most**: a random wait up to this | 0.1 to 60 |
| **Wait until** | **Wait for** a value, **To be** a comparison, **This**, **Give up after** | 0.5 to 60. The reaction stops if time runs out |
| **Wait until the sound ends** | **Sound** (MagicChatbox, Voicemod or another app), **App**, **Give up after** | 0.5 to 60 (30 by default). Stops if the sound has not ended in time |
| **Let the rest through occasionally** | **At most once every** | 1 to 60 s. Steps before it still run every time, so a counter keeps counting |
| **Stop here unless** | **Check**, **Is**, **This** | If the check fails the rest is skipped; nothing already done is undone |
| **Do this, or something else** | A check plus two groups of steps | The "else" group is optional. An undecidable check stops the reaction |
| **Pick the first that fits** | A list of checks, each with steps, plus an optional "if none match" group | Checks run in order |
| **Only once in this VRChat instance** | None | Put it first to allow one run per visit. VRChat radar identifies the instance |

</details>

<details>
<summary><b>Timing inside every action</b>: wait before, wait after, carry on</summary>

| Setting | What it does | Default |
|---|---|---|
| **Wait before it starts** (**Start after**) | Delay before this action starts. | 0 |
| **Wait after it** (**Then wait**) | Pause before the next action. | 0 |
| **Carry on** | "Start it and carry on to the next action", or "The next action waits for this one to finish". | Per action |
| **Run for** | For actions that cannot report their own duration. | Per action |
| **Timing and checks** > **Add a check** | A check just for this one action. | None |

The reaction finishes after every action it starts. Badges in the form warn you: **Others see this**, **Outward** (sends something outside MagicChatbox), **Destructive**.

</details>

### Step 4: How often

<details>
<summary><b>How often</b>: limits, repeats and overlap (called "Counting and timing / Limits")</summary>

| Setting | What it does | Default |
|---|---|---|
| **Every time** | No limit. | On |
| **Once per second**, **Every 5 seconds**, **Once per minute** | Quick presets for **Wait between runs**. | None |
| **Exact wait** / **My own limit** | Type your own wait in seconds. Editing a preset makes it your own. Empty = "no wait between runs". | No wait |
| **Maximum runs per minute** | 0 means no maximum. | 0 |
| **Only run it sometimes** | "1 time in every" N triggers. N is at most 1000. | Off |
| **Repeat the actions** | Runs the actions several times (up to 20) with a wait between. | Once |
| **If it starts again while running** | Three outcomes: the second trigger is dropped; the run in progress is abandoned and a new one begins; or the second run waits for the first to finish. | Per reaction |
| **Where it runs** | **At the desk**, **In the headset**, or both. Pick at least one or the reaction never runs. | Per reaction (shown on Review) |

Zero means no limit and speeds cannot be negative. Triggers that arrive during a limit wait are not counted. To count every boop but speak only now and then, use **Split the counting into another reaction**, or put **Let the rest through occasionally** after the counting step. The editor warns when a cooldown and that step are both present.

</details>

### Step 5: Review, test and manage

<details>
<summary><b>Review and Try</b>: Preview, Explain, Simulate, Run now</summary>

![The Review step of the reaction editor](images/app/react-editor-review.webp)

| Setting | What it does | Default |
|---|---|---|
| **Name this reaction** | The name in the list. | Empty |
| **Turn on after saving** | Saves it on. Clear it to save it switched off. Saving never runs it. | On |
| **Simulate** | Shows what would happen. Nothing real happens, and it uses pretend limits and counters. Result reads "Simulated, nothing is sent". | - |
| **More ways to test** (**Try a reaction**) | **Explain** (can it run?), **Simulate**, **Run now** (really runs the saved copy and asks you to confirm), and scenarios: **Fire once**, **Fire three times**, **Avatar changes**, **Source goes away**, **A step fails**, **Unknown check**. **Pretend inputs** lets you supply readings. | - |

![The Try panel](images/app/react-try-simulate.webp)

**Run now** is real: it can send chat messages or move avatar values. Save first, because it runs the saved copy.

</details>

<details>
<summary><b>The library</b>: search, filter, arrange, activity, export</summary>

| Feature | What it does |
|---|---|
| **Search reactions** (`Ctrl F`), **Filter**, **Arrange** | Find reactions; arrange by **My order**, **Name**, **Needs attention first**, grouped by avatar and more. **Move up** and **Move down** work only in **My order** with no filter or search. |
| **Select** | Bulk **Turn on**, **Turn off**, **Duplicate**, **Delete selected**. |
| **Pause all** / **Resume** | Stops and restarts every reaction. Saved reactions are unchanged. |
| **Why didn't it run?** | Explains the last attempt: Seen, Conditions accepted, Held back, Skipped, Wrong avatar, Refused. **Record blocked attempts** keeps blocked ones. |
| **Activity** | What changed, ran or was blocked. **Freeze** and **Keep blocked events** help while you watch. |
| **Export reactions** / **Import reactions** | Share a pack. Imported reactions are added switched off. Missing counters are created; counters you already have keep their settings and totals. Saved secrets are not exported. |
| **Per avatar** | Switch a reaction off for one avatar, or hold it to some avatars with **Only while wearing this avatar**. |
| **My action sets** | Save groups of actions, copy them to share, paste a set. Reactions that already use a set keep their own copy. |

</details>

<details>
<summary><b>Privacy and avatar switches reactions depend on</b></summary>

| Setting | Where | What it does | Default |
|---|---|---|---|
| **Let reactions start from what I say** | Options > Privacy and safety | Lets the "I say a phrase" event start reactions. | Off until you allow it |
| **Listen to app sound levels** | Options > Privacy and safety | Needed by "A sound from another app ends" and "Wait until the sound ends" for another app. | Off until you allow it |
| **Allow avatar access** | [Avatar access](Avatar-Link-Guide) | Lets reactions read and write your avatar. If off, reactions that use your avatar wait. Everything else works. | Off until you allow it |
| **Let reactions press VRChat controls** | [Avatar access](Avatar-Link-Guide) | Movement, jumping and the microphone. | On |
| **Smallest gap to ask for** (**Slowest a fast parameter may fire**) | [Avatar access](Avatar-Link-Guide) | Minimum gap for reactions watching streaming parameters, in ms. 0 = no wait. | 100 ms (0 to 60000) |

</details>

## What gets sent
<details>
<summary>Chatbox lines, avatar parameters, controls and webhooks</summary>

- **Say a line** and related actions put a line in your chatbox. Everyone in the instance can see it. Lines can hold live values such as `{event.after}` or a counter total such as `{app.counter.boops.alltime}`.
- Avatar actions send avatar parameters over OSC to `/avatar/parameters/<name>`. See [Avatar link](Avatar-Link-Guide).
- **Press a control** presses VRChat inputs (movement, jump, microphone).
- **Webhook** sends an HTTP request to the address you type. Use `{secret.name}` for a saved credential instead of typing it in.
- **Say something out loud** sends the phrase to the online voice you chose.
- Nothing else leaves your PC. Actions marked **Others see this** or **Outward** show a badge so you know before you add them.

</details>

## Recipes

<details>
<summary><b>Count boops and thank people now and then</b></summary>

1. Turn on [Avatar access](Avatar-Link-Guide).
2. Reactions > **Ideas** > **Count my boops** > **Add**. Choose your boop contact under **Starts when**.
3. It adds a linked reaction that says thanks only occasionally, so the thank-you never slows the count.
4. Show the total in your chatbox with `{app.counter.boops.alltime}` (see [Counters](Counters-Guide)).

</details>

<details>
<summary><b>Announce each new song, only once</b></summary>

1. Turn on Media link or Spotify (see [Music and media](Music-and-Media-Guide)).
2. **Ideas** > **Say what is playing when the song changes** > **Add**.
3. Want the title of the song that just ended instead? Use **Say the song that just finished**.
4. Under **How often**, pick **Once per second** if your player reports twice.

</details>

<details>
<summary><b>Make your avatar glow while you stream</b></summary>

1. Turn on [Avatar access](Avatar-Link-Guide) and connect OBS ([OBS](OBS-Guide)).
2. **Ideas** > **Put a recording light on my avatar** > **Add**.
3. In **Then**, pick the writable avatar value (a toggle on your avatar). It switches on while OBS records and off when it stops.
4. A smooth glow instead of a switch? Use a [live link](Live-Links-Guide) (**On while OBS records**).

</details>

<details>
<summary><b>Warn yourself when your sensor drops</b></summary>

1. Connect your heart-rate sensor ([Heart rate](Heart-Rate-Guide)).
2. **Ideas** > **Tell me when my heart rate stops arriving** > **Add**.
3. You get a desktop note the moment the sensor stops answering. Add **Say a line** as a second action if the chatbox should say it too.

</details>

## Troubleshooting

<details>
<summary><b>Nothing happens</b></summary>

Open **Why didn't it run?** on the row. Check the reaction is on, its checks pass, **Pause all** is not active, and **Where it runs** matches (desk or headset).

</details>

<details>
<summary><b>"Avatar access is off"</b></summary>

Turn on [Avatar access](Avatar-Link-Guide). Everything that does not touch your avatar keeps working.

</details>

<details>
<summary><b>A shortcut does nothing</b></summary>

Another program may own it. Record a different one.

</details>

<details>
<summary><b>"I say a phrase" never fires</b></summary>

Turn on **Let reactions start from what I say** in Privacy and safety. Then check the words under **Words to match**.

</details>

<details>
<summary><b>It fires too often</b></summary>

Add **Wait between runs**, **Maximum runs per minute**, a **stays for** wait, or a **Ready again once it drops back to ...** level on the trigger.

</details>

<details>
<summary><b>Boops are missing from the count</b></summary>

A limit wait is hiding them. Split the counting into another reaction, or use **Let the rest through occasionally** after the counting step.

</details>

<details>
<summary><b>A saved reaction says it came from a newer version</b></summary>

It is kept as saved and held. Replace the unreadable parts before saving.

</details>

## Related
[Live links](Live-Links-Guide) · [Avatar link](Avatar-Link-Guide) · [Counters](Counters-Guide) · [OBS](OBS-Guide) · [Heart rate](Heart-Rate-Guide) · [Music and media](Music-and-Media-Guide) · [Privacy and permissions](Privacy-and-Permissions)

---

← [Avatar Link](Avatar-Link-Guide)  ·  **[Live Links](Live-Links-Guide) →**
