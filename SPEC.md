# Bridlewise product spec

Bridlewise is farm management software for riding schools, livery yards and show barns. It is built by Cahoot Technologies, Inc.

This spec describes what the working prototype (`index.html`) does today. It is the shared brief for every person and tool building the production version, including Google AI Studio and Claude Code. Where the spec and the prototype disagree, the prototype's behaviour is the reference until the spec is updated.

## 0. Ground rules (read first)

1. **Sample data only** until a farm signs a contract. Never present sample data as a real farm's records.
2. **The Windsor Stables preset is a proposal demo.** Its banner must keep saying: *"Proposal demo. All names, horses, prices and schedules are sample data, not Windsor Stables records."*
3. **Payments stay in test mode** until a payment provider (Stripe) account is live and approved. Never collect real card or bank details in a demo.
4. **Show names are fictional.** Never use a real show's name, logo or branding.
5. **Original art and logos only.**
6. **No secrets in code.** API keys, including any Gemini or Stripe key, never go into the front end or the public repo.
7. **Every barn's data is separate.** No query may ever return another farm's records.
8. **Plain language in the UI.** Messages name the horse, rider or trainer and say what to do, for example "Biscuit is on box rest (bute)".

## 1. Who uses it

| Role | Can do | Can't do |
|---|---|---|
| **Barn manager / owner (admin)** | Everything | – |
| **Trainer** | See the schedule ("My lessons" or "Everyone"), book and edit lessons, see horses, people, arenas and health | Billing, stalls, leasing, shows, admin settings |
| **Display screen** | Read-only, full-screen day board for the barn wall | Any editing |
| *(Later)* **Rider / owner portal** | See own lessons, bills and receipts; pay online | Anyone else's data |

## 2. Modules

| # | Module | What it does |
|---|---|---|
| 1 | **Schedule** | Day board by time or as a list; previous/next/today; "Book a class" quick booking with auto horse pick; copy day plan; banner of lessons that clash with shows, with one-tap fixes |
| 2 | **Display mode** | Full-screen board for a barn TV |
| 3 | **Horses** | Profile, type, suitable levels, work limits, lease price, Coggins/vaccine/health-certificate dates, in or out of work |
| 4 | **People** | Riders (level, weight, trainer) and trainers (levels they teach) |
| 5 | **Arenas** | Name and rider capacity |
| 6 | **Health** | Medications with dates, frequency and work restriction; doses due |
| 7 | **Stalls** | Barns, stalls, status (available, let, reserved, maintenance), rentals with livery/board type and monthly rate, payments |
| 8 | **Leasing** | Full, half and part leases, days of the week, fees, deposits, payments |
| 9 | **Shows** | Shows, entries (rider, horse, division, classes), entry costs, readiness checks, trainers going, results |
| 10 | **Billing** | Accounts per person, lesson prices, take payment (test mode), receipts, statements, monthly revenue with drill-down by stream and trainer |
| 11 | **Admin** | Farm profile (name, place, accent colour, terms, levels, board types), presets, sample data, backup and restore, trainer view switch |

## 3. Data model

Every record has `id` (string) and, in production, `farmId`, `createdAt`, `updatedAt` and `updatedBy`. Dates are `YYYY-MM-DD` in the farm's time zone; times are `HH:MM`. Money is in US dollars, stored in cents in production.

| Collection | Key fields |
|---|---|
| **horses** | name, type (`Pony`, `Horse`, `Senior`, `Young`), levels[], maxLessons, maxMinutes, maxRiderKg, active, leaseFee, coggins (date), vaccines (date), healthCert (date), notes |
| **riders** | name, level, weightKg, trainerId, contact, notes |
| **trainers** | name, levels[] taught, contact |
| **arenas** | name, capacity (riders at once; default 5) |
| **lessons** | date, start, minutes, arenaId, trainerId, level, kind, title, price (optional override), pairs[] of {riderId, horseId} |
| **meds** | horseId, drug, frequency, start, end, restriction (`none`, `light`, `rest`), notes |
| **stalls** | name/number, barn, status, notes |
| **rentals** | stallId, owner, horse, livery, rate (monthly), start, end, payments[] |
| **leases** | horseId, riderId, kind (`full`, `half`, `part`), days[] (weekday numbers), start, end, rate, deposit, includes, notes, payments[] |
| **payments** | date, payer, method (card or ACH, test mode), amount, status (`paid`, `declined` and so on), allocs[] of {type: `lessons`, `show`; id; amount} |
| **shows** | name, start, end, rating (`A`, `B`, `C` or unrated), outOfState, closes (entry deadline), classFee, officeFee, stallFee, haul, dayFee, braidFee, trainers[] (trainerIds going) |
| **entries** | showId, riderId, horseId, division, classes, days, braid, place (result or `Scratched`), created |
| **settings** | one `farm` record: name, place, note, accent, term (`Livery` or `Board`), levels[], board[] of [type, monthly price, description], prices{} per lesson kind, preset |

