# SPEC-013 — Investor Profile & Radar

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#13](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/13) |
| **PRD source** | [Análise pré-arremate](RF-Análise-Pré-Arremate) (RF-PER-01–04, RF-RAD-01–07), [Notificações](RF-Notificações) (RF-NOT-06), [Requisitos não funcionais](Requisitos-Não-Funcionais) (RNF-01, RNF-03), [Decisões](Questões-em-Aberto-e-Decisões) (D-10, D-15, D-16, D-30, D-37, D-51) |
| **Depends on** | [SPEC-004](SPEC-004-Caixa-Daily-Import), [SPEC-005](SPEC-005-Public-Search-Property-Page), [SPEC-008](SPEC-008-Email-Notifications-Digest), [SPEC-011](SPEC-011-Offices-Members-Clients), [SPEC-014](SPEC-014-Viability-Calculator), [SPEC-015](SPEC-015-Manual-Legal-Analysis) |
| **Required by** | [SPEC-016](SPEC-016-Acquisition-Journey) |
| **Milestone** | M4 |

# Description

The investor profile records what a client wants to buy. The *Radar* checks every day's Caixa data against each active profile and gives the advisor a ranked list of opportunities, separating what is new today from what has changed.

The constraint that shaped this spec is that **the match must be explainable and reproducible by hand** (D-16). The PRD rules out machine learning and fixes both the exclusion criteria and the weights (D-30). An advisor who asks "why is this 56%?" must get an answer they can check on paper. This spec reproduces the rule exactly. Where the rule is silent on an edge case (a property with no appraisal value, a profile with neighborhoods for only some of its cities). Unknown occupancy is not one of them: it follows the rule shared with search (D-51), it chooses the reading that never inflates a score and logs it.

The second tension is between "new" and "changed". The Radar exists so an advisor does not miss an opportunity. It is only useful if the list is not swamped by properties the advisor has already seen or discarded. The rules below define precisely which properties count as new, which as changed, and how a discarded property returns. They are written against the last *successful* run, not the calendar, so a failed import day neither loses an opportunity nor duplicates one.

# Business rules

## Investor profile

| ID | Rule |
|---|---|
| BR-013-01 | A **Profile** belongs to one client of one conductor (SPEC-011, BR-011-01). For an office that means one of its clients, including a pending client (SPEC-011, BR-011-17). For a self-advised investor it means the investor themselves. The conductor owns the profile. (RF-PER-01, D-10) |
| BR-013-02 | A profile has: one or more **cities**, each identified by city and state; optionally, **neighborhoods** within each city; one or more **property types**; a **maximum price** (greater than zero); a **minimum discount** on the appraisal value (0% to 100%); whether it **accepts an occupied property**; an **objective** (residential or investment); whether it **needs financing**; and an optional name to tell profiles apart. (RF-PER-01, D-15) |
| BR-013-03 | Neighborhoods are chosen from the neighborhoods known for that city in the Caixa data (SPEC-005). (RF-PER-01) |
| BR-013-04 | A client can have several profiles. (RF-PER-02) |
| BR-013-05 | A profile can be paused and reactivated without being deleted. A paused profile is not evaluated and generates no notifications. It keeps its history: which properties it has seen, and which it has discarded. (RF-PER-03) |
| BR-013-06 | Any member of the owning office, or the self-advised investor for their own profiles, can create, edit, pause, reactivate and delete profiles. Searchers have no profiles. (RF-PER-01, D-10) |
| BR-013-07 | An investor sees every profile each office created for them, labelled with the office's name, and cannot change any of them. The server refuses every write by the investor. The investor does not see Radar results. Once a link ends, the investor no longer sees that office's profiles (SPEC-011, BR-011-26). (RF-PER-04) |
| BR-013-08 | The objective is stored and displayed, but it does not affect the match score, because the PRD's match rule does not use it. (RF-PER-01, D-30) |

## Match rule (*encaixe*)

