# ADR-0002: Staff and owner mobile app with React Native + Expo

- **Status:** Accepted
- **Date:** 2026-11-29

## Context
TYT needs a mobile app for **staff and the owner**: handling booking requests (calling guests, confirming), today's schedule and booking management. Guests use the website. Each business has its own installation (ADR-0005), so the app must be **one generic app** that connects to a business's installation. Existing skills: .NET/C#, Angular, React.

## Options considered
1. **React Native + Expo** ⭐: reuses React and TypeScript; strong market demand; cloud builds for iOS without a Mac.
2. **.NET MAUI**: reuses C#; smaller market, less mature tooling; sharing models with the API would break ADR-0001.
3. **Flutter**: polished UI; new language (Dart) with no overlap.

## Decision
React Native with Expo (TypeScript). One generic app; the installation it connects to is chosen at login.

## Consequences
- Positive: fast path to a quality app; skills shared with the React website; matches client demand; no app-store listing per client.
- Negative: no C# reuse on mobile; the app can't carry each client's full branding in its store listing.
- Follow-up: how the app finds an installation (address entry or QR code) is defined in the mobile requirements.

## AI involvement
Comparison drafted with Claude; final choice mine.
