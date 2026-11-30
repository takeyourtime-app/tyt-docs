# Take Your Time (TYT) — Product definition

**Status: validated (v4)** · 29 Nov 2026

This is the agreed description of **what TYT is and what it does**. Everything else (requirements, project descriptions, code) is built from it.

---

## 1. Vision

**Take Your Time** is an appointment booking product for **one small business with one location**. It suits any business that works by appointment: salons, clinics, coaches, repair shops, tour operators and so on.

- **Customers** send a booking request in a few steps, **as guests**, with their name and phone number. No account, no password.
- **The business** calls the guest to confirm the booking. From then on, only the business can change or cancel it.
- **The business** (owner and staff) manages services, staff, schedules, bookings and **all its settings and branding** from a secure back-office and a mobile app.
- **Security is a core feature**, not an afterthought: TYT follows a recognised standard and protects personal data.

TYT is both a **portfolio demo** and a **product ready to deliver** to a real client.

---

## 2. Delivery model

| Topic | Decision |
|---|---|
| **Installation** | One business = one installation (own database, own web address) |
| **Operator** | I install, run and upgrade each installation **as a service** for the client |
| **Core product** | Generic, versioned and released (e.g. `v1.2.0`). **Identical for every client**; contains nothing client-specific |
| **Customisation** | **Only through the back-office settings** (section 4.10), stored in the installation's database. No configuration files, no client-specific code |
| **What is specific to an installation** | Its data (settings, services, staff, bookings) and its server settings (web address, database, secrets) |
| **Upgrade** | Replace the apps with a newer core version; all data and settings stay in the database |
| **Demo** | A normal installation loaded with a fictional business by a demo-data command |

```
          Core product (versioned, identical for all)
     tyt-api · tyt-web · tyt-admin · tyt-mobile · tyt-contract
                            │ release v1.4.0
          ┌─────────────────┼──────────────────┐
          ▼                 ▼                  ▼
   Demo installation   Client A installation  Client B installation
   (demo data)         own database:          own database:
                       settings, branding,    settings, branding,
                       services, bookings     services, bookings
```

---

## 3. Users and roles

| Role | Who | Account | Uses |
|---|---|---|---|
| **Guest** | A customer requesting an appointment | **None**: name + phone number | Customer website (booking request only) |
| **Staff** | Works at the business; confirms requests and manages all bookings | Yes, with two-step login | Back-office, mobile app |
| **Owner** | **Super user**: everything staff can do, plus settings, services, staff accounts and audit log | Yes, with two-step login | Back-office, mobile app |

**Operator** (me) is not a role in the app. At installation, I create the first owner account with a command. The owner then creates staff accounts.

---

## 4. Features (MVP)

### 4.1 Guest booking request (customer website)
- See the business: logo, name, description, address, phone number, opening hours, welcome message
- See the services: name, description, duration, price in the business's currency (for information only)
- Request a booking: choose a service → choose a staff member or "any" (if the business allows choosing) → choose a day → choose from a **screen showing only the available time slots** → enter **name, phone number** and an optional **comment** (extras, special requests) → read the privacy notice → send
- See a **booking reference** at the end (with a copy button and an "add to calendar" file), with the business's after-request message (e.g. "We'll call you to confirm")
- If online booking is paused, guests see the business's pause message instead of the booking flow
- That's all the guest can do online. To get information, change or cancel, the guest **calls the business** and gives the reference

### 4.2 Booking lifecycle
```
            guest sends request
                    │
                    ▼
               ┌─────────┐   staff can't reach guest,
               │ Pending │── or guest declines ──► Rejected
               └────┬────┘
   staff calls guest, guest agrees
                    ▼
              ┌───────────┐
              │ Confirmed │── cancelled by staff ──► Cancelled
              └─────┬─────┘
          appointment happens / guest doesn't come
                    ▼
          Completed      or      No-show
```
- A new request is **Pending**. A staff member or the owner calls the guest, then sets it to **Confirmed** or **Rejected**.
- A pending request **never expires**: it stays pending until staff act. Requests whose time has already passed are highlighted in the list.
- **Only staff and the owner** can confirm, reject, change, reschedule or cancel a booking.
- Each status change is recorded with who did it and when (audit log).

### 4.3 Services (back-office, owner)
- Create, edit, deactivate services: name and description (EN/FR), duration, price, staff who perform it

### 4.4 Staff (back-office, owner)
- Create, edit, deactivate staff members and their accounts
- Assign services
- Weekly working hours and time off

### 4.5 Availability (automatic)
- Free slots are calculated from: opening hours, closure days, staff working hours, time off, existing bookings, service duration, slot interval and booking policy
- **No double booking**, guaranteed even if two guests request the same slot at the same moment
- **Pending** and **Confirmed** bookings both block their slot, so it no longer appears to guests; **Rejected** and **Cancelled** bookings free it

### 4.6 Booking management (back-office and mobile, owner and staff)
- **Requests to confirm:** list of pending bookings, oldest first, with the guest's phone number (tap to call on mobile), name and comment
- Confirm or reject a pending booking (reject with a reason: unreachable, declined, other)
- Calendar: day and week views, filter by staff member, pending and confirmed shown differently
- Booking list with search by reference, name or phone number
- Create a booking for a customer who calls or walks in (created directly as **Confirmed**)
- Edit guest details and comment, reschedule, cancel, mark as **completed** or **no-show**
- **All staff and the owner** see and manage all bookings (the business works as one team on the phone)

