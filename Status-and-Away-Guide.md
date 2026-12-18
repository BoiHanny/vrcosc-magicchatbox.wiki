> [!NOTE]
> This page is for **MagicChatbox 1.1**, the new Windows app. Looking for the Classic app (0.9.x)? See the [Wiki home](Home).

# Status and Away Guide

Show a line about yourself in the chatbox, rotate through a few, and switch to an away message when you stop moving.

## What it does

- **Status** is a line of your own text. Save as many as you like, keep them in **sets**, and let MagicChatbox take turns showing them (**Auto-cycle**).
- A status can include live values from your integrations, such as the song or the time.
- **Away** replaces your status with an away message after you have not touched the keyboard or mouse for a while. It can also follow VRChat's own AFK state.

![A status line showing now](images/app/cx-status.webp)

## Set it up: Status

1. Open the **Status** page.
2. Type in the box that says **Write a new status...** and press **Enter** (or choose **Create**). It goes into the set you are in.
3. Watch the character count. VRChat shows a limited number of characters per message. The count turns amber when the text needs a change.
4. To rotate several statuses, mark each one with the heart so it is **In the rotation** (or use **Add to the rotation**), then turn **Auto-cycle** on.
5. Pick **Playback order** or **Random order** in the toolbar.
6. To make a new set, choose **New set**, name it, and choose how it cycles:
   - **In the rotation**: its statuses take their turn when Auto-cycle is on.
   - **Only rotate this set**: Auto-cycle plays just this set until you choose another.
   - **Not in the rotation**: saved, but skipped by Auto-cycle until you add the set.

A new profile starts with Auto-cycle on and a set called "Start here".

![A set card on the Status page](images/app/ui-status-set-card.webp)

### Working with statuses

- **Showing now** marks the status in the chatbox input. Output is separate. The Chatbox switch decides whether it reaches VRChat.
- **All sets** shows every set at once. It also clears the one-set pin.
- Drag to rearrange. **Move earlier** and **Move later** work only with random order off.
- **Add a value** puts a live value into the text. If a value is **not reporting**, that part is blank, or the whole line is skipped when **Skip statuses with unavailable values** is on.
- **Duplicate**, **Copy**, **Paste**, **Export** and **Import** are there. Import takes `.json` or `.xml` files and adds to the set you are in.
- The **Default** set cannot be renamed or deleted. Deleting another set moves its statuses to Default.
- Deleting a status asks first, and you can undo right after.

### Timing and theme

Each set can have its own timing for animated lines, or use the default from Options, Composer:

| Timing | What happens |
|---|---|
| Use the status time | Each line stays for the status time. The animation runs inside it and is cut short if it does not fit. |
| Follow the status time | Each line stays for the status time. The animation speeds up or slows down to end just before the line goes. |
| Finish the animation, then keep the status time | The animation always plays to the end. The line stays for the status time or longer if the animation needs it. |
| Go to the next when the animation ends | The next line comes as soon as the animation has finished. The status time is only an upper limit. |

The status line can have its own theme. See [Themes and Looks Guide](Themes-and-Looks-Guide). Your layout needs a Status line first. Add it in the Composer.

## Set it up: Away

![The away settings](images/app/core-away-settings.webp)

1. Open the **Away** options.
2. Make sure **Show an away message when I stop moving** is on.
3. Set **Count me as away after** (seconds, 5 to 86400, default 120).
4. Choose your message under **Your away messages**. **The way in use** lists built-in ways such as Classic, Plain, Small caps, Back soon, Dozing off, Touching grass, At the gym, Coffee run and In the shower.
5. Check the example under **With 12 minutes away**.
6. Stop using the keyboard and mouse and wait. Your away message replaces your status.

> [!NOTE]
> Away uses the **AFK Sensor** permission. It detects when you have stopped using the keyboard or mouse. It reads the time of your last input only. No keystrokes or mouse positions are recorded.

### Your own away message

Built-in ways cannot be edited. Choose **Duplicate** to make your own, then change:

