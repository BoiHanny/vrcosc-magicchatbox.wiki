# Voice and AI Guide

Talk into your microphone and see your words in the VRChat chatbox, hear MagicChatbox speak for you, show captions on stream and translate what you say.

> [!NOTE]
> This guide is for MagicChatbox 1.1 on Windows. The old Classic app (0.9.x) has its own pages.

## Words used in this guide

| Word | Meaning |
|---|---|
| OSC | How MagicChatbox talks to VRChat. VRChat must have it turned on. |
| Offline | Works on your PC. Your voice does not go to the internet. |
| Cloud (online) | Uses a company's server. Your voice or text is sent there. |
| API key | A secret code from a company. You paste it into MagicChatbox to use their service. |
| Engine | The part that turns your voice into words. |
| Model | A file you download once. After that the engine works on your PC. |
| Virtual cable | A fake microphone made by software. MagicChatbox sends sound into it and VRChat uses it as your mic. MagicChatbox does not include one. |
| Workflow | A saved set of steps for your words (listen, improve, translate, speak). |

## What it does

- Turns your speech into text (speech to text) and shows it in the VRChat chatbox as live captions.
- Can edit or translate your words before they are sent.
- Can speak text out loud in a voice, to your headphones or into VRChat.
- Shows captions in a separate window you can capture in OBS.
- Plays short sound clips (Soundboard) and turns a recording into text.

Nothing starts by itself. Listening starts only when you press a start button.

## Set it up

### Start in 2 minutes (offline, no account)

You need a working microphone and VRChat running. You do not need an account, a download or the internet. You will use the speech recognition that is already in Windows.

**Before you start:** in VRChat, open the Action Menu and choose **Options**, then **OSC**, then **Enabled**. If it already says Enabled, leave it.

1. In MagicChatbox, go to **Options > Voice and AI > Voice**.
2. In card **1. Audio and speech to text**, pick your **Microphone**.
3. Set **Speech recognition** to **Windows speech**.
4. In card **3. Where to send live speech**, tick **VRChat chatbox**. Your words will appear above your head.
5. Press **Test my speech** and say a short phrase. Your words should appear in MagicChatbox. Nothing is sent to VRChat during this test.
6. Open the Chat page. Next to the microphone button, open the **Mode** menu. Choose **Live captions** and make sure **Send to my VRChat chatbox** is ticked.
7. Check that **Chatbox output** is on (press **Turn Chatbox on** if you see it). Press **Start captions** and talk.
8. Press **Stop** when you are done.

> [!TIP]
> If the engine says **Needs a Windows language**, Windows has no speech recognizer for your language. Add the language, including its speech option, in Windows Settings > Time & language > Language & region.

### Choose a speech engine

Not sure? Pick **Windows speech**. It is the easiest. Set it under **Speech recognition**:

- **On this PC**: free and offline. Needs a model download.
- **Windows speech**: free and offline. Uses Windows, no download.
- **Online**: sends your audio to a company. Needs a key. The company charges per use.

| Engine | Offline or cloud | Good for |
|---|---|---|
| Basic (Windows) | Offline | The fastest start. No download. |
| Vosk | Offline | Small and light. One small model per language. |
| Whisper | Offline | Many languages and good accuracy. |
| Rumble | Offline | A model that runs on your PC. Needs a download. |
| Ollama audio model | Offline | People who already run Ollama with an audio model. |
| OpenAI | Cloud | Accurate in many languages. Needs your OpenAI key. |
| Deepgram | Cloud | Fast, with live words. |
| AssemblyAI | Cloud | Live words with sentence detection. Needs a data region too. |
| Azure Speech | Cloud | Needs a key and a region. |
| Grok by xAI | Cloud | Needs your xAI key. |
| ElevenLabs | Cloud | Needs your ElevenLabs key. |

Whisper has a **Model size** setting: Fast (quickest, fine for clear speech), Balanced (good for most voices) and Best (slowest, most accurate). The models take 60 to 574 MB depending on the size.

The engine shows a badge: **Ready**, **Needs key**, **Needs download**, **Internet access is off**, **Blocked by Offline only** or **Needs a Windows language**. Press **Test with sample audio** to try the engine.

### Download a local model

1. Go to **Options > Privacy and safety** and allow **Internet Access**. Turn it on only for downloads and online features. You can turn it off again after the download.
2. Go to **Options > Voice and AI > Accounts and downloads > Local models**.
3. Find the engine card (for example Whisper) and press **Download model**.

You can delete a downloaded Whisper model later with **Delete model...**.

### Add a key for an online engine

1. Allow **Internet Access** in **Options > Privacy and safety**.
2. Copy the key from the provider's website. Keep it secret.
3. Go to **Options > Voice and AI > Accounts and downloads > Cloud accounts**.
4. Paste the key on the provider's card.
5. Press a check button such as **Check speech recognition**. The provider may charge a small amount for this.

You can also use **Paste key** in the **Speech engine key** row on the Voice page. It shows only when the chosen online engine needs a key.

For OpenAI, press **Connect with OpenAI**. You need your **Organization ID** (it starts with org-) and an API key from your OpenAI account.

