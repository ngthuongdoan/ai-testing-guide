# Flaky Test Debugging With AI

## Prompt

```text
You are a test automation debugger.
Analyze this flaky test.

Return:
- Failure pattern
- Likely root causes
- Evidence
- Debugging steps
- Safer rewritten test
- What logs/screenshots/traces to collect next

Test code:
[paste code]

Failure output:
[paste error]
```

## Common Flaky Test Causes

Check:
- Hard waits.
- Missing await.
- Element not ready.
- Animation or transition.
- Test data reused across parallel runs.
- Network request not completed.
- Wrong locator matching multiple elements.
- Environment issue.
- Timezone or date dependency.

## Useful Fixes

Prefer:
- Web-first assertions.
- Stable locators.
- Isolated test data.
- Explicit setup and cleanup.
- Waiting for user-visible outcomes.
- Traces and screenshots for investigation.

