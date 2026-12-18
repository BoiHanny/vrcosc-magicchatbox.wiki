# Privacy and Permissions

> **In short:** MagicChatbox 1.1 does nothing that reaches outside itself until you allow the permission it needs. You pick them when you set up, and you can change any of them at any time under **Options**, **Privacy and safety**. The full wording is in the [Terms of Service](https://github.com/BoiHanny/vrcosc-magicchatbox/blob/master/Security.md).

> [!NOTE]
> Still on the Classic app (0.9.x)? The old page is kept at the bottom of this one, under [Classic 0.9.x](#classic-09x).

## How permissions work
- The first time a feature needs a permission, MagicChatbox asks. Choose **Allow and turn on**, or open **Privacy and safety**.
- At setup the list shows what MagicChatbox can reach. Most of it is already ticked (Media Session, Internet Access, AFK Sensor, Avatar Link, VRChat Log Reader, Voicemod). These start **unticked**: Window Activity, hardware monitoring, VR tracker battery, network statistics, the Soundpad bridge, VR performance and OBS Studio. Untick anything before you accept.
- A feature that needs a permission does not run until it is allowed. If you turn a permission off, the features that depend on it stop.
- Two checks are part of the Terms and are not optional permissions: the account check and the update check. See [What leaves your PC](#what-leaves-your-pc).

## The permissions

| Permission | Used by | What it allows |
|---|---|---|
| **Internet Access** | Spotify, Twitch, TikTok Live, Heart Rate, Lyrics lookup, Weather, Discord, voice and AI providers, webhooks | Making network requests to the services you use |
| **Media Session** | Media link, Lyrics | Reading what Windows reports as playing (title, artist, timing) |
| **Window Activity** | Window activity | Reading the front window and the program that owns it |
| **AFK Sensor** | Status and Away | Noticing that you have stopped using the PC |
| **Hardware monitoring** | PC stats | Reading CPU, GPU, RAM and VRAM sensors |
| **Network statistics** | PC stats | Reading network adapter throughput counters |
| **VR tracker battery** | VR | Reading battery levels from VR devices |
| **VR performance** | VR | Reading SteamVR compositor statistics |
| **VRChat Log Reader** | VRChat radar | Reading VRChat's local log files |
| **Avatar Link** | Avatar link | Reading and writing parameters on your VRChat avatar |
| **Soundpad bridge** | Soundpad | Talking to Soundpad's local remote control |
| **Voicemod control** | Voicemod | Talking to Voicemod's local control interface |
| **OBS Studio** | OBS | Talking to OBS Studio |

Some other integrations (VTube Studio, Home Assistant, Windows app audio) ask for their own permission the first time you turn them on, and show it on **Privacy and safety** next to the rest.

## What leaves your PC

Most permissions read local sensors, local files or programs on your PC, and what they read stays there. These are the things that do go out.

| What | When | Where it goes |
|---|---|---|
| **Account check** | After you accept the Terms and while VRChat is running. Part of the Terms, not a permission, so it runs whatever you allow | The ID of the VRChat account you are using goes to the MagicChatbox Monitoring and Ban API to check whether the account is banned. No display name, no log text, no settings |
| **Update check** | When MagicChatbox starts, about every six hours while it runs and when you press **Check for updates**, while the start-up check is on (it is by default). Part of the Terms, works with Internet Access off | GitHub's list of this project's releases. No account or personal data, and not the version you run. GitHub sees your IP address, as any website does |
| **Update download** | When you update. Installing and restarting always needs your action | This project's own GitHub releases. The file is checked against its published checksum and signature before it is installed |
| **Lyrics lookup** | While lyrics follow Spotify or Media link and **Internet Access** is allowed | LRCLIB (lrclib.net) receives the track title and artist, and the album and length when known. It also sees your IP address. Without Internet Access only your own .lrc files are used |
| **Voice and AI** | Only when you pick that provider for that job | The provider you chose (for example OpenAI, DeepL, Deepgram, ElevenLabs, Azure Speech, AssemblyAI, Gemini, Grok or Anthropic) receives what that job needs: the text, or the microphone audio or audio file you send it. Its own terms apply. Ollama and LM Studio run on this PC |
| **Services you connect** | Spotify, Twitch, TikTok Live, Discord, Pulsoid and the others, when you turn them on with Internet Access allowed | That service, under its own terms |
| **Your own webhooks** | When a reaction you set up fires | The web address you typed |

Internet Access does not mean everything is shared. Each feature only contacts its own service.

MagicChatbox has no account of its own. It does not upload crash reports, usage statistics or your data folder. Settings, statuses, history and the log stay on your PC; sign-in tokens and keys are encrypted for your Windows account, the rest of the folder is not.

## What other people can see

What MagicChatbox writes to your VRChat chatbox is shown by VRChat to the other people in your instance. That includes anything a feature puts there: a song and its lyrics, a heart rate, a status, PC stats.

Window titles are only shown if you allow Window Activity and turn titles on for a program. A title can be a file name, a video or a web page. Mark chat and browser apps **Private**. See [Window activity](Window-Activity-Guide).

## Worth a second thought
1. **Window Activity.** Titles can show file names, chats and pages. Titles stay off for every program until you switch them on, and a private program never shows one.
2. **VRChat Log Reader.** The log lists who joins and leaves your instance. It is read on your PC and is not sent to MagicChatbox. The account check is separate and does not use this permission.
3. **Heart Rate.** A health reading, shown to everyone who sees your chatbox.
4. **Voice and AI.** Audio and text go to the provider you chose.

## Turning a permission off
1. Open **Options**, **Privacy and safety**.
2. Switch off the permission you no longer want.
3. Features that depend on it stop.

## Classic 0.9.x
The old Classic app has its own permission list under **Options → Privacy**. In Classic, **Internet Access** covers Spotify, Twitch, TikTok Live, Heart Rate, Lyrics, Weather, IntelliChat, text to speech and dictation, and a permission you decline switches its integration back off. Everything above this heading is for MagicChatbox 1.1.

## Related
[Accounts and Keys](Accounts-and-Keys-Guide) · [Lyrics](Lyrics-Guide) · [Window activity](Window-Activity-Guide) · [Why closed source and security](Why-Closed-Source-and-Security) · [Home](Home)
