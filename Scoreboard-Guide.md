> [!NOTE]
> This page is for **MagicChatbox 1.1**, the new Windows app. Looking for the Classic app (0.9.x)? See the [Wiki home](Home).

# Scoreboard Guide

[Home](Home) › [All guides](Guide-Directory) › Avatar and events

> **In short:** The Scoreboard turns your [counter](Counters-Guide) totals, like jumps or boops, into a lineup of figures that people near you read in the chatbox above your head. The lineup rotates a few figures at a time.

| You need | Time | Account |
|---|---|---|
| At least one counter | 3 minutes | None |

![This turn on the Scoreboard](images/app/core-scoreboard-turn.webp)

## Quick start
1. Make a counter first ([Counters](Counters-Guide)). With none you see "No counters yet. Create a counter before adding a row."
2. Open the **Scoreboard** page and turn on **Show in chatbox** (the same as the tile switch).
3. Under **Your lineup**, pick a figure in **Add a counter** and choose **+ Add to lineup**.
4. Under **HOW IT APPEARS** choose **Pinned**, **Rotation** or **Spotlight**.
5. Done: **This turn** shows what people near you can read, for example "37 Jumps".

## What you can do with it
- **Pick figures**: a figure is a counter plus a measure, for example "Jumps · Today" or "Jumps · All time".
- **Write the wording**: change how each figure reads; live values sit in braces.
- **Three ways to appear**: pinned, rotating, or a short spotlight when the number changes.
- **Hide zeroes**: a figure stays out of sight until it has something to show.
- **Reorder** with **Earlier** and **Later**, remove with **Take out** (the counter and total are kept).
- **Tune the rotation**: how many figures per turn, how long a turn lasts, how long a spotlight stays, what goes between figures.
- **Frame it** with a theme: [Themes and Looks](Themes-and-Looks-Guide).

## Settings, tab by tab

The Scoreboard page has no tabs. It has four sections, from top to bottom.

<details>
<summary><b>Show in chatbox and This turn</b></summary>

![Options, Scoreboard](images/app/t-scoreboard.webp)

| Setting | What it does | Default |
|---|---|---|
| Show in chatbox | Shows the lineup above your head in the chatbox. Same as the tile switch. | Off |
| This turn | Read-only. Shows the figures people near you can read right now. "Nothing is showing this turn." means every figure in this turn is hidden. | n/a |

</details>

<details>
<summary><b>Your lineup</b>: figures, wording and how they appear</summary>

![Your lineup](images/app/core-scoreboard-lineup.webp)

| Setting | What it does | Default |
|---|---|---|
| Add a counter | Picks a figure (a counter plus a measure) to add. | First figure not yet in the lineup |
| + Add to lineup | Adds the figure. New figures join the rotation. The lineup holds up to 24 rows. | n/a |
| WHAT IT SAYS | The wording for the figure. Values in braces update live. The wording saves when you leave the field. | The icon, the value and the counter's name |
| Pinned | Stays put. Always visible. | n/a |
| Rotation | Moves in groups, a few figures per turn. | Yes, for a new figure |
| Spotlight | Joins briefly when its number changes. | n/a |
| Hide while this value is zero | Skips the figure while its number is 0. | On |
| Earlier / Later / Take out | Reorder, or remove. A counter and its total stay. | n/a |

If the Scoreboard does not fit next to the rest of your chatbox, later figures wait. A number is never cut in half.

</details>

<details>
<summary><b>Rotation</b>: groups and timing</summary>

Pinned figures stay put, rotation figures move in groups, spotlight figures join briefly when their number changes. The page shows the allowed range under each box; a number outside it asks for a whole number within that range.

| Setting | What it does | Range | Default |
|---|---|---|---|
| Counters per turn | How many rotating figures share a turn. | 1 to 24 | 1 |
| Seconds per turn | How long a turn lasts before the next group. | 3 to 600 | 10 |
| Spotlight seconds | How long a spotlighted figure stays after its number changes. | 1 to 120 | 8 |
| Between figures | The characters printed between two figures on the same turn. | text | ` · ` |

</details>

<details>
<summary><b>Figures that need something else on</b></summary>

Some figures need something else switched on. Jumps only count while **Avatar Link** is on: "Jumps are not counting yet. Turn on Avatar Link and your avatar can count jumps, glow, blush and react to touches." See [Avatar link](Avatar-Link-Guide).

</details>

## What gets sent
<details>
<summary>Chatbox text</summary>

The lineup goes into the chatbox message (`/chatbox/input`) as text. It counts toward the **144 character** and 9 row limit like everything else ([Chatbox Guide](Chatbox-Guide)). The Scoreboard sends no avatar parameters.

</details>

## Recipes

<details>
<summary><b>Pin your favourite number, rotate the rest</b></summary>

1. Add your best figure, for example **Boops · All time**, and set it to **Pinned**.
2. Add two or three others and leave them on **Rotation**.
3. Set **Counters per turn** to 1 so there is always room for the pinned figure.

</details>

<details>
<summary><b>Show a number only once it happens</b></summary>

1. Add the figure and keep **Hide while this value is zero** on.
2. Choose **Spotlight**. It appears when the number changes and goes away again after **Spotlight seconds**.

</details>

<details>
<summary><b>Brag about milestones</b></summary>

1. Set **Milestone every** 100 on the counter ([Counters](Counters-Guide)).
2. Add a reaction ([Reactions](Reactions-Guide)) with the trigger **A counter hits a milestone**.
3. Keep the figure on the Scoreboard so the new total stays visible between cheers.

</details>

<details>
<summary><b>Fit more figures in one line</b></summary>

1. Shorten **WHAT IT SAYS**, for example "37 Jumps" instead of a long sentence.
2. Raise **Counters per turn** to 2 or 3.
3. Pick a compact theme ([Themes and Looks](Themes-and-Looks-Guide)) so it leaves rows free.

</details>

## Troubleshooting

<details>
<summary><b>"No counters defined" or "No counters yet"</b></summary>

Make a counter on the Counters page first.

</details>

<details>
<summary><b>"Every figure is already in the lineup"</b></summary>

Everything is already added. Take one out, or make a new counter.

</details>

<details>
<summary><b>"The lineup is full" / "The lineup can hold up to {n} rows."</b></summary>

Take a figure out before adding another.

</details>

<details>
<summary><b>"Nothing is showing this turn."</b></summary>

Every figure in this turn is hidden, for example by **Hide while this value is zero**.

</details>

<details>
<summary><b>"This figure is no longer reporting" or "Missing counter"</b></summary>

The figure points at a counter or source that is gone. Take it out, or make the counter again.

</details>

<details>
<summary><b>"Waiting for a live value"</b></summary>

The source has not reported yet. Give it a moment.

</details>

<details>
<summary><b>Figures do not show in VRChat</b></summary>

Check **Show in chatbox** and the main **Chatbox** switch are on.

</details>

## Related
[Counters](Counters-Guide) · [Reactions](Reactions-Guide) · [Avatar link](Avatar-Link-Guide) · [Chatbox Guide](Chatbox-Guide) · [Themes and Looks](Themes-and-Looks-Guide)

---

← [Counters](Counters-Guide)  ·  **[Heart Rate](Heart-Rate-Guide) →**
