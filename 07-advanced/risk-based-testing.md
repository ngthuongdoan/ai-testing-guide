# Risk-Based Testing With AI

## Goal

Use AI to help decide what to test first when time is limited.

## Prompt

```text
You are a QA lead.
Analyze this feature and create a risk-based testing plan.

Score each area from 1 to 5 for:
- User impact
- Business impact
- Technical complexity
- Change size
- Past defect likelihood

Then recommend:
- Must-test before release
- Should-test if time allows
- Can-test later
- Automation candidates

Feature/change:
[paste context]
```

## Review Questions

Ask:
- What would hurt users most?
- What would block money, signup, login, checkout, or core usage?
- What changed recently?
- What depends on integrations?
- What has failed before?
- What has weak observability?

