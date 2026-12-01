# SPEC-006 — Natural-Language Search

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#6](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/6) |
| **PRD source** | [Análise pré-arremate](RF-Análise-Pré-Arremate#busca-de-imóveis) (RF-BUS-05, RF-BUS-12), [Contas, papéis e planos](RF-Contas-e-Planos) (RF-CON-22), [Decisões](Questões-em-Aberto-e-Decisões) (D-64) |
| **Depends on** | [SPEC-005](SPEC-005-Public-Search-Property-Page) |
| **Required by** | — |
| **Milestone** | M1 |

# Description

Natural-language search lets a person type what they want, for example "casa em Natal até 200 mil que aceite financiamento", and see the search filters filled in from it. It lowers the cost of a first search for someone who does not know Caixa's vocabulary (*licitação aberta*, *venda direta online*) or does not want to set nine filters one by one.

The PRD wording sets the key constraint: the person sees the filters filled **to review before searching** (RF-BUS-05). The interpretation is a suggestion, not a search. Interpreting free text is error-prone, and a silent misreading (wrong state, a price limit read as a minimum, a "near the beach" quietly dropped) would show plausible but wrong results that the person has no reason to doubt. So the feature shows exactly what it understood, says what it did not understand, never guesses a value it is unsure of, and leaves the search itself to the ordinary filtered search (SPEC-005). The same filters always give the same results, whether typed by hand or filled from a sentence.

Search is public (RF-BUS-12), but this feature is not: each interpretation is a paid AI call, and the owner does not want costs from people who pay nothing (D-64). It is available to members of an office whose advisor plan is in effect or still within its grace period after a lapse, and the server enforces that, not only the interface. Once the office turns read-only (grace over), it is locked. Visitors, plain searchers (free accounts), self-advised investors and investors linked to an office who are not members see it locked, with an invitation (visitors: create an account or sign in). The admin capability grants nothing. There are no individual Standard or Premium plans (SPEC-012). Ordinary filtered search (SPEC-005) stays public. Because only paying accounts reach it, abuse protection works per account.

# Business rules

| ID | Rule |
|---|---|
| BR-006-01 | A signed-in account that is a **member of an office whose advisor plan is in effect, or still within the grace period after a lapse**, can type a free-text description of the property they are looking for, in Brazilian Portuguese (RF-BUS-05, RF-CON-22, D-64). Once the office is read-only (grace over) the feature is locked for its members. Visitors, plain searchers (free accounts), self-advised investors and investors linked to an office who are not members cannot: the feature is shown locked, with an invitation (visitors: create an account or sign in), and the server refuses their interpretation requests whatever the interface shows (RF-CON-16, issue #220, PR #221). The admin capability grants nothing. Filtered search stays public (RF-BUS-12). |
| BR-006-02 | The interpretation fills only the filters defined in SPEC-005 (BR-005-07): state, city, neighborhood, property type, modality, price range, minimum discount, accepted payment methods and occupancy status (RF-BUS-05). |
| BR-006-03 | The filled filters are shown in the normal filter controls for review and editing. The search runs only when the person confirms it, never automatically after interpretation (RF-BUS-05). |
| BR-006-04 | An interpretation replaces the current filter set. Filters not mentioned in the description are cleared, not carried over from before (RF-BUS-05). |
| BR-006-05 | Every filled value must be a valid option of its filter. Cities and neighborhoods must exist among the properties the platform knows. Property type, modality, payment methods and occupancy must map to their fixed lists. A value that cannot be mapped is left unfilled (RF-BUS-05). |
| BR-006-06 | If a place name is ambiguous (for example a city name that exists in more than one state among the properties the platform knows, with no state given), the location is left unfilled, and the person is told which states have that city so they can choose (RF-BUS-05). |
| BR-006-07 | Amounts of money are read as Brazilian reais in the usual written forms ("200 mil", "1,5 milhão", "R$ 350.000"). "até X" sets the maximum price, "a partir de X" or "acima de X" sets the minimum, and "entre X e Y" sets both. A percentage tied to discount ("pelo menos 40% de desconto") sets the minimum discount (RF-BUS-05). |
| BR-006-08 | A city named without a state fills the state too, but only when the city is unambiguous (BR-006-06). Beyond that, no filter is filled unless the description states it. The interpretation adds no defaults (RF-BUS-05). |
| BR-006-09 | The parts of the description that could not be turned into a filter (for example number of bedrooms, "perto da praia", or a sort order) are listed to the person as "not applied" (RF-BUS-05). |
| BR-006-10 | If interpretation fails or takes longer than a configured time limit, the person is told it failed. The current filters stay as they were and no search runs (RF-BUS-05). |
| BR-006-11 | Descriptions longer than a configured maximum length are refused before interpretation. Interpretations per account are limited per time window, and the maximum description length is configurable (default 500 characters), both configurable. Over the limit, the person is told to wait or use the filters directly (RF-BUS-05). |
| BR-006-12 | A confirmed search runs through the same filtered search as SPEC-005, so its results are identical to setting the same filters by hand (RF-BUS-05). |
| BR-006-13 | The interpretation is checked against a maintained reference set of descriptions and expected filters (Acceptance Criteria). A change to the interpretation is released only if the whole reference set still passes (RF-BUS-05). |

# Acceptance Criteria

- [ ] A member of an office whose advisor plan is in effect can type a description, see the filters filled, and run the search.
- [ ] A visitor, a plain searcher, a self-advised investor, an investor linked to an office who is not a member, and an administrator without office membership see the natural-language field locked, with the invitation (visitor: create an account or sign in), and ordinary filtered search keeps working for them.
- [ ] An interpretation request from any of them, sent outside the interface, is refused by the server ("unauthorized" for no session, "forbidden" for a signed-in account without access) and the interpretation service is not called.
- [ ] When the office's plan lapses, the field stays available to its members during the grace period and becomes locked once the office is read-only (SPEC-012, D-47).
- [ ] Every row of the reference set below fills exactly the expected filters, and nothing else:

| Description | Expected filters | Reported as not applied |
|---|---|---|
| casa em Natal até 200 mil que aceite financiamento | type = house; state = RN; city = Natal; maximum price = R$ 200.000; payment = financing | — |
| apartamento desocupado em Recife, bairro Boa Viagem, com pelo menos 30% de desconto | type = apartment; state = PE; city = Recife; neighborhood = Boa Viagem; occupancy = unoccupied; minimum discount = 30% | — |
| imóveis em leilão SFI em Minas Gerais entre 150 e 300 mil | state = MG; modality = SFI auction; price R$ 150.000 to R$ 300.000 | — |
| venda direta em Curitiba que aceite FGTS | state = PR; city = Curitiba; modality = direct online sale; payment = FGTS | — |
| casa em Santa Rita com 3 quartos (with properties in both Santa Rita/PB and Santa Rita/MA) | type = house; location unfilled, with PB and MA offered | "3 quartos" |
| terreno barato perto da praia | type = land | "barato", "perto da praia" |

- [ ] After interpreting, the search has not run yet. Results appear only after the person confirms.
- [ ] With filters already set to state = SP and modality = open bidding, interpreting "casa em Natal" leaves exactly type = house, state = RN, city = Natal. SP and open bidding are cleared.
- [ ] A description naming a city the platform has no properties in leaves the city unfilled and lists it as not applied.
- [ ] The person can edit any filled filter before confirming, and the search uses the edited values.
- [ ] When the interpretation service is down, the person sees a failure message, the previous filters are unchanged, and no search with empty filters runs.
- [ ] A description over the maximum length is refused with a message, without calling the interpretation.
- [ ] An account exceeding the per-window limit is told to wait, and filtered search keeps working for it.
- [ ] Results of a confirmed interpreted search are identical, in content and order, to the same filters set by hand.
- [ ] Filters filled by interpretation can be saved as a saved filter like any other filter set (SPEC-007).

# Out of Scope

- The filters, sorting and results themselves (SPEC-005).
- Conversational search, follow-up questions, or refining by chat. The PRD asks for one description that fills the filters.
- Filters that do not exist in SPEC-005 (bedrooms, area, distance to places). Those parts are reported as not applied (BR-006-09), not supported.
- Filling the sort order from the description.
- Plan-based quotas on natural-language use (for example a monthly number per plan): TBD in PRD (Q-15). BR-006-11 is abuse protection, not a plan quota. Who has access at all is settled (D-64).
- Interpretation for visitors, free accounts and anyone outside an office with the advisor plan, including a limited free trial of it. The owner excluded them (D-64).
- Keeping a history of the descriptions people typed. Nothing in the PRD calls for it.
- Saving the description text as part of a saved filter. Saved filters store filter values (SPEC-007).

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-006-01 | **Fill and review, never search automatically** (RF-BUS-05). | Run the search right after interpreting. | Running straight away shows results for the system's reading of the sentence. If that reading was wrong, the person sees plausible results and has no reason to doubt them. The PRD wording "revisar antes de buscar" settles it. The extra click is the price of catching misreadings. |
| DL-006-02 | **An interpretation replaces the current filters.** | Merge into the current filters. | Merging produces filter sets nobody stated. "casa em Natal" typed over an earlier "SP" search would AND state = SP with city = Natal and return nothing, with no visible reason. Replacing makes the filters exactly what was described. |
| DL-006-03 | **Parts that could not be applied are shown, not silently dropped.** | Drop them quietly. | "terreno perto da praia" returning every plot in the state, with no sign "perto da praia" was ignored, is the silent misreading the description warns about. Showing it lets the person refine by hand. |
| DL-006-04 | **Ambiguous locations are left unfilled.** | Pick the most likely match (for example the most populous city of that name). | A wrong state sends the person to the wrong side of the country, with results that look valid. Asking costs one click. Guessing wrong costs trust in every later interpretation. |
| DL-006-05 | **Filled values are checked against the real option lists.** | Accept whatever text the interpretation produces. | Unchecked values ("Natal/RN", a neighborhood misspelled) match nothing and give an empty result that looks like "no properties". Checking keeps the review screen honest: anything shown as filled will actually filter. |
| DL-006-06 | **Abuse is limited by length and rate per account.** (Rewritten 2026-12-01: it used to say "with no account required", before D-64 and DL-006-08.) | No limit. Rate limit per visitor. | Even with office members only, a script or a shared login can run up a paid interpretation service. Length and rate limits keep it open to people and closed to bulk use. |
| DL-006-07 | **A fixed reference set guards every change to the interpretation.** | Check by hand. | Interpretation quality drifts silently when its logic or provider changes. A reference set turns "seems fine" into a pass/fail check, and the PRD's own example is its first row. |
| DL-006-08 | **Natural-language search is limited to members of an office with the advisor plan in effect (or in grace), enforced on the server** (owner decision, 2026-12-01, issue #5 point e; D-64, wording corrected 2026-12-01; server enforcement in issue #220, PR #221). | Public to visitors with rate limits (the original rule, RF-BUS-12). Any signed-in account, including free ones. A limited number of free uses. | Each interpretation is a paid AI call, and the owner does not want costs from people who pay nothing. The only paid plan is the advisor plan, contracted by an office (SPEC-012; there are no individual Standard or Premium plans), so access follows office membership and the office's plan state: in effect or grace, available; read-only, locked. The feature is shown locked, with an invitation, to everyone else, so it still works as a reason to register or subscribe. Ordinary filtered search and property pages stay public. Narrows D-29 and RF-BUS-12 for RF-BUS-05 only. |
