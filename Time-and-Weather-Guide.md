# Time and Weather

[Home](Home) › [All guides](Guide-Directory) › Tools

> **In short:** Puts your clock and the local temperature into your chatbox, so nobody has to ask what time it is for you or what it is like outside. Both are plain chatbox text.

| You need | Time | Account |
|---|---|---|
| Nothing for Time. For Weather, the **Internet Access** permission | 2 minutes | None |

![The Time tile on the Integrations page](images/app/int-time-live.webp)

## Quick start
1. Open **Integrations** and find the **Time** tile. Switch it **ON**.
2. Find the **Weather** tile and switch it **ON**. If a card says Weather needs access, choose **Allow and turn on**.
3. Click **Settings** on **Weather**. Under **Which place to report**, pick **Custom city** and type your city (or pick **Coordinates**).
4. Click **Check now**. The button says **Checking…** while it works.
5. Done: your clock and the temperature appear in the chatbox. Check the preview boxes in the settings to see the exact line.

> [!TIP]
> If the Weather tile shows **Use my approximate location**, one click uses your internet connection to guess a place until you pick one yourself.

## What you can do with it
- **12 or 24-hour clock**: `06:30 PM` or `18:30`. [See Time](#time).
- **Show another time zone**: so a mixed-region instance sees `18:30 (CET+1)`. [See Time](#time).
- **Put the clock first** in your chatbox with one button.
- **Temperature for any place**: by city, by coordinates, or from your internet connection. [See Weather](#weather).
- **Extra weather values**: feels-like, humidity, wind, a word for the sky, an icon.
- **Any temperature scale**: Celsius, Fahrenheit, Kelvin, Rankine or Réaumur, plus a second one in brackets.
- **Your own line**: write the weather line with placeholders.
- **Calm failures**: choose what shows when the forecast cannot be fetched.

## Settings, tab by tab

Time and Weather each have one page without tabs. Each block of settings gets its own expander below.

### Time

<details>
<summary><b>Time</b>: how the clock is written, where it sits, which zone</summary>

![Options, Time](images/app/t-time.webp)

The page has a **What this will look like in the chatbox** preview at the top.

| Setting | What it does | Default |
|---|---|---|
| Time (switch) | The same switch as on the tile. | Off |
| Put 'my time' in front | Adds a small "my time" label before the clock. | Off |
| Use the 24-hour clock | `18:30` instead of `06:30 PM`. | Off |
| Use local clock wording | Uses your region's time separator and AM/PM wording. The 24-hour switch still picks the clock format. | Off |
| Match clock format | Appears when Windows uses a different clock than your choice. One click copies Windows' 12 or 24-hour choice. | Shown only when they differ |
| Put time first (**Chatbox position**) | Moves the whole row that holds Time to the top of your layout in the Composer. If Time is not in your Composer timeline yet, it tells you to add it first. | Button |
| Follow daylight saving time | Off stays on standard time all year. It only matters while another time zone is shown. | On |
| Show a different time zone | When on, shows the clock of the zone you pick, then the zone name and hour offset: `18:30 (CET+1)`. When off, it is this PC's clock. | Off |
| Time zone | Which zone to show. Needs **Show a different time zone** on. | Coordinated Universal Time (UTC) |

</details>

### Weather

<details>
<summary><b>Where the forecast is taken</b>: city, coordinates or internet connection</summary>

![Options, Weather](images/app/t-weather.webp)

| Setting | What it does | Default |
|---|---|---|
| Weather (switch) | The same switch as on the tile. | Off |
| Which place to report | **Custom city**, **Coordinates** or **Internet connection**. | **Custom city** |
| City | The saved city. It is hidden behind **Reveal and edit**, because it is stored encrypted for your Windows account. It is also the fallback when internet location is not allowed. | London |
| Latitude / Longitude | Used with **Coordinates**. Example: 51.5074 and -0.1278. | Empty |
| Work out my place from my internet connection | Only with **Internet connection**. Looks up your location (ipapi.co). When off, the saved city is used. | Off |

</details>

<details>
<summary><b>Check the forecast</b>: how often, and test now</summary>

| Setting | What it does | Default |
|---|---|---|
| Update every | How often the forecast is asked for, 1 to 240 minutes. | 10 |
| Check now | Checks right away with the place you set. | Button |

The forecast comes from open-meteo.com. A status line shows **Last sync** (it says **Never** until the first forecast arrives).

</details>

<details>
<summary><b>The line</b>: one line or two</summary>

| Setting | What it does | Default |
|---|---|---|
| One line or two | **One line** or **Two lines**. Time is a separate item: set its position in the Composer. | One line |

</details>

<details>
<summary><b>When the weather cannot be fetched</b>: what the chatbox shows instead</summary>

| Setting | What it does | Default |
|---|---|---|
| What the chatbox shows instead | **Hide on error**, **Keep last value** or **Show N/A**. | **Hide on error** |

</details>

<details>
<summary><b>Advanced</b>: order, wording, scales, extra values</summary>

| Setting | What it does | Default |
|---|---|---|
| Which comes first | **Time first** or **Weather first**. | Time first |
| What goes between the clock and weather / between weather values | The text placed between the parts. | Blank (built-in) |
| Write your own line | Your own line, used exactly as written. Separators and order are then ignored. Placeholders: `{time}`, `{tempWithUnit}`, `{condition}`, `{weather}`, `{temp}`, `{unit}`, `{humidity}`, `{wind}`, `{feels}`. Press Enter to apply, Escape to restore. | Empty |
| Say what the sky is doing | Adds the condition in words. | Off |
| Show a weather icon | Adds an icon. | Off |
| Use my own icons and wording for each kind of weather | Set your own icon and text per condition. Empty keeps the standard. | Off |
| Show one decimal place | One decimal on the temperature. | Off |
| Temperature in | **Use global unit**, Celsius, Fahrenheit, Kelvin, Rankine or Réaumur. | Use global unit |
| And also show, in brackets | A second scale after the first, or **Nothing, just the one scale**. | Nothing |
| Show humidity / Show wind speed / Show what it feels like | Each adds one value. | All off |
| Wind speed in | **Use global, based on temperature**, **Kilometers per hour (km/h)** or **Miles per hour (mph)**. | Use global |

</details>

## What gets sent
<details>
<summary>Chatbox lines, and what leaves your PC</summary>

Everything goes to your chatbox as text. Time and Weather send no avatar parameters.

- **Time** sends the clock: `06:30 PM`, `18:30`, or `18:30 (CET+1)` with a zone. With the prefix on, **My time** goes with it.
- **Weather** sends the temperature, and optionally `Feels`, `Wind` (km/h), `Hum` and the condition.

Off your PC:

- Time sends nothing anywhere. It is worked out on your PC.
- Weather sends your city name or coordinates to open-meteo.com (geocoding-api.open-meteo.com and api.open-meteo.com) with each forecast request. With internet location, your public IP address goes to ipapi.co. Your saved city is stored encrypted for your Windows account.

</details>

## Recipes

<details>
<summary><b>A clock for an international instance</b></summary>

1. Open **Time** settings. Turn on **Show a different time zone** and pick your own zone under **Time zone**.
2. Turn on **Use the 24-hour clock** so nobody guesses AM or PM.
3. Click **Put time first**.
4. Result: `21:41 (CET+1)` instead of a bare `21:41`.

</details>

<details>
<summary><b>Clock and weather in one short line</b></summary>

1. Turn on **Weather**, pick your city, keep **One line**.
2. Under **Advanced**, leave **Which comes first** on **Time first**.
3. Turn on **Show what it feels like** only if you have room. The chatbox line is shared by every integration (144 characters).
4. Result: a line like the sample shown under **The line**.

</details>

<details>
<summary><b>Weather that never leaves a gap</b></summary>

1. Open **Weather** settings.
2. Under **When the weather cannot be fetched**, choose **Keep last value**.
3. Raise **Update every** to 30 if you want fewer requests.
4. Result: if the internet drops, your last temperature stays instead of the line vanishing.

</details>

<details>
<summary><b>Your own weather sentence</b></summary>

1. Under **Advanced**, open **Write your own line**.
2. Type for example `{time} {tempWithUnit}, {condition}` and press Enter.
3. Result: exactly your sentence. Order and separators are ignored.

</details>

## Troubleshooting

<details>
<summary><b>The clock shows my PC time, not the zone I picked</b></summary>

Turn on **Show a different time zone**.

</details>

<details>
<summary><b>Weather does not appear</b></summary>

Check that **Internet Access** is allowed in **Privacy and safety** and that the Weather tile is ON. See [Privacy and permissions](Privacy-and-Permissions).

</details>

<details>
<summary><b>"Check your city name"</b></summary>

The city could not be found. Retype it or use **Coordinates**.

</details>

<details>
<summary><b>"Weather is unavailable right now. Trying again."</b></summary>

The forecast could not be fetched and it retries. Pick **Keep last value** under **When the weather cannot be fetched** to avoid gaps.

</details>

<details>
<summary><b>"Last sync: Never"</b></summary>

No forecast has arrived yet. Click **Check now**.

</details>

<details>
<summary><b>The line is missing from the chatbox</b></summary>

The tile may be off for Desktop or VR. See [Reading the Integrations page](Integrations-Guide).

</details>

## Related
[Integrations](Integrations-Guide) · [Chatbox and Composer](Chatbox-Guide) · [PC stats](PC-Stats-Guide) · [Privacy and permissions](Privacy-and-Permissions)

---

[← Home](Home)  ·  **[Calendar Countdown](Calendar-Countdown-Guide) →**
