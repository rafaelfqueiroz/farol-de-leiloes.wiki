# SPEC-026 — Discount Coupons

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#26](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/26) |
| **PRD source** | [Contas e planos](RF-Contas-e-Planos) (RF-CON-15, RF-CON-16), [Suporte e administração](RF-Suporte-e-Administração) (RF-ADM-04), [Modelo de negócio](Modelo-de-Negócio), [Decisões](Questões-em-Aberto-e-Decisões) (D-56) |
| **Depends on** | [SPEC-012](SPEC-012-Plans-Subscriptions) |
| **Required by** | — |
| **Milestone** | M8 |

# Description

Platform administrators create discount coupons — a percentage or a fixed amount, with an expiry date and a usage limit — and users apply them when they subscribe to a plan (RF-CON-15, RF-ADM-04). Coupons are a commercial lever for launches, partnerships and onboarding offices.

The constraint that shaped this spec is that **the PRD defines the coupon's attributes but not its commercial reach**: it does not say how many billing periods a discount lasts, whether one subscriber can reuse a code, or which plans a coupon covers, and plans themselves are still TBD (Q-15). A coupon that is too generous by default leaks revenue in every recurring charge for as long as the subscription lives, and that cannot be undone after the fact. This spec takes the narrowest reading on each point — first charge only, once per subscriber (both confirmed by the product owner, D-56), at new subscriptions only — and records each as a decision that can be widened later without breaking existing coupons.

The second constraint is that the usage limit has to hold under concurrency. Two people checking out at the same moment with the last remaining use must not both get the discount.

# Business rules

## Administration

| ID | Rule |
|---|---|
| BR-026-01 | Only platform administrators can create, edit, list and deactivate coupons; the server enforces this (RF-ADM-04, RNF-12). |
| BR-026-02 | A coupon has: a code (unique, case-insensitive, stored in upper case), a discount type (percentage or fixed amount in R$), a discount value, an expiry date, a usage limit (maximum number of redemptions in total) and an optional internal description (RF-ADM-04). |
| BR-026-03 | A percentage discount is between 1% and 100%. A fixed discount is greater than zero, in reais with centavos (RF-ADM-04). |
| BR-026-04 | A coupon is valid from its creation until 23:59:59 Brasília time on its expiry date, inclusive. The expiry date cannot be in the past when set (RF-ADM-04, RNF-10). |
| BR-026-05 | Before the first redemption, every attribute can be edited. After the first redemption, the code, discount type and discount value are locked; the expiry date, usage limit and description can still be edited, and the usage limit cannot be set below the number of redemptions already made (RF-ADM-04). |
| BR-026-06 | Deactivating a coupon is immediate and final: no new checkout can use it, and it cannot be reactivated. Coupons are never deleted, so past redemptions stay traceable (RF-ADM-04). |
| BR-026-07 | The coupon list shows, per coupon, its attributes, redemptions made, uses remaining and status: active, expired, exhausted or deactivated (RF-ADM-04). |

## Redemption

| ID | Rule |
|---|---|
| BR-026-08 | A coupon applies only when contracting a new subscription to a paid plan through the platform (SPEC-012). It does not apply to plan changes, renewals or reactivations of an existing subscription (RF-CON-15). |
| BR-026-09 | The discount applies to the first charge of the subscription only; later recurring charges are at full price (RF-CON-15, D-56). |
| BR-026-10 | Each subscriber — the office for an advisor plan, the account for any other plan (SPEC-012) — can redeem a given coupon at most once (RF-CON-15, D-56). |
| BR-026-11 | Before confirming, the user sees the coupon applied: the discount, the plan price and the discounted first charge. The discounted charge is never below zero (RF-CON-15). |
| BR-026-12 | A rejected code shows the reason: not found, expired, exhausted, deactivated, already used by this subscriber, or not applicable to this operation (RF-CON-15). |
| BR-026-13 | Validity is checked by the server when the checkout is created and the discount actually charged comes from that server check, never from a value sent by the browser (RF-CON-16, RNF-12). |
| BR-026-14 | Starting a checkout with a coupon reserves one use. The reservation becomes a redemption when payment is confirmed and is released if the checkout expires or is cancelled. Redemptions plus open reservations never exceed the usage limit (RF-ADM-04). |
| BR-026-15 | A checkout opened before the coupon was deactivated or expired may complete with the discount while its reservation is open; no new checkout can start with it (RF-ADM-04). |
| BR-026-16 | Each redemption records coupon, subscriber, plan, discount applied and date, and is visible to administrators (RF-ADM-04). |

