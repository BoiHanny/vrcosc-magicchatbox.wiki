> [!NOTE]
> This page is for **MagicChatbox 1.1**, the new Windows app. Looking for the Classic app (0.9.x)? See the [Wiki home](Home).

# Counters Guide

[Home](Home) › [All guides](Guide-Directory) › Avatar and events

> **In short:** A counter keeps a running total of something, like boops, songs or jumps. You make the counter, then connect a **reaction** that adds to it. Show the total in your status, in a reaction line or on the [Scoreboard](Scoreboard-Guide).

| You need | Time | Account |
|---|---|---|
| Nothing but a reaction to do the counting | 3 minutes | None |

![The Counters page](images/app/counters-page.webp)

## Quick start
1. Open the **Counters** tab. It sits next to Reactions, Ideas and Live links.
2. Choose **New**, then **Counter** (or **Make your first counter**).
3. Under **Name** type what you count, for example "Boops". Choose **Save**.
4. Choose **Connect a reaction**, pick what should add to the counter, save the reaction and **turn it on**.
5. Done: the card shows the totals going up. Until then it says "Not counting yet. Connect a reaction, choose what to count, then save and turn that reaction on."

## What you can do with it
Each counter keeps six numbers:

| Number | Meaning |
|---|---|
| Today | Counted since local midnight. |
| This session | Counted since the app started. Not saved. |
| All time | Everything counted. |
| Streak | Consecutive days with at least one. |
| Best day | The best single day so far. |
| On this avatar | The total while wearing that avatar. |

