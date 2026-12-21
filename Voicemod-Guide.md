# Voicemod

[Home](Home) › [All guides](Guide-Directory) › Music and audio

> **In short:** Pick Voicemod voices, play soundboard clips and bleep your mic from MagicChatbox, and show the clip or voice in your chatbox.

| You need | Time | Account |
|---|---|---|
| Voicemod installed and running, plus a Voicemod key | 10 minutes | [Voicemod key](Accounts-and-Keys-Guide#voicemod) |

![The Voicemod page](images/app/int-voicemod-page.webp)

## Quick start
1. Install Voicemod and keep it running.
2. In MagicChatbox open **Integrations** and find the **Voicemod** tile. Allow **Voicemod Control** in **Privacy and safety**.
3. Get a Voicemod key (request one at control-api.voicemod.net).
4. Open **Options**, **Voicemod**. Under **Client key** press **Paste** and **Save key**. The key is stored encrypted for your Windows user and never shown again.
5. Turn on **Voicemod control**.
6. Done: the status reads **Connected**. Press **Refresh** to fetch voices and sounds again.

If the page says **No key** or "Voicemod control is on, but no key is saved", save yours.

## What you can do with it
- **Voice changer**: pick a voice, adjust sliders, random voice, hear-myself and background switches.
- **Soundboard**: browse boards, search, favourite, play, replay and stop clips. Reactions can play clips too.
- **Mic**: Voicemod's own mute (not VRChat's) and **Hold to bleep**.
- **Chatbox**: show the clip you played, or the voice you use.
- **Pick the parts you need**: turn **Voice changer**, **Soundboard** and **Mic** on or off.

## The Voicemod panel
Open the tile. Use its chips to turn **Voice**, **Soundboard** and **Mic** on or off.

- **Voice**: **Pick a voice**, **Search voices**, **Apply voice**, **Random voice**, **Voice changer**, **Hear myself**, **Background**, **Voice parameters** sliders, and **Pin for reactions**. If **Voice changer** is off, the panel warns that voices do not change how you sound.
- **Sounds**: a grid with thumbnails, **Search sounds**, **Favorites**, **All**, **New**, **Recent**, **Random**, **Play last**, **Stop all**, **Refresh catalogue** and page buttons. **Hear sounds** off stops you hearing clips; others still hear them.
- **Mic**: Voicemod's mic mute and **Hold to bleep**: hold while you speak to replace your voice with a bleep, release to stop.

## Settings, tab by tab
Voicemod has one Options page (no tabs), so each card gets its own expander. Changes save as you make them.

<details>
<summary><b>Connection</b>: switch, reconnect, where it shows, modules</summary>

[![Voicemod settings in MagicChatbox](images/app/settings-voicemod.png)](images/app/settings-voicemod.png)

| Setting | What it does | Default |
|---|---|---|
| Voicemod control | Master switch, same as the tile. | Off |
| Reconnect / Refresh | Reconnect to Voicemod, or fetch voices and sounds again (Refresh works after Voicemod connects). | |
| Show on (Desktop / VR) | Where the Voicemod line shows. Also on the tile. | Both on |
| Voice changer | Voices, sliders, hear yourself, background effects. | Off |
| Soundboard | Browse boards, play and stop sounds, hear them yourself. | On |
| Mic | Voicemod's own mute (not VRChat's). Also enables hold-to-bleep. | Off |

If all three modules are off, MagicChatbox stays connected with no controls.

</details>

<details>
<summary><b>Client key</b></summary>

| Setting | What it does | Default |
|---|---|---|
| Paste the key here / Paste / Save key | Saves your key on this PC, encrypted for your Windows user. | None |
| Forget key | Removes only the local saved key. | |

</details>

<details>
<summary><b>What the chatbox shows</b></summary>

| Setting | What it does | Default |
|---|---|---|
| Show the sound you played | Puts the clip name in the chatbox. Only for sounds started by MagicChatbox, while Soundboard is on. | On |
| Show for | How long the clip name stays (2 to 15 seconds). | 8 seconds |
| Show the voice you are using | Shows the voice while one is on and clears when you return to your own. Needs Voice changer. | Off |

