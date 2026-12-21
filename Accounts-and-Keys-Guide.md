# Accounts and Keys Guide

[Home](Home) › [All guides](Guide-Directory) › Help

> **In short:** Most of MagicChatbox needs no account at all. A few features need an account or a key from another company. Find your goal in the table, open that one expander and follow the steps. Keys are saved encrypted for your Windows account and never shown again.

## Which do I need?

| I want to... | Get this | Cost |
|---|---|---|
| Show my heart rate | [Pulsoid](#pulsoid) account (no key to paste) | Heart rate: see the Pulsoid site. Statistics need a paid plan |
| Show what I am playing, with Spotify controls | [Spotify](#spotify) app of your own (Client ID) and Spotify Premium | Premium needed |
| Show music without any sign-in | Nothing. Use **Media link** ([Music and Media](Music-and-Media-Guide)) | Free |
| Show Twitch viewers and followers | [Twitch](#twitch) app plus an access token | Free |
| Show who talks in Discord | Nothing. [Discord](#discord) works with the built-in app | Free |
| Rewrite or translate my chat with AI | An AI key: [OpenAI](#openai), [Anthropic Claude](#anthropic-claude), [Google Gemini](#google-gemini), [xAI Grok](#xai-grok), or a [local model](#local-models) | Cloud keys are billed or limited by the provider; local is free |
| Turn speech into text online | [AssemblyAI](#assemblyai), [Deepgram](#deepgram), [Azure Speech](#azure-speech), [ElevenLabs](#elevenlabs) or [OpenAI](#openai) | Provider's plan |
| Speak with a cloud voice | [ElevenLabs](#elevenlabs), [OpenAI](#openai), [Azure Speech](#azure-speech), [Deepgram](#deepgram), [AssemblyAI](#assemblyai), [Gemini](#google-gemini) or [Grok](#xai-grok) | Provider's plan |
| Translate with DeepL | [DeepL](#deepl) API key | Free plan exists |
| Speak or write with nothing leaving my PC | [Local models](#local-models) | Free |
| Control OBS | Nothing but OBS itself ([OBS](#obs-studio)) | Free |
| Control Voicemod | The Voicemod app (an own key is optional, [Voicemod](#voicemod)) | Voicemod's own plans |
| Show weather | Nothing ([Weather](#weather)) | Free |
| Show my osu! song | The tosu app ([osu!](#osu)) | Free |

![Online accounts with provider filters for each voice step](images/app/voice-accounts.png)

## Quick start

1. Open the **Which do I need?** table and pick your goal.
2. Allow **Internet Access** in **Privacy and safety** if the feature goes online (see [Privacy and Permissions](Privacy-and-Permissions)).
3. Open the matching expander below and follow its numbered steps.
4. Paste the key where the expander says, then press the check or connect button.
5. Done when the page shows **Connected**, **Configured** or a green status.

## Where keys go

- **Voice and AI** — Search settings for **Online accounts**. Filter by **Hear me**, **Improve**, **Translate** or **Speak**. Select **Connect** on the provider card. Return to [Voice](Voice-and-AI-Guide) to choose it for the matching step.
- **Everything else** is set on that feature's own Options page (Spotify, Twitch, Heart rate, Discord, OBS, Voicemod).

> [!NOTE]
> Prices and free plans belong to the providers and change. This guide says what is free only where the provider's own site said so. Check the provider's pricing page before you pay.

## AI and speech providers

<a id="openai"></a>
<details>
<summary><b>OpenAI</b>: AI text (rewrite and translate), speech to text and voices</summary>

**Unlocks:** AI text (rewrite, translate, check), speech to text and text to speech through OpenAI. One key does all of it.

**Free or paid:** the OpenAI page I checked does not state a free tier. Billing is done by OpenAI on your account (the card in the app says "OpenAI bills your account for these features").

**Get it**
1. Sign in at <https://platform.openai.com/>.
2. Open <https://platform.openai.com/settings/organization/general> and copy your **Organization ID**.
3. Open <https://platform.openai.com/settings/organization/api-keys>.
4. Create a standard secret key (not an Admin key) and copy it at once.

Open **Online accounts → OpenAI → Connect**. Paste the key into the connection form. After connecting, select **OpenAI** in the matching step on the **Voice** page.

**Gotcha:** connecting sends one small test request to OpenAI, which can be billed.

Used by: [Voice and AI](Voice-and-AI-Guide).

</details>

<a id="anthropic-claude"></a>
<details>
<summary><b>Anthropic Claude</b>: AI text (rewrite and translate)</summary>

**Unlocks:** AI text (rewrite, translate, short edits) with Claude models.

**Free or paid:** a paid API. I could not confirm a free tier on the official pages, so assume it is billed.

**Get it**
1. Go to <https://platform.claude.com/> and sign in or create an account.
2. Open the API keys page (<https://platform.claude.com/keys/api-keys>; the docs at <https://platform.claude.com/docs/en/get-api-key> describe it).
3. Press **Create key**, name it and create it.
4. Copy the full key at once. The console shows it only once.

Open **Online accounts → Anthropic Claude → Connect**. Paste the key into the connection form. After connecting, select **Anthropic Claude** in the matching step on the **Voice** page.

**Gotcha:** if **Create key** is missing or greyed out, your role or your organization may not allow creating keys.

Used by: [Voice and AI](Voice-and-AI-Guide).

</details>

<a id="google-gemini"></a>
<details>
<summary><b>Google Gemini</b>: AI text (rewrite and translate) and a Gemini voice</summary>

**Unlocks:** AI processing and text to speech with one shared key.

**Free or paid:** Google's docs say a free tier exists; setting up billing gives the paid tier.

**Get it**
1. Sign in to Google AI Studio with a Google account: <https://aistudio.google.com>.
2. Open <https://aistudio.google.com/api-keys> (Google's guide: <https://ai.google.dev/gemini-api/docs/api-key>).
3. Press **Create API key** and copy it.

Open **Online accounts → Google Gemini → Connect**. Paste the key into the connection form. After connecting, select **Google Gemini** in the matching step on the **Voice** page.

**Gotcha:** a brand-new key can answer HTTP 401 for about a minute. Wait and try again.

Used by: [Voice and AI](Voice-and-AI-Guide).

</details>

<a id="xai-grok"></a>
<details>
<summary><b>xAI Grok</b>: AI text (rewrite and translate), speech and voices</summary>

**Unlocks:** speech to text, AI processing and text to speech with Grok.

**Free or paid:** xAI's quickstart says to load credits before making calls. No free credit was mentioned.

**Get it**
1. Go to <https://console.x.ai> and sign up.
2. Load credits on the account.
3. Open <https://console.x.ai/team/default/api-keys> and generate a key.
4. Copy it at once.

Open **Online accounts → Grok by xAI → Connect**. Paste the key into the connection form. After connecting, select **Grok by xAI** in the matching step on the **Voice** page.

**Gotcha:** the account needs credits before the first call works.

Used by: [Voice and AI](Voice-and-AI-Guide).

</details>

<a id="assemblyai"></a>
<details>
<summary><b>AssemblyAI</b>: live speech to text, voice and AI</summary>

**Unlocks:** live and file speech to text, text to speech and AI processing. One key, three jobs.

**Free or paid:** AssemblyAI's billing page says new accounts get free credits for speech features and that no card is needed. Its support pages disagree on whether a card is needed to upgrade, and the AI gateway is not covered by the credits.

**Get it**
1. Sign up at <https://www.assemblyai.com/dashboard/signup>.
2. In the dashboard, open **Workspace > Manage > API Keys** (path from AssemblyAI's FAQ; the menu may differ).
3. Press **Create New API Key** and copy it.

Open **Online accounts → AssemblyAI → Connect**. Paste the key into the connection form. After connecting, select **AssemblyAI** in the matching step on the **Voice** page.

**Gotcha:** when the balance reaches zero without auto-pay, AssemblyAI pauses access until you add credit. MagicChatbox shows "Add credit in the AssemblyAI dashboard".

Used by: [Voice and AI](Voice-and-AI-Guide).

</details>

<a id="deepgram"></a>
<details>
<summary><b>Deepgram</b>: speech to text and voices</summary>

**Unlocks:** speech to text and text to speech with one shared key.

**Free or paid:** Deepgram's quickstart says signup is free and includes free credit. Whether that credit expires is not confirmed on the official page, so check your Console billing page.

**Get it**
1. Create an account at <https://console.deepgram.com/signup>.
2. In the Console, create an API key and copy it at once.

Open **Online accounts → Deepgram → Connect**. Paste the key into the connection form. After connecting, select **Deepgram** in the matching step on the **Voice** page.

**Gotcha:** speech and text go to `api.deepgram.com` only while you pick Deepgram.

Used by: [Voice and AI](Voice-and-AI-Guide).

</details>

<a id="azure-speech"></a>
<details>
<summary><b>Azure Speech</b>: speech to text and voices (key plus region)</summary>

**Unlocks:** speech to text and Azure text to speech voices. Needs a key and a region.

**Free or paid:** needs an Azure subscription. Microsoft lists a free F0 tier, but I could not confirm its limits on a page I read; check <https://azure.microsoft.com/pricing/details/speech/>.

**Get it**
1. Create or sign in to an Azure subscription (<https://azure.microsoft.com/pricing/purchase-options/azure-account>).
2. In the Azure portal, create a Speech resource.
3. Open the resource's **Keys and Endpoint** page.
4. Copy one key and note the region (the place the resource lives, for example `westeurope`).

Open **Online accounts → Azure Speech → Connect**. Enter the key and region from the same Speech resource. After connecting, select **Azure Speech** in the matching step on the **Voice** page.

**Gotcha:** the region must be the one where the resource was created. A mismatch makes the check fail.

Used by: [Voice and AI](Voice-and-AI-Guide).

</details>

<a id="elevenlabs"></a>
<details>
<summary><b>ElevenLabs</b>: natural voices and speech to text</summary>

**Unlocks:** text to speech voices and speech to text with one key.

**Free or paid:** ElevenLabs lists a free plan with a monthly allowance (see <https://elevenlabs.io/pricing/api>; the numbers on that page are undated, so read it before you rely on them).

**Get it**
1. Sign in at <https://elevenlabs.io/>.
2. Open <https://elevenlabs.io/app/developers/api-keys>.
3. Create a key and copy it at once.

Open **Online accounts → ElevenLabs → Connect**. Paste the key into the connection form. After connecting, select **ElevenLabs** in the matching step on the **Voice** page.

**Gotcha:** on the free plan, ElevenLabs' pricing page says Voice Library voices cannot be used through the API. Use a voice from your own library.

Used by: [Voice and AI](Voice-and-AI-Guide).

</details>

<a id="deepl"></a>
<details>
<summary><b>DeepL</b>: translation</summary>

**Unlocks:** translating short text when you choose DeepL as the translator.

**Free or paid:** DeepL has an API Free plan and a Pro plan. A normal DeepL Translator account does not give API access.

**Get it**
1. Sign in or create a DeepL account and choose an API plan on <https://www.deepl.com/pro-api>.
2. Open <https://www.deepl.com/your-account/keys> (the **API Keys** tab).
3. Create a key and copy it. Free keys end in `:fx`.

Open **Online accounts → DeepL → Connect**. Paste the key into the connection form. After connecting, select **DeepL** in the matching step on the **Voice** page.

**Gotcha:** MagicChatbox sends keys ending in `:fx` to `api-free.deepl.com` and other keys to `api.deepl.com`, so a key must match its plan.

Used by: [Voice and AI](Voice-and-AI-Guide).

</details>

<a id="local-models"></a>
<details>
<summary><b>Local models</b>: no account, nothing leaves your PC</summary>

**Unlocks:** speech, translation and AI text that run on this PC (Vosk, Whisper, Windows speech, Ollama, LM Studio).

**Free or paid:** free to run. Nothing is sent online while you use them.

**Get it**
1. Search for **Local models**. Choose the task, language and size, then select **Download** or **Use local files**.
2. For Ollama: install it from its site and start it. MagicChatbox talks to `http://127.0.0.1:11434/` by default.
3. For LM Studio: install it, load a model and start its local server. MagicChatbox's LM Studio default is `http://127.0.0.1:1234/v1/`. LM Studio has a card in **Online accounts** where you can paste a token, but only if your server asks for one.
4. Open **Voice → Improve** and select **Ollama** or **LM Studio**. Choose a model that your local server has loaded.

**Gotcha:** switching off Ollama's cloud features in Ollama also removes its cloud models and web search. Check Ollama's own FAQ (<https://docs.ollama.com/faq>).

Used by: [Voice and AI](Voice-and-AI-Guide).

</details>

<a id="other-openai-compatible-services"></a>
<details>
<summary><b>Another OpenAI-compatible service</b>: your own address</summary>

**Unlocks:** AI text through any service that speaks the OpenAI chat API.

**Free or paid:** depends on that service.

**Get it:** get the address and key from the service's own docs.

Open **Online accounts → OpenAI-compatible service → Connect**. Enter the service address and credentials requested in the connection form. After connecting, select **OpenAI-compatible service** in the matching step on the **Voice** page.

**Gotcha:** leave the address empty to use OpenAI itself. With an address set, your message and key go to that address, not to OpenAI.

</details>

## Music

<a id="spotify"></a>
<details>
<summary><b>Spotify</b>: now playing and playback buttons</summary>

![Options, Spotify, Connect](images/app/t-spotify--connect.webp)

**Unlocks:** the Spotify line in your chatbox, the Spotify panel, and play, pause and skip.

**Free or paid:** registering the developer app is free. The app owner needs Spotify Premium, and MagicChatbox also says its playback features need Premium and an active Spotify device. No Premium? Use **Media link**, which needs no sign-in.

**Get it**
1. In MagicChatbox open **Options > Spotify > Connect** and find **Return address**. Press **Copy**. It is `http://127.0.0.1:7387/callback/`.
2. Open <https://developer.spotify.com/dashboard> (the page has an **Open the Dashboard** button) and press **Create app**.
3. Give it a name and a description.
4. Paste the return address into **Redirect URIs** exactly as shown, then add and save it.
5. Accept the terms and save.
6. Open the app's **Settings** and copy the **Client ID**. It is public, not a secret.

**Paste it:** back in MagicChatbox press **Connect Spotify**. The setup window opens. Paste your **Client ID** there, then say yes in your browser. The page then shows **Connected**; press **Check connection** to verify.

**Gotcha:** the address must match exactly: `127.0.0.1` (not `localhost`) and the slash at the end.

Used by: [Spotify](Spotify-Guide), [Music and Media](Music-and-Media-Guide).

</details>

<a id="osu"></a>
<details>
<summary><b>osu!</b>: your song and results via tosu</summary>

![Options, osu!, Connect](images/app/t-osu--connect.webp)

**Unlocks:** the current osu! song, map and results in your chatbox.

**Free or paid:** no account or key. You need the free community app tosu, which is not an official osu! product.

**Get it**
1. Download the latest tosu from <https://github.com/tosuapp/tosu/releases>.
2. Install and start tosu, then start osu!.
3. In MagicChatbox open **Privacy and safety** and allow **osu! telemetry**.

**Paste it:** nothing to paste. Open **Options > osu!** and turn it on.

**Gotcha:** tosu must be running before you play, or MagicChatbox has nothing to read.

Used by: [osu!](Osu-Guide).

</details>

## Streaming

<a id="twitch"></a>
<details>
<summary><b>Twitch</b>: viewers, followers, announcements</summary>

![Options, Twitch, Connect](images/app/t-twitch--connect.webp)

**Unlocks:** Twitch viewer count, followers and game in your chatbox, and optional announcements and shoutouts.

**Free or paid:** MagicChatbox's own text calls the developer app and the token generator free. The official Twitch pages I read state no price.

**Get it**
1. Sign in at <https://dev.twitch.tv/console> with a Twitch account that has a verified email and two-factor sign-in on.
2. Open **Applications** and register a new application with a unique name. Add an OAuth Redirect URL, pick a category and press **Create**.
3. Press **Manage** on your app and copy the **Client ID**.
4. In MagicChatbox press **Open the token page**. It opens twitchtokengenerator.com, a third-party site (not Twitch) that makes your access token. Ask for `moderator:read:followers`, plus `moderator:manage:announcements` and `moderator:manage:shoutouts` if you want those.

**Paste it:** **Options > Twitch > Connect**. Type your **Channel name**. Paste the **Client ID** and press **Save Client ID**. Paste the token into **Access key** and press **Save access key**. Then press **Check and connect**.

**Gotcha:** without the `moderator:read:followers` permission the token still works, but the follower count will not show.

Used by: [Twitch](Twitch-Guide).

</details>

<a id="discord"></a>
<details>
<summary><b>Discord</b>: voice call status and your activity</summary>

![Options, Discord, Connect](images/app/t-discord--connect.webp)

**Unlocks:** who is speaking, mute and deafen state, and your VRChat activity on Discord.

**Free or paid:** free. You need a Discord account. The built-in Application ID works, so most people need no custom app.

**Get it (only for your own app)**
1. Open <https://discord.com/developers/applications> and sign in.
2. Create a new application.
3. Copy its **Application ID**.

**Paste it:** **Options > Discord > Connect**. Press **Connect with Discord** and approve in your browser. For your own app, open **Custom Discord app** and paste into **Custom Discord Application ID**.

**Gotcha:** if you add redirect addresses in the portal they must match exactly. For most people the built-in ID is simpler.

Used by: [Discord](Discord-Guide).

</details>

<a id="tiktok"></a>
<details>
<summary><b>TikTok</b>: text to speech voices and Live</summary>

**Unlocks:** TikTok text to speech voices and TikTok Live viewers and gifts.

**Free or paid:** MagicChatbox asks for no key for the TikTok voices. TikTok has no official public developer sign-up for Live chat that I could find, so I cannot give steps. The TikTok voices are a relay for TikTok's voices, not TikTok's own server.

**Paste it:** nothing to paste for the voices. Turn on **TikTok text to speech** in Voice and AI settings. For Live setup follow the [TikTok Live guide](TikTok-Live-Guide).

**Gotcha:** features built on unofficial connections can stop working when TikTok changes.

</details>

## Heart rate

<a id="pulsoid"></a>
<details>
<summary><b>Pulsoid</b>: your heart rate</summary>

![Options, Heart rate, Connect](images/app/t-heart-rate--connect.webp)

**Unlocks:** your heart rate in the chatbox and on your avatar, zones, calories and the optional tracker battery.

**Free or paid:** there is no key to paste. Pulsoid's pricing page did not load for me, so I cannot give plan prices. MagicChatbox says Pulsoid statistics (highest, lowest, average) need a paid Pulsoid plan, and that heart rate itself does not. See [the Pulsoid discount guide](Unlock-a-15%25-Discount-on-Pulsoid's-BRO-Plan) for the BRO offer.

**Get it**
1. Create a Pulsoid account and install the Pulsoid app on your phone or watch with a heart-rate device. Compatible devices: <https://www.blog.pulsoid.net/monitors>.
2. In MagicChatbox allow **Internet Access** in **Privacy and safety**.

**Paste it:** nothing to paste. Open **Options > Heart rate > Connect**, press **Connect with Pulsoid** and approve in your browser. The page then says "Pulsoid is connected on this PC." Press **Disconnect Pulsoid** to sign out.

**Gotcha:** if you signed in before tracker battery was added, press **Sign in with Pulsoid again** to see the battery.

Used by: [Heart Rate](Heart-Rate-Guide).

</details>

## Other

<a id="obs-studio"></a>
<a id="obs"></a>

<details>
<summary><b>OBS Studio</b>: scenes, recording and streaming</summary>

![Options, OBS](images/app/t-obs.webp)

**Unlocks:** scene, recording and streaming status in your chatbox. Reactions can switch scenes or start recording only if you allow it.

**Free or paid:** free. No account. OBS's built-in WebSocket server needs OBS 28 or newer.

**Get it**
1. Update OBS Studio to version 28 or newer.
2. In OBS open the **Tools** menu and then the WebSocket server settings dialog.
3. Enable the WebSocket server, and set a password if authentication is on.
4. Note the **Server Port** shown there. The dialog title differs between OBS builds.

**Paste it:** **Options > OBS**. Put the port into **The port OBS listens on** (under **Advanced**) and the password into **OBS WebSocket password**, then press **Save password**. Allow OBS Studio in **Privacy and safety**.

**Gotcha:** the default port was not consistent across the sources I read. Copy the number from the OBS dialog instead of guessing.

Used by: [OBS](OBS-Guide).

</details>

<a id="voicemod"></a>
<details>
<summary><b>Voicemod</b>: voices, soundboard and mic control</summary>

![Options, Voicemod](images/app/t-voicemod.webp)

**Unlocks:** control of the Voicemod desktop app from MagicChatbox: voices, soundboard, mic mute and more.

**Free or paid:** MagicChatbox needs the Voicemod app installed and running. Voicemod's Control API is described as free on its developer page. MagicChatbox has its own built-in key, so you only need your own if you want it.

**Get it (optional own key)**
1. Install and run Voicemod.
2. Fill in the Control API request form at <https://www.voicemod.net/developers>. The key is emailed to you.

**Paste it:** **Options > Voicemod**, section **Client key**: paste into **Paste the key here** and press **Save key**. **Forget key** removes it. With no saved key the built-in key is used.

**Gotcha:** it is not confirmed that an emailed developer key is the same kind of key MagicChatbox stores, so try the built-in key first.

Used by: [Voicemod](Voicemod-Guide).

</details>

<a id="weather"></a>
<details>
<summary><b>Weather</b>: no account</summary>

![Options, Weather](images/app/t-weather.webp)

**Unlocks:** the weather line in your chatbox.

**Free or paid:** no account and no key. Weather comes from Open-Meteo, which describes its free API as non-commercial use.

**Paste it:** nothing to paste. Open **Options > Weather**, turn it on and pick **Custom city**.

**Gotcha:** if you pick **Internet connection** as the place, MagicChatbox looks up your approximate location from your public IP with ipapi.co. Pick a city to avoid that.

Used by: [Time and Weather](Time-and-Weather-Guide).

</details>

## Recipes

<details>
<summary><b>Speak your own words in a cloud voice</b></summary>

1. Pick a voice provider in the table (for example [ElevenLabs](#elevenlabs)) and get its key.
2. Search settings for **Online accounts** and filter by **Speak**.
3. Select **Connect** on the provider card and enter the requested details.
4. On **Voice**, turn on **Speak** and choose the provider and a voice.
5. Preview a voice. If it fails, check the key and your Internet Access permission.

</details>

<details>
<summary><b>Translate what you say before it reaches the chatbox</b></summary>

1. Get a [DeepL](#deepl) key, or use an AI key from [OpenAI](#openai) or [Google Gemini](#google-gemini).
2. Find the provider in **Online accounts**, select **Connect** and enter the key.
3. In **Voice → Translate**, choose **DeepL** or select **Use my AI step** after configuring **Improve**. Choose the target language.
4. Start listening (see [Voice and AI](Voice-and-AI-Guide)).

</details>

<details>
<summary><b>A streamer set-up: OBS, Twitch and Discord together</b></summary>

1. Turn on the OBS WebSocket server ([OBS](#obs-studio)) and save its port and password.
2. Connect [Twitch](#twitch) with a Client ID and access key.
3. Press **Connect with Discord** ([Discord](#discord)).
4. In **Integrations** turn on the three tiles. Your chatbox now shows scene, viewers and call status.

</details>

<details>
<summary><b>Heart rate plus music in one chatbox</b></summary>

1. Connect [Pulsoid](#pulsoid).
2. Use [Spotify](#spotify) with your own Client ID, or **Media link** if you have no Premium.
3. In the Composer, add both lines (see [Heart Rate](Heart-Rate-Guide) and [Music and Media](Music-and-Media-Guide)).

</details>

## Troubleshooting

<details>
<summary><b>The Connect or Check button is greyed out</b></summary>

Allow **Internet Access** in **Privacy and safety**. Most online accounts need it.

</details>

<details>
<summary><b>A key does not work</b></summary>

1. Paste it again with **Paste API key** and run the card's **Check** button.
2. Make sure it is the right kind (for example a standard OpenAI key, a DeepL key that matches its plan).
3. For a brand-new Gemini key, wait a minute.
4. Check the provider's dashboard for credit or limits.

</details>

<details>
<summary><b>I pasted a key and cannot see it any more</b></summary>

That is on purpose. Keys are saved encrypted for your Windows account and never shown. Remove it with the card's **Remove** button and paste a new one. If you sign in to a different Windows account, paste it again.

</details>

## Related

[Voice and AI](Voice-and-AI-Guide) · [Spotify](Spotify-Guide) · [Twitch](Twitch-Guide) · [Heart Rate](Heart-Rate-Guide) · [OBS](OBS-Guide) · [Discord](Discord-Guide) · [Privacy and Permissions](Privacy-and-Permissions) · [Integrations](Integrations-Guide)

---

[← Home](Home)  ·  **[Settings](Updates-and-Settings-Guide) →**
