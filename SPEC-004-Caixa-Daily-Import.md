# SPEC-004 — Daily Caixa Property Import

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#4](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/4) |
| **PRD source** | [Análise pré-arremate](RF-Análise-Pré-Arremate#busca-de-imóveis) (RF-BUS-01, RF-BUS-03), [Suporte e administração](RF-Suporte-e-Administração) (RF-ADM-01, RF-ADM-02), [Requisitos não funcionais](Requisitos-Não-Funcionais) (RNF-01–04), [Decisões](Questões-em-Aberto-e-Decisões) (D-49, D-50) |
| **Depends on** | — |
| **Required by** | [SPEC-005](SPEC-005-Public-Search-Property-Page), [SPEC-008](SPEC-008-Email-Notifications-Digest), [SPEC-013](SPEC-013-Investor-Profile-Radar), [SPEC-024](SPEC-024-AI-Document-Analysis) |
| **Milestone** | M1 |

# Description

The daily import keeps the platform's copy of the Caixa Econômica Federal property catalogue current. Caixa is the only property source (D-17, RE-01). Search, property pages, alerts, the *Radar* (the daily matching of properties against investor profiles) and every later journey all read the data this spec produces.

One constraint shaped the design: **Caixa publishes a daily list of properties for sale, but the list holds only part of what the product needs.** The list gives the property number, address, price, appraisal value, a short description and the sale modality. Photos, sale dates per round, accepted payment methods, occupancy status, expense rules, the *matrícula* (the property's registry record) and the *edital* (the sale notice) exist only on each property's detail page on the Caixa site. The catalogue has tens of thousands of properties, so loading every detail page every day would break RNF-04, which requires collection to respect the site's terms and keep request volume and frequency limited. The design therefore splits the work. **The daily list is authoritative** for what is for sale and at what price. **Detail pages are collected under a daily budget**: new properties first, then properties whose list row changed, then a rolling refresh of the rest.

The second constraint is that the source is outside our control. Caixa can change its format, publish late, publish a truncated list or block collection (RI-01). Every rule about failure follows from RNF-03: a bad day must never erase or degrade the previous day's data, and the admin must know about it.

# Business rules

## Daily list import

| ID | Rule |
|---|---|
| BR-004-01 | Every Brasília calendar day, the platform checks for Caixa's list of properties for sale and imports it once Caixa publishes it, so search data is refreshed daily (RF-BUS-01, RNF-01, D-49). |
| BR-004-02 | A list counts as new only if its generation date is later than the generation date of the last list applied. If no new list is available yet, the platform tries again later the same day. The number of attempts per day and the spacing between them are bounded by configuration (RNF-01, RNF-04). |
| BR-004-03 | If no new list has been applied by the configured daily cutoff (Brasília time), the outcome depends on the day. On a **business day** (BR-004-31) the run ends with the outcome **no new list** and counts as a failure. On a **weekend or national holiday** the run ends with the outcome **no update**, which is not a failure (RF-ADM-02, D-49). |
| BR-004-04 | A downloaded list is validated in full before anything is applied. It must have the expected columns, a generation date, and a row count of at least a configured share of the previous applied list's count (default 80%). A list that fails validation is **rejected**, and nothing from it is applied (RNF-03). |
| BR-004-05 | A property is identified by its Caixa property number. Exactly one property record exists per number. |
| BR-004-06 | Applying a list creates records for properties seen for the first time and updates the list fields of existing ones: address, price, appraisal value, description, modality and Caixa page link (RF-BUS-01). |
| BR-004-07 | Applying the same list twice gives the same final state as applying it once. If a run fails partway through, the next attempt with the same list completes it without duplicating records or change entries (RNF-03). |
| BR-004-08 | Properties are marked unavailable only after every row of a validated list has been applied. A property counts as no longer available when it is absent from that list (RF-BUS-03). |
| BR-004-09 | A property that reappears on a later list becomes available again, with its new modality, price and dates (RF-BUS-01). |
| BR-004-10 | A failed, rejected, **no new list** or **no update** run changes no property data. Availability, prices and dates stay as the last successful run left them, and the "last updated" timestamp does not move (RNF-03, BR-004-24). |

## Property data

| ID | Rule |
|---|---|
| BR-004-11 | Each property holds the fields search and the property page need: Caixa property number, state, city, neighborhood, street address, property type, appraisal value, modality, sale rounds with minimum price and date and time for each, accepted payment methods (own resources, FGTS, financing), expense rules (who pays IPTU and condominium fees), occupancy status (occupied, unoccupied or unknown), description, photos, matrícula, edital and the Caixa page link (RF-BUS-01). |
| BR-004-12 | Dates and times published by Caixa are read as Brasília local time and stored as absolute instants. The server's time zone never changes a stored date (RNF-10). |
| BR-004-13 | The **current round** is the earliest sale round whose date has not passed in Brasília time. Modalities without a published end date (*venda direta online*, direct online sale) have one open-ended round. The current minimum price is the current round's minimum price. |
| BR-004-14 | The discount is computed by the platform as (appraisal value − current minimum price) ÷ appraisal value, as a percentage (Glossário: Desconto). It is recomputed whenever the current round changes. It can be zero or negative, and it is stored as computed, never clamped. |
| BR-004-15 | A field that has not been collected yet is stored as **unknown**. It is never stored as a default such as "unoccupied", "no financing" or zero (RF-BUS-01). |
| BR-004-16 | A property is **active** when (a) the last successful run marked it available and (b) its current round exists: either a sale date in the future in Brasília time, or an open-ended round. Activity is evaluated at read time against the current Brasília clock, not only when the import runs (RF-BUS-03). |
| BR-004-17 | Properties that become unavailable or inactive are kept with their last known data and change history. The import never deletes a property record, because favorites, reminders, legal analyses and journeys refer to it (RNF-03, RF-BUS-03). |

## Detail-page collection

| ID | Rule |
|---|---|
| BR-004-18 | Fields that are not on the list (BR-004-11) are collected from each property's Caixa detail page, within a daily budget: a maximum number of pages per day, a maximum number of simultaneous requests, and a minimum pause between requests, all set by configuration (RNF-04). |
| BR-004-19 | Collection order within the budget: (1) properties seen for the first time or reappearing, (2) properties whose list row changed in that day's run, (3) the active properties whose detail data is oldest. Every active property's detail data is refreshed at least every N days (configurable, default 7) (RNF-04, RF-BUS-01). |
| BR-004-20 | If Caixa answers with a block, challenge or rate-limit page, collection stops for that run and resumes at the next scheduled run. The platform does not try to defeat the challenge: it never disguises automated requests or bypasses a protection, and it keeps to a limited request rate (BR-004-18). The event is recorded on the run (RNF-04, D-50). |
| BR-004-21 | A failed detail-page fetch affects only that property. The property keeps its previous detail data, or **unknown** if it has none, and is retried in a later run (RNF-03). |
| BR-004-22 | The platform keeps its own copy of the photos, matrícula and edital at collection time, so the property page and analyses still have them after Caixa removes the listing (RNF-03). |
| BR-004-30 | When detail collection finds that Caixa now publishes a different edital or matrícula for a property, the new file becomes the current version. The previous version is kept, and a change entry is recorded. Each stored version keeps its retrieval date and, where Caixa shows it, its publication date. This is not one of the relevant change types in BR-004-26 (RF-BUS-01; used by SPEC-024). |
| BR-004-23 | The **daily update** finishes when the day's list has been applied and that day's detail collection pass has ended, either completed or out of budget. At that point the platform signals that the daily update is complete, and the Radar (SPEC-013) and the daily digest (SPEC-008, BR-008-22) start from that signal. A **no update** day produces no signal, so there is no Radar run and no digest that day (RNF-01, D-49). |

## Freshness, change history and monitoring

| ID | Rule |
|---|---|
| BR-004-24 | The date and time the last daily update finished successfully is shown in Brasília time wherever search results and property pages appear (SPEC-005, BR-005-17) (RNF-02). |
| BR-004-25 | Each run records, per property, one change entry for each tracked field that changed: availability, modality, current round, current minimum price, sale dates and accepted payment methods. Each entry stores the old value, the new value and the run. Changes from detail-page collection are recorded the same way (RF-ADM-01). |
| BR-004-26 | Change entries carry the change types the PRD calls relevant: **started accepting financing**, **started accepting FGTS**, **price dropped**, **modality or round changed** (for example 1st to 2nd auction, or to direct sale), **new date** and **became unavailable**. **New** (first appearance) and **returned** (available again) are also recorded. The Radar (SPEC-013) and the digest (SPEC-008, BR-008-18) both read these entries, so neither keeps its own comparison of property data (RF-ADM-01; list from RF-RAD-04 and the [Notificações](RF-Notificações#eventos) events table). |
| BR-004-27 | Each daily run is recorded as an Import Run with: Brasília date, start and end times, outcome (**success**, **failed**, **rejected list**, **no new list**, **no update**), list generation date, number of rows, counts of new, changed and unavailable properties, number of active properties, detail pages collected and failed, whether collection was blocked, and failure reasons (RF-ADM-01). |
| BR-004-28 | Platform admins can view the list of Import Runs, newest first, with the fields in BR-004-27. Only admins can access it (RF-ADM-01; SPEC-002). |
| BR-004-29 | When a day's run ends **failed**, **rejected list** or **no new list** (a business day), or when collection was blocked, every admin is alerted by email once for that run. A **no update** day sends no alert. The alert gives the Brasília date, the outcome and the reason (RF-ADM-02, D-49). |
| BR-004-31 | A **business day** is any Brasília calendar day that is not a Saturday, not a Sunday and not a date in the **national-holiday calendar**. The holiday calendar is platform configuration: a list of dates that operators maintain and can change without releasing new software. It is never fetched from an outside service at run time. If the calendar has no entries for the current year, the platform logs a warning and treats only weekends as non-business days. (RF-ADM-02, D-49) |

# Acceptance Criteria

- [ ] A run applies a new valid list. Records exist for every property number on it, the Import Run shows outcome **success** with correct new, changed and unavailable counts, and the search page's "last updated" shows that run's finish time in Brasília time.
- [ ] Re-applying the same list after a successful run produces zero new, zero changed and zero unavailable, and no new change entries.
- [ ] A run killed halfway through applying a list, then retried, ends in the same state as an uninterrupted run, and no property was marked unavailable in between.
- [ ] On a business day, a list with the previous day's generation date is not applied. The platform retries within the configured attempts, and at the cutoff the run ends **no new list**, admins get one email, and all property data and the "last updated" time are unchanged.
- [ ] On a Saturday, a Sunday or a date in the national-holiday calendar, with no new list published, the run ends **no update**: no failure, no admin email, no daily-update signal and so no digest, and data and "last updated" are unchanged. If Caixa does publish a valid list that day, it is applied like any other.
- [ ] Adding a date to the holiday calendar configuration makes that date behave as a holiday from the next run, with no software release. On the next business day with no list, the run is a failure again.
- [ ] On a weekend, if Caixa cannot be reached at all, or a list is published but rejected, the run still ends **failed** or **rejected list** and admins are alerted.
- [ ] A truncated list (for example 30% of the previous day's rows) is **rejected**. No property is marked unavailable, no change entry is recorded, and admins are alerted.
- [ ] A list with an unrecognized column layout is rejected the same way.
- [ ] If the download fails, the day ends **failed**, the previous day's data stays searchable, and admins get exactly one alert even if several attempts failed.
- [ ] A property absent from a validated list is marked unavailable and disappears from search results. If it reappears weeks later in a new modality, it becomes active again, with **returned** and **modality or round changed** entries.
- [ ] Unavailable properties are still stored and reachable by their number after 30 days, along with their change history.
- [ ] An SFI auction (*leilão SFI*) property with the 1st round on day D at 10h00 and the 2nd round on day D+6 at 10h00 (Brasília) shows the 1st-round minimum price and discount until D 09h59. From D 10h00 it shows the 2nd-round price and discount, with no import needed, and from D+6 10h00 it is no longer active. This holds with the server clock set to UTC.
- [ ] A date published as "03/03/2026 - 10h00" is stored as 2026-03-03T13:00:00Z.
- [ ] A property whose 1st-round minimum price is above its appraisal value shows a negative discount, not zero.
- [ ] A property first seen today and not yet collected shows payment methods, occupancy and photos as **unknown**, not "no" or empty.
- [ ] When the daily page budget is smaller than the number of new properties, new properties are collected first. The others are collected in later runs, and no active property goes without a refresh for longer than the configured N days, given a budget that covers catalogue size ÷ N.
- [ ] A property whose detail page newly lists "financing" gets a **started accepting financing** change entry on the run that collected it.
- [ ] When Caixa answers with a bot-challenge page, collection stops for that run, the Import Run shows **blocked**, admins are alerted, and the next run resumes collection.
- [ ] Requests to Caixa carry no disguised browser identity and use no technique to avoid bot detection. A review of the collection code finds no such workaround (D-50, RNF-04).
- [ ] A detail-page fetch that times out for one property leaves its previous data untouched and does not fail the run.
- [ ] Photos and matrícula collected for a property are still served by the platform after Caixa removes the listing.
- [ ] When Caixa replaces a property's edital, the property page serves the new file, the previous version is still stored with its retrieval date, and a change entry records the replacement.
- [ ] The "daily update complete" signal fires once per successful day, after the list is applied and the collection pass ends. It does not fire on failed, rejected, **no new list** or **no update** days.
- [ ] A non-admin account gets "forbidden" from the Import Run list, both in the interface and through a direct request to the server.
- [ ] Request rate to Caixa never exceeds the configured concurrency and pause, verified from the collection log of a full run.

# Out of Scope

- Property sources other than Caixa, and court auctions (D-17, RE-01).
- Displaying and filtering the data (SPEC-005). Deciding which changes appear in the Radar and how fit (*encaixe*) is scored (SPEC-013). Turning change entries into emails (SPEC-008).
- Manually triggering or re-running an import from the admin page. The PRD asks for monitoring and alerts only (RF-ADM-01, RF-ADM-02).
- Checking a property against the Caixa internal financing rules (*normativo*): TBD in PRD (Q-18).
- Human-reviewed property dossier: TBD in PRD (Q-17).
- Reading or interpreting the edital and matrícula contents (SPEC-015, SPEC-024).
- Collecting data about occupants or owners. Only property-linked information is collected (RNF-20, SPEC-015).
- Platform uptime and response-time targets (SPEC-003).

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-004-01 | **The daily list is authoritative. Detail pages are an enrichment collected under a budget.** | Load every detail page daily. Use the list only. | Loading every detail page daily means tens of thousands of page loads a day, which RNF-04 rules out. With the list alone there would be no photos, dates, payment methods or occupancy, so RF-BUS-02 and RF-BUS-06 could not be met. The split puts what changes daily and matters most (availability, price) on the cheap source. |
| DL-004-02 | **Absence from a validated list means unavailable.** | Confirm each missing property by loading its detail page. Keep missing properties active until confirmed. | Confirming each one costs one page load per missing property every day, against RNF-04, and delays RF-BUS-03 by however long the backlog takes. Keeping them active shows properties that are no longer for sale, which RF-BUS-03 forbids. The validation rule (DL-004-03) is what makes trusting absence safe. |
| DL-004-03 | **A list is rejected if it is shorter than a configured share of the previous one (default 80%), or malformed.** | Accept any list that can be read. | A truncated download would mark thousands of properties unavailable, hide them from search and send a flood of "became unavailable" alerts (SPEC-008). That breaks RNF-03 in the worst way. A real market-wide drop of more than 20% in one day is unlikely, and if it happens the admin sees the rejection and can adjust the threshold. |
| DL-004-04 | **Re-applying a list is idempotent, and unavailability is marked last.** | One all-or-nothing swap of the whole catalogue. Apply row by row and mark unavailability as rows go. | An atomic swap of tens of thousands of records is costly and complex for little gain: rows applied from a valid list are newer and correct. Marking unavailability during the run would hide properties if the run died halfway. Idempotence plus marking last gives the RNF-03 guarantee at low cost. |
| DL-004-05 | **Unavailable properties are kept indefinitely.** | Delete them after N days. | Favorites (SPEC-007), legal analyses tied to the property (RF-ANA-02) and journeys (SPEC-016) refer to the property after its sale. Deleting it breaks those references and loses the history the investor relies on. A property record is small. |
| DL-004-06 | **Whether a property is active is evaluated at read time against the Brasília clock.** | Evaluate only during the import. | Evaluating only at import keeps a property "active" for up to a day after its auction has happened, against RF-BUS-03. It also leaves the 1st-to-2nd round price change waiting for the next import. |
| DL-004-07 | **The discount is computed by the platform from the current round's price.** | Use the discount Caixa publishes on the list. | Caixa's figure refers to a single list price. It goes stale when an SFI property moves to its 2nd round, the moment the discount changes most. Computing it keeps the filter (SPEC-005), the Radar's discount score (D-30) and the calculator on one figure. |
| DL-004-08 | **Change detection lives in the import, as shared change entries.** | Let the Radar and the digest each compare property data themselves. | Two comparisons can disagree on what changed, so an advisor's Radar and a searcher's favorite alert would report different things about the same property on the same day. One source also gives the admin counts (RF-ADM-01) for free. |
| DL-004-09 | **Detail pages are refreshed on a rolling basis, at most N days apart (default 7).** | Collect each detail page once. Refresh every page daily. | Collecting once never detects **started accepting financing**, a change the PRD calls out by name (RF-RAD-04). Refreshing daily breaks RNF-04. The cost of the rolling refresh is that a payment-method change can surface up to N days late. Raising the daily budget shortens that gap. |
| DL-004-10 | **The platform keeps copies of photos, matrícula and edital.** | Link to Caixa's files directly. | Caixa removes the files when the listing ends. The investor then loses the matrícula that justified the purchase (RF-INV-06), and AI analysis (SPEC-024) loses its source. |
| DL-004-11 | **On a block or challenge, collection stops for the run. The platform does not try to get around it: no disguise, no protection bypass, a limited request rate** (confirmed, D-50). | Get around the protection, for example by disguising automated requests. | RNF-04 requires respecting the site's terms of use. Getting around an access control is the opposite of that, and it also risks a permanent block (RI-01). The cost is that data can fall behind while blocked, which the admin alert (BR-004-29) makes visible. |
| DL-004-12 | **On a business day, a missing list is a failure and alerts the admin. On a weekend or national holiday it is "no update": no failure, no alert, no digest** (D-49). | Treat every missing list as a failure; treat every missing list as a quiet no-op; set the cutoff per weekday | PR-01 assumes a daily list, and a source that silently stops publishing on a business day is exactly the risk RI-01 describes, so the admin must learn of it on day one. But Caixa does not publish on weekends and national holidays, and alerting then would train the admin to ignore the alert and would send a digest of nothing. Treating every miss as a quiet no-op would hide real outages. |
| DL-004-13 | **The holiday calendar is a configured list of dates, edited by operators.** (D-49) *(Spec-level.)* | Hard-code the holidays; look them up from an outside holiday service on each run; infer from past Caixa behaviour | Hard-coded dates need a release each year and for each change of date. An outside service adds a new dependency that can fail on the very morning the run needs it. Inferring from past behaviour would learn an outage as "normal". A configured list is predictable, auditable and costs one edit a year. |
