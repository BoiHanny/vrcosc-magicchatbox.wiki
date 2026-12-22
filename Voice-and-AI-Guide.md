# Voice & AI

[Home](Home) › [All guides](Guide-Directory) › Voice and streaming

For one message, **hold the microphone** under the chat box. For a conversation, **start live captions**. Both use the microphone you select on the Voice page.

[First setup](#first-setup) · [Dictation](#dictate-one-message) · [Live captions](#live-captions-caption-window-and-obs) · [Translation and speech](#languages-prompts-and-voices) · [Providers](#choose-your-providers) · [Orb](#use-voice-on-your-desktop-or-wrist) · [Troubleshooting](#troubleshooting)

## First setup

These examples follow a DJ at Neon Garden. The devices, messages and Live panel readings are samples. Select a screenshot to see it full size.

### 1. Check your microphone and headphones

Open **Options → Voice and AI → Voice**. You can also search settings for **Voice**. On the first visit, leave the optional steps off. You can try Windows speech and an installed Windows voice without signing up for a service.

[![Your audio with the microphone selector, test meter and headphone output](images/app/voice-audio.png)](images/app/voice-audio.png)

1. Under **Your audio**, choose **My microphone**. This is one choice for all speech features. **Automatic (Windows)** follows your Windows default microphone. If your headset and desk mic are both connected, choose the device by name so you know which one is listening. If your saved microphone is gone, MagicChatbox asks what to do (**Use the default**, **Choose another** or **Wait for mine**) and never switches silently. After you answer, start again.
2. Select **Test microphone**. Say “Meet me by the DJ booth” at your normal volume. The blocks should light up as you talk. This test checks the signal without recording or sending the phrase. It stops your own dictation first. Live captions pause and continue after the test. If your microphone is silent, too quiet or blocked by Windows, you see the reason.
3. If quiet words disappear, move the slider towards **Hears quiet**. If room noise keeps triggering it, move towards **Hears loud only**. Try the same phrase again.
4. Choose **What you hear** and press **Play test sound**. Leave **What VRChat hears** alone for now. It is for sending generated speech through a virtual microphone.

### 2. Choose how to turn speech into text

Under **Start from a template**, open the gallery. To send your words as text, choose **Speak to chatbox** to follow this example. Choosing a template changes how your words are processed. Your devices and connected accounts stay in place.

[![Voice template gallery with Speak to chatbox, Translate my voice and custom setup](images/app/voice-gallery.png)](images/app/voice-gallery.png)

Scroll to **Hear me**. Choose **Windows speech** if it supports your language. Set **I speak** to the language you actually speak, even if you want to send a translation later. If your language is missing, try [a local model](#local-models).

[![Speech to text options with Recognition language, Word corrections and sentence timing](images/app/voice-hear.png)](images/app/voice-hear.png)

Open **More** on that step to adjust recognition. Add unusual names under **Names and special words** if your provider supports it. For a word that is consistently wrong, try **Word corrections**. If a pause splits a sentence in half, try **Longer** under **Pause that ends a sentence**.

### 3. Decide who receives each result

Open **Chat & Voice → Send to**. Each row has two switches. **Typed** controls messages you send from the box, including dictated drafts. **Voice** controls your live session. Check them again after switching templates.

[![Send to showing separate Typed and Voice columns for the chatbox, speech, stream and captions](images/app/voice-send.png)](images/app/voice-send.png)

**For a private first test**, clear VRChat chatbox and stream output in the Voice column. Leave **Speak it** off. Use the on-screen caption option in MagicChatbox and keep any stream capture off. For local processing too, choose **Offline only** under **Online accounts**. Where you show words and where you process them are separate choices.

## Dictate one message

Turn off **Live typing** before trying this. A dictation takes over the microphone: running captions pause and continue after it. If your voice settings changed meanwhile, they stay off and say so. While the voice assistant runs, dictation is off. You can change both under **Your audio → More audio options** on the **Voice** page: **When I dictate while captions are on** and **When I dictate while the voice assistant is on**.

**Listen on the wrist and the Orb** sends your words when you stop talking (**Send right away**). To check them first, set it to **Put in my message first** in **More audio options**. The dictation shortcut and the Chat button always fill your message.

[![Dictating a message about meeting by the DJ booth in Chat and Voice](images/app/voice-dictate.png)](images/app/voice-dictate.png)

1. Hold the small microphone on the left, say a sentence and release. To use it hands-free, click once to start and again to finish. Press **Esc** while dictating to cancel.
2. Look for your words in the draft. Correct them or use **×** beside Paste to clear the text.
3. Read the **Typed** summary above the draft. **Change** opens your usual choices. The arrow beside **Send** changes what happens for one message.
4. Press **Send** when you are ready. If you only wanted to test, clear the draft instead.

## Live captions, caption window and OBS

Press **Start live captions** next to the small microphone. The green meter follows your voice. Say a short phrase, pause, then read the result. Press **Stop live captions** to finish. The button name changes with your selected template.

| Where you want captions | What to do |
|---|---|
| Only on your PC | Choose **In MagicChatbox** under **Captions and speech output**. Keep the VRChat and stream destinations off. |
| Above your avatar | Enable **OSC** in VRChat under **Action Menu → Options → OSC**. Enable the VRChat chatbox in the **Voice** column. Check that the chatbox is on. |
| On a stream | Enable the caption window, choose a readable theme and add it as a **Window Capture** source in OBS. Check the scene before going live. If using the green background, add a chroma key. |

### Choose a look for OBS

Open **Live speech** and look for **Caption window**. Choose the floating window if you want to capture it separately in OBS. Dock it in the Live panel to read along in the app.

[![Live speech with floating and docked caption choices](images/app/captions-window.png)](images/app/captions-window.png)

Under **Caption appearance**, try **Broadcast** over a game scene or **High contrast** over a busy dance floor. Choose **Custom** for your own colours. Show a test caption and check it in the OBS scene at the size viewers will see. Leave enough room for a second line if you show a translation.

[![The eight built-in themes, Custom and a two-line translation preview](images/app/captions-appearance.png)](images/app/captions-appearance.png)

[Compare caption styles on the website](https://magicchatbox.com/features.html#streaming) · [Connect OBS](OBS-Guide)

If the meter moves but captions stay empty, check the recognition language and the status of **Hear me**. If captions appear locally but your friends see nothing, check **Send to** before changing recognition settings.

## Languages, prompts and voices

**Automatic unmute** is off until you turn it on: **Mute and unmute my VRChat mic for me**, under **More** in the **Speak** step on the **Voice** page. It only opens a mute that MagicChatbox made itself. Your own mute always stays, and while you are muted, spoken text and clips do not play and you see why. Your VRChat microphone must be set to toggle, not push to talk.

**OpenAI voices:** OpenAI ends its voice models on 6 January 2027. When OpenAI stops them, MagicChatbox moves your voice to a Windows voice and tells you once. If you saved a Grok key, that note also has a **Use Grok** button. You can choose another voice before then.

### Translate what you say

Try a sentence in English with Japanese text as the result. In **Hear me**, choose English. Enable **Translate** and choose **Hy-MT3** after downloading it, **DeepL** after connecting your account, or **Use my AI step** with a configured model. Choose Japanese as the target language if supported. If a live translation fails, your original is not sent: choose **Try again**, **Edit in draft**, **Send original** or **Cancel**. A typed message still goes out as you wrote it. Check the result locally before enabling chatbox output. Leave **Speak** off for text alone.

[![English recognition and Japanese translation with Finish setup on the translation step](images/app/voice-translate.png)](images/app/voice-translate.png)

Try “Meet me by the DJ booth” and look for a result like “DJブースのそばで会おう”. If **Finish setup** appears as shown here, open the highlighted step and finish connecting the account or choose an installed model before testing.

### Improve a message with AI

Enable **Improve** and choose a model. Open **More → My prompts** and try “Fix spelling and punctuation. Keep my wording, names and emoji.” Compare the result with your original. If you also use a speaking voice, check **Apply it before speaking** to decide whether it reads the edited words.

[![Prompts in Options with built-in choices for rewriting messages](images/app/voice-improve.png)](images/app/voice-improve.png)

For typed messages, check **Improve first** or **Translate first** in the **Typed** column. This lets you rewrite typed messages while leaving live speech unchanged.

### Speak in another voice

Choose **Speech to speech** from the templates. Under **Speak**, choose an installed Windows voice or a provider that supports your output language. In **Send to**, enable **Speak it** for Voice and choose **My ears** first. Start the session and listen to one sentence.

To share generated speech in VRChat, route **What VRChat hears** to the playback end of your virtual audio cable. Choose the matching recording end as the microphone in VRChat. Switch **Where** to **VRChat mic** or **Both**. If you hear an echo, check for a second monitoring path. See [Voice routing help](Advanced-Setup-with-VoiceMeeter-Potato-in-VRChat).

### Talk to a live model

Open **Realtime voice** if you want a spoken conversation with a model or a live interpreter. Connect **OpenAI** or **Grok by xAI**, choose a voice and check whether you want answers or translations. Try a short phrase through headphones first. This mode sends audio to the provider and can incur usage charges. For simply reading your own words aloud, start with **Speech to speech** instead.

[![Realtime voice session, model and voice choices](images/app/voice-realtime.png)](images/app/voice-realtime.png)

## Choose your providers

Only set up the steps you use. The available choices depend on language, installed models and supported features.

| Step | On your PC | Online |
|---|---|---|
| **Hear** — Turn your microphone into words | Windows speech, Whisper, Vosk, SenseVoice, Rumble, Ollama audio | OpenAI, Deepgram, AssemblyAI, Azure Speech, Grok by xAI, ElevenLabs |
| **Improve** — Correct, shorten or rewrite | Ollama, LM Studio | OpenAI, Google Gemini, Anthropic Claude, Grok by xAI, AssemblyAI AI Gateway, OpenAI-compatible services |
| **Translate** — Change language | Hy-MT3, or a local model through Use my AI step | DeepL, or your connected provider through Use my AI step |
| **Speak** — Read the result aloud | Windows voice, Phonon, Qwen speech, Ollama speech | Deepgram Aura 2, AssemblyAI, Azure Speech, Grok by xAI, ElevenLabs, Google Gemini, OpenAI, TikTok voice |

### Local models

Open **Local models**. Filter by task, check the languages and size, and press **Download**. A download continues when you change voice profile and can resume after a lost connection. Whisper needs the Microsoft Visual C++ runtime (x64) and tells you when it is missing. Wait for **Installed**, return to **Voice** and select that model for the matching step. Downloading a model makes it available. Choosing it in the step puts it to use.

[![Local models showing installed Windows speech and the size and language choices for downloads](images/app/voice-models.png)](images/app/voice-models.png)

For example, try Whisper **Balanced** for recognition. Try **Fast** if waiting for words interrupts the conversation. Ollama and LM Studio require a compatible model running in their own application.

### Online accounts

Open **Online accounts**. Choose **Hear me**, **Improve**, **Translate** or **Speak** to narrow the list. Select **Connect** on the provider, enter the requested details and check the connection. Return to **Voice** to select the provider. See [Accounts and keys](Accounts-and-Keys-Guide) for provider-specific help. Keep keys out of screenshots and support messages.

[![Online accounts with Offline only, filters and provider connection buttons](images/app/voice-accounts.png)](images/app/voice-accounts.png)

An online recogniser receives audio. A remote translation, rewrite or speaking service can receive text even when recognition runs on your PC. Check the destination of any custom service. **Offline only** blocks online processing. A template that depends on an online provider may then need another model.

## Use Voice on your desktop or wrist

Choose **Voice** on the wide switch below the panel. Choose **Control** to reach your pinned cards again.

[![Orb Voice panel showing a recognised phrase, stop listening, keyboard, recent lines and sounds](images/app/voice-orb.png)](images/app/voice-orb.png)

- **Desktop** — Switch on **Orb** in the top bar. Minimize the window, click the floating Orb and choose **Voice**. [Desktop Orb guide](Desktop-Orb-Guide)
- **SteamVR** — Turn your wrist towards you. Aim with the other controller and squeeze the trigger. Choose **Voice**. [Wrist placement, controller and optional eye tracking](SteamVR-Wrist-Orb-Guide)

Check the active setup at the top. Start listening, look under **You said** to check recognition and stop when you are done. Choose **Type** in a noisy room. The arrows beside recent lines replay them, so check your destinations before pressing one.

## Troubleshooting

| Symptom | First check |
|---|---|
| No meter movement | Check the selected input, hardware mute and Windows microphone access. Repeat **Test microphone**. |
| Words are cut short | Move the threshold towards **Hears quiet** and lengthen the pause that ends a sentence. |
| MagicChatbox sounds too quiet | On the **Microphone and routing** page, under **Where it goes**, find **MagicChatbox volume in Windows** and press **Set to 100%**. It applies to all your playback devices. MagicChatbox does not change this volume by itself. |
| A template needs attention | Check the highlighted step, installed model, account and **Offline only** setting. |
| The text is correct but silent | Check **Speak it**, the selected voice, volume and **Where**. Test **My ears** first. |
| A typed message goes somewhere unexpected | Check the **Typed** column and the one-message arrow beside Send. |
| You need more help | See [Troubleshooting](Troubleshooting-Guide) or [Discord Help and Community](https://magicchatbox.com/community.html). |

For a saved audio file, use **Transcribe a recording** to make text or subtitles. For short clips, open **Soundboard**.

[![Soundboard with sample clips: board tabs, search, master volume, Stop all, and tiles with shortcut keys and favourite stars](images/app/soundboard.png)](images/app/soundboard.png)

---

[← Home](Home)  ·  **[OBS](OBS-Guide) →**
