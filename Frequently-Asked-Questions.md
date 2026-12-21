> [!NOTE]
> This page is for the **Classic app (0.9.x)**. Using MagicChatbox 1.1? See the [new app guides](Home).

<img width="1746" height="140" alt="Bildschirmfoto 2026-06-09 um 09 39 04" src="https://github.com/user-attachments/assets/9e7ecc45-820c-4a76-bb6c-3515cc1bdb09" />

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

- For anything that is not working, [Troubleshooting](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Troubleshooting) works through the common causes in order.

<br>

---

## `My chatbox is not showing in-game`

- Nine times out of ten, **OSC is not enabled in VRChat**.

  1. Open your action menu by pressing the <kbd>R</kbd> key.
  2. Go to **Options**.
  3. Open the **OSC** settings.
  4. Turn **OSC** to **Enabled**.

<br>

- If it still does not work, check whether the **VR** or **DESKTOP** chip is lit on the tile in the **Integrations** tab — an integration set to VR only shows nothing while you are on desktop.

<br>

<img width="697" height="65" alt="Bildschirmfoto 2026-06-09 um 11 06 48" src="https://github.com/user-attachments/assets/5094f1b2-5419-4f87-8e3f-96f0f774196f" />

<br>

- Still stuck? [Troubleshooting](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Troubleshooting) covers the rest.

<br>

---

## `I can't display my song or music`

- Most people assume they need the **Spotify** integration for this. You almost certainly do not.

  1. Go to the **Integrations** tab.
  2. Find **🎼 Music Display**.
  3. Switch it on.

<br>

- **Music Display** shows anything playing through Windows — Spotify, YouTube, browsers, local players — with **no account and no setup**.

<br>

> [!TIP]  
> The dedicated [Spotify](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Spotify) integration is only worth the setup if you want Spotify-only detail: liked tracks, explicit flags, shuffle and repeat state, the active device, or the queue. For "show what I'm listening to", Music Display is the answer.

<br>

---

## `Why do Spotify, Twitch and Discord need so much setup?`

- Because those services require every application to identify itself with its own credentials, and do not allow one set to be shared between users.

<br>

  | Integration | What you supply |
  | ------------- | ------------- |
  | **Spotify** | Your own Spotify Developer app's Client ID |
  | **Twitch** | Your own Client ID and a User Access Token |
  | **Discord** (voice) | A browser sign-in; optionally your own Application ID |
  | **Discord** (Rich Presence) | Nothing |
  | **Pulsoid** | A sign-in, and a Pulsoid subscription |

<br>

- Everything else — music, hardware stats, time, weather, window activity, VRChat radar — needs **no account at all**.

<br>

---

## `Is MagicChatbox harmful to my device?`

- No. MagicChatbox is not a RAT, Trojan or spyware. Some antivirus tools and Windows SmartScreen show a warning, and this is a false positive.

  1. Every release EXE carries a **MagicChatbox** digital signature. Right-click the EXE, open **Properties → Digital Signatures**, and check that it is valid.
  2. Each release page lists the SHA-256 checksum (and an `.exe.sha256` asset), so you can confirm the file you downloaded is the one we published.
  3. A new release can still trigger SmartScreen until Windows has seen enough downloads of it.

<br>

- Only use **More info → Run anyway** after the signature is valid and the checksum matches.
- The signing key lives on a hardware key, not on a file on a server. We are accountable for our apps: the company that issued our certificate can revoke it if we break its rules or ship something malicious, and Windows can then stop trusting those versions. Details: [Why closed source and security](Why-Closed-Source-and-Security).

<br>

> [!NOTE]  
> MagicChatbox 1.1 is **closed-source** software, distributed as a built program under the [Software License Agreement](https://github.com/BoiHanny/vrcosc-magicchatbox/blob/Pre-Master/License.md). Only the old 0.9.x archive is source-available, under its original licence, and you can build on that old code within its conditions. Why closed: anyone can copy an app and hand it out as their own, and we want to be the ones who answer for what carries our name. [Read more](Why-Closed-Source-and-Security).

<br>

---

## `Can I get banned for using this on VRChat?`

- No. Everything in the software stays within VRChat's Terms of Service, and we check that it stays that way.

<br>

- Officially, Tupper has also stated: *"Does MagicChatbox break TOS?: Nope."*  
  [Original message](https://discord.com/channels/189511567539306508/189511567539306508/1265126328693166144)

<br>

<img width="670" height="212" alt="image" src="https://github.com/user-attachments/assets/5d7be568-bede-4eec-be2a-09af264e540e" />

<br>

---

## `The software does not show up after starting`

- It is probably already running in the background. Check the tray icons at the bottom right of Windows, next to the clock.

<br>

- MagicChatbox can **start hidden in the tray** and **keep running when you close the window** — both are in **Options → App options → Window and tray**.

<br>

---

## `Can I use it without a PC in VR?`

- Yes. MagicChatbox runs on any Windows PC and sends over your network, so a low-end laptop can drive the chatbox on a standalone Quest.

<br>

- Follow the [Standalone](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Standalone) guide.

<br>

---

## `Why does my text keep getting cut?`

- VRChat's chatbox holds **144 characters**, and that limit is VRChat's, not ours.

<br>

- When you go over, MagicChatbox drops whole integrations rather than chopping words in half. Which one goes first is fixed — [Reading the Integrations page](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Reading-the-Integrations-page) has the full order and how to make room.

<br>

---

## `What do the words mean?`

  | Word | What it means |
  | ------------- | ------------- |
  | **Integration** | One thing you can switch on — Time, Spotify, Heart Rate. Each has a tile on the Integrations tab. |
  | **Tile** | The card for an integration, with its switch, its mode chips and its **CUSTOMIZE** door. |
  | **Rail** | The thin coloured line down a tile's left edge. Lit means its text is in the chatbox right now. |
  | **OSC** | The messaging system VRChat uses. It is how MagicChatbox sends your line into the game. |
  | **Segment** | One integration's contribution to the line. |
  | **Trimmed** | Dropped from the line because there was no room. |

<br>

> [!NOTE]  
> Older guides and Discord messages sometimes say **module** instead of integration, and **MediaLink** instead of **Music Display**. They mean the same things.

<br>

---
