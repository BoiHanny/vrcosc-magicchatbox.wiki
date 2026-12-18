# Avatar Link Guide

Avatar Link is how MagicChatbox reads your VRChat avatar and, if you allow it, changes things on it.

> [!NOTE]
> This page is for **MagicChatbox 1.1**. It powers avatar triggers in [Reactions](Reactions-Guide) and avatar targets in [Live Links](Live-Links-Guide). The chatbox text and your microphone button do **not** need it.

---

## What it does

Avatar Link talks to VRChat over **OSC** and **OSCQuery**:

- **Reads** which avatar you are wearing and the values it sends (toggles, sliders, gestures, touches, PhysBones). Reactions use this to start on a boop or a toggle, and to count jumps.
- **Lists** the avatar's parameters, so pickers can show real names.
- **Writes** avatar parameters from reactions and live links, and (by default) presses VRChat's own controls: movement, jumping and the microphone.
- **Shows local names**: it reads the avatar files VRChat keeps on your PC so you see avatar names instead of IDs.

Avatar access is off until you allow it. When something needs it, MagicChatbox asks: "Turn on Avatar Link?". The prompt says MagicChatbox reads your worn avatar and its parameters, and that reactions may use the avatar controls you allow. You can switch it off any time under Privacy and safety.

![The Avatar access page](images/app/int-avatar-access-page.webp)

---

## Set it up

1. In VRChat open the Action Menu, then **Options > OSC > Enabled**, and turn it on.
2. In MagicChatbox, open **Options > VRChat connection**. If you run VRChat on this PC, leave the switch for another PC or standalone device off. No router setup is needed.
3. Press **Allow avatar access**, or turn it on from the prompt (**Turn on**). To let reactions and live links change your avatar, answer **Allow and turn on** when asked "Allow changing things on your avatar?".
4. Check the live rows on the page. They read **Connected**, **Found** or **Looking**, and show "Wearing: *avatar name*" once VRChat reports an avatar. Press **Reconnect** if VRChat was not running yet.
5. Move or jump in VRChat. The rows show "Avatar data is arriving."

If VRChat is on another PC on your home network, turn on the switch for connecting another PC. MagicChatbox then announces itself on your local network so that machine can find it. Use the same home network for both PCs; avoid guest Wi-Fi.

> [!TIP]
> Open the **Setup guide** on the VRChat connection page for the three checks in order: 1. Open VRChat and turn on OSC, 2. Check where VRChat runs, 3. Check the live rows. Opening the guide changes no permissions and starts no connection.

---

## Settings

![Options, Avatar access](images/app/set-avatar-access.webp)

### Avatar access

| Setting | What it does |
|---|---|
| **Read avatar data and parameters** | Reads the current avatar and its controls. Needed for live values and parameter picking. |
| **Let MagicChatbox change things on your avatar** | Moves toggles and expressions. Chatbox and microphone do not need it. You can switch off one part without losing the others. |
| **Use friendly local avatar names** | Reads local VRChat avatar files so names show instead of IDs. |
| **Let reactions press VRChat controls** | Reactions may press VRChat movement, jump and microphone inputs. On by default. |
| **Smallest gap to ask for** | Wait between runs for reactions watching fast parameters. Default 100 ms; 0 means no wait. A saved value outside 0 to 60000 ms must be re-entered. |
| **Customize what we write** | Choose which values may be sent. Turn parameters off or rename them with **Optional name** (leave it empty to use the parameter name). A name must be unused on your avatar and made of letters, numbers and spaces. |

If you have customized the choices, the page says "Avatar Link is using the access choices you customized."

### Connection (VRChat connection, Advanced)

| Setting | What it does |
|---|---|
| **Listen for avatar parameters** | Turns Avatar Link's listening on or off. Changing it needs an app restart. |
| **Allow other machines to reach it** | Off uses PC mode (this PC only). On lets another PC on your local network connect. Reconnects automatically. |
| **Receive port** | Where MagicChatbox listens for data from VRChat. 0 (automatic) uses 9001, where VRChat sends by default, or a free port while another program holds 9001. Range 0 to 65535. |
| **Fallback address** | Used when discovery finds nothing, and always once you change it from 127.0.0.1 (this computer). Press **Use 127.0.0.1** to go back. |
| **Fallback output port** | Where the chatbox is sent. VRChat normally listens on 9000. Use a whole port from 1024 to 65535 (**Use port 9000**). |
| **Let MagicChatbox mute and unmute your VRChat microphone** | When off, the mic button, V key and speech reading cannot change VRChat's microphone. |
| **Reset connection settings** | Resets only the outgoing fallback address, port and microphone permission. Avatar access and other settings are kept. |

