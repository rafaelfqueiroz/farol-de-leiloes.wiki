# SPEC-021 — Investor Portal

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#21](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/21) |
| **PRD source** | [Acompanhamento do investidor](RF-Acompanhamento-do-Investidor) (RF-INV-01–13, RF-INV-17, RF-INV-18), [Contas e planos](RF-Contas-e-Planos) (RF-CON-10), [RNF](Requisitos-Não-Funcionais) (RNF-26), [Decisões](Questões-em-Aberto-e-Decisões) (D-14, D-28, D-34) |
| **Depends on** | [SPEC-015](SPEC-015-Manual-Legal-Analysis), [SPEC-016](SPEC-016-Acquisition-Journey), [SPEC-017](SPEC-017-Journey-Documents-Photos), [SPEC-018](SPEC-018-Journey-Costs-Contributions), [SPEC-019](SPEC-019-Average-Phase-Durations) |
| **Required by** | [SPEC-022](SPEC-022-Investor-Holdings) |
| **Milestone** | M7 |

# Description

The investor portal is where the investor follows each of their purchases without having to ask the advisor's team: the journey list, the phase timeline, the messages sent at each phase advance, the documents and photos, the legal analysis behind the purchase, and a financial panel that reads like an investment platform. The advisor sees the same panels for the journeys their office conducts.

The constraint that shaped this spec is that **the portal computes nothing of its own.** Every figure it shows — elapsed days, average durations, on-time/late status, planned and real costs, contributions, projected and realized profit — is owned by another spec (SPEC-016, SPEC-018, SPEC-019). The portal is a read-only projection of those figures. If the investor's panel, the advisor's panel and the holdings (SPEC-022) ever disagree, the bug is in the portal, never in the data. This is why the advisor's view (RF-INV-17) is the same panel rather than a separate report.

The second constraint is visibility. An investor can have journeys with several offices and their own self-advised journeys, and a relationship with an office can end. The portal must show the investor everything that is theirs (RNF-18) and nothing from one office to another office (RNF-16), and after a relationship ends it must keep showing the closed journeys read-only while hiding the ones still in progress (D-28).

# Business rules

## Visibility and access

| ID | Rule |
|---|---|
| BR-021-01 | The investor's journey list contains every journey in which the user is the investor: those conducted by any office the investor is linked to, the investor's own self-advised journeys, and the closed journeys kept after a relationship ended (BR-021-04). It contains no other journey (RF-INV-01, RNF-18). |
| BR-021-02 | The investor can view but never change any journey data shown in the portal. Every write attempt by the investor on a journey conducted by an office is rejected by the server, not only hidden in the interface (D-14, RNF-12). |
| BR-021-03 | Members of the conducting office see the same panels as the investor — list entry, timeline, current phase, messages, documents and photos, legal analysis and financial panel — for the journeys their office conducts, and only for those. A member of another office linked to the same investor sees none of that office's journeys (RF-INV-17, RF-CON-08, RNF-16). |
| BR-021-04 | When the relationship between an investor and an office ends, the investor keeps read-only access to that office's journeys that were already **closed** at the moment the relationship ended, including timeline, messages, documents, photos, legal analysis and final statement. Journeys of that office that were **in progress** at that moment disappear from the investor's portal and stay hidden even if they close later (RF-INV-18, RF-CON-10, D-28). |
| BR-021-05 | A self-advised investor sees their own journeys in the same portal; for those journeys the investor is also the conductor and edits them through the journey screens (SPEC-016), not through the portal panels (RF-INV-01). |
| BR-021-06 | Access is evaluated on every request against the current state of links and office membership: a removed office member or an investor whose relationship just ended loses access on the next request, with no cached view still served (RNF-29). |

## Journey list and timeline