# Acceptance Criteria

- [ ] An administrator creates "LANCAMENTO" at 20% with a limit of 100 and expiry 31/12; typing "lancamento" at checkout finds it.
- [ ] Creating a second coupon with code "Lancamento" is refused as a duplicate.
- [ ] A non-administrator request to create, edit or deactivate a coupon is refused by the server.
- [ ] A percentage of 0% or 101% and a fixed amount of R$ 0,00 are refused.
- [ ] A coupon expiring on 31/12 is accepted at 23:59 Brasília time on 31/12 and refused at 00:00 on 01/01, regardless of the server's time zone.
- [ ] A R$ 50,00 fixed coupon on a R$ 30,00 plan gives a first charge of R$ 0,00, and the second charge is R$ 30,00.
- [ ] A 20% coupon on a R$ 100,00 plan charges R$ 80,00 on the first charge and R$ 100,00 on the second.
- [ ] The same office cannot redeem the same coupon twice, even through two different members.
- [ ] With one use left, two simultaneous checkouts with the coupon result in exactly one discounted checkout; the other is told the coupon is exhausted.
- [ ] An abandoned checkout releases its reserved use after it expires, and the coupon can be used again.
- [ ] Trying to apply a coupon to a plan change of an existing subscription is refused with "not applicable to this operation".
- [ ] After one redemption, editing the discount value is refused while extending the expiry date is accepted; lowering the limit below the redemptions made is refused.
- [ ] A deactivated coupon cannot start a new checkout and has no reactivation option; a checkout opened before deactivation completes with the discount.
- [ ] Altering the discount in the browser request does not change the amount charged.
- [ ] The coupon list shows redemptions, uses remaining and the correct status for an active, an expired, an exhausted and a deactivated coupon.

# Out of Scope

- Plans, prices, checkout and recurring billing — SPEC-012.
- Discounts lasting several billing periods or forever, coupons restricted to specific plans, and coupons for plan changes — not in the PRD; see the decision logs.
- Coupons distributed per user (unique single-use codes generated in bulk), referral programs and affiliate tracking — not in the PRD.
- Refunds and how a refunded first charge affects the redemption count — follows SPEC-012's refund handling.
- Plans, prices and limits themselves — TBD in PRD (Q-15).

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-026-01 | **The discount applies to the first charge only** (D-56). | A number of months set per coupon; forever | The PRD only says a coupon applies "na contratação". A recurring discount granted by mistake keeps reducing revenue on every charge of a live subscription and cannot be withdrawn without breaking the customer's expectation. A per-coupon duration can be added later; existing first-charge coupons stay valid. |
| DL-026-02 | **Each subscriber redeems a given coupon at most once** (D-56). | Unlimited reuse within the total limit | Without it, one office can cancel and re-subscribe to consume a coupon repeatedly. The PRD's "limite de usos" is a total; the per-subscriber rule is an additional restriction, confirmed by the product owner in D-56. |
| DL-026-03 | **Coupons apply to new subscriptions only, on any paid plan.** | Also plan changes and renewals; per-plan restriction | "Contratação" means contracting. Plan changes have prorating rules (SPEC-012) that a discount would complicate. A per-plan restriction needs plans that do not exist yet (Q-15). |
| DL-026-04 | **A use is reserved at checkout start and confirmed on payment.** | Count at validation; count only at payment confirmation | Counting at validation burns uses on abandoned checkouts. Counting only at payment lets concurrent checkouts exceed the limit. Reservation with release on expiry holds the limit exactly and returns abandoned uses. |
| DL-026-05 | **After the first redemption, code and discount are locked; deactivation is final.** | Everything editable; reactivation allowed | Changing a redeemed coupon's discount makes past redemptions inconsistent with the coupon they reference. Reactivation would revive a code that may have been circulated after it was withdrawn; creating a new coupon is explicit. |
| DL-026-06 | **Expiry is inclusive to the end of the day in Brasília time.** | Expire at 00:00 UTC of the expiry date | Midnight UTC is 21:00 in Brasília the evening before, so a coupon advertised "valid until 31/12" would stop working on the evening of 30/12 (RNF-10). |
| DL-026-07 | **Checkouts already opened may finish with the discount after deactivation.** | Revoke the discount on open checkouts | The user has already been shown the discounted price; removing it at payment time is a worse experience than the cost of a few in-flight redemptions, which remain bounded by the usage limit. |
