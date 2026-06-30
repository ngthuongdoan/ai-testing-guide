# Weekend Teaching Plan

Use this plan to teach a senior manual tester who is new to AI.

Main teaching principle:

Do not teach AI as technology first. Teach AI as a QA assistant that helps with familiar QA work.

## Before The Weekend

Prepare:
- One real or realistic feature requirement.
- One simple web feature, such as login, checkout, profile update, or file upload.
- One API example if she already tests APIs.
- One small Playwright or Katalon test if available.
- A chatbot account ready to use.

Avoid:
- Long AI theory.
- Model comparisons.
- Automation-heavy content on the first morning.
- Terms like RAG, agent, token, embedding, fine-tuning unless she asks.

## Teaching Style

Use this pattern:

1. Show one concept.
2. Use one QA example.
3. Let her try.
4. Review together.
5. Improve the prompt together.

Keep repeating this pattern.

When AI gives a wrong answer, treat it as a useful lesson:

```text
This is why QA judgment still matters.
AI helped us draft, but we decide what is correct.
```

## Saturday Morning: Zero To First Useful Prompt

Target time: 2 to 3 hours.

Goal:
- She understands what AI can and cannot do.
- She can write a basic prompt.
- She can spot invented assumptions.

Files:
- `01-fundamentals/00-ai-terms-for-complete-beginners.md`
- `01-fundamentals/01-ai-basics-for-testers.md`
- `01-fundamentals/02-prompting-basics.md`

Teach:
- AI is a fast assistant, not the source of truth.
- Prompt means instruction.
- Context means requirement and evidence.
- Output means AI answer.
- Hallucination means AI invented something.

Do live demo:

```text
Write test cases for login.
```

Then ask:
- What is missing?
- What did AI assume?
- Are these test cases useful for a real project?

Then improve:

```text
You are a QA assistant.
Create test cases for a web login page.

Context:
- Users log in with email and password.
- Password must be at least 8 characters.
- Account locks after 5 failed attempts for 15 minutes.
- Supported browsers: Chrome, Edge, Safari.

Output:
Create a table with ID, scenario, steps, expected result, priority.

Rules:
- Include positive, negative, boundary, security, accessibility, and regression cases.
- Do not assume SSO, CAPTCHA, or social login exists.
- List clarification questions separately.
```

Exercise:
- Let her rewrite one bad prompt herself.
- Ask AI for test cases.
- Ask her to mark each AI output as useful, duplicate, vague, or assumption.

Stop when:
- She can explain prompt, context, output, and hallucination in her own words.

## Saturday Afternoon: Manual Testing With AI

Target time: 3 hours.

Goal:
- She can use AI to support familiar manual testing work.

Files:
- `00-start-here/daily-ai-qa-workflow.md`
- `02-web-testing/web-testing-with-ai.md`
- `03-app-testing/mobile-app-testing-with-ai.md`
- `04-api-testing/api-testing-with-ai.md`
- `checklists/ai-output-review-checklist.md`

Teach:
- Start from requirement.
- Ask for test scenarios.
- Review as a senior tester.
- Ask AI to improve gaps.
- Convert output into a usable artifact.

Exercise 1: Requirement To Test Cases

Use this feature:

```text
Users can upload a profile avatar. Supported file types are PNG and JPG. Maximum file size is 5 MB. After upload, the avatar appears on the profile page and top navigation.
```

Ask her to prompt AI for:
- Functional cases.
- Negative cases.
- Boundary cases.
- UI cases.
- Regression risks.

Exercise 2: AI Review Loop

Use this follow-up:

```text
Review your previous test cases as a skeptical senior QA.
Find duplicates, weak expected results, missing edge cases, and assumptions.
Rewrite the improved version.
```

Explain:
- This is a loop.
- Loop means draft, review, improve, repeat.
- It is the same as reviewing a junior tester's test cases.

Exercise 3: Bug Report

Give messy notes:

```text
Avatar upload failed. Tried JPG 4 MB. It loaded for a long time then showed nothing. Chrome. User already logged in.
```

Ask AI to rewrite a bug report using `templates/bug-report-template.md`.

Stop when:
- She can use AI to create and improve manual QA artifacts without accepting everything blindly.

