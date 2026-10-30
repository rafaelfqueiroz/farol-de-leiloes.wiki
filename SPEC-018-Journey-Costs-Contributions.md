# SPEC-018 — Journey Costs, Contributions & Final Statement

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#18](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/18) |
| **PRD source** | [Jornada de aquisição](RF-Jornada-de-Aquisição) (RF-JOR-15–20), [Calculadora](Calculadora-de-Viabilidade) (RF-CAL-11, formulas 25–28), [Decisões](Questões-em-Aberto-e-Decisões) (D-34, D-35, D-41, D-42, D-43, D-44) |
| **Depends on** | [SPEC-014](SPEC-014-Viability-Calculator), [SPEC-016](SPEC-016-Acquisition-Journey), [SPEC-017](SPEC-017-Journey-Documents-Photos) |
| **Required by** | [SPEC-020](SPEC-020-Advisor-Journey-Dashboard), [SPEC-021](SPEC-021-Investor-Portal), [SPEC-022](SPEC-022-Investor-Holdings), [SPEC-027](SPEC-027-Advisor-Portfolio) |
| **Milestone** | M6 |

# Description

The plan attached at the start of a journey (SPEC-016) is a forecast. As the purchase advances, the conductor records what was actually spent, what the investor actually put in, and finally what the property sold for. This spec turns those records into a projection that keeps the investor's numbers current ("os números se atualizam automaticamente") and, at closing, into the final statement: what was invested, what came back, and the realized return.

The formulas themselves belong to the viability calculator (SPEC-014, PRD formulas 1–24); this spec does not redefine them. What it defines is **which value feeds each formula input at each moment** — the PRD's rule 25, "each cost uses the actual value when recorded and the forecast when not". Read literally, that rule makes the projection lie mid-phase: the first R$ 2,000 receipt for a R$ 18,000 renovation would replace the whole forecast and inflate the projected profit by R$ 16,000. The investor-facing example in RF-INV-09 ("falta R$ 18.000 da reforma") shows the intended reading — a forecast cost still counts until that part of the work is over. The central design choice here (D-42) is therefore a **settled flag per cost category**: each category stays open until the conductor marks it settled (*quitada*); while it is open it counts as the larger of its actual total and its forecast, and once settled only the actual total counts.

The second constraint is honesty about what the platform does not know. It does not record financing installments, capital-gains tax actually paid, or payments made outside the platform; the final statement is built only from what was recorded and says so.

# Business rules

## Actual costs