| ID | Rule |
|---|---|
| BR-013-09 | The match is computed by the fixed rules below, with no machine-learning model and no per-office weights. (RF-RAD-02, D-16) |
| BR-013-10 | For matching, a property's **price** is the minimum price of its current sale phase. Its **discount** is `1 − price ÷ appraisal value`. (RF-RAD-02) |
| BR-013-11 | **Exclusion.** A property is left out of a profile if any of these holds: its city is not one of the profile's cities; its price is above the profile's maximum price; the profile does not accept an occupied property and the property is known to be occupied (a property whose occupancy is unknown is not excluded, BR-013-15); the profile needs financing and the property does not accept financing. (RF-RAD-02, D-30, D-51) |
| BR-013-12 | **Scoring.** Each criterion scores from 0 to 1. **Discount** (weight 40%): 1 if the discount is greater than or equal to the profile's minimum, otherwise discount ÷ minimum discount. **Property type** (30%): 1 if the type is in the profile, otherwise 0. **Neighborhood** (20%): 1 if the neighborhood is in the profile, or if the profile defines no neighborhoods, otherwise 0. **Price slack** (10%): `1 − (price ÷ maximum price)`, limited to between 0 and 1. (RF-RAD-02, D-30) |
| BR-013-13 | `Match = Σ(weight × score) ÷ Σ(weights)`, expressed from 0% to 100%. All four criteria are always counted, so the denominator is 100%. (RF-RAD-02, D-30) |
| BR-013-14 | **Neighborhood per city.** "The profile defines no neighborhoods" is evaluated for the property's city. A property in a profile city for which no neighborhoods were chosen scores 1 on neighborhood. (RF-RAD-02) |
| BR-013-15 | **Edge cases.** The discount score is limited to between 0 and 1, so a negative discount (price above appraisal value) scores 0. A property with no appraisal value scores 0 on discount. A property whose occupancy is unknown **passes** the occupancy criterion, the same rule as search (SPEC-005, BR-005-11), and the opportunity is clearly labelled "ocupação não informada" (D-51). Neighborhood names are compared ignoring case and accents. (RF-RAD-02) |
| BR-013-16 | The match is displayed as a whole percentage, rounding halves up. Ordering uses the unrounded value. Ties are broken by higher discount, then by the earliest upcoming sale date. (RF-RAD-03) |

## Daily run

| ID | Rule |
|---|---|
| BR-013-17 | The Radar runs once a day, right after the daily Caixa import completes successfully (the "daily update complete" signal, SPEC-004, BR-004-23), against every active profile and only against properties currently available. (RF-RAD-01, RNF-01) |
| BR-013-18 | If the day's import fails, the Radar does not run that day. The previous results stay visible, labelled with the date of the data they were computed from. The next successful run compares against the last successful run, so a property that appeared in between is neither missed nor shown twice. (RF-RAD-01, RNF-03) |
| BR-013-19 | When a profile is created, edited or reactivated, it is evaluated at once against the current data to set its **baseline**. Baseline entries are not marked "new today" or "changed", and they are not notified. (RF-RAD-01, RF-RAD-03) |
| BR-013-20 | A run's date is its date in Brasília time. The Radar view shows the date and time of the Caixa data it used. (RF-RAD-03, RNF-10) |

## Opportunities

