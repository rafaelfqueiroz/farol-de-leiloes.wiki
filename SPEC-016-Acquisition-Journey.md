# SPEC-016 — Acquisition Journey: Phases, Checklists & Closing

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#16](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/16) |
| **PRD source** | [Jornada de aquisição](RF-Jornada-de-Aquisição) (RF-JOR-01–10, RF-JOR-13, RF-JOR-23, phase table, phase order, standard checklist), [Análise pré-arremate](RF-Análise-Pré-Arremate) (RF-RAD-08), [Calculadora](Calculadora-de-Viabilidade) (RF-CAL-10), [Decisões](Questões-em-Aberto-e-Decisões) (D-07, D-08, D-11–D-14, D-31, D-33, D-41, D-43, D-52, D-53) |
| **Depends on** | [SPEC-002](SPEC-002-Access-Control-Isolation), [SPEC-008](SPEC-008-Email-Notifications-Digest), [SPEC-011](SPEC-011-Offices-Members-Clients), [SPEC-012](SPEC-012-Plans-Subscriptions), [SPEC-013](SPEC-013-Investor-Profile-Radar), [SPEC-014](SPEC-014-Viability-Calculator), [SPEC-015](SPEC-015-Manual-Legal-Analysis) |
| **Required by** | [SPEC-017](SPEC-017-Journey-Documents-Photos), [SPEC-018](SPEC-018-Journey-Costs-Contributions), [SPEC-019](SPEC-019-Average-Phase-Durations), [SPEC-020](SPEC-020-Advisor-Journey-Dashboard), [SPEC-021](SPEC-021-Investor-Portal), [SPEC-023](SPEC-023-In-App-Notifications), [SPEC-027](SPEC-027-Advisor-Portfolio) |
| **Milestone** | M5 |

# Description

The acquisition journey is the backbone of the F2 phase: it takes one property bought for one investor from the bid through to the sale or the handing over of the keys. It is conducted either by an *escritório* (advisor office) on behalf of a client, or by a self-advised investor (*investidor autoassessorado*) for themselves. Everything else in F2 (documents, actual costs, average durations, the advisor dashboard, the investor portal) hangs off the journey and the phase states defined here.

The shaping constraint is that **the journey is a single standard process, not a configurable workflow** (D-11, RE-03). Advisors cannot add, rename or reorder phases or checklist items; their only freedom is to skip the three optional phases (D-12). That rigidity is deliberate: it is what makes phase durations comparable across journeys (SPEC-019) and what lets the investor read any journey the same way. The one deviation from a straight line is that *Desocupar* (vacating the property) may run in parallel with *Regularizar* (getting the *matrícula* — the property's registry record — into the buyer's name), and *Reformar* waits for both (D-31). This spec therefore models phase order as a small prerequisite graph rather than a sequence, and the rest of the state machine (automatic starts, skipping, restoring a skipped phase, closing) is derived from that graph.

The second constraint is commercial: the number of journeys **in progress** is the unit the office plan is sold by (D-08), and a self-advised investor may have at most 3 (D-07). The limit is checked when a journey starts, must hold under concurrent starts by several office members, and is released only when a journey closes — because its last applicable phase completed, because the bid was lost (D-13), or because the conductor cancelled it (D-41).

Terms used throughout: the **conductor** is the office or the self-advised investor that conducts a journey; the **investor** is the person the property is bought for (for a self-advised journey, conductor and investor are the same person); the **plan** is the viability simulation attached at start.

# Business rules

## Conductor and access

| ID | Rule |
|---|---|
| BR-016-01 | Every journey has exactly one conductor — an office or a self-advised investor — fixed when the journey starts. A journey is never transferred to another conductor (RF-JOR-01, D-14, RF-CON-17). |
| BR-016-02 | For an office journey, every current member of the office can perform every journey action; there is no assignment of journeys to individual members (D-09, RF-CON-12). For a self-advised journey, only that investor can. |
| BR-016-03 | Only the conductor changes a journey (D-14). Every write is authorized on the server against the conductor at the time of the request; a member removed from the office loses write access immediately (SPEC-002). The journey's investor has read access only, as defined in SPEC-021. |
| BR-016-04 | When an office ends its link with a client, the client's in-progress journeys stay with the office: they are not closed, cancelled or transferred, the office can keep conducting them, and they keep counting toward the office's limit (RF-CON-10, D-28). |

## Starting a journey

