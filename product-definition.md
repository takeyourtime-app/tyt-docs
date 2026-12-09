# Take Your Time (TYT) — Product definition

**Status: draft (v6)** · 10 Dec 2026 · Replaces v5 (9 Dec 2026, in git history)

Capitalised terms (Customer, Professional, Booking…) are defined in [GLOSSARY.md](GLOSSARY.md).

## 1. What TYT is
A marketplace where **Customers** find **Professionals** (independent people who work alone, in any trade) and book a **Service** with them.

- Launches in **Madagascar**; other countries may follow.
- Screens and messages in **Malagasy, French and English**.
- **Free** for everyone at launch. Customers pay Professionals directly (cash, mobile money); no money goes through TYT.
- **I run TYT** as my own product: one platform, operated by the TYT team (Admins).

**Aim:** a real product launched with real Customers and Professionals, and a portfolio piece that shows a docs-first, AI-assisted workflow and security.

## 2. Users
Each person has one **Account**, used in the app and on the website.

| Role | Who | Uses |
|---|---|---|
| **Customer** | Any Account | Website, mobile app |
| **Professional** | An Account that passed Verification; can also book as a Customer | Mobile app |
| **Admin** | The TYT team | Admin back-office |

## 3. Professionals and Services
- **Verification:** a Professional signs up, gives their CIN and a verified phone number, and an Admin checks them. The Profile goes public only after that. A NIF and STAT number are optional; giving them adds a **Registered business** mark to the Profile.
- **Service:** name, fixed duration, price (in ariary), one **Category** and one **Location**: at the Professional's address, at the Customer's address, or online. Work of unknown length is offered as a first visit.
- **Categories:** a list managed by Admins, translated in MG/FR/EN. Professionals can suggest new ones; Admins approve them. A Professional appears under every Category they offer a Service in.
- **Areas:** each Professional has one **Home Area** and, for Services at the Customer's address, a list of **Travel Areas**.
- **Online Services:** TYT hosts no calls. The Service names the tool (WhatsApp video, Google Meet…); the Professional sends the details directly once the Booking is Confirmed.
- **Availability:** **Working hours**, **Time off**, and a **Gap** kept free after each Booking. **Free time** = Working hours − Time off − held and Confirmed Bookings and their Gaps.

## 4. Search
Customers choose a Category, then an Area (town, then neighbourhood, from a list), and optionally a day. Results show Profiles with rating, most frequent Tags, "from" price and the Registered business mark. Online Services appear whatever the Area.

## 5. Bookings
- **Request:** the Customer picks a Service and a Free time, and can add a short note ("leak under the kitchen sink"). The request holds that time.
- **Approval:** the Professional accepts or declines. Without an answer, the request expires after **24 h, or at the start time if sooner**.
- **No overlap:** a Customer cannot have two Bookings (requested or Confirmed) that overlap in time.
- **Cancellation:** either side can cancel at any time and gives a reason. Cancelling a Confirmed Booking less than 24 h before its start is a **Late cancellation**: it shows on the Customer's record (seen by Professionals with their Reviews) or on the Professional's Profile. Withdrawing a request is never late.
- **No rescheduling:** to move a Booking, cancel it and make a new request.
- **Outcome:** after the end time, both sides are asked whether it happened. They have 48 h to answer:
  - both say yes, or nobody answers → `Completed`;
  - one side answers, the other is silent → the given answer stands;
  - the answers contradict → `Disputed`, and an Admin decides.
- **Contesting a no-show:** a no-show recorded against someone can be contested with a Report for 30 days.
- **History:** every change records who made it and when. Both sides see the history; actions by an Admin are marked as such.

```mermaid
stateDiagram-v2
    state "Customer no-show" as CustomerNoShow
    state "Professional no-show" as ProfessionalNoShow
    [*] --> Requested
    Requested --> Confirmed: Professional accepts
    Requested --> Declined: Professional declines
    Requested --> Expired: no answer in 24 h or by start
    Requested --> Cancelled: Customer withdraws
    Confirmed --> Cancelled: either side or Admin
    Confirmed --> Completed: both say yes, or no answers in 48 h
    Confirmed --> CustomerNoShow: reported, not contradicted
    Confirmed --> ProfessionalNoShow: reported, not contradicted
    Confirmed --> Disputed: contradictory answers
    Disputed --> Completed: Admin decides
    Disputed --> CustomerNoShow: Admin decides
    Disputed --> ProfessionalNoShow: Admin decides
```

## 6. Reviews
- **Two-way:** after a `Completed` Booking, the Customer reviews the Professional and the Professional reviews the Customer.
- **Content:** a rating from 1 to 5, **Tags** from a fixed list (e.g. "on time", "respectful", "neat work"), shown in each reader's language, and an optional text.
- **Review window:** 7 days. Reviews stay hidden until both are written or the window ends; after that, no Review can be written or changed.
- **Visibility:** Reviews of a Professional are public on their Profile. Reviews of a Customer are seen only by Professionals who receive a request from them, and by the Customer.

## 7. Contact between Customer and Professional
- No chat in TYT. Before acceptance, the only message is the request note.
- Once a Booking is Confirmed, each side sees the other's verified phone number. Numbers are hidden again 7 days after the Booking ends.
- TYT never stores exact addresses: the two sides arrange them by phone. Before Confirmed, only Areas are visible.

## 8. Admins
- Review Verifications and Category suggestions; handle Reports and Disputes.
- **Full support access:** can change or cancel any Booking and act on a user's behalf. Every such action is marked in the Booking's history.
- **Suspension:** hides the Account's Profile and cancels all its pending and upcoming Bookings, marked "Cancelled by Admin", with no Late cancellation for the other side.

## 9. Apps
| App | For | Notes |
|---|---|---|
| Website (React) | Customers | Mobile-first. Browse Profiles and book. No notifications: suggests the app for updates. |
| Mobile app (React Native) | Customers and Professionals | One app, one Account; switch between "Booking" and "My business". Push notifications. |
| Admin back-office (Angular) | Admins | |
| API + shared contract | All apps | |

## 10. Accounts and sign-in
- Sign-in with phone number + password. The phone number is proven by an SMS code at sign-up and at password reset.
- Professionals also enter an SMS code when signing in on a new device.
- Admins always use a second step from an authenticator app.

## 11. Privacy
Madagascar's personal-data law is the legal floor; TYT is designed to GDPR level: collect only what is needed, let people see, download and delete their data, delete ID documents after Verification.

## 12. Out of scope
Payments in TYT · exact addresses · chat · video calls · rescheduling · notifications on the website · SMS notifications.

## 13. Open questions
1. **Launch area:** all of Madagascar, or one town first (e.g. Antananarivo)?
2. **Revenue model** after launch (e.g. a monthly plan for Professionals).
3. **Booking horizon:** how far ahead, and how close to the start time, a Customer can request.
4. **Search order:** how results are ranked.
5. **Review rules:** can a Professional reply to a Review? What rules do Admins use to remove one?
6. **Blocking:** can a Professional block a specific Customer?
7. **Account deletion:** what happens to Bookings, Reviews and history.
8. **Data retention** beyond ID documents and phone numbers.
9. **Minimum age** for an Account.
10. **Lists:** who maintains the Area and Tag lists, and how a suggested Category is approved.
11. **Hosting:** where the platform runs.
12. **Security baseline:** v5 named OWASP ASVS Level 2, an audit log, encryption of personal data and spam/bot protection for requests. Do they carry over to v6?
