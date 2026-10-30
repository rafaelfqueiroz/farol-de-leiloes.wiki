# SPEC-019 — Average Phase Durations

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#19](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/19) |
| **PRD source** | [Jornada de aquisição](RF-Jornada-de-Aquisição) (RF-JOR-11, RF-JOR-12), [Notificações](RF-Notificações) (event "Fase atrasada"), [Riscos](Premissas-Restrições-e-Riscos) (RI-02), [Decisões](Questões-em-Aberto-e-Decisões) (D-32, superseding D-19, D-41, D-43, D-52) |
| **Depends on** | [SPEC-016](SPEC-016-Acquisition-Journey) |
| **Required by** | [SPEC-020](SPEC-020-Advisor-Journey-Dashboard), [SPEC-021](SPEC-021-Investor-Portal), [SPEC-027](SPEC-027-Advisor-Portfolio) |
| **Milestone** | M6 |

# Description

The investor's recurring question is "is my purchase on time?". The platform answers it with the **average duration of each phase**, computed from the conductor's own history, and with an "on time / late" status and a forecast completion date for the phase in progress.

The shaping decision is D-32, which replaced an earlier platform-wide average (D-19): averages are **per conductor** — an *escritório* (advisor office), or a self-advised investor — and are **not shown at all until that conductor has 5 closed journeys**. A platform-wide average would compare a fast office in one city with a slow registry office in another and call one of them late; a per-conductor average with too few samples would call a journey late because of a single fast precedent. The cost is that a new office shows no averages for a while, and its investors see only elapsed time (RI-02); this spec keeps that state honest instead of filling it with a guess.

D-32 leaves three things open that this spec must settle, because SPEC-020, SPEC-021 and the public portfolio (SPEC-027) all display the same numbers: what counts as a **closed journey**, how **skipped phases** enter an average, and what a **lost bid** or a **cancellation** does to the count. The choices below are made conservatively — when in doubt, show no average rather than a weak one — and are logged for review.

# Business rules

## Scope and samples

| ID | Rule |
|---|---|
| BR-019-01 | Averages are computed per conductor: for an office, from all of the office's journeys — every member, every client, including clients whose link has ended and journeys conducted by members since removed; for a self-advised investor, only from the journeys they conducted themselves (RF-JOR-11, D-32). |
| BR-019-02 | A journey is always measured against its own conductor's averages. An investor with journeys from two offices sees each journey against its office's averages; a self-advised investor's journeys conducted for them by an office use the office's averages, not the investor's own (RF-JOR-11). |
| BR-019-03 | For this spec, a **closed journey** is a journey closed with the outcome **completed** (SPEC-016, BR-016-40) or **"encerrada sem venda"** (SPEC-016, BR-016-55; D-43). Journeys closed by a lost bid, and cancelled journeys (SPEC-016, BR-016-49), are excluded entirely: they neither count toward the threshold nor provide a sample to any phase — not even the phases they had completed (D-52, D-41). In-progress journeys never provide samples (RF-JOR-11). |
| BR-019-04 | A phase's duration is its completion date minus its start date, in calendar days, using the Brasília dates recorded on the journey, including corrections (SPEC-016, BR-016-23, BR-016-24). |
| BR-019-05 | The samples of a phase are its durations in the conductor's closed journeys where that phase was completed. A skipped phase provides no sample — it is not counted as zero days — and does not exclude the journey's other phases (RF-JOR-11). |
| BR-019-06 | Phases that ran in parallel (Regularizar and Desocupar) are measured independently, each on its own dates. |
| BR-019-07 | A phase's average is the arithmetic mean of its samples, rounded to the nearest whole day (halves round up), over the conductor's entire history with no time window. |

## When an average exists

| ID | Rule |
|---|---|
| BR-019-08 | No average of any phase exists for a conductor with fewer than 5 closed journeys (D-32). Until then, no average, status or forecast is shown anywhere and no average value is returned by the server to any client (RF-JOR-11). |
| BR-019-09 | Once the conductor has 5 or more closed journeys, a phase's average exists only if that phase has at least 5 samples. A phase with fewer samples shows no average (RF-JOR-11). |
| BR-019-10 | Averages are recalculated when one of the conductor's journeys closes; the new values apply at once to every in-progress journey of that conductor, including phases already running. |

## Status and forecast