| ID | Rule |
|---|---|
| BR-018-01 | The conductor records actual costs, each with a category — *arrematação* (bid amount), *comissão do leiloeiro* (auctioneer's fee), *ITBI* (municipal property-transfer tax), *escritura e registro* (deed and registration), *débitos* (property debts such as IPTU and condominium fees), *desocupação* (vacating), *reforma* (renovation), *honorários* (advisory fees), *manutenção* (maintenance until sale) — a date and an amount, plus an optional description (RF-JOR-15). |
| BR-018-02 | Amounts are in reais, greater than zero, stored and computed as exact decimals with 2 places — never floating point. |
| BR-018-03 | A cost or contribution date is a Brasília calendar date, not after the current date and not before the journey's start date (RNF-10). |
| BR-018-04 | A cost may reference a receipt: an existing document of the same journey, or a file uploaded in the same action, which becomes a SPEC-017 document of category *comprovante* on a phase chosen by the conductor (RF-JOR-15, SPEC-017, BR-017-08). |
| BR-018-05 | Costs can be recorded in any category at any time while the journey is in progress, whatever its current phase. |
| BR-018-06 | While the journey is in progress, the conductor can edit and delete costs. Every create, edit and delete is recorded in the journey history with previous and new values (SPEC-016, BR-016-43; RNF-15). |

## Contributions

| ID | Rule |
|---|---|
| BR-018-07 | The conductor records the investor's contributions (*aportes*), each with an amount and a date (RF-JOR-16). Amount and date rules are those of BR-018-02 and BR-018-03. |
| BR-018-08 | While the journey is in progress, the conductor can edit and delete contributions, recorded in the history as in BR-018-06. |
| BR-018-09 | **Already contributed** is the sum of the recorded contributions (formula 26). |

## Projection

| ID | Rule |
|---|---|
| BR-018-10 | The journey projection applies SPEC-014's formulas to the plan's inputs, with each cost input replaced as defined in BR-018-11 to BR-018-14 (RF-JOR-17, RF-CAL-11, formula 25). |
| BR-018-11 | Each cost category feeds one calculator input: arrematação → `L`; comissão do leiloeiro → `cL·L`; ITBI → `tITBI·BITBI`; escritura e registro → `R`; débitos → `D`; desocupação → `Dsc`; reforma → `Rf`; honorários → `H`; manutenção → `Ms`. Forecasts derived from `L` (commission, the default ITBI base, down payment and financed amount) are derived from the projected `L`. |
| BR-018-12 | Each cost category is either **open** or **settled** (*quitada*); every category starts open. While open, a category's projected value is the larger of its actual total and its forecast; once settled, it is its actual total only, even when that is zero or below the forecast (RF-CAL-11, formula 25, D-42). |
| BR-018-13 | Projected maintenance for a scenario is the actual maintenance total plus `Mm` times the scenario's remaining months: `max(0, ns − elapsed months)`, with elapsed months counted from Arremate's completion date (zero before it) as defined in BR-018-24 (RF-CAL-11); once manutenção is settled, projected maintenance is the actual total only (D-42). |
| BR-018-14 | Sale prices, terms to sale, brokerage rate, capital-gains rate and financing parameters (`Ps`, `ns`, `cV`, `tGC`, `e`, `i`, `N`) remain the plan's values. No financing installments are recorded; financing flows are computed from the plan's financing parameters and the projected `L` (D-35). |
| BR-018-15 | Every projected cost category is labelled with its basis: forecast (open, no actual yet), actual so far plus remaining forecast (open, with actuals), or actual (settled). |
| BR-018-16 | The projection reflects every cost, contribution, sale record, phase completion and skip as soon as it is saved — no scheduled recalculation (RF-JOR-17). |
| BR-018-17 | **Still to contribute** (formula 27) is the projected `Ks` of the planned scenario minus already contributed, for investment journeys; for residential journeys, the projected `CTA` minus already contributed, or the projected initial outlay `CTA − F` minus already contributed when financed. It is never shown below zero; contributions above it are shown as an excess. |
| BR-018-18 | For each cost category the projection also gives the **pending amount** — projected value minus actual total, never below zero — which explains what is still to be spent (consumed by RF-INV-09 in SPEC-021). |

## Settling categories

| ID | Rule |
|---|---|
| BR-018-31 | While the journey is in progress, the conductor can mark any cost category as settled and can reopen a settled category, at any time and whatever the current phase. Marking a category settled needs no recorded cost: it states that nothing more will be spent there (D-42). |
| BR-018-32 | Recording, editing or deleting costs in a settled category is allowed and changes its actual total; the category stays settled until the conductor reopens it. |
| BR-018-33 | No category is settled by the platform: not by completing or skipping a phase, not by closing the journey. The confirmation shown when completing or skipping a phase (SPEC-016, BR-016-27) lists the open categories that relate to that phase — arrematação and comissão do leiloeiro to Arremate; ITBI and escritura e registro to Regularizar; desocupação to Desocupar; reforma to Reformar; manutenção to Vender — and lets the conductor mark them settled in the same action (D-42). |
| BR-018-34 | Every settle and reopen is recorded in the journey history with the category and the author (SPEC-016, BR-016-43), and the category's state is shown to the investor next to its basis label (BR-018-15). |
| BR-018-35 | Closing the journey requires no category to be settled: the final statement and the residential summary use actual costs only, whatever the settled state of each category (BR-018-23, BR-018-26). |

## Sale

| ID | Rule |
|---|---|
| BR-018-19 | While Vender is in progress, the conductor records the sale: sale price, sale date and sale costs; sale costs are one or more entries with an amount, a description and an optional receipt (BR-018-04) (RF-JOR-18). |
| BR-018-20 | The sale price is greater than zero; the sale date is not before Vender's start date and not after the current Brasília date. The sale can be edited while Vender is in progress, recorded in the history. |
| BR-018-21 | Vender cannot be completed without a recorded sale, since its completion means "venda concluída e valor recebido" (SPEC-016, BR-016-26). |
| BR-018-22 | Once a sale is recorded, the projection replaces the scenarios with the realized figures of BR-018-24, using the actual sale price, the actual sale costs in place of `cV·Ps`, and the actual term (formula 28). |

## Closing statements

| ID | Rule |
|---|---|
| BR-018-23 | When an investment journey closes with the outcome completed and a recorded sale, the **final statement** is generated with: total contributed, actual costs per category and sale costs, sale price, net sale value, realized profit, total return, and monthly return as a compound rate (main figure) with the simple average alongside (RF-JOR-19, D-34). |
| BR-018-24 | Realized figures (formula 28): actual term `n` = days from Arremate's completion date to the sale date ÷ 30.4375; net sale value `V` = sale price − sale costs; invested capital `K` = sum of all actual costs, or for financed journeys `(actual CA − F) + ΣP + actual maintenance` with `ΣP` covering the whole months elapsed; balance paid off at sale `Q` = `S` after those months (financed only); realized profit = `V − K` (cash) or `V − Q − K` (financed); total return = realized profit ÷ `K`; monthly return = `(1 + total return)^(1 ÷ n) − 1`, simple average = total return ÷ `n`. Realized profit is before capital-gains tax. |
| BR-018-25 | An investment journey closed with Vender skipped — outcome "encerrada sem venda" (SPEC-016, BR-016-55) — gets a statement with total contributed and actual costs per category, marked "encerrada sem venda", without sale value, realized profit or returns. Its figures are not realized returns: it is left out of the realized-return figures of holdings and of the advisor portfolio (SPEC-022, SPEC-027) (D-43). |
| BR-018-26 | When a residential journey closes with the outcome completed, the **residential summary** is generated with the total acquisition cost — the sum of actual costs in every category except manutenção (formula 22) — the key-delivery date, and any maintenance costs shown separately (RF-JOR-20). |
| BR-018-27 | The key-delivery date is Desocupar's completion date. When Desocupar was skipped, the conductor enters the key-delivery date when closing the residential journey, in the completion of its last applicable phase (D-44); it cannot be before Arremate's completion date nor after the current Brasília date (RF-JOR-20). |
| BR-018-28 | The statement or summary is generated once, at closing, and stored unchanged; it is the same document for the conductor and the investor (SPEC-021) and is carried by the journey-closed notification (SPEC-008). |
| BR-018-29 | A journey closed by a lost bid, or cancelled (SPEC-016, BR-016-49), gets no statement or summary; its recorded costs and contributions remain visible, read-only (D-41). |
| BR-018-30 | After closing, costs, contributions and the sale cannot be created, edited or deleted (SPEC-016, BR-016-42). |

# Acceptance Criteria

Unless stated, examples use the PRD's example plan: cash investment, `L` R$ 48,500, ITBI and registration R$ 3,900, desocupação R$ 2,000, reforma R$ 18,000, honorários and débitos R$ 11,600, no maintenance, no auctioneer's fee; planned scenario R$ 125,000 in 10 months, 5% brokerage — planned `K` R$ 84,000 and profit before tax R$ 34,750.

- [ ] With R$ 50,000 contributed, the projection shows already contributed R$ 50,000 and still to contribute R$ 34,000.
- [ ] Recording a R$ 2,000 reforma cost while Reformar is in progress leaves projected reforma at R$ 18,000, `K` at R$ 84,000 and the profit unchanged; the reforma line reads "actual so far plus remaining forecast" with a pending amount of R$ 16,000.
- [ ] With reforma actuals totalling R$ 20,000, projected `K` is R$ 86,000 and planned profit before tax R$ 32,750, whether the category is open or settled.
- [ ] With reforma actuals totalling R$ 15,000, projected reforma stays R$ 18,000 and `K` R$ 84,000 until the conductor marks reforma settled; after that `K` becomes R$ 81,000, immediately, and the line reads "actual".
- [ ] Completing Reformar does not settle reforma by itself; the completion confirmation lists reforma among the open related categories and, if the conductor marks it settled there, the projection uses the actual total only.
- [ ] Skipping Desocupar with no desocupação cost recorded leaves the R$ 2,000 forecast in place (`K` R$ 84,000) until desocupação is marked settled; then `K` becomes R$ 82,000.
- [ ] Reopening a settled category restores max(actual, forecast); settling and reopening each appear in the history with the author.
- [ ] A cost recorded in a settled category changes its actual total and does not reopen it.
- [ ] A journey can close with categories still open; its statement or summary uses actual costs only.
- [ ] With `Mm` R$ 500 and planned `ns` 10, four months after Arremate's completion and R$ 1,800 of maintenance recorded, projected maintenance in the planned scenario is R$ 4,800.
- [ ] Contributions above still-to-contribute show still to contribute R$ 0 and the excess amount.
- [ ] A cost dated tomorrow (Brasília), dated before the journey's start, or with amount zero is refused.
- [ ] A cost can reference an existing journey document as its receipt, or upload a new one that then appears under the chosen phase with category *comprovante*.
- [ ] Editing a cost's amount appears in the history with the previous and new amounts and the author.
- [ ] Completing Vender without a recorded sale is refused.
- [ ] Closing with all actuals equal to the plan, Arremate completed on 10 January 2027, sale on 10 November 2027 at R$ 125,000 with R$ 6,250 sale costs: the statement shows net sale R$ 118,750, realized profit R$ 34,750, total return 41.4%, monthly return 3.5% (compound) and 4.1% (simple).
- [ ] An investment journey closed with Vender skipped shows a statement marked "encerrada sem venda" with contributions and costs, and no profit or return figures; it contributes nothing to holdings' realized profit or the portfolio's realized return (D-43).
- [ ] A residential journey with Desocupar completed on 3 August shows a summary with total acquisition cost (maintenance excluded and listed apart) and key delivery on 3 August.
- [ ] A residential journey with Desocupar skipped asks for the key-delivery date when it is closed, in the completion of its last phase; a date before Arremate's completion is refused.
- [ ] A journey closed by a lost bid has no statement and still shows its recorded costs read-only.
- [ ] A cancelled journey has no statement or summary and still shows its recorded costs and contributions read-only; no cost, contribution or settle action is accepted on it.
- [ ] The statement viewed by the investor and by the conductor is identical, and does not change after closing even if the calculator's default parameters change.
- [ ] Every write on costs, contributions or the sale of a closed journey is refused.
- [ ] A financed journey's projection recomputes the down payment and financed amount when the actual arrematação differs from the plan's `L`.
- [ ] No monetary amount is stored or computed in floating point, verified by schema and code inspection.

# Out of Scope

- The calculator's formulas, defaults and the CDI rate — SPEC-014. This spec only chooses the inputs.
- How the projection, composition of capital, scenarios, CDI comparison and statement are displayed to the investor and conductor — SPEC-021 (RF-INV-07–13, RF-INV-17).
- Holdings-level totals across journeys — SPEC-022.
- The advisor's average realized return in the public portfolio — SPEC-027.
- Receipt files, their storage and access — SPEC-017.
- Recording actual financing installments, bank statements or payment integrations.
- The capital-gains tax actually due or paid; the statement shows profit before tax.
- Who paid each cost (investor, office, reimbursements) — the PRD records costs and contributions only.
- Editing or replacing the plan — SPEC-016.
- Automatic settlement of a category from phase completion or closing: the conductor settles explicitly (D-42).
- A cost-only summary for a cancelled journey: none is generated (DL-018-09, D-41).

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-018-01 | **Each cost category stays open until the conductor marks it settled; while open it counts as max(actual, forecast), once settled the actual total only** (D-42). | Literal rule 25 — the first actual entry replaces the forecast; settlement tied automatically to phase completion (the earlier draft of this spec) | The literal reading overstates profit during every phase with partial payments, which contradicts RF-INV-09's own example ("falta R$ 18.000 da reforma") and the "estimate, not promise" stance of RNF-26. Automatic settlement at phase completion guessed when a category was finished: it dropped a forecast still owed whenever a phase ended before its last invoice, and could not express "nothing more will be spent" for a category in a phase that never runs. The explicit flag costs the conductor one step, which the phase confirmations prompt (BR-018-33) and the history records. Reading of RF-CAL-11 / formula 25 settled by the product owner in D-42. |
| DL-018-02 | **No category is settled automatically — not by a phase and not by closing; débitos and honorários follow the same rule as the rest** (D-42). | Settle débitos and honorários at closing; settle each category when its phase completes | Property debts and advisory fees are paid at different moments depending on the *edital* and the office's contract; any automatic point would drop forecasts that are still owed. A single explicit rule for all nine categories is also the only one the investor can learn once. Closing needs no settlement because the statement is built from actuals (BR-018-35). |
| DL-018-03 | **Projected maintenance = actual so far + `Mm` × remaining planned months while manutenção is open; the actual total once settled** (D-42). | max(actual, `Mm·ns`); actual only | Maintenance accrues month by month. max(actual, forecast) ignores that the months already lived are known; actual only drops the future months entirely. Settling remains the conductor's statement that no more maintenance will occur (for example, the property sold). **Spec-level.** |
| DL-018-04 | **The term runs from Arremate's completion date, measured as days ÷ 30.4375.** | From the journey's start; whole calendar months | Maintenance and capital commitment begin when the property is paid for, which is when Arremate completes; before that, the journey may still end in a lost bid. Whole months distort short holds (a 40-day difference can be 1 or 2 months). 30.4375 is the average month length. **Spec-level.** |
| DL-018-05 | **Realized profit is before capital-gains tax.** | Apply formulas 7–9 to show an after-tax realized profit | The tax actually due depends on the investor's situation and exemptions (Q-10 is still open); presenting an estimate as "realized" would mislead. The projection keeps showing before- and after-tax estimates as the calculator does (RF-CAL-07). **Spec-level.** |
| DL-018-06 | **Financing installments are not recorded; flows are computed from the plan's parameters and the projected `L`.** | Add an installment ledger | RF-JOR-15's categories have no installment category; adding one is new product scope. Computing from plan parameters is exact as long as the contract matches the plan, and SAC (D-35) is deterministic. **Spec-level, flagged: the realized figures of a financed journey are only as good as the plan's financing inputs.** |
| DL-018-07 | **Skipping Vender on an investment journey is allowed; the journey closes as "encerrada sem venda", with a statement of costs and no realized profit, and is excluded from realized-return figures in holdings and the portfolio** (D-43). | Forbid skipping Vender on investment journeys; compute an unrealized profit from the planned price | D-12 lets the conductor skip Vender with no condition on the objective, so forbidding it contradicts the PRD. An unrealized profit labelled as realized would be false, and counting a no-sale journey with zero or planned profit in holdings or the portfolio would distort the realized return investors and advisors see. The journey is still a purchase that went through its phases, so it keeps counting for phase averages (SPEC-019, D-52 excludes only lost bids and cancellations). |
| DL-018-08 | **When Desocupar is skipped, the conductor enters the key-delivery date when closing a residential journey** (D-44). | Use Regularizar's completion date; omit the date | RF-JOR-20 requires the date, and its natural source (Desocupar completed, "chaves entregues") does not exist. Inferring it from Regularizar would state a date nobody recorded. |
| DL-018-09 | **No statement or summary for a lost-bid or a cancelled journey.** For a cancelled journey this is the conservative reading of D-41: nothing is generated, and the recorded costs and contributions stay visible read-only. | Generate a statement with whatever was spent; a cost-only summary for cancelled journeys | RF-JOR-19 and RF-JOR-20 describe the closing of a purchase; a lost bid and a cancellation are not one. A cost-only summary for a cancelled journey is a document the investor could read as a total invested or use for tax purposes when the purchase may never have happened or finished; D-41 does not ask for one, and it can be added later without migration since costs are retained. Recorded costs (for example, an auction deposit) stay visible read-only. **Spec-level.** Confirmed by the product owner (D-60). |
| DL-018-10 | **The statement is a snapshot taken at closing.** | Recompute on every view | Closed journeys are read-only (SPEC-016, DL-016-11), but the calculator's defaults and the CDI change over time; recomputing would change a closed statement the investor may have already used for tax. |
| DL-018-11 | **Sale costs are entries of the sale record, separate from the nine cost categories.** | A tenth cost category | The PRD lists sale costs under RF-JOR-18 and not among RF-JOR-15's categories, and they replace a different input (`cV·Ps`, not part of `CA`). Mixing them in would put them into the residential acquisition cost and into the ITBI-to-renovation capital. |
