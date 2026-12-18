# Heart Rate Guide

Show your heart rate in the chatbox and on your avatar, with zones, calories, figures and a tracker battery reading.

## What it does

MagicChatbox reads your heart rate from Pulsoid and uses it in four places:

- **The chatbox line.** A ready-made style, or a line you build yourself.
- **Your avatar.** Avatar OSC parameters, including the names other heart-rate apps use.
- **The Heart rate panel.** A live gauge, the last hour, time in each zone and figures for a period you pick.
- **Reactions.** Moments such as entering a zone, and figures such as your average, can drive a reaction.

Pulsoid is the only heart-rate provider MagicChatbox signs in to. Other heart-rate apps only matter on the avatar side, because MagicChatbox can speak their parameter names (see [Other heart-rate parameter names](#other-heart-rate-parameter-names)).

![The Heart rate panel](images/app/heart-drawer-session.webp)

## Set it up

1. Open **Privacy and safety** and allow **Internet Access**. Pulsoid reads your heart rate over the internet. Until it is allowed, the page shows **Permission needed** and **Connect with Pulsoid** is greyed out.
2. Open the **Heart rate** page and go to the **Connect** group.
3. Press **Connect with Pulsoid**. The status changes to **Waiting for sign-in** ("Finish signing in with Pulsoid to continue.").
4. Sign in on the Pulsoid page. If the page did not open, press **Open sign-in page**. To stop, press **Cancel sign-in**.
5. When the status reads **Connected**, your latest reading appears under **Your heart**.
6. Optional: fill in **Your body** (age, weight, height) for more accurate zones and calories. It stays on this PC and you can skip it.
7. Optional: pick a chatbox style under **In the chatbox**.
8. Optional: turn on **Send my heart rate to my avatar** under **On your avatar**.

To sign out, press **Disconnect Pulsoid**. MagicChatbox asks "Sign out of Pulsoid on this PC?" and keeps your other Heart rate preferences.

> [!NOTE]
> If Pulsoid says the saved sign-in is no longer valid, or cannot be read on this Windows account, reconnect. If Pulsoid cannot be reached, your sign-in is kept and MagicChatbox keeps retrying.

### Tracker battery sign-in

The tracker battery needs a newer permission. If you signed in before it existed, a card marked **NEW** says **Sign in with Pulsoid again** ("to see your tracker's battery here and in your chatbox"). Press **Sign in again**. The battery card in the Heart rate panel also offers **Sign in again to see the battery**.

## The Heart rate page

The page has these groups, in this order.

| Group | What is in it |
|---|---|
| **Connect** | Sign in, sign out, connection status. |
| **Your heart** | **Your latest reading** (Heart rate, Zone, Trend), **Tracker battery**, and **In reactions**. |
| **Your body** | Step 2 of 3. Optional age, weight and height. |
| **Zones and you** | Your maximum, zone starting points, zone names, units and calories. |
| **In the chatbox** | Line style and everything that goes in it. |
| **On your avatar** | Avatar OSC output, other names, custom links. |
| **In VRChat worlds** | Heart rate to worlds that use Pulsoid's kit. |
| **Fine-tuning** | Steadying, arrow, limits, correction, timing. |

## The Heart rate panel

The panel is the quick view. It shows:

- **Heart rate right now**, with the zone and your percent of max. While nothing has arrived it says **Waiting for a heartbeat**. If you paused the stream in the Pulsoid app it says **Paused by Pulsoid until** a time.
- **Last hour**: a trend running from **60 min ago** to **Now**. If no new reading arrives, it keeps the last hour and says so.
- **Time in each zone**.
- **Figures for** a period. Choose **Session**, **Lobby**, **Today**, **7 days**, **30 days** or **All time**.
- **Tracker battery**, with **Low** and **Very low** states.
- Buttons: **Heart rate settings**, **Show these in my chatbox** (or **Use these figures in chatbox**), and **VRChat Radar settings**.

![Heart rate panel with a figures period](images/app/heart-drawer-m.webp)

Notes on periods:

- **Lobby** needs VRChat Radar. If it is off, the panel says **Lobby not identified**: "Turn on VRChat Radar to count this lobby separately. It reads VRChat's log to detect instance changes."
- Calories show as an estimate "worked out for your body on this PC". With no body profile the panel says "Add your age and weight under Your body to count calories."
- Figures are counted on this PC. MagicChatbox keeps a daily summary of your heart rate here, and nothing leaves this PC.

## Zones

There are six zones. They are named **Below zone 1** (shown as **Resting**) and **Zone 1** to **Zone 5**. The default names are:

| Zone | Default name |
|---|---|
| Below zone 1 | Resting |
| Zone 1 | Warm-up |
| Zone 2 | Easy |
| Zone 3 | Cardio |
| Zone 4 | Hard |
| Zone 5 | Peak |

Under **Zones and you** you can change:

| Setting | What it does |
|---|---|
| **How to set your max** | **Work it out from my age** or **Use my own number**. Default: from age. |
| **Your own maximum** | Your max in bpm. Only used with **Use my own number**. Default 190. It is kept while the age formula is selected. |
| **How the zones are worked out** | **Percent of my max**, **Heart-rate reserve** or **My own zones**. Default: **Percent of my max**. |
| **Zone 1 starts at** to **Zone 5 starts at** | Your own starting points in bpm. Only used with **My own zones**. Defaults 95, 114, 133, 152 and 171. |
| **Reset zones…** | Restores the zone names and starting points to their standard values. Your max, profile, sign-in and other settings are kept. |
| **Zone names** | A name for each zone, up to 16 characters. |

### Custom zones

1. Set **How the zones are worked out** to **My own zones**.
2. Type the bpm where each zone starts in **Zone 1 starts at** to **Zone 5 starts at**.
3. Rename zones under **Zone names** if you like.

![Zone settings](images/app/heart-settings-zones.webp)

## Your body and calories

**Your body** is optional. Press **Reveal and edit** to open it. Values stay hidden until revealed and are stored encrypted on this PC.

| Field | Range |
|---|---|
| **Age** | 10 to 100 years |
| **Weight** | 25 to 350 kg, or 55 to 772 lb |
| **Height** | 100 to 250 cm, or 3 ft 4 in to 8 ft 2 in |
| **Resting heart rate** | 30 to 120 BPM (optional) |
| **Calorie formula** | **Average**, **Male** or **Female** |

Press **Save changes** to keep them, or **Forget profile…** to remove everything in the profile. Units, zones, connections and permissions are kept. **Skip for now** leaves it empty.

Under **Zones and you**, **Units and calories** has:

- **Body measurements**: **Metric** (default) or **Imperial**.
- **Calories shown**: **Active calories** (default) or **Total calories**.

Calories are counted from when MagicChatbox started, are rounded down to a whole number and never go below 0. They are an estimate.

## Chatbox styles

Under **In the chatbox**, **Style** picks the line.

| Style | Result |
|---|---|
| **Build it from the options below** | Default. Uses the toggles on this page. |
| **Just the number** | The heart rate alone. |
| **Number and zone** | The number plus your zone. |
| **Stacked** | A ready-made stacked line. |
| **With a mini graph** | The number plus a small graph. |
| **Workout** | A ready-made workout line. |
| **Your own line** | Your own template. |

![Number style](images/app/heart-chatbox-style-number.webp)
![Zone style](images/app/heart-chatbox-style-zone.webp)
![Graph style](images/app/heart-chatbox-style-graph.webp)
![Stacked style](images/app/heart-chatbox-style-stacked.webp)
![Workout style](images/app/heart-chatbox-style-workout.webp)

An **Example line** preview on the page shows what you will get.

### Your own line

Choose **Your own line**, then pick details to add them. Press Enter to apply. The starting template is:

```
{heart} {bpm} {unit} {trend}
{zonebar} {zone} {sep} {zonetime}
{avg} {sep} {max} {sep} {kcal}
```

Available details: `{heart}`, `{bpm}`, `{unit}`, `{trend}`, `{word}`, `{zonebar}`, `{zone}`, `{zonename}`, `{zonetime}`, `{graph}`, `{percent}`, `{avg}`, `{max}`, `{min}`, `{kcal}`, `{beats}`, `{recorded}`, `{record}`, `{period}` and `{sep}`.

### The heart and number

| Setting | What it does |
|---|---|
| **Show a heart in front of the heart rate** | On by default. |
| **Colour the heart by zone** | Off by default. Needs the heart. |
| **Change the heart every beat** | On by default. Needs the heart. |
| **Show 'bpm' after the number** | Off by default. |

### Your zone

| Setting | What it does |
|---|---|
| **Show which zone you are in** | Off by default. |
| **Zone bar** | **■■■□□** (default), **●●●○○**, **♥♥♥♡♡**, **███░░**, **★★★☆☆**, **◆◆◆◇◇**, or **No bar, just the zone**. |
| **Zone label** | **Z3**, **Zone 3**, **The zone's name**, **The zone's name, small and raised**, **No label, just the bar**, **ᶻ³, small and raised**, **ᶻᵒⁿᵉ ³, small and raised**, **ᶻ4, small letter** (default), **ᶻᵒⁿᵉ 4, small word**. |
| **Put the label before the blocks** | Off by default. |
| **Give the zone a line of its own** | Off by default. |
| **Show how long you have been in this zone** | Off by default. |
| **Use two blocks for each zone** | Off by default. |

### Mini graph

| Setting | What it does |
|---|---|
| **Show a mini graph** | Off by default. |
| **How far back it looks** | **5 minutes**, **10 minutes** (default), **30 minutes** or **60 minutes**. |
| **How long the graph is** | **8 blocks**, **10 blocks** (default), **12 blocks** or **16 blocks**. |

### Sleepy and hot

| Setting | What it does |
|---|---|
| **Say a word below or above a heart rate you pick** | On by default. |
| **Below this heart rate** / **Show this word below** | Default 60 bpm and "sleepy". |
| **Above this heart rate** / **Show this word above** | Default 100 bpm and "hot". |

### Figures after the number

| Setting | What it does |
|---|---|
| **Show figures like your average and highest** | On by default. |
| **Where the figures come from** | **Pulsoid's own stats** (default) or **Tracked here, calibrated to you**. |
| **Over which stretch** | For tracked figures: **This session** (default), **This lobby**, **Today**, **Last 7 days**, **Last 30 days**, **All time**. |
| **Pulsoid's period** | The periods Pulsoid offers for your account. Says **No periods available** if there are none. |
| **Show calories** | Off by default. |
| **Show average heart rate** | On by default. |
| **Show highest heart rate** | On by default. |
| **Show lowest heart rate** | On by default. |
| **Show how many heartbeats were counted** | Off by default. |
| **Show how long was recorded** | Off by default. |
| **Say which stretch it covers** | Off by default. |
| **Hide the live number and show only these figures** | Off by default. |
| **Put the figures on a line of their own** | Off by default. |
| **Put the rising/falling arrow after the figures instead** | On by default. |

**Between the figures:** **Separator mark** is **Dot** (default), **Bullet**, **Bar**, **Dashed bar**, **Slash**, **Wave**, **Flourish**, **Heart**, **Star** or **Dash**. **Add a space around the separator** is on by default.

### Tracker battery in the chatbox

- **Add the tracker battery to the chatbox line**: off by default. When on, the line ends with the battery, for example 🔋30%. It shows 🪫 while the battery is low.
- **Battery is low at**: 5 to 50 percent, in steps of 5. Default 20. At or below this the battery counts as low and the battery reaction can fire.

The battery only appears while a percent is known and the tracker is online. Wear OS does not report a battery.

## What gets sent

### Chatbox

The heart-rate line described above. The Composer also offers a few heart-rate presets that start with a heart, such as `❤ {bpm}`.

### Avatar OSC parameters

Turn on **Send my heart rate to my avatar** under **On your avatar**. This is separate from the chatbox line. It needs Avatar Link and avatar-write permission. The card shows **Ready**, or **Nothing is being sent** with the reason. **Review avatar access** takes you to fix it.

Nothing is sent while the reading is 0.

All names below are under `/avatar/parameters/`.

**Main parameters**

| Name | Type | Value |
|---|---|---|
| `isHRConnected` | bool | Signed in to Pulsoid |
| `isHRActive` | bool | The tracker is online |
| `HRPercent` | float | bpm / 255, so 0 to 1 |
| `FullHRPercent` | float | bpm / 127.5 minus 1, so -1 to 1 |
| `HR` | int | bpm |
| `isHRBeat` | bool | Goes true then false once per beat |

**Old digit values** (sent unless **Stop sending the old avatar values** is on): `onesHR`, `tensHR`, `hundredsHR` (int, one digit each).

**Extras** (only with **Also send the extras: rising/falling, highest, lowest, average and the tracker battery**):

| Name | Type | Value |
|---|---|---|
| `MCB_Heartrate_Hot` | bool | bpm is at or above your "hot" threshold |
| `MCB_Heartrate_Sleepy` | bool | bpm is below your "sleepy" threshold |
| `MCB_Heartrate_TrendUp` | bool | Rising arrow |
| `MCB_Heartrate_TrendDown` | bool | Falling arrow |
| `MCB_Heartrate_Min` | int | Lowest, from Pulsoid |
| `MCB_Heartrate_Max` | int | Highest, from Pulsoid |
| `MCB_Heartrate_Avg` | int | Average, from Pulsoid |
| `MCB_Heartrate_BatteryPercent` | float | Battery, 0 to 1 |
| `MCB_Heartrate_BatteryLow` | bool | Battery is low |

With **Send those extras as single digits, for older avatars**, Min, Max and Avg are sent as `MCB_Heartrate_Min_Ones`, `_Tens` and `_Hundreds` (and the same for Max and Avg) instead.

The battery pair is only sent while a battery percent is known. When sending stops, the extras are set back to 0 or false.

![Avatar settings](images/app/heart-settings-avatar.webp)

### Other heart-rate parameter names

With **Also use the names other heart-rate apps use** (on by default), MagicChatbox also fills these names, but only the ones your current avatar actually has, with the right type. Each family has a switch under **Choose which known heart-rate formats may be sent**, with the columns **Made for**, **On this avatar** and **Send**.

| Family | Parameters |
|---|---|
| VRCOSC's heart-rate module | `VRCOSC/Heartrate/Connected` (bool), `VRCOSC/Heartrate/Enabled` (bool, same as Connected), `VRCOSC/Heartrate/Value` (int bpm), `VRCOSC/Heartrate/Normalised` (float, bpm / 240), `VRCOSC/Heartrate/Average` (int), `VRCOSC/Heartrate/Beat` (bool), `VRCOSC/Heartrate/Units`, `VRCOSC/Heartrate/Tens`, `VRCOSC/Heartrate/Hundreds` (float, each digit divided by 10) |
| Heartrate family | `Heartrate` and `HeartRate` (float, -1 to 1), `Heartrate2` and `HeartRate2` (float, bpm / 255), `Heartrate3` and `HeartRate3` (int bpm) |
| PulsoidToOSC names | `HeartRateInt` (int), `HeartRateFloat` (float, -1 to 1), `HeartRateFloat01` (float, bpm / 255), `HeartBeatToggle` (bool, beat) |
| hr-osc | `hr_connected` (bool, tracker online), `hr_percent` (float, bpm / 200) |

Whole-number bpm values are limited to 0 to 255. Float values are clamped to their range.

### Custom parameter links

Under **On your avatar**, add a link to drive any avatar parameter from your heart rate. Use **Add on/off link**, **Add whole-number link** or **Add slider link**. Up to 512 links can be saved. Nothing is added until you choose a parameter.

Each row has **Avatar parameter**, **Type**, **Follows**, **On from zone** (0 to 5), **Slider at 0** (20 to 240 bpm), **Slider at 1** (21 to 250 bpm), **Glide**, **On** and **Remove**.

**Follows** choices:

| Choice | Result |
|---|---|
| **Switches on for every beat** | A pulse on each beat. |
| **Swells and fades with every beat** | A smooth pulse. |
| **Follows my heart rate** | Slider: bpm between **Slider at 0** and **Slider at 1**, as 0 to 1. Whole number: bpm, 0 to 255. |
| **Follows my zone** | Slider: zone divided by 5. Whole number: the zone number. |
| **Follows how close I am to my max** | Slider: percent of max as 0 to 1. Whole number: percent, 0 to 255. |
| **Is on while I'm in a zone or above** | On when your zone is **On from zone** or higher. |

**Glide** eases a value toward its target instead of jumping. It does not apply to on/off links.

## In VRChat worlds

Worlds built on Pulsoid's kit can show your heart rate to everyone in the instance. It uses a MIDI port and its own permission.

1. Press **Review world permission** and accept ("Share heart rate with VRChat worlds?").
2. Turn on **Send my heart rate to VRChat worlds**.
3. Under **Set up a MIDI port**, use **Start loopMIDI**, **Install loopMIDI (free, by Tobias Erichsen)** or **Get loopMIDI**. The install button runs winget and asks you to confirm first.
4. Press **Create the Pulsoid MIDI port**, then choose it under **MIDI port**. **Look again** refreshes the list.
5. If VRChat needs a launch option, press **Set it for me**.
6. **Visit Pulsoid's demo world** to try it.

**Take the permission back** removes the world permission.

## Smoothing and fine-tuning

| Setting | Default | What it does |
|---|---|---|
| **Even out the number in the chatbox** | On | Averages the chatbox number. |
| **Average readings over** | 4 seconds | How long that average covers. |
| **Even out the number sent to the avatar** | On | Averages the avatar number. |
| **Average the last** | 4 readings | Readings averaged for the avatar, 1 to 600. The raw reading is used if smoothing is off. |
| **Look at the last readings** | 4 | Readings the rising/falling arrow looks at. |
| **How big a change counts** | 0.65 | A value from 0 to 1 for how big a change counts as rising or falling. |
| **Limit unusually fast heart-rate changes** | Off | Limits unusually fast changes. |
| **Maximum heart rate** | 105 bpm | 40 to 199. Used by the limit. |
| **Maximum extra change** | 10 bpm | Used by the limit. |
| **Adjust the heart rate** | Off | Adds or subtracts a fixed amount to correct the sensor. |
| **Add or subtract** | -5 bpm | The correction. |
| **Process a reading every** | 1 second | Whole seconds, at least 1. Takes effect right away. |
| **Hide the reading when the sensor stops** | On | Hides the reading when the sensor goes quiet. |
| **Treat the sensor as gone after no change for** | 30 seconds | How long before it counts as gone. |

## Reactions

**In reactions** on the page lists what a reaction can use. Moments: your heart rate enters a zone, a new high this session, your all-time record falls, another 50 calories burned, your heart rate suddenly jumps, the monitor goes offline and the monitor comes back. Figures: heart rate, zone and its name, percent of max, time in this zone, session, lobby and today average, highest and lowest, calories burned, heartbeats counted and your record. Press **Open Reactions** to set one up.

## Tips

- Start with a ready-made style, then switch to **Build it from the options below** to tweak it.
- If the chatbox is crowded, use **Just the number**, or turn on **Hide the live number and show only these figures**.
- Use **My own zones** if the age-based zones do not match your training.
- Keep avatar smoothing on. It keeps the numbers on your avatar from flickering.
- Only a worn avatar's own parameters are filled in by the other-names option. Check **On this avatar** to see which kit it matches.

## Troubleshooting

| Problem | What to try |
|---|---|
| **Permission needed** | Allow **Internet Access** in Privacy and safety. |
| Stuck on **Waiting for sign-in** | Press **Open sign-in page**, finish there, or **Cancel sign-in** and try again. |
| **Not connected** after signing in | Pulsoid did not complete the connection. Try **Connect with Pulsoid** again. |
| "Pulsoid rejected the saved token" | Reconnect with **Connect with Pulsoid**. |
| No battery showing | Press **Sign in again**. Some devices, such as Wear OS, do not report a battery. |
| Reading says **Waiting** | A reading appears when the tracker sends one. Check the Pulsoid app is streaming. |
| Number disappears | **Hide the reading when the sensor stops** hid it. Check the tracker, or raise the timeout. |
| Nothing on your avatar | Read the card status. Turn on Avatar Link, grant avatar-write permission, and check the avatar has the parameter with the right type. |
| Calories missing | Add age and weight under **Your body**, then turn on **Show calories** for the chatbox line. |
| Zone figures say **Lobby not identified** | Turn on VRChat Radar. |
