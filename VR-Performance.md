# **VR Performance**
## Show how your headset is actually running — frames, reprojection and timing.

**VR Performance** reads live compositor statistics from SteamVR and reports whether your session is running cleanly. It is the integration that answers "is it me or is this world just heavy?" without taking the headset off.

<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-vr-performance.png" alt="The VR performance section in Options" width="900" />

<sub>The VR performance section in Options.</sub>

<details>
<summary><b>See the rest of this section</b></summary>
<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-vr-performance-2.png" alt="The VR performance section in Options (continued)" width="900" />

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-vr-performance-3.png" alt="The VR performance section in Options (continued)" width="900" />

</details>

<br>

---

## `What do I need?`

  1. **SteamVR running**, with a headset connected.
  2. The 🎯 **VR Performance** permission, which MagicChatbox asks for when you enable the integration.

<br>

> [!IMPORTANT]  
> This integration needs the 🎯 **VR Performance** permission. Decline it and the integration switches itself back off. You can grant it later under **Options → Privacy**.

<br>

> [!NOTE]  
> There is nothing to show while you are on desktop. The integration only produces output when a VR session is actually running.

<br>

---

## `Display mode`

- This is the most important setting on the page, because performance stats are only interesting when something is wrong.

- **When to show it** offers a choice between always-on and only-when-it-matters. **Always** is the default.

<br>

> [!TIP]  
> A permanent frame counter eats characters your other integrations need. If your line is crowded, switch this to one of the only-on-trouble modes — the numbers are only interesting when something is wrong anyway.

<br>

---

## `What to show`

  1. **Frame rate** — on by default.
  2. **Headset refresh rate** — what your headset is targeting.
  3. **Frames faked to keep up %** — reprojection. On by default.
  4. **Dropped frames** — frames missed entirely.
  5. **Motion smoothing** — whether motion smoothing is engaging.
  6. **Time the game takes to draw a frame** — VRChat's own GPU time.
  7. **Time SteamVR takes on top** — the compositor's share.
  8. **Time to spare each frame %** — see the warning below.
  9. **Time your PC takes to prepare a frame** — the CPU-side frame time.

<br>

> [!CAUTION]  
> **"Time to spare each frame %" is named backwards.** It reports the percentage of your frame budget that has been **used**, not what is left. **Higher is worse** — around 65% is a healthy session and around 97% means you are on the edge of dropping frames. Read it as "how full the frame is".

<br>

> [!NOTE]  
> That number is still the most predictive one here. Frame rate tells you what already went wrong; this tells you how close you are to it going wrong.

<br>

---

## `When is performance "struggling"?`

- The thresholds that decide when trouble mode triggers are all adjustable.

  1. **Frames faked to keep up, at or above (%)** — default **10**.
  2. **Dropped frames per minute** — default **5**.
  3. **Frame rate below (% of the headset's)** — default **90**.
  4. **Seconds running smoothly before it clears** — default **5**.

<br>

> [!TIP]  
> That last one is what stops the display flickering between normal and expanded every time a world loads something. Raise it if your line is still twitchy, lower it if you want faster reaction.

<br>

---

## `How it is written`

  1. **Use icons instead of words** — saves room.
  2. **Small raised labels** — `ᶠᵖˢ` instead of `FPS`.
  3. **Round the numbers off (no decimals)**.
  4. **What goes between the values** — default ` ¦ `.

<br>

---

## `Status`

- A read-only line at the bottom of the section explains what MagicChatbox can currently see. It distinguishes between VR not running at all, SteamVR not running, and **another OpenXR runtime being active** — for example:

<br>

  > *Active OpenXR runtime: Oculus… launch VRChat through SteamVR instead.*

<br>

> [!IMPORTANT]  
> **Only SteamVR is read.** MagicChatbox gets these numbers from SteamVR's compositor. If VRChat is running through the Oculus runtime, Virtual Desktop's own runtime, or WMR directly, there are no statistics to read — the status line will tell you which runtime it found and what to do about it.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
