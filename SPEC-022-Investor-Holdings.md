# SPEC-022 — Investor Holdings (*carteira*)

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#22](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/22) |
| **PRD source** | [Acompanhamento do investidor](RF-Acompanhamento-do-Investidor) (RF-INV-14–16), [Público-alvo](Público-Alvo) (access summary), [RNF](Requisitos-Não-Funcionais) (RNF-26), [Decisões](Questões-em-Aberto-e-Decisões) (D-06, D-34, D-41, D-43, D-52) |
| **Depends on** | [SPEC-018](SPEC-018-Journey-Costs-Contributions), [SPEC-021](SPEC-021-Investor-Portal) |
| **Required by** | — |
| **Milestone** | M7 |

# Description

The *carteira* (holdings) is the investor's consolidated view of every property they are buying or have bought through the platform, across all their advisors and their own self-advised journeys (D-06). It answers the investment-platform questions: how much of my money is in operation, how much do I expect to earn, how much have I earned, and at what monthly rate.

The constraint that shaped it is that **the holdings are a sum, never a second calculation.** Each journey's contributions, projected profit, realized profit and monthly return are already computed by SPEC-018 and shown in the journey panel (SPEC-021). The holdings add those same per-journey values; if a holdings total and the sum of the journey panels disagree, the investor stops trusting both. That agreement is an acceptance criterion, not an assumption.

The other tension is isolation. The holdings are the one place where data from several offices sits side by side. That is acceptable only because the viewer is the investor who owns all of it; no office member may see an investor's holdings, not even partially, because it would expose what other offices are doing for the same client (RNF-16).

# Business rules

## Scope and access

| ID | Rule |
|---|---|
| BR-022-01 | The holdings contain the journeys in the investor's journey list (SPEC-021, BR-021-01) — all offices, self-advised journeys, and closed journeys kept after a relationship ended — except journeys closed as "lance não vencedor", which produced no property (RF-INV-14, RF-JOR-10, D-52). Cancelled journeys are listed but add nothing to any total (BR-022-15; D-61). |
| BR-022-02 | Only the investor sees their holdings. No office member sees an investor's holdings or any total that includes journeys of another office; office members see per-journey panels only (SPEC-021, BR-021-03) (RF-INV-14, RNF-16, RNF-18). |
| BR-022-03 | The holdings are available to any account with investor or self-advised investor access and to any account that still has journeys visible under SPEC-021 after its relationships ended. An account with no such journey sees an empty holdings page explaining how holdings get filled (RF-INV-14). |

## Totals

| ID | Rule |
|---|---|
| BR-022-04 | **Patrimônio em operação** (capital in operation) is the sum of the amount already contributed (SPEC-018) of every journey in progress, residential and investment (RF-INV-15). |
| BR-022-05 | **Lucro previsto** (projected profit) is the sum of the planned-scenario projected profit before capital-gains tax of every investment journey in progress, as shown in its panel (SPEC-021, BR-021-21) (RF-INV-15). |
| BR-022-06 | **Lucro realizado** (realized profit) is the sum of the realized profit from the final statement (SPEC-018) of every closed investment journey (RF-INV-15, RF-JOR-19). Here and in BR-022-07, only an investment journey closed with the outcome completed and a recorded sale counts (SPEC-016, BR-016-40; SPEC-018, BR-018-23). Journeys closed by a lost bid are not part of the holdings (BR-022-01), cancelled journeys add nothing to any total (BR-022-15), and an investment journey closed "encerrada sem venda" has no realized profit or return and adds nothing to either figure, nor to the average return (SPEC-016, BR-016-55; SPEC-018, BR-018-25; D-43). Realized profit and returns are before capital-gains tax, as SPEC-018 computes them (SPEC-018, BR-018-24). |
| BR-022-07 | **Rentabilidade média mensal** (average monthly return) is computed over closed investment journeys only, as the capital-weighted average of each journey's realized compound monthly return: Σ(invested capital × compound monthly return) ÷ Σ(invested capital), with both values taken from each final statement. The capital-weighted average of the simple monthly returns is shown beside it. With no closed investment journey, no average is shown and the page says why (RF-INV-15, D-34). |
| BR-022-08 | Residential journeys count only toward patrimônio em operação while in progress; they never enter projected profit, realized profit or average return (RF-INV-15, RF-INV-13). |
| BR-022-09 | Projected profit is labelled as an estimate, not a promise of result or an investment recommendation. Realized profit and the average realized return are not labelled as estimates (RNF-26). |

