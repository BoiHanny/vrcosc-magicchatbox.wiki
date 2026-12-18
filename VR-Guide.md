# VR Performance and VR Gear Battery

Show how smoothly your headset is running and how much charge your controllers and trackers have left, in your chatbox.

![The VR performance page](images/app/int-vrperf-page.webp)

## What it does

Two tiles on the [Integrations page](Integrations-Guide) cover VR.

- **VR performance** shows frame rate, headset refresh rate, reprojection, dropped frames and frame timings.
- **VR gear battery** shows the battery level of your headset, controllers and trackers.

Both read their numbers from SteamVR and **run only in VR**. Their tiles carry a **VR ONLY** chip. Outside VR the tile says it works in VR only, and your saved choices are kept. Both send plain text to your chatbox.

## Set it up

### VR performance

1. Start SteamVR and enter VR.
2. On the **Integrations** page, switch the **VR performance** tile **ON**. If it asks for access, choose **Allow and turn on**. (The permission is **VR Performance** under **Privacy and safety**.)
3. Click **Settings**.
4. Under **What to show**, tick the numbers you want.
5. Under **When these numbers appear**, choose when they show.

### VR gear battery

1. Start SteamVR and switch on your controllers and trackers.
2. Switch the **VR gear battery** tile **ON** and allow access if asked (**VR Tracker Battery**).
3. Click **Settings**, then **Look for devices**.
4. Under **Your devices**, rename a device, pick its icon or leave it out of the line.

You can set your choices before you start SteamVR. They are kept.

## Settings

![Options, VR gear battery](images/app/set-vr-battery.webp)

![Options, VR performance](images/app/set-vr-performance.webp)

### VR performance

| Setting | What it does |
| --- | --- |
| Frame rate | Frames drawn each second. On by default. |
| Headset refresh rate | Your headset's target rate. Off by default. |
| Frames faked to keep up % | Reprojection: frames SteamVR makes up when the game does not draw them. On by default. |
| Dropped frames | Missed frames per minute. Off by default. |
| Motion smoothing | Whether SteamVR's smoothing is active. Off by default. |
| Time the game takes to draw a frame | In milliseconds. Off by default. |
| Time SteamVR takes on top | In milliseconds. Off by default. |
| How full each frame is % | GPU time budget used. A negative leftover means it went over budget. Off by default. |
| Time your PC takes to prepare a frame | CPU timing in milliseconds. Off by default. |
| When these numbers appear | **Always** (default), **Only when frames drop** (costs no characters while all is well) or **Compact, expand on trouble** (frame rate when healthy, your chosen details when there is trouble). |

Under **Advanced**:

| Setting | What it does |
| --- | --- |
| Frames faked to keep up, at or above | Reprojection that counts as poor. Default 10%. |
| Dropped frames per minute | Dropped frames that count as poor. Default 5 a minute. |
| Frame rate below | Counts as poor below this share of the headset refresh rate. Default 90%. |
| Seconds running smoothly before it clears | How long performance must stay normal before the warning clears. Default 5 seconds. |
| Use icons instead of words | On by default. |
| Small raised unit labels | For example ᶠᵖˢ instead of FPS. On by default. |
| Round the numbers off (no decimals) | Only millisecond timings show a decimal otherwise. Off by default. |
| What goes between the values | Default is a spaced broken bar. |

### VR gear battery

| Setting | What it does |
| --- | --- |
| Start of the line | Text written once, before the list. |
| Repeated once for every device | The template for each device. Default `{icon} {name} {batt}%`. Placeholders: `{icon}`, `{name}`, `{batt}`, `{status}`, `{low}`, `{kind}`, `{serial}`, `{model}`. |
| What goes between two devices | Blank uses a spaced bar. |
| End of the line | Text written once, after the list. |
| Include my controllers | On by default. |
| Include my headset | On by default. |
| Include my trackers | The pucks on your waist, feet and elbows. Off by default. |
| Include gear that is switched off | Off by default. |
| Only mention low ones | Off by default. |
| Low level | A device counts as low at or below this. Default 20%. Each device can have its own low point. |
| List the devices by | **As detected** (default), **Name (A–Z)**, **Battery low to high**, **Battery high to low** or **Type, then name**. |
| Most devices to name at once | Default 2. 0 names every device. |
| Longest one device may be | In characters. 0 means no limit. |
| Take turns when they will not all fit | Off by default. |
| Swap over every | Seconds between turns. Default 5. |
| Word for a device that is on / off | Defaults **Online** and **Offline**. |
| Battery reading when it is off | Replaces the number for a switched-off device. Default **N/A**. |
| Warning next to a low battery | Default **LOW**. |

## What gets sent

Chatbox text only. Neither integration sends avatar parameters.

- **VR performance** uses these labels when icons are off: `fps`, `hz`, `% reproj`, `/min drops`, `ms gpu`, `ms comp`, `% budget` and `ms cpu`. With icons on, each uses a small icon (🎯 🔁 📉 ⏱ 🧩 📊 🧮) instead of the word.
- **VR gear battery** writes one entry per device using your template, such as a name and a percentage.

What is read: VR performance reads SteamVR once a second. VR gear battery reads each device's connection, kind, serial number, model, battery level and charging state about every 15 seconds. Nothing leaves your PC. Battery levels are kept in memory only. Device names, icons and your low-level choices are saved.

## Tips

- Use **Compact, expand on trouble**. You get a short line most of the time and detail only when the headset struggles.
- The chatbox line is shared by every integration (144 characters). Keep **What to show** short.
- Tracker names are easier to read if you rename them under **Your devices**.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| "Needs VR through SteamVR." | Start SteamVR and enter VR. These tiles do not run on desktop. |
| "No frame timing yet." | Wait a few seconds after entering VR. |
| "Only when frames drop is selected." | Nothing is sent while performance is healthy. That is expected. |
| "No devices found." | Start SteamVR, switch on your gear, then click **Look for devices**. |
| A device reads **Unknown** or **Off** | It may be switched off or not reporting a battery. Turn on **Include gear that is switched off** to list it. |

See also: [Integrations overview](Integrations-Guide), [PC stats](PC-Stats-Guide).
