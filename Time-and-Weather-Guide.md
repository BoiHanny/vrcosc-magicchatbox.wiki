# Time and Weather

Put your clock and the local forecast into your chatbox, so nobody has to ask what time it is for you or what it is like outside.

![The Time tile on the Integrations page](images/app/int-time-live.webp)

## What it does

**Time** shows a clock in your chatbox. It is worked out on your PC. It needs no permission and talks to no server.

**Weather** shows the temperature for a place you choose. It can also add what it feels like, humidity, wind and a short description of the sky. The forecast comes from open-meteo.com.

Both live on the [Integrations page](Integrations-Guide) as separate tiles. Both are plain chatbox lines. Neither sends anything to your avatar.

## Set it up

### Time

1. Open the **Integrations** page and find the **Time** tile.
2. Switch the tile **ON**.
3. Click **Settings** on the tile.
4. Pick how the clock is written (see the table below).
5. Check **What this will look like in the chatbox** to see the result.

### Weather

1. Find the **Weather** tile and switch it **ON**.
2. Weather needs the **Internet Access** permission. If the tile shows a card that says Weather needs access, choose **Allow and turn on**. You can change this later under **Privacy and safety**.
3. Click **Settings**. Under **Which place to report**, choose **Custom city**, **Coordinates** or **Internet connection**.
4. For a city, type it in **City**. For coordinates, fill in **Latitude** and **Longitude**.
5. Click **Check now** to test it. While it checks the button says **Checking…**.

> [!TIP]
> The tile can also show **Use my approximate location**. It looks up where you are once, from your internet connection (ipapi.co), until you pick a place yourself.

## Settings

![Options, Weather](images/app/set-weather.webp)

![Options, Time](images/app/set-time.webp)

### Time

| Setting | What it does |
| --- | --- |
| Put 'my time' in front | Adds a small "my time" label before the clock. Off by default. |
| Use the 24-hour clock | Shows 18:30 instead of 06:30 PM. Off by default. |
| Use local clock wording | Uses your region's time separator and AM/PM wording. The 24-hour switch still picks the clock format. Off by default. |
| Put time first (under **Chatbox position**) | Moves the whole row that holds Time to the top of your layout in the Composer. You can undo the move in the Composer. |
| Follow daylight saving time | On by default. Off stays on standard time all year. It only matters while a different time zone is shown. |
| Show a different time zone | Off by default, and the chatbox shows this PC's clock. When on, it shows the clock of the zone you pick, followed by the zone name and hour offset, like 18:30 (CET+1). |
| Time zone | Which zone to show. The default is UTC. The chatbox shows this zone's clock, not your PC's. |

### Weather

| Setting | What it does |
| --- | --- |
| Which place to report | **Custom city**, **Coordinates** or **Internet connection**. The default is **Custom city**. |
| City | The saved city. The default is London. It is also the fallback when internet location is not allowed. |
| Latitude / Longitude | Used with **Coordinates**. Example: 51.5074 and -0.1278. |
| Work out my place from my internet connection | Only with **Internet connection**. Looks up your location with ipapi.co. When off, the saved city is used. Off by default. |
| Update every | How often the forecast is asked for, from 1 to 240 minutes. The default is 10. |
| Check now | Checks right away using the location you set. |
| One line or two | **One line** or **Two lines**. The default is one line. |
| What the chatbox shows instead (**When the weather cannot be fetched**) | **Hide on error** (default), **Keep last value** or **Show N/A**. |

Under **Advanced**:

| Setting | What it does |
| --- | --- |
| Which comes first | **Time first** (default) or **Weather first**. |
| What goes between the clock and weather / between weather values | The text placed between the parts. |
| Write your own line | Your own line, used exactly as written. The separators and order above are then ignored. Placeholders: `{time}`, `{tempWithUnit}`, `{condition}`, `{weather}`, `{temp}`, `{unit}`, `{humidity}`, `{wind}`, `{feels}`. |
| Say what the sky is doing | Adds the condition in words. Off by default. |
| Show a weather icon | Adds an icon. Off by default. |
| Use my own icons and wording for each kind of weather | Lets you set your own icon and text per condition. Leave a field empty to keep the standard. |
| Show one decimal place | Off by default. |
| Temperature in | **Use global unit** (default), Celsius, Fahrenheit, Kelvin, Rankine or Réaumur. |
| And also show, in brackets | A second scale after the first, or **Nothing, just the one scale** (default). |
| Show humidity / Show wind speed / Show what it feels like | Each adds one value. All off by default. |
| Wind speed in | **Use global, based on temperature** (default), **Kilometers per hour (km/h)** or **Miles per hour (mph)**. |

## What gets sent

Everything goes to your chatbox as text. Time and Weather send no avatar parameters.

- **Time** sends the clock, for example `06:30 PM`, `18:30`, or `18:30 (CET+1)` with a zone. If you turn on the prefix, the label **My time** goes with it.
- **Weather** sends the temperature, and optionally `Feels`, `Wind` (in km/h), `Hum` and the condition, depending on what you switched on.

Off your PC:

- Time sends nothing.
- Weather sends your city name, or coordinates, to open-meteo.com (geocoding-api.open-meteo.com and api.open-meteo.com) with every forecast request. With internet location, your public IP address goes to ipapi.co. Your saved city is stored encrypted for your Windows account.

## Tips

- Turn on **Show a different time zone** and pick your own zone. `21:41` tells an international instance little. `21:41 (CET+1)` tells them everything.
- The chatbox line is shared by every integration (144 characters). Keep Weather short: temperature plus one extra is usually enough.
- Use **Two lines** only if you have room.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| The clock shows my PC time, not the zone I picked | Turn on **Show a different time zone**. |
| Weather does not appear | Check that Internet Access is allowed in **Privacy and safety** and that the Weather tile is ON. |
| "Check your city name" | The city could not be found. Retype it or use **Coordinates**. |
| "Weather is unavailable right now. Trying again." | The forecast could not be fetched. It retries. Pick **Keep last value** under **When the weather cannot be fetched** to avoid gaps. |
| "Last sync: Never" | No forecast has arrived yet. Click **Check now**. |
| The weather line is missing from the chatbox | The tile may be off for Desktop or VR. See [Reading the Integrations page](Integrations-Guide). |

See also: [Integrations overview](Integrations-Guide), [PC stats](PC-Stats-Guide).
