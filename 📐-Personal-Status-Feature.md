# **Personal Status**
## Write your own messages, cycle through them, and go AFK automatically.

**Personal Status** is the one integration that is entirely yours — free text you write, shown in the chatbox. Save as many as you like, cycle them automatically, and let MagicChatbox switch you to an AFK message when you stop moving.

<img alt="Personal Status overview" src="https://github.com/user-attachments/assets/bee4ac2d-1457-4a51-9920-6e9f12863e87" />

<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-status.png" alt="The Status section in Options" width="900" />

<sub>The Status section in Options.</sub>

<details>
<summary><b>See the rest of this section</b></summary>
<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-status-2.png" alt="The Status section in Options (continued)" width="900" />

</details>

<br>

---

## `What do I need?`

- Nothing. Status needs no account, no permission and no external service — it is just your own text.

  1. Enable **Status** on the **Integrations** tab.
  2. Type a message and save it.

<br>

---

## `Status options`

<img alt="Status options" src="https://github.com/user-attachments/assets/91222849-132a-4ae2-b996-1f512255a79b" />

<br>

  1. **Show prefix icon** — put an icon in front of your status so it stands out from the rest of the line.
  2. **Cycle status** — rotate automatically through your saved statuses instead of showing one.
  3. **Switch interval** — how many seconds each status stays up before the next one.
  4. **Random cycling** — shuffle the order rather than going through them in sequence.
  5. **Emoji shuffle** — cycle through a list of emojis you supply, so the same message looks different each time.

<br>

> [!TIP]  
> You choose whether *every* saved status joins the rotation or only the ones you mark for cycling — so you can keep a long library and rotate just a handful.

<br>

---

## `AFK detection`

- MagicChatbox can notice you have stopped moving and swap in an AFK message on its own.

  1. **Enable AFK detection** — turn the whole feature on.
  2. **AFK timeout** — how long you must be inactive before you are marked AFK.
  3. **Activate in VR** — also detect AFK while you are in VR, not only on desktop.
  4. **Small letters for duration** — render the duration in small characters so it takes less room.

<br>

- The side panel shows where you stand at a glance: a pill reading **AT KEYBOARD** or **AWAY**, and the countdown underneath as *Away in 1ᵐ 44ˢ* — or *Away for 12ᵐ* once you are. The whole card warms up and its edge turns green while you are actually away. **AFK NOW** marks you away immediately without waiting for the countdown.

<br>

---

## `AFK styles`

- An AFK style is a whole way of saying you are away — the icon, the wording, and whether the clock is included — saved under a name. Build as many as you like and switch between them from the **side panel**, without opening Options.

<br>

- **Sixteen styles ship with MagicChatbox** and are always available:

  | Style | Looks like |
  | --- | --- |
  | Classic | 💤 ᶜᵘʳʳᵉⁿᵗˡʸ AFK ᶠᵒʳ 12ᵐ |
  | Plain | 💤 AFK for 12ᵐ |
  | Small caps | 😴 ᴀᴡᴀʏ ꜰᴏʀ 12ᵐ |
  | Back soon | 🚪 ᵇᵃᶜᵏ soon, ᵍᵒⁿᵉ 12ᵐ |
  | Dozing off | 🌙 ᶻᶻᶻ ᶠᵒʳ 12ᵐ |
  | Touching grass | 🌱 ᵗᵒᵘᶜʰⁱⁿᵍ grass ᶠᵒʳ 12ᵐ |
  | At the gym | 🏋️ ᵃᵗ ᵗʰᵉ GYM ᶠᵒʳ 12ᵐ |
  | Raiding the fridge | 🍜 ʳᵃⁱᵈⁱⁿᵍ ᵗʰᵉ fridge ᶠᵒʳ 12ᵐ |
  | Coffee run | ☕ coffee ʳᵘⁿ, ᵇᵃᶜᵏ ⁱⁿ 12ᵐ |
  | In the shower | 🚿 ⁱⁿ ᵗʰᵉ shower ᶠᵒʳ 12ᵐ |
  | The cat won | 🐈 ᵗʰᵉ cat ʷᵒⁿ, ᵍᵒⁿᵉ 12ᵐ |
  | One minute | ⏳ ᵒⁿᵉ ᵐⁱⁿᵘᵗᵉ ᵗᵘʳⁿᵉᵈ ⁱⁿᵗᵒ 47ᵐ |
  | One more game | 🎮 "ᵒⁿᵉ ᵐᵒʳᵉ game" ᶠᵒʳ 2ʰ 13ᵐ |
  | Deceased | 💀 ᵗᵉᵐᵖᵒʳᵃʳⁱˡʸ deceased |
  | On the phone | 📞 ᵒⁿ ᵗʰᵉ phone ᶠᵒʳ 12ᵐ |
  | Staring at a wall | 🧍 ˢᵗᵃʳⁱⁿᵍ ᵃᵗ ᵃ wall ᶠᵒʳ 12ᵐ |

