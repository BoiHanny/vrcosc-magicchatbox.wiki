# Avatar Link and VRChat connection

[Home](Home) › [All guides](Guide-Directory) › Avatar and events

> **In short:** Avatar Link lets MagicChatbox read the avatar you wear in VRChat and, if you allow it, move things on it. It powers boop counters, jump counts, glowing avatars and avatar buttons. The chatbox text and your microphone button do **not** need it, only the VRChat connection.

| You need | Time | Account |
|---|---|---|
| VRChat with **OSC** switched on | 3 minutes | None |

![The Avatar access page](images/app/t-vrchat-avatar-access.webp)

## Quick start
1. In VRChat open the Action Menu, then **Options > OSC > Enabled** and turn it on.
2. In MagicChatbox open **Options > VRChat connection**. If VRChat runs on this PC (also with Quest Link, Air Link, Virtual Desktop or Steam Link), leave **VRChat is running on another device** unticked. No router setup is needed.
3. Press **Allow avatar access** (or **Turn on** when MagicChatbox asks "Turn on Avatar Link?"). To let reactions and live links change your avatar, answer **Allow and turn on** to "Allow changing things on your avatar?".
4. Check the live rows. They read **Found**, **Allowed**, **Connected** and **On**, and "Wearing: *avatar name*" shows once VRChat reports an avatar. Press **Reconnect** if VRChat was not running yet.
5. Done: move or jump in VRChat and the row says "Avatar data is arriving."

## What you can do with it
- **Read your avatar**: its name, toggles, sliders, gestures, touches and PhysBones.
- **Pick real parameter names**: pickers list what your avatar declares, so you do not type them.
- **Count things**: boops, jumps ([Counters](Counters-Guide)).
- **Start [Reactions](Reactions-Guide)** from a toggle, touch or button on your avatar.
- **Drive your avatar** from reactions and [Live links](Live-Links-Guide): glow, blush, wag, switches.
- **Press VRChat's own controls** from reactions: movement, jump, microphone.
- **Show friendly names**: avatar names instead of IDs, read from VRChat's own files on your PC.
- **Rename or turn off** individual parameters MagicChatbox may write.
- **See what changed**: the **Changes** page lists your avatar's values live, and can record just what moves.
- **Use VRChat on a Quest or another PC**: this PC app can connect to VRChat running elsewhere on your home network.
- **Stay in control**: avatar access is off until you allow it, one part at a time, and you can switch it off any time in Privacy and safety.

## Settings, tab by tab

There are two Options pages: **Avatar access** (what MagicChatbox may do) and **VRChat connection** (how it reaches VRChat). Each card has its own fold.

<details>
<summary><b>Avatar access</b>: what MagicChatbox may read and change</summary>

![Options, Avatar access](images/app/t-vrchat-avatar-access.webp)

The top of the page shows a badge (**Allowed**, **Customized** or **Not allowed**) and live status ("Avatar Link is ready", "Wearing: ..."). Live status only appears when Avatar Link is on and read access is allowed. While it runs, this PC announces itself on your local network so VRChat can find it.

| Setting | What it does | Default |
|---|---|---|
| **Read avatar data and parameters** | Reads the current avatar and its controls. Needed for live values and parameter picking. | Asked at first run |
| **Let MagicChatbox change things on your avatar** | Moves toggles and expressions. Turning it on asks "Allow changing things on your avatar?" (**Not now** / **Allow and turn on**). Chatbox and microphone do not need it. | Asked at first run |
| **Use friendly local avatar names** | Reads local VRChat avatar files so names show instead of IDs. | Asked at first run |
| **Let reactions press VRChat controls** | Reactions may press VRChat movement, jump and microphone inputs. | On |
| **Smallest gap to ask for** | Wait between runs, in milliseconds, for reactions watching fast parameters. 0 means no wait. Range 0 to 60000. A saved value outside it must be re-entered. | 100 ms (**Default 100 ms** button) |