| ID | Rule |
|---|---|
| BR-021-07 | Each list entry shows the property (title and address), the conductor (office name, or "self-advised"), the current phase as "phase X of Y", and the deadline status (RF-INV-01). |
| BR-021-08 | "Phase X of Y" is the position defined by SPEC-016 (BR-016-22); the portal does not define or compute its own. When Regularizar and Desocupar are in progress at the same time, both are named. A closed journey shows "closed" with its result instead (RF-INV-01, D-12, D-31). |
| BR-021-09 | Deadline status is one of: "on time", "late" (both only when the conductor has an average duration for the phase, SPEC-019), or no status with the elapsed days only. The status shown is the one SPEC-019 computes; the portal never derives its own (RF-INV-01, RF-JOR-12). |
| BR-021-10 | The timeline lists the five standard phases in order, each with its state (pending, in progress, completed, skipped). Completed phases show start date, completion date and real duration; in-progress phases show start date and elapsed days; skipped phases are labelled "skipped", with the conductor's justification when one was given (RF-INV-02, RF-JOR-04). |
| BR-021-11 | When the conductor has an average duration for a phase (SPEC-019), the timeline shows it on that phase. The forecast completion date is shown only for phases in progress, as computed by SPEC-019; pending phases show the average duration but no date (RF-INV-02). |
| BR-021-12 | When Desocupar runs in parallel with Regularizar, the timeline shows the two phases as concurrent rather than one after the other (RF-INV-02, D-31). |
| BR-021-13 | The current phase is highlighted with its elapsed days. When an average duration exists, it also shows "day N of M expected" and the forecast completion date. N is the same elapsed-days value SPEC-019 uses for the on-time/late status, so the phase is shown late exactly when N > M. Without an average, only elapsed days are shown. When two phases run in parallel, both are highlighted (RF-INV-03, RF-JOR-12). |
| BR-021-14 | All dates and day counts use Brasília calendar dates and the Brazilian date format (RNF-09, RNF-10). |

## Messages, documents and legal analysis

| ID | Rule |
|---|---|
| BR-021-15 | Every time a phase enters "in progress", the platform appends a JourneyMessage explaining what happens in that phase (standard text per phase) and, when the conductor has an average duration at that moment, the expected duration. A completion that starts two phases together appends one message per phase; both are carried by the single phase-advance event of SPEC-016 (SPEC-016, BR-016-29). Concluding the last applicable phase appends a message stating the journey is closed. The message content is fixed when it is created and is not rewritten when averages later change (RF-INV-04). |
| BR-021-16 | The observation the conductor writes when concluding a phase (RF-JOR-09) appears as its own message, attributed to the conductor, at the moment it was written (RF-INV-04). |
| BR-021-17 | Messages are listed in chronological order, oldest first, each with date and time in Brasília time (RF-INV-04, RNF-10). |
| BR-021-18 | Documents and photos are listed grouped by phase, each with category, description and date, and can be viewed and downloaded by the investor and the conducting office only. Access rules are those of SPEC-017 (RF-INV-05, RNF-14). |
| BR-021-19 | The portal shows the legal analysis registered by the journey's conductor for the journey's property — conclusion, risks, observations, attachments and revision date (SPEC-015, BR-015-10). A conductor has at most one analysis per property (SPEC-015, BR-015-05), so the one shown is its current revision. An analysis registered by any other office for the same property is never shown. If none exists, the portal says so (RF-INV-06, RF-ANA-02, RNF-16). |

## Financial panel — investment goal

