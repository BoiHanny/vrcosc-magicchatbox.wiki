> [!NOTE]
> This page is for **MagicChatbox 1.1**, the new Windows app. Looking for the Classic app (0.9.x)? See the [Wiki home](Home).

# Themes and Looks Guide

Dress up your chatbox with a frame, decorations and effects, without changing what it shows.

## What it does

A **theme** is a frame (top, bottom and sides) plus its effects. It only holds the look. Your integrations, their order and what is switched on stay exactly as they are.

A theme can apply to:

- the **Whole message**,
- **Status only**, or
- **One item** (a single lane on the timeline).

![Cozy Garden theme](images/app/theme-cozy-garden.webp)

## Set it up

1. Open the **Composer**.
2. Click **Theme** in the top bar. This opens the theme gallery.
3. Under **Use a theme for**, choose **Whole message**, **Status only** or **One item**. (For One item, select an item on the timeline first.)
4. Click a theme under **Built-in** or **Yours** to use it. The one you are using is marked **In use**.
5. Look at the result. If you do not like it, use Undo. **What you had before** brings back your earlier look.

> [!TIP]
> Themes use up room. **Roomy** themes leave fewer rows for your words and **compact** themes use fewer. Check the size line in the Composer after you apply one.

## The built-in themes

| Theme | What it does |
|---|---|
| Default | No border and no effects. Centred. |
| Cozy Garden | A flower border, a "✿ ... ❀" header on your status and a Sparkle effect on it. |
| Marquee Bar | No border. Lights chase down the left and right sides. |
| Neon Card | A rounded box with a title, "★ ... ★" around your status, a dashed divider and a Shimmer effect on the status. |
| Now Playing | A double border and a "♫ now playing" header over Spotify and media link lines. |
| Quiet | No border, no effects. Left aligned. |
| Retro Blocks | A blocks border, a block-bar divider under your status, Pulse on the status and Shimmer on other lines. |
| Starfield | No border. Rolling stars along the top and bottom. |
| Terminal | A heavy border, left aligned, a "▌" header on your status and a Typewriter effect on it. |

![Default](images/app/theme-default.webp) ![Marquee Bar](images/app/theme-marquee-bar.webp) ![Neon Card](images/app/theme-neon-card.webp)

![Now Playing](images/app/theme-now-playing.webp) ![Quiet](images/app/theme-quiet.webp) ![Retro Blocks](images/app/theme-retro-blocks.webp)

![Starfield](images/app/theme-starfield.webp) ![Terminal](images/app/theme-terminal.webp)

## Make your own

1. In the gallery, choose **+ Make your own**. Or open a theme and choose **Edit a copy**. The original stays as it is. Built-in themes are always edited as a copy.
2. Name it in **Theme name**.
3. Work through the three steps in the theme editor:
   1. **Border**: pick a border. **Box**, **Round**, **Heavy** and **Double** can carry a **Title in the top edge**. **More borders** has more.
   2. **Decorations**: add parts at the top (**+ Above**), bottom (**+ Below**) or sides, or on the first item.
   3. **Effects**: choose an effect for your Status line and for the other lines.
4. Choose **Save** to keep it in **Yours**. **Save and use** also applies it where you opened the editor. **Revert** undoes your edits since you opened it. **Close** leaves without saving.

Already happy with how your layout looks? Choose **Save current look as theme**. It keeps the frame, the theme parts and the effects, and gives it your name.

### Decorations

Pick from **Line**, **Running text**, **Stars** and **Text**. You can also add a **Glyph row**, **Bars**, **Rolling stars**, **Scroll text**, a **Chase** or a **Spacer**. For each decoration you can set:

- **Align**: Left, Centre, Spread, Right, or Like the frame.
- **Direction** for moving parts: Up, Down, Left, Right.
- **At the end**: Loop, Once or Back and forth.
- **Speed (cells per step)**.
- **Drop this first when the message is full**.

A theme has a limited number of parts, and a layout also has a limit. If you reach it you see "A layout keeps at most {n} theme parts. Remove one first." Remove a part to make room.

### Effects

**No effect**, **Blink**, **Chase**, **Pulse**, **Roll**, **Scroll text**, **Shimmer**, **Sparkle** and **Typewriter**. **Suggested effects** are used only where you picked none yourself. An effect you chose on an item always stays.

### Share a theme

**Export** saves a theme as a file. **Import** loads one. Files must be smaller than 64 KB. A theme from a newer version is shown but cannot be edited.

If a theme wants to show live values from your integrations, MagicChatbox asks first ("This theme shows live values"). Choose **Allow**, or **Remove those chips**. Nothing is added until you choose.

## Settings

| Setting | What it does |
|---|---|
| Use a theme for | Whole message, Status only or One item. |
| Built-in / Yours | Where themes live. Click one to use it. In **Yours**, **Edit** opens it and **Delete** removes it. **Undo delete** brings it back. |
| Theme name | The name you give your own theme. |
| Border | The frame. |
| Marks around it | A mark before or after the first item. |
| Width | How wide the frame is. |
| Same-width box | Keeps the frame the same width so it does not wobble. |
| Own theme (on a lane) | Give one lane its own theme. **None (the message's)** uses the whole-message theme. |
| Remove theme | Takes the theme off. |

## What gets sent

A theme is only text. Its parts are written into the same chatbox message as everything else, so they count toward the **144 character** and **9 row** limit. See [Chatbox Guide](Chatbox-Guide). No avatar parameters are sent.

## Tips

- Try a built-in theme first, then use **Edit a copy**.
- If the message gets too long, parts you marked **Drop this first when the message is full** go before your content.
- Default and Quiet add no border and no parts, so they use the least space.
- Status lines can have a theme of their own. See [Status and Away Guide](Status-and-Away-Guide).

## Troubleshooting

| Problem | What to try |
|---|---|
| "Custom look: this layout has its own border, headers or effects and no theme." | Pick a theme to replace them, or save the look as a theme first. |
| "Nothing applied: there is no lane for that scope." | Add the lane first, or pick a different scope. |
| "Status is not in your message yet." | Add the Status line in the Composer first. |
| "Select an item on the timeline first." | Select a lane, then choose One item. |
| A theme file will not import | The editor explains why: not a theme file, too large, a part has no text, or it was made by a newer version. |
| Parts of my theme disappear | The message was full and they were dropped. Open **Fits** in the Composer to see what was left out. |
| Theme is too tall | Pick a compact one or remove a part. |

See also: [Chatbox Guide](Chatbox-Guide).
