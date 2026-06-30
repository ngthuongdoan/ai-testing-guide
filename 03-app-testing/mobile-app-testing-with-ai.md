# Mobile App Testing With AI

## Use Cases

AI can help with:
- Device coverage planning.
- Permission testing.
- Offline and poor network scenarios.
- Push notification checks.
- App lifecycle testing.
- Upgrade and install scenarios.
- App store release checklist.

## Mobile Prompt

```text
You are a mobile QA assistant.
Create a mobile app test plan for this feature.

Include:
- iOS and Android differences
- Device coverage
- App lifecycle: install, update, background, foreground, kill, relaunch
- Network: offline, slow, reconnect
- Permissions
- Push notifications if relevant
- Data persistence
- Regression risks

Feature:
[paste feature]
```

## Mobile-Specific Risks

Check:
- Permission denied and permission changed later.
- App killed during an action.
- Network changes from Wi-Fi to mobile data.
- Orientation changes.
- Different screen sizes.
- Old OS versions.
- App update with existing user data.
- Deep links.
- Push notification tap behavior.

