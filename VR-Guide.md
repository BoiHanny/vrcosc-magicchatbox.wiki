# VR Performance and VR Gear Battery

[Home](Home) › [All guides](Guide-Directory) › Orb and VR

> **In short:** Shows how smoothly your headset runs (frame rate, dropped frames) and how much charge your headset, controllers and trackers have left, as text in your chatbox. Both run only in VR, through SteamVR.

| You need | Time | Account |
|---|---|---|
| SteamVR running, plus the **VR Performance** and **VR Tracker Battery** permissions | 3 minutes | None |

## Quick start

1. Start SteamVR and wake the devices you want to check.
2. Open **Integrations → System Stats** and turn it on. Choose **VR performance** for frame timing or **VR gear battery** for charge levels. Allow the corresponding permission for each source you choose.
3. Open the performance settings and select **Frame rate** under **What to show**. For battery readings, open the gear settings and choose **Look for devices**.
4. Turn on the **Orb** output to see readings privately. Choose **VR** under chatbox outputs only if you want to share them in VRChat.

You can prepare the layout before starting SteamVR. Live readings need a running session and devices that report them.

## What you can do with it
- **Frame rate and refresh rate**. [See VR performance](#vr-performance).
- **Reprojection and dropped frames**: spot when SteamVR is faking frames.
- **Frame timings**: game, SteamVR, GPU budget and CPU in milliseconds.
- **Only when trouble hits**: **Only when frames drop** or **Compact, expand on trouble**.
- **Battery for every device**: headset, controllers, trackers. [See VR gear battery](#vr-gear-battery).
- **Rename devices and pick icons** under **Your devices**.
- **Low battery warning** with your own low level and word.
- **Take turns** when many devices will not fit on one line.

## Settings, tab by tab

Both pages have no tabs; each block gets an expander.

### VR performance

<details>
<summary><b>What to show</b>: the numbers in the line</summary>

![Options, VR performance](images/app/t-vr-performance.webp)

The page shows two examples: **While everything is running smoothly** and **While your headset is struggling**. They are examples from the app, not live readings.

| Setting | What it does | Default |
|---|---|---|
| Frame rate | Frames drawn each second. | On |
| Headset refresh rate | Your headset's target rate. | Off |
| Frames faked to keep up % | Reprojection: frames SteamVR makes up when the game does not draw them. | On |
| Dropped frames | Missed frames per minute. | Off |
| Motion smoothing | Whether SteamVR's smoothing is active. | Off |
| Time the game takes to draw a frame | Milliseconds. | Off |
| Time SteamVR takes on top | Milliseconds. | Off |
| How full each frame is % | GPU time budget used. A negative leftover means it went over budget. | Off |
| Time your PC takes to prepare a frame | CPU timing in milliseconds. | Off |

</details>

<details>
<summary><b>When these numbers appear</b></summary>

| Setting | What it does | Default |
|---|---|---|
| When these numbers appear | **Always**, **Only when frames drop** (costs no characters while all is well) or **Compact, expand on trouble** (frame rate when healthy, your chosen details when there is trouble). | **Always** |

</details>

<details>
<summary><b>Advanced</b>: thresholds and how numbers are written</summary>

| Setting | What it does | Default |
|---|---|---|
| Frames faked to keep up, at or above | Reprojection that counts as poor. | 10% |
| Dropped frames per minute | Dropped frames that count as poor. | 5 a minute |
| Frame rate below | Counts as poor below this share of the headset refresh rate. | 90% |
| Seconds running smoothly before it clears | How long performance must stay normal before the warning clears. | 5 s |
| Use icons instead of words | Small icons instead of words. | On |
| Small raised unit labels | For example ᶠᵖˢ instead of FPS. | On |
| Round the numbers off (no decimals) | Only millisecond timings show a decimal otherwise. | Off |
| What goes between the values | The separator. | A spaced broken bar |

Below that, **Reset VR performance…** restores this page.

</details>

### VR gear battery

<details>
<summary><b>Devices</b>: find your gear</summary>

![Options, VR gear battery](images/app/t-tracker-battery.webp)

The top block shows a status such as `0/0 connected · Last scan: Never`, a **Look for devices** button, and **Your devices** (rename, pick an icon, or leave a device out). Each device can have its own low point.

</details>

<details>
<summary><b>What the chatbox line says</b>: the template</summary>

| Setting | What it does | Default |
|---|---|---|
| Start of the line | Text written once, before the list. | Empty |
| Repeated once for every device | The template for each device. Placeholders: `{icon}`, `{name}`, `{batt}`, `{status}`, `{low}`, `{kind}`, `{serial}`, `{model}`. | `{icon} {name} {batt}%` |
| What goes between two devices | Blank uses a spaced bar. | Blank |
| End of the line | Text written once, after the list. | Empty |

</details>

<details>
<summary><b>Which gear, how many, in what order</b></summary>

| Setting | What it does | Default |
|---|---|---|
| Include my controllers | Controllers in the line. | On |
| Include my headset | The headset in the line. | On |
| Include my trackers | The pucks on your waist, feet and elbows. | Off |
| Include gear that is switched off | List devices that are off. | Off |
| Only mention low ones | Hide devices that are fine. | Off |
| Low level | A device counts as low at or below this. | 20% |
| List the devices by | **As detected**, **Name (A–Z)**, **Battery low to high**, **Battery high to low** or **Type, then name**. | As detected |
| Most devices to name at once | 0 names every device. | 2 |
| Longest one device may be | In characters. 0 means no limit. | 0 |
| Take turns when they will not all fit | Rotates devices through the line. | Off |
| Swap over every | Seconds between turns. | 5 |

</details>

<details>
<summary><b>Words</b>: on, off and low</summary>

| Setting | What it does | Default |
|---|---|---|
| Word for a device that is on / off | The status words. | **Online** / **Offline** |
| Battery reading when it is off | Replaces the number for a switched-off device. | **N/A** |
| Warning next to a low battery | Written next to a low battery. | **LOW** |

</details>

## What gets sent
<details>
<summary>Chatbox lines and what is read</summary>

Chatbox text only. Neither integration sends avatar parameters.

- **VR performance** uses these labels when icons are off: `fps`, `hz`, `% reproj`, `/min drops`, `ms gpu`, `ms comp`, `% budget` and `ms cpu`. With icons on, each uses a small icon instead.
- **VR gear battery** writes one entry per device using your template, such as a name and a percentage.

VR performance reads SteamVR once a second. VR gear battery reads each device's connection, kind, serial number, model, battery level and charging state about every 15 seconds. Nothing leaves your PC. Battery levels stay in memory only; device names, icons and your low levels are saved.

</details>

## Recipes

<details>
<summary><b>A line that is quiet until the headset struggles</b></summary>

1. In **VR performance**, tick **Frame rate**, **Frames faked to keep up %** and **Dropped frames**.
2. Set **When these numbers appear** to **Compact, expand on trouble**.
3. Result: just the frame rate normally, the full detail when it stumbles.

</details>

<details>
<summary><b>Warn everyone when a controller is nearly flat</b></summary>

1. In **VR gear battery**, click **Look for devices**.
2. Turn on **Only mention low ones** and set **Low level** to 25%.
3. Keep **Warning next to a low battery** as **LOW** or write your own.
4. Result: the chatbox mentions batteries only when one runs low.

</details>

<details>
<summary><b>Readable tracker names</b></summary>

1. Turn on **Include my trackers**.
2. Under **Your devices**, rename each puck (Left foot, Hip, ...).
3. Set **Most devices to name at once** to 3 and turn on **Take turns when they will not all fit**.
4. Result: a short line that rotates through all your gear.

</details>

## Troubleshooting

<details>
<summary><b>"Needs VR through SteamVR."</b></summary>

Start SteamVR and enter VR. These tiles do not run on desktop.

</details>

<details>
<summary><b>"No frame timing yet."</b></summary>

Wait a few seconds after entering VR.

</details>

<details>
<summary><b>"Only when frames drop is selected."</b></summary>

Nothing is sent while performance is healthy. That is expected.

</details>

<details>
<summary><b>"No devices found."</b></summary>

Start SteamVR, switch on your gear, then click **Look for devices**.

</details>

<details>
<summary><b>A device reads Unknown or Off</b></summary>

It may be switched off or not reporting a battery. Turn on **Include gear that is switched off** to list it.

</details>

## Related
[Integrations](Integrations-Guide) · [PC stats](PC-Stats-Guide) · [VRChat radar](VRChat-Radar-Guide) · [Privacy and permissions](Privacy-and-Permissions)

---

← [Wrist Orb](SteamVR-Wrist-Orb-Guide)  ·  **[PC and network](PC-Stats-Guide) →**
