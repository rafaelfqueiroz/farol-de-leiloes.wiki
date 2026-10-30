# SPEC-014 — Viability Calculator

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#14](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/14) |
| **PRD source** | [Calculadora de viabilidade](Calculadora-de-Viabilidade) (RF-CAL-01–09, RF-CAL-12), [Análise pré-arremate](RF-Análise-Pré-Arremate) (RF-BUS-11), [Suporte e administração](RF-Suporte-e-Administração) (RF-ADM-05), [Requisitos não funcionais](Requisitos-Não-Funcionais) (RNF-26), [Decisões](Questões-em-Aberto-e-Decisões) (D-22, D-29, D-34, D-35, D-36, Q-09, Q-10) |
| **Depends on** | [SPEC-001](SPEC-001-Accounts-Authentication), [SPEC-005](SPEC-005-Public-Search-Property-Page) |
| **Required by** | [SPEC-013](SPEC-013-Investor-Profile-Radar), [SPEC-016](SPEC-016-Acquisition-Journey), [SPEC-018](SPEC-018-Journey-Costs-Contributions) |
| **Milestone** | M4 |

# Description

The calculator answers one question before a bid: **is it worth it?** For an investment purchase it shows profit and return in three resale scenarios, before and after capital-gains tax, compared with the CDI. For a residential purchase it shows the total cost and the saving against the market. Both work for a cash or a financed purchase.

The constraint that shaped this spec is that **the formulas are a proposal awaiting validation**. Efetive's original calculator has not been received, so the PRD wrote its own formulas (D-22). They reproduce the numbers in the original presentation, but they still need to be checked against Efetive's calculator (Q-09) and, for the tax part, by an accountant (Q-10). This spec therefore reproduces the PRD's formulas exactly and adds nothing. It makes the PRD's worked example an acceptance criterion, so any later correction is a visible, testable change. It also requires a single calculation definition used everywhere: on screen, on reopening a saved simulation, and in the journey recalculation that SPEC-018 builds on it. A correction must never produce two different answers to the same inputs.

The second tension is between live results and reproducible ones. Results must update as the user types (RF-CAL-05), while the defaults behind them (brokerage, tax rate, CDI) change over time (RF-CAL-12). A saved simulation therefore stores its inputs together with the parameter values in force, and recomputes from them. Reopening it next year gives the same numbers it gave on the day it was saved.

# Business rules

## Access and entry

| ID | Rule |
|---|---|
| BR-014-01 | Using the calculator requires an account. A visitor who tries is invited to sign in or create an account, and then lands in the calculator with the property they came from already filled in (SPEC-005). (RF-BUS-11, D-29) |
| BR-014-02 | From the search results, a property page (SPEC-005) or a Radar opportunity (SPEC-013), one action opens the calculator with the property's appraisal value (`A`), price (`L`, the minimum price of the current sale phase) and sale modality already filled in. (RF-CAL-01, RF-BUS-11) |
| BR-014-03 | Pre-filled values can be edited. A simulation keeps a reference to its property, but it copies the property's values when created, so later changes in the Caixa data never alter it. (RF-CAL-01) |
| BR-014-04 | A simulation can also be made for a property typed in by hand, with `A`, `L`, modality and an optional description. (RF-CAL-02) |
| BR-014-05 | The user chooses the **objective**, investment (resale) or residential, and the **payment form**, cash or financed. Financed means the SAC amortization system only. (RF-CAL-03, RF-CAL-04, D-35) |
| BR-014-06 | For a sale modality without an auctioneer, the auctioneer's commission `cL` is 0 and cannot be edited. For a modality with an auctioneer, the user enters `cL`, which has no default. Which modalities have an auctioneer is platform configuration. (RF-CAL-05) |

## Inputs and parameters