MagicChatbox finds VRChat automatically and sends to the address VRChat announces. The Advanced values are used only when discovery finds nothing.

---

## The Changes page

Open **Changes** to see your avatar's values as they change, newest on top.

![Live avatar values](images/app/int-avatar-link-live.webp)

- Press **Record**, do the thing on your avatar, then **Stop**. Only what changed shows, best match first.
- **How far back**: 10 s, 1 min, 5 min or This session.
- Narrow down by **Touch** (contacts, SPS, boops, headpats), **Gestures & face**, **PhysBones** and **Menu toggles & sliders**.
- **VRChat built-ins** (velocity, gestures, visemes, tracking, scale) can be shown or hidden. Values that change more than three times a second on their own, such as sync data, can be hidden too.
- When picking a value for a reaction or live link, click the row that changed.

---

## What gets sent

- **To VRChat:** avatar parameter values at `/avatar/parameters/<name>`, from reactions, live links and the actions Set, Flip, Hold, Move gradually and Copy a live value. Values are sent as their parameter type. A live link sends on/off as on at 0.5 or higher, whole numbers rounded between 0 and 255, decimals between -1 and 1.
- **To VRChat:** VRChat inputs (movement, jump, microphone) when "Let reactions press VRChat controls" is on.
- **From VRChat:** the avatar change and parameter changes it reports, over OSC and OSCQuery. These come in on the receive port.
- **On your network:** while the link runs, MagicChatbox announces an OSC service by mDNS (a multicast on your local network) so VRChat can find it. The announcement is named `MagicChatbox-` plus four characters, and points at this PC (127.0.0.1) unless you allow other machines to reach it. With that option on, MagicChatbox and the connected device exchange avatar parameter values over your local network.

### What it reads on your PC

- VRChat's avatar files in `%USERPROFILE%\AppData\LocalLow\VRChat\VRChat\OSC`: each avatar's ID, name and parameter list. By default only the newest account's folder; every account only if you turn that on.
- Whether a process named VRChat is running.
- Your avatar list (IDs, names, file paths, your VRChat account ID) is kept in memory only.

### What it stores

- Parameter names you made (a label, a kind and which avatar it applies to; up to 64), counters and their running totals, parameter names you pinned or used recently, and the OSC ports it last used.
- An old `ParameterAliases.json` is imported once, then moved to `Migration\archive` and kept.

---

## Tips

- Use **Record** on the Changes page when you do not know a parameter's name.
- Give parameters friendly names under **Customize what we write**. A reaction still applies everywhere the name did.
- A name is bound to one avatar at a time, but a reaction or link using it can work on several of your avatars. The page shows "Works on N of your M avatars".
- Boops: the default counted parameter is `Body/Contacts/Boop`, with the label "boops".
- Parameters are held while the world changes, then update for your new avatar.

---

## Troubleshooting

| Problem | Try |
|---|---|
| "VRChat is not connected" or "Looking for VRChat" | Start VRChat, turn on OSC (Action Menu > Options > OSC > Enabled), then press **Reconnect**. |
| "Avatar values arrive, but no parameter list yet" | VRChat's OSCQuery service is not found. Pickers stay empty until it is. Press **Reconnect**. |
| "Avatar access is off" | Allow avatar access. Chatbox and the microphone shortcut still work. |
| Nothing arrives on another PC | Check OSC is on there, both PCs are on the same non-guest network, Windows treats the network as Private, and the fallback address is the other PC's IP. Then **Reconnect**. If Windows asks, allow MagicChatbox on your home network. |
| "The saved port is outside 1024 to 65535" | Set the output port again, or use port 9000. |
| "Local avatar names could not be read" | Wear each avatar once in VRChat; VRChat creates one file per avatar the first time you wear it. |
| "Name already used on your avatar" | Pick a different name. |
| "Avatar Link needs attention" | Open the live rows and follow the single button on the row that needs a fix. |