**Defaults by horse type:**

| Type | Max sessions a day | Max minutes a day | Max rider weight (kg) |
|---|---|---|---|
| Pony | 3 | 120 | 55 |
| Horse | 4 | 180 | 100 |
| Senior | 2 | 60 | 85 |
| Young | 2 | 60 | 85 |

**Rider levels.** The default levels are Beginner → Novice → Intermediate → Advanced → Pro, and each farm can rename them. For example, the Windsor demo uses Walk-trot → Cross-rails → Short stirrup → Hunters → Jumpers.

**Lesson kinds and default prices:**

| Kind | Default price |
|---|---|
| Private | $85 |
| Semi-private | $70 |
| Group | $55 |
| Training ride | $65 |
| Hack | $45 |
| Clinic | $120 |

## 4. Bridlewise checks (the rules)

Checks return a list of **errors** (problems; the save button changes to "Save anyway", so the user must deliberately override) and **warnings** (things to check). Each message is unique, written in plain language, and names who and what is involved.

### 4.1 Lesson checks

| Check | Level |
|---|---|
| No arena chosen | Error |
| Arena over capacity at any 5-minute point (counting all overlapping lessons in that arena) | Error |
| Trainer is going to a show that day | Error |
| Trainer is teaching another overlapping lesson | Error |
| Trainer isn't listed for this level | Warning |
| Rider is at a show that day (entered, not scratched) | Error |
| Rider is in another overlapping lesson, or listed twice | Error |
| Rider is one level below the lesson | Warning |
| Rider is two or more levels below the lesson | Warning |
| Rider has no horse | Warning |
| Horse is out of work | Error |
| Horse assigned to two riders, or in an overlapping lesson | Error |
| Horse not suitable for the lesson's level or the rider's level | Warning |
| Rider is over the horse's weight limit | Error |
| Horse would exceed its sessions per day or minutes per day | Error |
| Less than 15 minutes' rest between the horse's sessions | Warning |
| Horse is away at a show that day | Error |
| Horse is on full lease to someone else | Error |
| Horse is on half or part lease to someone else on that weekday | Warning |
| Horse is on box rest (medication restriction `rest`) | Error |
| Horse is on light work and the lesson is above the second level | Warning |
| Horse is on light work and would do more than 45 minutes that day | Warning |

Two lessons **overlap** when they're on the same date and their time ranges intersect (start plus minutes).

### 4.2 One-tap fixes
- **Pick another horse:** suggest up to 4 active horses not already in the lesson, least-worked that day first, and only horses that would create no new issue mentioning them.
- **Pick another trainer:** suggest up to 4 trainers who teach the level and are free, and who are not at a show.
- **Schedule banner:** lists every lesson that day whose horse, rider or trainer is at a show, with a button to open each one.

### 4.3 Show entry checks

| Check | Level |
|---|---|
| No show, rider or horse chosen | Error |
| Horse out of work | Error |
| No Coggins test, or Coggins (valid 1 year) expires before or during the show | Error |
| Flu/rhino vaccine missing or over 6 months old by the show | **Error at rated (A/B/C) shows**, warning otherwise |
| Out-of-state show with no health certificate dated within 30 days before the show | Warning |
| Rider entered one division up | Warning |
| Rider entered two or more divisions up | Error |
| Rider over the horse's weight limit | Error |
| Horse not suitable for the division | Warning |
| Lease conflicts on any show day (same rules as lessons) | Error / warning |
| Box rest on a show day | Error |
| Light work on a show day | Warning |
| Horse averages more classes a day than its daily session limit | Warning |
| Same rider, horse and division already entered | Error |
| Horse entered at another show on overlapping days | Error |
| Entered after the closing date | Warning (expect a late fee) |