You can switch off one part without losing the others. Each switch is disabled while Avatar Link itself is off ("Turn Avatar Link on before changing this access choice"). If you changed the choices the badge says **Customized** ("Avatar Link is using the access choices you customized").

</details>

<details>
<summary><b>Customize what we write</b>: choose and rename the parameters MagicChatbox may send</summary>

A table of the parameters MagicChatbox may write. Turn individual ones off, or give them a name of your own. Your choices above still apply.

| Setting | What it does | Default |
|---|---|---|
| **Parameter** | The parameter and what it means. | - |
| **Use** | Switch that parameter off so it is never sent. | On |
| **Name** (**Details**) | **Optional name**: leave it empty to use the parameter name shown. A name must be unused on your avatar and made of letters, numbers and spaces ("Name already used on your avatar"). Turn the parameter on before renaming it. | Empty |

A reaction still applies everywhere the old name did. "Works on N of your M avatars" tells you how many of your avatars have it.

</details>

<details>
<summary><b>VRChat connection: Live connection checks</b>: is VRChat reachable?</summary>

![Options, VRChat connection](images/app/t-vrchat-connection.webp)

| Setting | What it does | Default |
|---|---|---|
| **VRChat is running on another device** | Leave off for PC VRChat, including Quest Link, Air Link and Virtual Desktop. Turn on if you launch VRChat directly on a Quest or on another PC. Changes reconnect automatically. | Off |
| **VRChat client** | **Found** when a VRChat client is reachable. ("No VRChat client discovered yet" means start VRChat and turn on OSC.) | Status |
| **Avatar Link permission** | **Allowed** when you allowed reading your avatar. | Status |
| **Connected to VRChat** | "VRChat is sending avatar data." | Status |
| **Avatar access** | "Avatar data is arriving. Wearing: ..." or a hint to fix. | Status |
| **Setup guide** | Opens the three checks below. Changes no permissions and starts no connection. | - |
| **Avatar access** | Jumps to the Avatar access page. | - |
| **Reconnect** | Searches for VRChat again with your saved choices. | - |
| **Where did you launch VRChat?** | Appears after retries: **On this PC** or **On Quest itself or another PC**. | Shown only when needed |
| **Open Windows Firewall** / **Fix firewall access...** | Shown when needed for another device: lets other devices on your local network reach MagicChatbox. Windows asks for administrator approval. | Shown only when needed |

If VRChat is on another device and nothing arrives, the page warns "VRChat on your other device has not been found". Check that OSC is on in VRChat there, the device is awake and on the same network (not guest Wi-Fi), Windows treats the network as Private, or enter the device's IP address as the **Fallback address**, then press **Reconnect**. The page shows this PC's address on your network to help.

</details>

<details>
<summary><b>VRChat connection: Setup guide</b>: three checks in order</summary>

Press **Setup guide**. It shows:

| Step | What to do |
|---|---|
| **1. Open VRChat and turn on OSC** | Open VRChat, then Action Menu > Options > OSC > Enabled. On a standalone headset or another PC, do it there and keep it awake. |
| **2. Check where VRChat runs** | On this PC the link stays on this PC (keep the other-device box off, no router or Quest setup). For a Quest or other PC use the same home network and avoid guest Wi-Fi and client isolation. No port forwarding is needed. |
| **3. Check the live rows above** | Avatar data needs Avatar Link on and allowed in Privacy and safety. Move or jump in VRChat to check. Avatar access is optional for the chatbox and microphone. |
| **Test the chatbox** | **Send test message** briefly shows a test line in your chatbox (open your VRChat view first). Then answer **I saw it** or **I didn't see it**. |

Press **Close guide** when finished.

</details>

<details>
<summary><b>VRChat connection: Where the text is sent (Advanced)</b>: address and port</summary>

MagicChatbox finds VRChat automatically and sends to the address VRChat announces. These values are used only when discovery finds nothing, and always once you change them from 127.0.0.1 and 9000.

