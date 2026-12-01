# SPEC-012 — Plans & Subscriptions

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#12](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/12) |
| **PRD source** | [Contas e planos](RF-Contas-e-Planos) (RF-CON-06, RF-CON-13, RF-CON-14, RF-CON-21), [Acompanhamento do investidor](RF-Acompanhamento-do-Investidor) (RF-INV-20), [Modelo de negócio](Modelo-de-Negócio), [Decisões](Questões-em-Aberto-e-Decisões) (D-07, D-08, D-26, D-41, D-47, D-48, Q-15, Q-21) |
| **Depends on** | [SPEC-001](SPEC-001-Accounts-Authentication), [SPEC-002](SPEC-002-Access-Control-Isolation) |
| **Required by** | [SPEC-011](SPEC-011-Offices-Members-Clients), [SPEC-016](SPEC-016-Acquisition-Journey), [SPEC-026](SPEC-026-Discount-Coupons) |
| **Milestone** | M3 |

# Description

How an advisor office pays for the platform, and the one usage limit that payment buys: how many acquisition journeys the office can have in progress at the same time.

The constraint that shaped this spec is that **the PRD fixes the mechanics but not the numbers**. It decides that paid plans ship in F1 so limits apply from launch (D-26), that the advisor plan is bought by the office and not by a person (RF-CON-18), and that it is limited by journeys in progress (D-08). It leaves prices, tiers, the limit of each tier, and the split between free and paid features undefined (Q-15). This spec therefore treats a plan as catalog data (a name, a recurring price and an active-journey limit) and specifies everything around it: subscribing, recurring charging, changing, cancelling, what happens when payment fails, and server-side enforcement of the limit. When Q-15 is answered, filling in the catalog should need no change to these rules.

The second tension is between the limit and journeys already under way. A journey is a real purchase with money in flight. Downgrades, cancellations and failed payments must never close or delete a journey that has already started. A downgrade, a cancellation or a failed payment affects only whether a new journey can *start*. A lapse that lasts beyond a 10-day grace period also makes the office read-only, so it can no longer change anything, but nothing is deleted and investors keep seeing their journeys (D-47). Journey creation itself belongs to SPEC-016, which calls the limit check defined here.

# Business rules

## Plan catalog

| ID | Rule |
|---|---|
| BR-012-01 | A **Plan** is a catalog entry with a name, an audience (advisor office), a recurring price, a billing interval, an **active-journey limit** (a positive integer) and a status (`offered` or `withdrawn`). Prices, tiers and limit values are not defined by this spec (Q-15). (RF-CON-14, Q-15) |
| BR-012-02 | The catalog is platform configuration that operators can change without releasing new software: adding a plan, changing the price or limit offered to new subscribers, and withdrawing a plan. (RF-CON-14, Q-15) |
| BR-012-03 | The active-journey limit is the only usage limit this spec enforces. Other limits are TBD in the PRD and get no rules here: simulations per plan (RF-CAL-13) and free-tier limits for searchers (Q-15). (RF-CON-13, D-08) |
| BR-012-04 | A `withdrawn` plan is no longer offered to new subscribers. Offices already on it keep it, at their current price and limit, until they change or cancel. |
| BR-012-05 | The plans page lists every `offered` plan with its price, billing interval and active-journey limit. Anyone can view it, and a visitor who tries to subscribe is asked to sign in or create an account first, and after signing in returns to the plans page. The page also tells everyone that the first subscription of an office can be cancelled within 7 days for a full refund (BR-012-29). (RF-CON-14; owner decisions 2026-11-18, DL-012-11) |

## Subscribing

| ID | Rule |
|---|---|
| BR-012-06 | An advisor plan is subscribed by and belongs to an **office**, not to the member who paid for it. Plan and limits are the office's. (RF-CON-06, RF-CON-18) |
| BR-012-07 | When an account that is not an office member subscribes to an advisor plan, the platform creates a new office once the first payment is confirmed, and that account is its only member (SPEC-011, BR-011-02). This is how an account "gains advisor access" in RF-CON-06. (RF-CON-06, RF-CON-17) |
| BR-012-08 | An office has at most one subscription in effect at any time. |
| BR-012-09 | A subscription takes effect only when the **payment provider confirms payment**. Returning from the checkout page or calling any client-facing endpoint grants nothing. Until confirmation the interface says payment is awaiting confirmation. (RF-CON-14, RF-CON-16) |
| BR-012-10 | Payment is recurring: the payment provider charges automatically each billing period until the subscription is cancelled. The platform never receives or stores card data, which is entered only on the payment provider's own pages. (RF-CON-14) |
| BR-012-11 | Any office member can view the office's plan, the next charge date and the billing history, and can change or cancel the plan. There is no "billing owner" role. (RF-CON-12, D-09) The billing history shows the 6 most recent charges, with the rest on request. For a member of an office, "Assinatura" in the account area opens the office's plan page. (Owner decisions 2026-11-18, DL-012-11) |

