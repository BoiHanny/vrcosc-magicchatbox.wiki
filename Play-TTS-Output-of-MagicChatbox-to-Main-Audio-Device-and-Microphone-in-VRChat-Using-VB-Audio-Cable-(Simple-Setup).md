> [!NOTE]
> This page is for the **Classic app (0.9.x)**. Using MagicChatbox 1.1? See the [new app guides](Home).

# **VB-Audio Cable (simple setup)**
## The quickest way to make other people hear your text to speech.

![VB-Audio Cable setup](https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/67c2e6b2-91cc-483c-b691-b76b169d2831)

Text to speech comes out of your **speakers** by default, which means only you can hear it. To let the room hear it, the sound has to arrive at VRChat as if it were your **microphone**. A virtual audio cable does exactly that.

<br>

> [!NOTE]  
> This is the simple setup, and it has one real trade-off: while it is in use, VRChat hears the cable **instead of** your real microphone. If you want both at once, use the [VoiceMeeter Potato guide](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Advanced-Setup-with-VoiceMeeter-Potato-in-VRChat) instead.

<br>

---

## `What do I need?`

  1. **MagicChatbox**.
  2. **[VB-Audio Cable](https://vb-audio.com/Cable/)** — free.
  3. **VRChat**.

<br>

---

## `Step 1 — Install the cable`

  1. Download **VB-Audio Cable** from [vb-audio.com/Cable](https://vb-audio.com/Cable/).
  2. Run the installer **as administrator**.
  3. **Restart your PC.** Windows will not list the new devices properly until you do.

<br>

> [!TIP]  
> If you would like to see what a virtual cable actually does before installing one, [this short video](https://youtu.be/8zPnJxLI5gA) explains it well. It is not required.

<br>

---

## `Step 2 — Send TTS into the cable`

  1. Open MagicChatbox and go to **Options → Text to speech**.
  2. Set **Play through** to **CABLE Input (VB-Audio Virtual Cable)**.

<br>

> [!IMPORTANT]  
> Note the direction. MagicChatbox plays **into** `CABLE Input`; VRChat listens **from** `CABLE Output`. Getting these the wrong way round is the single most common mistake in this guide.

<br>

---

## `Step 3 — Hear it yourself as well`

- At this point the speech goes down the cable and you can no longer hear it. This step plays a copy through your own speakers too.

<br>

  1. Right-click the speaker icon in your system tray and choose **Sounds**.
  2. Open the **Recording** tab.
  3. Right-click **CABLE Output (VB-Audio Virtual Cable)** and choose **Properties**.
  4. Open the **Listen** tab.
  5. Tick **Listen to this device**.
  6. Under **Playback through this device**, pick your headphones or speakers.
  7. Click **OK**.

<br>

> [!TIP]  
> Skip this step and everything still works — you just will not hear your own text to speech. Most people want to hear it, if only to know it fired.

<br>

---

## `Step 4 — Tell VRChat to listen to the cable`

  1. In VRChat, open **Settings → Audio & Voice**.
  2. Under **Microphone**, click **Change Device**.
  3. Select **CABLE Output (VB-Audio Virtual Cable)**.

<br>

> [!CAUTION]  
> **Your real microphone is now unused.** VRChat is listening to the cable, so nobody hears you speak — only your text to speech. Switch the device back when you want to talk normally.

<br>

---

## `Test it`

  1. Type a message in MagicChatbox with **Text to speech** switched on.
  2. Send it.
  3. You should hear it, and so should the room.

<br>

- If nobody hears it, check that **Switch your VRChat microphone on while it speaks** is enabled in **Options → Text to speech** — VRChat cannot transmit while you are muted.

<br>

---

## `Want both TTS and your real microphone?`

- That needs a mixer rather than a plain cable. **VoiceMeeter Potato** merges the cable and your microphone into a single input VRChat can use, and gives you routing for Spotify, VoiceMod and anything else along the way.

<br>

- See [Advanced Setup with VoiceMeeter Potato](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Advanced-Setup-with-VoiceMeeter-Potato-in-VRChat).

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