| ID | Rule |
|---|---|
| BR-014-07 | Inputs, using the PRD's symbols. **Property and acquisition:** `A`, `L`, `VM` (estimated market value, residential only), `cL`, `tITBI`, `BITBI` (default `L`, editable), `R` (deed and registration), `D` (debts payable by the buyer), `Dsc` (eviction cost, 0 if vacant), `Rf` (renovation), `H` (advisory fees), `Mm` (monthly upkeep until sale). **Financing:** `e` (down payment as % of `L`), `i` (monthly interest rate), `N` (term in months). **Sale (investment only):** `Ps` and `ns` for each scenario `s` ∈ {accelerated, planned, extended}, `cV` (brokerage on sale), `tGC` (capital-gains tax rate), `CDIa` (annualised CDI). (RF-CAL-05, RF-CAL-06) |
| BR-014-08 | `cV` and `tGC` default to the values the admin sets (initially 5% and 15%). `CDIa` defaults to the current monthly value. Every rate is a parameter the user can change in each simulation. (RF-CAL-12) |
| BR-014-09 | Validation: `A` > 0, `L` > 0, `VM` > 0 when residential; costs, prices and rates ≥ 0; percentages ≤ 100%; `ns` and `N` whole numbers ≥ 1. An invalid field shows its own message, and results that depend on it are not shown until it is fixed. (RF-CAL-05) |

## Formulas

All formulas are the PRD's, numbered as there (see [Fórmulas](Calculadora-de-Viabilidade)).

| ID | Rule |
|---|---|
| BR-014-10 | **Common.** (1) `Discount = 1 − L ÷ A`. (2) `CA = L + cL·L + tITBI·BITBI + R + D + Dsc + Rf + H`. (3) `Ms = Mm · ns`. (RF-CAL-05) |
| BR-014-11 | **Investment, cash.** (4) `Ks = CA + Ms`. (5) `Vs = Ps · (1 − cV)`. (6) `LAIs = Vs − Ks`. (7) `Gs = max(0, Vs − (L + cL·L + tITBI·BITBI + R + Rf))`. (8) `IRs = tGC · Gs`. (9) `LLs = LAIs − IRs`. (10) `RTs = LAIs ÷ Ks` before tax and `LLs ÷ Ks` after tax. (11) `RMs = (1 + RTs)^(1 ÷ ns) − 1`, with the simple average `RTs ÷ ns` alongside. (12) `CDIm = (1 + CDIa)^(1 ÷ 12) − 1`. (RF-CAL-05, RF-CAL-06, RF-CAL-07, RF-CAL-08) |
| BR-014-12 | **Investment, financed (SAC).** (13) `E = e · L`, `F = L − E`. (14) `Am = F ÷ N`. (15) `Sk = F − k · Am`. (16) `Pk = Am + i · S(k−1)`. (17) `ΣPs = ns · Am + i · (ns · F − Am · ns · (ns − 1) ÷ 2)`. (18) `Ks = (CA − F) + ΣPs + Ms`. (19) `Qs = S(ns)`. (20) `LAIs = Vs − Qs − Ks`. (21) Tax, net profit and returns follow formulas 7 to 12. (RF-CAL-04, RF-CAL-05, D-35) |
| BR-014-13 | **Sale after the loan is paid off.** When `ns` > `N`, instalments stop at `N`: formulas 17 and 19 use `min(ns, N)` in place of `ns`, so `Qs = 0`. Formula 3 (upkeep) still uses `ns`. (RF-CAL-05, D-35) |
| BR-014-14 | **Residential.** (22) `CTA = CA`. (23) Saving `= VM − CTA`, and as a percentage `1 − CTA ÷ VM`. (24) If financed: initial outlay `= CA − F` and first instalment `= Am + i · F`. A residential simulation has no sale scenarios, no tax and no CDI comparison. (RF-CAL-03, RF-CAL-05) |
| BR-014-15 | **Three scenarios.** An investment simulation computes the accelerated, planned and extended scenarios, each with its own `Ps` and `ns`. A scenario missing `Ps` or `ns` shows no results, and the others are still computed. (RF-CAL-06) |
| BR-014-16 | **Monthly return.** The compound rate `RMs` is the headline figure. The simple average is shown beside it, labelled as a simple average. Both are shown before and after tax. (RF-CAL-05, D-34) |
| BR-014-17 | **Before and after tax.** For each scenario the results show profit before tax `LAIs`, the tax `IRs`, net profit `LLs`, and total and monthly returns before and after tax. The tax line is labelled as a simplified estimate of capital-gains tax. (RF-CAL-07, Q-10) |
| BR-014-18 | **CDI comparison.** For each scenario the results show `RMs` next to `CDIm`, the difference in percentage points per month, and whether the scenario is above or below the CDI. As in formula 12, the comparison uses the before-tax `RMs` against the gross `CDIm`, and says so. (RF-CAL-08, D-36) |
| BR-014-19 | **Undefined results.** If `Ks` ≤ 0, returns are shown as "not defined". If `1 + RTs` ≤ 0, the compound monthly rate is shown as "not defined" with a short explanation, and the simple average is still shown. (RF-CAL-05) |
| BR-014-20 | **Precision.** No intermediate value is rounded. Amounts are displayed in reais to the centavo, and percentages to two decimal places, in Brazilian format. (RF-CAL-05, RNF-09) |
| BR-014-21 | **Live results.** Results update as inputs change, with no submit button. (RF-CAL-05) |
| BR-014-22 | **One definition.** The same inputs produce the same results wherever they are computed: on screen, when a saved simulation is reopened, and in the journey recalculation (SPEC-018). There is exactly one definition of the formulas. (RF-CAL-05, D-22) |

