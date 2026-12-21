# System Stats · PC and network

[Home](Home) › [All guides](Guide-Directory) › Orb and VR

Check CPU, GPU, memory and temperatures on your Orb. Add network speed if you want to monitor a stream. You decide which readings go to your chatbox.

## Quick start

1. Open **Integrations → System Stats** and enable the integration. If it is hidden, find it under **Hidden** first.
2. Select **PC stats** and allow **Hardware Monitor** to read the sensors. Start with CPU, GPU and RAM. Add VRAM or temperatures if your hardware reports them.
3. For upload and download speeds, enable **Network speed** and allow **Network Statistics**. You can leave this source off.
4. Choose **Orb** for a private readout. To share the line, enable **Desktop** or **VR** under chatbox outputs and check your Composer layout.
5. Open **Settings** for the selected source. Check the sample line before enabling rotation. For headset readings, see [VR performance and battery](VR-Guide).

[![System Stats PC settings with the permission prompt and a sample chatbox line](images/app/system-pc.png)](images/app/system-pc.png)

## What you can do with it
- **CPU, GPU, VRAM and RAM** in one short line. [See The line](#pc-stats).
- **Temperatures** in Celsius, Fahrenheit, Kelvin, Rankine or Réaumur, swapping on a timer. [See Temperature](#pc-stats).
- **Short names** for your processor and card, so the line stays small. [See Names and labels](#pc-stats).
- **Graphics card extras**: temperature, power, fan, clocks, memory heat. [See Graphics card](#pc-stats).
- **Laptop power**: battery level, power source and battery saver.
- **Download and upload speed**, fastest speeds and totals. [See Network speed](#network-speed).
- **Connection in use** as a percentage.
- **Icons and tiny labels** to save characters.

## Settings, tab by tab

### PC stats

<details>
<summary><b>The line</b>: what the line looks like</summary>

![Options, PC stats, The line](images/app/t-pc-stats--the-line.webp)

| Setting | What it does | Default |
|---|---|---|
| Show laptop power | Adds battery level, power source and battery saver. You can also use them in Reactions. | Off |
| Use icons instead of words | An icon instead of a word: ♨️ 64°C instead of a small "temp" label. An icon is never shrunk. | Off |
| What goes between the readings | The text between values. Blank uses the default. Only the first eight characters are kept. | Blank |
| Pick the graphics card automatically | Lets MagicChatbox pick a card. Turn off to choose one yourself. | On |
| Which graphics card to read | Appears only while automatic choice is off. | Not shown |

</details>

<details>
<summary><b>Temperature</b>: which scales and how they swap</summary>

![Options, PC stats, Temperature](images/app/t-pc-stats--temperature.webp)

| Setting | What it does | Default |
|---|---|---|
| Celsius | Shows temperatures in Celsius. Tick several scales and the line cycles through them on a timer. | On |
| Fahrenheit | Same, in Fahrenheit. | On |
| More scales | Opens **Kelvin**, **Rankine** and **Réaumur**. | Off |
| Swap to the next scale every | Seconds between swaps. Works only while two or more scales are ticked. | 5 s |
| Second scale in brackets | Adds a second scale after each temperature, or **Nothing, just the one scale**. | Nothing |

</details>

<details>
<summary><b>Names and labels</b>: how each reading is named</summary>

![Options, PC stats, Names and labels](images/app/t-pc-stats--names-and-labels.webp)

There is one block each for **Processor**, **Graphics card**, **Graphics memory** and **Memory**.

| Setting | What it does | Default |
|---|---|---|
| Small raised label | Shrinks the label next to the number. | On |
| Round to whole numbers | Drops decimals. | On |
| Show how much there is in total | Graphics memory and memory only: shows the total as well as the amount used. | Off |
| Use the device's own name | Shows the real device name. Uses more of your chatbox line. | Off |
| Use a shorter name I choose | Needs the previous switch on. | Off |
| Call it | Your own short name. Needs **Use a shorter name I choose** on. | Empty |
| Show which generation it is | Memory only: adds the type, such as DDR5. Read once when monitoring starts. | Off |

</details>

<details>
<summary><b>Graphics card</b>: extra card readings</summary>

![Options, PC stats, Graphics card](images/app/t-pc-stats--graphics-card.webp)

| Setting | What it does | Default |
|---|---|---|
| Show how hot the card is | Adds temperature. | Off |
| Show how much power the card is drawing | Adds power. | Off |
| Show how busy the card's memory is | Adds memory load as a percentage. | Off |
| Read the card's own sensors | Reads the card's own sensors. Applies immediately. Needed for the rows below. | On |
| Show the hottest spot on the chip | Needs the card's own sensors. | Off |
| Show how hard the fan is working | Not every card reports it. | Off |
| Show the chip's clock speed / Show the memory clock speed | Adds clock speed in MHz. | Off |
| Show how hot the card's memory is | Newer cards only. | Off |
| Measure the load from 3D rendering only | Counts only what games and VR draw, not video playback or other work. | Off |
| Measure from 3D rendering only (**Graphics memory**) | Counts only the memory games and VR use. | Off |

</details>

### Network speed

<details>
<summary><b>Network speed</b>: one page, five blocks</summary>

![Options, Network speed](images/app/t-network-speed.webp)

| Setting | What it does | Default |
|---|---|---|
| Show how fast you are downloading | Download speed of the whole computer, not only VRChat. | On |
| Show how fast you are uploading | Upload speed of everything the computer uploads. | Off |
| Show your fastest download so far / upload so far | Best speed since the app started. When the rated speed is on, it replaces this. | Off |
| Show how much you have downloaded in total / uploaded in total | Totals since the app started, for the whole computer. | Off |
| Show how much of your connection is in use, as a percentage | Measured against your fastest download so far. | On |
| Compare against the adapter's rated speed instead | Uses the adapter's rated speed. Needs the percentage switch. | Off |
| Small raised labels | Tiny `down` instead of Down. Watch the example line above. | On |
| Update the numbers in the chatbox every | 1, 2, 5, 10 or 30 seconds. | 2 s |

</details>

## What gets sent
<details>
<summary>Chatbox lines and what is read</summary>

Chatbox text only, no avatar parameters.

- **Network speed:** `Down` and `Up` (Mbps), `Max Down` and `Max Up` (Mbps), `Total Down` and `Total Up` (MB), `Network Utilization` (%).
- **PC stats:** CPU and GPU as a percentage, RAM and VRAM in GB, for example `CPU 18% ¦ GPU 42% ¦ RAM 8 GB`.

Where it stays:

- PC stats reads load, memory, temperatures, power, fan and clocks from Windows. With an NVIDIA card it may run `nvidia-smi.exe`, hidden. Nothing goes over the internet.
- Network speed reads bytes sent and received and the rated speed of one network adapter (Ethernet is preferred over Wi-Fi). It does not read adapter names, MAC or IP addresses, Wi-Fi names or any traffic content.

</details>

## Recipes

<details>
<summary><b>A short gaming line</b></summary>

1. On **PC stats**, tick **CPU**, **GPU** and **RAM**.
2. **The line** tab: turn on **Use icons instead of words**.
3. **Names and labels**: leave **Small raised label** and **Round to whole numbers** on.
4. Result: a tiny line that fits next to your music and heart rate.

</details>

<details>
<summary><b>GPU temperature that swaps between scales</b></summary>

1. **Graphics card** tab: turn on **Show how hot the card is**.
2. **Temperature** tab: keep **Celsius** and **Fahrenheit** ticked and set **Swap to the next scale every** to 5.
3. Result: the temperature flips between °C and °F every five seconds, so every visitor can read it.

</details>

<details>
<summary><b>Show your PC and your connection while streaming</b></summary>

1. Switch on **PC stats** (CPU and GPU) and **Network speed**.
2. On **Network speed**, turn on **Show how fast you are uploading**.
3. Raise **Update the numbers in the chatbox every** to 5 so the line changes less often.
4. Result: load plus upload speed, calm enough to read.

</details>

## Troubleshooting

<details>
<summary><b>"PC stats is off."</b></summary>

Turn the tile on. Your chosen fields stay saved.

</details>

<details>
<summary><b>"The first reading is not available yet."</b></summary>

Wait a moment.

</details>

<details>
<summary><b>"GPU and VRAM readings are unavailable."</b></summary>

Check **Pick the graphics card automatically**, or pick the card yourself. You can still select the fields; they report once the sensor can read them.

</details>

<details>
<summary><b>No fan or memory temperature</b></summary>

Your card may not report it. A missing sensor is shown as **Unavailable**, which is not the same as a real 0%.

</details>

<details>
<summary><b>The network line changes slowly</b></summary>

That is the update setting. Lower **Update the numbers in the chatbox every**.

</details>

<details>
<summary><b>The line is too long</b></summary>

The chatbox line is shared by every integration. Pick fewer readings, use a short **Call it** name, **Small raised labels** and icons.

</details>

## Related
[Integrations](Integrations-Guide) · [Reactions](Reactions-Guide) · [VR performance](VR-Guide) · [Privacy and permissions](Privacy-and-Permissions)

---

← [VR performance and battery](VR-Guide)  ·  **[Choose another guide →](Guide-Directory)**
