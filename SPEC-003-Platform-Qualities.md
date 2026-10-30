# SPEC-003 — Platform: Performance, Availability & Accessibility

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#3](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/3) |
| **PRD source** | [Requisitos não funcionais](Requisitos-Não-Funcionais) (RNF-05–10), [Questões em aberto e decisões](Questões-em-Aberto-e-Decisões) (D-18, D-23, D-39) |
| **Depends on** | — |
| **Required by** | — |
| **Milestone** | M0 (budgets, conventions and measurement set up), then enforced continuously and checked again at the end of every milestone |

# Description

The platform qualities no single feature owns: how often the product must be up, how fast it must answer on a phone, who must be able to use it, and which language, formats and clock it speaks. Every feature spec assumes these, and no feature spec would claim them. Putting them here with numbers turns them into tests rather than intentions.

Two facts shaped the spec. First, the people it serves live on their phones. An advisor checks an auction from the car; an investor opens the portal from a message on mobile data. That is why the PRD states its response budgets on **4G mobile**, not on an office connection (RNF-06), and why the layout is phone-first (RNF-07). A budget measured on a developer's desktop, or only as server time, would pass while the real user waits.

Second, the business runs on **Brasília time** (RNF-10). Caixa publishes auction dates as Brasília wall-clock times with no time zone, and its *edital* (sale notice) is the legal reference. A user in Manaus, an hour behind, who sees "09:00" for an auction the edital lists at "10h00" can miss it. So every date the product shows or accepts means Brasília time, whatever the device or the server says. "Today", "days elapsed" and daily jobs follow the Brasília calendar.

# Business rules

## Availability

| ID | Rule |
|---|---|
| BR-003-01 | Monthly availability is at least **99.5%**, measured per calendar month in Brasília time. Scheduled maintenance announced in advance under BR-003-03 does not count (RNF-05, D-23). |
| BR-003-02 | The platform counts as available in a given minute when an external probe outside the hosting environment loads the public search page and a property page, and completes a sign-in. The probe runs at least once a minute, and a minute where any check fails counts as downtime (RNF-05). |
| BR-003-03 | Maintenance is excluded from availability only if it was announced inside the product at least **48 hours** before it starts, with start and expected end in Brasília time. Unannounced maintenance, or maintenance running past the announced end, counts as downtime (RNF-05). |
| BR-003-04 | The monthly downtime budget is 0.5% of the month, about 3 h 36 min in a 30-day month. Operators are alerted when an outage starts and when half the month's budget has been used (RNF-05). |
| BR-003-05 | A failed daily Caixa import is not downtime. The product stays available with the previous day's data (SPEC-004) (RNF-05). |

## Response time

| ID | Rule |
|---|---|
| BR-003-06 | For 95% of requests (p95), on a phone with a 4G connection: search results and property pages in at most **2 seconds**; dashboards (advisor journey dashboard, investor portal, *carteira* (investor holdings)) and journey pages in at most **3 seconds** (RNF-06, D-39). |
| BR-003-07 | Response time is measured from the start of the navigation or request until the page's main content is visible and usable. Measurements use a fixed reference profile, recorded in the test configuration: a 4G network (9 Mbps down, 1.5 Mbps up, 170 ms round trip) and a mid-range phone processor (RNF-06). |
| BR-003-08 | Budgets apply at the reference workload: the full Caixa catalog for all states as imported; an office with 100 in-progress and 500 closed journeys; an investor with 20 journeys across 3 offices (RNF-06). |
| BR-003-09 | Actions inside a page that load data (applying a filter, paging, advancing a phase) must meet the budget of the page they belong to (RNF-06). |
| BR-003-10 | Budgets are measured against the reference workload on every release candidate. A missed budget blocks the release unless a waiver, with its reason, is recorded with the release (RNF-06). |

## Responsive, phone-first web

| ID | Rule |
|---|---|
| BR-003-11 | The product is a responsive web application with no native app. Every feature can be used in phone and desktop browsers (RNF-07, D-18). |
| BR-003-12 | Layouts are designed for the phone first. Every screen is usable from **360 px** wide without the page scrolling sideways. Wide tables scroll inside their own container (RNF-07). |
| BR-003-13 | Supported browsers are the current and previous major versions of Chrome, Safari (including iOS), Firefox, Edge and Samsung Internet (RNF-07). |

## Accessibility

