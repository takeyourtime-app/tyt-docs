# Push notifications carry no personal data

**Status: draft** · 10 Dec 2026

Pushes go through Expo's push service, which hands them to Google (Android) and Apple (iOS), so their text leaves TYT's hosting. A push therefore carries no names, phone numbers or request notes ("You have a new request"); the app loads the details from the API once opened. Expo is named in the privacy notice.

## Considered options
- **Pushes with names** ("Rado requests Plumbing on Friday 10:00"): more useful, but personal data passes through Expo, Google and Apple.
- **Sending directly to Google and Apple:** one fewer intermediary, but more setup (keys and configuration for two platforms).
