> [!NOTE]
> This page is for the **Classic app (0.9.x)**. Using MagicChatbox 1.1? See the [new app guides](Home).

# **Component Stats**
## Put your CPU, GPU, RAM and VRAM readings in the chatbox.

**Component Stats** reads your hardware sensors and shows live usage, temperature and power figures. It is the integration for anyone who gets asked what their specs are, or who wants their own numbers visible while in VR.

<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-component-stats.png" alt="The Component stats section in Options" width="900" />

<sub>The Component stats section in Options.</sub>

<details>
<summary><b>See the rest of this section</b></summary>
<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-component-stats-2.png" alt="The Component stats section in Options (continued)" width="900" />

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-component-stats-3.png" alt="The Component stats section in Options (continued)" width="900" />

</details>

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
> Not every card exposes every sensor. Power draw, hotspot temperature, fan speed and memory temperature depend on what your specific GPU and its drivers report — if one stays blank, your hardware most likely does not publish it. MagicChatbox does not need administrator rights, and running it elevated will not reveal more.

<br>

---

## `The four components`

- The section has one card per component — **Processor**, **Graphics card**, **Graphics memory** and **Memory** — and each card names the hardware it found, so you always know which chip you are configuring.

<br>

- All four share the same three wording controls:

  1. **Small raised label** — `ᶜᵖᵘ` instead of `CPU:`.
  2. **Round to whole numbers** — `23﹪` instead of `23.4﹪`.
  3. **Use the chip's own name instead of 'CPU'**, and **…or a shorter name you choose** with a **Call it** box for when the real name is too long.

<br>

- **Memory** adds **Show how much there is in total** and **Show which generation it is** — `⁽ᴰᴰᴿ⁵⁾`. **Graphics memory** also has **Show how much there is in total**.

<br>

---

## `Extra graphics card sensors`

- These are off by default because each one costs characters. Turn on only what you want.

  1. **Show how hot the card is**.
  2. **Show the hottest spot on the chip** — the hotspot reading.
  3. **Show how much power the card is drawing**.
  4. **Show how hard the fan is working**.
  5. **Show the chip's clock speed** and **Show the memory clock speed**.
  6. **Show how hot the card's memory is** — only reported by GDDR6X and some newer cards.
  7. **Show how busy the card's memory is**.
  8. **Read the card's own sensors** — uses the vendor's sensor interface for readings the generic path cannot reach.

<br>

---

## `Measuring 3D load only`

  1. **Measure the load from 3D rendering only** — on the graphics card card.
  2. **Measure from 3D rendering only** — the same idea on graphics memory.

<br>

> [!NOTE]  
> These change *which* number is reported, not how it is displayed. With VRChat running, 3D-based figures are usually the ones people actually mean when they ask about GPU load.

<br>

---

## `Temperature`

- Five scales, each with its own checkbox, and you can tick as many as you like:

<br>

  1. **Celsius** — `64.0°C`
  2. **Fahrenheit** — `147.2°F`
  3. **Kelvin** — `337.2K`
  4. **Rankine** — `606.9°R`
  5. **Réaumur** — `51.2°Ré`

<br>

- Tick more than one and a **Swap to the next scale every [N] seconds** box appears — the reading rotates through your chosen scales instead of trying to show them all at once.

<br>

- Separately, a dropdown adds a **companion scale in brackets**, so you can print `64°C (147°F)` permanently rather than rotating.

<br>

> [!TIP]  
> Rotating scales is the cheaper option when characters are tight — one reading, changing every few seconds. The bracketed companion costs more room but never makes anyone wait for the number they wanted.

<br>

---

## `Everything at once`

  1. **Use icons instead of words** — `♨️ 64°C` instead of `ᵗᵉᵐᵖ 64°C`.
  2. **What goes between the readings** — default ` ¦ `.
  3. **Pick the graphics card automatically** — on by default.
  4. **Selected GPU** — appears when the above is off, so you can choose the card yourself.

<br>

> [!TIP]  
> On a laptop with both an integrated and a discrete GPU, automatic selection prefers the discrete card. If you are seeing the wrong one — idle temperatures when you know the game is working hard — switch automatic off and pick the right card here.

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