| Setting | What it does | Default |
|---|---|---|
| **Fallback address** | The IP address the chatbox is sent to. Must be a valid IP ("Enter a valid IP address"). **Use 127.0.0.1** puts it back. 127.0.0.1 means this computer. | 127.0.0.1 |
| **Fallback output port** | Where the chatbox is sent. VRChat normally listens on 9000. Use a whole port from 1024 to 65535 (**Use port 9000**). A saved value outside this range stops the chatbox from sending until you set it again. | 9000 |

</details>

<details>
<summary><b>VRChat connection: Your microphone and Reset</b></summary>

| Setting | What it does | Default |
|---|---|---|
| **Let MagicChatbox mute and unmute your VRChat microphone** | When off, the mic button, the V key and speech reading cannot change VRChat's microphone. | On |
| **Reset connection settings...** | Resets only the fallback address, output port and microphone permission ("Reset VRChat connection settings?"). Other-device choice, avatar access, other settings and saved credentials are kept. **Keep settings** cancels. | - |

</details>

<details>
<summary><b>The Avatar link tile on Integrations</b></summary>

![The Avatar link tile](images/app/int-avatar-link-live.webp)

Avatar Link also has a tile on the Integrations page with an **ON** switch and a **Settings** button that opens Avatar access. The tile reads "Avatar Link is ready" when it works. It reads and writes your avatar's parameters over OSC, and sends nothing to the chatbox.

</details>

<details>
<summary><b>The Changes page</b>: watch your avatar's values move</summary>

Open **Changes** to see your avatar's values as they change, newest on top ("Waiting for VRChat" until the first change).

| Setting | What it does | Default |
|---|---|---|
| **Record** / **Stop** | Press **Record**, do the thing on your avatar, then **Stop**. Only what changed shows, best match first. **Record again** and **Clear** restart. | Off |
| **How far back** | **10 s**, **1 min**, **5 min** or **This session**. Fixed while recording. | - |
| **Search values** | Find a value by name. | Empty |
| **Narrow down** | **Touch** (contacts, SPS, boops, headpats), **Gestures & face**, **PhysBones**, **Menu toggles & sliders**. | All |
| **VRChat built-ins** | Show or hide velocity, gestures, visemes, tracking, scale and other values VRChat sends for every avatar. | - |
| **Hide values that keep changing** | Hides values that change more than three times a second on their own, such as sync data. | On in value pickers |
| **Event log** | Each change with before and after. It keeps only the newest changes. | - |

When picking a value for a reaction or live link, click the row that changed ("Use this value").

</details>

## What gets sent
<details>
<summary>To VRChat, from VRChat, on your network, on your PC</summary>

- **To VRChat:** avatar parameter values at `/avatar/parameters/<name>`, from reactions and live links (the actions Set, Flip, Hold, Move gradually and Copy a live value). Values are sent as their parameter type. A live link sends on/off as on at 0.5 or higher, whole numbers rounded between 0 and 255, decimals between -1 and 1.
- **To VRChat:** VRChat inputs (movement, jump, microphone) when **Let reactions press VRChat controls** is on.
- **To VRChat:** the chatbox and microphone mute use the connection but not avatar access.
- **From VRChat:** the avatar change and parameter changes it reports, over OSC and OSCQuery. VRChat sends to port 9001 by default; MagicChatbox listens there, or on a free port while another program holds 9001.
- **On your network:** while the link runs, MagicChatbox announces an OSC service by mDNS (a multicast on your local network) so VRChat can find it. It is named `MagicChatbox-` plus four characters, and points at this PC (127.0.0.1) unless you set VRChat to run on another device. With that on, MagicChatbox and the other device exchange avatar parameter values over your local network.