### 4.4 Show costs, per entry
- Classes × class fee
- Office fee
- Stall fee ÷ number of entries sharing the horse
- Hauling ÷ number of entries sharing the horse
- Trainer day fee × days
- Braiding fee × days, if braiding is selected

Scratched entries cost nothing. Amounts are rounded to cents.

## 5. Billing rules
- **Lessons** are billed per rider once the lesson date has passed, at the lesson's own price if one is set, otherwise the current price for its kind.
- **Price changes** apply from today. Lessons already taught keep the price they were billed at; the app stamps a price on past lessons before saving new prices.
- **Stall rentals and leases** are billed monthly from the start month to the end month, or to the current month.
- **Show entries** are billed once the show has ended.
- **Accounts** group everything a person owes. A payment is allocated to specific items.
- **Monthly revenue** shows billed and collected amounts by stream (lessons, stalls, leases, shows). The drill-down shows lessons by kind and by trainer, stalls by livery type, leases by horse, and shows by entry.
- **Payments are in test mode only.** The prototype accepts test cards: 4242… succeeds, and 4000…0002 is declined. In production, use Stripe Checkout or Payment Element. Card or bank numbers must never touch Bridlewise servers.

## 6. Non-functional requirements
- **Works on a phone at the barn.** List layout under 700 px, large tap targets.
- **Multi-user and live.** Changes appear for everyone at the farm within seconds.
- **Undo** after every save or delete. A toast offers Undo for 6 seconds.
- **Backup and restore** of all farm data as a file.
- **Accessible.** Labelled controls, keyboard use, colour isn't the only signal.
- **Fast.** The day board renders in under 1 second for a farm with about 60 horses and about 200 lessons a week.

## 7. Packages (draft)

There are three tiers. The names are agreed; **prices and the exact feature split are drafts** to confirm with the first customers. The target is about $300 a month for a typical lesson-and-show barn.

| Tier | For | Includes |
|---|---|---|
| **Paddock** | Small lesson barns | Schedule and Bridlewise checks, horses (with photos), people, arenas, health and farrier, display mode |
| **Canter** | Busy lesson and livery yards | Paddock, plus stalls and rentals, leasing, lesson and board billing with Stripe, statements |
| **Grand Prix** | Show barns | Canter, plus shows (entries, show checks, costs, trainers going, transport), revenue drill-down, rider/owner portal, staff tasks |

- A farm's tier is stored on the farm record.
- **The server enforces the tier** (a feature outside the tier returns "not in your plan"). The UI only hides or explains what's locked.
- Every tier gets the core Bridlewise checks. Show checks come with Grand Prix.

## 8. Roadmap

| Phase | Scope | Done when |
|---|---|---|
| **1. Farms, sign-in and tiers** | Farm (tenant) creation, roles (admin, trainer, display), invites, tier stored and enforced, AWS dev stack (see ARCHITECTURE.md) | A new farm is onboarded with a tier and its admin can sign in; another farm's data is unreachable |
| **2. Schedule and Bridlewise checks** | Trainers, riders, horses, arenas, day board, quick booking, lesson checks (4.1), one-tap fixes (4.2) | The rules module passes tests that match the prototype's behaviour |
| **3. Horses, leases, stalls and health** | Horse records and photos (S3), leases, stalls and rentals, medications, vet and **farrier** schedules | – |
| **4. Shows** | Shows, entries, divisions, show checks (4.3), costs (4.4), trainers going, **transport/trailer planning**, results, class schedule | – |
| **5. Billing and Stripe** | Lesson, board, lease and show billing (section 5), Stripe test mode, then live; SaaS subscription billing for the tiers | – |
| **6. Staff tasks and upkeep** | Daily chores, **feed schedules**, shifts, facility maintenance | – |

New ideas go into this file first, then into code.

## 9. How to use this spec with AI tools
- **Google AI Studio:** paste sections 0–3 and the module you're working on. Ask for **one screen or module at a time**, and say *"Follow the rules in SPEC.md exactly; don't invent new rules."*
- **Claude Code:** works in this repo against this file and `ARCHITECTURE.md`.
- **Both:** any rule change goes into this file first, then into code.
