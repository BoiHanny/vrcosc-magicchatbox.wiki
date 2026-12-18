> [!NOTE]
> This page is for the **Classic app (0.9.x)**. Using MagicChatbox 1.1? See the [new app guides](Home).

# **Installation & first run**
## From download to your first line in the chatbox.

This page takes you from nothing to text above your head. It should take about five minutes, and four of those are VRChat's fault.

<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/first-run-permissions.png" alt="The permission prompt on first launch" width="900" />

<sub>The permission prompt on first launch.</sub>

<details>
<summary><b>See the rest of this section</b></summary>
<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/integrations-page.png" alt="The permission prompt on first launch (continued)" width="900" />

</details>

<br>

---

## `What you need`

  1. **Windows 10 or 11.**
  2. **[.NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)** — free, from Microsoft. If you skip this, MagicChatbox will offer to fetch it for you on first launch.
  3. **VRChat**, on the same PC or reachable over your network.

<br>

> [!NOTE]  
> You do **not** need a VR headset. MagicChatbox works in desktop mode, and it can also run on a spare PC and send to a Quest over Wi‑Fi — see [Standalone](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Standalone).

<br>

---

## `Installing`

  1. Download the latest ZIP from the [Releases page](https://github.com/BoiHanny/vrcosc-magicchatbox/releases).
  2. **Extract the ZIP into a folder of its own.** Do not run it from inside the ZIP — the app needs to write its files next to itself.
  3. Run **MagicChatBox.exe**.

<br>

> [!TIP]  
> Put the folder somewhere permanent, like `C:\Program Files\MagicChatbox` or `Documents\MagicChatbox`. Updates replace the files in place, so a folder you will not accidentally delete saves you re-doing your settings.

<br>

> [!IMPORTANT]  
> **Windows SmartScreen may warn you** about a new release until Windows has seen enough downloads of it. First right-click the EXE, open **Properties → Digital Signatures**, and check for a valid **MagicChatbox** signature; then compare the SHA-256 checksum with the release page. Only then click **More info → Run anyway**.

<br>

---

## `Turn OSC on in VRChat`

- **This is the one step MagicChatbox cannot do for you, and the one people miss.** Without it, the app will look like it is working and nothing will appear in-game.

<br>

  1. In VRChat, press <kbd>R</kbd> to open the action menu (or open the main menu on desktop).
  2. Go to **Options**.
  3. Open **OSC**.
  4. Set **OSC Enabled** to on.

<br>

- There is a [short video walkthrough](https://youtu.be/o1BdsEYfXqE?si=yn22oVxmPgmWriDm&t=130) if you would rather see it done.

<br>

> [!TIP]  
> If OSC was already on but nothing works, toggle it off and on again, or use **Reset OSC Config** in the same menu. VRChat occasionally needs this after an update.

<br>

---

## `First launch`

- The first time MagicChatbox opens, it walks you through two things:

  1. **Terms of Service and privacy.** Read and accept to continue. If a future release changes the terms, you will be asked again — that is expected, not a bug.
  2. **Nothing is switched on yet.** MagicChatbox starts quiet on purpose. You choose what it shows.

<br>

---

## `Your first integration`

- The best one to start with is **Time**, because it needs no account, no permission and no setup.

<br>

  1. Open the **Integrations** tab.
  2. Find the **Time** tile and switch it on.
  3. Make sure its **DESKTOP** or **VR** chip is lit for whichever mode you are in.
  4. Look at the **PREVIEW** panel — it shows exactly what VRChat is being sent.
  5. Look above your head in VRChat.

<br>

> [!TIP]  
> If the preview shows your text but VRChat shows nothing, the problem is OSC, not MagicChatbox. Go back a section.

<br>

---

## `Finding the settings`

- Every integration's settings live under the **Options** tab, grouped by what they do. Each row opens where it sits, so you never lose your place.

<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/options-overview.png" alt="The Options tab" width="900" />

<sub>The Options tab, with every section collapsed.</sub>

<br>

> [!TIP]  
> You rarely need to hunt through this list. On any tile in the **Integrations** tab, **CUSTOMIZE ›** jumps straight to that integration's section.

<br>

---

## `Permissions`

- Most integrations need one specific permission before they can read anything, and MagicChatbox asks the first time you switch one on.

<br>

- It asks for **one named thing at a time** — "Hardware Monitor" to read your GPU temperature, not "access to your computer". Approve it and the integration starts; decline it and the integration switches itself back off rather than sitting there broken.

<br>

- You can review and revoke everything later under **Options → Privacy**. See [Privacy & Permissions](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Privacy-and-Permissions).

<br>

---

## `Where your settings live`

  | What | Where |
  | ------------- | ------------- |
  | Settings | `%AppData%\Vrcosc-MagicChatbox` |
  | Logs | `%LocalAppData%\Vrcosc-MagicChatbox\logs` |

<br>

- Both have a button in **Options → App options** — **Open config folder** and **Open log folder** — so you never have to type those paths.

<br>

> [!TIP]  
> Backing up the config folder backs up everything: your statuses, templates, integration choices and connected accounts. Copying it to a new PC moves your whole setup, except for connected accounts — those are encrypted to your Windows user and must be reconnected.

<br>

---

## `Updating`

- MagicChatbox checks for a newer version at startup by default and can update itself.

  1. **Look for a newer version at startup** — on by default, in **Options → App options**.
  2. **Include test versions** — opt into pre-release builds.
  3. **Go back to {version}** — roll back if an update goes badly.
  4. **Install from a ZIP file** — update by hand from a downloaded ZIP.

<br>

---

## `Where to go next`

  | If you want… | Go to |
  | ------------- | ------------- |
  | To understand the Integrations tab | [Reading the Integrations page](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Reading-the-Integrations-page) |
  | Music in your chatbox, with no setup | [🎼 Music Display](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/%F0%9F%8E%BC-Music-Display) |
  | To fix something that is not working | [Troubleshooting](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Troubleshooting) |
  | To connect Spotify, Twitch or Discord | Their own pages — each needs a little setup |
  | To run on a Quest | [Standalone](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Standalone) |

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
