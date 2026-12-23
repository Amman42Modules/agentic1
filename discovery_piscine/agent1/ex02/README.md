## Format Tests

## A:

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

result:
PROFILE: Customer Support Manager with 3 years of experience and a Bachelor's degree in Business Administration.

STRENGTHS: Skilled in conflict resolution and CRM tools, with fluent English communication skills.

WATCH OUT: Specific CRM platforms, team leadership scope, and measurable performance achievements are not provided.



## B:

Instructions:
You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.

Prompt:
Name: Sophie Bernard
Experience: 3 years as customer support manager
Skills: conflict resolution, CRM tools, English (fluent)
Education: Bachelor in Business Administration

result:
- Sophie Bernard is a customer support professional with 3 years of experience managing customer support operations.
- Key Skills: Conflict resolution, CRM tools, and fluent English communication.
- Education: Bachelor’s degree in Business Administration.
- Overall Assessment: Demonstrates relevant customer service management experience, strong interpersonal skills, and the ability to handle customer concerns effectively.


## C:

Instructions:
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.

Prompt:
Name: Sophie Bernard
Experience: 3 years as customer support manager
Skills: conflict resolution, CRM tools, English (fluent)
Education: Bachelor in Business Administration

result:
SHORTLIST: Sophie has 3 years of customer support management experience, strong conflict resolution and CRM skills, fluent English, and a relevant Business Administration degree.

---
I recommend Format A because its fixed field names are easy for an ATS to read and extract.
It also gives every summary the same structure, so the committee can compare candidates quickly.
---

## What USER_PROMPT_TEMPLATE does differently from the
USER_PROMPT in article.py
USER_PROMPT_TEMPLATE uses a {candidate_profile} placeholder that is filled with each candidate's data at runtime, while USER_PROMPT hardcodes a single event directly into the string. This matters because the template can be reused in a loop to process many candidates without rewriting the prompt each time.

