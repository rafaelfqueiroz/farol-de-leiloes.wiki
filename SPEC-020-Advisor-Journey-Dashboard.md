# SPEC-020 — Advisor Journey Dashboard

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#20](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/20) |
| **PRD source** | [Jornada de aquisição](RF-Jornada-de-Aquisição) (RF-JOR-21, RF-JOR-22), [RNF](Requisitos-Não-Funcionais) (RNF-06 dashboards budget, via SPEC-003), [Decisões](Questões-em-Aberto-e-Decisões) (D-41, D-47, D-53) |
| **Depends on** | [SPEC-016](SPEC-016-Acquisition-Journey), [SPEC-018](SPEC-018-Journey-Costs-Contributions), [SPEC-019](SPEC-019-Average-Phase-Durations) |
| **Required by** | — |
| **Milestone** | M6 |

# Description

The dashboard is the advisor's daily working screen: every journey the office has in progress, which phase each one is in, which ones are late, and what has to happen next ("quero ver todas as jornadas dos meus clientes e saber quais estão atrasadas"). It is where problem P3 — advisory work without a tool — is solved day to day, and it is read many times a day on a phone between registry offices and property visits.

The constraint that shapes it is that **"late" is not always knowable**. An office with fewer than 5 closed journeys has no averages (SPEC-019), so most journeys of a new office have no deadline status at all; and once averages exist, a journey with two phases in parallel may be on time in one and late in the other. The dashboard must sort and filter on a status that is sometimes absent without hiding those journeys or implying they are on time. The second constraint is that the PRD names a "next action" for each journey without defining it; this spec derives it from facts the conductor already records — the standard checklist and the bid and sale records — so it needs no extra input.

Everything shown is the office's own data only (RNF-16). All members see the same list: the platform has no per-member assignment (D-09).

# Business rules

## The list

