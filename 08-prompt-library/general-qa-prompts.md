# General QA Prompt Library

## Requirement To Test Cases

```text
You are a senior QA assistant.
Create test cases from this requirement.

Output columns:
ID, Scenario, Preconditions, Steps, Expected Result, Priority, Type.

Include:
- Happy path
- Negative cases
- Boundary cases
- Permission cases
- Error handling
- Regression risks

Rules:
- Do not invent requirements.
- Put assumptions and questions in separate sections.

Requirement:
[paste]
```

## Exploratory Charter

```text
Create exploratory testing charters for this feature.
Each charter should include mission, setup, data, risks, timebox, and notes to capture.

Feature:
[paste]
```

## Bug Report Polish

```text
Rewrite this bug report to be clear, concise, and actionable.

Keep:
- Title
- Environment
- Preconditions
- Steps to reproduce
- Actual result
- Expected result
- Evidence
- Severity suggestion

Bug notes:
[paste]
```

## Test Case Review

```text
Review these test cases.
Find duplicates, vague expected results, missing edge cases, and low-value cases.
Suggest a cleaner version.

Test cases:
[paste]
```