### Let MagicChatbox speak (voices)

1. In card **3. Where to send live speech**, tick **Speak aloud**.
2. Under **Voice for speaking**, press **Choose a voice...**, then **Test voice** to hear it.
3. To browse voices, open the **Voices** chip. You can search, filter by language and star favourites. **Test this voice** plays one short line on your headphones, only after you say yes. **Use in my active workflow** saves your choice.

| Voice type | Offline or cloud |
|---|---|
| Windows voice | Offline |
| Ollama speech model | Offline |
| OpenAI, Deepgram, AssemblyAI, Grok, Gemini, Azure Speech, ElevenLabs | Cloud. Needs a key and Internet Access. |
| TikTok voice | Cloud. No key, but your text goes to a free relay called gesserit.co, not to TikTok. Do not use it for private text. |

> [!WARNING]
> OpenAI speaking models (tts-1, tts-1-hd and gpt-4o-mini-tts) retire on 6 January 2027. If you use an OpenAI voice, pick another provider before then.

To try a voice by typing: go to **Options > Voice and AI > Voice > Microphone and routing > Speak a message**, write in **Message** and press **Play for me**. From the Chat page, use **Speak this draft**. Press **Stop speech** to stop.

### Get the voice into VRChat

VRChat hears sound only through your microphone. A virtual cable carries MagicChatbox's voice into VRChat.

You need a free virtual audio cable such as VB-Cable, your headphones and VRChat with OSC on.

1. Install the cable. Restart your PC if the installer asks.
2. Go to **Options > Voice and AI > Voice > Microphone and routing > Devices and routing**.
3. Set **My playback device** to your headphones.
4. Set **Send to VRChat through** to the cable's input (for example CABLE Input).
5. In VRChat, choose the cable's output (CABLE Output) as your microphone.
6. Press **Check VRChat mic**, then **Send tone to VRChat**.
7. In **Live mix**, press **Start mix**.
8. Keep the output on **Synthesized speech**. **Pass-through** also sends your own microphone.
9. Set **Speak on** (in **Captions and speech output**) to **VRChat mic** or **Both**. **Headphones** keeps it private.

To let MagicChatbox open and close your VRChat mic for you, turn on **Mute and unmute my VRChat mic for me**. If you want a backup, turn on **If the voice fails, use the Windows voice**. It is off by default.

### Read it back first

Read-back lets you check what you said before others see it. MagicChatbox reads your phrase to your headphones only and holds it. It is sent to the chatbox when you unmute in VRChat.

1. Go to **Microphone and routing > Captions and speech output**.
2. Turn on **Read back before sending**. It is off by default.
3. Talk, listen, then unmute in VRChat to send.
4. To cancel, talk again within the **Cancel window** (1 to 5 seconds).
5. **Drop a waiting message after** sets how long a message waits (5 to 600 seconds). A message is never sent late.

Read-back needs VRChat mic control, and VRChat must be running with OSC on.

### Captions for OBS

The caption window is its own small window. It never takes the keyboard from VRChat.

1. In card **3. Where to send live speech**, tick **Caption window (for OBS)**. You can also use **Show the caption window** on the Captions page.
2. In OBS, add a **Window Capture** source and choose **MagicChatbox Captions**.
3. Turn on **Hide window controls in OBS** to hide buttons and borders.
4. For a see-through background, set the caption background to **Chroma green (for OBS)**, then add a Chroma Key filter in OBS.

Themes: Dark, Light, Green screen, Broadcast, Subtitle, Neon, Paper, High contrast and Custom. **Show captions in** lets you pick **Own window** or **Docked in the Live panel**. **Show a test caption** checks that it works.

### Edit or translate live speech

Card **2. Edit or translate live speech** changes your words before they are sent.

1. Turn on **AI edits** to clean up each phrase, and pick **How should I edit it?**.
2. Turn on **Translate** to translate even when AI edits are off, then choose the target language and **Translate with**.
3. Press **Pause** or **Resume** under **Live processing** to stop or restart this without losing the settings.

Editing options include **Polish my words**, **Merge broken fragments**, **Shorten for chatbox**, **Write my spoken reply** and **Answer my message**. They use an AI provider you choose. Ollama and LM Studio run on this PC. Online providers receive the text you process.

For typed or dictated messages, use the send options in Chat instead (**Translate before sending**, **Rewrite before sending**, **Send the original too**).

## Settings

![Options, Soundboard](images/app/set-soundboard.webp)

![Options, Accounts and downloads](images/app/set-voice-accounts.webp)

![Options, Voice: what happens when I speak](images/app/set-voice.webp)

![Voice, Quick setup: Live captions, Speak aloud or Speak to type](images/app/voice-quick-setup.webp)

