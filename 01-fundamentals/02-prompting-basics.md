# Prompting Basics

## The Prompt Formula

Use this structure:

```text
Role: You are a QA assistant.
Context: [feature, product, platform, user, constraints]
Task: [what you want]
Output format: [table, checklist, JSON, Gherkin, code]
Rules: [do not invent, ask questions, prioritize by risk]
```

## Bad Prompt

```text
Write test cases for login.
```

Problem: Too broad. AI will produce generic cases.

## Better Prompt

```text
You are a senior QA assistant.
Create test cases for a web login page.

Context:
- Users log in with email and password.
- Password must be at least 8 characters.
- Account locks after 5 failed attempts for 15 minutes.
- Users can choose "Remember me".
- Supported browsers: Chrome, Edge, Safari.

Output:
Create a table with ID, scenario, steps, expected result, priority.

Rules:
- Include positive, negative, boundary, security, accessibility, and regression cases.
- Do not assume SSO, CAPTCHA, or social login exists.
- List clarification questions separately.
```

## Useful Prompt Commands

Use these phrases often:
- "Do not invent requirements."
- "List assumptions separately."
- "Ask clarification questions before creating tests."
- "Prioritize by user impact and defect risk."
- "Review your own answer for gaps."
- "Convert this into a checklist."
- "Make this suitable for a junior automation engineer."