| ID | Rule |
|---|---|
| BR-019-11 | The elapsed time of an in-progress phase is the current Brasília date minus its start date, in days (RF-JOR-12, RNF-10). |
| BR-019-12 | When the phase has an average: it is **on time** while elapsed ≤ average and **late** when elapsed > average; its forecast completion date is the start date plus the average (RF-JOR-12). |
| BR-019-13 | When the phase has no average, only the elapsed time is shown — no status and no forecast date (RF-JOR-12, RI-02). |
| BR-019-14 | A journey's deadline status is: **late** if any in-progress phase is late; **on time** if at least one in-progress phase has an average and none is late; **without average** otherwise. This is the status used by SPEC-020 and SPEC-021. |

## Late-phase event

| ID | Rule |
|---|---|
| BR-019-15 | Phase status is evaluated at least once per Brasília day and whenever the conductor's averages change. When an in-progress phase is found late for the first time, one "phase overdue" event is produced for it, addressed to the conductor and the investor (event table "Fase atrasada", "Phase overdue" in SPEC-008, BR-008-13); delivery follows SPEC-008 and SPEC-023. When conductor and investor are the same person, they receive it once. |
| BR-019-16 | The "phase overdue" event is produced at most once per phase of a journey, even if a later change of average makes the phase on time and then late again. No event exists for phases without an average. |

## Consistency and visibility

| ID | Rule |
|---|---|
| BR-019-17 | The averages, statuses and forecasts shown in the advisor dashboard (SPEC-020), the investor portal (SPEC-021) and the public portfolio (SPEC-027, RF-POR-02) come from one computation and are always identical for the same conductor and moment. |
| BR-019-19 | Phase status, forecast and the phase-overdue event exist only for in-progress journeys. When a journey closes by any outcome, including cancellation, its phases are no longer evaluated and an overdue event not yet produced is never produced (SPEC-016, BR-016-49; D-41). |
| BR-019-18 | The conductor sees each phase's average with its number of samples. The investor sees only the average, status and forecast for their own journeys — never sample counts or any data of other clients' journeys (RNF-16). |

# Acceptance Criteria

- [ ] An office with 4 journeys closed as completed, 3 closed by lost bid and 2 cancelled shows no average, status or forecast in any view; its investors see only elapsed days, and no average value appears in any API response.
- [ ] A cancelled journey whose Arremate and Regularizar were completed adds no sample to either phase and does not move the office from 4 to 5 closed journeys.
- [ ] A journey closed "encerrada sem venda" counts as a closed journey for the threshold and provides samples for the phases it completed (Vender gives none, being skipped).
- [ ] When that office's fifth journey closes as completed, Arremate and Regularizar averages appear at once on every in-progress journey of the office.
- [ ] In that same office, if Reformar was skipped in 3 of the 5 closed journeys, Reformar has 2 samples and shows no average while Arremate and Regularizar do.
- [ ] Regularizar durations of 30, 45, 60, 40 and 50 days give an average of 45 days.
- [ ] A Regularizar started on 1 March with a 45-day average shows forecast 15 April, is on time on 15 April and late on 16 April; one late notification reaches the office members and the investor on 16 April, and none is sent again on 17 April.
- [ ] A phase started on 10 March shows 1 day elapsed at 00:30 Brasília time on 11 March (03:30 UTC), and 0 days at 23:30 Brasília time on 10 March (02:30 UTC on 11 March).
- [ ] An office with 7 closed journeys, Desocupar skipped in 2 of them, computes the Desocupar average from exactly 5 samples; the skipped occurrences are not counted as zero.
- [ ] An investor with a journey from office A (5+ closed journeys) and one from office B (2 closed journeys) sees an average and status on A's journey and only elapsed days on B's.
- [ ] A self-advised investor with 5 closed journeys of their own sees averages on those journeys; a journey an office conducts for them shows that office's averages (or none).
- [ ] Journeys conducted by a member later removed from the office, and journeys of clients whose link ended, still count toward the office's averages.
- [ ] A journey with Regularizar on time and Desocupar late has the journey status late; with Regularizar on time and Desocupar without average, on time.
- [ ] A closing that lowers an average so that a running phase becomes late produces that phase's late notification the same day.
- [ ] A phase that was late, became on time after an average increased, and later became late again produces no second notification.
- [ ] The average, status and forecast for a given journey are identical in the advisor dashboard, the investor portal and (for the office) the portfolio.
- [ ] The investor cannot obtain sample counts or any per-journey duration of other clients through the UI or the API.
- [ ] Cancelling a journey whose phase was already late produces no late notification after the cancellation and the journey shows no status or forecast.
- [ ] A conductor with 0 closed journeys sees a message explaining that averages appear after 5 closed journeys, and no number.

