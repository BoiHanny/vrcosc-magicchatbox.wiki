# Live Links

[Home](Home) › [All guides](Guide-Directory) › Avatar and events

> **In short:** A live link keeps one value following another for as long as it is on: your voice level drives an avatar glow, your heart rate drives a blush, "OBS is recording" drives a red light. You pick what to watch, what to change and how it moves. Nothing is sent as text.

| You need | Time | Account |
|---|---|---|
| [Avatar access](Avatar-Link-Guide) allowed (for links that change your avatar), and an avatar with a parameter to drive | 3 minutes | None |

![The Live links library](images/app/livelinks-library.webp)

## Quick start
1. Open **Reactions**, then the **Live links** tab.
2. Press **New** (**New live link**), or **Browse examples** and pick a recipe such as **Glow when I talk**.
3. **Watch**: choose the source (or press **Find by triggering** and move something). Press **Next: choose output**.
4. **Change**: choose the avatar parameter or setting that should follow. Press **Next: shape response**.
5. **How it moves**: set the range and speed (**Preview** sends nothing to your avatar). Press **Next: optional checks**, then **Skip**.
6. Name it ("Name your live link") and press **Save link**. **Turn on after saving** is on by default.
7. Done: the row shows **Running** with a live "would send" bar. If it says "Waiting for the avatar", wear an avatar that has that parameter.

> **Tip:** Want something to happen once, like a chat message? Use a [reaction](Reactions-Guide). A live link keeps updating; a reaction acts when something happens.

## What you can do with it
- **Glow when you talk**: mic level to a 0 to 1 parameter.
- **Blush with your heart rate**: a bpm range to 0 to 1, slow and smooth ([Heart rate](Heart-Rate-Guide)).
- **Wag when you move**: your movement speed to a parameter.
- **Switch things on and off**: on while music plays, on while OBS records.
- **Shape the response**: a graph with ease-in, ease-out, steps, a dead zone and a flip (step 3, **How it moves**).
- **Learn the range**: **Learn range** watches five seconds so you do not guess numbers.
- **Drive an app setting**, not only an avatar parameter.
- **Stay safe**: a link that would feed itself is refused, and one parameter can only be driven by one link.
- **Pause everything**: **Pause all** in the library.

## Settings, tab by tab

Live links have no Options tabs. The editor has five steps, so each step gets a fold, followed by the library.

<details>
<summary><b>1. Watch</b>: choose the value to follow</summary>

| Setting | What it does | Default |
|---|---|---|
| **Choose what to watch** | The source value, only read, never changed: your voice level, heart rate, movement speed, whether music is playing, whether OBS is recording and more. | Not chosen yet |
| **Find by triggering** | Move something (or speak, or play music) and MagicChatbox picks the value that changed. | - |
| **Choose another value** | Swap the source without losing the rest. | - |

</details>

<details>
<summary><b>2. Change</b>: choose the output</summary>

| Setting | What it does | Default |
|---|---|---|
| **Choose what to change** | The avatar parameter, or one of the app's own settings, that follows your source. | Not chosen yet |
| **Only on this avatar** | Wear an avatar in VRChat first to limit the link to that avatar. | Any avatar |

Values that go to your avatar are sent over OSC; see What gets sent below. A target you pick must be one that can be driven ("This cannot be driven" otherwise).

</details>

<details>
<summary><b>3. How it moves</b>: range, curve, speed, steps, switch</summary>

![How a live link responds](images/app/livelinks-how-it-moves.webp)

The **How it responds** graph shows what the target does for each source value. Drag the dots, or use the arrow keys. A bar for **Value being watched** and one for **Value it would send** show the live result. **Preview** moves a pretend value and sends nothing.

