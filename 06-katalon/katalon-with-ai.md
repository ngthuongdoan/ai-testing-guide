# Katalon With AI

## Best Uses

Use AI to:
- Convert manual test cases into Katalon steps.
- Design test data tables.
- Draft Groovy snippets.
- Explain failure logs.
- Improve object repository naming.
- Plan reusable keywords.

## Prompt: Manual Case To Katalon

```text
You are a Katalon QA automation assistant.
Convert this manual test case into Katalon Studio steps.

Output:
- Test case objective
- Preconditions
- Test data
- Object repository objects needed
- Step-by-step Katalon actions
- Expected checkpoints

Rules:
- Do not invent exact object locators.
- Use clear object names like Page_Login/input_Email.
- Mark unknown locator details separately.

Manual case:
[paste case]
```

## Prompt: Review Katalon Failure

```text
Analyze this Katalon failure log.

Return:
- Most likely cause
- Evidence from the log
- What to check first
- Suggested fix
- Whether this looks like product bug, automation issue, data issue, or environment issue

Log:
[paste log]
```

## Katalon Good Practices

Prefer:
- Reusable keywords for common login/setup.
- Meaningful object names.
- Data-driven tests for repeated validation.
- Clear checkpoints.
- Test suite organization by feature and risk.

Avoid:
- Duplicated steps across many cases.
- Fragile XPath when better attributes exist.
- Hard waits without reason.
- Mixing too many assertions in one long test.

