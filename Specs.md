# Farol dos Leilões — Specification Index

Twenty-seven specs decomposing [the PRD](Home) into implementable units. Each follows the same template: **Description → Business rules → Acceptance Criteria → Out of Scope → Decision Logs.**

Business rules are numbered `BR-<spec>-<n>` and trace back to PRD requirement IDs. Decisions are numbered `DL-<spec>-<n>`. IDs are stable identifiers, not a reading order: a rule added later takes the next free number.

**Adding a spec?** Start from **[Spec template](Spec-Template)**. It carries the template, the numbering conventions, and the two verification scripts (PRD coverage and template compliance) to run afterwards.

Specs describe the **target behavior** the PRD asks for, whatever the current code does. How each one will be built, including what the existing code already covers, lives in its GitHub issue. The PRD is in Portuguese and wins on any product question: where a spec and the PRD disagree, the spec is wrong.

## Specs

| # | Spec | Milestone | Depends on | Issue |
|---|---|---|---|---|
| 001 | [Accounts & Authentication](SPEC-001-Accounts-Authentication) | M0 | — | [#1](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/1) |
| 002 | [Access Control & Tenant Isolation](SPEC-002-Access-Control-Isolation) | M0 | 001 | [#2](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/2) |
| 003 | [Platform: Performance, Availability & Accessibility](SPEC-003-Platform-Qualities) | M0 → continuous | — | [#3](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/3) |
| 004 | [Daily Caixa Property Import](SPEC-004-Caixa-Daily-Import) | M1 | — | [#4](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/4) |
| 005 | [Public Search & Property Page](SPEC-005-Public-Search-Property-Page) | M1 | 004 | [#5](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/5) |
| 006 | [Natural-Language Search](SPEC-006-Natural-Language-Search) | M1 | 005 | [#6](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/6) |
| 007 | [Favorites, Saved Filters & Reminders](SPEC-007-Favorites-Saved-Filters-Reminders) | M2 | 001, 005 | [#7](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/7) |
| 008 | [Email Notifications & Daily Digest](SPEC-008-Email-Notifications-Digest) | M2 | 001, 004, 007 | [#8](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/8) |
| 009 | [Support & Account Administration](SPEC-009-Support-Account-Admin) | M2 | 001, 002 | [#9](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/9) |
| 010 | [Privacy & Data Subject Rights](SPEC-010-Privacy-Data-Rights) | M2 (document retention in M5) | 001, 002 | [#10](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/10) |
| 011 | [Advisor Offices, Members & Clients](SPEC-011-Offices-Members-Clients) | M3 (ending a link and self-advised mode in M5) | 001, 002, 008, 012 | [#11](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/11) |
| 012 | [Plans & Subscriptions](SPEC-012-Plans-Subscriptions) | M3 | 001, 002 | [#12](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/12) |
| 013 | [Investor Profile & Radar](SPEC-013-Investor-Profile-Radar) | M4 | 004, 005, 008, 011, 014, 015 | [#13](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/13) |
| 014 | [Viability Calculator](SPEC-014-Viability-Calculator) | M4 | 001, 005 | [#14](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/14) |
| 015 | [Manual Legal Analysis](SPEC-015-Manual-Legal-Analysis) | M4 | 005, 011 | [#15](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/15) |
| 016 | [Acquisition Journey: Phases, Checklists & Closing](SPEC-016-Acquisition-Journey) | M5 | 002, 008, 011, 012, 013, 014, 015 | [#16](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/16) |
| 017 | [Journey Documents & Photos](SPEC-017-Journey-Documents-Photos) | M5 | 002, 010, 016 | [#17](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/17) |
| 018 | [Journey Costs, Contributions & Final Statement](SPEC-018-Journey-Costs-Contributions) | M6 | 014, 016, 017 | [#18](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/18) |
| 019 | [Average Phase Durations](SPEC-019-Average-Phase-Durations) | M6 | 016 | [#19](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/19) |
| 020 | [Advisor Journey Dashboard](SPEC-020-Advisor-Journey-Dashboard) | M6 | 016, 018, 019 | [#20](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/20) |
| 021 | [Investor Portal](SPEC-021-Investor-Portal) | M7 | 015, 016, 017, 018, 019 | [#21](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/21) |
| 022 | [Investor Holdings (*carteira*)](SPEC-022-Investor-Holdings) | M7 | 018, 021 | [#22](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/22) |
| 023 | [In-App Notifications](SPEC-023-In-App-Notifications) | M7 | 008, 016 | [#23](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/23) |
| 024 | [AI Document Analysis](SPEC-024-AI-Document-Analysis) | M8 | 004, 015 | [#24](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/24) |
| 025 | [WhatsApp Notifications](SPEC-025-WhatsApp-Notifications) | M8 | 008, 010 | [#25](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/25) |
| 026 | [Discount Coupons](SPEC-026-Discount-Coupons) | M8 | 012 | [#26](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/26) |
| 027 | [Advisor Portfolio](SPEC-027-Advisor-Portfolio) | M8 | 016, 018, 019 | [#27](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/27) |

No spec depends on a spec of a later milestone.

## Milestones

| Milestone | Name | PRD phase |
|---|---|---|
| M0 | Foundation: accounts, access control, platform qualities | F1 (find and analyze) |
| M1 | Data & search: Caixa import, public search, natural-language search | F1 |
| M2 | Searcher account: favorites, filters, reminders, notifications, support, privacy | F1 |
| M3 | Offices & plans | F1 |
| M4 | Pre-auction analysis: investor profiles and Radar, calculator, manual legal analysis | F1 |
| M5 | Journey: phases, checklists, documents | F2 (conduct and follow) |
| M6 | Journey finances & durations: costs, contributions, averages, advisor dashboard | F2 |
| M7 | Investor: portal, holdings, in-app notifications | F2 |
| M8 | AI document analysis, WhatsApp, coupons, advisor portfolio | F3 |

## Build order

```
M0   001 Accounts ── 002 Access control & isolation        003 Platform qualities (budgets set here,
                                                                enforced continuously)
M1   004 Caixa import ── 005 Search & property page ── 006 Natural-language search

M2   007 Favorites / filters / reminders ── 008 Notifications & digest  (needs 004 import)
     009 Support & admin            (needs 001, 002)
     010 Privacy & data rights      (needs 001, 002; retention of journey files applies from M5)

M3   012 Plans ── 011 Offices, members, clients

M4   014 Calculator ──┐
     015 Legal analysis (needs 005, 011)
     013 Profile & Radar (needs 004 change entries, 008 digest, 011, 014, 015)

M5   016 Journey (needs 011, 012, 013, 014, 015) ── 017 Documents & photos (needs 010 retention)

M6   018 Costs & final statement (needs 014, 016, 017)
     019 Average durations (needs 016) ── 020 Advisor dashboard (needs 016, 018, 019)

M7   021 Investor portal (needs 015–019) ── 022 Holdings (needs 018, 021)
     023 In-app notifications (needs 008, 016)

M8   024 AI document analysis (needs 004 document versions, 015)
     025 WhatsApp (needs 008, 010)     026 Coupons (needs 012)
     027 Advisor portfolio (needs 016, 018, 019)

     003 Platform qualities ── checked again at the end of every milestone
```

## Cross-spec invariants

These are asserted in more than one spec because they are the checks most likely to catch a real defect:

1. **Holdings are a sum, never a second calculation.** The investor's holdings totals equal the sum of the per-journey figures shown in the journey panels, which are the figures SPEC-018 computes — SPEC-018, SPEC-021, SPEC-022. The advisor sees the same panel as the investor, not a separate report (SPEC-021, DL-021-01).
2. **One definition of "closed journey".** A journey closed with the outcome *completed* (including closed without sale, which has no realized return); journeys closed by a lost bid and cancelled journeys (D-41, D-52) are excluded everywhere. SPEC-019 (BR-019-03) owns it, and SPEC-022 and SPEC-027 use it by reference for the average realized return and the portfolio's closed-journey count.
3. **One position and one deadline status per journey.** "Phase X of Y" is defined only in SPEC-016 (BR-016-22). On-time / late status and averages come from one computation (SPEC-019, BR-019-17). The dashboard, the investor portal, the holdings table and the portfolio show those values and never derive their own — SPEC-016, SPEC-019, SPEC-020, SPEC-021, SPEC-022, SPEC-027.
4. **Records owned by another office answer as nonexistent.** A request for a record the account may not access gets the same response as one for a record that does not exist (SPEC-002, BR-002-12). SPEC-017, SPEC-021 and SPEC-009 repeat it in acceptance criteria; every owner-scoped spec (SPEC-013, SPEC-015, SPEC-016, SPEC-020) relies on it for isolation between offices that serve the same investor.
5. **Change detection happens once, in the import.** The import records the change entries; the daily digest (SPEC-008, BR-008-18) and the Radar (SPEC-013, BR-013-22) read them and keep no comparison of their own — SPEC-004 (BR-004-26, DL-004-08), SPEC-008, SPEC-013.
6. **Access is decided on every request against current state.** A removed member, an ended link or a deactivated account loses access on the next request, including downloads and notifications — SPEC-002 (BR-002-15), SPEC-008 (BR-008-11), SPEC-017 (BR-017-15), SPEC-021 (BR-021-06), SPEC-023 (BR-023-10).
7. **One lifetime for journey file links: 60 seconds.** Owned by SPEC-002 (BR-002-09); SPEC-017 refers to it.
8. **One retention policy for journey documents.** SPEC-010 owns the period, the clock start and the setting (BR-010-18 to BR-010-24); SPEC-017 executes the purge and holds no policy of its own.
9. **Profit figures are before capital-gains tax in holdings and portfolio.** SPEC-018 computes realized profit before tax (BR-018-24); SPEC-022 and SPEC-027 sum and average that basis; the per-journey panel also shows the after-tax estimate (SPEC-021, DL-021-10). The average realized return is capital-weighted in both (SPEC-022, BR-022-07; SPEC-027, BR-027-06).
10. **Journey limits are counted one way.** The office limit and the self-advised limit of 3 are enforced atomically at journey start — SPEC-011 (BR-011-33), SPEC-012 (BR-012-22 to BR-012-27), SPEC-016 (BR-016-12 to BR-016-16).
11. **Dates and day boundaries are Brasília time everywhere.** SPEC-003 (BR-003-23 to BR-003-28) states the rule and the specs that store or compare dates apply it — for example SPEC-004 (BR-004-12), SPEC-019 (BR-019-11), SPEC-026 (BR-026-04).

## Ordering constraints worth respecting

- **SPEC-001's profile mass-assignment fix comes before anything else ships.** A profile update that accepts fields such as role, plan or email-confirmed flag lets any account give itself access (RNF-13, SPEC-001 BR-001-29); every persona and plan rule in later specs assumes it is closed.
- **SPEC-003's Brasília time-zone rules come before any scheduled job or date display.** Jobs run at Brasília time, dates are stored as absolute instants and shown in Brasília time (SPEC-003, BR-003-23 to BR-003-28), and the import, reminders and digest all depend on them (SPEC-004, BR-004-12).
- **SPEC-002 comes before any owner-scoped record.** Offices, profiles, analyses and journeys (SPEC-011, SPEC-013, SPEC-015, SPEC-016) assume owner scoping is centralized and covered by API-level tests.
- **SPEC-004 change entries come before SPEC-008 and SPEC-013.** The digest's changes to followed properties and the Radar's "changed" section both read them (SPEC-004, BR-004-26).
- **SPEC-012 before SPEC-016.** The journey-start limit is read from the office's plan.
- **SPEC-010's retention rules before SPEC-017 stores files.** Journey documents are purged under SPEC-010's period, so the setting and the daily job exist before the first file does.
- **RNF-23 legal validation is a launch gate.** The features that handle third parties' data for legal analysis (SPEC-015, SPEC-024) stay disabled in production until the lawyer's validation is recorded; the F1 launch is blocked on it (SPEC-010, BR-010-25 and BR-010-26).
- **SPEC-027's minimum-journeys setting has no default.** Until Q-25 is answered and the setting is set, no office shows an average return (SPEC-027, BR-027-07).
- **SPEC-025 has no platform switch (D-55).** The channel is on as soon as it ships; a message goes out only to a user who consented (collected with the terms, or asked once of earlier accounts) and has a verified phone number (SPEC-025).

## Open questions and PRD gaps

### PRD open questions that still affect the specs

| Question | Subject | Specs affected |
|---|---|---|
| Q-09 | Validate the calculator formulas against Efetive's original calculator | SPEC-014 |
| Q-10 | Capital-gains tax rule validated by an accountant | SPEC-014, SPEC-018, SPEC-021, SPEC-022 |
| Q-15 | Plans, prices and limits | SPEC-002, SPEC-005, SPEC-006, SPEC-007, SPEC-008, SPEC-011, SPEC-012, SPEC-013, SPEC-014, SPEC-016, SPEC-020, SPEC-024, SPEC-025, SPEC-026 |
| Q-17 | Property dossier with human review (RF-ANA-07) | SPEC-004, SPEC-013, SPEC-015, SPEC-024 |
| Q-18 | Caixa *normativo* for financing (RF-ANA-08) | SPEC-004, SPEC-013, SPEC-014, SPEC-015, SPEC-024 |
| Q-21 | Lawyer's validation of third-party data handling and retention periods (RNF-23, RNF-24) | SPEC-010, SPEC-015, SPEC-017, SPEC-024 |
| Q-22 | How a searcher hires an advisor from the portfolio (RF-POR-06) | SPEC-011, SPEC-027 |
| Q-24 | Rating rules: scale, moderation, right of reply | SPEC-027 |
| Q-25 | Minimum closed investment journeys to show an advisor's average return | SPEC-027 |

### Gaps resolved

The product owner settled every gap the specs found (PRD decisions D-41 to D-58, 30/10/2026). All affected specs and their issues are aligned with these decisions. D-48 and D-53 still need the lawyer's confirmation (Q-21).

| Gap | Decision | Specs affected |
|---|---|---|
| Cancelling or abandoning a journey | D-41: cancel with a required reason; frees the slot; excluded from averages, realized figures and portfolio; listed in holdings outside totals (D-61) | SPEC-016, SPEC-019, SPEC-022, SPEC-027 |
| Actual vs forecast costs (RF-CAL-11, formula 25) | D-42: category stays open until marked settled; max(actual, forecast) while open | SPEC-018, SPEC-014, SPEC-021 |
| Skipping Vender on an investment journey | D-43: closes as "encerrada sem venda", no realized profit | SPEC-018, SPEC-022, SPEC-027 |
| Key-delivery date when Desocupar is skipped | D-44: the conductor enters it when closing | SPEC-018 |
| Linking an investor; who can end the link | D-45: invitation plus acceptance; either side can end the link | SPEC-011, SPEC-016, SPEC-021 |
| Leaving self-advised mode | D-46: only with no journey in progress | SPEC-011 |
| Lapsed plan | D-47: 10-day grace, then read-only; nothing deleted | SPEC-012, SPEC-011 |
| Refunds | D-48: full refund within 7 days of the first subscription (lawyer to confirm) | SPEC-012 |
| No Caixa list on weekends and holidays | D-49: no update, not a failure; on business days it is a failure | SPEC-004, SPEC-008 |
| Bot protection on the Caixa site | D-50: no bypass; stop and retry later | SPEC-004 |
| Unknown occupancy | D-51: passes the filter in search and Radar, labelled "ocupação não informada" | SPEC-005, SPEC-013 |
| Lost-bid journeys and averages | D-52: lost-bid and cancelled journeys are not closed journeys | SPEC-019, SPEC-022, SPEC-027 |
| Records about deleted people | D-53: name replaced by a neutral label, stable pseudonym per journey (lawyer to confirm) | SPEC-010 |
| AI analysis for visitors | D-54: reading it requires an account | SPEC-024 |
| WhatsApp switch and consent | D-55: no admin switch; consent collected with the terms | SPEC-025 |
| Coupons | D-56: first charge only; once per subscriber | SPEC-026 |
| Portfolio visibility (Q-23) | D-57: opt-in; the office publishes and can unpublish | SPEC-027 |

### Numbers the specs introduced (approved)

The PRD gave no value for these. The product owner approved all of them as written (D-58). Each is still set as a configuration value where the spec says so.

| Value | Where |
|---|---|
| 80% minimum size of a Caixa list against the previous one | SPEC-004, BR-004-04, DL-004-03 |
| Detail pages refreshed every 7 days at most | SPEC-004, BR-004-19, DL-004-09 |
| Individual notifications delivered within 15 minutes | SPEC-008, BR-008-30, DL-008-10 |
| 10 items per digest section | SPEC-008, BR-008-27, DL-008-11 |
| Journey file links valid for 60 seconds | SPEC-002, BR-002-09, DL-002-06 |
| Journey files: 25 MB each; PDF, JPEG, PNG, WebP, HEIC | SPEC-017, BR-017-04, DL-017-03 |
| Legal-analysis attachments: 20 MB each, 20 per analysis; PDF, JPEG, PNG | SPEC-015, BR-015-14, DL-015-08 |
| Member invitations valid for 7 days | SPEC-011, BR-011-09, DL-011-11 |
| Support access grant ends after 7 days at most | SPEC-002, BR-002-26, DL-002-04 |
| Passwords 8 to 128 characters | SPEC-001, BR-001-13, DL-001-07 |
| Sign-in throttle: 10 failures in 15 minutes, refused for 15 minutes | SPEC-001, BR-001-15, DL-001-08 |
| Confirmation links valid 24 hours, recovery links 1 hour, sessions 7 days | SPEC-001, BR-001-05, BR-001-22, BR-001-18, DL-001-06, DL-001-09 |
| Data export downloadable for 7 days | SPEC-010, BR-010-11, DL-010-06 |
| 48 hours' notice for maintenance to be excluded from availability | SPEC-003, BR-003-03, DL-003-03 |
| Minimum screen width of 360 px | SPEC-003, BR-003-12, DL-003-07 |
| Advisor dashboard paginated at 50 journeys | SPEC-020, BR-020-16, DL-020-06 |
| A phase needs 5 samples of its own before its average is shown | SPEC-019, BR-019-09, DL-019-04 |
| Realized term measured in days ÷ 30.4375 from Arremate's completion | SPEC-018, BR-018-24, DL-018-04 |
| Support request subject 3 to 200 characters, message 10 to 5,000 | SPEC-009, BR-009-05 |
