# Exercise 3: Chaining Prompts for Agent Flow
## Step 1 — User Query Intake
### Prompt (Step 1)
> 'What's the tempersture in Enugu'

## Step 2 — Simulated Weather API Call
### Prompt (Step 2)
> 'Simulate a weather API response for Enugu today.”

## Step 3 — Final User Response
### Prompt (Step 3)
> 'format the final answer to user '

3. Document the chained process and outputs.

### Prompt (Step 1)
> 'What's the tempersture in Enugu'

**OUTPUT**:
  Right now in **Enugu, Nigeria**, the temperature is around **25 °C** (feels like about **27 °C**). ([LUFT TIME][1])

  If you want a quick snapshot of today’s weather:

  * 🌡 Temperature: ~25 °C (feels like ~27 °C) ([LUFT TIME][1])
  * ☀️ Weather: Sunny this morning ([LUFT TIME][1])
  * 🌡️ High today: ~36.7 °C ([LUFT TIME][1])

  Would you like the **hour‑by‑hour forecast** too?

  [1]: https://time.luft.co.jp/en/weather/africa/nigeria/enugu/?utm_source=chatgpt.com "Today's Weather in Enugu｜Nigeria｜LUFT TIME"


## Step 2 — Simulated Weather API Call
### Prompt (Step 2)
> 'Simulate a weather API response for Enugu today.”
**OUTPUT**:
{
  "location": {
    "city": "Enugu",
    "country": "Nigeria",
    "latitude": 6.4406,
    "longitude": 7.4946,
    "timezone": "Africa/Lagos"
  },
  "current": {
    "temperature_celsius": 25,
    "temperature_feels_like_celsius": 27,
    "humidity_percent": 78,
    "pressure_hPa": 1012,
    "wind": {
      "speed_kph": 12,
      "direction": "NE"
    },
    "condition": "Sunny",
    "uv_index": 6
  },
  "forecast": {
    "date": "2026-02-26",
    "high_celsius": 36,
    "low_celsius": 23,
    "condition": "Partly Cloudy",
    "hourly": [
      {"time": "06:00", "temperature_celsius": 24, "condition": "Sunny"},
      {"time": "09:00", "temperature_celsius": 28, "condition": "Sunny"},
      {"time": "12:00", "temperature_celsius": 34, "condition": "Sunny"},
      {"time": "15:00", "temperature_celsius": 36, "condition": "Partly Cloudy"},
      {"time": "18:00", "temperature_celsius": 30, "condition": "Partly Cloudy"},
      {"time": "21:00", "temperature_celsius": 26, "condition": "Clear"}
    ]
  }
}

## Step 3 — Final User Response
### Prompt (Step 3)
> 'format the final answer to user '
  **OUTPUT**:
    Here’s how a weather API would present a **user-friendly summary** for Enugu today, based on the simulated data:

    ---

    **Weather in Enugu, Nigeria – Today (Feb 26, 2026)**

    * 🌡 **Current Temperature:** 25 °C (Feels like 27 °C)
    * ☀️ **Condition:** Sunny
    * 💧 **Humidity:** 78%
    * 🌬 **Wind:** 12 km/h, NE
    * 📈 **UV Index:** 6

    **Today's Forecast:**

    * **High:** 36 °C
    * **Low:** 23 °C
    * **Condition:** Partly Cloudy

    **Hourly Forecast:**

    * 06:00 – 24 °C, Sunny
    * 09:00 – 28 °C, Sunny
    * 12:00 – 34 °C, Sunny
    * 15:00 – 36 °C, Partly Cloudy
    * 18:00 – 30 °C, Partly Cloudy
    * 21:00 – 26 °C, Clear