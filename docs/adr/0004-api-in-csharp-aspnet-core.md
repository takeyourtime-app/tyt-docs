# The API in C# with ASP.NET Core

**Status: draft** · 10 Dec 2026

The API and its worker are written in C# on ASP.NET Core (.NET 10, a long-term-support version), while the three front ends are TypeScript. C# is my strongest language, and ASP.NET Core has sign-in, data-protection keys and rate limiting built in, which carry much of the OWASP ASVS Level 2 work.

## Considered options
- **TypeScript on Node (NestJS):** one language across TYT, but less depth of experience for the security-heavy parts.
