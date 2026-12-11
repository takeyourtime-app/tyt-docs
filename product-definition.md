# Take Your Time (TYT) — Product definition

**Status: draft (v6)** · 10 Dec 2026 · Replaces v5 (9 Dec 2026, in git history)

Capitalised terms (Customer, Professional, Booking…) are defined in [GLOSSARY.md](GLOSSARY.md).

## 1. What TYT is
A marketplace where **Customers** find **Professionals** (independent people who work alone, in any trade) and book a **Service** with them.

- Launches in **greater Antananarivo** (the city and its nearby suburbs); other towns, then other countries, may follow.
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

- **Age:** every Account holder is **18 or over**. Customers confirm it at sign-up; Professionals prove it through their CIN.
- **Booking for someone else:** a Customer can book for another person (a child, a parent) from their own Account, and remains responsible for the Booking.

## 3. Professionals and Services
- **Verification:** a Professional signs up, gives their CIN and a verified phone number, and an Admin checks them. The Profile goes public only after that. On a refusal, the Admin gives a reason from a fixed list, with an optional note; the Professional can fix the problem and ask again, as often as needed. A NIF and STAT number are optional; giving them adds a **Registered business** mark to the Profile.
- **One CIN, one Professional:** at Verification, TYT keeps a **Fingerprint** of the CIN number and refuses a second Verification with the same CIN.
- **Launch area:** at launch, every Professional's Home Area is in greater Antananarivo, including Professionals who offer only online Services.
- **Service:** name, description (up to 500 characters), fixed duration, price (in ariary), one **Category** and one **Location**: at the Professional's address, at the Customer's address, or online. Work of unknown length is offered as a first visit.
- **Categories:** a list managed by Admins, translated in MG/FR/EN. A Professional appears under every Category they offer a Service in.
- **Suggesting a Category:** a Professional who finds no fitting Category suggests one for their Service. An Admin decides within 3 working days:
  - approve it;
  - merge it into an existing Category, which the Professional accepts or replaces with another;
  - refuse it, with a reason: the Professional picks an existing Category, or the Service goes offline.

  Meanwhile the Service is live on the Profile and found by text search, but listed under no Category.
- **Areas:** each Professional has one **Home Area** and, for Services at the Customer's address, a list of **Travel Areas**.
- **Online Services:** TYT hosts no calls. The Service names the tool (WhatsApp video, Google Meet…); the Professional sends the details directly once the Booking is Confirmed.
- **Availability:** **Working hours**, **Time off**, and a **Gap** kept free after each Booking. **Free time** = Working hours − Time off − held and Confirmed Bookings and their Gaps, within the Professional's Booking horizon and Minimum notice.
- **Booking horizon and Minimum notice:** each Professional sets how far ahead Customers can request (default 60 days, at most 1 year) and how close to the start time (default 2 hours).

## 4. Search
- **Browse:** Customers choose a Category, then an Area (town, then neighbourhood, from a list), and optionally a day.
- **Text search:** a search box next to the Category choice matches Service names and descriptions, Category names in MG/FR/EN, and Professionals' names, always within the chosen Area. It ignores case and accents, tolerates small spelling mistakes, and matches the start of words ("plomb" finds "plomberie").
- **Results** show Profiles with rating, most frequent Tags, "from" price, the Registered business mark and the **New mark**. With text search, the matching Service is shown. Online Services appear whatever the Area.
- **Order:** by default, a score: the rating adjusted for the number of Reviews (one 5-star Review does not beat fifty averaging 4.8), lowered by Professional no-shows and Late cancellations.
  - Professionals with fewer than 3 Reviews carry the New mark and are mixed into the first page, so they can earn their first Reviews.
  - With text search, matches in a Service name, a Category or a Professional's name come before matches found only in a description.
  - Customers can re-sort by price or by soonest Free time.
- **No paid placement:** the order cannot be bought.
- **Searches with no results:** Admins see the words that found nothing, as totals only, never linked to a person.

## 5. Bookings
- **Request:** the Customer picks a Service and a Free time, and can add a short note ("leak under the kitchen sink"). The request holds that time.
- **Open requests:** a Customer can have at most **3** Bookings in `Requested` at once.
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
- **Block:** from a request or a past Booking, a Professional can Block a Customer, who can then no longer send them requests and is told "not available to you". A Block does not cancel Confirmed Bookings and can be undone. Admins can see Blocks.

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
- **No replies:** a Review stands as written. Someone who finds a Review unfair sends a Report.
- **Removal:** when a Review's text breaks the Content rules, an Admin removes the text only; the rating and Tags stay, and the Review shows "Text removed by TYT". The whole Review is removed only if the Booking turns out to be fake. Every removal goes in the audit log.

## 7. Contact between Customer and Professional
- No chat in TYT. Before acceptance, the only message is the request note.
- Once a Booking is Confirmed, each side sees the other's verified phone number. Numbers are hidden again 7 days after the Booking ends.
- TYT never stores exact addresses: the two sides arrange them by phone. Before Confirmed, only Areas are visible.

## 8. Content rules
Every free text in TYT follows the same **Content rules**: request notes, Profile text, Service names and descriptions, and Review text. They must not contain insults or hate, threats, phone numbers, addresses, links, or content unrelated to their purpose.

- Phone numbers and links are caught when the text is entered, where possible.
- Admins remove what breaks the rules, after a Report.

