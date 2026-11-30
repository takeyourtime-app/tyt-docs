# ADR-0006: Guest booking requests, confirmed by phone

- **Status:** Accepted
- **Date:** 2026-11-29

## Context
Small businesses want booking to be effortless for customers, but they also want to stay in control and talk to the customer. Accounts and passwords put customers off.

## Options considered
1. **Customer accounts** with self-service: more features, but friction and more personal data to protect.
2. **Guest booking with online self-service** (reference + phone to cancel or reschedule): convenient, but exposes booking data online.
3. **Guest booking request, confirmed by phone** ⭐: the guest sends a request with name, phone number and comment; staff call to confirm; only staff change bookings.

## Decision
Option 3.
- Guests have no account. They choose a free slot and send a request; they get a booking reference.
- A request is **Pending** and **blocks its slot**. It never expires.
- Staff or the owner call the guest, then set the booking to **Confirmed** or **Rejected**.
- Only staff and the owner can change, reschedule or cancel a booking. Guests call the business.

## Consequences
- Positive: no customer accounts to secure; guests can't read or change data online, so the attack surface is small; matches how many small businesses work.
- Negative: confirmation needs a phone call; requests can stay pending; no messages to guests in the MVP.
- Risk: spam or fake requests, mitigated by rate limiting and a bot check (phone verification is in the backlog).

## AI involvement
Alternatives listed with Claude; the business process is mine.
