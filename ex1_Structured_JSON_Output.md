# Step 1: Unstructured Prompt
## Prompt (unstructured):
> List three cities with their populations.

## Typical Output (unstructured):
    Lagos — about 15 million

    Paris — about 2.1 million

    Tokyo — about 14 million

# Step 2: Structured JSON Prompt
## Improved Prompt (structured):
    List three cities with their populations.
    Return the result strictly in valid JSON using this schema:
    [{"city": string, "population": number}]
    Do not include any text outside the JSON.    

## valid output (structured) 

[
  {"city": "Lagos", "population": 15000000},

  {"city": "Paris", "population": 2148000},

  {"city": "Tokyo", "population": 13960000}
] 

# Test With Multiple Inputs
### Test Input 1.
**Prompt:**
    List three cities in Africa with their populations.
    Return strictly in JSON using: [{"city": string, "population": number}]

**output:**
[
  {"city": "Lagos", "population": 15000000},

  {"city": "Cairo", "population": 10230000},

  {"city": "Nairobi", "population": 5545000}
]  

### Test Input 2.
**prompt:**
List three capital cities in Europe with their populations.
Return strictly in JSON using: [{"city": string, "population": number}]

**output**
[
  {"city": "Berlin", "population": 3769000},

  {"city": "Madrid", "population": 3223000},


  {"city": "Rome", "population": 2873000}
]