| ID | Rule |
|---|---|
| BR-021-20 | A journey's goal (investment or residential) is the goal of the simulation attached as its plan (SPEC-016). The investment panel applies to investment journeys and the residential panel (BR-021-28) to residential ones (RF-INV-07, RF-INV-13). |
| BR-021-21 | The panel shows the projected profit of the planned scenario before and after capital-gains tax, with total return and monthly return. Monthly return is shown as the compound rate, with the simple average beside it (RF-INV-07, D-34). |
| BR-021-22 | The capital composition shows these lines, each with its value and whether it is real or still forecast: Arrematação (bid amount plus auctioneer commission), ITBI e registro (ITBI plus deed and registration), Desocupação, Reforma, Honorários e débitos (fees plus debts), and Manutenção (only when its planned or real value is not zero). For financed journeys it also shows the financed amount as a deduction and the installments paid until sale. The lines add up exactly to the total shown, which equals the invested capital SPEC-018 computes (RF-INV-08). |
| BR-021-23 | The panel shows the amount already contributed and the amount still to contribute, as computed by SPEC-018. When the investor has contributed more than the current total, "still to contribute" is shown as zero and the excess is shown separately; it is never negative (RF-INV-09). |
| BR-021-24 | The reason for the remaining contribution allocates the contributions to the composition lines in the order of BR-021-22 and names each line, or part of a line, not yet covered, with its amount (for example, "R$ 18.000 of Reforma") (RF-INV-09). |
| BR-021-25 | The panel shows the three sale scenarios (accelerated, planned, extended), each with sale price, time to sale, profit and monthly return, recalculated by SPEC-018 with real costs where registered and forecast costs elsewhere (RF-INV-10, RF-CAL-11). |
| BR-021-26 | Each scenario's compound monthly return is shown next to the CDI monthly equivalent rate in force, using the same comparison as the calculator (SPEC-014) (RF-INV-11, D-36). |
| BR-021-27 | When a closed investment journey is viewed, the panel shows the final statement figures from SPEC-018 (total contributed, costs by category, sale price, realized profit, total and monthly return) instead of projections and scenarios. A journey closed as "lance não vencedor" shows its result and the contributions and costs registered, with no projections (RF-INV-07, RF-JOR-10, RF-JOR-19). |

## Financial panel — residential goal and common rules

| ID | Rule |
|---|---|
| BR-021-28 | The residential panel shows the planned total acquisition cost (from the plan), the current total acquisition cost (real where registered, forecast elsewhere, as computed by SPEC-018), the capital composition (BR-021-22 lines, without Manutenção and without financing lines), the amount contributed and the amount still to contribute with its reason (BR-021-23, BR-021-24). It shows no sale scenarios, no profit and no CDI comparison (RF-INV-13). |
| BR-021-29 | A closed residential journey shows the closing summary from SPEC-018: total acquisition cost and key handover date (RF-INV-13, RF-JOR-20). |
| BR-021-30 | Panel figures reflect every cost and contribution registered up to the moment the panel is loaded. There is no manual recalculation step and no batch delay (RF-INV-12). |
| BR-021-31 | Every projected figure (projected profit, scenarios, returns, forecast costs) is labelled as an estimate, not a promise of result or an investment recommendation. Realized figures of a closed journey are not labelled as estimates (RNF-26). |
| BR-021-32 | Monetary values are shown in reais (R$) in Brazilian format (RNF-09). |

# Acceptance Criteria