| Setting | What it does | Default |
|---|---|---|
| **Move smoothly** / **Switch on and off** | Two modes: a smooth follow for numbers, or a switch for on/off targets. | Move smoothly |
| **Quick starts** | **Voice → 0–1**, **Voice → brightness** (maps quiet-to-loud onto 0.2 to 1), **Smooth animation**, **Stepped values** (5 steps, small dead zone), **Invert**. | None |
| **Range**: **Minimum**, **Maximum** | The part of the source you care about. Minimum must be lower than maximum ("use 0 to 1 instead of 1 to 0"). | From the recipe |
| **Learn range** | Watches for five seconds. Move the source from its lowest to its highest level. Only the source range changes. | - |
| **Exact values** | Type the watched and target numbers if you know them. | Collapsed |
| **Motion shape** | **Straight**, **Slow start**, **Slow end**, **Slow at both ends**, plus **Curve strength**. | Straight |
| **Speed** | **Instant**, **Soft**, **Slow**, or **Your own speed** with **Your own glide time** (seconds). | Per recipe |
| **Flip it** | Mirrors the result: the highest watched value gives the lowest change. | Off |
| **Number of steps** | Cuts the move into a staircase (**Fewer steps** / **More steps**, **Smooth** = no steps). | Smooth |
| **Ignore tiny changes** | A dead zone so jitter does not send. | Off |
| **Switch on at** | Threshold for an on/off target. | - |
| **On while it is** | **Above** or **Below** the threshold. | Above |
| **When the link pauses** | **Go back to rest** puts the target at its rest value ("Put back what it was"). **Keep the last value** leaves it where the link last put it. | Go back to rest |

</details>

<details>
<summary><b>4. Only if</b> (optional): pause the link in some situations</summary>

| Setting | What it does | Default |
|---|---|---|
| **Add a check** | Pick a value, a **Comparison** and a **Number** to compare with. The link only runs while the checks match. | No checks |
| **All** / **Any** | How several checks join. | All |
| **Skip** | No checks: the link keeps updating while it is on and its source is available. | - |

</details>

<details>
<summary><b>5. Review</b>: name and save</summary>

| Setting | What it does | Default |
|---|---|---|
| **Live link name** ("Name your live link") | The name in the list. | "Source → Target" |
| **Turn on after saving** | Saves it running. Clear it to save it switched off, then turn it on from the list. | On |
| **Save link** | Saves. A link that would loop is saved switched off. | - |

</details>

<details>
<summary><b>The library</b>: status, tools and privacy</summary>

![Picking a recipe](images/app/livelinks-recipes.webp)

Each row shows what the link watches, what it changes, a live "would send" bar and a status:

| Status | Meaning |
|---|---|
| **Running** | The link is sending. |
| **Starting** | Just switched on. |
| **Paused** | Its checks say wait. |
| **Waiting for a reading** | Start the source it watches. |
| **Waiting for the avatar** | Wear an avatar that has this parameter. |
| **Needs your OK** | Open Privacy settings and allow it. **Fix it** goes there. |
| **Avatar access is off** | Links that change your avatar wait until it is on. |
| **Another link already drives this** | Switch one of the two off. |
| **Switched off because it fed itself** | Change what it watches or drives, then switch it on. |

| Library tool | What it does |
|---|---|
| **Allow avatar access** (banner) | Lets links that change your avatar run. |
| **Search live links...**, **Filter**, **Arrange** | Find links. Group by (for example avatar, state, heart rate) and sort by **My order**, name, **Needs attention first**, **Works on this avatar first**, **On first**. Move arrows work only in **My order** with nothing filtered. |
| **Pause all** | Pauses every live link. |
| **Duplicate**, **Delete live link** | A duplicate is saved switched off. Delete shows **Undo**. |
| **Expand all** / **Collapse all** | For grouped lists. |

The link checks its source about 30 times a second. Links that write app settings go more gently: numbers at most every 250 ms, switches at most every second, switching a whole integration at most every 2 seconds.

</details>

### Recipes (quick starts)

Pick one from **Browse examples**. You still choose which avatar control it changes.

