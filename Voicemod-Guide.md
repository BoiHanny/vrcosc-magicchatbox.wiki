# Voicemod Guide

Pick Voicemod voices, play soundboard clips and bleep your mic from MagicChatbox, and show the clip or voice in your chatbox.

![The Voicemod page](images/app/int-voicemod-page.webp)

## What it does

- Connects to Voicemod on this PC.
- **Voice changer.** Pick a voice, adjust its sliders, choose a random voice, and switch hear-myself and background effects.
- **Soundboard.** Browse your boards, search, favourite, play, replay and stop clips. Reactions can play clips too.
- **Mic.** Use Voicemod's own mute (not VRChat's) and a **Hold to bleep** button.
- Shows the clip you played, or the voice you are using, in your chatbox.

## Set it up

1. Install Voicemod and keep it running.
2. In MagicChatbox, open **Integrations** and find the **Voicemod** tile.
3. Allow **Voicemod Control** in **Privacy and safety**. It lets MagicChatbox "read voices and soundboards, change effects, play sounds and control microphone switches."
4. Get a Voicemod key. The page says: "Request one at control-api.voicemod.net and paste it above."
5. Open **Options** and then **Voicemod**. Under **Client key**, press **Paste** (or paste into **Paste the key here**) and press **Save key**. The key is saved on this PC, encrypted for your Windows user, and never shown again.
6. Turn on **Voicemod control**. It is the same switch as on the tile.
7. The status should read **Connected**. Press **Refresh** to fetch your voices and sounds again.

> [!NOTE]
> MagicChatbox may already have a key of its own. If the page says **No key** or "Voicemod control is on, but no key is saved", save yours.

## The Voicemod panel

Open the tile for three areas. Use the chips on the tile to turn **Voice**, **Soundboard** and **Mic** on or off.

- **Voice.** **Pick a voice**, **Search voices**, **Apply voice**, **Random voice**, and **Voice changer**, **Hear myself** and **Background** switches. **Voice parameters** shows the sliders. **Pin for reactions** pins a voice for reaction actions. If **Voice changer** is off, the panel warns that voices do not change how you sound until it is on.
- **Sounds.** A grid of clips with thumbnails, a **Search sounds** box, **Favorites**, **All**, **New** and **Recent** lists, **Random**, **Play last**, **Stop all**, **Refresh catalogue**, and page buttons. **Hear sounds** turns off hearing clips yourself; others still hear them.
- **Mic.** Voicemod's mic mute, and **Hold to bleep**. Hold the button while you speak to replace your voice with a bleep. Release to stop.

## Settings

![Options, Voicemod](images/app/set-voicemod.webp)

Find these under **Options** and then **Voicemod**. Changes save as you make them.

| Setting | What it does | Default |
|---|---|---|
| Voicemod control | Master switch, same as the tile. | |
| Show on the desktop / Show in VR | Where the Voicemod line shows. Also on the tile. | On |
| Voice changer | Pick voices, adjust sliders, hear yourself and background effects. | Off |
| Soundboard | Browse boards, play and stop sounds, hear them yourself. | On |
| Mic | Voicemod's own mute, not VRChat's. Also enables hold-to-bleep. | Off |
| Reconnect / Refresh | Reconnects to Voicemod, or fetches your voices and sounds again. Refresh works after Voicemod connects. | |
| Client key | Paste and **Save key**. **Forget key** removes only the local saved key. | None |
| Show the sound you played | Puts the clip name in the chatbox. Only for sounds started by MagicChatbox, while Soundboard is on. | On |
| Show for | How long the clip name stays up (2 to 15 seconds). | 8 seconds |
| Show the voice you are using | Shows the voice while one is on, and clears when you return to your own voice. Needs Voice changer. | Off |
| How often a random sound may repeat (Advanced) | **Same as everywhere else** follows General. The other choices set how soon a sound can repeat. Does not affect random voices. | Same as everywhere else |
| Also show default Voicemod soundboards (Advanced) | Off keeps the browser focused on your own boards. Saved reactions can still play sounds from hidden boards. | Off |
| Sounds per page (Advanced) | 8 to 96. | 24 |
| Show recently played sounds first (Advanced) | Favorites stay at the top. Off sorts by name. | Off |
| Use narrower sound buttons (Advanced) | Narrower clip buttons. | Off |
| Show the board buttons (Advanced) | Shows the soundboard strip. | On |
| Show each sound's thumbnail (Advanced) | Off keeps plain labels and avoids extra artwork requests. | On |
| Reset Voicemod… | Resets Voicemod settings, feature flags, saved collections and Desktop/VR routes. Your saved key and the tile switch are kept. Favourite, recent and new sounds and voices are cleared. | |

If all three features are off, MagicChatbox stays connected with no controls.

## What gets sent

**Chatbox.** Two possible lines. A clip you played: 🎶 and the clip name in single quotes. The voice you use: 🎙️ and the voice name in single quotes. The clip line shows for the **Show for** time. When both could show, the clip comes first.

**Avatar parameters.** None. Voicemod only writes chatbox text.

**To Voicemod.** MagicChatbox connects to Voicemod on this PC over its local control socket (it tries the supported local ports). It reads your voices, sounds and soundboards with their artwork, your Voicemod account and licence type, and the state of its effects. It can change voices, play and stop sounds, and switch the bleep, mic mute, hear-myself and background effects.

**Saved.** The IDs (not names) of your favourite sounds and voices, your last 40 played sounds, and sounds new to you with the time you first saw them. Your key is encrypted for your Windows account.

## Tips

- Soundboard only? Turn **Voice changer** and **Mic** off. You do not need voices loaded.
- Crowded chatbox? Turn off **Show the voice you are using**, or shorten **Show for**.
- Many clips? Raise **Sounds per page**, or use the **Favorites** list.
- Playing clips into VRChat from another program instead? See the [Soundpad Guide](Soundpad-Guide).

## Troubleshooting

| What you see | What to do |
|---|---|
| Voicemod controls are not allowed yet | Allow **Voicemod Control** in **Privacy and safety**. |
| Voicemod was not found on any supported local port. | Open Voicemod and keep it running, then press **Reconnect**. |
| Voicemod rejected this client key | Save a valid key under **Client key**. |
| Voicemod needs a client key. | Save one in Voicemod options. |
| Voicemod did not answer | Check Voicemod is running, then try **Reconnect**. |
| Voicemod is not connected | Open Voicemod and check its connection in options. Commands return when it reconnects. |
| Voicemod's Voice Changer is off | Turn on **Voice changer** so voices change how you sound. |
| Turn on Mic in the Voicemod options to mute your microphone here. | Turn on **Mic**. |
| No sounds match / No sound to play. | Clear the search, or press **Refresh catalogue**. |
| Every Voicemod feature is off | Turn on **Soundboard**, **Voice** or **Mic** with the chips on the tile. |