- [ ] An investor linked to Office A and Office B, with one self-advised journey, sees all three journeys in one list, each labelled with its conductor.
- [ ] A member of Office A opening the same investor sees only Office A's journeys; requesting an Office B journey by its identifier returns no data.
- [ ] An investor sending any write request (phase change, checklist, document upload, cost) to an office-conducted journey is refused by the server.
- [ ] A journey with Desocupar and Reformar skipped and Regularizar in progress shows "phase 2 of 3", and the timeline shows the two skipped phases labelled "skipped" with the justification when one was given.
- [ ] A journey with Regularizar and Desocupar in progress at the same time shows both phases highlighted and drawn as concurrent in the timeline.
- [ ] For a conductor with fewer than 5 closed journeys, no average duration, forecast date or on-time/late status appears anywhere in the portal; only elapsed days are shown.
- [ ] For a conductor with an average of 45 days for a phase, the current phase shows "day N of 45 expected"; the phase shows "late" exactly when N > 45, never "day 46 of 45" with "on time".
- [ ] Elapsed days roll over at midnight Brasília time, not UTC: at 22:00 Brasília time (01:00 UTC of the next day) the count has not advanced; it advances at 00:00 Brasília time.
- [ ] Advancing a phase creates one message with the standard explanation of the new phase; completing Arremate when Desocupar also starts creates one message for Regularizar and one for Desocupar.
- [ ] A message created when the average was 45 days still says 45 days after the average changes to 50.
- [ ] Documents appear grouped by phase and download only for the investor and the conducting office members.
- [ ] When two offices registered analyses of the same property, each office's investor sees only the analysis of the office conducting their journey.
- [ ] With the PRD example (bid R$ 48.500, ITBI and registration R$ 3.900, eviction R$ 2.000, renovation R$ 18.000, fees and debts R$ 11.600), the composition total is R$ 84.000 and the planned scenario shows R$ 34.750 profit before tax, 41,4% total, 3,5% compound and 4,1% simple monthly return.
- [ ] With R$ 66.000 contributed against that R$ 84.000, the panel shows R$ 18.000 still to contribute, and the reason names the composition lines not covered in order, with amounts that add up to R$ 18.000.
- [ ] Registering a real Reforma cost of R$ 20.000 changes the Reforma line to "real", the total and every scenario on the next page load, with no other action.
- [ ] Contributions above the current total show "still to contribute: R$ 0" and the excess separately; no negative value appears.
- [ ] A financed investment journey's composition lines (including the financed deduction and installments) add up exactly to the invested capital SPEC-018 computes.
- [ ] A residential journey shows planned and current total acquisition cost, composition, contributed and remaining, and no scenario, profit or CDI comparison.
- [ ] A closed investment journey shows the final statement figures and no scenarios; a journey closed as "lance não vencedor" shows that result and no projection.
- [ ] Every projected figure carries the estimate notice; final statement figures do not.
- [ ] The figures in the investor's panel and in the conducting office member's panel for the same journey are identical.
- [ ] After Office A ends the relationship, the investor still opens Office A's journey that was closed before, with documents and final statement, read-only; Office A's journey that was in progress no longer appears, and still does not appear after Office A closes it.
- [ ] A member removed from Office A cannot open any Office A journey panel on the next request.

# Out of Scope