</details>

<details>
<summary><b>Advanced</b>: repeats, boards, page size, thumbnails</summary>

| Setting | What it does | Default |
|---|---|---|
| How often a random sound may repeat | **Same as everywhere else** follows General; others set how soon a sound can repeat. Does not affect random voices. | Same as everywhere else |
| Also show default Voicemod soundboards | Off keeps the browser on your own boards. Saved reactions can still play sounds from hidden boards. | Off |
| Sounds per page | 8 to 96. | 24 |
| Show recently played sounds first | Favorites stay on top. Off sorts by name. | Off |
| Use narrower sound buttons | Narrower clip buttons. | Off |
| Show the board buttons | Shows the soundboard strip. | On |
| Show each sound's thumbnail | Off keeps plain labels and avoids extra artwork requests. | On |
| Reset Voicemod… | Resets Voicemod settings, feature flags, saved collections and Desktop/VR routes. Your key and the tile switch are kept; favourite, recent and new sounds and voices are cleared. | |

</details>

## What gets sent
<details>
<summary>Chatbox lines and avatar parameters</summary>

**Chatbox.** A clip you played: 🎶 and the clip name in single quotes, for the **Show for** time. The voice you use: 🎙️ and the voice name in single quotes. When both could show, the clip comes first.

**Avatar parameters.** None. Voicemod only writes chatbox text.

**To Voicemod.** MagicChatbox connects to Voicemod on this PC over its local control socket (it tries the supported local ports). It reads voices, sounds, soundboards with artwork, your Voicemod account and licence type and the state of its effects. It can change voices, play and stop sounds, and switch bleep, mic mute, hear-myself and background effects.

**Saved.** IDs (not names) of favourite sounds and voices, your last 40 played sounds, and sounds new to you with the time first seen. Your key is encrypted for your Windows account.

</details>

## Recipes
<details>
<summary><b>Soundboard only, light and quiet</b></summary>

1. Turn off **Voice changer** and **Mic**; keep **Soundboard** on.
2. Raise **Sounds per page** or use **Favorites**.
3. Done: no voices are loaded, and clips show in your chatbox for a few seconds.

</details>

<details>
<summary><b>Clip plays when something happens</b></summary>

1. Keep **Soundboard** on and note the clip in the **Sounds** panel.
2. Create a reaction in [Reactions](Reactions-Guide) and choose the Voicemod clip as its action.
3. Done: the clip plays on its trigger and the name shows in the chatbox.

</details>

<details>
<summary><b>Bleep yourself on demand</b></summary>

1. Turn on **Mic**.
2. Open the tile panel and hold **Hold to bleep** while you speak.
3. Release to stop.

</details>

## Troubleshooting
<details>
<summary><b>Voicemod controls are not allowed yet</b></summary>

Allow **Voicemod Control** in **Privacy and safety**.

</details>

<details>
<summary><b>Voicemod was not found on any supported local port / did not answer / is not connected</b></summary>

Open Voicemod, keep it running, then press **Reconnect**.

</details>

<details>
<summary><b>Voicemod rejected this client key / needs a client key</b></summary>

Save a valid key under **Client key**.

</details>

<details>
<summary><b>Voicemod's Voice Changer is off</b></summary>

Turn on **Voice changer** so voices change how you sound.

</details>

<details>
<summary><b>Turn on Mic in the Voicemod options to mute your microphone here</b></summary>

Turn on **Mic**.

</details>

<details>
<summary><b>No sounds match / No sound to play / Every feature is off</b></summary>

Clear the search or press **Refresh catalogue**. Turn on **Soundboard**, **Voice** or **Mic** with the chips on the tile.

</details>

## Related
[Soundpad](Soundpad-Guide) · [Voice and AI](Voice-and-AI-Guide) · [Reactions](Reactions-Guide) · [Accounts and keys](Accounts-and-Keys-Guide#voicemod)

---

← [Soundpad](Soundpad-Guide)  ·  **[App audio](Windows-App-Audio-Guide) →**