- **Call it**: the name.
- **Starts with** and **The text in front**: an icon or text at the start.
- **With the time** and **The message with the time**: the text before the time away.
- **Without the time**: the text when no time is shown.

Type `\n` for a new line. **Save to a file** and **Load from a file** share a way. **Make fancy text** turns plain text into a styled look you can drag into a box.

## Settings: Status

![Options, Away](images/app/set-away.webp)

![Options, Status](images/app/set-status.webp)

These are on the Status options page.

| Setting | What it does |
|---|---|
| Put an icon in front of my status | Shows 💬 before your status. On by default. |
| Use my own icons, a different one each time | Uses an icon from your list instead of 💬. Off by default. |
| Keep changing the icon, even while the status stays the same | Off changes the icon only when a different status comes up. On by default. |
| Change the icon every | Seconds, 0.7 to 30. Default 2. Never faster than the chatbox update. |
| Your icons | Your list, separated by commas. Each icon gets a turn before any repeats. |
| Skip statuses with unavailable values | If a value has no data, use the next eligible status. |
| Take turns showing every status marked 💛 | Auto-cycle. Without it, only the status you picked shows. |
| Pick them in a random order rather than top to bottom | Statuses not shown for a while are more likely next. |
| Move to the next one every | Whole seconds. Default 5. |
| Reset status options… | Restores icon switches, shuffle timing and turn-taking. Your icons, statuses and the Status on/off switch are kept. |

Flowers or other marks around your status come from the Composer theme or effect, not from these icons.

## Settings: Away

| Setting | What it does |
|---|---|
| Show an away message when I stop moving | The main switch. On by default. |
| Go away when VRChat says I am AFK | VRChat counts you AFK when the headset is off, its system menu is open or you press End. You come back when VRChat says so. An away you set yourself stays. MagicChatbox cannot change VRChat's AFK. On by default. |
| When VRChat says I am away | **Keep showing** (default), **Pause the chatbox** or **Show a short away line**. |
| The short away line | Default "💤 AFK". |
| Count keyboard and mouse idle time | Turn off to go by VRChat alone. On by default. |
| Do this while I am in VR too | You may look away in VR if you do not use the keyboard or mouse. Off by default. |
| Count me as away after | Seconds, 5 to 86400. Default 120. |
| Write the h, m and s small, like 12ᵐ | On by default. |
| Say I am away regardless | Shows the away message even while you are active. Resets when MagicChatbox closes. |
| Reset away… | Restores these switches and the timeout. Your ways of saying it are kept. |

## What gets sent

- **Status:** one chatbox line (`/chatbox/input`), with the icon in front if you chose one. It counts toward the 144 character limit. See [Chatbox Guide](Chatbox-Guide).
- **Away:** your away message goes into the chatbox instead of your status. With the time, it reads like "ᶜᵘʳʳᵉⁿᵗˡʸ AFK ᶠᵒʳ 12ᵐ" (the Classic way).
- No avatar parameters are sent by Status or Away.

## Tips

- Use sets for moods: one for chill, one for events.
- Keep statuses short so other lanes have room.
- Turn on **Say I am away regardless** to test your away message without waiting.
- If your away message never shows, check that the Chatbox switch is on.

## Troubleshooting

| Problem | What to try |
|---|---|
| Status does not change | Check **Auto-cycle** is on and more than one status is in the rotation. |
| A status is skipped | It may use a value that is not reporting. Turn off Skip statuses with unavailable values, or fix the source. |
| "Your layout has no Status line yet." | Add the Status line in the Composer first. |
| "The action could not be completed. Your text was kept." | Try again. Your text stays in the box. |
| "The saved library is full." | Delete statuses or sets you no longer need. |
| Away does not start | Check the timeout, that the AFK Sensor permission is allowed, and that Count keyboard and mouse idle time is on. |
| Away starts while you play in VR | Away only counts keyboard and mouse. Leave Do this while I am in VR too off, or lengthen the timeout. |
| Away never ends | Move the mouse or press a key. If you set it yourself with Say I am away regardless, turn that off. |

See also: [Chatbox Guide](Chatbox-Guide), [Counters Guide](Counters-Guide).
