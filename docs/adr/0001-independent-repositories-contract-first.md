# Independent repositories linked by a contract written first

**Status: draft** · 10 Dec 2026

TYT has one repository per part (`tyt-contract`, `tyt-api`, `tyt-web`, `tyt-mobile`, `tyt-admin`, besides `tyt-docs`), and the parts share nothing but the API contract: no shared code. The contract is an OpenAPI document written by hand before the code that implements it, and released with version numbers. The API is checked against it, and each app generates its client from it. Every part stays replaceable, keeps its own history and CI, and the front ends can run against a mock before the API exists.

## Considered options
- **One repository** with the docs, the contract and every app: one pull request per change and nothing to copy, but the parts lose their separate history and CI.
- **Code-first contract**, generated from the API's code: less writing, but the contract would follow the code instead of leading it.

## Consequences
A contract change takes a release of `tyt-contract`, then a pull request in each repository that uses it.