| ID | Rule |
|---|---|
| BR-020-01 | An office member sees every in-progress journey of their office, whichever member started or updated it (RF-JOR-21, D-09). A self-advised investor sees the in-progress journeys they conduct, in the same list. |
| BR-020-02 | Closed journeys, whatever the outcome — completed, ended without sale, lost bid or cancelled — are not listed; a journey leaves the list the moment it is cancelled (RF-JOR-21, D-41). |
| BR-020-03 | Journeys of clients whose link with the office has ended remain listed while in progress, with the marker "vínculo encerrado" (RF-CON-10). |
| BR-020-04 | Each journey shows: client name; property (Caixa code, property type, neighborhood and city, from the journey's property snapshot); current phase(s) and position "fase X de Y" as defined in SPEC-016 (BR-016-22); deadline status; next action (RF-JOR-21). |
| BR-020-05 | Deadline status is the journey status of SPEC-019 (BR-019-14). Each in-progress phase shows its elapsed days and, when it has an average, "dia X de Y previstos" and on time or late; without an average, only the elapsed days (RF-JOR-12, RF-JOR-21). |
| BR-020-06 | The next action of an in-progress phase is, in order: the first unchecked item of its checklist; when every item is checked, "Registrar resultado do lance" for Arremate without a won bid result, "Registrar a venda" for Vender without a recorded sale (SPEC-018), otherwise "Concluir <fase>". A journey with two in-progress phases shows both next actions, lowest-numbered phase first (RF-JOR-21). |
| BR-020-07 | The default order is: late journeys first, then on time, then without average; within each group, the journey whose current phase has run the longest comes first. |
| BR-020-08 | The list shows how many journeys match and how many of them are late. |
| BR-020-09 | Selecting a journey opens it. |
| BR-020-10 | Statuses, elapsed days and next actions are computed when the list is requested, using the current Brasília date (RNF-10). |

## Filters

| ID | Rule |
|---|---|
| BR-020-11 | Office members can filter by client, by phase and by deadline status, and combine the filters; a journey must match every active filter (RF-JOR-22). |
| BR-020-12 | The client filter offers every client of the office who has an in-progress journey, including clients whose link has ended; a client whose only journeys are closed or cancelled is not offered (RF-JOR-22, D-41). |
| BR-020-13 | The phase filter offers the five phases; a journey matches when the chosen phase is in progress, so a journey with Regularizar and Desocupar in parallel matches either (RF-JOR-22). |
| BR-020-14 | The deadline status filter offers on time and late. Journeys without average match neither value (RF-JOR-22). |
| BR-020-15 | When no phase of the office has an average, the deadline status filter is disabled and explains that averages appear after 5 closed journeys (SPEC-019, BR-019-08). |
| BR-020-16 | Filters, ordering and counts are applied on the server across the whole result, not only on the page displayed. Results are paginated at 50 journeys per page. |
| BR-020-17 | Self-advised investors are not offered filters; their list holds at most 3 journeys (RF-JOR-05). |

## Access and qualities

| ID | Rule |
|---|---|
| BR-020-18 | The list returns only journeys of the requester's own office, or the self-advised investor's own journeys, enforced on the server (RNF-16, SPEC-002). A member removed from the office loses access to the list immediately (RNF-29). |
| BR-020-19 | The investor of a journey has no access to this dashboard; the investor's list is SPEC-021's. |
| BR-020-20 | The dashboard meets the dashboard response-time budget and the mobile-first, accessibility and pt-BR formatting qualities defined in SPEC-003 (RNF-06, RNF-07, RNF-08, RNF-09); on a phone each journey is shown as a card with the same information. |
| BR-020-21 | An office with no journeys in progress sees an invitation to start one from the Radar or from search; a filter combination with no result says so and offers to clear the filters. For an office in read-only (BR-020-22) the invitation is replaced by the explanation of that state. |
| BR-020-22 | An office whose plan lapsed and whose grace period has ended is read-only (SPEC-012; D-47): it still sees the dashboard — the list, statuses, counts and filters work as usual — but no action that changes data is offered or accepted from it. Journeys open read-only, and starting a journey is not offered; the dashboard says the office is read-only and links to where the plan is renewed. During the grace period the dashboard is unchanged. Journeys are neither hidden nor removed (D-47). |
| BR-020-23 | When an investor has deleted their account, the client name of their journeys in the list and in the client filter is replaced by "usuário removido", and the journeys stay listed while in progress (D-53, RNF-15). Pending legal confirmation (Q-21). |

# Acceptance Criteria

- [ ] Two members of the same office see the same list, including journeys started by the other member.
- [ ] A journey closed as completed, one closed by lost bid and one closed "encerrada sem venda" are not in the list.
- [ ] Cancelling a journey removes it from the list on the next request; a client whose only journey was cancelled no longer appears in the client filter, and the header counts drop accordingly (D-41).
- [ ] A client whose link ended still appears with "vínculo encerrado" while their journey is in progress, and can be chosen in the client filter.
- [ ] Each row shows client, property code and location, "fase X de Y", deadline status and next action; a journey with Regularizar and Desocupar in progress shows "fase 2 de 5" (no phase skipped) with Desocupar alongside and two next actions.
- [ ] For a Regularizar journey with "ITBI pago" checked and "Escritura" unchecked, the next action is "Escritura"; with all four items checked, it is "Concluir Regularizar".
- [ ] An Arremate with every item checked and no bid result shows "Registrar resultado do lance"; a Vender with every item checked and no sale shows "Registrar a venda".
- [ ] With averages, a phase 18 days into a 45-day average shows "dia 18 de 45 previstos" and on time; at day 46, late.
- [ ] Late journeys are listed first, then on time, then without average, each group ordered by longest-running current phase.
- [ ] The header counts match the filtered result, including journeys on other pages.
- [ ] Filtering by phase Desocupar returns journeys where Desocupar is in progress, including those also in Regularizar.
- [ ] Filtering by "late" excludes journeys without average; filtering by client and "late" returns only that client's late journeys.
- [ ] For an office with fewer than 5 closed journeys, the status filter is disabled with its explanation and every journey shows elapsed days only.
- [ ] A phase that becomes late overnight appears as late on the first request after midnight Brasília time, without any update to the journey.
- [ ] A member of another office advising the same investor sees none of this office's journeys; an API request with another office's identifier is refused.
- [ ] A member removed from the office gets an authorization error on the next request to the dashboard.
- [ ] The investor of a journey cannot open the dashboard.
- [ ] A self-advised investor sees their own journeys without filters.
- [ ] After a client deletes their account, their in-progress journeys stay listed with the client shown as "usuário removido".
- [ ] During the grace period after a lapse the dashboard looks and works as before; after it ends, the office still sees every in-progress journey with its status and counts, no start or change action is offered, a direct request to change data is refused, and the page says the office is read-only (D-47).
- [ ] On a 375 px wide screen every journey is shown as a card with no horizontal scrolling, and the dashboard meets SPEC-003's dashboard response-time budget with 200 journeys in progress.

# Out of Scope

- Journey details, actions and history — SPEC-016; documents — SPEC-017; finances — SPEC-018.
- How averages, statuses and forecasts are computed — SPEC-019.
- The investor's list of journeys and the advisor's view of the investor panels — SPEC-021 (RF-INV-01, RF-INV-17).
- Closed-journey lists and per-client journey lists — the client list of SPEC-011 (RF-CON-09).
- Per-member assignment, "my journeys" filters or workload views — excluded by D-09.
- Exporting the list, saved dashboard filters, and dashboard notifications — not in the PRD.
- Plan-limit usage display — the limit is enforced and explained when starting a journey (SPEC-016).
- The lapse, grace period and renewal flow, and the definition of the read-only state — SPEC-012 (D-47).

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-020-01 | **The next action is derived from the checklist, the bid result and the sale record.** | A free-text next action typed by the advisor; no next action | The PRD lists "próxima ação" without defining it. A typed field goes stale the day it is not updated and adds work the advisor's story wants removed ("quero só atualizar a fase"). Deriving it from records the conductor already keeps makes it always current. The cost: since checklist items are not gates (SPEC-016, DL-016-04), an item that does not apply stays "next" until ticked. **Spec-level, flagged for review.** |
| DL-020-02 | **Late first, then on time, then without average; longest-running phase first within each group.** | Order by start date; by client name | The story is "saber quais estão atrasadas"; late journeys at the top answer it without a filter. Putting journeys without average last, not mixed with on-time ones, avoids implying they are on time. **Spec-level.** |
| DL-020-03 | **The status filter has only "on time" and "late"; journeys without average match neither.** | Add a "sem prazo médio" value; treat no average as on time | RF-JOR-22 names two values. Treating "no average" as on time would put journeys with no measurable deadline under a claim the platform cannot back (RI-02). A third value can be added later without breaking these rules. |
| DL-020-04 | **Journeys of clients whose link ended stay listed, marked.** | Hide them; move them to a separate list | RF-CON-10 keeps those journeys with the office and they still count toward its limit; hiding them would leave the office conducting journeys it cannot find from its main screen. |
| DL-020-05 | **No filters for self-advised investors.** | Same filters as offices | RF-JOR-22 names the advisor only, and a list of at most 3 journeys does not need them. |
| DL-020-06 | **Server-side filtering, ordering and pagination at 50 per page.** | Load everything and filter in the browser | Plan limits are not defined yet (Q-15); a large office could hold hundreds of journeys, and the 3-second budget on 4G (RNF-06) rules out shipping them all to the phone. |
| DL-020-07 | **A read-only office keeps its dashboard, minus actions** (D-47). | Block the dashboard after the grace period; keep it fully working | The office still conducts journeys for clients who are waiting; hiding the list would leave it unable to see what is pending or who to tell, and pushes it toward leaving rather than renewing. Keeping actions would let it keep working without paying. D-47 keeps data and investor access, so the dashboard follows. |
