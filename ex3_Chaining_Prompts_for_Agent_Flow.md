# Exercise 3: Chaining Prompts for Agent Flow
## Step 1 — User Query Intake
### Prompt (Step 1)
Extract the city from the user’s question.

Return ONLY valid JSON using:

{"city": string}

User question:

"What’s the temperature in Paris?"

**Output (Step 1)**

{
  "city": "Paris"
}

## Step 2 — Simulated Weather API Call
### Prompt (Step 2)
You are a weather API.

Generate weather data for the city provided.

Input:

{"city": "Paris"}

Return ONLY valid JSON using:

{
  "location": string,

  "temperature_celsius": number,

  "condition": string
}

**Output (Step 2)**
{
  "location": "Paris",

  "temperature_celsius": 18,

  "condition": "Cloudy"
}

## Step 3 — Final User Response
### Prompt (Step 3)
Using the weather data below, generate a friendly response to the user.

Weather data:
{
  "location": "Paris",

  "temperature_celsius": 18,

  "condition": "Cloudy"
}

**Output (Step 3)**
> The current temperature in Paris is 18°C with cloudy conditions.

## Full Chain Overview

|      Stage                |   Role                  |  Output type
----------------------------|-------------------------|---------------------------
| Step 1	                  |   Understand user	      |  JSON (city extracted)
| Step 2	                  |   Tool/API call	        |  JSON (weather data)
| Step 3	                  |   User response	        |  Natural language



