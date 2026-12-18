# PC Stats and Network Speed

Show how hard your computer is working, and how busy your internet connection is, right in your chatbox.

![The PC stats page showing a sample line](images/app/int-pcstats-line.webp)

## What it does

Two tiles on the [Integrations page](Integrations-Guide) cover this.

- **PC stats** shows CPU load, graphics card (GPU) load, graphics memory (VRAM) and system memory (RAM). Optionally it adds temperatures, power, fan speed and clock speeds.
- **Network speed** shows download and upload speed, your fastest speeds so far, totals, and how much of your connection is in use.

Both send plain text to your chatbox. Neither sends avatar parameters. They read your own PC, so each needs a permission the first time.

## Set it up

### PC stats

1. Open the **Integrations** page and find the **PC stats** tile.
2. Switch it **ON**. If it asks for access, choose **Allow and turn on**. (The permission is called **Hardware Monitor** under **Privacy and safety**.)
3. Click **Settings**. The page has four tabs: **The line**, **Temperature**, **Names and labels** and **Graphics card**.
4. Open the tile's panel and choose which of **CPU**, **GPU**, **VRAM** and **RAM** go into the chatbox. If none is chosen, nothing is shown.
5. Watch **What goes in the chatbox** on **The line** tab. It uses sample readings, but your line uses your own.

### Network speed

1. Find the **Network speed** tile and switch it **ON**. Allow access if asked (permission name: **Network Statistics**).
2. Click **Settings**.
3. Tick what you want to show. By default you get the current download speed and how much of your connection is in use.

## Settings

![Options, Network speed](images/app/set-network.webp)

![Options, PC stats](images/app/set-pc-stats.webp)

### PC stats: The line

| Setting | What it does |
| --- | --- |
| Show laptop power | Adds battery level, power source and battery saver. Off by default. |
| Use icons instead of words | Shows an icon instead of a word, like ♨️ 64°C instead of a small "temp" label. Off by default. |
| What goes between the readings | The text between values. Leave blank for the default. Only the first eight characters are kept. |
| Pick the graphics card automatically | On by default. Turn off to choose a card yourself. |
| Which graphics card to read | Appears only while automatic choice is off. |

### PC stats: Temperature

| Setting | What it does |
| --- | --- |
| Celsius / Fahrenheit | Both are ticked by default. Tick more than one and the line swaps between them on a timer. |
| More scales | Kelvin, Rankine and Réaumur. Off by default. |
| Swap to the next scale every | Seconds between swaps. Works only while two or more scales are ticked. |
| Second scale in brackets | Adds a second scale after each temperature, or **Nothing, just the one scale**. |

### PC stats: Names and labels

For **Processor**, **Graphics card**, **Graphics memory** and **Memory** you can set:

| Setting | What it does |
| --- | --- |
| Small raised label | Shrinks the label next to the number. |
| Round to whole numbers | Drops decimals. |
| Show how much there is in total | For graphics memory and memory: shows the total as well as the amount used. |
| Use the device's own name | Shows the real device name. It uses more of your chatbox line. |
| Use a shorter name I choose / Call it | Your own short name. |
| Show which generation it is | For memory: adds the type, such as DDR5. It is read once when monitoring starts. |

### PC stats: Graphics card

| Setting | What it does |
| --- | --- |
| Show how hot the card is | Adds temperature. |
| Show how much power the card is drawing | Adds power. |
| Show how busy the card's memory is | Adds memory load as a percentage. |
| Read the card's own sensors | On by default. Needed for the rows below. |
| Show the hottest spot on the chip | Needs the card's own sensors. |
| Show how hard the fan is working | Not every card reports it. |
| Show the chip's clock speed / Show the memory clock speed | Adds clock speed in MHz. |
| Show how hot the card's memory is | Newer cards only. |
| Measure the load from 3D rendering only | Counts only what games and VR draw, not video playback. |
| Measure from 3D rendering only (graphics memory) | Counts only memory used by games and VR. |

### Network speed

| Setting | What it does |
| --- | --- |
| Show how fast you are downloading | On by default. Counts the whole computer, not only VRChat. |
| Show how fast you are uploading | Off by default. |
| Show your fastest download so far / upload so far | Best speed since the app started. Off by default. |
| Show how much you have downloaded in total / uploaded in total | Totals since the app started. Off by default. |
| Show how much of your connection is in use, as a percentage | On by default. |
| Compare against the adapter's rated speed instead | Off by default. Off measures against the fastest speed you have actually seen. |
| Small raised labels | On by default. Shows ᵈᵒʷⁿ instead of Down. |
| Update the numbers in the chatbox every | 1, 2 (default), 5, 10 or 30 seconds. |

## What gets sent

Chatbox text only. Examples of the labels used:

- **Network speed:** `Down` and `Up` (in Mbps), `Max Down` and `Max Up` (Mbps), `Total Down` and `Total Up` (MB), and `Network Utilization` (%).
- **PC stats:** CPU and GPU as a percentage, and RAM and VRAM in GB, for example `CPU 18% ¦ GPU 42% ¦ RAM 8 GB` in the sample above.

What is read, and where it stays:

- PC stats reads load, memory, temperatures, power, fan and clocks from Windows. When it finds an NVIDIA card it may run `nvidia-smi.exe`, hidden. Nothing is sent over the internet.
- Network speed reads bytes sent and received, and the rated speed, of one network adapter (Ethernet is preferred over Wi-Fi). It does not read adapter names, MAC or IP addresses, Wi-Fi names or any traffic content.

## Tips

- A missing sensor is shown as **Unavailable**. It is not the same as a real 0%.
- The chatbox line is shared by every integration. If the line is too long, pick fewer readings or use a short **Call it** name.
- Use **Small raised labels** and **Use icons instead of words** to save characters.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| "PC stats is off." | Turn the tile on. Your chosen fields stay saved. |
| "The first reading is not available yet." | Wait a moment. |
| "GPU and VRAM readings are unavailable." | Check **Pick the graphics card automatically**, or pick the card yourself. You can still select the fields. They report once the sensor can read them. |
| No fan or memory temperature | Your card may not report it. |
| The network line changes slowly | That is the update setting. Lower **Update the numbers in the chatbox every**. |

See also: [Integrations overview](Integrations-Guide), [VR performance](VR-Guide).