## Sunday Morning: API, Playwright, And Katalon

Target time: 3 hours.

Goal:
- She understands how AI helps automation, but also why she must verify code.

Files:
- `04-api-testing/api-testing-with-ai.md`
- `05-automation-playwright/playwright-with-ai.md`
- `06-katalon/katalon-with-ai.md`
- `checklists/automation-review-checklist.md`

Teach:
- AI can draft tests.
- AI may invent selectors, fields, status codes, or object names.
- Automation output must be reviewed and run.

API exercise:

```text
POST /users
Body:
- email string required
- name string required
- age number optional
Returns:
- 201 with id, email, name, age
- 400 for validation errors
```

Ask AI:

```text
Create API test cases. Use only documented fields and status codes. Mark missing behavior as clarification questions.
```

Review together:
- Did AI invent 401, 403, 409, or rate limits?
- Are those useful as questions, or unsupported as test cases?

Playwright exercise:
- Take one simple manual case.
- Ask AI to convert it into Playwright.
- Highlight any guessed selector.
- Replace guessed selectors with placeholders or real locators.

Katalon exercise:
- Ask AI to convert one manual case into Katalon steps.
- Ask for object repository names.
- Explain that names are suggestions, not real objects.

Stop when:
- She understands AI-generated automation is a draft, not final code.

## Sunday Afternoon: Advanced But Practical QA Usage

Target time: 2 to 3 hours.

Goal:
- She can use AI for test strategy and release thinking.

Files:
- `07-advanced/risk-based-testing.md`
- `07-advanced/release-test-strategy.md`
- `07-advanced/flaky-test-debugging.md`
- `09-exercises/advanced-exercises.md`

Teach:
- Risk-based testing means choosing what matters most when time is limited.
- AI can help organize risk, but QA decides priority.
- AI can analyze failure logs, but evidence matters.

Exercise 1: Risk Ranking

Use a fake release:

```text
Release changes:
- New login lockout after 5 failed attempts.
- Profile avatar upload.
- Checkout discount code calculation update.
- Minor text changes on About page.
```

Ask AI:

```text
Create a risk-based test plan. Score user impact, business impact, technical complexity, change size, and past defect likelihood from 1 to 5. Recommend must-test, should-test, and can-test-later areas.
```

Discuss:
- Do you agree with the ranking?
- What did AI miss?
- Which tests would you run first if you had only 2 hours?

Exercise 2: Final Workflow

Ask her to do the full flow alone:

1. Read a feature.
2. Create a prompt.
3. Generate test cases.
4. Review AI output.
5. Ask for improvements.
6. Create final test cases or bug report.

You observe, but do not interrupt too early.

Stop when:
- She can independently use the daily AI QA workflow on one feature.

## What Not To Teach This Weekend

Skip unless she asks:
- Fine-tuning.
- Embeddings.
- Building AI apps.
- AI model benchmarks.
- Prompt engineering theory.
- Complex agent workflows.
- CI automation with AI.
- Large automation refactoring.

Those can come later.

## How To Know She Learned It

By the end of the weekend, she should be able to:

- Explain AI as an assistant, not truth.
- Write a prompt with context, task, output format, and rules.
- Identify hallucinations and assumptions.
- Use AI to draft test cases.
- Use AI to improve a bug report.
- Use AI to create API test ideas.
- Use AI to draft Playwright or Katalon steps.
- Review AI output before using it.

## Your Coaching Script

Use these sentences often:

```text
What context does AI need?
What did AI assume?
Is this expected result testable?
Would this case find an important bug?
What should we ask AI to improve?
Which parts do you trust, and which parts need verification?
```

Avoid:

```text
Just use this prompt.
AI already knows.
This is advanced, but you need to understand it now.
The AI answer is good enough.
```

## After The Weekend

Give her a 7-day practice plan:

Day 1:
- Use AI to create test cases for one feature.

Day 2:
- Use AI to improve one bug report.

Day 3:
- Use AI to create exploratory charters.

Day 4:
- Use AI to create API test cases.

Day 5:
- Use AI to review one Playwright or Katalon test.

Day 6:
- Use AI to create a release smoke checklist.

Day 7:
- Review all outputs and save the best prompts into `08-prompt-library`.