| ID | Rule |
|---|---|
| BR-016-05 | A journey is started either from a Radar opportunity, for the client who owns the matching investor profile (RF-RAD-08, SPEC-013), or from any property in search, for a client the conductor chooses (RF-JOR-01). A self-advised investor always starts journeys for themselves. |
| BR-016-06 | The property must be a Caixa property that is available in search at the moment of start (RF-BUS-01). The journey stores a snapshot of the property's identifying data at start — Caixa code, address, property type, appraisal value, minimum price, sale modality — so that the property later becoming unavailable or being removed from the catalog does not alter the journey. |
| BR-016-07 | For an office journey, the client must be an investor currently linked to the office (SPEC-011). A client whose link has ended cannot get a new journey. |
| BR-016-08 | Starting a journey requires attaching exactly one saved viability simulation of the same property (RF-JOR-02, RF-CAL-10). When the conductor has none, the start flow opens the calculator pre-filled with the property (RF-BUS-11, SPEC-014) and returns to the start flow once the simulation is saved. |
| BR-016-09 | The attached simulation becomes the journey's **plan** as a frozen copy: editing or deleting the saved simulation afterwards does not change the plan, and the plan cannot be replaced once the journey has started (RF-CAL-10). |
| BR-016-10 | The journey's objective — residential or investment (D-05) — is the plan's objective and cannot change. |
| BR-016-11 | A registered legal analysis is not required to start. When the conductor has a registered analysis of the property (SPEC-015), it is associated with the journey and shown with it (RF-ANA-02). |
| BR-016-12 | A journey can start only while the conductor's number of journeys in progress is below its limit: 3 for a self-advised investor (D-07, RF-CON-11); for an office, the limit of its current plan as defined in SPEC-012 (D-08, RF-CON-13) (RF-JOR-05). |
| BR-016-13 | For an office, the count includes every in-progress journey of the office, across all clients and all members, including journeys of clients whose link has ended. For a self-advised investor, the count includes only the journeys they conduct themselves, never journeys conducted for them by an office (RF-JOR-05). |
| BR-016-14 | The limit holds under concurrency: simultaneous start requests can never leave the conductor above its limit. |
| BR-016-15 | A lower limit (plan change or cancellation) never closes, pauses or blocks journeys already in progress; it only blocks new starts until the count is below the new limit (RF-CON-13). |
| BR-016-16 | A start refused by the limit states the limit, the current number of journeys in progress, and that a slot is freed when a journey closes or the plan changes. |
| BR-016-17 | A conductor cannot have two in-progress journeys for the same investor and the same property. |

## Phases and order

| ID | Rule |
|---|---|
| BR-016-18 | Every journey has exactly five phases, in this order: 1 *Arremate* (winning the bid and paying), 2 *Regularizar*, 3 *Desocupar*, 4 *Reformar* (renovation), 5 *Vender* (sale). Phases cannot be added, removed, renamed or reordered (RF-JOR-03, D-11, RE-03). |
| BR-016-19 | Each phase is in exactly one state: pending, in progress, completed or skipped (RF-JOR-06). |
| BR-016-20 | Phase prerequisites (D-31): Arremate — none, it starts with the journey; Regularizar — Arremate completed; Desocupar — Arremate completed; Reformar — Regularizar completed and Desocupar completed or skipped; Vender — Regularizar completed, and Desocupar and Reformar each completed or skipped (RF-JOR-03). |
| BR-016-21 | A pending phase becomes in progress automatically as soon as all its prerequisites are met. Its start date is the completion date of the prerequisite that completed last. Completing Arremate therefore starts Regularizar and, unless skipped, Desocupar on the same date. |
| BR-016-22 | The journey's **current phases** are its in-progress phases (one, or two while Regularizar and Desocupar run in parallel). Wherever the journey's position is shown, it is "phase X of Y": Y is the number of the journey's phases that are not skipped, and X is the position of the current phase among the non-skipped phases, counted in the order of BR-016-18. When Regularizar and Desocupar are in progress at the same time, X is taken from the lower-numbered one (Regularizar) and the parallel phase is shown alongside it. Y changes if a skipped phase is restored (BR-016-32). Every spec that shows a position uses this rule and does not define its own (RF-JOR-06, D-12, D-31). |
| BR-016-23 | Each phase records a start date and, when completed, a completion date (RF-JOR-07). Dates are calendar dates in Brasília time (RNF-10). Each defaults to the current Brasília date when the event happens. |
| BR-016-24 | The conductor may correct a phase's start or completion date to an earlier date, subject to: no date after the current Brasília date; completion not before start; start not before the journey's start date nor before the completion date of any of its completed prerequisites. A correction that would break one of these constraints for any phase is refused, naming the phase and date in conflict (RF-JOR-07). |
| BR-016-25 | Each phase has a standard investor-facing description, used in the phase-advance message (SPEC-021) and notification (SPEC-008): Arremate — "Lance e pagamento, com checklist."; Regularizar — "ITBI, escritura e registro, até a matrícula estar no nome do comprador."; Desocupar — "Negociação com o ocupante, saída amigável ou imissão na posse, e entrega das chaves."; Reformar — "Checklist por etapa da obra, custo real e fotos."; Vender — "Preço, anúncio, visitas, aprovação do financiamento do comprador na Caixa e extrato final com o lucro." |

