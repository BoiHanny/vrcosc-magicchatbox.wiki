# **App Options**
## OSC connection, startup behaviour and the settings that apply everywhere.

**App Options** holds everything that is not tied to a single integration — where MagicChatbox sends OSC, how it starts, and the global preferences the integrations inherit.

<br>

---

## `OSC connection`

- This is the part that matters most. If nothing appears in VRChat, it is almost always here or in VRChat's own OSC toggle.

  1. **OSC IP** — where to send. Default `127.0.0.1`, your own machine.
  2. **Port out** — the port VRChat listens on. Default **9000**.
  3. **Port in** — the port MagicChatbox listens on. Default **9001**.

<br>

> [!IMPORTANT]  
> OSC must also be enabled **inside VRChat**: open the action menu, go to **Options → OSC**, and switch **OSC Service** to Enabled. Nothing MagicChatbox sends will appear until you do.

<br>

---

## `Additional OSC outputs`

- MagicChatbox can send to two more destinations at the same time, for other OSC applications or another machine.

  1. **Second OSC** — off by default. Has its own IP and port, default `127.0.0.1:9002`.
  2. **Third OSC** — off by default. Default `127.0.0.1:9003`.
  3. **Unmute main / second / third output** — control which destinations actually receive. Only the main output is unmuted by default.

<br>

> [!TIP]  
> This is how the [Standalone](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Standalone) setup works — point an additional output at your headset's IP on your local network.

<br>

---

## `Global preferences`

- Settings here are inherited by integrations unless they override them individually.

  1. **Temperature unit** — Celsius or Fahrenheit, used by Weather and Component Stats.
  2. **Startup behaviour** — whether MagicChatbox starts with Windows and whether it starts minimised.
  3. **Tray behaviour** — whether closing the window minimises to the tray instead of exiting.
  4. **Update checking** — how the app checks for new versions.

<br>

---

## `VR and Desktop modes`

- Every integration can be enabled separately for VR and for desktop, using the two mode toggles on its card in the Integrations tab.

<br>

> [!NOTE]  
> This is why an integration can work on desktop but appear to do nothing in VR, or the reverse. If something is missing in one mode only, check its VR/Desktop toggles before anything else.

<br>

---

## `Integration order`

- The order of segments in the chatbox is configurable through the **reorder** dialog on the Integrations tab. Drag items into the order you want them printed.

<br>

> [!NOTE]  
> Lyrics does not appear in that list. It has no independent position — it follows whichever music integration is playing, so it is anchored automatically.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
