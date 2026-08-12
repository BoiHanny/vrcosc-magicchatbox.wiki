# **Component Stats**
## Put your CPU, GPU, RAM and VRAM readings in the chatbox.

**Component Stats** reads your hardware sensors and shows live usage, temperature and power figures. It is the integration for anyone who gets asked what their specs are, or who wants their own numbers visible while in VR.

<br>

---

## `What do I need?`

  1. The 🖥️ **Hardware Monitor** permission, which MagicChatbox asks for when you enable the integration.
  2. Nothing else — the sensors are read locally, with no network access.

<br>

> [!IMPORTANT]  
> Component Stats needs the 🖥️ **Hardware Monitor** permission to read your sensors. Decline it and the integration switches itself back off. You can grant it later under **Options → Privacy**.

<br>

> [!NOTE]  
> Some sensors — particularly power draw and hotspot temperatures — are only exposed when MagicChatbox runs with administrator rights. If a value stays blank, that is usually why.

<br>

---

## `CPU`

  1. **Display model name instead of 'CPU'** — show the real processor name rather than the generic label.
  2. **Set custom CPU model name** — override it with anything you like, useful when the real name is long.
  3. **Round off CPU usage percentage** — drop the decimals.

<br>

---

## `GPU`

  1. **Auto-select GPU** — pick the GPU automatically. On by default.
  2. **Selected GPU** — choose it yourself when auto-selection picks the wrong one.
  3. **Display model name instead of 'GPU'** and **Set custom GPU model name** — as with the CPU.
  4. **Round off GPU usage percentage**.
  5. **Show GPU wattage** — power draw.
  6. **Show GPU temperature** and **Show GPU hotspot temperature**.

<br>

> [!TIP]  
> On a laptop or handheld with both an integrated and a discrete GPU, auto-selection can land on the wrong one — you get the iGPU's idle numbers while your real GPU does the work. If your readings look implausibly low, turn auto-select off and pick the card yourself.

<br>

---

## `Extra GPU sensors`

- These are off by default because each one costs characters. Turn on only what you want.

  1. **Fan speed (%)**.
  2. **Core clock (MHz)** — appends the core frequency, for example `core clk 2100MHz`.
  3. **Memory clock (MHz)** — appends the VRAM frequency, for example `mem clk 9500MHz`.
  4. **Memory temperature** — VRAM die temperature. Only available on GDDR6X and some newer cards.
  5. **Memory controller load (%)** — how busy the memory controller is.
  6. **Vendor GPU sensors** — use the vendor's own sensor interface for readings the generic path cannot reach. On by default.

<br>

---

## `3D hooks`

  1. **Utilization is based on 3D usage** — report the 3D engine's load rather than overall GPU usage.
  2. **VRAM usage is based on 3D usage** — the same idea for memory.

<br>

> [!NOTE]  
> These change *which* number is reported, not how it is displayed. With VRChat running, 3D-based figures are usually the ones people actually mean when they ask about GPU load.

<br>

---

## `Temperature and formatting`

  1. **Autoswitch temperature units** — follow your global unit setting.
  2. **Fahrenheit** — force Fahrenheit instead of Celsius.
  3. **Use emojis for temperature and power** — replace the labels with emoji to save room.
  4. **Stylized uppercase letters** — render labels in styled capitals.
  5. **Stats separator** — sits between each component's stats. Default ` ¦ `. Leave blank to use the default.

<br>

---

## `Starting and stopping`

- Reading hardware sensors means opening a sensor library, which takes a moment the first time. The tile says where it is up to rather than sitting blank.

  | The tile shows | It means |
  | --- | --- |
  | *starting…* | The sensors are coming up. No readings yet. |
  | A time, e.g. *23:05:13* | When the readings were last refreshed. |
  | *stopping…* | The sensors are shutting down after you switched it off. |
  | Nothing | Switched off. |

<br>

- The CPU / GPU / VRAM / RAM panel under the tile appears with the readings and goes away with them, so it is only there when there is something to show.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