| ID | Rule |
|---|---|
| BR-013-21 | For each profile, the opportunity list holds every available property not excluded by BR-013-11, ordered by match, in three sections: **new today**, **changed**, and the rest. Discarded properties are hidden (BR-013-26). (RF-RAD-03) |
| BR-013-22 | **Relevant changes** are the change entries the import records (SPEC-004, BR-004-25 and BR-004-26) for the Import Runs since the last successful Radar run: started accepting financing; started accepting FGTS; price dropped; modality or round changed (for example from 1st to 2nd auction, or to direct sale); new date; became unavailable. The Radar does not compare property data itself, so it and the digest report the same changes (SPEC-004, DL-004-08). The import's *new* and *returned* entries are not relevant changes here; whether a property is new for a profile is decided by BR-013-23. (RF-RAD-04) |
| BR-013-23 | **New today**: a property in today's list that has never been in this profile's list before (baseline included) and has no relevant change. (RF-RAD-03) |
| BR-013-24 | **Changed**: a property in today's list with at least one relevant change, or one that was in the previous list and became unavailable. Each changed opportunity names its changes, with old and new values. A property that enters the list *because of* a relevant change (for example, it now accepts financing for a profile that needs financing) is shown as changed, not new. (RF-RAD-03, RF-RAD-04) |
| BR-013-25 | A property that became unavailable appears under "changed" only in the run that detected it. After that it leaves the list. (RF-RAD-04, RF-BUS-03) |
| BR-013-26 | A member can **discard** a property from a profile. It then stays hidden from that profile. It returns, under "changed", only after a relevant change other than "became unavailable". Discarding is per profile and does not affect the conductor's other profiles. (RF-RAD-06) |
| BR-013-27 | Each opportunity offers one-tap access to the viability calculator pre-filled with the property (SPEC-014, BR-014-02) and to the conductor's legal analysis of the property (SPEC-015, BR-015-07). (RF-RAD-07) |

## Notifications

| ID | Rule |
|---|---|
| BR-013-28 | New and changed opportunities feed the **daily digest** (SPEC-008), sent after the import and the Radar. They are never sent as individual messages. (RF-RAD-05, RF-NOT-06, D-37) |
| BR-013-29 | For an office's profiles, every current member of the office receives the Radar section, subject to each member's own notification preferences (SPEC-008). For a self-advised investor's profiles, the investor receives it. Investors do not receive Radar notifications for profiles an office created for them. A removed member stops receiving them from the moment of removal. (RF-RAD-05) |
| BR-013-30 | Paused profiles, baseline entries and discarded properties generate no notifications. A day without a Radar run (BR-013-18) has no Radar section in the digest. (RF-RAD-05, RNF-03) |

## Isolation

| ID | Rule |
|---|---|
| BR-013-31 | Profiles, opportunity lists and discards are visible only to the owning conductor, plus the read-only profile view of BR-013-07. Two offices serving the same investor have independent profiles, lists and discards, and neither sees the other's (SPEC-002). (RF-PER-01, RNF-16) |

# Acceptance Criteria

Worked example. Profile: cities Natal/RN, with neighborhood Ponta Negra, and Parnamirim/RN, with no neighborhoods. Types: house and apartment. Maximum price R$ 200,000. Minimum discount 40%. Does not accept an occupied property. Needs financing.

| Property | City / neighborhood | Type | Price | Appraisal | Occupied | Financing | Expected |
|---|---|---|---|---|---|---|---|
| P1 | Natal / Ponta Negra | House | 160,000 | 320,000 | No | Yes | 40 + 30 + 20 + 2 = **92%** |
| P2 | Natal / Lagoa Nova | Apartment | 180,000 | 240,000 | No | Yes | 25 + 30 + 0 + 1 = **56%** |
| P3 | Natal / Ponta Negra | Land | 100,000 | 250,000 | No | Yes | 40 + 0 + 20 + 5 = **65%** |
| P4 | Parnamirim / Centro | House | 150,000 | 200,000 | No | Yes | 25 + 30 + 20 + 2.5 = **77.5%, displayed as 78%** |
| P5 | Mossoró / Centro | House | 100,000 | 300,000 | No | Yes | Excluded (city) |
| P6 | Natal / Ponta Negra | House | 210,000 | 400,000 | No | Yes | Excluded (price) |
| P7 | Natal / Ponta Negra | House | 150,000 | 300,000 | Yes | Yes | Excluded (occupied) |
| P8 | Natal / Ponta Negra | House | 150,000 | 300,000 | No | No | Excluded (financing) |
| P9 | Natal / Ponta Negra | House | 200,000 | 400,000 | No | Yes | 40 + 30 + 20 + 0 = **90%** (price equal to maximum is not excluded) |