| Recipe | What it follows | Example range |
|---|---|---|
| **Glow when I talk** | Your mic level | Quiet to loud becomes 0 to 1 |
| **Blush with my heart rate** | Your live heart rate | 70 to 150 bpm becomes 0 to 1, slow |
| **Wag when I move** | How fast you move | 0 to 4 becomes 0 to 1 |
| **On while music plays** | Whether something is playing | On while playing, off when it stops |
| **On while OBS records** | Whether OBS is recording | On while recording, off when it stops |

## What gets sent
<details>
<summary>Avatar parameters and nothing else</summary>

When the target is an avatar parameter, values go to your avatar over OSC at `/avatar/parameters/<name>`:

| Parameter type | What is sent |
|---|---|
| On/off | On when the value is 0.5 or higher |
| Whole number | Rounded, kept between 0 and 255 |
| Decimal | Kept between -1 and 1 |

- Text values and readings that are not a finite number are skipped.
- A link only sends while avatar access is allowed. The same parameter can be driven by only one link at a time.
- Parameters you renamed (or turned off) under [Avatar access](Avatar-Link-Guide) use the name you gave them.
- Nothing goes to the chatbox from a live link, and the editor preview sends nothing to the avatar.

</details>

## Recipes

<details>
<summary><b>A mic-reactive glow that is actually visible</b></summary>

1. [Allow avatar access](Avatar-Link-Guide) and wear an avatar with a glow parameter.
2. **New live link** > **Glow when I talk** > **Open**, then choose your glow parameter.
3. In **How it moves** press **Voice → brightness**, then **Learn range** and talk loudly for five seconds. Voice levels are small, so a learned range of about 0 to 0.05 gives a much bigger glow than 0 to 1.
4. Pick **Soft** speed so it does not flicker. Save.

</details>

<details>
<summary><b>A calm heart-rate blush</b></summary>

1. Connect your sensor ([Heart rate](Heart-Rate-Guide)).
2. **Blush with my heart rate** > choose the blush parameter. The 70 to 150 bpm range is already filled in.
3. Keep speed **Slow** so the avatar does not twitch with every beat. Save.

</details>

<details>
<summary><b>A recording light that also announces itself</b></summary>

1. Connect OBS ([OBS](OBS-Guide)).
2. Live link: **On while OBS records** > your REC parameter. It switches on while recording.
3. Reaction: **Ideas** > **Say that I am live while I stream**, so the chatbox says it once when you go live. See [Reactions](Reactions-Guide).

</details>

<details>
<summary><b>A music toggle that dims when music stops</b></summary>

1. **On while music plays** > choose a toggle or brightness parameter.
2. Under **When the link pauses** keep **Go back to rest** so the parameter returns to its resting value when the source goes quiet.
3. Want a message when a song starts as well? Add the reaction **Say what is playing when the song changes**.

</details>

## Troubleshooting

<details>
<summary><b>"Waiting for the avatar"</b></summary>

Wear an avatar in VRChat that has the target parameter.

</details>

<details>
<summary><b>"Waiting for a reading"</b></summary>

Start the source: turn on the integration, speak, play music.

</details>

<details>
<summary><b>"Avatar access is off"</b></summary>

Turn on [Avatar access](Avatar-Link-Guide) (press **Allow avatar access** in the banner).

</details>

<details>
<summary><b>"Needs your OK"</b></summary>

Allow it in Privacy (press **Fix it**).

</details>

<details>
<summary><b>"Something else took this over" or "Another link already drives this"</b></summary>

Switch this link off and on again, or switch off the other link that drives the same parameter.

</details>

<details>
<summary><b>"This cannot be driven"</b></summary>

Pick a different parameter to drive.

</details>

<details>
<summary><b>"Minimum must be lower than maximum"</b></summary>

Use 0 to 1 instead of 1 to 0, and use **Flip it** to reverse.

</details>

## Related
[Reactions](Reactions-Guide) · [Avatar link](Avatar-Link-Guide) · [Heart rate](Heart-Rate-Guide) · [OBS](OBS-Guide) · [Counters](Counters-Guide)

---

← [Reactions](Reactions-Guide)  ·  **[Counters](Counters-Guide) →**
