# Heart Rate

[Home](Home) › [All guides](Guide-Directory) › Avatar and events

See your pulse change from the first warm-up to the last track. Pulsoid brings readings from a compatible sensor into MagicChatbox. Choose what friends see in your chatbox and whether to send it to your avatar.

[![Pulsoid](images/app/pulsoid.png) Visit Pulsoid ↗](https://pulsoid.net/)

| You need | Time | Account |
|---|---|---|
| A heart-rate sensor that streams to the Pulsoid app | 5 minutes | [Pulsoid](Accounts-and-Keys-Guide#pulsoid) (free plan works) |

![The Heart rate panel](images/app/heart-drawer-session.webp)

## Quick start
1. Open **Privacy and safety** and allow **Internet Access**. Until then the page says **Permission needed** and **Connect with Pulsoid** is greyed out.
2. Open the **Heart rate** page, tab **Connect**, and press **Connect with Pulsoid**. The status reads **Waiting for sign-in**.
3. Sign in on the Pulsoid page. If it did not open, press **Open sign-in page**. To stop, press **Cancel sign-in**.
4. Done when the status reads **Connected** and your reading shows under **Your heart**.
5. Optional: pick a line under **In the chatbox**, and turn on **Send my heart rate to my avatar** under **On your avatar**.

To sign out press **Disconnect Pulsoid** (it asks "Sign out of Pulsoid on this PC?"). Your other Heart rate settings are kept.

## What you can do with it
- **Chatbox line**: a ready-made style or your own template ([see In the chatbox](#in-the-chatbox)).
- **Avatar parameters**: your bpm, beat and more on your avatar, including the names other heart-rate apps use ([see On your avatar](#on-your-avatar)).
- **Zones**: six zones from your age, a heart-rate reserve or your own numbers ([see Zones and you](#zones-and-you)).
- **Calories**: an estimate from your body profile ([see Your body](#your-body)).
- **Last hour and figures**: average, highest, lowest, heartbeats and time recorded for a period you pick ([see the panel](#the-heart-rate-panel)).
- **Tracker battery**: shown in the panel and, if you like, the chatbox ([see Your heart](#your-heart)).
- **VRChat worlds**: heart rate for worlds built on Pulsoid's kit ([see In VRChat worlds](#in-vrchat-worlds)).
- **Reactions**: zone changes, new highs and a dropped monitor can start a reaction.
- **Smoothing**: steady numbers, arrow and sensor correction ([see Fine-tuning](#fine-tuning)).

## The Heart rate panel
The quick view. In the screenshot above the header has **To avatar**, **Desktop**, **VR** and **Reactions** switches, a battery readout, **Settings** and an on/off switch.

- **Heart rate right now**, with your zone and percent of max. It says **Waiting for a heartbeat** until a reading arrives, or **Paused by Pulsoid until** a time if you paused the stream.
- **Last hour**: a trend from **60 min ago** to **Now**.
- **Time in each zone** and **Tracker battery** (**Low** and **Very low** states).
- **Figures for**: **Session**, **Lobby**, **Today**, **7 days**, **30 days** or **All time**.
- Buttons: **Heart rate settings**, **Show these in my chatbox** (or **Use these figures in chatbox**) and **VRChat Radar settings**.

**Lobby** needs VRChat Radar; otherwise the panel says **Lobby not identified**. Figures are counted on this PC and nothing leaves it. Calories are an estimate; with no body profile the panel says "Add your age and weight under Your body to count calories."

## Settings, tab by tab

<details>
<summary><b>Connect</b>: sign in to Pulsoid</summary>

For a VR dance night, check your pulse in Pulsoid first. Connect in MagicChatbox and pick a simple number or a mini graph for your chatbox. Streaming the set? Add your Pulsoid widget as a browser source in OBS.

[![Heart Rate settings in MagicChatbox](images/app/settings-heart-rate.png)](images/app/settings-heart-rate.png)

| Setting | What it does | Default |
|---|---|---|
| **Connect with Pulsoid** | Starts the sign-in. Needs **Internet Access** allowed. | Not connected |
| **Open sign-in page** | Reopens the Pulsoid page if it did not appear. | Shown while waiting |
| **Cancel sign-in** | Stops a sign-in in progress. | Shown while waiting |
| **Disconnect Pulsoid** | Signs out on this PC; other Heart rate settings stay. | Shown when connected |
| Status (**Connected**, **Waiting for sign-in**, **Permission needed**) | Shows where you are. | - |
| Pulsoid BRO offer (**Get 15% off**, **How it works**) | Optional discount for Pulsoid's paid plan; not needed to use the page. | Shown for free accounts |

If the saved sign-in is no longer valid, or cannot be read on this Windows account, reconnect. If Pulsoid cannot be reached, your sign-in is kept and MagicChatbox keeps retrying.

</details>

<a id="your-heart"></a>

<details>
<summary><b>Your heart</b>: latest reading, tracker battery, reactions</summary>

![Options, Heart rate, Your heart](images/app/t-heart-rate--your-heart.webp)

| Setting | What it does | Default |
|---|---|---|
| **Your latest reading** | Shows heart rate, zone and trend; says "No reading is available yet." until one arrives. | - |
| **Add the tracker battery to the chatbox line** | Ends the chatbox line with the battery, like 🔋30% (🪫 while low). The tile and panel always show it when Pulsoid reports it. Wear OS does not report a battery. | Off |
| **Battery is low at** | Percent at or below which the battery counts as low and the battery reaction can fire. 5 to 50 in steps of 5. | 20 |
| **Open Reactions** | Goes to the Reactions page to start a reaction from the moments and figures listed on this tab. | - |

If you signed in before the battery existed, a **NEW** card says **Sign in with Pulsoid again**. Press **Sign in again**.

**Moments a reaction can start from:** your heart rate enters a zone, a new high this session, your all-time record falls, another 50 calories burned, your heart rate suddenly jumps, the monitor goes offline, the monitor comes back. **Figures a reaction can read:** heart rate, zone and its name, percent of max, time in this zone, session/lobby/today average, highest and lowest, calories burned, heartbeats counted, your record.

</details>

<a id="your-body"></a>

<details>
<summary><b>Your body</b>: age, weight and height for better zones and calories</summary>

![Options, Heart rate, Your body](images/app/t-heart-rate--your-body.webp)

Step 2 of 3 and optional. The values stay hidden until you press **Reveal and edit**, are stored encrypted on this PC and can be skipped.

| Setting | What it does | Default |
|---|---|---|
| **Age** | Used for your maximum and calories. 10 to 100 years. | Empty |
| **Weight** | 25 to 350 kg (55 to 772 lb). | Empty |
| **Height** | 100 to 250 cm (3 ft 4 in to 8 ft 2 in). | Empty |
| **Resting heart rate** | Optional. 30 to 120 BPM. Used by **Heart-rate reserve** zones. | Empty |
| **Calorie formula** | **Average**, **Male** or **Female**. | Average |
| **Save changes** | Keeps the profile. | - |
| **Forget profile…** | Removes the whole profile; units, zones, connections and permissions are kept. | - |
| **Skip for now** | Leaves it empty. | - |
| **Today / 7 days / 30 days / All time** | Shows your counted average, lowest, highest, time tracked and calories, counted since MagicChatbox started. Nothing is saved. | Today |

Calories count from when MagicChatbox started, are rounded down and never go below 0. They are an estimate.

</details>

<a id="zones-and-you"></a>

<details>
<summary><b>Zones and you</b>: maximum, zone starting points, names, units</summary>

![Options, Heart rate, Zones and you](images/app/t-heart-rate--zones-and-you.webp)

| Setting | What it does | Default |
|---|---|---|
| **How to set your max** | **Work it out from my age** or **Use my own number**. | From age |
| **Your own maximum** | Your max in bpm; used only with **Use my own number**. | 190 |
| **How the zones are worked out** | **Percent of my max**, **Heart-rate reserve** or **My own zones**. | Percent of my max |
| **Zone 1 starts at** to **Zone 5 starts at** | Your bpm starting points; used only with **My own zones**. | 95, 114, 133, 152, 171 |
| **Reset zones…** | Restores zone names and starting points. Your max, profile, sign-in and other settings are kept. | - |
| **Zone names** | A name per zone, up to 16 characters. | Resting, Warm-up, Easy, Cardio, Hard, Peak |
| **Body measurements** (Units and calories) | **Metric** or **Imperial**. | Metric |
| **Calories shown** | **Active calories** or **Total calories**. | Active |

The zones are **Below zone 1** (shown as Resting) and **Zone 1** to **Zone 5**.

</details>

<a id="in-the-chatbox"></a>

<details>
<summary><b>In the chatbox</b>: the line style and what goes in it</summary>

![Options, Heart rate, In the chatbox](images/app/t-heart-rate--in-the-chatbox.webp)

**Style** picks the line; the **Example line** preview shows the result. Default: **Build it from the options below**.

| Style | Result | Preview |
|---|---|---|
| **Just the number** | The heart rate alone. | ![](images/app/heart-chatbox-style-number.webp) |
| **Number and zone** | Number plus your zone. | ![](images/app/heart-chatbox-style-zone.webp) |
| **Stacked** | Number, zone bar, then figures on a second line. | ![](images/app/heart-chatbox-style-stacked.webp) |
| **With a mini graph** | Number plus a small graph. | ![](images/app/heart-chatbox-style-graph.webp) |
| **Workout** | Zone, calories and time recorded. | ![](images/app/heart-chatbox-style-workout.webp) |
| **Your own line** | Your own template (below). | - |

**The heart and number**

| Setting | What it does | Default |
|---|---|---|
| **Show a heart in front of the heart rate** | Adds a heart. | On |
| **Colour the heart by zone** | Needs the heart. | Off |
| **Change the heart every beat** | Needs the heart. | On |
| **Show 'bpm' after the number** | Adds the unit. | Off |

**Your zone**

| Setting | What it does | Default |
|---|---|---|
| **Show which zone you are in** | Turns the zone display on. | Off |
| **Zone bar** | **■■■□□**, **●●●○○**, **♥♥♥♡♡**, **███░░**, **★★★☆☆**, **◆◆◆◇◇** or **No bar, just the zone**. | ■■■□□ |
| **Zone label** | **Z3**, **Zone 3**, **The zone's name**, small or raised variants, or **No label, just the bar**. | ᶻ4, small letter |
| **Put the label before the blocks** | Moves the label. | Off |
| **Give the zone a line of its own** | Own line. | Off |
| **Show how long you have been in this zone** | Adds the time. | Off |
| **Use two blocks for each zone** | Wider bar. | Off |

**Mini graph**

| Setting | What it does | Default |
|---|---|---|
| **Show a mini graph** | Adds the graph. | Off |
| **How far back it looks** | 5, 10, 30 or 60 minutes. | 10 minutes |
| **How long the graph is** | 8, 10, 12 or 16 blocks. | 10 blocks |

**Sleepy and hot**

| Setting | What it does | Default |
|---|---|---|
| **Say a word below or above a heart rate you pick** | Shows a word instead of the number at the extremes. | On |
| **Below this heart rate** / **Show this word below** | Low threshold and word. | 60 bpm, "sleepy" |
| **Above this heart rate** / **Show this word above** | High threshold and word. | 100 bpm, "hot" |

**Figures after the number**

| Setting | What it does | Default |
|---|---|---|
| **Show figures like your average and highest** | Adds figures. | On |
| **Where the figures come from** | **Pulsoid's own stats** or **Tracked here, calibrated to you**. | Pulsoid's own stats |
| **Over which stretch** | For tracked figures: **This session**, **This lobby**, **Today**, **Last 7 days**, **Last 30 days**, **All time**. | This session |
| **Pulsoid's period** | The periods Pulsoid offers for your account. | - |
| **Show calories** | Needs age and weight. | Off |
| **Show average / highest / lowest heart rate** | One switch each. | On |
| **Show how many heartbeats were counted** | Beat count. | Off |
| **Show how long was recorded** | Time recorded. | Off |
| **Say which stretch it covers** | Names the period. | Off |
| **Hide the live number and show only these figures** | Figures only. | Off |
| **Put the figures on a line of their own** | Own line. | Off |
| **Put the rising/falling arrow after the figures instead** | Arrow placement. | On |
| **Separator mark** | **Dot**, **Bullet**, **Bar**, **Dashed bar**, **Slash**, **Wave**, **Flourish**, **Heart**, **Star** or **Dash**. | Dot |
| **Add a space around the separator** | Spacing. | On |

**Your own line.** Choose **Your own line**, pick details to add them, press Enter to apply. Starting template:

```
{heart} {bpm} {unit} {trend}
{zonebar} {zone} {sep} {zonetime}
{avg} {sep} {max} {sep} {kcal}
```

Details: `{heart}`, `{bpm}`, `{unit}`, `{trend}`, `{word}`, `{zonebar}`, `{zone}`, `{zonename}`, `{zonetime}`, `{graph}`, `{percent}`, `{avg}`, `{max}`, `{min}`, `{kcal}`, `{beats}`, `{recorded}`, `{record}`, `{period}`, `{sep}`.

</details>

<a id="on-your-avatar"></a>

<details>
<summary><b>On your avatar</b>: send heart rate to avatar parameters</summary>

![Options, Heart rate, On your avatar](images/app/t-heart-rate--on-your-avatar.webp)

Separate from the chatbox line. When the band stops, the heart rate is taken off your avatar. Needs Avatar Link and avatar-write permission. The card says **Ready**, or **Nothing is being sent** with the reason; **Review avatar access** takes you to fix it.

| Setting | What it does | Default |
|---|---|---|
| **Send my heart rate to my avatar** | Master switch. | Off until you turn it on |
| **Also send the extras: rising/falling, highest, lowest, average and the tracker battery** | Adds the extra parameters below. Highest, lowest and average come from Pulsoid. | On in the screenshot |
| **Even out the number sent to the avatar** | Averages the avatar number. | On |
| **Average the last** | Readings averaged, 1 to 600. | 4 |
| **Also use the names other heart-rate apps use** | Fills other kits' names, only those your avatar has. | On |
| **Choose which known heart-rate formats may be sent** | Per family: **Made for**, **On this avatar**, **Send**. | All on |
| **Send those extras as single digits, for older avatars** | Min, Max and Avg as digit parameters. | Off |
| **Stop sending the old avatar values** | Stops `onesHR`, `tensHR`, `hundredsHR`. | Off |
| **Add on/off link**, **Add whole-number link**, **Add slider link** | Drive any avatar parameter from your heart rate (up to 512 links). | None |

Nothing is sent while the reading is 0. See [What gets sent](#what-gets-sent) for every parameter name.

</details>

<a id="in-vrchat-worlds"></a>

<details>
<summary><b>In VRChat worlds</b>: share with worlds that use Pulsoid's kit</summary>

![Options, Heart rate, In VRChat worlds](images/app/t-heart-rate--in-vrchat-worlds.webp)

Everyone in the instance may see it, so it has its own permission.

| Setting | What it does | Default |
|---|---|---|
| **Review world permission** | Asks "Share heart rate with VRChat worlds?". **Take the permission back** removes it. | Not granted |
| **Send my heart rate to VRChat worlds** | Sends your heart rate over MIDI. | Off ("Nothing is sent to VRChat worlds.") |
| **Start loopMIDI** / **Install loopMIDI (free, by Tobias Erichsen)** / **Get loopMIDI** | Gets the MIDI helper running. The install button runs winget and asks first. | - |
| **Create the Pulsoid MIDI port** | Makes the port. | - |
| **MIDI port** and **Look again** | Choose the port; refresh the list. | - |
| **Set it for me** | Sets a VRChat launch option if one is needed. | - |
| **Visit Pulsoid's demo world** | Try it. | - |

</details>

<a id="fine-tuning"></a>

<details>
<summary><b>Fine-tuning</b>: steadying, arrow, limits, correction, timing</summary>

![Options, Heart rate, Fine-tuning](images/app/t-heart-rate--fine-tuning.webp)

| Setting | What it does | Default |
|---|---|---|
| **Even out the number in the chatbox** | Averages the chatbox number. | On |
| **Average readings over** | Seconds that average covers. | 4 |
| **Look at the last readings** | Readings the rising/falling arrow looks at. | 4 |
| **How big a change counts** | 0 to 1: how big a change counts as rising or falling. | 0.65 |
| **Limit unusually fast heart-rate changes** | Limits extra OSC readings. | Off |
| **Maximum heart rate** | 40 to 199; used by the limit. | 105 bpm |
| **Maximum extra change** | Used by the limit. | 10 bpm |
| **Adjust the heart rate** | Applies a fixed correction for the sensor. | Off |
| **Add or subtract** | The correction. | -5 bpm |
| **Process a reading every** | Whole seconds, at least 1. Applies right away. | 1 second |
| **Hide the reading when the sensor stops** | Hides the number when the sensor goes quiet. | On |
| **Treat the sensor as gone after no change for** | How long before it counts as gone. | 30 seconds |

</details>

## What gets sent
<details>
<summary>Chatbox lines and avatar parameters</summary>

**Chatbox:** the heart-rate line from **In the chatbox**. The Composer also has heart-rate presets that start with a heart, such as `❤ {bpm}`.

**Avatar OSC.** All names are under `/avatar/parameters/`.

| Name | Type | Value |
|---|---|---|
| `isHRConnected` | bool | Signed in to Pulsoid |
| `isHRActive` | bool | The tracker is online |
| `HRPercent` | float | bpm / 255 (0 to 1) |
| `FullHRPercent` | float | bpm / 127.5 minus 1 (-1 to 1) |
| `HR` | int | bpm |
| `isHRBeat` | bool | True then false once per beat |
| `onesHR`, `tensHR`, `hundredsHR` | int | One digit each (old values) |

**Extras** (with **Also send the extras…**):

| Name | Type | Value |
|---|---|---|
| `MCB_Heartrate_Hot` | bool | At or above your "hot" threshold |
| `MCB_Heartrate_Sleepy` | bool | Below your "sleepy" threshold |
| `MCB_Heartrate_TrendUp` / `_TrendDown` | bool | Rising / falling arrow |
| `MCB_Heartrate_Min` / `_Max` / `_Avg` | int | From Pulsoid |
| `MCB_Heartrate_BatteryPercent` | float | Battery, 0 to 1 |
| `MCB_Heartrate_BatteryLow` | bool | Battery is low |

With **Send those extras as single digits**, Min, Max and Avg go out as `MCB_Heartrate_Min_Ones`, `_Tens`, `_Hundreds` (same for Max and Avg). The battery pair only goes out while a percent is known. When sending stops, extras reset to 0 or false.

**Other kits** (with **Also use the names other heart-rate apps use**; only names your avatar has):

| Family | Parameters |
|---|---|
| VRCOSC heart-rate module | `VRCOSC/Heartrate/Connected`, `Enabled` (bool); `Value` (int); `Normalised` (float, bpm / 240); `Average` (int); `Beat` (bool); `Units`, `Tens`, `Hundreds` (float, digit / 10) |
| Heartrate family | `Heartrate`, `HeartRate` (float -1 to 1); `Heartrate2`, `HeartRate2` (float bpm / 255); `Heartrate3`, `HeartRate3` (int) |
| PulsoidToOSC names | `HeartRateInt` (int); `HeartRateFloat` (float -1 to 1); `HeartRateFloat01` (float bpm / 255); `HeartBeatToggle` (bool) |
| hr-osc | `hr_connected` (bool); `hr_percent` (float bpm / 200) |

Whole-number bpm is limited to 0 to 255; floats are clamped.

**Custom links** (each row: **Avatar parameter**, **Type**, **Follows**, **On from zone** 0 to 5, **Slider at 0** 20 to 240 bpm, **Slider at 1** 21 to 250 bpm, **Glide**):

| **Follows** | Result |
|---|---|
| **Switches on for every beat** | A pulse per beat. |
| **Swells and fades with every beat** | A smooth pulse. |
| **Follows my heart rate** | Slider: bpm between the two slider points as 0 to 1. Whole number: bpm. |
| **Follows my zone** | Slider: zone / 5. Whole number: zone number. |
| **Follows how close I am to my max** | Slider: percent of max, 0 to 1. Whole number: percent. |
| **Is on while I'm in a zone or above** | On at **On from zone** or higher. |

**Glide** eases toward the target; it does not apply to on/off links.

</details>

## Recipes

<details>
<summary><b>Make your avatar's heart glow when you're in the red zone</b></summary>

1. On **On your avatar**, turn on **Send my heart rate to my avatar**.
2. Press **Add on/off link** and choose the avatar parameter that drives your glow.
3. Set **Follows** to **Is on while I'm in a zone or above** and **On from zone** to 4.
4. Optional: add a slider link set to **Follows my heart rate** for a gradual brightening.

</details>

<details>
<summary><b>Show a workout line while you play</b></summary>

1. On **Your body**, press **Reveal and edit**, enter age and weight, then **Save changes** so calories work.
2. On **In the chatbox**, set **Style** to **Workout**.
3. Check the **Example line**. To add the tracker battery, turn it on under **Your heart**.

</details>

<details>
<summary><b>Get a notification when your heart rate hits a new high</b></summary>

1. Open **Your heart** and press **Open Reactions**.
2. Start a new reaction from the moment **A new high this session**.
3. Choose what it does, for example a chatbox message that reads the figure **Heart rate**. See [Reactions](Reactions-Guide).

</details>

<details>
<summary><b>Use an older avatar built for another heart-rate kit</b></summary>

1. On **On your avatar**, keep **Also use the names other heart-rate apps use** on.
2. Look at **On this avatar** to see which family your avatar matches, and keep only that **Send** switch on.
3. If it still shows wrong numbers, turn on **Send those extras as single digits, for older avatars**.

</details>

## Troubleshooting

<details>
<summary><b>The page says Permission needed</b></summary>

Allow **Internet Access** in **Privacy and safety**.

</details>

<details>
<summary><b>Stuck on Waiting for sign-in, or Not connected after signing in</b></summary>

Press **Open sign-in page** and finish there, or **Cancel sign-in** and press **Connect with Pulsoid** again. If Pulsoid rejected the saved token, reconnect.

</details>

<details>
<summary><b>The reading says Waiting, or the number disappears</b></summary>

A reading appears when the tracker sends one; check the Pulsoid app is streaming. **Hide the reading when the sensor stops** hides it when the sensor goes quiet; check the tracker or raise the timeout under **Fine-tuning**.

</details>

<details>
<summary><b>Nothing on my avatar</b></summary>

Read the card status on **On your avatar**. Turn on Avatar Link, grant avatar-write permission, and check the avatar has the parameter with the right type.

</details>

<details>
<summary><b>No battery, or no calories</b></summary>

Battery: press **Sign in again**; some devices, such as Wear OS, do not report one. Calories: add age and weight under **Your body**, then turn on **Show calories** for the chatbox line.

</details>

<details>
<summary><b>Figures say Lobby not identified</b></summary>

Turn on VRChat Radar.

</details>

## Related
[Reactions](Reactions-Guide) · [Live links](Live-Links-Guide) · [Accounts and keys](Accounts-and-Keys-Guide#pulsoid)

---

← [Scoreboard](Scoreboard-Guide)  ·  **[Choose another guide →](Guide-Directory)**