## Subscription state

| ID | Rule |
|---|---|
| BR-012-12 | Subscription states: `pending` (checkout started, payment not confirmed), `active`, `past_due` (a renewal charge failed and the provider is retrying), `canceling` (cancellation requested, still in effect until the paid period ends), `lapsed` (no longer in effect). |
| BR-012-13 | State changes come only from payment-provider events or from reading the provider's current subscription state. Processing is idempotent: delivering the same event twice changes nothing the second time. It is also order-independent: the stored state always ends equal to the provider's current state, whatever order the events arrived in. |
| BR-012-14 | No user can change a subscription's state, plan or limit through any profile or account endpoint. The only route is the payment flow confirmed by the provider. (RNF-13, RF-CON-16) |
| BR-012-15 | Billing dates (start, next charge, end of paid period, lapse) are shown in Brasília time and Brazilian date format. (RNF-09, RNF-10) |

## Changing and cancelling

| ID | Rule |
|---|---|
| BR-012-16 | **Upgrade** (moving to a plan with a higher active-journey limit) takes effect as soon as the provider confirms payment of the prorated difference. The new limit applies from that moment. (RF-CON-14) Before the member confirms an upgrade, the interface shows the exact amount that will be charged now, as calculated by the payment provider. (Owner decision 2026-11-18, DL-012-11) |
| BR-012-17 | **Downgrade** (moving to a plan with a lower limit) takes effect at the start of the next billing period. The current plan and limit apply until then, and the interface shows the scheduled change and its date. (RF-CON-14) A scheduled downgrade can be undone before it takes effect, and the current plan then continues. A change of plan may also change the billing interval (monthly to annual and back): whether it is an upgrade or a downgrade is decided by the active-journey limit, and a change to an equal limit takes effect at the start of the next billing period. (Owner decisions 2026-11-18, DL-012-11) |
| BR-012-18 | A downgrade to a limit lower than the office's current number of journeys in progress is allowed. Journeys in progress continue normally, and the office cannot start a new journey until its in-progress count is below the new limit. (RF-CON-13) |
| BR-012-19 | **Cancelling** stops renewal. The plan stays in effect (`canceling`) until the end of the period already paid for, then becomes `lapsed`. A member can undo the cancellation before the period ends, and the subscription then keeps renewing as before. Apart from the refund in BR-012-29, no part of an already paid period is refunded. (RF-CON-14, D-48) While a cancellation is scheduled, the only plan action offered is undoing it. (Owner decision 2026-11-18, DL-012-11) |
| BR-012-20 | **Failed renewal:** the subscription becomes `past_due` and stays in effect while the provider retries the charge. Every office member is notified by email, with a link to update the payment method. If the provider ends the subscription after its retries, it becomes `lapsed`. (RF-CON-14) The state is also shown as a banner on the office's plan page and in the application's banner area for every member, until the payment is confirmed. (Owner decision 2026-11-18, DL-012-11) |
| BR-012-21 | **Lapsed:** the office's active-journey limit is zero from the moment of the lapse, so no new journey can start. For the **10 days** that follow (the grace period), everything else keeps working: journeys in progress can still be conducted, and clients, profiles and documents can still be changed. No office data is deleted or hidden at any point. Journeys already in progress stay in progress and stay visible to their investors. Subscribing again restores the limit and full access at once. Which other advisor capabilities need a plan in effect is TBD in the PRD (Q-15). (RF-CON-13, D-47) |

## Active-journey limit

