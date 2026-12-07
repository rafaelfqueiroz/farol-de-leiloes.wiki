# SPEC-005 — Public Search & Property Page

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#5](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/5) |
| **PRD source** | [Análise pré-arremate](RF-Análise-Pré-Arremate#busca-de-imóveis) (RF-BUS-02, RF-BUS-04, RF-BUS-06, RF-BUS-12), [Contas, papéis e planos](RF-Contas-e-Planos) (RF-CON-20), [Requisitos não funcionais](Requisitos-Não-Funcionais) (RNF-27), [Decisões](Questões-em-Aberto-e-Decisões) (D-51, D-64, D-65) |
| **Depends on** | [SPEC-004](SPEC-004-Caixa-Daily-Import) |
| **Required by** | [SPEC-006](SPEC-006-Natural-Language-Search), [SPEC-007](SPEC-007-Favorites-Saved-Filters-Reminders), [SPEC-013](SPEC-013-Investor-Profile-Radar), [SPEC-014](SPEC-014-Viability-Calculator), [SPEC-015](SPEC-015-Manual-Legal-Analysis) |
| **Milestone** | M1 |

# Description

Search is the product's front door. It answers P1, finding Caixa properties without combing through the bank's site. It is also the only feature a person can use before creating an account. The PRD made search and property pages **public** (D-29, RF-BUS-12). Everything that remembers something about the person (favorites, saved filters, alerts, reminders, the calculator) needs an account. This spec draws that line and states the filtering, sorting and property-page rules every later feature builds on: the Radar's eligibility checks, the calculator's pre-filled data and the legal analysis all start from a property found here.

One constraint shaped the filtering rules: **not every property has every attribute known at all times.** Payment methods, occupancy and photos come from Caixa detail pages, which are collected under a daily budget (SPEC-004, BR-004-18). A newly listed property can be searchable for a day or more with those fields **unknown**. Search therefore never presents an unknown value as a match: a filter on property type or payment methods returns only properties known to satisfy it. **Occupancy is the one exception**: a property whose occupancy is unknown passes an occupancy filter and is clearly labelled "ocupação não informada", the same rule the Radar applies (D-51, SPEC-013). The property page says what is still pending rather than leaving a gap that looks like "no".

The other constraint is legal. The platform shows Caixa properties but does not sell them. Bids and payments happen in Caixa's official channels (PR-03), and the page must say so (RNF-27).

# Business rules

## Access

| ID | Rule |
|---|---|
| BR-005-01 | Search, results and property pages can be used without an account or sign-in (RF-BUS-12, RF-CON-20, D-29). The one exception on the property page is opening the matrícula (BR-005-28). Natural-language search is not part of this spec: it is governed by SPEC-006 and limited to members of an office with the advisor plan in effect (D-64). |
| BR-005-02 | Visitors can see the actions that need an account (favorite, save filter, turn on alerts, create a reminder, open the viability calculator); each action is shown once the feature behind it exists (owner decision, 2026-12-06). Using one of them asks the visitor to sign in or create an account, and nothing is saved for a visitor (RF-BUS-12, RF-CON-20). |
| BR-005-03 | When a visitor signs in or creates an account from that prompt, they return to the search or property page they were on, with the same filters. |
| BR-005-04 | The server refuses account-only operations from unauthenticated requests, whatever the interface shows (RF-CON-20; SPEC-002). |
| BR-005-05 | Nothing in this spec depends on plan or persona. Visitors and every persona get the same search, results and property pages (RF-BUS-12). Opening the matrícula depends only on being signed in, never on plan or persona (BR-005-28). |

## Results

| ID | Rule |
|---|---|
| BR-005-06 | Results contain only active properties (SPEC-004, BR-004-16). There is no option to include inactive ones (RF-BUS-02). |
| BR-005-07 | Available filters: state, city, neighborhood, property type, sale modality, price range, minimum discount over appraisal, accepted payment methods (own resources, FGTS, financing) and occupancy status (occupied or unoccupied) (RF-BUS-02). |
| BR-005-08 | Different filters combine with AND. Within a filter that takes several values (cities, neighborhoods, property types, modalities), a property matches if it has any of the selected values. For payment methods, a property matches only if it accepts **every** selected method (RF-BUS-02). |
| BR-005-09 | City choices depend on the selected state, and neighborhood choices on the selected cities. Choices come from active properties (RF-BUS-02). |
| BR-005-10 | The price range applies to the current minimum price, and the minimum discount to the discount, both as defined in SPEC-004 (BR-004-13, BR-004-14) (RF-BUS-02). |
| BR-005-11 | When a filter on property type or payment methods is set, properties whose value for that attribute is **unknown** are excluded (RF-BUS-02). When an occupancy filter is set, a property whose occupancy is unknown is **not excluded**: it passes whichever occupancy value was selected, and is labelled per BR-005-27 (RF-BUS-02, D-51). |
| BR-005-12 | Results can be sorted by price (lowest first or highest first), by discount (highest first) and by auction date (soonest first) (RF-BUS-04). |
| BR-005-13 | The date sort uses the date of the current round (SPEC-004, BR-004-13). Properties without a date (open-ended rounds) come after all dated ones. Ties on any sort are broken by Caixa property number, so pages never repeat or skip a property (RF-BUS-04). |
| BR-005-14 | The default sort is auction date, soonest first (RF-BUS-04). |
| BR-005-15 | Results show the total number of matching properties and are paginated (RF-BUS-02). |
| BR-005-16 | Each result shows the main photo (or a placeholder), property type, neighborhood and city, current minimum price, appraisal value, discount, modality and the current round's date (RF-BUS-04). |
| BR-005-17 | The search page and the property page show the date and time of the last successful daily update in Brasília time (SPEC-004, BR-004-24) (RNF-02). |

## Property page

| ID | Rule |
|---|---|
| BR-005-18 | The property page shows: photos, description, address, appraisal value, current minimum price, discount, modality, sale rounds with their dates, accepted payment methods, expense rules, and access to the matrícula and the edital (RF-BUS-06). |
| BR-005-19 | For properties with more than one round (for example SFI auctions with 1st and 2nd rounds), the page lists every round with its minimum price and date in Brasília time, and highlights the current round (RF-BUS-06). |
| BR-005-20 | The expense rules state who pays IPTU and condominium fees, as published by Caixa for that sale. If Caixa has not published them, the page says "not informed", never a guessed default (RF-BUS-06). |
| BR-005-21 | The matrícula and edital open from the page through the platform's stored copies (SPEC-004, BR-004-22), subject to BR-005-28 for the matrícula. If a document is not available, the page says so (RF-BUS-06). |
| BR-005-22 | Any field still **unknown** (SPEC-004, BR-004-15) is shown as "not yet available". It is never shown as empty, zero, "no" or "unoccupied" (RF-BUS-06). |
| BR-005-23 | The page of an inactive or unavailable property is still reachable by its address. It is clearly marked as no longer available for sale, shows the last known data, and does not appear in search results (RF-BUS-06, RF-BUS-03). |
| BR-005-24 | A property number the platform has never imported shows a "not found" page (RF-BUS-06). |
| BR-005-25 | The property page states that the platform does not place bids or make payments to Caixa, and links to the property's page on Caixa's official site for that purpose (RNF-27). |
| BR-005-26 | The property page links to the account features that start from a property: favorite and reminder (SPEC-007), viability calculator (SPEC-014) and legal analysis (SPEC-015). Each link is shown once the feature behind it exists (owner decision, 2026-12-06). This spec defines only the links, and their access follows BR-005-02 (RF-BUS-12). |
| BR-005-27 | A property whose occupancy is unknown shows the label "ocupação não informada" on its search result and on its page, in place of the generic "not yet available" of BR-005-22. The label is never replaced by "occupied" or "unoccupied". (RF-BUS-06, D-51) |
| BR-005-28 | The matrícula can be opened by **any signed-in account with a confirmed e-mail (BR-001-04), on any plan and in any role**. A visitor sees the matrícula action on the property page; using it invites the visitor to create an account or sign in, and afterwards returns them to the same property page. The server refuses a matrícula request that has no signed-in session, whatever the interface shows. The edital stays open to everyone (RF-BUS-06, RF-BUS-12, D-65). |

# Acceptance Criteria

- [ ] With no session, a visitor can search, change filters and sort, page through results and open any property page with no sign-in prompt. The visitor sees the matrícula action and the edital; opening the edital needs no sign-in.
- [ ] A visitor who clicks "favorite" is asked to sign in or create an account. After signing in they are back on the same property page, and nothing was saved before sign-in.
- [ ] A request to create a favorite with no credentials is refused by the server with "unauthorized", even when sent outside the interface.
- [ ] A signed-in searcher on any plan, a visitor and an advisor get identical results for the same filters.
- [ ] A visitor who tries to open a matrícula is invited to create an account or sign in, and lands back on the same property page. Any signed-in account, whatever its plan or role (a free account, an office member, an investor), can open it.
- [ ] A request for a matrícula file with no credentials is refused by the server with "unauthorized", even when sent outside the interface.
- [ ] Filter state = RN, cities = Natal and Parnamirim, type = house returns houses in either city and nothing outside RN.
- [ ] Payment methods = FGTS and financing returns only properties that accept both. A property accepting only FGTS is excluded.
- [ ] A property whose payment methods are **not yet collected**, or collected with none published, is excluded when any payment-method filter is set, and included when none is.
- [ ] Occupancy = unoccupied returns the unoccupied properties and also a property whose occupancy is unknown, and that property shows "ocupação não informada" in the result and on its page, never "desocupado". Occupancy = occupied behaves the same way for unknown properties. A property type or payment-method filter still excludes properties with that attribute unknown.
- [ ] Minimum discount = 40% excludes a property at 39.9% and includes one at 40.0%, using the platform-computed discount.
- [ ] An SFI property drops out of a "maximum price R$ 150.000" filter while its 1st-round price is R$ 192.622, and appears from the 1st round's date and time (Brasília) when the 2nd-round price of R$ 140.000 becomes current.
- [ ] An SFI property whose 2nd round is today at 10h00 Brasília appears in results at 09h59 and is gone at 10h00. Its page then shows the "no longer available" notice.
- [ ] Sorting by auction date puts direct online sales (no date) after all dated properties. Paging through the whole result set with any sort returns each property exactly once.
- [ ] The neighborhood list for Natal contains only neighborhoods that have active properties in Natal.
- [ ] After a failed import day, the "last updated" time on search and property pages still shows the previous successful update.
- [ ] A property page with expense rules not yet published shows "not informed" for IPTU and condominium.
- [ ] A property page whose photos are not yet collected shows a placeholder and "not yet available", not a broken image.
- [ ] Each property page shows the statement that bids and payments happen only at Caixa, with a working link to the Caixa listing.
- [ ] A property marked unavailable a month ago still opens by URL, with the "no longer available" notice and its last known data.
- [ ] An unknown property number shows the "not found" page.
- [ ] Dates on results and property pages show Brasília time even when the visitor's device is set to another time zone.

# Out of Scope

- Natural-language search (SPEC-006). It is not public: it is for members of an office with the advisor plan (D-64).
- Favorites, saved filters and reminders behavior (SPEC-007). Alerts (SPEC-008). This spec covers only their entry points.
- Plan-based limits on account features (favorites, saved filters, alerts, simulations): TBD in PRD (Q-15).
- Sign-in, sign-up and account rules (SPEC-001). Server-side permission framework (SPEC-002).
- Response-time, availability, mobile and accessibility targets (SPEC-003). This spec relies on them and does not restate them.
- Search by free-text keyword, map view, or comparing properties side by side. None of these is in the PRD.
- Property fit (*encaixe*) scores and Radar lists (SPEC-013).
- Interpreting the edital or matrícula contents (SPEC-015, SPEC-024).
- Placing bids or making payments, which the platform never does (RNF-27).

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-005-01 | **Search and property pages are public and not tied to any plan. Natural-language search is not part of this spec and is not public** (updated 2026-12-01, D-64). | Require sign-in to search. Keep natural-language search public (the original wording of this row). | D-29 and RF-BUS-12 make RF-BUS-01 to RF-BUS-04 and RF-BUS-06 public. Gating them would contradict the PRD and close the front door P1 is about. Natural-language search left this range: the owner limited it to members of offices with the advisor plan because each interpretation is a paid AI call (D-64, SPEC-006 DL-006-08). |
| DL-005-02 | **Selected payment methods combine with AND.** | OR: the property accepts any of the selected methods. | A buyer selects the methods they intend to use. Someone planning to use FGTS plus financing cannot buy a property that takes only one of them. OR would show properties they cannot buy the way they plan to. The cost: a buyer who means "either" must run two searches. |
| DL-005-03 | **Unknown values are excluded when property type or payment methods are filtered. Unknown occupancy is the exception: it passes the occupancy filter, labelled "ocupação não informada"** (D-51 for occupancy; the rest is spec-level). | Include every unknown, marked "unknown". Exclude unknown occupancy too (the earlier rule). Treat unknown as "no". | Including unknown payment methods makes "accepts financing" return properties that may not, and a buyer who skips the label bids on a property they cannot finance (fear "travar no fim", P2). Occupancy is different: Caixa's occupancy is often absent, excluding it hides properties the buyer might want to check, and the Radar already keeps them (SPEC-013), so search and Radar must not disagree. Treating unknown as "no" or "unoccupied" is false data. The other exclusions are temporary: the property appears once collected (SPEC-004, BR-004-19), and alerts report it then (SPEC-008, BR-008-16). |
| DL-005-04 | **The default sort is auction date, soonest first.** | Highest discount first. Most recently listed first. | The PRD sets no default. Date-first puts deadlines in front, and a missed date cannot be recovered, while a missed discount can still be found later. Logged so the product owner can change it. |
| DL-005-05 | **Pages of unavailable properties stay reachable, with a notice.** | Return "not found" once unavailable. | Favorites, reminders, legal analyses and journeys link to the property page after the sale. A "not found" page breaks all of them and loses the data the investor needs. RF-BUS-03 forbids showing them as *active*, not showing them at all. |
| DL-005-06 | **After signing in from a prompt, the visitor returns to where they were.** | Send them to the home page. | Being sent elsewhere loses the property or filter set that made them sign up, and they have to redo the search. It is a small addition with no conflict with the PRD. |
| DL-005-07 | **Natural-language search leaves this spec's public scope** (owner decision, 2026-12-01, issue #5 point e; D-64). BR-005-01 no longer lists it, and BR-005-05 holds without it. | Keep it public with abuse limits (the earlier rule). | The owner does not want AI costs from people who pay nothing; the only paid plan is the advisor plan, contracted by an office (SPEC-012). Search with filters and property pages stay public as before. SPEC-006 now owns the access rule. |
| DL-005-08 | **Any signed-in account can open the matrícula, on any plan; visitors get the account prompt** (owner decision, 2026-12-01, issue #5 point g; D-65, BR-005-28). | Admins only (the earlier rule). Everyone, with no sign-in. A paid plan. | The owner opened it to every signed-in account (before, only admins could). Visitors get the invitation to create an account. Enforced on the server, not only hidden in the interface. |