## Saved simulations

| ID | Rule |
|---|---|
| BR-014-23 | A user can save a simulation under a name, list their saved simulations, reopen, rename and delete them. Deleting asks for confirmation. (RF-CAL-09) |
| BR-014-24 | A saved simulation stores all its inputs together with the parameter values in force: `cV`, `tGC`, and `CDIa` with its reference month. Results are recomputed from these when it is reopened, so a later change to the admin's defaults or to the monthly CDI does not change a saved simulation. (RF-CAL-09, RF-CAL-12) |
| BR-014-25 | A saved simulation is private to the account that created it. Office colleagues and other users cannot list or open it, and the server enforces this. Admin access is limited to what SPEC-002 allows. (RF-CAL-09) |
| BR-014-26 | A saved simulation whose property is no longer available still opens and computes, and notes that the property is no longer available. (RF-CAL-09) |

## Defaults and the CDI

| ID | Rule |
|---|---|
| BR-014-27 | The admin sets the default `cV` and `tGC`. A change applies to simulations created after it, and records who made it and when. (RF-ADM-05, RF-CAL-12) |
| BR-014-28 | `CDIa` is updated monthly from the official Banco Central do Brasil series. The admin can see the current value and its reference month, and can enter it by hand if the automatic update fails. If no new value arrives, the last value stays in use, and the calculator shows its reference month. (RF-CAL-12, D-36) |

## Disclaimer

| ID | Rule |
|---|---|
| BR-014-29 | Every results view, including a reopened saved simulation, states visibly that the figures are **estimates**, not a promise of results and not an investment recommendation. (RNF-26) |

# Acceptance Criteria

**PRD worked example** (cash, investment, `Mm` = 0, `cL` = 0, `cV` = 5%): `L` = 48,500; `tITBI·BITBI` + `R` = 3,900; `Dsc` = 2,000; `Rf` = 18,000; `H` + `D` = 11,600.

- [ ] Capital invested `K` = R$ 84,000.00 in all three scenarios.
- [ ] The three scenarios reproduce the PRD's table, with percentages rounded to one decimal place:

  | Scenario | `P` | `n` | `V` | `LAI` | Total return | Monthly (compound) | Monthly (simple) |
  |---|---|---|---|---|---|---|---|
  | Accelerated | 130,000 | 8 | 123,500.00 | 39,500.00 | 47.0% | 4.9% | 5.9% |
  | Planned | 125,000 | 10 | 118,750.00 | 34,750.00 | 41.4% | 3.5% | 4.1% |
  | Extended | 115,000 | 12 | 109,250.00 | 25,250.00 | 30.1% | 2.2% | 2.5% |