| ID | Rule |
|---|---|
| BR-012-22 | An office's **in-progress count** is the number of journeys conducted by the office that have started and not yet ended, whichever member started them. A journey that ends for any reason frees its slot, including a lost bid (D-13) and a journey the conductor cancels (D-41). (RF-CON-13, RF-CON-18) |
| BR-012-23 | A journey can start only if the office's in-progress count is below the limit of the plan in effect at that moment. The server checks this when the journey is created (SPEC-016), using the stored subscription state. Hiding the button in the interface is not the control. (RF-CON-13, RF-CON-16, RNF-12) |
| BR-012-24 | The check and the journey creation are one atomic step. Concurrent start attempts, including attempts by different members of the same office, can never leave the office above its limit. (RF-CON-13, RNF-12) |
| BR-012-25 | A refused start tells the member that the limit is reached, gives the current in-progress count and the limit, and names the two ways forward: end a journey or change the plan. (RF-CON-13) |
| BR-012-26 | The office's plan page shows its in-progress count against its limit, for example "4 of 5 journeys in progress". (RF-CON-13) |
| BR-012-27 | The **self-advised investor's** limit of 3 journeys in progress is fixed by D-07. It is not a plan attribute, it does not change with any subscription, and it is enforced by SPEC-016 as SPEC-011 defines (SPEC-011, BR-011-33). Whether self-advised mode costs anything is TBD in the PRD (Q-15). (D-07) |

## Read-only office and refunds

