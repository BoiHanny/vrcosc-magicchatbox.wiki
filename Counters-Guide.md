> [!NOTE]
> This page is for **MagicChatbox 1.1**, the new Windows app. Looking for the Classic app (0.9.x)? See the [Wiki home](Home).

# Counters Guide

Keep a running total of things, like boops, songs or jumps, and show it where you like.

## What it does

A counter keeps a total. You create it, then connect a **reaction** that adds to it. MagicChatbox keeps these numbers for each counter:

| Number | Meaning |
|---|---|
| Today | Counted since local midnight. |
| This session | Counted since the app started. Not saved. |
| All time | Everything counted. |
| Streak | Consecutive days with at least one. |
| Best day | The best single day so far. |
| On this avatar | The total while wearing that avatar. |

![The Counters page](images/app/counters-page.webp)

## Set it up

1. Open the **Counters** tab. It sits next to Reactions, Ideas and Live links.
2. Choose **New**, then **Counter**. Or choose **Make your first counter**.
3. Under **Name**, give it a name, for example "Boops". A symbol is optional (**Symbol · type or pick**).
4. Add a goal if you want one (see below). Choose **Save**.
5. Choose **Connect a reaction**. Pick what should add to the counter. Save the reaction and **turn it on**.
6. Until you do, the card says "Not counting yet. Connect a reaction, choose what to count, then save and turn that reaction on."

### Goals and milestones

All are optional.

- **Goal**: a positive whole number. The goal bar uses the figure you pick under **Measured against** (Today, This session, All time, Streak, Best day or On this avatar).
- **Milestone every**: a banner each time you pass a multiple, such as every 100.
- **And also at**: extra milestones, for example 50, 100, 250.

Milestones show a banner on this page: "Milestone reached". Chatbox messages for a milestone need a reaction.

### Show it somewhere

- **Show in status** adds the counter to a status draft. You see "Added to your status draft". Choose **Open Status** to review and save it. See [Status and Away Guide](Status-and-Away-Guide).
- **Copy a number** copies a number you pick. Paste it into a status line or a reaction.
- Add it to the [Scoreboard](Scoreboard-Guide) to rotate your totals above your head.

## Settings

| Setting | What it does |
|---|---|
| Name | What the counter is called. Required. |
| Symbol | An icon for the counter. |
| Goal | A positive whole number, or empty for no goal. |
| Measured against | Which number the goal bar and milestones follow. |
| Milestone every | A positive whole number, or empty. |
| And also at | Comma-separated whole numbers, for example 50, 100, 250. |
| Carry that total over | Appears when a deleted counter had the same name. The total it counted keeps counting from this counter. |
| Search counters | Find a counter by name. |
| Sort and filter | Show **All**, **Connected**, **Not connected** or **Has a goal**. Sort ascending or descending. **Reset this view** clears it. |
| Start over… | Zeros the totals. Best day and streak are kept. |
| Delete counter | Removes the counter. Its numbers stay in history. |
| Saved counter history | Lists deleted counters. **Make a counter from it** to use the total again, or **Forget it** for good. |

## What gets sent

In the chatbox, a counter's number appears only where you show it: in a status line, in a reaction or in the [Scoreboard](Scoreboard-Guide). Those go out as chatbox text (`/chatbox/input`), so they count toward the 144 character limit. See [Chatbox Guide](Chatbox-Guide).

The Scoreboard line shows the counter's current number, for example "37 Jumps".

If some values were held back, the page says "Counter values are not shared". Choose **Retry sharing values**.

## Tips

- Name counters for what you count, not how: "Boops", not "Counter 1".
- Use **Today** for goals you reset daily, and **All time** for bragging rights.
- A streak counts consecutive days with at least one.
- Search is handy once you have many counters.

## Troubleshooting

| Problem | What to try |
|---|---|
| "Give this counter a name." | Type a name before saving. |
| "Goal must be a positive whole number, or left empty." | Remove decimals, zero and negatives. |
| "Milestone every must be a positive whole number, or left empty." | Same as above. |
| "Use positive whole numbers separated by commas, for example 50, 100, 250." | Check the milestones list. |
| "You already have a counter with this name. This will be a second one." | Fine, but pick a different name if you want to tell them apart. |
| Counter stays at 0 | Connect a reaction and turn it on. |
| "Adding a counter to a status line from here is not available yet." | Use **Copy a number** and paste it into the status line. |
| "That could not be completed." | Try again. Nothing was changed. |
| Cannot open history | "Close the saved history first." |

See also: [Scoreboard Guide](Scoreboard-Guide), [Chatbox Guide](Chatbox-Guide).