| Setting | What it does |
|---|---|
| Microphone | The microphone MagicChatbox listens to. **Refresh audio devices** reloads the list. |
| Test microphone | Shows a level meter. Nothing is recorded or sent. |
| Sensitivity | Higher hears quieter speech. Lower ignores room noise. |
| Clean voice | **Off** or **Light**. Cuts steady background noise. **Listen A/B** lets you compare in your headphones. |
| Speech recognition | **On this PC**, **Windows speech** or **Online**. |
| Language | A code like en-US, or **Auto** to let the engine decide. Azure needs a code. Vosk uses the language of its model. |
| Offline only | Hides and blocks every cloud engine, voice and translator. Nothing leaves this PC. |
| VRChat chatbox | Shows your words above your head. |
| Show unfinished words in VRChat | Other players see your words while you speak, including mistakes. Turn it off to show only finished phrases. Some engines cannot show them. |
| New phrases | **Add to the same line** or **Replace the last one**. |
| Pause captions while I am muted in VRChat | Nothing is captioned or spoken while VRChat says you are muted. Off by default. |
| Hide swear words in captions | Replaces most letters of an English swear word with stars in captions only. Off by default. |
| Read back before sending | Holds each phrase until you unmute. Off by default. |
| Speak aloud | Reads your words aloud using the selected voice. |
| Caption window (for OBS) | Shows your words in a window you can capture. |

## What gets sent

| Feature | What leaves your PC |
|---|---|
| Offline engines and local voices | Nothing |
| Online speech engine | Your mic audio while listening, only to the provider you picked |
| Online voice | The text to speak, only to the provider you picked |
| Online edit or translate | The text, only to the provider you picked |
| Model download | The file request, only when you ask |
| AssemblyAI file transcription | The whole recording, after you confirm |

In the VRChat chatbox, only your finished words appear, plus unfinished words if **Show unfinished words in VRChat** is on.

## Transcribe a recording

Go to **Options > Voice and AI > Transcribe a recording**. Choose a file and an engine. Local Whisper stays private. AssemblyAI is online and uploads the whole file after you confirm.

## Soundboard

A soundboard is a set of short clips you can play to yourself or send into VRChat. Go to **Options > Voice and AI > Soundboard**.

- **Add audio file...** takes WAV or MP3 clips up to one minute and 16 MB each. You can keep 24 clips.
- **Play for me** plays a clip for you only.
- **Send clip to VRChat** needs the mix started (see Get the voice into VRChat above).
- **Clips during speech** decides what happens when a clip and a voice overlap: **Lower clip volume**, **Wait for speech to finish** or **Interrupt speech**.

## Reactions that use your speech

You can start a reaction when you say a phrase.

1. Go to **Options > Privacy and safety > AI access**.
2. Turn on **Let reactions start from what I say**. It is off by default.
3. On the Reactions page, choose **I say a phrase** and add a condition on **What I said**.

Steps that go online need **Allow AI access**, and **Share what I say** must also be on. Both are off by default. To start a reaction when a sound ends, turn on **Listen to app sound levels** in Privacy and safety. It reads only loudness. To let reactions play clips, turn on **Let reactions play soundboard clips**.

## Tips

- Start with **Windows speech**. Move to Whisper or an online engine only if you want better accuracy.
- Use headphones when you press **Test microphone** to avoid feedback.
- Hotkeys for **Start or stop dictating**, **Turn live captions on or off** and **Stop speaking** have no key until you set one in **Options > Hotkeys**.
- Never share your API keys.
- **Disable AI and speech** (**Options > General > Chatting**) removes dictation, AI editing, translation and spoken replies after a restart.

## Troubleshooting

| What you see | What to do |
|---|---|
| Nothing appears in VRChat | Check OSC is Enabled in VRChat, **Chatbox output** is on, **Send to my VRChat chatbox** is ticked in the **Mode** menu, then press **Start captions**. |
| Needs key | Add the key in **Cloud accounts**. |
| Needs download | Download the model in **Local models**. |
| Internet access is off | Allow **Internet Access** in **Privacy and safety**. |
| Blocked by Offline only | Press **Turn off Offline only** or pick an offline engine. |
| Needs a Windows language | Add the language with speech in Windows Settings. |
| No speech heard, or "Quiet. Raise Sensitivity." | Raise **Sensitivity** and check the mic is not muted. |
| Voice is in use | Stop the other voice feature first. |
| Not sent: you are muted in VRChat | Unmute in VRChat, or turn off **Pause captions while I am muted in VRChat**. |
| Not sent: the VRChat chatbox is off for this session | Turn on **Chatbox output**. |
| Voice is silent in VRChat | Set the cable as your VRChat mic, press **Start mix** and use **Synthesized speech**. |
| The provider rejected the credentials or access | Paste the key again and check it. |
| Offline only blocks Translate and Style on send | Your text is kept and nothing is sent. Turn off **Offline only** or send without them. |
| OBS shows no captions | Keep the caption window open (not minimized) and pick **MagicChatbox Captions** in Window Capture. |

Still stuck? Press **Help > Create support report**. It makes a ZIP file. The app never uploads it. Check it, then share it.

Related pages: [Chatbox](Chatbox-Guide), [Updates and settings](Updates-and-Settings-Guide), [Troubleshooting](Troubleshooting-Guide). Audio routing for the Classic app: [The Audio Wizardry Guide](The-Audio-Wizardry-Guide).