## Table

| ID | Rule |
|---|---|
| BR-022-10 | The table has one row per holdings journey with: property, conductor (office name or "self-advised"), phase, progress ("phase X of Y" as defined in SPEC-016, BR-016-22), deadline status (SPEC-021, BR-021-09), amount contributed, profit and monthly return (RF-INV-16). |
| BR-022-11 | The profit column shows the projected planned-scenario profit before tax for investment journeys in progress (marked as an estimate) and the realized profit for closed investment journeys (marked as realized). The monthly return column shows the planned-scenario compound monthly return, before tax, for journeys in progress and the realized compound monthly return for closed ones. Residential rows show "residential" and no profit or return; a row for an investment journey "encerrada sem venda" shows that result, its contributed amount and no profit or return (RF-INV-16, D-34, D-43). |
| BR-022-12 | Every value in a row is the same value shown in that journey's panel (SPEC-021); each row links to the journey's portal (RF-INV-16). |
| BR-022-13 | Holdings figures reflect every cost, contribution and phase change registered up to the moment the page is loaded (RF-INV-12, RF-INV-15). |
| BR-022-14 | Monetary values are in reais (R$) and dates in Brazilian format, in Brasília time (RNF-09, RNF-10). |
| BR-022-15 | A **cancelled** journey appears in the table as a row with the result "cancelada", the property, the office and the amount already contributed (SPEC-018), and no phase progress, deadline status, profit or return. It adds nothing to patrimônio em operação, lucro previsto, lucro realizado or the average return. The row exists so that money already put into a cancelled purchase stays visible to the investor (RF-INV-16, D-41, D-61). |

# Acceptance Criteria

- [ ] **Holdings totals agree with the per-journey figures:** for an investor with journeys at two offices plus one self-advised journey, patrimônio em operação equals the sum of "already contributed" shown in each in-progress journey panel (SPEC-021) and computed by SPEC-018; lucro previsto equals the sum of the planned-scenario before-tax profit shown in each in-progress investment journey panel; lucro realizado equals the sum of the realized profit in each closed investment journey's final statement — to the centavo.
- [ ] Each table row's contributed amount, profit and monthly return are identical to the values in that journey's panel.
- [ ] Registering a contribution of R$ 10.000 on one journey increases that row and patrimônio em operação by exactly R$ 10.000 on the next page load.
- [ ] Closing an investment journey moves its contribution out of patrimônio em operação, its projected profit out of lucro previsto, and its realized profit into lucro realizado, in one page load.
- [ ] Two closed investment journeys — capital R$ 100.000 at 3,0% a month and R$ 50.000 at 1,5% a month — produce an average monthly return of 2,5%.
- [ ] An investor with only in-progress journeys sees no average monthly return and a message saying it appears after the first investment journey closes.
- [ ] A residential journey in progress counts in patrimônio em operação, appears in the table as "residential", and changes neither profit total nor average return.
- [ ] A journey closed as "lance não vencedor" does not appear in the holdings; a cancelled journey appears as a "cancelada" row showing its contributed amount; neither affects any total, and both still appear in the journey list (SPEC-021) (D-52, D-61); cancelling an in-progress journey takes its contribution out of patrimônio em operação and its projected profit out of lucro previsto on the next page load (D-41, D-52).
- [ ] An investment journey closed "encerrada sem venda" appears in the table as such with its contributed amount, adds nothing to lucro realizado and does not enter the average monthly return; its contribution leaves patrimônio em operação (D-43).
- [ ] After a relationship with Office A ends, Office A's journey that was already closed still appears in the holdings and its realized profit stays in lucro realizado; Office A's in-progress journey disappears from the table and from patrimônio em operação.
- [ ] A member of Office A cannot open the investor's holdings, and no endpoint returns a total that includes Office B's journeys to an Office A member.
- [ ] Lucro previsto carries the estimate notice; lucro realizado and average return do not.
- [ ] An account with no journeys sees an empty holdings page, not an error.

