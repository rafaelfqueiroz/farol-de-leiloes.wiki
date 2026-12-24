# SPEC-007 — Favorites, Saved Filters & Reminders

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#7](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/7) |
| **PRD source** | [Análise pré-arremate](RF-Análise-Pré-Arremate#busca-de-imóveis) (RF-BUS-07, RF-BUS-08, RF-BUS-10) |
| **Depends on** | [SPEC-001](SPEC-001-Accounts-Authentication), [SPEC-005](SPEC-005-Public-Search-Property-Page) |
| **Required by** | [SPEC-008](SPEC-008-Email-Notifications-Digest) |
| **Milestone** | M2 |

# Description

Favorites, saved filters and reminders are the first things a searcher keeps on the platform. They turn a one-off search into ongoing follow-up: a shortlist of properties, a search re-run with one click, and a nudge before an auction date. All three need an account (RF-BUS-12). All three are available to every persona (Público-Alvo, access summary).

One constraint shaped every rule here: **the properties being followed change underneath the user.** Caixa reschedules dates, moves a property from the 1st to the 2nd auction round or to direct sale, and withdraws properties (SPEC-004). Something a user saved weeks ago may no longer match reality. The rules therefore keep the user's own records honest. A favorite that is no longer for sale is shown as such, not silently dropped. A reminder follows the date it was set for when Caixa moves it, and is visibly cancelled when the date or property disappears. A saved filter always reapplies exactly what was saved.

These three features are also the sources of most F1 notifications. Favorites and saved filters feed the daily digest, and reminders are sent individually. This spec defines the records and their lifecycle. How and when anything is sent is defined in SPEC-008.

# Business rules

## Common

| ID | Rule |
|---|---|
| BR-007-01 | Favorites, saved filters and reminders need a signed-in account. Visitors who try to use them are prompted as described in SPEC-005 (BR-005-02) (RF-BUS-07, RF-BUS-08, RF-BUS-10). |
| BR-007-02 | Each user sees and changes only their own favorites, saved filters and reminders. The server enforces this on every read and write (RF-BUS-07, RF-BUS-08, RF-BUS-10; SPEC-002). |

## Favorites

| ID | Rule |
|---|---|
| BR-007-03 | A user can favorite and unfavorite a property from search results and from the property page (RF-BUS-07). |
| BR-007-04 | A user has at most one favorite per property. Favoriting a property already in favorites changes nothing (RF-BUS-07). |
| BR-007-05 | The favorites list shows all of the user's favorites, with each property's current data: first those whose property is active, most recently added first; then, in a group at the end titled "Não estão mais disponíveis", those whose property is no longer active, also most recently added first, each marked "no longer available". They stay there until the user removes them (RF-BUS-07, DL-007-09). |
| BR-007-06 | Search results and property pages show whether the signed-in user has favorited the property (RF-BUS-07). |
| BR-007-07 | A favorited property is followed for change alerts (SPEC-008, BR-008-17) (RF-BUS-07). |

## Saved filters

| ID | Rule |
|---|---|
| BR-007-08 | A user can save the current combination of search filters (all filters of SPEC-005, BR-005-07, including filters filled by natural-language search) under a name (RF-BUS-08). |
| BR-007-09 | Saved-filter names must not be empty and must be unique per user, ignoring case and leading or trailing spaces (RF-BUS-08). |
| BR-007-10 | Applying a saved filter restores exactly the saved filter values and sort order and runs the search. A saved value that matches no current option (for example a neighborhood that currently has no active properties) is still applied, giving zero results for it rather than being dropped (RF-BUS-08). |
| BR-007-11 | A user can rename and delete their saved filters. Deleting a saved filter also ends its alerts (SPEC-008, BR-008-14) (RF-BUS-08). |
| BR-007-12 | A saved filter stores the search's filter values and its sort order, and nothing else of the page state, such as the page number or page size: not a snapshot of results, and not the natural-language text that filled it (RF-BUS-08). |

## Reminders

| ID | Rule |
|---|---|
| BR-007-13 | A user can create a reminder for an upcoming date of an active property: the date of any sale round (for example 1st auction, 2nd auction, open-bidding session, end of online sale) (RF-BUS-10, DL-007-11). |
| BR-007-14 | The user chooses a lead time. The reminder's send time is the property date minus the lead time, computed in Brasília time, and it must be in the future when the reminder is created (RF-BUS-10, RNF-10). |
| BR-007-15 | The lead time is a whole number of days, hours or minutes chosen by the user. Zero means at the date itself (RF-BUS-10). |
| BR-007-16 | A user can have several reminders on the same property (different dates or different lead times). A reminder identical to an existing one that is scheduled or being sent (same property, same date, same lead time) is refused (RF-BUS-10, DL-007-10). |
| BR-007-17 | A reminder records the property, which date it refers to, the lead time, the computed send time and its status: **scheduled**, **sent**, **failed** or **cancelled** (RF-BUS-10). |
| BR-007-18 | When Caixa changes the date a scheduled reminder refers to, the send time is recomputed with the same lead time. If the new send time has already passed but the date itself is still in the future, the reminder is sent in the next delivery cycle (RF-BUS-10). |
| BR-007-19 | If, before the send time, the property becomes unavailable or the date the reminder refers to stops existing, the reminder is **cancelled**. The reason appears in the user's reminder list (RF-BUS-10). A reminder is also **cancelled** when its owner turns reminder emails off on the preferences page and confirms, or when reminder emails are off at its send time. The reason appears in the reminder list. Turning the emails on again does not restore a cancelled reminder. |
| BR-007-20 | While a reminder is **scheduled**, the user can change its lead time or delete it. **Sent**, **failed** and **cancelled** reminders are read-only and stay in the user's history (RF-BUS-10). |
| BR-007-21 | At its send time, a reminder is handed to the notification service as a "property date reminder" event, delivered individually (SPEC-008, BR-008-29). The channel follows the user's notification preferences (SPEC-008, BR-008-02), not a choice made on each reminder (RF-BUS-10). |
| BR-007-22 | The reminder list shows each reminder's property, date, lead time, send time and status, sorted by send time, with all times in Brasília time (RF-BUS-10, RNF-10). |
| BR-007-23 | While reminder emails are off, no reminder can be created: the reminder form says they are off and offers to turn them on. |
| BR-007-24 | At most 50 new reminders can be created per account in any 24 hours. A deleted reminder does not count. |

# Acceptance Criteria

- [ ] A visitor clicking favorite, save filter or reminder is prompted to sign in, and the server refuses the same requests without a session.
- [ ] User A cannot read, change or delete user B's favorites, saved filters or reminders, even by sending B's record identifiers directly to the server.
- [ ] Favoriting the same property twice, including from two browser tabs at once, leaves exactly one favorite.
- [ ] A favorited property that Caixa withdraws stays in the favorites list with the "no longer available" mark, and disappears only when the user removes it.
- [ ] The favorite marker shows correctly on result cards and on the property page after reload.
- [ ] A saved filter created from a natural-language interpretation reapplies to the same filters and the same results as when saved, if the data has not changed.
- [ ] Saving a filter named "Natal casas" when "natal casas " exists is refused with a duplicate-name message.
- [ ] A saved filter with neighborhood "Ponta Negra" reapplies with that neighborhood set even after Ponta Negra has no active properties, and returns zero results instead of widening the search.
- [ ] Deleting a saved filter with alerts on stops all further alerts for it.
- [ ] A reminder for an SFI property's 2nd round on 09/03 at 10h00 with a 1-day lead time gets send time 08/03 at 10h00 Brasília time, whatever the time zone of the user's device or the server.
- [ ] A reminder whose computed send time is already in the past is refused at creation.
- [ ] Two reminders on the same property, one for the 1st round and one for the 2nd, are both accepted. A second identical reminder is refused.
- [ ] When Caixa moves the 2nd round from 09/03 to 16/03, the 1-day reminder's send time becomes 15/03 at 10h00 and its status stays **scheduled**.
- [ ] When Caixa moves a date so that the recomputed send time is already past but the date is still ahead, the reminder is sent in the next delivery cycle.
- [ ] When the property becomes unavailable before the send time, the reminder shows **cancelled** with the reason "property no longer available", and no email is sent.
- [ ] A **sent** reminder cannot be edited or deleted and stays in the list.
- [ ] Creating a reminder offers no channel choice. Delivery follows the user's preference for the "property date reminder" event.

# Out of Scope

- Sending reminders, digest timing, channels and preferences (SPEC-008).
- Turning on alerts for a saved filter (RF-BUS-09) and what those alerts contain (SPEC-008).
- Limits on the number of favorites, saved filters or reminders per plan: TBD in PRD (Q-15).
- SMS as a channel. The PRD names only email, WhatsApp (F3, SPEC-025) and in-app (F2, SPEC-023).
- Reminders for journey deadlines. Journey events are emitted by the journey specs (SPEC-016, SPEC-019).
- Sharing favorites or saved filters with other users, or an advisor's view of a client's favorites. Not in the PRD.
- Notes or tags on favorites. Not in the PRD.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-007-01 | **Favorites of withdrawn properties are kept and marked.** | Hide them while inactive. Delete them automatically. | Hiding or deleting makes a property the user was tracking vanish with no explanation, which reads as a bug and loses the information that it was withdrawn. It also breaks the "became unavailable" alert the user just received (SPEC-008), whose link should lead to something. The user stays in control of their list. |
| DL-007-02 | **A reminder is tied to a specific property date and follows it when Caixa moves it.** | Store a fixed time when the reminder is created. | A fixed time fires a reminder for a date that no longer exists, or misses the real one. That is worse than no reminder, because the user trusted it. Caixa rescheduling is common enough that the PRD lists "nova data" as a relevant change (RF-RAD-04). |
| DL-007-03 | **A reminder is cancelled, visibly, when its property or date disappears.** | Send it anyway. Delete it silently. | Sending it reminds the user of an auction that will not happen. Deleting it leaves them wondering whether it was ever set. A visible cancellation with a reason is accurate and needs no extra email. A change alert reaches users who favorited the property (SPEC-008). |
| DL-007-04 | **A rescheduled reminder whose send time has already passed is sent at once.** | Cancel it. Skip it silently. | The date the user wanted to be reminded about is still ahead, so a late reminder still serves its purpose. Cancelling would leave them with no reminder at all. |
| DL-007-05 | **The delivery channel comes from notification preferences, not from each reminder.** | Choose the channel on each reminder. | RF-NOT-03 sets the channel per event type. A per-reminder channel would create two places to decide the same thing, and they would contradict each other once WhatsApp arrives (SPEC-025). |
| DL-007-06 | **The lead time is free (days, hours or minutes).** | A fixed set of choices (1 hour, 1 day, 1 week). | RF-BUS-10 says "escolhendo a antecedência", with no fixed set. A fixed set would cover common cases with fewer clicks, so the interface may offer shortcuts, but the rule cannot limit the choice to them. |
| DL-007-07 | **A saved filter stores values only, and reapplies values that are no longer offered.** | Store the natural-language text and re-interpret it. Drop values no longer offered. | Re-interpreting can give a different result each time (SPEC-006). Dropping a neighborhood with no current properties silently widens the search to the whole city, and the user's alert (SPEC-008) would start reporting properties they never asked for. |
| DL-007-08 | **Saved filters keep the sort.** | Store the filter values only and reopen the search in its default order. | On 01/12/2026 the owner decided (issue [#5](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/5), frontend decisions) that "Salvar filtro" saves every SPEC-005 filter and the sort, so a saved search reopens in the order the user chose. Implemented in PR [#236](https://github.com/rafaelfqueiroz/farol-de-leiloes/pull/236). Page number and page size are still not saved. |
| DL-007-09 | **Favorites of withdrawn properties move to a group at the end of the list.** | Keep each one in the place it was favorited, with the mark (the recommendation on the frames). | On 03/12/2026 the owner chose the group (issue [#7](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/7), DS-30 frames, P4 option B). The list a user opens to act on leads with what can still be bought, and the withdrawn ones stay visible, marked, until the user removes them (DL-007-01). The order is computed over the whole list, not per page, so a withdrawn favorite never shows up between active ones. |
| DL-007-10 | **A reminder being sent still counts as existing, so no identical reminder can be created meanwhile.** | Accept the identical reminder, and cancel one of the two with a "duplicate" reason if the send fails and the first goes back to scheduled. | On 03/12/2026 the owner chose to widen the check (issue [#7](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/7), PR [#254](https://github.com/rafaelfqueiroz/farol-de-leiloes/pull/254)). One rule, no extra cancel reason for the user to understand. The cost is that an identical reminder is also refused during the few seconds the existing one is being sent. |
| DL-007-11 | **Reminders are for sale-round dates only.** | Also offer the start and end of the proposal period, which needs the import to collect those dates (SPEC-004). | On 14/12/2026 the owner chose rounds only (issue [#7](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/7)), confirming the answer of 03/12/2026. The import does not collect proposal dates, so the rule promised something no one could use. |
| DL-007-12 | **Turning reminder emails off cancels the scheduled reminders, after a confirmation (owner, 2026-12-22).** | Keep them scheduled and send them late if the emails come back on. | A reminder that would never arrive must not look scheduled, and a late one is useless. |