## 9. Admins
- Review Verifications and Category and Area suggestions; handle Reports and Disputes.
- **Reports:** sent from a Profile, a Review, a request or a past Booking. The reporter learns only "action taken" or "no breach found". The reported person is told what changed and why, but not who reported, unless that is obvious (as with a contested no-show).
- **Full support access:** can change or cancel any Booking and act on a user's behalf. Every such action is marked in the Booking's history.
- **Suspension:** hides the Account's Profile and cancels all its pending and upcoming Bookings, marked "Cancelled by Admin", with no Late cancellation for the other side. Deleting a Suspended Account does not let the person sign up again (see §13).
- **Lists** that Admins maintain:
  - **Areas:** everyday neighbourhood names across greater Antananarivo (the city and nearby suburbs such as Ivato or Andoharanofotsy), with their MG/FR spellings. Professionals can suggest a missing name; Admins decide.
  - **Tags:** two lists, one for Reviews of Professionals and one for Reviews of Customers (a Tag can be on both), translated in MG/FR/EN, each marked positive or negative. A retired Tag stays on old Reviews but can no longer be chosen. Tags cannot be suggested.
  - **Categories:** see §3.

## 10. Apps
| App | For | Notes |
|---|---|---|
| Website (React) | Customers | Mobile-first. Browse Profiles and book. No notifications: suggests the app for updates. |
| Mobile app (React Native) | Customers and Professionals | One app, one Account; switch between "Booking" and "My business". Push notifications. |
| Admin back-office (Angular) | Admins | |
| API + shared contract | All apps | |

**Push notifications** (mobile app only):
- **Booking changes:** any change to a Booking that the person did not make themselves: new request, accepted, declined, expired, withdrawn, cancelled, outcome decided by an Admin.
- **Reminder:** the evening before a Confirmed Booking, to both sides, unless it was confirmed after that.
- **Prompts to act:** the "did it happen?" question after the end time; the Review window when it opens and on its last day.
- **Decisions about the person:** Verification result, a Category or Area suggestion decided, the result of a Report they sent, a measure taken after a Report about them (Review text removed, Suspension…).

## 11. Accounts and sign-in
- Sign-up is open to **Malagasy mobile numbers (+261)** only.
- Sign-in with phone number + password. The phone number is proven by an SMS code at sign-up and at password reset.
- Professionals also enter an SMS code when signing in on a new device.
- Admins always use a second step from an authenticator app.
- Each Account sees its own recent sign-ins (time, device, approximate place), so its owner can spot someone else using it.

## 12. Security
- **Standard:** OWASP ASVS **Level 2**.
- **Audit log:** an append-only record of sign-ins (successful and failed), password resets, new-device codes, Verification decisions, Suspensions, Admin actions on someone's behalf, Review removals, and data downloads and deletions. Admins read it in the back-office; nobody can change or erase an entry.
- **Encryption:**
  - HTTPS for every connection.
  - All stored data encrypted at rest.
  - CIN images also encrypted with their own key, readable only through the Admin Verification screen.
- **Spam and bot protection:**
  - Rate limits on SMS codes, sign-in and requests (for example, at most 3 SMS codes per phone number per hour, and a growing delay after failed sign-ins).
  - A bot check before any SMS code is sent (sign-up, password reset, new device).
  - Malagasy numbers only, and at most 3 open requests per Customer.

## 13. Privacy
Madagascar's personal-data law (Law 2014-038) is the legal floor; TYT is designed to GDPR level: collect only what is needed, and let people see, download and delete their data.

- **Fingerprints:** when TYT must recognise a CIN or phone number without keeping it, it keeps a Fingerprint: a keyed one-way code that cannot be read back.
- **Account deletion:**
  - pending and upcoming Bookings are cancelled;
  - name, phone number and photo are erased;
  - past Bookings stay in the other side's history as "Deleted account";
  - Reviews the person wrote stay, unsigned; Reviews about them are removed;
  - a Professional's Profile disappears;
  - deletion waits while a Dispute or Report about the Account is open.
- **After a Suspension:** if a Suspended Account is deleted, the Fingerprints of its phone number (and CIN, for a Professional) are kept so the person cannot sign up again. Any other deleted Account leaves nothing behind, and its phone number is free again.
- **Retention:**

| Data | Kept |
|---|---|
| CIN images | Until the Verification decision |
| CIN Fingerprint | While the Professional's Account exists; after deletion only if Suspended |
| Phone Fingerprint | After deletion, only for a Suspended Account |
| Request note | 30 days after the Booking ends |
| Bookings and their history | While the Accounts exist; anonymised when one is deleted |
| Reports and Disputes | 2 years after they close |
| Audit log entries | 12 months |
| Accounts with no sign-in for 3 years | Deleted, after a notice in the app; people who use only the website or no longer have the app are not warned |
| Backups | Roll over within 30 days, so erased data leaves them within a month |
| Searches with no results | Totals only, never linked to a person |

- **Hosting:** AWS, Paris region (EU). GDPR applies there, and the EU meets the adequacy condition for personal data sent abroad from Madagascar.
- **Third parties:** the hosting provider, the SMS provider, the push service and the bot-check service are named in the privacy notice.

## 14. Out of scope
Payments in TYT · exact addresses · chat · video calls · rescheduling · notifications on the website · SMS notifications · replies to Reviews · paid placement in Search.

## 15. Open questions
1. **Revenue model** after the free launch. Already settled: money never passes through TYT, so it cannot take a cut of payments, and Search has no paid placement.
2. **Malagasy law check:** the CMIL, Madagascar's data-protection authority, is running. Its members were sworn in in August 2025, and in February 2026 it was registering files and could warn, fine and seize databases (Malagasy press). TYT will likely have to declare its processing to the CMIL, or get its permission (for CIN numbers, for example), before launch. Still to check against the official text of Law 2014-038: the rules for sending personal data abroad, and which filing TYT needs.
