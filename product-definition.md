# Take Your Time (TYT) — Product definition

**Status: draft (v5, short)** · 9 Dec 2026 · Replaces v4 (29 Nov 2026, in git history)

## 1. What TYT is
An appointment booking product for **one small business with one location** (salon, clinic, coach, repair shop…).

- **Guests** request a booking online with their name and phone number. No account.
- **The business** calls the guest to confirm. After that, only the business can change or cancel the booking.
- **Owner and staff** manage everything from a back-office and a mobile app.

**Aim:** ready to deliver to a real client (EU rules apply), and a portfolio piece that shows a docs-first, AI-assisted workflow and security.

## 2. Users
| Role | Account | Uses |
|---|---|---|
| **Guest** | None (name + phone number) | Customer website |
| **Staff** | Yes, two-step login | Back-office, mobile app |
| **Owner** | Yes, two-step login; can do everything staff can, plus settings, services and staff | Back-office, mobile app |

## 3. Features
- **Booking request (guest):** choose a service, a staff member (or "any"), and a free time slot, then enter name and phone number. The guest gets a booking reference. To change or cancel, the guest phones the business.
- **Booking lifecycle:** `Pending` → `Confirmed` or `Rejected`. `Confirmed` → `Completed`, `No-show` or `Cancelled`. Every change records who made it and when.
- **Availability:** free slots come from opening hours, staff hours, time off and existing bookings. No double booking. `Pending` and `Confirmed` bookings both block their slot.
- **Booking management (staff, owner):** list of requests to confirm, calendar, search, create a booking for someone who phones in, reschedule, cancel.
- **Services and staff (owner):** services (name, duration, price); staff, their services and working hours.
- **Settings (owner):** business profile, logo and theme, time zone, opening hours, booking rules. This is the only way to customise an installation.
- **Languages:** English and French everywhere.

## 4. Apps
| App | For |
|---|---|
| Customer website (React) | Guests |
| Back-office (Angular) | Owner and staff |
| Mobile app (React Native) | Owner and staff |
| API + shared contract | All apps |

## 5. Delivery
One business = one installation (its own database and web address). I install and run each one as a service. The core product is the same for every client.

## 6. Security
OWASP ASVS Level 2 · two-step login for staff and owners · audit log · guest names and phone numbers encrypted · booking requests protected against spam and bots.

## 7. Out of scope
Online payment · multiple locations · customer accounts · reviews · calendar sync · languages other than EN/FR.
