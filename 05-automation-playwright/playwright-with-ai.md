# Playwright With AI

## Best Uses

Use AI to:
- Convert manual cases into automation candidates.
- Draft Playwright tests.
- Improve locator strategy.
- Explain failures.
- Refactor duplicated steps.
- Add assertions.
- Review flaky tests.

## Do Not Let AI Guess Selectors

Good locators:
- `getByRole`
- `getByLabel`
- `getByText` when stable
- `getByTestId` when agreed with developers

Risky locators:
- Long CSS paths.
- Auto-generated classes.
- Position-based selectors.
- Text that changes often.

## Prompt: Manual Case To Playwright

```text
You are a Playwright QA automation assistant.
Convert this manual test case into a Playwright test draft.

Rules:
- Prefer user-facing locators: getByRole, getByLabel, getByText.
- Add clear assertions after each important action.
- Do not invent selectors. Use placeholder locators when the UI detail is unknown.
- Keep the test readable for a junior automation engineer.

Manual case:
[paste case]
```

## Prompt: Review Playwright Test

```text
Review this Playwright test for reliability and maintainability.

Check:
- Locator stability
- Missing assertions
- Hard waits
- Race conditions
- Test data dependency
- Duplicated setup
- Flaky behavior risk

Suggest a corrected version.

Code:
[paste code]
```

## Example Skeleton

```ts
import { test, expect } from '@playwright/test';

test('user can log in with valid credentials', async ({ page }) => {
  await page.goto('/login');

  await page.getByLabel('Email').fill('user@example.com');
  await page.getByLabel('Password').fill('ValidPass123');
  await page.getByRole('button', { name: 'Log in' }).click();

  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
});
```

