# SPEC-027 — Advisor Portfolio

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#27](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/27) |
| **PRD source** | [Portfólio do assessor](RF-Portfólio-do-Assessor) (RF-POR-01–05, RF-POR-07), [RNF](Requisitos-Não-Funcionais) (RNF-28), [Decisões](Questões-em-Aberto-e-Decisões) (D-32, D-34, D-40, D-41, D-52, D-57) |
| **Depends on** | [SPEC-016](SPEC-016-Acquisition-Journey), [SPEC-018](SPEC-018-Journey-Costs-Contributions), [SPEC-019](SPEC-019-Average-Phase-Durations) |
| **Required by** | — |
| **Milestone** | M8 |

# Description

Each advisor office can publish a public portfolio page showing its track record on the platform: average duration per phase, number of closed journeys, average realized monthly return of closed investment journeys, and the investors' ratings (RF-POR-01–05, D-40). The aim is to let a searcher compare advisors by real history and, eventually, hire one.

The constraint that shaped this spec is that **the page is public but the data behind it is the most private data on the platform** — clients' journeys and returns, which no other office may ever see (RNF-16). Everything shown must be an aggregate from which no client, property or journey can be identified (RNF-28). A small office with few closed journeys is where this breaks: an average return over two journeys, together with the knowledge that one of them is your neighbour's, is a disclosure. The PRD has not yet fixed the minimum number of journeys that makes the average safe (Q-25), so this spec makes it a configurable threshold with no default and shows nothing until it is set.

The second constraint is that the portfolio is an idea still being detailed. How a searcher hires an advisor (RF-POR-06, Q-22), and the rating rules (Q-24) are open. Whether appearing is optional is decided: the page is **opt-in** — public only after the office chooses to publish it, and it can unpublish at any time (D-57, which answers Q-23). This spec defines only what the PRD has decided and leaves the open points out.

# Business rules

## Page and privacy

| ID | Rule |
|---|---|
| BR-027-01 | Every advisor office has one portfolio page. The page is **public — readable without an account — only while the office has published it**; a new office starts unpublished, and so do all existing offices when the portfolio ships. While unpublished, anyone who requests the public page gets "not found", and no aggregate, rating or office name is returned (RF-POR-01, D-40, D-57). Self-advised investors have no portfolio. |
| BR-027-02 | The page shows the office name and only the aggregates of BR-027-04 to BR-027-09. It shows no client name, property, address, city, journey list, journey dates, per-journey figure, minimum, maximum or breakdown by any attribute (RF-POR-01, RNF-28). |
| BR-027-03 | Aggregates include only journeys conducted by the office. Data of other offices for the same clients never enters them (RNF-16, RNF-28). |

## Track record

| ID | Rule |
|---|---|
| BR-027-04 | The page shows the office's average duration per phase, computed exactly as SPEC-019 computes it for the office's journeys (RF-JOR-11), and only when the office has 5 or more closed journeys; below that, no average duration is shown (RF-POR-02, D-32). |
| BR-027-05 | The page shows the number of the office's closed journeys, counted with the same definition of "closed journey" SPEC-019 uses for its 5-journey threshold — completed or "encerrada sem venda"; journeys closed by a lost bid and cancelled journeys are not counted — so averages appear exactly when the count shown reaches 5 (RF-POR-03, D-32, D-52, D-41). |
| BR-027-06 | The average realized monthly return is computed over the office's closed investment journeys (closed as defined in SPEC-019, BR-019-03, and with a realized return: a journey closed "encerrada sem venda" has none and is left out, SPEC-018, BR-018-25, D-43; lost-bid and cancelled journeys are not closed journeys, D-52, D-41), before capital-gains tax as in the final statement, as the capital-weighted average of each journey's realized compound monthly return from its final statement (SPEC-018): Σ(invested capital × compound monthly return) ÷ Σ(invested capital) (RF-POR-04, D-34). |
| BR-027-07 | The average realized monthly return is shown only when the office has at least the configured minimum number of closed investment journeys with a realized return (BR-027-06). The minimum is a platform setting with **no default value**; while it is unset, the average return is shown for no office (RF-POR-04, RNF-28, Q-25). |
| BR-027-08 | Aggregates are recomputed from the current journey data; a correction to a closed journey's final statement (SPEC-018) is reflected in the next recomputation (RF-POR-02–04). |

## Ratings

| ID | Rule |
|---|---|
| BR-027-09 | After a journey conducted by an office is closed, the journey's investor can rate the office with a score and a comment, once per closed journey. "Closed" here has the meaning of BR-027-05: a journey closed by a lost bid or cancelled cannot be rated, since it is not part of the portfolio (D-52, D-41). The investor of a closed journey kept read-only after the relationship ended (SPEC-021) can also rate it (RF-POR-05). |
| BR-027-10 | Only the investor of that journey can rate it; office members, other investors and visitors cannot (RF-POR-05, RNF-12). |
| BR-027-11 | The page shows the average score and the comments. Comments are shown without the investor's name or account, without the journey, property or its dates, and without the date of the rating (RF-POR-05, RNF-28). |

## Publication

| ID | Rule |
|---|---|
| BR-027-12 | Any current member of the office can publish the portfolio page and unpublish it at any time, from the office's settings; both actions take effect for visitors immediately and are recorded with date and author.  (D-57, D-09, RF-POR-07). |
| BR-027-13 | Unpublishing hides the page without deleting anything: ratings, comments and aggregates are kept, ratings can still be given while unpublished, and publishing again shows them. The office's members see the page's publication state and a link when it is published (D-57). |

