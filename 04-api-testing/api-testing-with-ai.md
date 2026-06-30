# API Testing With AI

## Use Cases

AI can help with:
- Test cases from API documentation.
- Request and response examples.
- Negative tests.
- Boundary tests.
- Schema validation.
- Authentication and authorization checks.
- Contract testing ideas.

## API Prompt

```text
You are an API QA assistant.
Analyze this API documentation and create API test cases.

Output a table with:
ID, Endpoint, Method, Scenario, Request Data, Expected Status, Expected Response, Priority.

Include:
- Happy path
- Required field missing
- Invalid type
- Boundary values
- Authorization
- Idempotency where relevant
- Rate limit or throttling if documented

Rules:
- Use only documented fields and status codes.
- Mark unknown behavior as a clarification question.

API docs:
[paste docs]
```

## API Review Checklist

Check:
- Are status codes documented?
- Are required and optional fields clear?
- Are enum values tested?
- Are date/time formats tested?
- Are authorization roles tested?
- Are pagination, filtering, and sorting tested?
- Are error response structures validated?
- Are repeated requests handled correctly?