**What it reads on your PC**
- VRChat's avatar files in `%USERPROFILE%\AppData\LocalLow\VRChat\VRChat\OSC`: each avatar's ID, name and parameter list. By default only the newest account's folder.
- Whether a process named VRChat is running.
- Your avatar list (IDs, names, file paths, your VRChat account ID) is kept in memory only.

**What it stores**
- Parameter names you made (a label, a kind and which avatar it applies to; up to 64), counters and their running totals, parameter names you pinned or used recently, and the OSC ports it last used.
- An old `ParameterAliases.json` is imported once, then moved to `Migration\archive` and kept.

</details>

## Recipes

<details>
<summary><b>Count your boops and show the total</b></summary>

1. Allow avatar access (Quick start).
2. [Reactions](Reactions-Guide) > **Ideas** > **Count my boops** > **Add**. The default counted parameter is `Body/Contacts/Boop`, labelled "boops".
3. Put `{app.counter.boops.alltime}` in a chatbox line ([Counters](Counters-Guide)).

</details>

<details>
<summary><b>Find a parameter name you do not know</b></summary>

1. Open **Changes** and press **Record**.
2. Toggle the thing on your avatar, then press **Stop**. The row that changed shows first.
3. In a reaction, choose **Find by moving** and click that row, or just click it when picking a value.

</details>

<details>
<summary><b>A glowing avatar, with friendly names</b></summary>

1. Allow both read and change access.
2. Under **Customize what we write** give the glow parameter an **Optional name** such as "Glow".
3. Make a [live link](Live-Links-Guide) (**Glow when I talk**) that targets it. Reactions and links keep working by the new name.

</details>

<details>
<summary><b>Use the PC app while VRChat runs on a standalone Quest</b></summary>

1. In VRChat on the Quest turn on **Options > OSC > Enabled**.
2. On the PC, open **VRChat connection** and tick **VRChat is running on another device**. Use the same home network (not guest Wi-Fi).
3. If Windows asks, allow MagicChatbox on your home network. Press **Reconnect**.
4. If the page says the device was not found, type the Quest's IP address as the **Fallback address** and press **Reconnect**.

</details>

## Troubleshooting

<details>
<summary><b>"VRChat is not connected" or "Looking for VRChat"</b></summary>

Start VRChat, turn on OSC (Action Menu > Options > OSC > Enabled), then press **Reconnect**.

</details>

<details>
<summary><b>"Avatar values arrive, but no parameter list yet"</b></summary>

VRChat's OSCQuery service is not found. Pickers stay empty until it is. Press **Reconnect**.

</details>

<details>
<summary><b>"Avatar access is off"</b></summary>

Allow avatar access. The chatbox and the microphone shortcut still work without it.

</details>

<details>
<summary><b>Nothing arrives from another device</b></summary>

Check OSC is on there, both are on the same non-guest network, Windows treats the network as Private, and the fallback address is the other device's IP. If shown, press **Fix firewall access...**. Then **Reconnect**.

</details>

<details>
<summary><b>The chatbox does not appear in VRChat</b></summary>

Run the **Setup guide** and **Send test message**. Check the fallback port is 9000 ("The saved port is outside 1024 to 65535" means set it again, or press **Use port 9000**).

</details>

<details>
<summary><b>"Local avatar names could not be read"</b></summary>

Wear each avatar once in VRChat. VRChat creates one file per avatar the first time you wear it.

</details>

<details>
<summary><b>"Name already used on your avatar"</b></summary>

Pick a different name for the parameter.

</details>

<details>
<summary><b>"Avatar Link needs attention"</b></summary>

Open the live rows and follow the single button on the row that needs a fix.

</details>

## Related
[Reactions](Reactions-Guide) · [Live links](Live-Links-Guide) · [Counters](Counters-Guide) · [Heart rate](Heart-Rate-Guide) · [Privacy and permissions](Privacy-and-Permissions) · [Troubleshooting](Troubleshooting-Guide)

---

[← Home](Home)  ·  **[Reactions](Reactions-Guide) →**
