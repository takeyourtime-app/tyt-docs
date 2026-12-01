# Product definition — open questions

Gaps found in the product definition (v4) on 30 Nov 2026, by comparing it with the docs definition and the ADRs. **Nothing here is decided.**

How to use this file:
- We go through the questions one topic at a time. Answers go into `product-definition.md`, which becomes v5.
- Questions marked **Before Step 2** change the scope, the domain model or the requirement files, so they are answered before `docs/product/` is written.
- Questions marked **Later** can stay open: they become *Open questions* in the docs file that needs them. In Step 12 at the latest, any question still here is moved to its docs file.
- Q1, Q2… are numbers for discussion only. They are not documentation IDs.

---

## Staff and accounts (§3, §4.4, §4.8)

**Q1 — Staff member vs account.** *Before Step 2.*
A *staff member* performs services and has working hours. An *account* logs in. Can a staff member exist without an account (e.g. a hairdresser who never uses the app)? Can someone have an account without being bookable (e.g. a receptionist)? Can the owner be bookable (e.g. a solo coach)? This decides the entities in Step 3.

**Q2 — Number of owners.** *Before Step 2.*
Exactly one owner, or several? Can ownership be transferred? Can the owner account be deactivated?

**Q3 — Password reset without messages.** *Before Step 2.*
§4.8 has password reset, but TYT sends no messages in the MVP (ADR-0006; confirmations and reminders are in the backlog). Does TYT send emails to staff and owners (reset links)? Or does the owner reset staff passwords, and the operator reset the owner's password with a command? Sending email adds a mail server to the server settings of every installation.

**Q4 — Lost authenticator.** *Later.*
The owner resets a staff member's two-step verification (§4.8). Who does it for the owner: the operator, with a command? Are there recovery codes?

**Q5 — Own account.** *Later.*
Can staff and owners change their own password? Do they choose their own language for the back-office and the mobile app?

## Guest booking request (§4.1)

**Q6 — "Any" staff member.** *Before Step 2.*
When the guest chooses "any", when is a staff member assigned: automatically when the request is sent (by which rule?), or by staff when they confirm? A slot is free if at least one suitable staff member is free; who takes it changes what the next guest can book.

**Q7 — Services per booking.** *Before Step 2.*
One service per booking, or several services in one visit?

**Q8 — Guest details.** *Later.*
One name field, or first and last name? Which phone numbers are accepted (one country, or international format)? Maximum length of the comment?

**Q9 — Guest language.** *Later.*
Is the guest's language stored with the request, so staff know which language to use when they call?

**Q10 — Privacy notice.** *Later.*
Does the guest only see the notice, or tick a box to accept it?

**Q11 — "Add to calendar" file.** *Later.*
The file is given while the booking is still pending. Does it say "requested, to be confirmed"? If the request is rejected, it stays in the guest's calendar.

**Q12 — Repeated requests.** *Later.*
Several pending requests from the same phone number: allowed, limited or refused? (Rate limiting protects against spam, not against this.)

**Q13 — Booking reference.** *Later.*
Length and characters of the reference, so that guests can read it out on the phone without confusion (e.g. no `0`/`O`).

## Booking lifecycle (§4.2, §4.6)

**Q14 — Guest cancels a pending request by phone.** *Before Step 2.*
Is the booking `Rejected` (reason "declined"), or can a pending booking be `Cancelled`? The diagram only allows `Cancelled` after `Confirmed`.

**Q15 — Reschedule.** *Before Step 2.*
Can both pending and confirmed bookings be rescheduled? Does a rescheduled booking keep its status?

**Q16 — Correcting mistakes.** *Before Step 2.*
Can `Completed`, `No-show`, `Rejected` or `Cancelled` be undone (e.g. a booking marked no-show by mistake), or are they final?

**Q17 — Cancellation reason.** *Before Step 2.*
Is a reason recorded when a booking is cancelled (e.g. by the guest or by the business), like the rejection reason? The dashboard counts cancellations.

**Q18 — Confirmed bookings in the past.** *Before Step 2.*
Are they marked `Completed` only by hand, or automatically after the appointment? If only by hand, past bookings can stay `Confirmed` forever and the statistics depend on it.

**Q19 — Bookings created or moved by staff.** *Before Step 2.*
Which availability rules apply when staff create a booking for a caller or reschedule one: opening hours, staff working hours, minimum notice (a walk-in is "now"), how far ahead, no double booking? Can staff override any of them?

## Services, staff and schedules (§4.3, §4.4, §4.5)

