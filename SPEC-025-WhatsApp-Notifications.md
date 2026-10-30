# SPEC-025 — WhatsApp Notifications

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#25](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/25) |
| **PRD source** | [Notificações](RF-Notificações) (RF-NOT-02, channels table), [Premissas, restrições e riscos](Premissas-Restrições-e-Riscos) (RI-06), [Decisões](Questões-em-Aberto-e-Decisões) (D-21, D-37) |
| **Depends on** | [SPEC-008](SPEC-008-Email-Notifications-Digest) |
| **Required by** | — |
| **Milestone** | M8 |

# Description

WhatsApp is the second external notification channel, next to email. It reaches investors and advisors where they already are, which matters most for journey events the investor would otherwise only see by logging in.

The constraint that shaped this spec is that **the channel ships switched off** (D-21, RF-NOT-02). WhatsApp providers bring per-message costs and approval rules (RI-06), so the platform must be able to carry the code for the channel without sending a single message until the business decides to activate it, and must be able to switch it off again without losing anyone's preferences. On top of that platform-level switch, each user must opt in: a WhatsApp message lands on a personal phone, sometimes shared, and journey events concern a person's money.

Which events exist, who receives them and when — daily digest or individually — remain SPEC-008's rules. This spec adds a channel to them; it does not add events.

# Business rules

## Activation

| ID | Rule |
|---|---|
| BR-025-01 | A platform-level WhatsApp switch exists and is **off** by default. While it is off, no WhatsApp message is sent to anyone for any reason, and the WhatsApp option is not offered in notification preferences (RF-NOT-02, D-21). |
| BR-025-02 | Only platform administration can change the switch; each change is recorded with date and author (RF-NOT-02, RNF-12). |
| BR-025-03 | Switching the channel off stops all pending and future WhatsApp sends immediately. Users' WhatsApp preferences and verified numbers are kept, and apply again if the channel is switched back on (RF-NOT-02). |
| BR-025-04 | When the platform switch is on, WhatsApp is still off for every user and every event type until the user enables it (RF-NOT-02, RF-NOT-03). |

## User opt-in

| ID | Rule |
|---|---|
| BR-025-05 | To enable WhatsApp, the user must have a phone number on their profile (RF-CON-04) verified as theirs by a code sent to that number over WhatsApp. Changing the number disables WhatsApp until the new number is verified (RF-NOT-02). |
| BR-025-06 | Once verified, the user chooses per event type whether to receive it by WhatsApp, alongside the email choice (RF-NOT-03, SPEC-008). |
| BR-025-07 | The user can disable WhatsApp at any time in preferences. An opt-out sent by the user through WhatsApp (for example, replying "SAIR") disables the channel for that user with the same effect (RF-NOT-02, RF-NOT-03). |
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

# Acceptance Criteria

- [ ] With the platform switch off (the default), no user sees a WhatsApp option in preferences and an end-to-end run of the daily digest and a journey phase advance sends no WhatsApp message.
- [ ] An administrator turning the switch on is recorded with date and author; a non-administrator request to change it is refused by the server.
- [ ] With the switch on, a user who has done nothing receives no WhatsApp message.
- [ ] A user cannot enable WhatsApp without a verified number; after changing the number, WhatsApp is disabled until the new number is verified.
- [ ] A verified user who enables WhatsApp for "phase advance" only receives a WhatsApp message when their journey advances and none for Radar digests.
- [ ] A user with saved-filter alerts on WhatsApp receives one WhatsApp message per day at the email digest time, not one per property.
- [ ] Password recovery is never sent by WhatsApp, whatever the preferences.
- [ ] A phase-advance WhatsApp message contains no amount in R$, no document and no token, and its link opens the journey only after login.
- [ ] Replying "SAIR" disables WhatsApp for that user; no further WhatsApp message is sent to them.
- [ ] Switching the platform channel off and on again restores each user's previous WhatsApp choices without re-verification.
- [ ] A WhatsApp failure is recorded; the email and the in-app entry for the same event are delivered normally.
- [ ] A retried dispatch does not send a second WhatsApp message.

# Out of Scope

- Events, recipients, digest timing and email delivery — SPEC-008.
- In-app inbox — SPEC-023.
- SMS — not a channel in the PRD.
- Two-way conversation, replies to the advisor or a WhatsApp chatbot — not in the PRD; only opt-out replies are handled.
- Choosing the WhatsApp provider and negotiating its costs (RI-06) — a business decision outside the spec.
- Quiet hours or a per-user sending window — not in the PRD.
- Charging for WhatsApp per plan — plans are TBD in PRD (Q-15).

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-025-01 | **A platform switch, off by default, changed only by administration** (D-21). | Ship the channel only when activated (no code until F3); a deployment flag changed by redeploying | Carrying the code behind a switch lets the channel be tested and activated without a release, and switched off again quickly if provider costs or rules change (RI-06). A deployment flag needs an engineer to activate a business decision. |
| DL-025-02 | **After activation, each user must still opt in.** | Enable WhatsApp for everyone with a phone number when the platform switch turns on | Users gave their phone for contact, not for notifications; switching everyone on would send unrequested messages to personal phones, against LGPD purpose limitation (RNF-21) and WhatsApp provider rules. |
| DL-025-03 | **The phone number must be verified over WhatsApp before use.** | Use the profile phone as typed | A mistyped number sends a stranger the existence and progress of someone's purchase. Verification costs one message per user. |
| DL-025-04 | **Messages carry no figures, documents or single-use links; they link to the platform.** | Send the full email content | WhatsApp chats are often visible on lock screens and to people sharing a phone, and documents are restricted to the journey's parties (RNF-14). A short message plus a login-protected link keeps the protection of the platform. |
| DL-025-05 | **Account notifications stay on email only.** | Allow WhatsApp for them too | They carry single-use links (RNF-11) and email is the identity the account is built on; duplicating them adds a leakage path with no benefit. |
| DL-025-06 | **The digest is one summarizing WhatsApp message per day.** | One message per property; the full digest text | One message per property breaks the daily-digest decision (D-37) and multiplies cost (RI-06). The full digest text is too long for WhatsApp templates and repeats the email. |
