# Daily AI QA Workflow

Use this every time you test a feature.

## 1. Prepare Context

Give AI:
- Feature summary.
- User role.
- Acceptance criteria.
- Known constraints.
- Platform: web, iOS, Android, API, browser, device.
- Existing risks or bugs.

Prompt:

```text
You are my QA assistant. I will provide a feature description.
Help me identify test scenarios, edge cases, negative cases, and regression risks.
Do not invent requirements. If something is unclear, list questions separately.

Feature:
[paste feature]
```

## 2. Generate Test Ideas

Ask for structure:

```text
Create a test scenario table with columns:
ID, Area, Scenario, Preconditions, Steps, Expected Result, Priority, Notes.
Separate happy path, negative, edge, accessibility, security, and regression cases.
```

## 3. Review Like A Senior Tester

Check:
- Missing roles.
- Missing states.
- Boundary values.
- Bad network or timeout behavior.
- Error messages.
- Permission issues.
- Data persistence.
- Cross-browser or device differences.

## 4. Refine

Prompt:

```text
Review your previous answer as a skeptical senior QA.
Find weak, duplicate, vague, or low-value test cases.
Suggest improvements.
```

## 5. Convert To Artifacts

Ask AI to convert the result into:
- TestRail cases.
- Jira bug report.
- Playwright test outline.
- Katalon manual test case.
- API request examples.
- Exploratory testing charter.