- [ ] The Radar produces exactly the matches in the worked-example table, and the list order is P1, P9, P4, P3, P2.
- [ ] P4 scores 1 on neighborhood because Parnamirim has no neighborhoods in the profile, although the profile defines neighborhoods for Natal.
- [ ] A property priced above its appraisal value scores 0 on discount, not a negative number. A property with no appraisal value scores 0 on discount and still appears if no exclusion applies.
- [ ] A property with unknown occupancy is not excluded by a profile that does not accept occupied properties, and the opportunity shows the label "ocupação não informada", the same label search uses (D-51).
- [ ] The Radar runs only after a successful import and covers only available properties. A property whose sale date has passed is never listed as an opportunity.
- [ ] Day 1's import fails: no Radar run, no Radar section in the digest, and the lists still show day 0's results with day 0's data date. Day 2's import succeeds: a property first published on day 1 appears as new today, exactly once.
- [ ] A property moves from 1st to 2nd auction with a lower price. It appears under "changed" listing "modality or round changed" and "price dropped", with old and new values, the same entries SPEC-004 recorded for that property.
- [ ] A property that starts accepting financing enters a needs-financing profile's list under "changed", not "new today".
- [ ] A property in the previous list that becomes unavailable appears under "changed" in that run only, and is gone from the list the next day.
- [ ] A discarded property stays hidden while unchanged. It reappears under "changed" after its price drops. It does not reappear when it only becomes unavailable.
- [ ] Discarding a property in profile A leaves it visible in profile B of the same client.
- [ ] Creating a profile shows its matches at once, with no "new today" marks and no notification. The next daily run marks only properties that newly entered.
- [ ] A paused profile is skipped by the run and generates no digest entries. On reactivation it gets a fresh baseline, and its earlier discards still apply.
- [ ] A Radar run finishing at 02:30 UTC is labelled with the previous day's date (Brasília time).
- [ ] Every member of the office receives the profile's Radar section unless they turned it off in their preferences. A member removed today does not receive tomorrow's.
- [ ] The investor (F2) sees the profiles each of their offices created, labelled by office, cannot edit them (refused by the server), and sees no Radar results.
- [ ] Two offices with the same investor each have their own profiles and lists. Neither can read the other's profiles or discards, even with a request crafted directly against the server.
- [ ] A self-advised investor creates their own profile and receives its Radar section in their digest.
- [ ] From an opportunity, one tap opens the calculator pre-filled with the property's appraisal value, price and modality, and one tap opens the conductor's analysis of the property.
- [ ] The objective field can be changed from residential to investment without changing any match score.

# Out of Scope

