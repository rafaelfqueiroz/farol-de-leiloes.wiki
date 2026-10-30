# SPEC-025 — WhatsApp Notifications

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#25](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/25) |
| **PRD source** | [Notificações](RF-Notificações) (RF-NOT-02, channels table), [Premissas, restrições e riscos](Premissas-Restrições-e-Riscos) (RI-06), [Decisões](Questões-em-Aberto-e-Decisões) (D-21 in part, D-37, D-55) |
| **Depends on** | [SPEC-008](SPEC-008-Email-Notifications-Digest), [SPEC-010](SPEC-010-Privacy-Data-Rights) |
| **Required by** | — |
| **Milestone** | M8 |

# Description

WhatsApp is the second external notification channel, next to email. It reaches investors and advisors where they already are, which matters most for journey events the investor would otherwise only see by logging in.

The constraint that shaped this spec is **consent**. A WhatsApp message lands on a personal phone, sometimes shared, and journey events concern a person's money; WhatsApp's own rules also require the recipient's opt-in before a business sends a message (RI-06). There is no administrator switch (D-55, which replaces the "disabled initially" part of D-21): the channel is available as soon as it ships. What keeps it off for anyone who did not ask for it is three user-level conditions, all required — the user consented to WhatsApp (collected with the terms at sign-up, and once from accounts that existed before the channel shipped, SPEC-010), the user has a verified phone number, and the user turned the event on.

Which events exist, who receives them and when — daily digest or individually — remain SPEC-008's rules. This spec adds a channel to them; it does not add events.

# Business rules

## Availability and consent

| ID | Rule |
|---|---|
| BR-025-01 | There is no administrator or platform-level switch for WhatsApp. From the release that ships the channel it is available to every user who meets BR-025-02, BR-025-05 and BR-025-06; before that release it is not offered anywhere (RF-NOT-02, D-55). |
| BR-025-02 | A WhatsApp message is sent only to a user who has consented to receive WhatsApp. The consent is requested with the terms at sign-up as its own optional choice, and asked once of each account that existed before the channel shipped; it is recorded, and withdrawn, as SPEC-010 defines (SPEC-010, BR-010-27). A user who declined, dismissed the question or withdrew the consent receives no WhatsApp message and is not offered the option in preferences (RF-NOT-02, RNF-21, D-55). |
| BR-025-03 | Withdrawing the consent stops all pending and future WhatsApp sends to that user immediately. Their verified number and per-event choices are kept, inactive, and apply again if the user consents again (RF-NOT-02, D-55). |
| BR-025-04 | Consent and a verified number turn nothing on: every event type stays off for WhatsApp until the user turns it on (RF-NOT-02, RF-NOT-03, SPEC-008, BR-008-04; D-55). |

## Verified number and event choice

| ID | Rule |
|---|---|
| BR-025-05 | To enable WhatsApp, the user must have a phone number on their profile (RF-CON-04) verified as theirs by a code sent to that number over WhatsApp. Changing the number disables WhatsApp until the new number is verified (RF-NOT-02). |
| BR-025-06 | Once verified, the user chooses per event type whether to receive it by WhatsApp, alongside the email choice (RF-NOT-03, SPEC-008). |
| BR-025-07 | The user can disable WhatsApp at any time in preferences. An opt-out sent by the user through WhatsApp (for example, replying "SAIR") disables the channel for that user and counts as withdrawing the consent, recorded as SPEC-010 requires (RF-NOT-02, RF-NOT-03, D-55). |
| BR-025-08 | Account notifications — email confirmation, password recovery and advisor invitation — are never sent by WhatsApp; they stay on email under SPEC-008 (RF-NOT-05). |

## Sending

| ID | Rule |
|---|---|
| BR-025-09 | Property alerts enabled for WhatsApp are sent as one WhatsApp message per daily digest, at the same time as the email digest, summarizing what the digest contains (counts per saved filter, Radar profile and changes) with a link to the platform (RF-NOT-06, D-37). |
| BR-025-10 | Reminders and journey events enabled for WhatsApp are sent individually at the moment they happen, at the same time as the email (RF-NOT-07, D-37). |
| BR-025-11 | WhatsApp messages carry no financial figures, no documents or photos and no single-use links. They state what happened (for example, "your journey moved to Reformar") and link to the platform, which requires login (RF-NOT-02, RNF-14). |
| BR-025-12 | Messages are in Brazilian Portuguese, with dates in Brazilian format and times in Brasília time (RNF-09, RNF-10). |
| BR-025-13 | A failed WhatsApp delivery is recorded with its reason. It does not affect the email or the in-app entry (SPEC-023) for the same occurrence and is not retried through another channel (RF-NOT-02). |
| BR-025-14 | Each notification occurrence produces at most one WhatsApp message per user, even when the dispatch is retried (RF-NOT-02). |
| BR-025-15 | The consent record of SPEC-010 (date and text version) is the proof of opt-in that the WhatsApp provider's rules require; the server checks it on every send, so no message goes to a user without a current consent whatever their stored event choices (RF-NOT-02, D-55). |

