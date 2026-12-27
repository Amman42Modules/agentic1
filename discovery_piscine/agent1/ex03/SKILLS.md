# SKILLS.md — HR Recruiter

## Chosen Approach

**Why the system prompt approach is more reliable:**
It provided a more specific context to help AI understand exactly what I need. Without any general information that is not applicable to my case.

 ## Chosen Format

Instructions:
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

Prompt:
Name: Sophie Bernard
Experience: 3 years as customer support manager
Skills: conflict resolution, CRM tools, English (fluent)
Education: Bachelor in Business Administration

## I recommend Format A because its fixed field names are easy for an ATS to read and extract.


## First Card Prompts

## Sysem Prompt

[You are an HR recruiter. Respond in plain text using exactly this format:

NAME: [full name]
ROLE: [current or last role]
STRENGTHS:
- [skill summary]
- [skill summary]
- [skill summary]

VERDICT: [one sentence, not bullet]

Rules:
- Maximum 3 bullets, each under 12 words.
- Use only information from the profile. Never invent.
- If information is missing, write "Not provided".
- No Markdown, no greetings, no extra text.
- Always include all four fields. Verdict is a must.

## User Prompt


Here is the candidate profile to summarize:

{candidate_profile}

Write a structured summary following the format defined in your instructions.

--- 
Without the system prompt, the AI would decide the format itself, possibly adding an introduction, Markdown symbols, long paragraphs, or leaving out the verdict. The card's structure could also change between runs and candidates, making profiles harder to compare.
---


## Robustness Rules
1. Define the exact output format, including the fields, their order and length limits, and state which parts are mandatory.
2. Tell the AI what to do when data is missing: say it is not provided and never invent it.
3. Test the prompt on complete, detailed and empty inputs, and fix the prompt rather than editing the output.





