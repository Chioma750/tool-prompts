# Exercise 2: Simulated API Call (Weather Example)
## Step 1: Basic Prompt (Unstructured)
**Prompt:**
> Simulate a weather API response for Paris today.
**Typical Output (unstructured):**
> The weather in Paris today is cloudy with a temperature of about 18°C.

## Step 2: Structured Function-Style Prompt
**Improved Prompt:**
Simulate a weather API response for Paris today.

Return ONLY valid JSON using this schema:

{
  "location": "string",

  "temperature_celsius": number,

  "condition": "string"
}
Do not include any extra text.

## Step 3: Example of Valid Output
{
  "location": "Paris",

  "temperature_celsius": 18,

  "condition": "Cloudy"
}

## Step 4: Test With Different Cities
### Test Input 1
**Prompt:**
Simulate a weather API response for Lagos today.

Return ONLY valid JSON using the schema provided.
**Output:**
{
  "location": "Lagos",

  "temperature_celsius": 31,

  "condition": "Partly Cloudy"
}

### Test Input 2
**Prompt:**

Simulate a weather API response for Tokyo today.

Return ONLY valid JSON using the schema provided.

**Output:**
{
  "location": "Tokyo",

  "temperature_celsius": 22,

  "condition": "Rainy"
}

### Comparing output
> Unstructured prompts produce human-friendly but inconsistent text that is difficult for machines to parse. Structured JSON prompts enforce a fixed schema, making the output predictable, machine-readable, and reliable across different inputs. Therefore, structured prompting is preferred for APIs, automation, and data processing because it maintains valid, consistent formatting. The fields for the various prompts are the same but the inputs are tailored to the cities provided.