# Acceptance Criteria

- [ ] Before the release that ships the channel, no user sees a WhatsApp option anywhere. No administrator screen or endpoint exists to switch the channel on or off (D-55).
- [ ] After the release, a user who consented at sign-up and verified a phone number sees WhatsApp as an option on each supporting event type; a user who declined the consent, or has no verified number, sees none and receives no WhatsApp message.
- [ ] A user who consented and verified a number but turned no event on receives no WhatsApp message from a daily digest or a journey phase advance.
- [ ] An account created before the release is asked once for the consent; until it answers yes it receives no WhatsApp message, and a dismissed question is not asked again.
- [ ] A user whose stored event choices include WhatsApp but who has withdrawn the consent receives no WhatsApp message; after consenting again, the earlier choices apply again without re-verifying an unchanged number.
- [ ] A user cannot enable WhatsApp without a verified number; after changing the number, WhatsApp is disabled until the new number is verified.
- [ ] A verified user who enables WhatsApp for "phase advance" only receives a WhatsApp message when their journey advances and none for Radar digests.
- [ ] A user with saved-filter alerts on WhatsApp receives one WhatsApp message per day at the email digest time, not one per property.
- [ ] Password recovery is never sent by WhatsApp, whatever the preferences.
- [ ] A phase-advance WhatsApp message contains no amount in R$, no document and no token, and its link opens the journey only after login.
- [ ] Replying "SAIR" disables WhatsApp for that user and records the consent as withdrawn; no further WhatsApp message is sent to them.
- [ ] A WhatsApp failure is recorded; the email and the in-app entry for the same event are delivered normally.
- [ ] A retried dispatch does not send a second WhatsApp message.

# Out of Scope

- Events, recipients, digest timing and email delivery — SPEC-008.
- In-app inbox — SPEC-023.
- Collecting, recording and withdrawing the WhatsApp consent — SPEC-010 (BR-010-27). This spec only requires it.
- An administrator switch, or any product-level way to turn the whole channel off — excluded by D-55.
- SMS — not a channel in the PRD.
- Two-way conversation, replies to the advisor or a WhatsApp chatbot — not in the PRD; only opt-out replies are handled.
- Choosing the WhatsApp provider and negotiating its costs (RI-06) — a business decision outside the spec.
- Quiet hours or a per-user sending window — not in the PRD.
- Charging for WhatsApp per plan — plans are TBD in PRD (Q-15).

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-025-01 | **No administrator switch: the channel is on as soon as it ships** (D-55, replaces the "disabled initially" part of D-21). | A platform switch, off by default, changed only by administration (the earlier decision); a deployment flag changed by redeploying | A switch adds an operator step that can be forgotten while the channel is built and paid for, and leaves a shipped feature dark. The per-user conditions — consent, verified number, per-event choice — already keep the channel off for everyone who did not ask for it, so a second, global gate protects no one. The cost control that motivated the switch (provider costs and rules, RI-06) is exercised earlier, by the business deciding when to ship; the price is that stopping the channel quickly needs an engineering action, not a product setting. |
| DL-025-02 | **Consent is collected with the terms at sign-up (an optional, separate, unticked choice) and once from accounts that existed before the channel shipped; each user still chooses events** (D-55). | The user opts in only when enabling WhatsApp in preferences (the earlier model); enable WhatsApp for everyone with a phone number; bundle the consent into acceptance of the terms | Meta's WhatsApp rules require the recipient's opt-in before a business-initiated message. Collecting it at sign-up, recorded with the text version and time (SPEC-010), satisfies that requirement up front and gives the provider-required proof, instead of asking at the moment of the first message. It is a separate and unticked choice because consent bundled into the terms is not specific consent under LGPD (RNF-21). Users gave their phone for contact, not for notifications, so enabling everyone would send unrequested messages to personal phones. Asking existing accounts once makes the rule the same for everyone. Consent to be messaged is not a wish to receive every event, so the per-event choice (RF-NOT-03) stays and nothing is on until the user turns it on. |
| DL-025-03 | **The phone number must be verified over WhatsApp before use.** | Use the profile phone as typed | A mistyped number sends a stranger the existence and progress of someone's purchase. Verification costs one message per user. |
| DL-025-04 | **Messages carry no figures, documents or single-use links; they link to the platform.** | Send the full email content | WhatsApp chats are often visible on lock screens and to people sharing a phone, and documents are restricted to the journey's parties (RNF-14). A short message plus a login-protected link keeps the protection of the platform. |
| DL-025-05 | **Account notifications stay on email only.** | Allow WhatsApp for them too | They carry single-use links (RNF-11) and email is the identity the account is built on; duplicating them adds a leakage path with no benefit. |
| DL-025-06 | **The digest is one summarizing WhatsApp message per day.** | One message per property; the full digest text | One message per property breaks the daily-digest decision (D-37) and multiplies cost (RI-06). The full digest text is too long for WhatsApp templates and repeats the email. |
