# Verification And Hallucination

## What Hallucination Means

Hallucination means AI gives an answer that sounds confident but is not supported by the provided context.

Examples:
- It adds a password reset flow when the requirement did not mention one.
- It assumes an API returns `201 Created`.
- It writes selectors for elements it has never seen.
- It invents a database field or mobile permission.

## Verification Checklist

Before using AI output, check:

- Does every test case map to a real requirement, risk, or known product behavior?
- Are assumptions labeled?
- Are expected results observable?
- Are steps executable?
- Are priorities reasonable?
- Are duplicate cases removed?
- Is the automation code using real selectors or stable locators?
- Are API fields and status codes from real documentation?

## Prompt To Reduce Hallucination

```text
Use only the information I provide.
If information is missing, write "Unknown" and add a clarification question.
Do not invent screens, fields, APIs, roles, statuses, or business rules.
```

## Prompt To Audit AI Output

```text
Audit this QA artifact.
Mark each item as Supported, Assumption, Duplicate, Vague, or Missing Evidence.
Suggest corrections.

Artifact:
[paste output]
```

