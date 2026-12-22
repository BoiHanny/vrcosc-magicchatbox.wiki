> [!NOTE]
> This page is for the **Classic app (0.9.x)**. This page is about MagicChatbox 0.9. For 1.1, see [Voice and AI](Voice-and-AI-Guide). OpenAI ends its voice models on 6 January 2027.

# **TTS & Voice**
## Speak your messages out loud, and dictate them with your voice.

MagicChatbox can read your messages aloud through **text to speech**, and can turn your speech into text with **Whisper** so you can talk instead of type.

<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-tts.png" alt="The Text to speech section in Options" width="900" />

<sub>The Text to speech section in Options.</sub>

<br>

---

## `Text to speech`

> [!IMPORTANT]  
> **The voices come from TikTok's voice service, and that is the only engine available.** MagicChatbox does not use Windows' built-in voices. That service is not run by us and is not always up — if speech stops working for everyone at once, it is usually the service rather than your setup.

<br>

- The **on/off switch, the voice picker and the volume slider** are in the panel on the right of the main window while the **Chatting** page is open — not in Options. Volume defaults to **0.2**, deliberately low so speech sits under game audio rather than over it.

<br>

- **Options → TTS** holds the rest:

  1. **Cut off the current message when a new one arrives** — on by default.
  2. **Speak it again when you resend a message**.
  3. **Switch your VRChat microphone on while it speaks** — so other people actually hear it.
  4. **Voice** — the voice to use.
  5. **Play through** — which audio device the speech comes out of.

<br>

- **Mute and unmute VRChat with the V key** is in **Options → App options → Other**, along with the rest of the app-wide shortcuts.

<br>

> [!IMPORTANT]  
> For other people to hear TTS, the audio has to reach your **microphone input**, not just your speakers. That needs a virtual audio cable. See the audio setup guides below.

<br>

> [!TIP]  
> **Play through** is the setting that makes those guides work — point it at your virtual cable, not at your headphones.

<br>

---

## `Routing TTS into VRChat`

- Three guides cover this, from simplest to most capable:

  1. [Play TTS Output Using VB-Audio Cable (Simple Setup)](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Play-TTS-Output-of-MagicChatbox-to-Main-Audio-Device-and-Microphone-in-VRChat-Using-VB-Audio-Cable-(Simple-Setup)) — the quickest route.
  2. [Advanced Setup with VoiceMeeter Potato](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Advanced-Setup-with-VoiceMeeter-Potato-in-VRChat) — full control over routing.
  3. [The Audio Wizardry Guide](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/The-Audio-Wizardry-Guide) — the deep version.

<br>

---

## `Speech to text`

- **Talk instead of typing** transcribes what you say so you can dictate a message. The settings are in **Options → OpenAI**, because it runs on the same account as [IntelliChat](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/IntelliChat).

<br>

  1. **Microphone** — which input to listen on.
  2. **Model** — see the table below.
  3. **Translate what I say into another language**, and **Into** — the target language.
  4. **Stop listening after** — milliseconds of quiet before it stops.
  5. **Send it as soon as I stop talking** — skip the review step.
  6. **How loud you have to be before it starts listening** — the noise gate. Raise it in a noisy room.

<br>

> [!IMPORTANT]  
> **This needs an OpenAI key.** Dictation is not done on your PC — the audio is uploaded to OpenAI and billed to your account, exactly like the IntelliChat tools. Connect OpenAI first or this section will not work.

<br>

> [!NOTE]  
> Unless you turn on **Send it as soon as I stop talking**, transcription is a separate step from sending. Nothing reaches VRChat until you send it, so a misheard word is yours to fix first.

<br>

> [!TIP]  
> Only **whisper-1** can translate. If **Translate what I say into another language** appears to do nothing, check which model you are on.

<br>

---

## `Which transcription model?`

- All of these run on OpenAI's API and are billed to your own key.

  | Model | Use it for |
  | --- | --- |
  | **gpt-transcribe** | The default, and OpenAI's current recommendation. Best accuracy for ordinary dictation. |
  | gpt-4o-transcribe | The previous generation. Still works. |
  | gpt-4o-mini-transcribe | Smaller and cheaper than the above. |
  | gpt-4o-transcribe-diarize | Labels who spoke which part. For recordings with more than one voice. |
  | whisper-1 | The oldest, and still the only one that can translate to English, return word-level timestamps or produce subtitles. |

<br>

> [!NOTE]  
> The list comes from MagicChatbox itself, so **updating the app updates the choices**. Only the model you picked is remembered. If a model you had selected is ever withdrawn, you are moved to the recommended one rather than left with an option that fails.

<br>

> [!TIP]  
> If you chose **whisper-1** on purpose — for translation or subtitles — updating will not move you off it. Older models are kept as long as they work.

<br>

- OpenAI's realtime transcription models are deliberately not offered here. They are built for live streaming sessions, and this module records a clip and uploads it, so they would only fail.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