# Acceptance Criteria

- [ ] A newly registered office, and every office existing when the portfolio ships, is unpublished: a visitor requesting its page gets "not found" with no office name or aggregate.
- [ ] After a member publishes the page, a visitor without an account sees the office name, closed-journey count and whichever aggregates are enabled; after any member unpublishes it, the next visitor request gets "not found".
- [ ] Ratings given while the page is unpublished are kept and appear after the office publishes again; publish and unpublish are recorded with date and author.
- [ ] A member of another office cannot publish or unpublish this office's page.
- [ ] No portfolio page or response contains a client name, property, address, journey identifier, journey date or per-journey figure.
- [ ] An office with 4 closed journeys shows "4 closed journeys" and no average durations; after its 5th journey closes, the average durations appear and equal, phase by phase, the averages SPEC-019 shows in that office's journeys.
- [ ] Journeys an investor has with another office never change this office's aggregates.
- [ ] With the minimum-journeys setting unset, no office shows an average return, even one with 50 closed investment journeys.
- [ ] With the minimum set to N, an office with N − 1 closed investment journeys shows no average return and an office with N shows it.
- [ ] For two closed investment journeys — capital R$ 100.000 at 3,0% a month and R$ 50.000 at 1,5% a month — the average realized monthly return is 2,5%.
- [ ] Residential journeys and journeys in progress never enter the average return.
- [ ] A lost-bid journey and a cancelled journey are not counted in the closed-journey count and do not move an office from 4 to 5 closed journeys; the investor of such a journey cannot rate the office for it.
- [ ] An investment journey closed "encerrada sem venda" counts in the closed-journey count but not in the average return.
- [ ] The investor of a closed journey can rate the office once; a second rating attempt for the same journey is refused; a rating attempt on a journey in progress is refused.
- [ ] An office member's request to rate their own office is refused by the server.
- [ ] The page shows the average score and the comments, with no reviewer name, journey reference or date.
- [ ] Correcting a closed journey's realized sale price updates the office's average return at the next recomputation.

# Out of Scope

- How a searcher hires an advisor from the portfolio (RF-POR-06) — TBD in PRD (Q-22). The page has no hire or contact action.
- Rating scale, comment moderation, the advisor's right of reply, and editing or removing ratings (Q-24) — open. The score scale must be defined before ratings can be built.
- The value of the minimum number of closed investment journeys for showing the average return (Q-25) — open; only the configurable threshold is in scope.
- A directory, search or comparison page listing offices — not in the PRD.
- Office description, logo, contact details or other self-declared content — not in the PRD.
- Computing average durations and final statements — SPEC-019 and SPEC-018.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-027-01 | **The minimum closed investment journeys for the average return is a configurable setting with no default; unset means hidden** (Q-25). | Pick a provisional number (for example 5, mirroring D-32); show the average from the first journey | The PRD leaves the number open precisely because it is a privacy judgement (RNF-28). Any number chosen here would be a privacy decision made without the owner. Hiding until set fails safe: the worst case is a missing figure, not a disclosed return. |
| DL-027-02 | **Average return is the capital-weighted average of realized compound monthly returns,** the same definition as the investor holdings (SPEC-022, BR-022-07). | Simple mean of per-journey returns; one pooled compound rate | Using one definition across the platform avoids an office's portfolio figure and an investor's holdings figure being computed differently. A simple mean lets one small journey weigh as much as a large one. A pooled compound rate needs a time-weighting rule the PRD does not define. |
| DL-027-03 | **The closed-journey count uses SPEC-019's definition of "closed journey", which excludes lost-bid and cancelled journeys** (D-52, D-41). | Count every closed journey, including lost bids and cancellations, independently | If the count and SPEC-019's threshold used different sets, the page could show "5 closed journeys" with no averages, or averages next to "4". One definition keeps the page self-consistent. Counting journeys that never reached a purchase's end would also inflate a public track record. |
| DL-027-04 | **One rating per closed journey, also for journeys kept read-only after the relationship ended; not for lost-bid or cancelled journeys.** | One rating per investor per office; only while the relationship is active; rating for every outcome | The PRD ties the rating to a journey ending (RF-POR-05). One per office would let an investor with several journeys express only one experience. Investors whose relationship ended are often the ones with the most relevant opinion; D-28 keeps their access to closed journeys. Rating a lost-bid or cancelled journey would put on the public page an opinion about a journey that D-52 and D-41 leave out of the portfolio, and the page's rating would no longer correspond to its closed-journey count. **Reading of D-52/D-41 for ratings: spec-level, flagged for review.** Confirmed by the product owner (D-62). |
| DL-027-05 | **Comments are shown without reviewer identity or dates.** | Show first name and month of the rating | A first name plus a month, on an office with few journeys, can identify the client and the journey, which RNF-28 forbids. Moderation of comment content itself is open (Q-24). |
| DL-027-06 | **The portfolio page is opt-in: public only after the office publishes it, and the office can unpublish at any time** (D-57, answers Q-23). | Every office has a public page from the start (the earlier reading of RF-POR-01); hide all portfolios until the question was answered; opt-out | A public page of an office's track record is a commercial and privacy choice the office should make: an office with a handful of journeys, or one that does not want competitors reading its numbers, is exposed by default under opt-out. Opt-in publishes nothing until the owner decides, and unpublishing at any time keeps that choice reversible and keeps ratings and aggregates, so changing one's mind loses nothing. The cost is that few pages may exist at first, which the page's value to searchers will show. The page still shows only aggregates, and the return stays hidden until Q-25 is set. |
