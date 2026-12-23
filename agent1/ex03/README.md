# Exercise 03: Three Profiles, One Format

## Format Robustness

### Which candidate broke the format
The third candidate (all values "unknown") was the main risk, because there was nothing to summarise. In my final run the structure held for all 3 candidates, but the third card reads "PROFILE: Not provided, Not provided", which is correct but repetitive.

### How I handled the incomplete profile
The system prompt says that "unknown" counts as missing, that all fields must stay, and that missing values are written as "Not provided". It also forbids inventing information, and the verdict states that the candidate cannot be assessed until a complete CV is received.

### How I adapted the prompt for the prose version
I removed the field names and bullet points and asked for one paragraph of 3 sentences: name and role, main strengths, then the verdict. I kept the same rules about missing data and invented information.