| ID | Rule |
|---|---|
| BR-003-14 | Every user-facing screen and every email meets **WCAG 2.1 level AA** (RNF-08, D-23). |
| BR-003-15 | Charts and colors are never the only way information is shown. Every figure in a chart is also available as text or a table. States such as "no prazo / atrasada" (on time / late) always carry a text label (RNF-08). |
| BR-003-16 | Every flow works with the keyboard alone and with a screen reader, including dialogs, date pickers and file uploads (RNF-08). |
| BR-003-17 | Every screen passes an automated accessibility check before each release. At the end of each milestone, the core flows also pass a manual keyboard and screen-reader check. Core flows: sign-up and sign-in, search, property page, calculator, journey update, investor portal (RNF-08). |

## Language and formats

| ID | Rule |
|---|---|
| BR-003-18 | The interface is in Brazilian Portuguese, with no untranslated strings. Auction terms are the ones Caixa uses (*modalidade*, *edital*, *matrícula*, *arremate*) (RNF-09). |
| BR-003-19 | Money is shown in reais in the form `R$ 1.234,56`. Money fields accept that form (RNF-09). |
| BR-003-20 | Dates are shown as `dd/mm/aaaa` and times in 24-hour `HH:mm`. Date fields accept the same form (RNF-09). |
| BR-003-21 | Other numbers and percentages use a comma as the decimal separator and a dot for thousands (`12,5%`, `1.250 m²`) (RNF-09). |
| BR-003-22 | Emails sent by the platform follow the same language and formats (RNF-09). |

## Brasília time

| ID | Rule |
|---|---|
| BR-003-23 | Every date and time the product shows is in Brasília time, whatever the time zone of the device or the server. This covers auction dates, deadlines, reminders, phase dates, history entries and emails. Where a time of day appears, it is marked as Brasília time (RNF-10). |
| BR-003-24 | Dates and times users type in (for example a reminder time) are read as Brasília time (RNF-10). |
| BR-003-25 | Caixa dates and times published without a time zone are read as Brasília time (RNF-10). |
| BR-003-26 | Anything that depends on the calendar day uses the Brasília day. Examples: "today", days elapsed in a phase, the daily digest window, anniversary-based deadlines, and the month boundaries for availability (RNF-10). |
| BR-003-27 | Jobs scheduled at a time of day (daily import, Radar, digest) run at that Brasília time, whatever the server's time zone (RNF-10). |
| BR-003-28 | Brasília time follows the official time zone rules for that region, not a fixed offset from UTC. If daylight saving time returns, the product follows it without a code change (RNF-10). |

# Acceptance Criteria

- [ ] An external probe checks search, a property page and sign-in every minute. A monthly availability report in Brasília calendar months shows downtime minutes, maintenance excluded, and the remaining budget.
- [ ] A maintenance window announced 47 hours ahead counts as downtime; one announced 48 hours ahead does not. Overrunning the announced end counts as downtime from the announced end.
- [ ] The announcement banner shows start and end in Brasília time on phone and desktop.
- [ ] A simulated outage alerts an operator within 5 minutes. Using up half the monthly budget raises a second alert.
- [ ] With the daily import made to fail, search and property pages keep working on the previous day's data, and the probe records no downtime.
- [ ] A seeded reference workload (full catalog; office with 100 in-progress and 500 closed journeys; investor with 20 journeys across 3 offices) exists and is used by the performance run.
- [ ] Under the reference 4G and phone profile, search and property pages are at most 2 s at p95, and the advisor dashboard, investor portal, carteira and journey page are at most 3 s at p95, over at least 20 runs per page.
- [ ] Applying a search filter on the reference catalog shows results within 2 s at p95.
- [ ] A deliberate slowdown introduced in a release candidate blocks the release, unless a waiver with its reason is recorded.
- [ ] Every screen at 360 px wide has no horizontal page scroll. A wide table scrolls inside its own container.
- [ ] Every feature available on desktop can be completed on a phone. This is checked per feature in the milestone review.
- [ ] Automated accessibility checks pass on every screen. The manual keyboard and screen-reader check of the core flows is recorded at each milestone.
- [ ] Every chart has the same figures available as text or a table. Late phases show the word "atrasada", not only a color.
- [ ] No screen or email in a core flow shows an English or untranslated string.
- [ ] `1234.56` is shown as `R$ 1.234,56`. Typing `1.234,56` into a money field stores 1234.56.
- [ ] A Caixa auction published as `26/01/2026 - 10h00` is shown as `26/01/2026 10:00 (horário de Brasília)`. This holds on a device set to Manaus time, on one set to Lisbon time, and with the server running in UTC.
- [ ] A reminder set for `23:30` fires at 23:30 Brasília time, which is 02:30 UTC the next day, and its email shows the Brasília date and time.
- [ ] At 00:30 Brasília time (03:30 UTC), "today" and the days-elapsed counter have already moved to the new Brasília day.
- [ ] The daily import and the digest start at their configured Brasília times with the server set to UTC and with it set to another zone.
- [ ] With time zone rules that add daylight saving to Brasília (simulated in a test), displayed times shift accordingly with no code change.

