> [!NOTE]
> This page is for the **Classic app (0.9.x)**. Using MagicChatbox 1.1? See the [new app guides](Home).

# **Troubleshooting**
## Work down this page in order. Most problems are solved in the first two sections.

<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/integrations-page.png" alt="The Integrations tab, where most problems show themselves" width="900" />

<sub>The Integrations tab, where most problems show themselves.</sub>

<br>

---

## `Nothing appears in VRChat at all`

- Check these in order. They are ordered by how often they turn out to be the cause.

<br>

  1. **Is OSC enabled in VRChat?** <kbd>R</kbd> → **Options** → **OSC** → **Enabled**. This is by far the most common cause. If it was already on, toggle it off and on again, or use **Reset OSC Config** in that same menu.
  2. **Does the PREVIEW panel show anything?** Open the **Integrations** tab and look at the preview.
     - **Preview is empty** → the problem is in MagicChatbox. Nothing is switched on, or nothing has anything to say. Continue to the next section.
     - **Preview shows your line** → the problem is between MagicChatbox and VRChat. Keep going here.
  3. **Is anything switched on at all?** MagicChatbox starts completely quiet. Switch on **Time** as a test — it needs no setup.
  4. **Are the DESKTOP / VR chips right?** Each integration has separate chips for the two modes. An integration with only **VR** lit shows nothing while you are on desktop.
  5. **Is the address still `127.0.0.1`?** In **Options → App options → Where the text is sent**. If you changed it for a Quest and are now back on PCVR, change it back.
  6. **Restart VRChat.** It only reads the OSC setting at certain points.

<br>

> [!IMPORTANT]  
> If the preview is correct and OSC is on and it still does not arrive, it is almost always a **firewall** problem. Allow MagicChatbox through Windows Firewall, and check that no antivirus is blocking local UDP.

<br>

---

## `One integration is not showing`

- Every integration tile has a thin coloured rail down its left edge. **Dark means nothing from it is reaching the chatbox.** There are only five reasons for that:

<br>

  1. **It has nothing to say.** Music paused, no heart rate device, a quiet Discord call. This is normal.
  2. **Its DESKTOP / VR chip is off for the mode you are in.** The 👁 notice at the top of the page names these directly.
  3. **It was trimmed** to fit the 144 characters. The ✂ notice names these, and the tiles are faded.
  4. **It needs a permission you declined.** Check **Options → Privacy**.
  5. **It is not set up.** Spotify, Twitch, Discord voice and Pulsoid all need connecting first.

<br>

> [!TIP]  
> If an integration worked and then stopped, try switching it off and on again. When an integration fails three times in a row, MagicChatbox stops calling it for 60 seconds and then quietly retries. Toggling it clears that state immediately.

<br>

---

## `The line is too long / things keep disappearing`

- VRChat's chatbox holds **144 characters**. That is VRChat's limit, not ours. When you go over, MagicChatbox drops whole integrations rather than cutting text off mid-word.

<br>

- **What gets dropped is fixed, and it is not the order in the Reorder list.** Each integration has a built-in importance. From first-dropped to last-kept:

<br>

  `Time` → `Weather` → `Network stats` → `Soundpad` → `Component stats` → `VR performance` → `VR gear battery` → `TikTok` → `Twitch` → `Discord` → `Heart rate` → `VRChat radar` → `Window activity` → `Spotify` → `Lyrics` → `Music Display` → `Personal status`

<br>

- So **Personal status** is the last thing standing, and **Time** is the first to go.

<br>

> [!NOTE]  
> **Reorder integrations** changes the order pieces appear *in the line*, and gives earlier ones more room to size themselves. It does **not** change which one gets dropped first.

<br>

- To make room:

  1. **Switch off what you are not actually reading.**
  2. **Split across modes** with the DESKTOP / VR chips — hardware stats at your desk, heart rate in the headset.
  3. **Shorten the wording.** Most integrations have separators, prefixes and labels you can trim.
  4. **Watch out for fancy text.** Bold, italic and monospace letters are Unicode characters that cost **two** of your 144 each. Small caps and superscript mostly cost one.

<br>

---

## `The app will not start, or vanishes`

  1. **It is probably already running.** Look in the Windows tray, next to the clock. MagicChatbox can start hidden and can close to the tray — both are settings in **Options → App options → Window and tray**.
  2. **Missing .NET.** Install the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).
  3. **Running from inside the ZIP.** Extract it to a real folder first.
  4. **A corrupt settings file.** MagicChatbox moves unreadable files aside automatically as `.corrupt-<timestamp>`, so it should recover on its own. If it does not, see *Starting over* below.

<br>

---

## `Windows says it is dangerous`

- SmartScreen can warn about a new release until Windows has seen enough downloads of it. Check the EXE's **Properties → Digital Signatures** for a valid **MagicChatbox** signature and compare the SHA-256 checksum with the release page, then click **More info → Run anyway**.

<br>

- Every release on the Releases page carries a **VirusTotal** link so you can check the exact file you downloaded.

<br>

> [!CAUTION]  
> Only download from the [official Releases page](https://github.com/BoiHanny/vrcosc-magicchatbox/releases). Forks and re-uploads are not supervised by us and we cannot vouch for them.

<br>

---

## `A connected account keeps dropping`

  | Service | Most likely cause |
  | ------------- | ------------- |
  | **Spotify** | The redirect URI on your Spotify Developer app does not match `http://127.0.0.1:7387/callback/` exactly, including the trailing slash. |
  | **Twitch** | Your User Access Token expired. Twitch tokens are not refreshed automatically — generate a new one and paste it in again. |
  | **Discord** | Discord did not grant the `rpc` scope. Rich Presence will still work; who-is-talking will not. |
  | **Pulsoid** | Tokens expire. Reconnect. If it says the saved token could not be decrypted, you are on a different Windows account than the one that saved it. |
  | **Any of them** | The connection is encrypted to your Windows user account. Copying settings to another PC or user means reconnecting. |

<br>

> [!NOTE]  
> Each of these needs a local port free while connecting — Pulsoid uses `7384`/`7385`, Discord `7386`, Spotify `7387`. If the browser never comes back, something else is using that port.

<br>

---

## `Reading the logs`

  1. **Options → App options → Open log folder**, or browse to `%LocalAppData%\Vrcosc-MagicChatbox\logs`.
  2. Open the newest file.
  3. Search for `ERROR` or the name of the integration that is misbehaving.

<br>

- When you open a support ticket, attaching this file and your app version answers most of the questions we would otherwise have to ask.

<br>

---

## `Starting over`

- In **Options → App options**:

  1. **Reset Status** — clears your saved status messages only.
  2. **Open config folder** — then close MagicChatbox and delete or rename the folder to reset everything. It will be rebuilt on next launch.

<br>

- Individual Options sections also have their own reset, so you can start one integration over without losing the rest.

<br>

> [!TIP]  
> Rename the config folder rather than deleting it. If that was not the problem, you can put it back.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket. Include your app version and the newest log file.

<br>

---