- [ ] With `tGC` = 15%, the after-tax figures follow formulas 7 to 11. These are derived here and are not in the PRD's table, and they are subject to Q-10. Accelerated: `G` = 53,100.00, `IR` = 7,965.00, `LL` = 31,535.00, return after tax 37.5%, monthly compound 4.1%. Planned: `G` = 48,350.00, `IR` = 7,252.50, `LL` = 27,497.50, 32.7%, 2.9%. Extended: `G` = 38,850.00, `IR` = 5,827.50, `LL` = 19,422.50, 23.1%, 1.7%.
- [ ] Changing how the 3,900 is split between ITBI and registration, or how the 11,600 is split between fees and debts, does not change any figure above.
- [ ] **SAC check:** `F` = 100,000, `N` = 100, `i` = 1%, `ns` = 2 gives `Am` = 1,000.00, `P1` = 2,000.00, `P2` = 1,990.00, `ΣP` = 3,990.00, `Q` = 98,000.00. For any `ns` ≤ `N`, `ΣPs` from formula 17 equals the sum of `P1…Pns` from formula 16, within one centavo.
- [ ] With `ns` > `N` the instalment total stops at `N`, the payoff is 0, and upkeep still counts all `ns` months.
- [ ] **Residential check:** `CA` = 84,000 and `VM` = 150,000 give a saving of R$ 66,000.00 (44.00%). Financed with `L` = 100,000, `e` = 20%, `N` = 360 and `i` = 0.8%, the first instalment is R$ 862.22 and the initial outlay is `CA − 80,000`. No scenarios, tax or CDI comparison appear.
- [ ] With `CDIa` = 13.65%, `CDIm` shows as 1.07% per month. Each scenario shows its difference from it in percentage points and whether it is above or below.
- [ ] A financed scenario whose sale price is far below the loan balance (`1 + RT` ≤ 0) shows the compound monthly rate as "not defined" instead of an error or `NaN`.
- [ ] Changing any input updates the results without a submit. An invalid field (for example `ns` = 0) shows a field message and hides only the results that depend on it.
- [ ] A visitor who clicks "simulate" on a property page is asked to sign in. After signing in they reach the calculator with that property's `A`, `L` and modality filled in.
- [ ] For a direct-online-sale property, `cL` is 0 and cannot be edited. For an SFI auction property, `cL` can be entered.
- [ ] A saved simulation reopens with identical results after the admin changes the default brokerage and after a new monthly CDI is published, and it still shows the CDI reference month it was saved with.
- [ ] After the Caixa data changes a property's price, an existing simulation of it keeps its original `L`.
- [ ] A saved simulation of a property that has since become unavailable still opens, computes, and says the property is no longer available.
- [ ] Another user, including a member of the same office, gets "not found" when requesting a simulation's identifier directly from the server.
- [ ] Rename and delete work, and delete asks for confirmation first.
- [ ] A month in which the automatic CDI update fails keeps the previous value, shows its reference month, and lets the admin enter the new value by hand.
- [ ] The default-change log shows which admin changed brokerage or tax rate, and when.
- [ ] The estimates disclaimer is visible on every results view, on mobile and desktop.

# Out of Scope

