> [!NOTE]
> This page is for **MagicChatbox 1.1**, the new Windows app. Looking for the Classic app (0.9.x)? See the [Wiki home](Home).

# Scoreboard Guide

Show your counter totals, like jumps or boops, in the chatbox above your head.

## What it does

The Scoreboard is a **lineup** of figures taken from your [counters](Counters-Guide). Each figure is one number, such as "Jumps, all time". People near you can read the lineup in the chatbox above your head.

The lineup rotates. Each turn shows a few figures, then the next turn shows the next ones.

![This turn on the Scoreboard](images/app/core-scoreboard-turn.webp)

## Set it up

1. Make at least one counter first. See [Counters Guide](Counters-Guide). With none you see "No counters yet. Create a counter before adding a row."
2. Open the **Scoreboard** page.
3. Turn on **Show in chatbox**. It does the same as the tile switch.
4. Under **Your lineup**, pick a counter in **Add a counter** and choose **+ Add to lineup**.
5. Under **WHAT IT SAYS**, edit the wording. Values in braces update live. The wording saves when you leave the field.
6. Under **HOW IT APPEARS**, choose **Pinned**, **Rotation** or **Spotlight**.
7. Use **Earlier** and **Later** to reorder. **Take out** removes a figure. Its counter and total are kept.

![Your lineup](images/app/core-scoreboard-lineup.webp)

> [!NOTE]
> Some figures need something else switched on. For example, jumps only count when **Avatar Link** is on: "Jumps are not counting yet. Turn on Avatar Link and your avatar can count jumps, glow, blush and react to touches." You can switch it off any time.

## How figures appear

| Style | What it does |
|---|---|
| Pinned | Stays put. Always visible. |
| Rotation | Moves in groups, a few figures per turn. |
| Spotlight | Joins briefly when its number changes ("just after it changes"). |

New figures join the rotation. Pin one to keep it visible.

**Hide while this value is zero** hides a figure until it has something to show.

If the Scoreboard does not fit next to the rest of your chatbox, later figures wait. A number is never cut in half.

## Settings

![Options, Scoreboard](images/app/set-scoreboard.webp)

| Setting | What it does |
|---|---|
| Show in chatbox | Shows the lineup in your chatbox. Same as the tile switch. |
| Add a counter / Choose a figure | Picks what to add. A figure is a counter plus a measure, for example "Jumps · Today". |
| + Add to lineup | Adds the figure. |
| WHAT IT SAYS | The wording for the figure. Braces hold live values. |
| Pinned / Rotation / Spotlight | How the figure appears. |
| Hide while this value is zero | Skip it while its number is 0. |
| Counters per turn | How many figures share a turn. |
| Seconds per turn | How long a turn lasts. |
| Spotlight seconds | Timing for spotlight figures. |
| Between figures | The characters printed between two figures on the same turn. |
| Earlier / Later / Take out | Reorder or remove. |

The page shows the allowed range next to each number box. If you type a number outside it you are asked for a whole number within that range.

## What gets sent

The lineup goes into the chatbox message (`/chatbox/input`) as text. It counts toward the **144 character** limit like everything else. See [Chatbox Guide](Chatbox-Guide). No avatar parameters are sent by the Scoreboard.

## Tips

- Pin your favourite number. Let the rest rotate.
- Use Hide while this value is zero for things you only want to show once they happen.
- Keep wording short so more figures fit in a turn.
- A theme can frame it. See [Themes and Looks Guide](Themes-and-Looks-Guide).

## Troubleshooting

| Problem | What to try |
|---|---|
| "No counters defined" | Make a counter in the Counters page first. |
| "Every figure is already in the lineup" | Everything is already added. Take one out, or make a new counter. |
| "The lineup is full" / "The lineup can hold up to {n} rows." | Take a figure out before adding another. |
| "Nothing is showing this turn." | Every figure in this turn is hidden, for example by Hide while this value is zero. |
| "This figure is no longer reporting" or "Missing counter" | The figure points at a counter or source that is gone. Take it out, or make the counter again. |
| "Waiting for a live value" | The source has not reported yet. |
| Figures do not show in VRChat | Check **Show in chatbox** and the main Chatbox switch are on. |

See also: [Counters Guide](Counters-Guide), [Chatbox Guide](Chatbox-Guide).
