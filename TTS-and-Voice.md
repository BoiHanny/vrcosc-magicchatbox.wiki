# **TTS & Voice**
## Speak your messages out loud, and dictate them with your voice.

MagicChatbox can read your messages aloud through **text to speech**, and can turn your speech into text with **Whisper** so you can talk instead of type.

<br>

---

## `Text to speech`

  1. **TikTok TTS** — use the TikTok voice set. Off by default.
  2. **Recent voice** — the voice you last selected.
  3. **Playback output** — which audio device the speech plays through.
  4. **TTS volume** — default **0.2**, deliberately low so it sits under game audio rather than over it.
  5. **TTS cut-off** — stop the current speech when a new message starts. On by default.
  6. **TTS on resend** — speak again when you resend a message. Off by default.

<br>

---

## `Microphone handling`

  1. **Auto unmute for TTS** — unmute automatically so your speech is actually heard by others. On by default.
  2. **Toggle voice with V** — use the V key to toggle. On by default.

<br>

> [!IMPORTANT]  
> For other people to hear TTS, the audio has to reach your **microphone input**, not just your speakers. That needs a virtual audio cable. See the audio setup guides below.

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

- The **Whisper** module transcribes what you say so you can dictate a message instead of typing it.

  1. Select your input device.
  2. Pick a transcription model.
  3. Speak, and the transcription lands in the chat box for you to review before sending.

<br>

> [!NOTE]  
> Transcription is a separate step from sending. Nothing is transmitted to VRChat until you send it, so a misheard word is yours to fix first.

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