## Completing a phase

| ID | Rule |
|---|---|
| BR-016-26 | The conductor completes an in-progress phase, optionally adding an observation for the investor (RF-JOR-09). Completion does not require every checklist item to be checked. |
| BR-016-27 | Before completing, the conductor sees how many checklist items are unchecked and which phases will start as a result; any optional phase about to start can be skipped in the same action, in which case it is skipped instead of started (RF-JOR-04, RF-JOR-09). The same confirmation, and the one for skipping a phase, lists the still-open cost categories related to the phase and lets the conductor mark them settled in the same action (SPEC-018, BR-018-33, D-42). |
| BR-016-28 | Completion is final: a completed phase cannot be reopened. Only its dates can be corrected (BR-016-24). |
| BR-016-29 | Each completion that starts one or more phases produces exactly one phase-advance event carrying the phase(s) started, their standard descriptions (BR-016-25) and the conductor's observation. Delivery is defined in SPEC-008 and SPEC-023; the forecast it may carry comes from SPEC-019 (RF-JOR-09). |

## Skipping optional phases

| ID | Rule |
|---|---|
| BR-016-30 | Only Desocupar, Reformar and Vender can be skipped. Arremate and Regularizar can never be skipped (RF-JOR-04, D-12). |
| BR-016-31 | Only a pending phase can be skipped; the conductor may add a justification. The skip is recorded with its date (RF-JOR-04). |
| BR-016-32 | A skipped phase can be restored while no phase that has it as a prerequisite has started and the journey is not closed. A restored phase returns to pending and, if its prerequisites are already met, starts immediately with the restore date as its start date (RF-JOR-04). |

## Arremate and the bid result

| ID | Rule |
|---|---|
| BR-016-33 | While Arremate is in progress, the conductor records the bid result — won or lost — with its date, and may change it while Arremate is still in progress (RF-JOR-10). |
| BR-016-34 | Arremate can be completed only when the recorded bid result is won (completion means winning bid and payment done). |
| BR-016-35 | Recording a lost bid immediately closes the journey with the outcome **lost bid** ("lance não vencedor"). Arremate is marked completed with the bid result lost and the result date as completion date; phases 2–5 stay pending and are shown as not reached (RF-JOR-10, D-13). |

## Checklists

