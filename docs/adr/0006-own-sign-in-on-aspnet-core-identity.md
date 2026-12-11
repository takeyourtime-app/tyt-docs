# Own sign-in on ASP.NET Core Identity, not AWS Cognito

**Status: draft** · 10 Dec 2026

Sign-in is built in the API on ASP.NET Core Identity. TYT's rules are unusual: Malagasy numbers only; SMS codes at sign-up, at password reset and, for Professionals, on a new device; an authenticator app for Admins; each Account's own recent sign-ins; Fingerprints that stop Suspended phone numbers from signing up again. Keeping them all in TYT's code makes them testable, and makes sign-in the centre of the ASVS Level 2 work. Browsers use secure HttpOnly cookies; the mobile app uses short-lived access tokens with a refresh token in the device's secure storage.

## Considered options
- **AWS Cognito:** AWS runs accounts, SMS codes and authenticator apps, so there is less code; but most of TYT's rules would need workarounds through extra Lambda functions, sign-in would be tied to AWS, and it is billed per active user.