# Out of Scope

- Per-journey panels, timelines, documents and messages — SPEC-021.
- Computing contributions, projections, final statements and returns — SPEC-018. This spec only sums them.
- Market valuation of properties already delivered (residential) or the investor's net worth beyond contributions — not in the PRD.
- Comparing holdings returns with the CDI — the PRD asks for the CDI comparison per journey (RF-INV-11, SPEC-021), not for the holdings.
- Charts or history of holdings over time, and export — not in the PRD.
- Holdings for advisors (aggregates over an office's clients) — the advisor dashboard is SPEC-020; the public aggregate is SPEC-027.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-022-01 | **Profit totals use the before-tax figure.** | After-tax figures; both | The capital-gains rule is still pending validation with an accountant (Q-10) and investors may have exemptions the platform does not know. The PRD's own example table reports profit before tax. Summing one basis keeps the totals simple; the per-journey panel still shows both (SPEC-021, DL-021-10). |
| DL-022-02 | **Average monthly return is the capital-weighted average of realized compound monthly returns over closed investment journeys.** | Simple mean of per-journey returns; include projected returns of journeys in progress; one compound rate from total profit over total capital and time | A simple mean lets a small journey weigh as much as a large one. Mixing projected and realized returns in one figure presents an estimate as a result, against RNF-26. A single compound rate over total capital needs a time-weighting rule the PRD does not define. Capital weighting is verifiable from the final statements alone. |
| DL-022-03 | **Journeys closed as "lance não vencedor" are excluded from the holdings; cancelled journeys are listed as "cancelada" rows outside every total** (D-52, D-61). | Exclude both (the earlier spec); include both with zero values | A lost bid produced no property and usually no contribution beyond the deposit returned by Caixa, so a row adds nothing. A cancelled journey may have consumed real money (deposit, ITBI, fees); hiding it would make that money disappear from the investor's view. Keeping it out of every total preserves the agreement between totals and the per-journey figures of in-progress and completed journeys (SPEC-018, SPEC-021). |
| DL-022-04 | **Patrimônio em operação includes residential journeys in progress.** | Investment journeys only | The PRD defines it as "aportado nas jornadas em andamento" without restricting the goal; money contributed to a residential purchase is equally in operation. |
| DL-022-05 | **Totals are computed from the same per-journey values at read time, with no separate stored aggregate.** | Maintain stored holdings totals updated on each event | A stored aggregate can drift from the journey figures after a missed event or a corrected cost, which is exactly the disagreement this spec forbids. Summing at read time makes agreement hold by construction; the number of journeys per investor is small. |
| DL-022-06 | **No office member ever sees an investor's holdings.** | Show an office the holdings restricted to its own journeys | The restricted view is just the office's own journey list (SPEC-020) under another name, and any total spanning offices breaks RNF-16. The PRD's access summary gives consolidated holdings to investors only. |
| DL-022-07 | **An investment journey "encerrada sem venda" stays in the table, with no profit or return, and adds nothing to realized profit or the average return** (D-43). | Exclude it from the holdings like a lost bid; count it as a loss of its costs | The purchase did happen and the property is still the investor's, so hiding it would understate what they hold; but no sale occurred, so any profit or return would be invented, and a loss of costs would present an unrealized position as realized. |