# Out of Scope

- Displaying the timeline, the "dia 18 de 45 previstos" indicator and the journey list for the investor — SPEC-021 (RF-INV-01–03).
- The dashboard list and filters — SPEC-020.
- The public portfolio page, its count of closed journeys and its average return — SPEC-027 (RF-POR-02–04).
- Delivery channels and preferences for the late-phase notification — SPEC-008, SPEC-023.
- Platform-wide or regional benchmark averages — replaced by D-32.
- Business-day or holiday-aware durations; a median or percentile alongside the mean; per-member averages within an office (D-09).
- Manual overrides of an average or of a phase's status.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-019-01 | **Averages per conductor, shown only from 5 closed journeys** (D-32). | Platform-wide average (D-19, superseded); per conductor with no threshold | A platform-wide average mixes offices and cities with very different registry times. Without a threshold, one fast journey sets an unattainable standard and calls every following journey late. |
| DL-019-02 | **Lost-bid journeys and cancelled journeys do not count as closed journeys here, neither for the threshold nor for any average** (D-52, D-41). | Count them toward the threshold and use their Arremate duration; count a cancelled journey's completed phases as samples | A lost-bid journey holds at most a partial Arremate; counting it would let an office with 5 lost bids and no completed purchase show averages. Using its Arremate duration would mix "bid lost" times with "bid won and paid" times. A cancelled journey stopped at an arbitrary point for reasons unrelated to how long the work takes; letting it count toward the threshold would unlock averages the office has not earned, and its truncated phases would bias them. A journey "encerrada sem venda" is different: all its applicable phases ran to completion, so it counts (D-43). SPEC-027 uses the same definition for its closed-journey count. |
| DL-019-03 | **A skipped phase gives no sample to that phase and does not exclude the journey's other phases.** | Count a skipped phase as 0 days; exclude journeys with any skipped phase | Zero-day samples would pull the Desocupar average down every time a property was empty, calling real evictions late. Excluding whole journeys would throw away valid Arremate and Regularizar durations and delay averages for offices whose clients mostly buy to live (Vender skipped). **Spec-level.** |
| DL-019-04 | **A phase also needs 5 samples of its own before its average is shown.** | Show any phase with at least 1 sample once the conductor has 5 closed journeys | With D-32's journey threshold alone, an office with 5 closed journeys where Reformar happened once would publish a Reformar "average" from one renovation and judge every running renovation against it — the exact problem D-32 was decided to avoid. Arremate and Regularizar can never be skipped, so they always reach 5 samples with the 5th closed journey and D-32's visible behavior is unchanged for them. **Spec-level, flagged for review.** |
| DL-019-05 | **Arithmetic mean, rounded to whole days.** | Median | The PRD names "prazo médio" and the portfolio publishes it (RF-POR-02); a median would differ from what advisors and investors expect from the word. The per-phase sample threshold (DL-019-04) limits the effect of one outlier. |
| DL-019-06 | **Whole history, no time window.** | Last 12 months; last N journeys | The PRD gives no window, and a window can make averages disappear again for a small office that had a slow year, which reads as a bug. **Spec-level; revisit if large offices find old journeys distort their averages.** |
| DL-019-07 | **Running phases use the current average, not the one in force when they started.** | Freeze the average per phase at its start | A frozen average needs per-phase storage and makes two simultaneous Regularizar phases of the same office show different "averages". Using the current value matches what the portfolio publishes. The cost is that a status can change without any action on that journey, which BR-019-16 keeps from producing repeated notifications. **Spec-level.** |
| DL-019-08 | **At most one phase-overdue event per phase of a journey.** | Notify on every transition to late; daily reminders while late | D-37 sends journey events individually; repeated messages for the same delay train the investor to ignore them. The dashboard (SPEC-020) keeps showing the status for the advisor. **Spec-level.** |
| DL-019-09 | **Calendar days on Brasília dates.** | Business days; hours | Registry offices and courts have holidays that vary by city, and the platform has no holiday calendar; hours are noise for phases lasting weeks. Brasília dates follow RNF-10. |
| DL-019-10 | **A journey is late if any in-progress phase is late.** | Use only the lowest-numbered phase; average the two | With Regularizar and Desocupar in parallel, a late eviction is a real delay even when registration is on time; hiding it behind the "position" phase (SPEC-016, BR-016-22) would mislead the dashboard filter. **Spec-level.** |