- Holdings across all journeys (*carteira*) — SPEC-022.
- Journey conduction: phases, checklists, skipping, closing (SPEC-016); document upload and storage (SPEC-017); recording costs and contributions and computing projections and final statements (SPEC-018); average durations and on-time/late status (SPEC-019).
- Sending notifications about phase advances, delays, documents and closure — SPEC-008 (email), SPEC-023 (in-app), SPEC-025 (WhatsApp). This spec only shows the messages inside the journey.
- The investor viewing the investment profiles the advisor created (RF-PER-04) — SPEC-013.
- Messages from the investor to the advisor (chat or replies) — not in the PRD.
- Exporting the panel as PDF or spreadsheet — not in the PRD.
- Rating the advisor after a journey closes (RF-POR-05) — SPEC-027.
- Response-time targets for panels (RNF-06) — SPEC-003.
- Document retention and removal after 5 years (RNF-24) — SPEC-010 and SPEC-017.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-021-01 | **The portal is a read-only projection of figures owned by SPEC-016/018/019; the advisor sees the same panel, not a separate one** (RF-INV-17). | Compute portal figures separately; give the advisor a dedicated report | Two computations of the same figure eventually disagree, and the investor would see a number the advisor cannot explain. One computation shown to both parties keeps every figure explainable and lets SPEC-022 sum the same values. |
| DL-021-02 | **"Phase X of Y" follows the rule owned by SPEC-016 (SPEC-016, BR-016-22, DL-016-13); the portal names both parallel phases.** | Define the position separately in the portal; show only the most advanced parallel phase | A second definition would let the investor list, the advisor dashboard and the holdings table show different positions for the same journey. Counting skipped phases (a fixed "of 5") makes a residential journey with Desocupar, Reformar and Vender skipped close at "phase 2 of 5", which reads as unfinished; SPEC-016's rule avoids that. Naming only one parallel phase hides that Desocupar is running. Y can change while a skip is still undoable (RF-JOR-04); that is accepted because it reflects the real plan. |
| DL-021-03 | **The day counter and the late status come from the same elapsed-days value (SPEC-019).** | Count the start date as day 1 independently | An independent "day 1" convention produces "day 46 of 45" while SPEC-019 still says "on time" (elapsed 45 is not greater than 45). Deriving both from one value makes them agree by construction. |
| DL-021-04 | **A forecast completion date is shown only for phases in progress.** | Chain averages to forecast every pending phase and the journey end | The PRD gives a forecast "when available" (RF-INV-02). Chaining averages compounds the error of each and, with parallel phases, needs a scheduling rule the PRD does not define. Showing the average on pending phases gives the investor the expectation without an invented date. |
| DL-021-05 | **Phase-advance messages are fixed at creation.** | Render messages live from current averages | Messages are a history of what the investor was told. Rewriting them when the average changes would make the record say something that was never sent by email (SPEC-008). |
| DL-021-06 | **Concluding the last applicable phase creates a "journey closed" message.** | Only phase starts create messages | Closing is the final advance and the investor receives a closure notification (PRD events table). Without a message, the journey's history would end on the last phase start with no explanation. |
| DL-021-07 | **The legal analysis shown is the conductor's current revision for that property (the one analysis SPEC-015 allows per conductor and property).** | The revision in force when the journey started; all revisions | The advisor may complete or correct the analysis after starting the journey; freezing the first revision would show the investor an outdated risk list. Showing every revision here adds noise the PRD does not ask for (the revision history is available as SPEC-015 defines). The revision date is shown so the investor knows when it was written. |
| DL-021-08 | **Composition grouping: auctioneer commission goes in Arrematação, deed and registration in ITBI e registro, fees and debts together, Manutenção only when non-zero, financed journeys add financing lines.** | Show the nine cost categories of RF-JOR-15 one by one; show only the five PRD lines | The PRD names five groups (RF-INV-08) but the total it implies (invested capital) also contains auctioneer commission, maintenance and, when financed, installments minus the financed amount. Showing only the five lines would make the lines not add up to the total. Showing all nine categories departs from the investor-facing grouping the PRD asked for. |
| DL-021-09 | **The reason for the remaining contribution allocates contributions to composition lines in order.** | List the cost lines still forecast; show only the total remaining | Listing forecast lines does not add up to the remaining amount when the investor pre-paid or real costs exceeded forecasts. Allocating in a fixed order is deterministic, always adds up, and produces the PRD's example wording ("falta R$ 18.000 da reforma"). |
| DL-021-10 | **Projected profit shows before- and after-tax values.** | Only before tax; only after tax | The calculator shows both (RF-CAL-07) and the tax rule is pending validation (Q-10). Showing one would hide either the tax effect or the fact that the after-tax figure depends on an unvalidated rule. SPEC-022 sums the before-tax value (SPEC-022, DL-022-01). |
| DL-021-11 | **The residential "real" acquisition cost is the current cost (real where registered, forecast elsewhere).** | Sum of real costs registered so far | Summing only real costs makes the "real" cost look low early in the journey and jump as costs are registered, and it would not match the composition total. The current cost becomes fully real at closure and equals the closing summary. |
| DL-021-12 | **Read-only access after a relationship ends covers only journeys already closed at that moment** (D-28). | Also show journeys that close later | D-28 says in-progress journeys "stay with the advisor". Re-exposing them when they close later would show the investor information recorded after the relationship ended, which neither D-28 nor RF-CON-10 grants. |
| DL-021-13 | **A closed investment journey shows the final statement instead of scenarios.** | Keep showing the three scenarios beside realized figures | Once the property is sold, the scenarios are hypothetical prices that no longer apply; keeping them labelled as estimates next to realized figures invites confusion about which profit is real. |
