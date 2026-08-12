# **Weather**
## Show the weather where you are, next to your local time.

The **Weather** integration adds current conditions to your chatbox — temperature at minimum, and optionally the condition, humidity, wind and what it feels like. It is designed to sit alongside the [Time](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Time) integration so the two share one compact segment.

<br>

---

## `What do I need?`

  1. The 🌐 **Internet Access** permission, to fetch conditions.
  2. A location — a city name, coordinates you enter, or IP-based lookup.

<br>

---

## `Setting your location`

- Three modes, in increasing order of convenience and decreasing order of privacy.

  1. **Custom city** — type your city. This is the default and the one we recommend.
  2. **Custom coordinates** — enter latitude and longitude directly, for precision or for somewhere a city name does not resolve.
  3. **IP-based** — work out roughly where you are from your connection.

<br>

> [!CAUTION]  
> **IP-based location requires separate consent** and is off by default. It sends your address to a lookup service to determine your position. Custom city achieves the same result in the chatbox without that step — prefer it unless you have a reason not to.

<br>

---

## `What to show`

  1. **Show weather in time** — attach weather to the time output rather than printing it as its own item. On by default.
  2. **Show weather condition** — the text description, such as "light rain".
  3. **Show weather emoji** — a matching emoji instead of, or alongside, the text.
  4. **Show humidity**.
  5. **Show wind**.
  6. **Show feels like** — the apparent temperature.
  7. **Use decimal** — show one decimal place instead of a whole number.

<br>

---

## `Units`

  1. **Unit override** — **Use global unit**, **Celsius** or **Fahrenheit**. The global setting comes from App Options.
  2. **Wind unit override** — **Use global** (which follows your temperature unit), **km/h** or **mph**.

<br>

> [!NOTE]  
> Leaving both on **Use global** means changing your temperature unit once updates everything, including wind.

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
| `{temp}` | Temperature with unit |
| `{tempWithUnit}` | Temperature including the unit text |
| `{tempValueRaw}` | The bare number, no unit |
| `{unit}` / `{unitText}` | The unit on its own |
| `{condition}` | Condition description |
| `{emoji}` | Condition emoji |
| `{feels}` / `{feelsValueRaw}` | Apparent temperature |
| `{humidity}` | Humidity |
| `{wind}` / `{windValueRaw}` | Wind speed |
| `{time}` / `{timeText}` | The time output |
| `{separator}` | Your configured separator |
| `{prefix}` / `{iconPrefix}` | Prefix and icon prefix |
| `{primaryLine}` / `{secondaryLine}` | The composed lines, for two-line layouts |
| `{lat}` / `{lon}` | Latitude and longitude |

<br>

---

## `Condition overrides`

- **Custom overrides** let you replace the wording or emoji for specific conditions — so "light intensity drizzle" can become something shorter, or your own emoji set can replace the defaults.

  1. Enable **custom overrides**.
  2. Define your replacements in the overrides field.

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
