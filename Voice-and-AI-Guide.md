# Voice and AI

> **In short:** Talk into your microphone and your words show above your head in VRChat as live captions. The same setup can also speak for you in a voice, type into your draft, translate and clean up your words, show captions in OBS, play sound clips and turn a recording into text. Start with **Windows speech**: it is free, offline and needs no account.

| You need | Time | Account |
|---|---|---|
| A microphone, VRChat with OSC on | 2 minutes (offline start) | None for **Windows speech**, **Whisper**, **Vosk**. A key for online engines, voices and translators ([Accounts and keys](Accounts-and-Keys-Guide)) |

![Options, Voice, Setup tab](images/app/t-voice--setup.webp)

## Quick start
1. In VRChat open the Action Menu, then **Options**, **OSC**, **Enabled**. Leave it if it already says Enabled.
2. In MagicChatbox go to **Options > Voice and AI > Voice**. In **What happens when I speak** every line should say **Ready**. A line that says **Needs attention** has a link that goes straight to the fix.
3. In card **1. Audio and speech to text** pick your **Microphone**, then under **Speech recognition** press **Windows speech**.
4. Press **Test microphone** and say something. Nothing is recorded or sent during the test.
5. In card **3. Where it goes** tick **VRChat chatbox** (it is the default).
6. Open the Chat page. Next to the microphone button open the **Mode** menu and pick **Captions in VRChat**. Make sure **Send to my VRChat chatbox** is ticked and **Chatbox output** is on.
7. Press **Start captions** and talk. Done: your words appear above your head. Press **Stop** when finished.

Listening never starts by itself. It starts only when you press a start button.

> [!TIP]
> If a recognizer says **Needs a Windows language**, add that language, including its speech option, in Windows Settings > Time & language > Language & region.