- Attaching a simulation to a journey as its plan (RF-CAL-10): SPEC-016, which also decides how deleting a simulation affects an attached plan.
- Recalculating during the journey with actual costs, contributions and realised profit (RF-CAL-11, formulas 25–28): SPEC-018, which reuses this spec's formula definition.
- Limits on simulations per plan (RF-CAL-13): TBD in PRD (Q-15).
- Validating the formulas against Efetive's original calculator: Q-09. Validating the capital-gains rule, including deductible costs and exemptions: Q-10. This spec implements the formulas as written.
- Buying to rent: excluded by the PRD (D-05).
- The Price amortization system, and any choice between systems: excluded by D-35.
- Benchmarks other than the CDI (Selic, savings accounts): excluded by D-36.
- Looking up ITBI rates or bases by municipality. The user enters them.
- Sharing a simulation with a client, or exporting it as a PDF. Not in the PRD.
- Checking financing eligibility against the Caixa normativo (RF-ANA-08): TBD in PRD (Q-18).

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-014-01 | **The compound monthly rate is the headline figure, with the simple average beside it** (D-34). | The simple average only, as in the original presentation | The simple average overstates the monthly return (5.9% against 4.9% compound in the accelerated example), and CDI rates are compound, so comparing the simple average with the CDI flatters every deal. Showing both keeps the link with the original presentation. |
| DL-014-02 | **SAC only** (D-35). | Offer SAC and Price | Price needs another set of formulas, and another validation under Q-09, for a choice the PRD made unnecessary. Caixa's real-estate financing commonly uses SAC. |
| DL-014-03 | **CDI benchmark at the equivalent monthly rate** (D-36). | Selic; savings accounts; a fixed-income rate the user enters | The CDI is the standard benchmark Brazilian investors compare against. Converting it with `(1 + CDIa)^(1/12) − 1` keeps the comparison compound against compound, consistent with DL-014-01. |
| DL-014-04 | **A saved simulation stores inputs and parameters, and recomputes results; it does not store results.** *(Spec-level.)* | Store the computed results | Stored results would freeze any formula bug and contradict a corrected engine. If Q-09 or Q-10 changes a formula, stored results would disagree with what the screen computes for the same inputs. |
| DL-014-05 | **The parameter values in force are copied into the simulation when it is saved.** *(Spec-level.)* | Apply the current defaults and CDI when it is reopened | Applying current defaults makes yesterday's simulation silently show different numbers, so an advisor could not reproduce the figures they showed a client. |
| DL-014-06 | **When `ns` > `N`, instalments stop at `N`.** *(Spec-level; the PRD formulas assume `ns` ≤ `N`.)* | Refuse `ns` > `N`; apply formula 17 literally | Applied literally beyond `N`, the formula gives a negative balance and negative interest. Refusing would block a valid case: a short loan on a property held for longer. Stopping at `N` is what actually happens to the loan. |
| DL-014-07 | **Saved simulations are private to their creator.** *(Spec-level.)* | Share them with every member of the creator's office | The PRD never says simulations are office data (RF-CON-17 lists clients, profiles and journeys). Making them shared would expose a member's personal searches to the office, and keep them in the office after the member leaves. A simulation reaches a client through a journey (SPEC-016). |
| DL-014-08 | **The CDI updates automatically from the Banco Central series, with a manual fallback for the admin.** *(Spec-level; RF-CAL-12 does not say who updates it.)* | The admin types it in every month | A manual-only update fails silently the first month someone forgets, and every simulation then compares against a stale CDI. The fallback covers an outage of the source. |
| DL-014-09 | **The CDI comparison uses before-tax `RMs` against the gross CDI, and says so** (formula 12 literally). | Compare after-tax return against after-tax CDI | An after-tax CDI needs the fixed-income tax table, which the PRD does not specify and which depends on the holding period. Labelling the comparison keeps it honest without inventing a rule. |
| DL-014-10 | **`cL` is fixed at 0 for modalities without an auctioneer, and the mapping of modalities to auctioneers is configuration.** *(Spec-level.)* | Always editable with a 0 default; a mapping coded into the software | A field that is always editable invites a commission on direct sales, which have no auctioneer. The PRD does not say which Caixa modalities have an auctioneer, so making the mapping configuration lets it be corrected without a release. |
| DL-014-11 | **Implement the PRD's own formulas now, behind one definition, with the worked example as a test** (D-22). | Wait for Efetive's calculator | Waiting blocks F1 on an external input with no date. Having one definition and an example test turns a later correction into a single change, checked against both examples. |
