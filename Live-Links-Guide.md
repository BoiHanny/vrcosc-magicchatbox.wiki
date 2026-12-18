# Live Links Guide

A live link keeps one value following another, such as an avatar light that glows as your voice gets louder.

> [!NOTE]
> This page is for **MagicChatbox 1.1**. A [reaction](Reactions-Guide) acts when something happens. A live link keeps updating for as long as it is on. Live links that change your avatar need [avatar access](Avatar-Link-Guide).

---

## What it does

Every live link has a **source** (the value it follows) and a **target** (the value it changes). While the link is on and the source is reporting, MagicChatbox maps the source reading onto the target and sends it.

- **Source** ("Value you watch"): a live value, such as your voice level, your heart rate, whether music is playing or whether OBS is recording. It is only read, never changed.
- **Target** ("Value it changes"): an avatar parameter, or one of the app's own settings.
- **Shape**: the range, the speed and any steps or threshold in between.

![The Live links library](images/app/livelinks-library.webp)

The library lists every link with what it watches, what it changes, a live "would send" value and a status:

| Status | Meaning |
|---|---|
| Running | The link is sending. |
| Starting | Just switched on. |
| Paused | Its checks say wait. |
| Waiting for a reading | Start the source it watches. |
| Waiting for the avatar | Wear an avatar that has this parameter. |
| Needs your OK | Open Privacy settings and allow it. |
| Avatar access is off | Links that work on your avatar wait until it is on. |
| Another link already drives this | Switch one of the two off. |
| Switched off because it fed itself | Change what it watches or drives, then switch it on. |

A link that would feed itself (watching a value that it also changes) is refused, so loops cannot run away.

---

## Set it up

1. Open **Live links** and press **New live link**, or **Browse examples** and pick a recipe.
2. **Step 1, Watch.** Choose the source. Press **Find by triggering** to move something and let MagicChatbox pick the value. Then **Next: choose output**.
3. **Step 2, Change.** Choose the output control: the avatar parameter or setting that follows your source. Then **Next: shape response**.
4. **Step 3, How it moves.** Set the watched range, the target range and the motion (see below). Use **Preview** to move a pretend value; nothing is sent to the avatar. Then **Next: optional checks**.
5. **Step 4, Only if** (optional). Add checks if the link should pause in some situations. With no checks it keeps updating while it is on and its source is available. **Skip** if you do not need any.
6. **Step 5, Review.** Name your link ("Name your live link") and press **Save link**.

"Turn on after saving" is on by default. Clear it to save the link switched off, then turn it on from the list.

![Picking a recipe](images/app/livelinks-recipes.webp)

---

## Recipes

Quick starts that open the editor with sensible numbers filled in. You still choose which avatar control it changes.

| Recipe | What it follows | Example range |
|---|---|---|
| **Glow when I talk** | Your mic level | Quiet to loud becomes 0 to 1 |
| **Blush with my heart rate** | Your live heart rate | 70 to 150 bpm becomes 0 to 1, slow |
| **Wag when I move** | How fast you move | 0 to 4 becomes 0 to 1 |
| **On while music plays** | Whether something is playing | Switches on while playing, off when it stops |
| **On while OBS records** | Whether OBS is recording | Switches on while recording, off when it stops |

Motion presets you can start from: **Voice → 0–1**, **Voice → brightness** (maps a quiet-to-loud voice onto 0.2 to 1), **Smooth animation**, **Stepped values** (5 steps and a small dead zone) and **Invert**.

---

## How values move

![How a live link responds](images/app/livelinks-how-it-moves.webp)

The graph "How it responds" shows what the target does for each source value. Drag the dots on the graph or use the arrow keys.

| Control | What it does |
|---|---|
| **Range** (**Minimum**, **Maximum**) | The part of the source you care about. **Learn range** watches for five seconds: move the source from its lowest to its highest level. The minimum must be lower than the maximum. |
| **Exact values** | Type the numbers if you know them. |
| **Motion shape** | **Straight**, **Slow start**, **Slow end**, **Slow at both ends**; **Curve strength**. |
| **Move smoothly** | **Instant**, **Soft**, **Slow**, or **Your own speed** / **Your own glide time** (seconds). |
| **Flip it** | Reverses the direction. |
| **Number of steps** | Cuts the move into steps, like a staircase. |
| **Ignore tiny changes** | A dead zone so jitter does not send. |
| **Switch on and off** | For on/off targets. **Switch on at** a threshold; **On while it is** Above or Below it. |
| **When the link pauses** | **Go back to rest** returns the target to its rest value. **Keep the last value** leaves it where the link last put it. |

The link checks its source about 30 times a second. Targets that are app settings are written more gently: numbers at most every 250 ms, switches at most every second, and switching a whole integration at most every 2 seconds.

---

## Avatar parameters

When the target is an avatar parameter, values go to your avatar over OSC at `/avatar/parameters/<name>`:

| Parameter type | What is sent |
|---|---|
| On/off | On when the value is 0.5 or higher |
| Whole number | Rounded, kept between 0 and 255 |
| Decimal | Kept between -1 and 1 |

Text values and readings that are not a finite number are skipped. A link only sends while avatar access is allowed. The same parameter can be changed by only one link at a time.

Parameters you rename (or turn off) under [Avatar access](Avatar-Link-Guide) use the name you gave them.

---

## Settings

Live links have no page of their own settings. They use these:

| Setting | What it does |
|---|---|
| **Allow avatar access** (library banner) | Needed for links that change your avatar. |
| [Avatar access](Avatar-Link-Guide) options | What MagicChatbox may read and write. |
| Privacy | A link that changes an app setting may show **Needs your OK**. Allow it in Privacy. |
| **Pause all** | Pauses every live link. |
| Library tools | **Group live links by**, **Sort live links by**, **My order**, search, **Duplicate**, **Delete live link** (with **Undo**). |

---

## What gets sent

- Avatar parameter writes on `/avatar/parameters/<name>`, as described above. Nobody sees these as text.
- Nothing goes to the chatbox from a live link.
- The preview in the editor sends nothing to the avatar.

---

## Tips

- Use **Learn range** instead of guessing numbers: move the source from lowest to highest while it watches.
- A voice level is small. The built-in voice range of 0 to 0.05 (see **Voice → brightness**) gives a much bigger glow than 0 to 1.
- Use **Soft** or **Slow** smoothing on heart rate so the avatar does not twitch.
- For a switch, use **Switch on and off** with a threshold rather than a range.
- Want something to happen once, such as a message? Use a [reaction](Reactions-Guide).

---

## Troubleshooting

| Problem | Try |
|---|---|
| "Waiting for the avatar" | Wear an avatar in VRChat that has the target parameter. |
| "Waiting for a reading" | Start the source (turn on the integration, speak, play music). |
| "Avatar access is off" | Turn on [Avatar access](Avatar-Link-Guide). |
| "Needs your OK" | Allow it in Privacy. |
| "Something else took this over" | Switch this link off and on again. |
| "This cannot be driven" | Pick a different parameter to drive. |
| Link refused: "Minimum must be lower than maximum" | Use 0 to 1 instead of 1 to 0, and use **Flip it** to reverse. |