### 4.7 Dashboard (back-office, owner and staff)
- **Number of requests waiting for confirmation**, today's bookings, upcoming bookings
- Simple statistics: bookings per week, cancellations, no-shows, most booked services

### 4.8 Back-office accounts and security
- Login with email and password **plus two-step verification** (authenticator app codes) for owners and staff
- Password reset, session timeout, log out from all devices
- Owner manages staff accounts (create, deactivate, reset two-step verification)
- **Audit log**: who did what and when (logins, booking changes, settings changes), viewable by the owner

### 4.9 Languages
- Everything in **English and French**: customer website, back-office, mobile app, messages
- Guests choose their language; dates, times and prices are formatted per language
- All times shown in the **business's time zone**

### 4.10 Settings (back-office, owner only)
All customisation of an installation is done here. Every change is recorded in the audit log.

| Group | Settings |
|---|---|
| **Business profile** | Name, description (EN/FR), address, phone, email |
| **Branding** | **Logo upload** (format and dimensions to be defined; the API serves a **default TYT logo** until one is uploaded) · **Theme**: choice from a list of **ready-made themes**, each checked for readability and contrast |
| **Regional** | Time zone · currency · default language for guests |
| **Opening hours** | Hours per weekday · closure days (holidays) |
| **Booking policy** | How far ahead guests can book (e.g. 60 days) · minimum notice before an appointment (e.g. 2 hours) · slot interval (e.g. every 15, 30 or 60 minutes) · whether guests can choose a staff member or only "any" |
| **Online booking** | On / paused, with a pause message for guests (EN/FR) |
| **Guest texts** (EN/FR) | Welcome message · message after a request · privacy notice shown on the booking form |

**Not configurable, by design:** security rules (two-step login, session duration, password rules). They are fixed by the product so an installation can't be made less secure.

### 4.11 First-run setup
- At installation, I (operator) create the first owner account with a command.
- At first login, the owner follows a **setup wizard**: business profile → regional settings → opening hours → booking policy → branding (logo, theme). Everything can be changed later in Settings.
- A **demo-data command** fills an installation with a fictional business (services, staff, bookings) for the demo and for tests.

---

## 5. Which app does what

| Feature | Customer website (React) | Back-office (Angular) | Mobile app (React Native) |
|---|---|---|---|
| Guest booking request | ✅ | | |
| Requests to confirm (call, confirm, reject) | | ✅ | ✅ (tap to call) |
| Calendar and booking management | | ✅ | ✅ |
| Create a booking for a caller | | ✅ | ✅ |
| Edit, reschedule, cancel a booking | | ✅ | ✅ |
| Mark completed / no-show | | ✅ | ✅ |
| Dashboard | | ✅ | ✅ Today's view |
| Services, staff accounts | | ✅ Owner only | |
| Settings and setup wizard | | ✅ Owner only | |
| Account and two-step login | | ✅ | ✅ |
| Audit log | | ✅ Owner only | |
| Branding (logo, theme) applied | ✅ | ✅ | ✅ (after connecting to the installation) |

The **mobile app is for owners and staff only**: one generic app that connects to its business's installation and then shows that business's logo and theme. Customers use the website, which is designed for phones.

---

## 6. Security

| Topic | What TYT does |
|---|---|
| **Standard** | Follows **OWASP ASVS Level 2** (a recognised security checklist for web applications), with a documented checklist showing how each relevant item is met |
| **Two-step login** | Required for owners and staff |
| **Audit log** | Records security, booking and settings actions; cannot be edited by users |
| **Personal data encryption** | Guest names and phone numbers are encrypted in the database; they can still be searched safely |
| **Guest requests** | Guests can't read or change any data online. Booking requests are protected against spam and bots (rate limiting per phone number and per connection, bot check). Booking references are random and not guessable |
| **Logo upload** | Allowed formats and size only; type checked from the file content; image re-processed by the server; no SVG |
| **Baseline** | HTTPS, secure headers, input validation, rate limiting, secrets outside the code, dependency and code scanning, least-privilege access |

---

## 7. Out of scope
Online payment and deposits · multiple locations · customer accounts · reviews and ratings · client-specific code · configuration files per client · external calendar sync · languages other than EN/FR.

## 8. Backlog (later scope)
| Item | Notes |
|---|---|
| Guest self-service | View, cancel or reschedule a booking online with reference + phone number |
| Phone verification at booking | One-time code by SMS; has a cost per message |
| Confirmations and reminders to guests | Channel to decide: SMS, WhatsApp or email |
| Export bookings | CSV export for the owner |
| Personal-data compliance (GDPR) | Consent, retention period, deletion on request |
| Free colour choice | Custom colours with automatic contrast check |
| Buffer time | Pause between appointments |
| Social media links | Shown on the guest website |
| Feature switches | Turn features on or off per installation |
| AI slot search | "Tuesday afternoon, haircut with Marie" |
| Customer history | All bookings of one phone number, no-show history |
| Multiple locations | |
| Online payment | |