## What you can do with it
- **Live captions**: your words show in the VRChat chatbox, in a caption window and in OBS. See [Modes](#the-modes-in-one-table).
- **Speak aloud**: a voice reads your words, to your headphones, into VRChat, or both.
- **Speak to type**: your words go into your Chat draft so you can edit before sending.
- **Translate**: your words are translated before they are shown or spoken.
- **Clean up**: an AI polishes, merges or shortens each phrase.
- **Text to speech**: type a line and have it spoken (**Speak a message**, **Speak this draft**).
- **Speech to speech**: you talk and a chosen voice says it, optionally in another language.
- **Soundboard**: short WAV or MP3 clips for you or for VRChat.
- **Transcribe a recording**: turn an audio or video file into text with timestamps.
- **Offline only**: one switch that blocks every online engine, voice and translator.

## The modes in one table
| Mode | What it does | Where you pick it | Needs |
|---|---|---|---|
| Live captions | Your words appear as text in the VRChat chatbox (and optionally the caption window) | Chat > **Mode** > **Captions in VRChat** (Quick setup calls it **Live captions**) | Any speech engine, OSC on |
| Speak aloud | A voice says your words; they also show above your head | **Mode** > **Speak in VRChat** (Quick setup: **Speak aloud**) | A voice, and a virtual cable if VRChat should hear it |
| Speak to type | Your words go into the Chat draft | **Mode** > **Type for me** (Quick setup: **Speak to type**) | Any speech engine |
| Translate | Words are translated before they are shown or spoken | Card **2. Change my words**, **Translate to** and **Translate with** | DeepL key, an AI provider, or the offline Hy-MT3 model |
| Text to speech | A typed line is spoken | Voice > Audio > **Speak a message**, Chat > **Speak this draft** | A voice |
| Speech to speech | Talk, and a synthetic voice says it (optionally translated) | Live speech > **Speech to speech**, **Live mix** | A voice, a virtual cable, **Start mix** |

## Settings, tab by tab

The page **Options > Voice and AI > Voice** has five tabs: **Setup**, **Audio**, **Speech and AI**, **All options** and **Voice setup guide**.

<details>
<summary><b>Voice, Setup</b>: the three cards you need first</summary>

![Options, Voice, Setup](images/app/t-voice--setup.webp)

**What happens when I speak** is a checklist: Microphone, Speech to text, Edit or translate, Spoken voice, VRChat chatbox. Each shows **Ready**, **Needs attention** or **Off**.

| Setting | What it does | Default |
|---|---|---|
| Microphone | The microphone MagicChatbox listens to | Windows default mic |
| My playback device | Headphones or speakers for tests and previews | Windows default |
| Hear myself while testing | Plays your mic to your headphones during **Test microphone** (use headphones) | Off |
| Refresh audio devices | Reloads the device list | button |
| Test microphone | Level meter. Nothing is recorded or sent | button |
| Clean voice | **Off** or **Light**: cuts steady background noise. **Listen A/B** lets you compare | Off |
| Speech recognition | **On this PC**, **Windows speech** or **Online** | A new voice profile starts on Whisper |
| Speech engine key | **Paste key**. Shows only when the chosen online engine needs a key | none |
| Test it / Check my setup | Checks microphone, speech to text and the way to VRChat | button |
| 2. Change my words: What should happen to my words? | **Keep my words** sends exactly what you said. The other choices use an AI provider | Keep my words |
| 3. Where it goes: **VRChat chatbox** | Words appear above your head | On |
| 3. Where it goes: **Speak aloud** | A voice says your words | Off |
| 3. Where it goes: **Caption window (for OBS)** | Words show in their own window | Off |
| Voice for speaking | **Choose a voice...** and **Test voice** | none chosen |
| Mute and unmute my VRChat mic for me | Lets MagicChatbox open your VRChat mic while it speaks and close it again | Off |
| Show words while I speak | Shows unfinished words, marked as unfinished. Needs the VRChat chatbox | On |
| Profile | A profile keeps the whole voice setup together. Pick another to switch | Default |

The **Quick setup** window (three steps: what you want to do, your microphone and speech to text, try it) offers **Live captions**, **Speak aloud**, **Speak to type** and a **Guided setup**. Its test sends the line "Captions test" to your chatbox.

</details>

<details>
<summary><b>Voice, Audio</b>: Live mix, microphone, devices, levels, speech output</summary>

![Options, Voice, Audio](images/app/t-voice--audio.webp)

The Audio tab is the page **Voice and audio**. It has its own chips: **Live**, **Microphone**, **Devices and routing**, **Levels**, **Recognize speech and words**, **Captions and speech output**, **Speak a message**. The screenshot shows **Live**.

| Setting | What it does | Default |
|---|---|---|
| Guided setup | Walks you through mode, microphone and a check | button |
| Start mix / Stop mix / Stop clips and voices | Starts or stops the Live mix, the path that carries MagicChatbox sound to VRChat | stopped |
| Start Live mix when the app opens | Brings the mix back at the next start if it was running when you closed the app. Microphone, VRChat and online access are still checked | On in the shown profile |
| Output | **Synthesized speech** sends only what MagicChatbox says. **Pass-through** also sends your own microphone. Switchable while the mix runs | Synthesized speech |
| Mute mic to VRChat | VRChat does not hear your mic but the AI still does. Only used with Pass-through | Off |
| Speech playback | Where spoken text is heard: **Headphones**, **VR mic** or **Both** | Headphones |
| Open Voice relay | Record or type in Voice relay, send the synthesized result | button |
| Devices and routing: My playback device | Where you hear previews, sound effects and mic tests | Windows default |
| Devices and routing: Send to VRChat through | The input of your virtual cable. Set the cable's output as your mic in VRChat | none |
| Devices and routing: Check VRChat mic | Shows which recording device VRChat uses right now | button |
| Devices and routing: Microphone source | The mic used for Pass-through | none |
| Devices and routing: Play for me / Send tone to VRChat | Tests the route. The tone may be heard by other players | buttons |
| Devices and routing: Refresh devices and voices, Use suggested send device | Rescans, picks a likely cable | buttons |
| Levels | Sliders for Microphone, Soundboard, Speech, Send mix and your own headphones | see app |
| Recognize speech and words | Engine, language, names, sentence timing, phantom phrases (see [Speech engines](#choose-a-speech-engine)) | see table below |
| Captions and speech output | Caption target, **Speak on**, voice, read-back, mute pause (see Where it goes below) | see table below |
| Speak a message | **Message** box, **Play for me**, **Send speech to VRChat** (needs Synthesized speech and the mix running). Messages over 2,000 characters are refused | empty |

</details>

<details>
<summary><b>Voice, Speech and AI</b>: workflows, speech to text, AI processing, text to speech, profiles</summary>

![Options, Voice, Speech and AI](images/app/t-voice--speech-and-ai.webp)

This tab is the page **Workflows**. A workflow is a saved chain (microphone, edit, translate, speak). Chat, live speech and reactions share the active one. Its chips: **Voice workflow**, **Speech to text**, **AI processing**, **Text to speech**, **Profiles and tests**.

| Setting | What it does | Default |
|---|---|---|
| Active workflow | The workflow in use. Its **Steps** line shows the chain, for example Microphone to OpenAI | Default |
| Create a workflow / Manage workflows | Add, switch or edit workflows | buttons |
| Voice profile | Which profile **Try a phrase** uses | Default |
| Voice route | Shows Input, Processing and Headphone preview for the profile | read only |
| Stop voice relay, Audio mixer | Control the relay and open the mixer | buttons |
| Record microphone / Transcribe a WAV... | Record or load a phrase to try it. Uses the speech-to-text provider from **Recording settings** | buttons |

The other chips pick the provider and model for each step. Their lists match the engines and voices described under [Accounts and downloads](#accounts-and-downloads).

</details>

<details>
<summary><b>Voice, All options</b>: every voice page in one list, with search</summary>

![Options, Voice, All options](images/app/t-voice--all-options.webp)

A search box (**Search chat and voice settings**, Ctrl+F) and a list of cards that open the other pages:

| Group | Cards |
|---|---|
| Messages you type or dictate | **Chat messages** (sending, typing indicators, history), **Words and translation** (languages and translation tools), **Prompts** |
| Speech to text | **Microphone**, **Speech to text**, **Recognized words** (recognition and word corrections) |
| Live speech and recordings | **Live captions and OBS**, **Speech to speech**, **Transcribe a recording** |
| Workflows and AI | **Workflows**, **AI processing**, **Profiles and tests** |
| Text to speech | voice cards further down the list |

</details>

<details>
<summary><b>Voice setup guide</b>: a checklist of what is ready</summary>

Lists everything that is switched on and says **Everything that is switched on looks ready** or how many things need attention. It can switch your mode (and offers **Undo** for a few seconds) and copy a text report for the Discord support channel. Nothing is sent by itself.

</details>

### Choose a speech engine

Not sure? Pick **Windows speech**. Set it under **Speech recognition**: **On this PC** (free, offline, needs a model), **Windows speech** (free, offline, no download), **Online** (sends audio to a company, charged per use).

| Engine | Offline or cloud | Good for |
|---|---|---|
| Basic (Windows) | Offline | The fastest start. No download |
| Vosk | Offline | Small and light. One small model per language |
| Whisper | Offline | Many languages and good accuracy |
| Rumble | Offline | A model on your PC (English, Japanese, Chinese, Korean). Needs a download |
| Ollama audio model | Offline | People who already run an audio model in Ollama |
| OpenAI | Cloud | Accurate in many languages. Needs your OpenAI key |
| Deepgram | Cloud | Fast, with live words |
| AssemblyAI | Cloud | Live words with sentence detection. Needs a key and a data region |
| Azure Speech | Cloud | Needs a key and a region |
| Grok by xAI | Cloud | Needs your xAI key |
| ElevenLabs | Cloud | Needs your ElevenLabs key (Scribe v2 or v1) |

Whisper **Model size**: Fast (quickest, fine for clear speech), Balanced (good for most voices, 190 MB) and Best (slowest, most accurate). Models take 60 to 574 MB.

The engine shows a badge: **Ready**, **Needs key**, **Needs download**, **Internet access is off**, **Blocked by Offline only**, **Needs a Windows language** or **Needs a model**. **Test with sample audio** tries it.

<details>
<summary><b>Recognition, words and captions settings</b> (Audio tab, Recognize speech and Captions chips)</summary>

| Setting | What it does | Default |
|---|---|---|
| Sensitivity | 0 to 100 percent. Higher hears quieter speech, lower ignores room noise | see app |
| Hold time | 0 to 1500 ms. How long listening stays open after you stop | see app |
| Lead-in | 0 to 600 ms. Keeps the moment before speech so the first word is not clipped (250 ms works well) | see app |
| Input gain | 0.25 to 4 times. Makes a quiet mic louder for listening only (1 leaves it) | see app |
| Play a sound when listening starts and stops, Sound volume | An audible cue | see app |
| Offline only | Hides and blocks every cloud engine, voice and translator | Off |
| Language | A code like en-US, or **Auto**. Azure needs a code. Vosk listens in its model's language | see app |
| Names and special words | Names or avatar words, comma or line separated. Deepgram and AssemblyAI use them as hints (AssemblyAI up to 100), Vosk only if limited to them | empty |
| Limit Vosk to these names | Vosk hears only the words in the box. Leave off for normal dictation | Off |
| Skip phantom phrases | Drops phrases an engine invents from silence, like "Thanks for watching". On by default for Whisper-style engines | On for Whisper-style |
| More phrases to skip | Whole phrases to drop, one per line, exact match | empty |
| Word corrections | Fixes words your engine often mishears | link |
| Wait for whole sentences | Other outputs wait until a sentence ends, as captions always do | see app |
| Pause that ends a sentence | 500 to 5000 ms of quiet before waiting words are sent | 2000 ms |
| Send early when the chatbox is full | Sends as soon as the words fill one chatbox message (144 bytes) | see app |
| Dictation engine / Dictation language | The engine for the mic beside typing fields. **Automatic** follows the engine above | Automatic |
| Deepgram: model, **Add punctuation**, **Hide swear words (Deepgram)** | Deepgram options | Nova-3 |
| AssemblyAI: **AssemblyAI data region** (Global, US, EU), **AssemblyAI model**, **Speed or accuracy**, **Detect the language**, **Special field**, **Context for the speech**, **Pause before a sentence ends**, **Longest pause before a sentence is forced to end**, **Voice sensitivity**, **Tell speakers apart**, **Most speakers to expect**, **Microphone distance**, **Hide personal details**, **How hidden details are written**, **Hide swear words (AssemblyAI)**, **Remember earlier sentences** | AssemblyAI options. EU keeps audio and text in the EU; account and usage data stay in the US | model, mode and the rest: see app |
| Azure: **Speech resource region** | Needs a region such as westeurope | none |
| ElevenLabs model | **Scribe v2** or **Scribe v1** | Scribe v2 |

**Where it goes** (card 3 of the Setup tab, also under Captions and speech output):

| Setting | What it does | Default |
|---|---|---|
| Captions to | **VRChat chatbox** or **In MagicChatbox** | VRChat chatbox |
| Also show in the caption window | Opens or closes the caption window for this session | Off |
| New phrases | **Add to the same line** or **Replace the last one** | Add to the same line |
| Show Speaking... while I talk | For engines that only return finished phrases | On |
| Keep on screen | 1 to 60 seconds | 6 s |
| Captions shown at once | 1 to 3, newest first, in the chatbox | 1 |
| Lines in the caption window | 1 to 6 | 2 |
| Show unfinished words | Other players see your words while you speak, mistakes included | On for a new profile |
| Mark unfinished words with | **Dots after the words** or **Brackets around the words** | Dots |
| When translating, show | **Two lines** or **The translation in brackets** | Two lines |
| Split long captions into pages | Long captions are shown in parts | see app |
| Pause captions while I am muted in VRChat | Nothing is captioned or spoken while VRChat says you are muted | Off |
| Read back before sending | Holds each phrase until you unmute in VRChat (needs VRChat mic control) | Off |
| Cancel window | 1 to 5 s. Talk again within it to cancel the waiting message | 2 s |
| Drop a waiting message after | 5 to 600 s. A message is never sent late | 30 s |
| Hide swear words in captions | Stars for most letters of English swear words in captions only. Works with every engine | Off |
| Extra words | More words to hide | empty |
| Speak on | **Headphones**, **VRChat mic** or **Both** | Headphones |
| Voice / Choose a voice | The speaking voice | none |
| Speech volume | 0 to 100 percent | see app |
| If the voice fails, use the Windows voice | Fallback spoken on this PC, never sent to another service | Off |
| Windows voice speed (-10 to 10), Windows voice volume | For the Windows voice | see app |

</details>

## Accounts and downloads

Page **Options > Voice and AI > Accounts and downloads**. Allow **Internet Access** in **Options > Privacy and safety** first (only for downloads and online features).

<details>
<summary><b>Cloud accounts</b>: keys for online engines, voices, AI and translation</summary>

![Accounts and downloads, Cloud accounts](images/app/t-voice-provider-accounts--cloud-accounts.webp)

**Show accounts for** chips filter the list: **All**, **Speech to text**, **Text to speech**, **Translation**, **AI processing**.

| Card | Used for | What you do |
|---|---|---|
| OpenAI account | Speech to text, voices, AI processing | **Connect with OpenAI** and add your API key (shows **Not connected** until then). **Terms of use** and **My usage** open in your browser |
| Google Gemini | AI processing and text to speech (one shared key) | **Paste API key** |
| Anthropic Claude | AI processing | **Paste API key** |
| Deepgram | Speech to text and text to speech (one shared key) | **Paste API key** |
| DeepL | Translation. Translated words are sent to DeepL | **Paste API key** |
| AssemblyAI | Live speech to text, text to speech, AI processing (one key; pick the region in Voice setup) | **Paste API key** |
| Azure Speech | Speech to text and voices | **Paste API key** and a region |
| Grok (xAI) | Speech to text and voices | **Paste API key** |
| ElevenLabs | Speech to text and voices | **Paste API key** |

After saving, press a check button such as **Check speech output** or **Check AI processing**. The provider may charge a tiny amount. Keys stay on your PC and are never shown again.

</details>

<details>
<summary><b>Local models: All</b>: every model that runs on this PC</summary>

![Accounts and downloads, Local models, All](images/app/t-voice-languages.webp)

</details>

<details>
<summary><b>Local models: Speech to text</b></summary>

![Local models, Speech to text](images/app/t-voice-provider-accounts--speech-to-text.webp)

| Card | What it is | Size |
|---|---|---|
| Rumble | English, Japanese, Chinese, Korean. **Download model** or **Use local files...** | about 476 MB |
| Whisper | Many languages. **Model size** picker (Fast, Balanced, Best). **Download model**, later **Delete model...** | 60 to 574 MB |
| Vosk | US English by default, one small model per language. Checked before use. **Download model**, **Use local files** | about 55 MB |

Cards show **Not installed** until you download. No account needed.

</details>

<details>
<summary><b>Local models: Text to speech</b></summary>

![Local models, Text to speech](images/app/t-voice-provider-accounts--text-to-speech.webp)

| Card | What it is | Size |
|---|---|---|
| Qwen | English, Japanese, Mandarin Chinese, Korean. **Download model** | up to 1.25 GB |
| Phonon | English. Shows **Unavailable** in builds that do not include it | about 65 MB |

</details>

<details>
<summary><b>Local models: Translation</b></summary>

![Local models, Translation](images/app/t-voice-provider-accounts--translation.webp)

| Card | What it is | Size |
|---|---|---|
| Hy-MT3 | Offline translation. **Download model** or **Use local files...** | about 1.37 GB |

</details>

<details>
<summary><b>Local models: AI processing</b></summary>

![Local models, AI processing](images/app/t-voice-provider-accounts--ai-processing.webp)

| Setting | What it does | Default |
|---|---|---|
| Find installed models | Starts looking for AI and speech models already in Ollama | button |
| Model to install | A model Ollama can download for you (for example Qwen 3.5 2B, about 3 GB) | Qwen 3.5 2B |
| Download model | Downloads the chosen model through Ollama | button |

Start Ollama first. LM Studio also works as a local AI provider.

</details>

## Languages, prompts and voices

<details>
<summary><b>Languages</b>: what each engine covers</summary>

A table of languages with the engines that cover them: **ready on this PC**, **supported, needs setup** or **not available**. **Show only what I can use now** hides the rest. Whisper listens in all of them. Vosk and Windows speech need a language model on this PC (**Install** or **Uninstall** a Vosk model; the install shows the exact download and asks first). DeepL needs a key; Persian, Hindi and Vietnamese are translated by AI or Hy-MT3 only. **Apply** changes your workflow, and a line afterwards lets you undo it.

</details>

<details>
<summary><b>Prompts</b>: saved instructions for the AI</summary>

A prompt is a saved instruction for how to rewrite a line. Use it from the **+** menu in Chat or as a step in a workflow.

| Setting | What it does | Default |
|---|---|---|
| Built in | Ready-made prompts. Cannot be changed: **Make a copy** to adjust one | n/a |
| My prompts | Your own. Fields **Name** and **Instruction**, then **Save**, **Delete** | none |
| Try on sample line | Runs it once on a sample. Nothing is saved or sent to VRChat | button |

</details>

<details>
<summary><b>Voices</b>: browse, test and choose a voice</summary>

Opened from **Choose a voice...**. Search, filter by language (**All languages**), star favourites. **Test this voice** plays one short line on your headphones after you confirm. **Use in my active workflow** saves your choice. Voices from your own account load after you add the key and allow Internet access.

| Voice type | Offline or cloud |
|---|---|
| Windows voice | Offline |
| Ollama speech model | Offline |
| Qwen (download) | Offline |
| OpenAI, Deepgram, AssemblyAI, Grok, Gemini, Azure Speech, ElevenLabs | Cloud. Needs a key and Internet Access |
| TikTok voice | Cloud, no key. Your text goes to a free relay, not to TikTok: do not use it for private text |

> [!WARNING]
> OpenAI speaking models (tts-1, tts-1-hd and gpt-4o-mini-tts) retire on 6 January 2027. If you use an OpenAI voice, pick another provider before then.

</details>

## Live captions, caption window and OBS

<details>
<summary><b>Live speech: Live captions</b></summary>

![Live speech, Live captions](images/app/t-voice-captions-page.webp)

The caption window is its own small window and never takes the keyboard from VRChat.

| Setting | What it does | Default |
|---|---|---|
| Set up speech to text / Open Chat | Shortcuts | buttons |
| Show the caption window | Opens the window. It closes when you exit | Off |
| Show captions in | **Own window** or **Docked in the Live panel** | Own window |
| Pop out caption settings | Opens these settings beside the window | button |
| Hide window controls in OBS | Hides buttons, border and resize handle | Off |
| OBS connection settings | Window Capture needs no OBS connection | link |
| Pin the caption window | Mouse passes through; turn off here to move or close it | Off |
| Show a test caption / Reset position | Checks the window, puts it back | buttons |
| Theme | Dark, Light, Green screen, Broadcast, Subtitle, Neon, Paper, High contrast, Custom | Dark |
| Font size, Opacity, Lines, Clear after | 12 to 96 pt, 20 to 100 percent, 1 to 6 lines, 0 to 120 s | 28 pt, 85 percent, 2 lines, 6 s |
| Keep the window on top, Show the translation line | | On, On |
| Background | **Solid**, **Gradient**, **Transparent**, **Chroma green (for OBS)**, **Chroma magenta (for OBS)** | Solid |
| Text reveal, New lines arrive | **All at once**, **Typewriter**, **Word by word**; **At once**, **Fade in**, **Slide in**, **Pop**, **Glow in** | All at once, At once |
| Font family, Weight, Italic, Alignment, Letter spacing, Line spacing, Corner radius, Padding, Outline, Shadow, Label before each line | Look details | see app |
| Saved looks | **Save this look**, **Apply a saved look**, **Delete the chosen look** (up to 8) | none |
| Size | **960 by 120**, **1280 by 160**, **1920 by 200**, or **Custom (drag to size)** | Custom |
| Lock the window in place, Snap to screen edges | Position helpers | see app |

OBS: add a **Window Capture** source and choose **MagicChatbox Captions**. For a see-through background use **Chroma green (for OBS)** and add a Chroma Key filter. Keep the window open, not minimized.

</details>

<details>
<summary><b>Live speech: Speech to speech</b></summary>

Pick a voice and where your spoken words play (**Speak on**: **Headphones**, **VRChat mic** or **Both**). To send the voice into VRChat use a virtual cable such as VB-Cable (MagicChatbox does not include one):

1. Install the cable. Restart Windows if asked.
2. Audio tab, **Devices and routing**: set **My playback device** to your headphones and **Send to VRChat through** to the cable input (for example CABLE Input).
3. In VRChat choose the cable output (CABLE Output) as your microphone.
4. Press **Check VRChat mic**, then **Send tone to VRChat**.
5. On the **Live** chip press **Start mix**. Keep **Output** on **Synthesized speech**.
6. Set **Speak on** to **VRChat mic** or **Both**.

</details>

## Soundboard and transcribing

<details>
<summary><b>Soundboard</b></summary>

![Options, Soundboard](images/app/t-voice-soundboard.webp)

| Setting | What it does | Default |
|---|---|---|
| Record my voice | Records up to 60 seconds. Listen before you save | button |
| Clip | Pick a saved clip | none |
| Add audio file... | WAV or MP3, up to one minute and 16 MB each, 24 clips at most | button |
| Play for me | Plays for you only | button |
| Send clip to VRChat | Needs the mix started | button |
| Remove... | Deletes the soundboard's copy; the source file stays | button |
| Clips during speech | **Lower clip volume**, **Wait for speech to finish** or **Interrupt speech** | Lower clip volume |
| Let reactions play soundboard clips | Reactions play clips through the live mix | Off |
| Open automations | Automations can play the same clips | link |

</details>

<details>
<summary><b>Transcribe a recording</b></summary>

![Transcribe a recording](images/app/t-voice-transcribe.webp)

| Setting | What it does | Default |
|---|---|---|
| Recording | Drop an audio or video file or press **Choose file...** | none |
| Transcribe with | **AssemblyAI (online)** or **Whisper on this PC (free, private)** | Whisper |
| Language | **Detect automatically** or a language | Detect automatically |
| Download Whisper (200 MB) | Downloaded once; audio never leaves your PC | button |
| Transcribe | Starts. The transcript shows with timestamps and a search box | button |

AssemblyAI is online: it needs your key and Internet access, and it uploads the whole file only after you confirm (**Upload and transcribe**). While Whisper transcribes a file, live local speech and local voices are paused. The transcript can be placed in your Chat draft.

</details>

## What gets sent
<details>
<summary>What leaves your PC</summary>

| Feature | What leaves your PC |
|---|---|
| Offline engines and local voices | Nothing |
| Online speech engine | Your mic audio while listening, only to the provider you picked |
| Online voice | The text to speak, only to that provider |
| Online clean up or translate | The text, only to that provider |
| Model download | The file request, only when you ask |
| AssemblyAI file transcription | The whole recording, after you confirm |

In the VRChat chatbox only your finished words appear, plus unfinished words if **Show unfinished words** is on.

Reactions can start from what you say only if you turn on **Let reactions start from what I say** in **Options > Privacy and safety > AI access** (off by default). Steps that go online also need **Allow AI access** and **Share what I say**.

</details>

## Recipes

<details>
<summary><b>Stream with live captions in OBS</b></summary>

1. Voice > Setup: engine **Windows speech** or **Whisper**, tick **Caption window (for OBS)**.
2. Open **Live speech > Live captions**, set **Hide window controls in OBS** on.
3. In OBS add **Window Capture** and pick **MagicChatbox Captions**.
4. Optional: set the background to **Chroma green (for OBS)** and add a Chroma Key filter.
5. Chat > **Mode** > **Captions in VRChat**, **Start captions**.

</details>

<details>
<summary><b>Talk in English, show Japanese captions</b></summary>

1. Card **2. Change my words**: choose **Translate my words**, set **Translate to** Japanese, **Translate with** DeepL, an AI provider or Hy-MT3 ([DeepL key](Accounts-and-Keys-Guide#deepl)).
2. Under **When translating, show** pick **Two lines** or **The translation in brackets**.
3. Start captions and talk.

</details>

<details>
<summary><b>Let a voice speak for you in VRChat</b></summary>

1. Install a virtual cable and follow **Speech to speech** above.
2. **Choose a voice...** (a Windows voice needs no account).
3. **Speak on** = **VRChat mic**, **Start mix**, switch Chat to **Speak in VRChat**.
4. Turn on **Mute and unmute my VRChat mic for me** and **Read back before sending** if you want to check phrases first.

</details>

<details>
<summary><b>Dictate, edit, then send</b></summary>

1. Chat > **Mode** > **Type for me**, **Start typing**.
2. Say your line; it lands in the draft.
3. Use **Translate before sending** or **Rewrite before sending** in Chat, then send.

</details>

## Troubleshooting

<details>
<summary><b>Nothing appears in VRChat</b></summary>

Check OSC is Enabled in VRChat, **Chatbox output** is on, **Send to my VRChat chatbox** is ticked in the **Mode** menu, then press **Start captions**.

</details>

<details>
<summary><b>The engine badge says Needs key, Needs download, Internet access is off or Blocked by Offline only</b></summary>

Add the key in **Cloud accounts**; download the model in **Local models**; allow **Internet Access** in **Privacy and safety**; or press **Turn off Offline only** / pick an offline engine.

</details>

<details>
<summary><b>No speech heard, or the app says to raise Sensitivity</b></summary>

Raise **Sensitivity**, check the mic is not muted in Windows, and try **Test microphone**.

</details>

<details>
<summary><b>Not sent: you are muted in VRChat, or the chatbox is off</b></summary>

Unmute in VRChat or turn off **Pause captions while I am muted in VRChat**. Turn on **Chatbox output**.

</details>

<details>
<summary><b>The voice is silent in VRChat</b></summary>

Set the cable output as your VRChat mic, press **Start mix**, keep **Output** on **Synthesized speech**, and set **Speak on** to **VRChat mic** or **Both**.

</details>

<details>
<summary><b>OBS shows no captions</b></summary>

Keep the caption window open and not minimized, and pick **MagicChatbox Captions** in Window Capture.

</details>

<details>
<summary><b>The provider rejected the key</b></summary>

Paste the key again in **Cloud accounts** and check it. Never share your keys.

</details>

Still stuck? Press **Help > Create support report**. It makes a ZIP file that the app never uploads. Check it, then share it. **Disable AI and speech** (**Options > General > Chatting**) removes dictation, AI editing, translation and spoken replies after a restart. Hotkeys for **Start or stop dictating**, **Turn live captions on or off** and **Stop speaking** have no key until you set one in **Options > Hotkeys**.

## Related
[Chatbox](Chatbox-Guide) · [Reactions](Reactions-Guide) · [Soundpad](Soundpad-Guide) · [Voicemod](Voicemod-Guide) · [OBS](OBS-Guide) · [Privacy and permissions](Privacy-and-Permissions) · [Troubleshooting](Troubleshooting-Guide) · [Accounts and keys](Accounts-and-Keys-Guide#openai)