<br>

- Each style has four parts:

  1. **Name** — what you call it in the picker.
  2. **Prefix** — the icon in front, and whether to show it at all.
  3. **With clock** — the wording used when the away time is shown. The duration is added straight after it, so end it with a space.
  4. **No clock** — the wording used when the clock is off, and whenever there is no duration yet.

<br>

- A live preview shows the exact line the chatbox will receive, and what it costs of your 144 characters.

<br>

> [!NOTE]  
> The styles that ship with MagicChatbox come from the app itself, not your settings file, so **new ones arrive when you update**. They cannot be edited or deleted — press **Duplicate** to make an editable copy of one.

<br>

> [!TIP]  
> Use `\n` in either wording field to insert a line break.

<br>

---

## `Making fancy text`

- Text like ᶜᵘʳʳᵉⁿᵗˡʸ or ᴀᴡᴀʏ has no key on a keyboard, so MagicChatbox types it for you. Type normally, pick a look, then drop the result straight into one of the fields — no website, no clipboard.

  | Look | Result |
  | --- | --- |
  | Plain | currently away |
  | Superscript | ᶜᵘʳʳᵉⁿᵗˡʸ ᵃʷᵃʸ |
  | Small caps | ᴄᴜʀʀᴇɴᴛʟʏ ᴀᴡᴀʏ |
  | Bold | 𝗰𝘂𝗿𝗿𝗲𝗻𝘁𝗹𝘆 𝗮𝘄𝗮𝘆 |
  | Italic | 𝘤𝘶𝘳𝘳𝘦𝘯𝘵𝘭𝘺 𝘢𝘸𝘢𝘺 |
  | Mono | 𝚌𝚞𝚛𝚛𝚎𝚗𝚝𝚕𝚢 𝚊𝚠𝚊𝚢 |
  | Wide | ｃｕｒｒｅｎｔｌｙ　ａｗａｙ |

<br>

> [!IMPORTANT]  
> **Bold, italic and mono cost two characters per letter.** They live outside the basic character range, so a word in bold eats twice the budget of the same word in plain text — and that budget is shared with every other integration. The preview tells you the real cost.

<br>

> [!NOTE]  
> Superscript deliberately leaves capitals upright, which is why Classic reads *ᶜᵘʳʳᵉⁿᵗˡʸ AFK ᶠᵒʳ* rather than styling the AFK. The superscript range has no C, F, Q, S, X, Y or Z, so capitals would come out uneven. Any letter with no fancy version is left alone rather than dropped.

<br>

---

## `Sharing your styles`

- **Export** writes the styles you made to a file. The ones that ship with MagicChatbox are not included — the machine on the other end already has them, and they update on their own.
- **Import** adds styles from a file to yours. Nothing is ever overwritten; an incoming style that shares a name is renamed rather than replacing what you already had.

<br>

---

## `Status management`

<img alt="Status management" src="https://github.com/user-attachments/assets/23a851cd-d78e-433b-a129-066dccf7a499" />

<br>

- Everything you have written is kept, so you can build a library and reuse it.

  1. Browse by **recently used**, by **saved**, or sorted by **creation date**.
  2. **Edit** or **delete** any saved status.
  3. **Mark** statuses to include them in the automatic cycle.

<br>

---

## `Status sets`

- Statuses can be grouped into **sets** — *At the gym*, *Working*, *Gaming* — and you can switch which set is live from the **side panel**, on whatever page you happen to be on.

  1. Pick a set, and only that set's messages go to the chatbox.
  2. Pick **Every set** to use them all.

<br>

- The line underneath tells you what will actually happen:

  | It says | It means |
  | --- | --- |
  | *4 messages every 30s* | four marked to cycle, rotating on your interval |
  | *4 messages, cycling is off* | they are there, but nothing is rotating — the **CYCLE** chip turns it on |
  | *Nothing marked to cycle in here* | the set is empty of cycling messages, so the chatbox will stay quiet |

<br>

> [!NOTE]  
> The side panel picker and the 📌 pin on the Status page are the same setting seen from two places, so they can never disagree. Pick a set in one and the other follows.

<br>

---

## `Counting from a date`

- **Bussy Boys mode** turns a saved date into a live counter, so your status can read as time elapsed since something rather than fixed text.

  1. **Enable** the mode and pick your date.
  2. **Multi mode** changes how much detail the counter shows.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
