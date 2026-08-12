# **VR Performance**
## Show how your headset is actually running — frames, reprojection and timing.

**VR Performance** reads live compositor statistics from SteamVR and reports whether your session is running cleanly. It is the integration that answers "is it me or is this world just heavy?" without taking the headset off.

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

  1. **Always** — show the stats the whole time.
  2. **Only when frames drop** — stay silent until performance degrades, then appear.
  3. **Compact, expand on trouble** — show a small summary normally and expand to the full detail when something goes wrong. This is the default.

<br>

> [!TIP]  
> The default exists because a permanent frame counter eats characters that your other integrations need. Leave it on **Compact, expand on trouble** unless you are actively debugging.

<br>

---

## `What to show`

  1. **FPS** — current frame rate. On by default.
  2. **Reprojection** — the percentage of frames being reprojected. On by default.
  3. **Target Hz** — your headset's refresh target.
  4. **Dropped frames** — frames missed entirely.
  5. **Motion smoothing** — whether motion smoothing is engaging.
  6. **App GPU ms** — how long your application takes per frame on the GPU.
  7. **Compositor GPU ms** — how long the compositor takes.
  8. **Headroom** — how much GPU time is left before frames start dropping.
  9. **CPU timing** — the CPU-side frame time.

<br>

> [!NOTE]  
> **Headroom** is the most predictive of these. FPS tells you what already happened; headroom tells you how close you are to it happening.

<br>

---

## `When is performance "degraded"?`

- The thresholds that decide when trouble mode triggers are all adjustable.

  1. **Reprojection percent** — reprojection above this counts as degraded. Default **10%**.
  2. **Dropped per minute** — dropped frames per minute above this counts as degraded. Default **5**.
  3. **FPS percent of target** — frame rate below this share of your target counts as degraded. Default **90%**.
  4. **Hysteresis** — how many seconds the state must hold before the display switches. Default **5 seconds**.

<br>

> [!TIP]  
> Hysteresis is what stops the display flickering between normal and expanded every time a world loads something. Raise it if your line is still twitchy, lower it if you want faster reaction.

<br>

---

## `Formatting`

  1. **Use emojis** — replace labels with emoji to save room. On by default.
  2. **Superscript units** — render units small. On by default.
  3. **Remove number trailing** — drop trailing decimals.
  4. **Stats separator** — sits between values. Default ` ¦ `.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
