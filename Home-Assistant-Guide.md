# Home Assistant

[Home](Home) › [All guides](Guide-Directory) › Tools

Activate an approved scene or follow the state of a single toggle helper.

**Try it** — Switch your room lights to a neon scene when a set starts.

## Set up Home Assistant

In **Integrations**, open **Hidden** if Home Assistant is missing. Show its tile and open **Settings**. Showing a tile and enabling the integration are separate choices.

[![Home Assistant settings in MagicChatbox](images/app/settings-home-assistant.png)](images/app/settings-home-assistant.png)

1. Allow Home Assistant, enter your server address and connect using a token from your own server. If you change the address, the saved access token, approved entity IDs and helper choices are removed.
2. Approve only the scenes or helpers you need. Start with a lighting scene or a test helper.
3. Choose an approved target in Reactions. To show a state, select the helper and enable its output separately.

## What gets shared

Your server receives requests for the selected targets. Keep the token private and check what a scene controls before running it.

## If it does not work

Home Assistant reconnects by itself and gets up to 20 seconds to finish an action. An action that was sent but not answered may still be running: check it in Home Assistant, or wait up to 30 seconds before you run it again. If the token is rejected, create a new one and paste it. If a reaction has no target, check the approved list.

[All integrations](Integrations-Guide) · [Reactions](Reactions-Guide) · [Community help](https://magicchatbox.com/community.html)

---

← [Calendar Countdown](Calendar-Countdown-Guide)  ·  **[MIDI controls](MIDI-Controls-Guide) →**