| ID | Rule |
|---|---|
| BR-012-28 | When an office has been `lapsed` for more than **10 days**, the office becomes **read-only** until it pays again. It cannot start journeys, change journeys, profiles, clients or documents. Its members can still read everything, manage members and manage the plan (SPEC-011, BR-011-38). Investors keep **read** access to their journeys. Nothing is deleted. The plan page shows the lapse date and the date the office becomes read-only. A new confirmed payment lifts the restriction at once. Investors keep read access to their journeys with that office. The server enforces it on every write, not only the interface (SPEC-002). (RF-CON-13, D-47, RF-CON-21, RF-INV-20) The lapse and the read-only state are also shown as a banner in the application's banner area for every member of the office. (Owner decision 2026-11-18, DL-012-11) |
| BR-012-29 | If the office cancels its **first** subscription within **7 days** of contracting it (counted from the provider's confirmation of the first payment), it gets a **full refund** of what it paid (right of withdrawal, CDC art. 49), and the subscription ends at once, so the office becomes `lapsed` and BR-012-21 applies. After those 7 days, cancelling takes effect at the end of the paid period (BR-012-19) and there are no partial refunds. Pending confirmation by the lawyer (Q-21). (RF-CON-14, D-48) "What it paid" is every paid charge of that first subscription, including the proration of a plan change made inside the 7 days. The right is mentioned to everyone on the plans page, as an incentive to subscribe, but only the first subscription of an office has it; a later subscription after a lapse does not. (Clarified in implementation; owner decision 2026-11-18, DL-012-11) |

# Acceptance Criteria

- [ ] An account with no office completes checkout for an advisor plan. Once the provider confirms payment, an office exists with that account as its only member, and the plan page shows the plan, its limit and "0 of N journeys in progress".
- [ ] Opening the checkout success page while the provider's confirmation is delayed shows "awaiting payment confirmation" and grants no advisor capability. The capability appears once confirmation is processed, with no further user action.
- [ ] An abandoned checkout leaves no office and no subscription in effect.
- [ ] Delivering the provider's activation event twice yields exactly one office and one subscription.
- [ ] When provider events arrive out of order (for example "subscription deleted" processed before an earlier "subscription updated"), the stored state ends equal to the provider's current state.
- [ ] A request to any account or profile endpoint that tries to set plan, subscription state or limit is rejected, and the stored values are unchanged.
- [ ] Office on a limit-2 plan with 2 journeys in progress: a third start is refused with a message showing "2 of 2" and both ways forward. After one journey ends, including one that ended because the bid was lost, the next start succeeds.
- [ ] Two members of an office with one free slot start journeys at the same moment. Exactly one journey is created and the other member gets the limit message.
- [ ] A start request crafted directly against the server for an office whose subscription is `lapsed` is refused, even though the interface would not have offered it.
- [ ] Upgrade from a limit-2 to a limit-5 plan: as soon as the prorated payment is confirmed, a third journey can start.
- [ ] Downgrade from limit 5 to limit 2 with 4 journeys in progress: until the period ends a fifth start is allowed. From the next period all 4 journeys continue, and starts are refused until the count drops to 1.
- [ ] Cancel: the office can still start journeys (within its limit) until the end of the paid period. Afterwards its limit is 0. During the following 10 days its in-progress journeys can still be conducted and its clients, profiles and documents edited. Investors still see their journeys, and no data has been removed.
- [ ] Undoing a cancellation before the period ends keeps the subscription renewing, and the state returns to `active`.
- [ ] Grace and read-only (D-47): 10 days after the lapse, a write to any journey, profile, client or document of the office is refused by the server, including one crafted directly against it. Reading is unaffected, members can still manage members and the plan, and the investors still see their journeys. Paying again lifts the restriction at once. Nothing was deleted.
- [ ] Refund (D-48): cancelling the first subscription on day 6 refunds the full amount and the office becomes `lapsed`. Cancelling on day 8 keeps the plan in effect until the end of the paid period, with no refund. A second subscription after an earlier lapse is not eligible for the refund.
- [ ] A journey the conductor cancels frees its slot like any other ended journey (D-41).
- [ ] A failed renewal moves the subscription to `past_due`, emails every office member, and keeps the limit in effect. When the provider ends the subscription, it becomes `lapsed`.
- [ ] Any member, not only the one who subscribed, can view the billing history, change the plan and cancel it. A removed member can do none of these (SPEC-011).
- [ ] A plan withdrawn from the catalog no longer appears on the plans page, and an office already on it keeps its price and limit.
- [ ] Operators can change the price or limit offered for a plan without releasing new software. Offices already subscribed keep their current terms until they change plan.
- [ ] Next charge and lapse dates show in Brasília time. A period that ends at 00:30 UTC appears on the previous calendar day in Brasília.
- [ ] A self-advised investor's ability to have 3 journeys in progress is unaffected by any office subscription, including one belonging to an office that conducts journeys for that same person.

- [ ] A scheduled downgrade can be undone before the period ends; the current plan continues and no change is made (BR-012-17).
- [ ] A plan change that also changes the billing interval works; the upgrade dialog shows the exact amount charged now (BR-012-16).
- [ ] The billing history shows 6 charges and a "Ver mais" control for the rest (BR-012-11).
- [ ] A past-due, lapsed or read-only office sees the billing banner on every screen, not only on the plan page (BR-012-20, BR-012-28).
- [ ] The plans page is public and the refund notice is shown to everyone; the refund itself is given only for the first subscription (BR-012-05, BR-012-29).

# Out of Scope

- Prices, tiers and the limit of each tier: TBD in PRD (Q-15).
- Which features are free and which are paid for searchers and linked investors: TBD in PRD (Q-15), except one already decided: **natural-language search belongs to the advisor plan, contracted by the office**. Its members use it while the plan is in effect or in grace, and it is locked once the office is read-only; visitors, free accounts, self-advised investors and non-member linked investors never have it (D-64, RF-CON-22). SPEC-006 enforces it, and this spec only has to expose the office's plan state to it (issue #220, PR #221).
- Whether self-advised mode is paid, and its price: TBD in PRD (Q-15).
- Limit of simulations per plan (RF-CAL-13): TBD in PRD (Q-15).
- Discount coupons at checkout (RF-CON-15): SPEC-026. The coupon field is not on the plans page until that spec ships (owner decision 2026-11-18).
- Creating, staffing and removing offices: SPEC-011. This spec only triggers office creation on first payment.
- Creating, ending and counting journeys as entities: SPEC-016, which calls the limit check defined here.
- The general server-side permission framework: SPEC-002. This spec defines only the plan and limit facts that framework checks.
- An admin screen for editing the plan catalog. The PRD lists no such requirement, and the catalog is operator configuration.
- Partial or pro-rated refunds, refunds after the first 7 days, and refunds of upgrades: excluded by D-48.
- The lawyer's confirmation of the 7-day refund rule (Q-21). The spec applies it as decided.
- Issuing tax invoices (*nota fiscal*) for subscriptions. Not in the PRD.
- Free trials. Not in the PRD.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-012-01 | **The subscription belongs to the office** (RF-CON-18, D-08). | One subscription per member, or per-seat pricing | Per-member subscriptions contradict RF-CON-18 ("o plano e os limites são do escritório"). They would also make the limit ambiguous (whose limit applies to a journey?) and let the removal of the member who paid silently cancel the whole office's plan. |
| DL-012-02 | **Plans are catalog data that operators configure without releasing software.** *(Spec-level.)* | Tiers and prices hard-coded, as today | Q-15 is open, so tiers and prices will change at least once before launch and probably again afterwards. If they were hard-coded, each pricing decision would become an engineering release, and the plans page could drift from what the server enforces. |
| DL-012-03 | **Only payment confirmed by the provider grants or changes a plan.** | Grant on return from checkout, then reconcile later | Anyone can open the success URL without paying. Granting there lets people start journeys they never paid for, and a later revocation would have to remove a journey already counted against the limit. |
| DL-012-04 | **Upgrades are immediate, downgrades apply from the next period.** *(Spec-level.)* | Both immediate; both at period end | Delaying an upgrade blocks an office that just paid for more capacity. Making a downgrade immediate takes away capacity the office already paid for in the current period and forces a proration credit. This split matches what customers expect and what payment providers support natively. |
| DL-012-05 | **A downgrade below the current in-progress count is allowed, and no journey is closed** (RF-CON-13). | Block the downgrade until the count fits; force-close the excess journeys | Force-closing would abandon real purchases in flight. Blocking the downgrade traps an office into paying for capacity it is winding down. RF-CON-13 already gives the rule: no new journeys until one ends or the plan changes. |
| DL-012-06 | **Cancellation takes effect at the end of the paid period and can be undone until then, except for the full refund of a first subscription cancelled within 7 days** (D-48). *(Period-end cancellation is spec-level.)* | Immediate cancellation, which is what the current code does; no refund at all | Immediate cancellation removes service the customer already paid for. The 7-day full refund follows the right of withdrawal for distance contracts (CDC art. 49). Without it the platform would breach a consumer right. |
| DL-012-07 | **A lapsed plan sets the start limit to zero at once, keeps everything working for a 10-day grace period, then makes the office read-only until it pays. Nothing is deleted** (D-47). | Only set the start limit to zero and never restrict anything else (the earlier rule); freeze the office read-only at once; delete office data after a grace period | If lapsing only blocked new journeys, an office could keep conducting every purchase it already has and editing everything without ever paying again, so non-payment would have no cost. Freezing at once would strand investors mid-purchase over a billing hiccup. The 10-day grace period covers a failed-card fix. Read-only keeps investors' access and avoids deleting documents that must be kept for 5 years (RNF-24). |
| DL-012-08 | **Any member can manage the office's plan** (RF-CON-12, D-09). | Only the member who subscribed can change or cancel | The PRD forbids role differences inside an office. A single "billing owner" would be exactly such a role, and the office would be unable to manage its plan if that person were removed. |
| DL-012-09 | **The in-progress count is per office, across all members** (RF-CON-18). | A per-member count | The limit is the office's. Counting per member would multiply the capacity paid for by the number of members. |
| DL-012-10 | **The 7-day refund window starts at the provider's confirmation of the first payment, and the refunded subscription ends immediately.** *(Spec-level.)* | Start at checkout; let the service continue after a full refund | A checkout can be abandoned or confirmed later, and BR-012-09 grants nothing before confirmation. Continuing to serve an office that was refunded in full would give the service away. |
| DL-012-11 | **Owner decisions of 2026-11-18 on the page frames (issue #12).** Billing banners (past-due, lapsed, read-only) appear on the plan page and in the application's banner area for every member; "Assinatura" in the account area opens the office plan page; a scheduled downgrade can be undone; while a cancellation is scheduled only undoing it is offered; no coupon field and no "most popular" highlight until they have a spec; a plan change may switch the billing interval; the upgrade dialog shows the exact prorated amount; the refund notice is shown to everyone ("an incentive for resubscriptions"); the checkout success page waits for the provider's confirmation and never redirects on a timer; the plans page is public and login returns to it; the billing history shows 6 rows with "Ver mais". *(Spec-level, amends BR-012-05, 11, 16, 17, 19, 20, 28, 29.)* | Keep the first frames (banner on the plan page only, a plain "Mudar de plano" without undo, the refund notice only for visitors) | The owner reviewed the frames and chose these. The refund notice for everyone is a marketing choice: the right stays first-subscription only (DL-012-10), so the copy says so. |
