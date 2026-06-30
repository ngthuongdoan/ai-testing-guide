# Intermediate Exercises

## Exercise 1: Web Feature Test Plan

Feature:

```text
Users can upload a profile avatar. Supported file types: PNG and JPG. Max size: 5 MB.
After upload, the avatar appears on the profile page and in the top navigation.
```

Task:
- Generate test cases.
- Add edge cases.
- Add accessibility checks.
- Add regression risks.

## Exercise 2: API Test Cases

API:

```text
POST /users
Body: email string required, name string required, age number optional
Returns 201 with id, email, name, age
Returns 400 for validation errors
```

Task:
- Generate API tests.
- Ask AI to identify missing documentation questions.

## Exercise 3: Automation Candidate Selection

Take 20 manual regression cases from a real project.

Task:
- Ask AI to rank them as high, medium, or low automation value.
- Review the ranking manually.

