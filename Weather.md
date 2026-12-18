> [!NOTE]
> This page is for the **Classic app (0.9.x)**. Using MagicChatbox 1.1? See the [new app guides](Home).

# **Weather**
## Show the weather where you are, next to your local time.

The **Weather** integration adds current conditions to your chatbox — temperature at minimum, and optionally the condition, humidity, wind and what it feels like. It is designed to sit alongside the [Time](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Time) integration so the two share one compact segment.

<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-weather.png" alt="The Weather section in Options" width="900" />

<sub>The Weather section in Options.</sub>

<details>
<summary><b>See the rest of this section</b></summary>
<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-weather-2.png" alt="The Weather section in Options (continued)" width="900" />

</details>

<br>

---

## `What do I need?`

  1. The 🌐 **Internet Access** permission, to fetch conditions.
  2. A location — a city name, coordinates you enter, or IP-based lookup.

<br>

> [!NOTE]  
> Weather comes from **[Open-Meteo](https://open-meteo.com)**, which is free and needs **no API key and no account**. You do not have to sign up for anything.

<br>

---

## `Setting your location`

- **Which place to report** offers three modes, in increasing order of convenience and decreasing order of privacy.

  1. **Custom city** — type your city. This is the default and the one we recommend. It defaults to London until you change it.
  2. **Custom coordinates** — enter latitude and longitude directly, for precision or for somewhere a city name does not resolve.
  3. **IP-based** — work out roughly where you are from your connection.

<br>

> [!CAUTION]  
> Choosing IP-based also requires ticking **Work out my place from my internet connection (uses ipapi.co)**, which is off by default. It sends your address to a third-party lookup service to determine your position. Custom city achieves the same result in the chatbox without that step — prefer it unless you have a reason not to.

<br>

> [!NOTE]  
> If IP lookup is selected but not consented to, MagicChatbox quietly falls back to your configured city rather than failing.

<br>

---

## `Weather always rides along with the clock`

- Weather is **not** a standalone item. It always attaches to the [Time](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Time) segment, or it prints nothing at all.

<br>

> [!IMPORTANT]  
> The Weather tile's switch on the **Integrations** tab is the master on/off for the whole integration. There is no separate "show weather on its own" mode to find — if the switch is off, weather is off.

<br>

---

## `How often it checks`

  1. **Check the weather every (minutes)** — default **10**.
  2. **Check now** — fetch immediately, without waiting.

<br>

- The time of the last successful check is shown beside the button.

<br>

---

## `What to show`

  1. **Say what the sky is doing** — the text description, such as `Overcast` or `Showers`.
  2. **Show a weather icon** — a matching emoji.
  3. **Show one decimal place** — instead of a whole number.
  4. **Show humidity**.
  5. **Show wind speed**.
  6. **Show what it feels like** — the apparent temperature.

<br>

---

## `Units`

  1. **Temperature in** — **Use global unit**, **Celsius**, **Fahrenheit**, **Kelvin**, **Rankine** or **Réaumur**.
  2. **And also show, in brackets** — an optional second scale printed alongside the first, so you can show `21°C (70°F)` for an international instance. Set it to **Nothing** to switch it off.
  3. **Wind speed in** — **Use global** (which follows your temperature scale — °F and °R give mph, everything else km/h), **km/h** or **mph**.

<br>

> [!TIP]  
> The companion scale is the neat answer to "what's that in Fahrenheit?" — you answer it once, in the chatbox, instead of every time someone asks.

<br>

---

## `Layout`

  1. **Layout mode** — **Single line** or **Two lines**.
  2. **Order** — **Time first** or **Weather first**.
  3. **Weather separator** — sits between the weather block and whatever is next. Default ` | `.
  4. **Stats separator** — sits between the individual weather values. Default a single space.

<br>

---

## `Custom template`

- For full control, write your own template. Anything in braces is replaced.

<br>

| Placeholder | What it becomes |
| ------------- | ------------- |
| `{time}` | The time output |
| `{weather}` | The whole assembled weather block |
| `{temp}` | Temperature |
| `{unit}` | The unit on its own |
| `{tempWithUnit}` | Temperature including the unit |
| `{condition}` | Condition description |
| `{humidity}` | Humidity |
| `{wind}` | Wind speed |
| `{feels}` | Apparent temperature |

<br>

> [!CAUTION]  
> **That is the complete list.** Anything else in braces is printed literally, exactly as you typed it — there is no error message, the text just appears in your chatbox looking like a mistake. If a placeholder is not in this table, it does not exist.

<br>

---

## `Your own words and icons`

- **Use my own icons and wording for each kind of weather** replaces the defaults per condition — so a long description can become something shorter, or your own emoji set can replace the built-in ones.

<br>

- Switching it on reveals a card for **every** kind of weather, each with two boxes:

  1. **Icon** — the emoji for that condition.
  2. **Words** — what it is called.

<br>

> [!TIP]  
> You do not have to fill them all in. Anything you leave blank keeps its default, so you can override just the two or three that annoy you.

<br>

---

## `When the lookup fails`

- Weather depends on a network call, so **fallback mode** decides what happens when it does not come back.

  1. **Hide on error** — show nothing at all. This is the default.
  2. **Keep last value** — keep showing the last successful reading.
  3. **Show N/A** — print a placeholder so the gap is visible.

<br>

> [!TIP]  
> **Keep last value** reads best in practice — weather changes slowly, so a few-minute-old temperature is still true, whereas a disappearing segment makes your line jump around.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