- Starting a journey from an opportunity (RF-RAD-08): SPEC-016.
- Building, scheduling and delivering the daily digest: SPEC-008. This spec supplies its Radar content.
- The Caixa import, availability, and detecting changes in property data (the change entries the Radar reads): SPEC-004.
- The calculator (SPEC-014) and the legal analysis (SPEC-015). This spec only links to them.
- Scoring by machine learning, or weights configurable per office: excluded by D-16 and D-30.
- Investors seeing Radar opportunities. The PRD grants them only the profiles (RF-PER-04).
- A list of discarded properties, or undoing a discard. Not in the PRD.
- Limits on the number of profiles per plan. Not defined in the PRD (Q-15).
- The property dossier with human review (RF-ANA-07): TBD in PRD (Q-17).
- Checking a property against the Caixa normativo for financing approval (RF-ANA-08): TBD in PRD (Q-18). "Needs financing" uses only the payment methods Caixa publishes for the property.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-013-01 | **The match uses fixed rules with fixed weights: 40% discount, 30% type, 20% neighborhood, 10% price slack** (D-16, D-30). | A learned model; weights configurable per office | A learned model cannot answer "why this score?", which is the whole point for an advisor presenting options to a client. Per-office weights would make the same property score differently for the same client depending on which office looks, and nobody could reproduce a score by hand. |
| DL-013-02 | **Price is the minimum price of the current sale phase.** *(Spec-level.)* | The 1st-auction price; the lowest price across all phases | A property in its 2nd auction is sold at the 2nd-auction price, so using the 1st-auction price would wrongly exclude it on maximum price. Using the lowest future price would promise a discount that is not on offer yet. It also matches the price the property page and the calculator show. |
| DL-013-03 | **"The profile defines no neighborhoods" is evaluated per city.** *(Spec-level; the PRD's wording is ambiguous.)* | A global reading: once any neighborhood is defined, every other city scores 0 | Under the global reading, a profile for "Ponta Negra in Natal, or anywhere in Parnamirim" would mark every Parnamirim property as a neighborhood mismatch. That contradicts what the advisor typed. |
| DL-013-04 | **The discount score is limited to between 0 and 1.** *(Spec-level.)* | Apply `discount ÷ minimum` literally | Literally, a negative discount gives a negative score, and so a match below 0% outside the PRD's stated 0 to 100% range. The clamp mirrors what the PRD already does for price slack. |
| DL-013-05 | **A missing appraisal value scores 0 on discount; the criterion is not dropped from Σ(weights).** *(Spec-level, conservative.)* | Exclude the criterion from both sums; exclude the property | Dropping the criterion would rank a property with no data above a property with a real 35% discount. Excluding the property would hide a possibly good opportunity because of a gap in Caixa's data. |
| DL-013-06 | **A property whose occupancy is unknown passes the occupancy criterion and is labelled "ocupação não informada". Search and the Radar use the same rule** (D-51, replaces the spec-level reading). | Treat unknown as occupied; exclude it in search but keep it in the Radar (the earlier split) | The rule excludes a property only when it "está ocupado". Treating unknown as occupied would silently hide properties on the strength of missing data. Showing the label lets the advisor judge. With different rules, the same property could appear in an advisor's Radar but not in the search the advisor uses to check it, and the two would disagree about the same fact (SPEC-005, DL-005-03). |
| DL-013-07 | **New and edited profiles get an immediate baseline that is not notified.** *(Spec-level.)* | Wait for the next daily run | Without a baseline, a new profile shows nothing until tomorrow, and then flags every match as "new today". That floods the digest and buries the properties that are actually new. |
| DL-013-08 | **A property that starts matching because of a relevant change is shown as changed, not new.** *(Spec-level.)* | Only properties already in the list can be "changed" | The PRD's own example of a change ("passou a aceitar financiamento") is mostly useful to profiles that need financing, for which the property was excluded before the change. Calling it "new" would hide why it appeared. |
| DL-013-09 | **No Radar run on a failed import day; comparisons are against the last successful run.** *(Spec-level, from RNF-03.)* | Run on yesterday's data; compare against the previous calendar day | Running on stale data repeats yesterday's list as if it were today's. Comparing against the calendar day would lose every property published on the failed day. |
| DL-013-10 | **Every office member receives the Radar section, subject to their own preferences.** *(Spec-level.)* | Only the member who created the profile; a designated member | A designated member would be a role, which D-09 forbids. Limiting it to the creator breaks when that person leaves. Personal preferences (SPEC-008) let anyone opt out. |
| DL-013-11 | **Ties are broken by higher discount, then earliest upcoming sale date.** *(Spec-level.)* | Arbitrary or storage order | Without a tiebreaker, equal scores reorder from day to day, which reads as change where there is none. |
| DL-013-12 | **The Radar consumes the import's change entries and keeps no snapshot comparison of its own** (SPEC-004, BR-004-26; SPEC-004, DL-004-08). *(Spec-level.)* | The Radar compares each property with its state in the previous import | Two comparisons can disagree on what changed, so an advisor's Radar and a searcher's favorite alert would report different things about the same property on the same day. The change entries also stay correct across a failed import day, since a failed run records none (SPEC-004, BR-004-10). |