| ID | Rule |
|---|---|
| BR-016-36 | At start, each phase receives the standard checklist (D-33): **Arremate** — Checklist do lance; Pagamento ou assinatura do financiamento; Comprovantes. **Regularizar** — ITBI pago; Escritura; Registro em cartório; Matrícula no nome do comprador. **Desocupar** — Contato com o ocupante; Negociação; Acordo de saída amigável ou imissão na posse; Entrega das chaves. **Reformar** — Fachada e cobertura; Elétrica; Hidráulica; Pintura; Equipe; Custo real por etapa; Fotos. **Vender** — Preço de venda; Anúncio; Visitas; Aprovação do financiamento do comprador na Caixa; Recebimento; Extrato final. |
| BR-016-37 | Checklist items can be checked and unchecked only while their phase is in progress (RF-JOR-08). Items of pending, completed and skipped phases are read-only. |
| BR-016-38 | Checklist items cannot be added, removed or renamed by anyone using the platform (RE-03). Items are guidance, not gates (BR-016-26). |
| BR-016-39 | The standard checklist is versioned. A revision (expected when Efetive's mapped process arrives, PR-04) applies only to journeys started after it; existing journeys keep the items they started with (D-33). |

## Closing

| ID | Rule |
|---|---|
| BR-016-40 | A journey closes with the outcome **completed** when Arremate is completed with a won bid and every other phase is completed or skipped, except as BR-016-55 provides for an investment journey with Vender skipped. The closing date is the completion date of the last phase completed. |
| BR-016-41 | Closing with the outcome completed or "encerrada sem venda" triggers the final statement or residential summary (SPEC-018) and the journey-closed event (SPEC-008). |
| BR-016-42 | A closed journey, whatever its outcome (completed, lost bid or cancelled), is read-only for everyone, and no longer counts toward the conductor's limit (BR-016-12). |
| BR-016-55 | An investment journey (D-05) whose Vender is skipped closes, once every other phase is completed or skipped, with the outcome **"encerrada sem venda"** (ended without sale) instead of completed: the closing date is the completion date of the last phase completed and the slot is released as for any closing. Its statement shows costs and no realized profit (SPEC-018, BR-018-25), and it is excluded from realized-return figures in holdings and the portfolio (SPEC-022, SPEC-027) (D-43). It remains a closed journey for phase averages and the 5-journey threshold (SPEC-019). A residential journey with Vender skipped closes as completed. |

## Cancelling

| ID | Rule |
|---|---|
| BR-016-47 | The conductor can cancel a journey that is in progress, at any moment after it starts and whatever the state of its phases — before the bid result is recorded, or after the bid was won (D-41). Any current member of an office can cancel its journeys (BR-016-02); for a self-advised journey, only that investor. The journey's investor, members of other offices and everyone else cannot. A closed journey, whatever its outcome, cannot be cancelled, and an office that is read-only after a lapsed plan cannot cancel or otherwise change its journeys (SPEC-012, BR-012-28; D-47, RF-JOR-23). |
| BR-016-48 | A reason is required: non-blank text written by the conductor. A cancellation without a reason is refused. Before confirming, the conductor is told that the reason will be shown to the investor and that cancelling is final (D-41). |
| BR-016-49 | Cancelling closes the journey with the outcome **cancelled** ("cancelada"), with the current Brasília date as the closing date (D-41). Phases keep the state and dates they had: completed and skipped phases stay as they were; a phase that was in progress — one, or two when Regularizar and Desocupar run in parallel — is shown as "interrompida" (interrupted), without a completion date; pending phases are shown as not reached. Cancelling starts no phase and produces no phase-advance event. |
| BR-016-50 | The slot is released in the same operation that closes the journey, atomically, as for any other closing (BR-016-14, BR-016-42). Two simultaneous requests that close the same journey — two cancellations, or a cancellation and the completion of the last phase — produce exactly one closing and release exactly one slot (D-41). |
| BR-016-51 | A cancelled journey is read-only like any closed journey (BR-016-42): it cannot be reopened, its reason cannot be edited, and its documents, costs and checklists cannot change (SPEC-017, SPEC-018). Its documents follow the retention of closed journeys, counted from the cancellation date (SPEC-010, D-41, D-38). |
| BR-016-52 | The cancellation is recorded in the history with the reason, the author and the phase(s) that were in progress (BR-016-43). It produces the journey-closed event for the investor, carrying the outcome "cancelada" and the reason (SPEC-008, SPEC-023, D-41). It does not produce the final statement or residential summary (SPEC-018, BR-016-41). |
| BR-016-53 | A cancelled journey is excluded from phase averages and from the 5-journey threshold (SPEC-019), from realized figures in holdings (SPEC-022) and from the advisor portfolio (SPEC-027), exactly as a lost-bid journey is, and it leaves the in-progress list of the dashboard (SPEC-020) (D-41, D-52). |

## Records about removed people

| ID | Rule |
|---|---|
| BR-016-54 | When a person who acted on a journey is removed from the office, leaves it, or deletes their account, their name in the journey's history is replaced by the neutral label "usuário removido" followed by a number. The number is assigned at the moment of removal, is unique among the removed people of that journey and never changes, so actions by the same removed person stay distinguishable from actions by another. The actions, dates and values of the entries are not altered, and the journey itself is kept for the retention period (SPEC-010, BR-010-28; D-53, D-38, RNF-15). Pending legal confirmation (Q-21). |

## Change history

| ID | Rule |
|---|---|
| BR-016-43 | Every change to a journey is appended to its history with the date and time, the author (the user and, for an office journey, the office), the action, and the previous and new values (RF-JOR-13, RNF-15). Actions include: start, plan attached, bid result recorded or changed, phase started, completed, skipped or restored, date corrected, checklist item checked or unchecked, journey closed or cancelled (with the reason) — plus the document, cost and contribution changes defined in SPEC-017 and SPEC-018. |
| BR-016-44 | Automatic phase starts and automatic closing are recorded as caused by the action that triggered them, with that action's author. |
| BR-016-45 | The history is append-only: no one, including platform administrators, can edit or delete an entry (RF-JOR-13). The only thing that changes over time is how an author is displayed, as defined in BR-016-54. |
| BR-016-46 | The history is visible to the conductor. It is not shown to the investor, who sees the journey's messages instead (SPEC-021). |

# Acceptance Criteria

- [ ] Starting a journey from a Radar opportunity pre-selects the client who owns the matching profile, requires a simulation of that property, and creates a journey with Arremate in progress and the start date set to the current Brasília date.
- [ ] Starting from a search property lets an office member pick one of the office's linked clients; a self-advised investor is never offered a client choice.
- [ ] A start request naming a client not linked to the office (never linked, or link ended) is refused by the server even when sent directly to the API.
- [ ] With no saved simulation for the property, the start flow opens the calculator pre-filled with that property and resumes the start once the simulation is saved.
- [ ] Editing or deleting the saved simulation after the journey started leaves the journey's plan unchanged.
- [ ] A property no longer available in search cannot be used to start a journey; an existing journey whose property later becomes unavailable or is removed from the catalog still shows its property snapshot.
- [ ] An office whose plan allows 5 journeys and has 5 in progress cannot start a sixth; the refusal names the limit and the count. After one of the five closes — including by a lost bid or by cancellation — the start succeeds.
- [ ] Two members of an office with one free slot starting a journey at the same moment result in exactly one new journey.
- [ ] A self-advised investor with 3 self-conducted journeys in progress, who also has 2 journeys conducted for them by an office, cannot start a fourth own journey; the office's journeys for them neither count nor are blocked.
- [ ] Changing an office plan to a limit below its current count leaves all in-progress journeys working normally and blocks only new starts.
- [ ] A second in-progress journey for the same investor and property by the same conductor is refused; a different office starting a journey for the same investor and property succeeds, and neither office can see the other's journey.
- [ ] Recording a won bid and completing Arremate starts Regularizar and Desocupar with the same start date; if Desocupar was skipped, only Regularizar starts.
- [ ] Completing Regularizar while Desocupar is still in progress does not start Reformar; completing Desocupar later starts Reformar with Desocupar's completion date.
- [ ] A journey with Desocupar and Reformar skipped starts Vender on Regularizar's completion date and closes when Vender completes; skipped phases remain visible as skipped.
- [ ] A residential journey with Desocupar, Reformar and Vender all skipped closes with the outcome completed on Regularizar's completion date; the same skips on an investment journey close it as "encerrada sem venda" on that date, free the slot, and the journey is read-only afterwards (D-43).
- [ ] Trying to skip Arremate or Regularizar, or to skip a phase that is in progress or completed, is refused.
- [ ] The confirmation before completing a phase shows the number of unchecked items and the phases that will start, and skipping one of those optional phases there leaves it skipped rather than started.
- [ ] Restoring a skipped Desocupar while Regularizar is in progress starts Desocupar with the restore date; restoring it after Reformar has started is refused.
- [ ] Completing Arremate with no bid result, or with a lost result, is refused.
- [ ] Recording a lost bid closes the journey with the outcome "lance não vencedor", shows phases 2–5 as not reached, frees a slot, and every later write to that journey is refused.
- [ ] A completion recorded at 23:30 Brasília time on 10 March is stored and shown as 10 March, not 11 March.
- [ ] Correcting a completion date to a future date, to a date before the phase's start, or (for Arremate) to a date after Regularizar's start date is refused with a message naming the conflicting phase.
- [ ] Checklist items can be toggled only on in-progress phases; toggle attempts on pending, completed or skipped phases are refused.
- [ ] A journey started after a checklist revision receives the revised items; journeys started before keep their original items unchanged.
- [ ] Completing a phase with unchecked checklist items is accepted after the confirmation.
- [ ] Completing Arremate produces one phase-advance event naming both Regularizar and Desocupar, with the conductor's observation.
- [ ] The position reads "phase 2 of 3" for a journey with Desocupar and Reformar skipped and Regularizar in progress; "phase 2 of 5" with Desocupar shown alongside when Regularizar and Desocupar run in parallel and nothing is skipped; and "phase 3 of 3" for Vender on that same journey with Desocupar and Reformar skipped. A journey with only Vender skipped is "phase 4 of 4" in Reformar, never "of 5".
- [ ] The history lists every action with its author and time, including automatic starts attributed to the triggering completion; after a member who wrote entries is removed from the office, their entries show "usuário removido 1" instead of the name, and a second removed member's entries show "usuário removido 2"; the same label is used for all of one person's entries and does not change later.
- [ ] No API path allows editing or deleting a history entry; the investor of the journey cannot read the history.
- [ ] When an investor deletes their account, the history of their self-advised journeys and of journeys conducted for them shows "usuário removido" with a stable number wherever their name appeared, and the journeys remain.
- [ ] A member removed from the office gets an authorization error on the next write to any of the office's journeys.
- [ ] After an office ends its link with a client, the office can still advance that client's in-progress journey and it still counts toward the office's limit.
- [ ] Every write to a closed journey of any outcome — completed, lost bid or cancelled (phase, date, checklist, skip, bid result) — is refused.
- [ ] Cancelling an in-progress journey with a reason closes it with the outcome "cancelada" and the current Brasília date, frees its slot (a start refused before now succeeds), and every later write is refused.
- [ ] Cancelling without a reason, or with a blank reason, is refused; the confirmation tells the conductor that the investor will see the reason.
- [ ] A cancellation can be made while Arremate is in progress with no bid result recorded, and after a won bid while Regularizar is in progress.
- [ ] Cancelling a journey with Regularizar and Desocupar in progress at the same time closes it once, shows both phases as "interrompida" with no completion date, shows later phases as not reached, and releases exactly one slot.
- [ ] Two cancel requests sent at the same moment for the same journey result in one closing and one slot released; a cancellation racing the completion of the last phase results in exactly one outcome.
- [ ] The journey's investor, a member of another office, and a member removed from the office cannot cancel the journey, even by calling the API directly; a closed journey cannot be cancelled.
- [ ] The history shows the cancellation with its reason, author and the interrupted phase(s); the investor receives one journey-closed notification with the outcome "cancelada" and the reason, and no final statement is generated.
- [ ] A cancelled journey does not appear in the dashboard's in-progress list and does not count in phase averages, the 5-journey threshold, realized holdings figures or the advisor portfolio.

# Out of Scope

- Documents and photos attached to phases — [SPEC-017](SPEC-017-Journey-Documents-Photos).
- Actual costs, contributions, the sale record, recalculated projections and the final statement — [SPEC-018](SPEC-018-Journey-Costs-Contributions). The precondition that Vender needs a recorded sale before it can be completed is defined there.
- Average phase durations, "on time / late" status and forecast completion dates — [SPEC-019](SPEC-019-Average-Phase-Durations).
- The advisor's list of journeys and its filters — [SPEC-020](SPEC-020-Advisor-Journey-Dashboard).
- Everything the investor sees (timeline, messages, financial panels) — SPEC-021. Delivery of journey notifications — SPEC-008 and SPEC-023.
- The viability formulas and simulation storage — SPEC-014. Office membership, client links and the self-advised status — SPEC-011. Plan limits values — SPEC-012.
- Deleting a journey: journeys are never deleted by users; the only ways to end one are completion, a lost bid and cancellation (D-41, DL-016-12). Reopening or reversing a cancellation is not offered either.
- What the investor sees of a cancelled journey — SPEC-021. Excluding cancelled journeys from averages, holdings and the portfolio — SPEC-019, SPEC-022, SPEC-027.
- Retention of the journey and its records after an account is deleted, and the Q-21 legal confirmation of the anonymization — SPEC-010 (D-53).
- Custom phases, custom checklist items and per-office workflows — excluded by RE-03.
- Journeys for properties outside the Caixa catalog or entered manually in the calculator (RF-CAL-02) — RF-JOR-01 starts journeys only from Radar or search.
- Transferring a journey to another office or conductor.
- Replacing or editing the plan after start.
- Simulation limits per plan, which could affect the simulation required at start — TBD in PRD (Q-15, RF-CAL-13).

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-016-01 | **Phase order is a prerequisite graph: Desocupar depends only on Arremate; Reformar waits for Regularizar and Desocupar (completed or skipped); Vender waits for all earlier phases** (D-31). | Strict sequence 1→5; free order chosen by the conductor | A strict sequence forces vacating to wait for registration, which contradicts how negotiations really run (Solução) and inflates Desocupar durations. Free order breaks comparability of durations (SPEC-019) and contradicts RE-03. The graph is the smallest model that expresses D-31. |
| DL-016-02 | **Phases start automatically when their prerequisites are met**, dated with the prerequisite's completion date. | Conductor starts each phase manually; a "ready to start" state | A manual start needs a fifth state ("ready") that RF-JOR-06 does not have, and the time between "could start" and "was started" would silently disappear from durations. Automatic start keeps the four states and measures each phase from the moment it could begin. The cost — a phase the conductor forgot to skip starts on its own — is covered by offering the skip in the completion confirmation (BR-016-27). |
| DL-016-03 | **Only pending phases can be skipped; a skipped phase can be restored until a phase depending on it has started.** This is our reading of "pode ser desfeita enquanto a fase não começou" (RF-JOR-04). | Allow skipping an in-progress phase; allow restoring only before the journey reaches the phase | Skipping an in-progress phase would erase a started duration and any checklist progress. Restoring only before the phase is reached would stop an advisor who skipped Desocupar from restoring it when an occupant is discovered during Regularizar — exactly the case restoring exists for. Restoring after a dependent phase has started would break the order of D-31. **Spec-level interpretation, flagged for review.** |
| DL-016-04 | **Completing a phase does not require all checklist items to be checked.** | Block completion until every item is checked | Several items do not always apply (an *escritura* is required only in some cases; "Fachada e cobertura" may not be part of a given renovation). With no way to add or remove items (RE-03), mandatory items would force advisors to tick items that did not happen, making the checklist dishonest. **Spec-level.** |
| DL-016-05 | **Completion is final; only dates can be corrected.** | Allow reopening the last completed phase | Reopening must undo the automatic starts it caused, along with their checklist progress, documents and costs, and it changes durations already used by averages. The common mistake — updating the platform late — is covered by date correction; the mis-click is covered by the confirmation (BR-016-27). **Spec-level.** |
| DL-016-06 | **Dates default to today (Brasília) and can be corrected backwards, never forwards.** | Dates always automatic; dates freely editable | Automatic-only dates make every late update a wrong duration, and averages (SPEC-019) inherit the error. Free editing, including future dates, allows phases to be "completed" ahead of time. Backward correction with ordering constraints, recorded in the history, keeps durations accurate and auditable. **Spec-level.** |
| DL-016-07 | **The plan is mandatory, must be a simulation of the same property, is copied at start and cannot be replaced.** | Optional plan; any simulation; live link to the saved simulation; replaceable plan | Without a plan, SPEC-018 has no forecast to replace and the journey has no objective. A simulation of another property would project the wrong numbers. A live link would let a later edit, or the deletion of a simulation owned by one member, silently rewrite the investor's projection. Replacing the plan is not in the PRD. Mandatory follows RF-JOR-02; the rest is **spec-level**. |
| DL-016-08 | **The property must be available in search when the journey starts; its data is snapshotted.** | Allow any property ever imported | The journey begins before the bid (Solução: "Começa quando o assessor decide dar o lance"), when the property is by definition still listed, and RF-JOR-01 names search as the source. The snapshot protects journeys from the expected removal of sold properties from the catalog. Cost: an advisor who forgot to start the journey before the property left the listing cannot start it. **Spec-level, flagged for review.** |
| DL-016-09 | **A lost bid marks Arremate completed with the bid result "lost" and leaves phases 2–5 pending, under a journey closed with the outcome "lost bid".** | A fifth phase state ("ended, lost"); leave Arremate in progress inside a closed journey | RF-JOR-06 defines four states; the bid result and the journey outcome already carry the distinction. Leaving Arremate in progress would show an active phase on a closed journey. SPEC-019 excludes lost-bid journeys, so this Arremate never feeds averages. **Spec-level.** |
| DL-016-10 | **A self-advised investor's limit counts only journeys they conduct; an office's counts all its journeys, including those of clients whose link ended; enforcement is atomic.** | Count all journeys where the person is investor; release the slot when the link ends | D-07 limits the self-advised activity, not being a client — counting an office's journeys would let an advisor's work block the client's own. Releasing a slot when a link ends would let an office escape its plan limit by ending links while keeping the journeys (RF-CON-10). |
| DL-016-11 | **A closed journey — completed, lost bid or cancelled — is fully read-only.** | Allow corrections after closing | Closing generates the final statement (SPEC-018) and feeds averages (SPEC-019) and the portfolio (SPEC-027); post-closing edits would make those disagree with the journey. **Spec-level.** |
| DL-016-12 | **The conductor can cancel an in-progress journey, with a required reason. It closes with the outcome "cancelada", frees the slot atomically like any closing, becomes read-only, notifies the investor, and is excluded from averages, the 5-journey threshold, realized holdings figures and the portfolio** (D-41, D-52). | No cancel action, so an abandoned journey can only end as a fake lost bid (the earlier spec position); deleting the journey; optional reason; cancellation allowed only before the bid result is won; the investor can request cancellation | Without a cancel action, a journey dropped before the bid can only be closed as a lost bid, which is a false outcome, and a journey dropped after a won bid holds a paid slot until it is formally completed — the office pays for a dead journey. Deleting would destroy the history, documents and costs that retention (D-38) requires keeping. The reason is required because the investor is notified and otherwise sees a journey vanish unexplained. Limiting cancellation to before the bid would leave no way out of a won-bid journey the buyer abandons. Counting a cancelled journey in averages would add durations of phases that never finished and distort the figures the investor relies on; counting it in realized figures would add a purchase that never produced a sale. Cancelling only records what happened on the platform: it does not undo a purchase made at Caixa. Confirmed by the product owner (D-59). |
| DL-016-13 | **The position is "phase X of Y" with Y = the non-skipped phases and X = the current phase's position among them; with two phases in progress, X comes from the lower-numbered one (Regularizar).** | A fixed "of 5" with skipped phases counted; show the highest-numbered parallel phase; show "phases 2 and 3" | RF-INV-01 asks for "fase N de 5". A fixed "of 5" would mean a residential journey that skips Vender never reaches "5 of 5" and looks unfinished when it is about to close. Using the lower-numbered parallel phase never overstates progress, and the parallel phase is still shown next to it. SPEC-016 owns the rule so the investor list, the advisor dashboard and the holdings table cannot show different numbers for the same journey. **Spec-level.** |
| DL-016-14 | **The example renovation stages in the PRD (fachada e cobertura, elétrica, hidráulica, pintura) become fixed checklist items.** | Let the conductor define the stages per journey | RE-03 forbids customization beyond skipping phases, and D-33 says to use the reference items until Efetive's process arrives. Fixed items keep the checklist uniform; DL-016-04 covers stages that do not apply. **Spec-level, to be revisited with PR-04.** |
| DL-016-15 | **One in-progress journey per conductor, investor and property.** | Allow duplicates | A duplicate would take a second slot and split documents and costs between two records of the same purchase. A new journey after a lost bid or a cancellation (for example, for the 2nd auction) is still allowed, because the first one is closed. **Spec-level.** |
| DL-016-16 | **Cancelling keeps each phase as it was; in-progress phases are displayed as "interrompida", with no fifth state.** The reason is shown to the investor (D-41). | Mark in-progress phases completed or skipped; add a stored "cancelled" phase state; hide the reason from the investor | Marking an interrupted phase completed would feed a false duration to averages (SPEC-019) and a false end to the timeline; marking it skipped would pretend it was optional. A new stored state would break RF-JOR-06's four states, while the journey outcome already carries the distinction, as for a lost bid (DL-016-09). The investor is notified of the closing (D-41); a notification with no explanation invites a call to the advisor, and the conductor is warned before confirming that the reason is visible. **Spec-level.** |
| DL-016-17 | **A removed or departed person is shown in the history as "usuário removido" plus a number assigned at removal, unique within the journey and never reassigned.** The entries themselves are not edited (D-53, RNF-15). | Keep the name; one label for every removed person; a pseudonym per person across all journeys; delete the removed person's entries | Keeping the name conflicts with the erasure rights of RNF-15 for people no longer on the platform. One label for everyone would make "who did what" unreadable when two people left. A cross-journey pseudonym would let anyone with access to several journeys correlate one person — the same identification the replacement is meant to remove. Deleting entries would break the append-only audit trail (BR-016-45). Pending legal confirmation (Q-21). |