**Q20 — Deactivating with future bookings.** *Before Step 2.*
A service or a staff member is deactivated while future bookings use them. Is it refused, allowed with the bookings kept, or must the bookings be moved first?

**Q21 — Time off over existing bookings.** *Before Step 2.*
Same question when time off covers existing bookings. Is time off whole days only, or can it be a few hours?

**Q22 — Hours and closures.** *Later.*
Several periods per day for opening hours and working hours (e.g. a lunch break)? Closure days: single days, date ranges, holidays repeated every year?

**Q23 — Price.** *Later.*
Is a price required, or can it be empty ("on request") or zero? With decimals?

**Q24 — Duration and slots.** *Later.*
Must a service duration be a multiple of the slot interval? Must an appointment end before closing time and before the end of the staff member's hours?

**Q25 — Missing translations.** *Later.*
Are both languages required for service names, descriptions and guest texts, or is the other language shown when one is missing?

## Settings (§4.10)

**Q26 — Logo.** *Later.*
Accepted formats, maximum file size and dimensions ("to be defined" in §4.10).

**Q27 — Themes.** *Later.*
How many ready-made themes, and which? Do they apply to the back-office and the mobile app too (§5 says branding is applied in all three apps)? Which contrast level are they checked against (see Q42)?

**Q28 — Changing settings with existing bookings.** *Later.*
The time zone, opening hours or booking policy change while bookings exist. What happens to bookings that no longer fit?

**Q29 — Business email.** *Later.*
What is the email in the business profile used for: shown to guests, used as the sender of emails (Q3), both?

**Q30 — Currency.** *Later.*
Any currency, or a short list?

## First-run setup and demo (§4.11)

**Q31 — Before setup is finished.** *Later.*
What does the guest website show before the owner has finished the setup wizard? Is online booking paused until then? Can the wizard be skipped?

**Q32 — Demo data.** *Later.*
Does the demo-data command refuse to run on an installation that already has data? Is the public demo installation reset regularly, since visitors will change it?

**Q33 — First owner account.** *Later.*
What does the operator command take (email, temporary password)? Is two-step verification set up at first login?

## Mobile app (§5, ADR-0002)

**Q34 — Finding the installation.** *Later.*
How does the app find its installation: typing the web address, scanning a QR code shown in the back-office, or both (ADR-0002 follow-up)?

**Q35 — Learning about new requests.** *Before Step 2.*
The MVP sends no messages and §5 gives the mobile app no notifications. Do staff just check the list of requests, or are push notifications in scope? Requests never expire, so this decides how fast guests get a call.

**Q36 — Several installations.** *Later.*
Can one copy of the app connect to several installations (someone who works for two businesses)?

## Dashboard (§4.7)

**Q37 — Statistics.** *Later.*
Over which period (e.g. the last 4 weeks, or a chosen range)? Exact definitions: are cancellations a count or a rate, are rejected requests counted? What does the mobile "Today's view" show?

## Security and personal data (§6)

**Q38 — Guest comments.** *Later.*
Comments can hold personal or sensitive details (e.g. health information for a clinic). Are they encrypted like names and phone numbers?

**Q39 — Personal data compliance.** *Before Step 2.*
GDPR is in the backlog (§8), but an installation for a real client in the EU handles guests' personal data from day one. What minimum is in the MVP: how long bookings are kept, deletion on request, what the privacy notice must say? (Worth checking what a real client needs; this is not legal advice.)

**Q40 — Audit log retention.** *Later.*
How long are audit entries kept? Do they contain guest personal data?

**Q41 — Bot check.** *Later.*
Is a third-party service acceptable (it sees guests' connections), or must the check run on the installation itself? (The technical choice becomes an ADR in Step 6a.)

## Quality targets (non-functional requirements, Step 5)

**Q42 — Accessibility level.** *Later.*
Which level for the website, back-office and mobile app (e.g. WCAG 2.2 AA)? Theme contrast is checked against it.

**Q43 — Supported platforms.** *Later.*
Which browsers and which iOS and Android versions?

**Q44 — Performance and limits.** *Later.*
Response-time targets and rate-limit values. The figures in the NFR template are only examples.

## Operations (§2, ADR-0004, ADR-0007)

**Q45 — Backups.** *Later.*
Does the operator service include backups and restore? How often, kept how long?

**Q46 — Upgrades.** *Later.*
Is downtime acceptable during an upgrade? Must it be possible to go back to the previous version?

## Repositories

**Q47 — `portfolio` repository.** *Later (before Step 9).*
What is it? The docs definition lists `projects/portfolio.md`, but the product definition's list of core repositories (§2) doesn't include it.
