> [!NOTE]
> This page is for the **Classic app (0.9.x)**. Using MagicChatbox 1.1? See the [new app guides](Home).

# **Music Display** — MediaLink
## Show whatever is playing on your PC, from any app that reports to Windows.

**MediaLink** reads the Windows media session, so it shows your current track no matter which app is playing it — no account, no API key, no login. If a program tells Windows what it is playing, MagicChatbox can display it.

<img alt="Music display in the chatbox" src="https://github.com/user-attachments/assets/2bdb7aaa-a1c4-482f-bae1-fdc8ab36d071" />

<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-medialink.png" alt="The MediaLink section in Options" width="900" />

<sub>The MediaLink section in Options.</sub>

<details>
<summary><b>See the rest of this section</b></summary>
<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-medialink-2.png" alt="The MediaLink section in Options (continued)" width="900" />

</details>

<br>

---

## `What do I need?`

- Only the app itself. There is no account to connect.

  1. Enable **MediaLink** on the **Integrations** tab.
  2. Approve the 🎵 **Media Session** permission when MagicChatbox asks for it.
  3. Play something.

<br>

> [!IMPORTANT]  
> MediaLink needs the 🎵 **Media Session** permission to read what Windows is playing. If you decline it, the integration switches itself back off. You can grant it later under **Options → Privacy**.

<br>

---

## `Which apps work with it?`

- Anything that registers with the Windows media session, which covers most players and every mainstream browser.

  1. Spotify (desktop and web)
  2. YouTube and general browser audio
  3. Apple Music web
  4. iTunes
  5. SoundCloud web
  6. Most other desktop media players

<br>

<img alt="Supported media applications" src="https://github.com/user-attachments/assets/f6870361-6f91-44bd-9e88-db6944228c1c" />

<br>

> [!NOTE]  
> If you use Spotify specifically, you can run the dedicated [Spotify integration](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Spotify) alongside this one. The setting that decides which of the two owns the line lives on the **Spotify** page, under *When Spotify and Media link are both on* — not here.

<br>

---

## `The basics`

  1. **Show a music icon in front** — a small icon before the track.
  2. **Swap it for a pause icon while the music is paused** — only offered when the icon above is off.

<br>

---

## `Show it briefly, then hide it`

- These control how long media occupies the line.

  1. **Only show the song when it changes** — print the track for a moment after it changes, then give the space back to your other integrations.
  2. **Hide it again after** — how long that moment lasts. Default **25 seconds**.

<br>

> [!TIP]  
> This is the single most useful setting here if you run a lot of integrations. The chatbox is limited to 144 characters, and a permanently pinned track eats a large share of it.

<br>

---

## `Long song names`

- Both of these are on by default, and both exist to stop one long title pushing everything else out.

<br>

  1. **Shorten instead of dropping the song** — when the line is tight, the track is trimmed step by step — the progress bar first, then featured-artist credits, then the title itself — rather than the whole thing disappearing.
  2. **Tidy up video titles** — strips the clutter that YouTube titles collect, like `(Official Music Video)` and `[HD]`, so a browser tab reads like a song.

<br>

---

## `Customization`

- Adjust the icons, separator and wording so the line reads the way you want.

  1. **Play icon** — optional icon inserted before the playing text. Leave it blank to hide it.
  2. **Pause icon** — shown when playback is paused. Default `⏸`.
  3. **Stop icon** — shown when playback is stopped. Default `⏹️`.
  4. **Show stop icon** — turn the stop icon on or off entirely.
  5. **Separator** — sits between artist and title. Default is ` ᵇʸ `.
  6. **State text** — the words used for each state. Defaults are `Listening to` and `Paused`.
  7. **Uppercase** — print the whole media line in capitals.

<br>

> [!NOTE]  
> Use `\n` in the separator and state text fields to insert a line break.

<br>

---

## `MediaLink behavior`

- These decide which session MediaLink follows when more than one app is playing.

  1. **Auto switch** — follow whichever session becomes active instead of staying locked to the first one.
  2. **Auto switch on spawn** — pick up a newly started player automatically.
  3. **Forget session** — how many seconds after a player disconnects before MediaLink drops it. Default is **3 seconds**.

<br>

---

## `Media progress bar`

- Choose whether to show how far through the track you are.

  1. **Small numbers** — a compact elapsed/total readout. This is the default.
  2. **Custom** — numbers plus a character-based seek bar you design yourself.
  3. **None** — no progress display at all.

<br>

- With a custom style you can:

  1. **Customize characters** — set the characters used for the filled section, the marker and the empty section.
  2. **Create new styles** and keep several side by side.
  3. **Import and export** styles as JSON, to back them up or share them.

<br>

> [!TIP]  
> **Auto downgrade seekbar** is on by default. When the line is running out of room, it drops the seek bar down to the compact form rather than letting the progress display push your other integrations out.

<br>

---

## `Can I show lyrics with it?`

- Yes. Enable **Lyrics** on the MediaLink card and synced lyrics appear alongside the track. See [🩵 Lyrics](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Lyrics) for the full guide.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
