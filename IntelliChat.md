> [!NOTE]
> This page is for the **Classic app (0.9.x)**. Using MagicChatbox 1.1? See the [new app guides](Home).

# **IntelliChat**
## AI help for what you are about to say — spelling, shortening, translation.

**IntelliChat** adds AI tools to the chat box. It can fix your spelling, tighten a message that will not fit in 144 characters, translate it, restyle it, or finish it for you.

<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-openai.png" alt="The OpenAI section in Options" width="900" />

<sub>The OpenAI section in Options.</sub>

<details>
<summary><b>See the rest of this section</b></summary>
<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-openai-2.png" alt="The OpenAI section in Options (continued)" width="900" />

</details>

<br>

---

## `What do I need?`

  1. An **OpenAI account** with billing set up.
  2. Both your **Organization ID** (`org-…`) and an **API key** (`sk-…`).
  3. The 🌐 **Internet Access** permission.

<br>

> [!IMPORTANT]  
> IntelliChat uses your own OpenAI account and your own key. **Usage is billed to you by OpenAI, not by MagicChatbox.** The app shows tokens used per request and a running daily total next to each response, so you can see what you are spending as you spend it.

<br>

---

## `Connecting`

- Click **Connect with OpenAI** in **Options → OpenAI**. The dialog walks you through both values, in this order:

<br>

  1. **Organization ID** — from [platform.openai.com/account/organization](https://platform.openai.com/account/organization). It starts with `org-`.
  2. **API key** — from [platform.openai.com/api-keys](https://platform.openai.com/api-keys). It starts with `sk-`.

<br>

> [!NOTE]  
> Both are required, and the dialog will not let you continue until each one has the right prefix. If you have only copied the API key, go back for the organization ID.

<br>

> [!CAUTION]  
> An API key is a billable credential. MagicChatbox stores it encrypted for your Windows account, but treat it like a password — never paste it into a screenshot or a support ticket.

<br>

---

## `What it can do`

- Each tool runs on its own model, so you can spend more on the ones that matter and less on the rest.

  1. **Spelling check** — fix typos before sending.
  2. **Beautify sentence** — clean up phrasing.
  3. **Shorten text** — cut a message down to fit.
  4. **Language translation** — translate into your chosen language.
  5. **Text completion** — finish the message you started.
  6. **Conversation starter** — generate something to say.

<br>

> [!TIP]  
> **Shorten text** is the one built for this app specifically. The chatbox is 144 characters and integrations are already using some of them — this is what turns a paragraph into something that fits.

<br>

---

## `Rewriting and translating`

  1. **Style** — the tone applied when you rewrite a message.
  2. **Translate into** — the target language for translation.

<br>

> [!NOTE]  
> There is no language to set for the *source* text — the model works out what you wrote in on its own.

<br>

---

## `Moderation`

- **Check messages with OpenAI's free content filter before they are used** — on by default, and free.

<br>

> [!CAUTION]  
> Moderation is on by default deliberately. MagicChatbox publishes to a shared social space, and the [Punishment](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Punishment) policy applies to what you send. Leave it on.

<br>

---

## `Which model does what`

- Every tool picks its own model, so you can spend more on the ones that matter and less on the rest. Four are set here:

<br>

  1. **Suggest something to say**.
  2. **Make it fit the chatbox**.
  3. **Fix spelling and grammar**.
  4. **Finish my sentence**.

<br>

- The picker offers the current OpenAI chat models — the GPT‑5 family including the mini and nano variants, the GPT‑4.1 and GPT‑4o families, and the o1 and o3 reasoning models.

<br>

> [!TIP]  
> The small, fast models are more than good enough for spelling and shortening, and cost a fraction of the large ones. Save the expensive models for **Suggest something to say**, where the quality actually shows.

<br>

---

## `The buttons in the chat box`

- **Hide the AI buttons above the chat box** removes them entirely. It lives at the bottom of the **OpenAI** options section — not on the Chatting page, where you might reasonably look for it.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