# Out of Scope

- Feature behavior of any kind. This spec sets qualities, not functionality.
- Data freshness and import timing (SPEC-004), and when notifications are sent (SPEC-008).
- Choosing hosting and infrastructure, autoscaling and CDN setup.
- Contractual service levels or credits owed to customers. 99.5% is an internal target.
- Disaster recovery and backup objectives beyond the availability target.
- Native apps (D-18) and offline use.
- Languages other than Brazilian Portuguese, and currencies other than the real.
- WCAG AAA.
- Real-user monitoring and product analytics.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-003-01 | **Cross-cutting qualities get their own spec.** | Spread them across feature specs. | Requirements every spec assumes and none owns are the ones that get dropped. The Brasília-time rule alone touches search, reminders, journeys, digests and emails. With no single owner, each feature would solve it slightly differently. |
| DL-003-02 | **"Available" means an external probe can search, open a property and sign in.** | Server process uptime. Availability tracked per feature. | A process can be up while the database is down, and process uptime would call that available. Per-feature tracking is precise but turns one target into a dashboard nobody reads. Search, property page and sign-in are what every persona needs first. |
| DL-003-03 | **Maintenance counts as excluded only with 48 hours' notice inside the product.** | No minimum notice. 7 days' notice. | With no minimum, "announced in advance" (RNF-05) means nothing: announce one minute before and exclude it. Seven days is too rigid for urgent security patches, which would then count as downtime even when handled well. |
| DL-003-04 | **Response time is what a user perceives on a fixed 4G and phone profile.** | Server-side time only. Only data from real users. | Server time passes while a large page takes 8 s to become usable on 4G, which is exactly the experience RNF-06 describes. Real-user data does not exist before launch and cannot block a release. A fixed lab profile is repeatable and can block one. |
| DL-003-05 | **Budgets are stated against a named reference workload.** | Budgets with no stated scale. | "2 seconds" means nothing without saying on what data. A developer's database with 50 properties and one journey meets any budget, so the target would pass forever and catch nothing. The office size is chosen above what a busy office runs today. |
| DL-003-06 | **A missed budget blocks the release, with a recorded waiver as the exit.** | Advisory reports only. Block every merge. | Advisory budgets get ignored. Measuring on every merge needs the full reference workload each time and would soon be switched off. Release candidates are frequent enough to catch a regression and rare enough to measure properly. |
| DL-003-07 | **The minimum width is 360 px.** | 320 px. 375 px. | 360 px is the narrowest width common on Android phones in Brazil. 320 px adds layout cost for a share of devices that is now negligible. 375 px would exclude many entry-level Android phones, which are a large share of the audience. |
| DL-003-08 | **WCAG AA applies to every screen; manual checks cover the core flows.** | WCAG on core flows only. | RNF-08 does not limit its scope. Automated checks are cheap enough to run on all screens. Manual keyboard and screen-reader checks are expensive, so they cover the flows every persona depends on. |
| DL-003-09 | **Times are shown in Brasília time whatever the device's time zone.** (RNF-10) | Show device local time. | Caixa's edital and its auction pages state Brasília times. Showing local time makes the product disagree with the legal document for users in Manaus, Acre or abroad, and an advisor who trusts the product misses the auction. Marking the time as Brasília time avoids the opposite confusion. |
| DL-003-10 | **Use the official Brasília time zone rules, not a fixed UTC−3 offset.** | Fixed UTC−3. | Brazil had daylight saving time until 2019, and it has been discussed again since. A fixed offset would silently shift every auction time by an hour if it returned. The official rules make that a data update, not a code change. |