- **Goals**: a goal bar for any of the numbers ([Goals and milestones](#settings-tab-by-tab) below).
- **Milestones**: a banner each time you pass a multiple, such as every 100.
- **Show in status**: puts a total in your status line ([Status and Away](Status-and-Away-Guide)).
- **Copy a number**: paste a total into a status or a reaction line.
- **Scoreboard**: rotate your totals above your head ([Scoreboard](Scoreboard-Guide)).
- **Search, sort and filter** when you have many.
- **Keep the numbers** of a deleted counter and bring them back later.

## Settings, tab by tab

The Counters page has no tabs. The settings live in the counter editor (**New** or **Edit**) and in the menus of the page.

<details>
<summary><b>Counter editor</b>: name, symbol, goal, milestones</summary>

| Setting | What it does | Default |
|---|---|---|
| Name | What the counter is called. Required ("Give this counter a name."). | Empty |
| Symbol · type or pick | An icon for the counter. Optional. | None |
| Goal | A positive whole number, or empty for no goal. | Empty |
| Measured against | The number the goal bar follows: Today, This session, All time, Streak, Best day or On this avatar. | n/a |
| Milestone every | A positive whole number, or empty. A banner shows each time you pass a multiple. | Empty |
| And also at | Extra milestones, comma separated whole numbers, for example 50, 100, 250. | Empty |
| Carry that total over | Appears when a deleted counter had the same name. The total it counted keeps counting from this counter. | n/a |

Save creates the counter. Milestones show a banner on this page: "Milestone reached". For a chatbox message on a milestone, use a reaction (see the recipes).

</details>

<details>
<summary><b>On each counter card</b>: showing a number somewhere</summary>

| Control | What it does |
|---|---|
| Connect a reaction | Pick what should add to the counter. The reaction must be saved and turned on. |
| Show in status | Adds the counter to a status draft ("Added to your status draft"). **Open Status** lets you review and save it. |
| Copy a number | Copies the number you pick. Paste it into a status line or a reaction. |
| More numbers | Shows the other numbers (streak, best day, this avatar). |
| Edit / the menu (...) | Edit, **Start over…** or **Delete counter**. |

</details>

<details>
<summary><b>Find, sort and filter</b></summary>

| Setting | What it does | Default |
|---|---|---|
| Search counters | Find a counter by name. | Empty |
| Sort and filter | Show **All**, **Connected**, **Not connected** or **Has a goal**. Sort ascending or descending by name. **Reset this view** clears it. | All, name ascending |

</details>

<details>
<summary><b>Start over, delete and saved history</b></summary>

| Action | What it does |
|---|---|
| Start over… | Sets the totals back to zero. Your best day and your streak are kept, and the counter stays on the page. |
| Delete counter | Removes the counter from the page. Its numbers stay in history. |
| Saved counter history | Lists deleted counters. **Make a counter from it** uses the total again. **Forget it** removes the numbers for good and cannot be undone. |

</details>

## What gets sent
<details>
<summary>Chatbox text and sharing</summary>

A counter's number reaches the chatbox only where you put it: a status line, a reaction line (a counter total looks like `{app.counter.boops.alltime}`) or the [Scoreboard](Scoreboard-Guide). These go out as chatbox text (`/chatbox/input`) and count toward the 144 character limit ([Chatbox Guide](Chatbox-Guide)). The Scoreboard line shows the current number, for example "37 Jumps".

If some values were held back, the page says "Counter values are not shared". Choose **Retry sharing values**. Counters send no avatar parameters of their own.

</details>

## Recipes

<details>
<summary><b>Count your boops and say the total</b></summary>

1. Make a counter named "Boops".
2. In [Reactions](Reactions-Guide) start from the "Count my boops" starter, or pick the trigger **Somebody boops me**.
3. Add the action **Count something** and choose your counter. Save and turn it on.
4. Add a second reaction with **Say a line** to put the total in the chatbox now and then. Counting and speaking in separate reactions keeps a cooldown from hiding counts (see [Reactions](Reactions-Guide)).

</details>

<details>
<summary><b>Show your jumps above your head</b></summary>

1. Make a counter named "Jumps" and connect the reaction.
2. Open [Scoreboard](Scoreboard-Guide), turn on **Show in chatbox** and add the figure **Jumps · All time**.
3. Jumps only count while **Avatar Link** is on ([Avatar link](Avatar-Link-Guide)).

</details>

<details>
<summary><b>Celebrate every 100th</b></summary>

1. Set **Milestone every** to 100 on the counter.
2. In Reactions choose the trigger **A counter hits a milestone** and the action **Say a line**.
3. Save and turn it on. Each time you pass a multiple of 100, the chatbox cheers.

</details>

<details>
<summary><b>A daily goal</b></summary>

1. Set **Goal** to 20 and **Measured against** to **Today**.
2. The goal bar on the card fills through the day and starts again at midnight.
3. Watch **Streak** to see how many days in a row you hit at least one.

</details>

## Troubleshooting

<details>
<summary><b>Counter stays at 0</b></summary>

Connect a reaction and turn it on.

</details>

<details>
<summary><b>"Goal must be a positive whole number, or left empty." / "Milestone every must be..."</b></summary>

Remove decimals, zero and negative numbers. For **And also at** use "Use positive whole numbers separated by commas, for example 50, 100, 250."

</details>

<details>
<summary><b>"You already have a counter with this name. This will be a second one."</b></summary>

That is allowed. Pick a different name if you want to tell them apart.

</details>

<details>
<summary><b>"Adding a counter to a status line from here is not available yet."</b></summary>

Use **Copy a number** and paste it into the status line.

</details>

<details>
<summary><b>"That could not be completed." or "Close the saved history first."</b></summary>

Try again; nothing was changed. Close the saved history before starting another action.

</details>

<details>
<summary><b>"Counter values are not shared"</b></summary>

Choose **Retry sharing values**.

</details>

## Related
[Scoreboard](Scoreboard-Guide) · [Reactions](Reactions-Guide) · [Live links](Live-Links-Guide) · [Status and Away](Status-and-Away-Guide) · [Avatar link](Avatar-Link-Guide) · [Chatbox Guide](Chatbox-Guide)

---

← [Live Links](Live-Links-Guide)  ·  **[Scoreboard](Scoreboard-Guide) →**
