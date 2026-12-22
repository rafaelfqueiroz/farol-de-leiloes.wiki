# SPEC-010 — Privacy & Data Subject Rights

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#10](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/10) |
| **PRD source** | [Requisitos não funcionais](Requisitos-Não-Funcionais) (RNF-21–24, RNF-30), [Questões em aberto e decisões](Questões-em-Aberto-e-Decisões) (D-38, D-41, D-53, D-55, Q-21) |
| **Depends on** | [SPEC-001](SPEC-001-Accounts-Authentication), [SPEC-002](SPEC-002-Access-Control-Isolation) |
| **Required by** | [SPEC-017](SPEC-017-Journey-Documents-Photos), [SPEC-025](SPEC-025-WhatsApp-Notifications) |
| **Milestone** | M2: terms and privacy policy acceptance, data subject rights, deletion of closed accounts' data, and the legal-validation gate. The retention of journey documents (RNF-24, BR-010-18 to BR-010-21) applies to journey documents and photos, which arrive in M5 (SPEC-017). Acceptance at sign-up must be in place before the F1 launch. |

# Description

How the platform meets LGPD (Brazil's data protection law): what people accept when they sign up, how they see, take away, correct and delete their data, how long the platform keeps what it keeps, and the lawyer's sign-off the PRD requires before F1 launches.

The tension is between the right to deletion and the duty to keep. A person may ask to be erased, and their personal data must go within 30 days (RNF-24). Documents of a closed journey, though, must stay for 5 years, the period in which the Receita Federal (Brazil's tax authority) can audit capital-gains tax on the sale (RNF-24, D-38). Those documents sit inside journeys owned by an *escritório* (advisor office) (SPEC-002, BR-002-01), not by the person who asks. Deletion therefore cannot be "delete everything with this account's identifier". It has to separate the account's own data, which goes, from records the law or another owner needs, which stay for a known period, restricted to the people who already had access, and are deleted when that period ends.

The PRD itself marks the retention periods and the treatment of third-party data as **pending a lawyer's validation** (RNF-23, RNF-24, Q-21). The rules below are written to be correct if the lawyer confirms the PRD. They treat the validation as a launch gate, not a footnote. The periods are settings, so a different confirmed value changes them without changing the rules.

# Business rules

## Terms and consent

| ID | Rule |
|---|---|
| BR-010-01 | Creating an account by any method (email and password, Google, or accepting an advisor's invitation) requires accepting the current terms of use and privacy policy. Declining leaves no account and no stored personal data (RNF-21). |
| BR-010-02 | The privacy policy lists each purpose the platform uses personal data for, and the categories of data used for each. It can be reached without an account from every page and from the sign-up screen (RNF-21). |
| BR-010-03 | Each acceptance is recorded with the account, the document versions accepted, the time and the way it happened (email sign-up, Google sign-up, invitation, re-acceptance). The WhatsApp consent (BR-010-27) is recorded the same way, separately from the terms (RNF-21, D-55). |
| BR-010-04 | The product shows only the **current** version of the terms and the policy, with its effective date. Every published version is kept, unchanged, with its effective date, and is available on request and through the API as proof of what was accepted. The account holder can see which versions they accepted and when (RNF-21, DL-010-10). |
| BR-010-05 | When a new version is published, each account must accept it before using account features again. Account notifications keep being sent. The rights in BR-010-08 to BR-010-13 stay available without accepting the new version (RNF-21). |
| BR-010-06 | The platform collects from an account holder only data fields that serve a purpose stated in the privacy policy. A field with no stated purpose is not collected (RNF-21). |
| BR-010-07 | The terms of use state at least: the isolation guarantee between advisors, including platform-linked advisors (SPEC-002, BR-002-22); the roles of the platform, the advisor and the AI (SPEC-024); and that the platform does not place bids or make payments (SPEC-005) (RNF-21). |

## Data subject rights

| ID | Rule |
|---|---|
| BR-010-08 | **Access.** The account holder can view in the product the personal data the platform holds for their account, and can ask for a complete export (RNF-22). |
| BR-010-09 | **Portability.** The export is a structured, machine-readable file in a common format. It contains: profile, sign-in methods, acceptance records, favorites, saved filters, alerts, reminders, notification preferences, calculator simulations, and support requests. For an investor it also contains their journeys as shown to them (SPEC-021), with the journey files listed; the files themselves can be downloaded in the portal (RNF-22). |
| BR-010-10 | The export never includes data an office owns that the requester cannot see as themselves. An office member's export contains their own personal data, not the office's clients, profiles or journeys (SPEC-002, BR-002-03) (RNF-22). |
| BR-010-11 | The export is produced without manual work and is available only to the signed-in account holder, within **15 days** of the request at most (LGPD art. 19, II). It stays downloadable for **7 days** and is then deleted (RNF-22). |
| BR-010-12 | **Correction.** The account holder corrects name and phone themselves (SPEC-001, BR-001-25). The email is the account's sign-in identity and cannot be changed (SPEC-001, BR-001-26, D-63). Correction of other data, including data an office holds about them, is requested through a support request (SPEC-009) (RNF-22). |
| BR-010-13 | **Deletion.** The account holder can ask, in the product, for their account to be deleted, after proving their identity again (current password, or a new Google sign-in) (RNF-22). The only active admin cannot close their account until another account holds the admin capability (SPEC-009, BR-009-19). |
| BR-010-14 | Once confirmed, the account is closed at once and for good. Sign-in is refused by every method (SPEC-001, BR-001-16), every session ends, and no notification is sent again (RNF-22, RNF-24). A deactivated account, whose holder cannot confirm, is closed the same way by an admin at the holder's request (SPEC-009, BR-009-22). |
| BR-010-15 | Within **30 days** of closure, the closed account's personal data is deleted or irreversibly anonymized, except what BR-010-18 to BR-010-23 require keeping. After that the email address can be used to create a new account (RNF-24, D-38). |
| BR-010-16 | Deleting an office member's account never deletes data the office owns. In journey history and office records, the member's name is replaced by "usuário removido" under a stable per-person pseudonym (BR-010-28, SPEC-002, BR-002-19). The entries themselves stay as part of the journey record (RNF-15, RNF-24, D-53). |
| BR-010-17 | When an investor's account is deleted, their links with every office end. Client records and investor profiles an office holds about them with no journey are deleted within 30 days. Journeys stay with their owner under BR-010-18 to BR-010-20, but the investor's name in the journey history and in office records is replaced by "usuário removido" under a stable per-person pseudonym (BR-010-28). The office receives nothing from the closed account afterwards (RNF-15, RNF-22, RNF-24, D-53). |

## Retention

| ID | Rule |
|---|---|
| BR-010-18 | Documents and photos of a closed journey are kept for **5 years** after the journey's closing date and then deleted for good (RNF-24, D-38). |
| BR-010-19 | The 5 years run from the journey's closing date in the Brasília calendar (SPEC-003, BR-003-26). The documents are kept through the 5th anniversary of that date (28 February when the journey closed on 29 February) and are deleted from the following day. The rule is the same for every closed journey, including those closed because the bid did not win and those the conductor cancelled (D-41). Documents of in-progress journeys are not on any retention clock (RNF-24). |
| BR-010-20 | Account deletion never shortens this retention. While the period lasts, documents stay available only to those who still have access under SPEC-002 (RNF-24). |
| BR-010-21 | Documents whose period has ended are deleted automatically every day. Each deletion is logged with the journey, the number of files and the date, never with document content (RNF-24). |
| BR-010-22 | Billing records for subscriptions are kept for as long as tax law requires. The period is set with the lawyer and accountant (Q-21). Until it is set, they are not deleted (RNF-24). |
| BR-010-23 | The admin access log (SPEC-002, BR-002-27) and account status records (SPEC-009, BR-009-17) are kept for the period the lawyer sets (Q-21). Until then they are not deleted (RNF-24). |
| BR-010-24 | Retention periods are settings, so periods the lawyer confirms differently take effect without changing these rules. Until the validation in BR-010-26 is recorded, every period here is marked provisional (RNF-24, Q-21). |

## Legal validation

| ID | Rule |
|---|---|
| BR-010-25 | Features that handle third parties' data for legal analysis (SPEC-015, SPEC-024) stay disabled in production until a lawyer's validation of that processing is recorded. The F1 launch is blocked on it (RNF-23). |
| BR-010-26 | The recorded validation also covers the retention periods (RNF-24) and the text of the privacy policy and terms. Each validation is recorded with date, validator and the document versions reviewed (RNF-23, Q-21). |

## WhatsApp consent

| ID | Rule |
|---|---|
| BR-010-27 | Consent to receive WhatsApp messages is requested **with the terms at sign-up**, as its own optional choice, separate from the acceptance of the terms and not ticked by default. Declining does not prevent creating the account. It is asked **once** of each account that existed before the WhatsApp channel shipped. The choice and the text version it refers to are recorded. The account holder can withdraw the consent at any time, as they can any consent, and from the moment of withdrawal no WhatsApp message is sent to them. Having consented does not by itself turn any message on: the per-event channel choice (SPEC-008) and a verified phone number (SPEC-025) are still required. (RNF-21, D-55) |

## Anonymization of deleted and removed people

| ID | Rule |
|---|---|
| BR-010-28 | When an investor deletes their account, or a member is removed from or leaves an office, their name is replaced in journey history and office records by the neutral label "usuário removido". Inside each journey the person keeps a **stable pseudonym**, so actions by the same person remain distinguishable from those of others. The pseudonym cannot be traced back to the person once the account's personal data is deleted (BR-010-15). Documents and statements kept under BR-010-18 are retained as filed, and are not edited. Pending lawyer confirmation (Q-21). (RNF-15, RNF-22, D-53, RNF-30) |

# Acceptance Criteria

- [ ] Email sign-up cannot finish without ticking acceptance of the current terms and policy.
- [ ] Google sign-up shows the acceptance step. Declining leaves no account record and no stored Google profile data.
- [ ] Accepting an advisor's invitation requires acceptance before the account exists.
- [ ] The privacy policy and terms open from the footer of the public search page while signed out.
- [ ] The account's privacy page shows the versions accepted and the time of acceptance, in Brasília time.
- [ ] After a new policy version is published, a signed-in user trying to add a favorite is asked to accept first. Without accepting, they can still request an export and ask for deletion.
- [ ] Every data field on the sign-up and profile screens maps to a purpose in the current privacy policy. This is checked with a field-to-purpose table kept with the policy.
- [ ] An export for a searcher contains profile, favorites, saved filters, reminders, preferences, simulations, acceptance records and support requests.
- [ ] An export for investor X, client of offices A and B, contains the journeys of both as X sees them, with journey files listed.
- [ ] An export for a member of office A contains no client, profile or journey of A.
- [ ] Another account cannot download an export, and an export link opened 7 days and 1 minute after it became available is refused.
- [ ] Asking for deletion without re-entering the password, or without a new Google sign-in, is refused.
- [ ] After deletion is confirmed, the account cannot sign in, and a session open on another device is refused.
- [ ] Thirty days after closure, a database search for the account's name, email and phone finds nothing outside retained journey records and billing records. A new account can then be created with the same email.
- [ ] Investor X deletes their account while having one in-progress journey and one journey closed two years earlier with office A. Office A still has both journeys and the closed journey's documents. X's name in both journeys' history and in office A's records now reads "usuário removido", with one stable pseudonym for X. X's profile in office C, with no journey, is gone within 30 days.
- [ ] A member of office A deletes their account, or is removed from the office. The journey history shows "usuário removido" with a stable pseudonym on their entries, in place of the name, and no office data is lost. Another member's entries keep a different pseudonym or name.
- [ ] Documents of a journey closed on 15/03/2027 are present on 15/03/2032 and gone on 16/03/2032. Documents of a journey closed on 29/02/2028 are present on 28/02/2033 and deleted on 01/03/2033.
- [ ] A journey closed with the result "lance não vencedor" (bid not won) follows the same 5-year rule. So does a journey cancelled by the conductor, counted from the cancellation date (D-41).
- [ ] Sign-up shows a WhatsApp consent request next to the terms, separate from them and not ticked. Declining it still creates the account. Accepting records the consent with the text version and time.
- [ ] An account created before the WhatsApp channel shipped is asked once for the WhatsApp consent, on its next sign-in. Answering either way, or dismissing it, is recorded and it is not asked again. Without consent no WhatsApp message is sent to that account.
- [ ] The account's privacy page lets the holder withdraw the WhatsApp consent at any time, and from then on no WhatsApp message is sent. The withdrawal is recorded with its time.
- [ ] Retention deletions appear in a log with journey, file count and date, and no document content.
- [ ] Changing the document retention setting from 5 to 6 years moves the deletion dates with no code change.
- [ ] In a production-like environment with no recorded validation, legal-analysis features are unavailable, and the launch checklist shows them as blocked.

# Out of Scope

- The ban on profiling occupants or owners by CPF (RNF-20, SPEC-015).
- AI disclaimers (RNF-25, SPEC-024) and the notice that projections are estimates (RNF-26, SPEC-014). The terms describe these, but their behavior belongs to those specs.
- How journey documents are stored and uploaded (SPEC-017). That spec executes the purge of journey files under BR-010-18 to BR-010-21 and holds no retention setting of its own.
- Who corrects data an office holds about an investor, and how. Handled through support until the open point is settled.
- Writing the legal text of the terms and policy, appointing a data protection officer (*encarregado*), and reporting incidents to the authority (ANPD). These are organizational and legal tasks.
- Cookie consent. The product uses no non-essential cookies; adding any requires revisiting this spec.
- The retention period for billing records and logs, which is TBD with the lawyer (Q-21).
- Delivering WhatsApp messages, the verified-phone requirement and the per-event channel choice: SPEC-025 and SPEC-008. This spec only collects and records the consent.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-010-01 | **Closed-journey documents outlive account deletion for 5 years.** (RNF-24, D-38) | Delete everything on request. | Deleting everything would destroy the documents the investor needs for a capital-gains audit and the evidence the office needs for its own obligations. LGPD allows keeping data to meet a legal obligation. The PRD's "salvo o que a lei obrigue a manter" (except what the law requires keeping) is that exception. |
| DL-010-02 | **The account closes immediately and irreversibly; personal data is deleted within 30 days.** | Delete everything at once. A 30-day window in which the user can undo. | Deleting at once leaves no time to separate retained records from the rest safely, and backups need a rotation window. An undo window keeps a closed account's data alive on purpose, and the PRD does not ask for it. The conservative reading is closed now, deleted soon. |
| DL-010-03 | **A new terms version must be accepted before using account features, but never before exercising data rights.** | Notify only. Block everything until acceptance. | Notifying only leaves no record that the user accepted the version in force. Blocking everything would make the right to export or delete depend on accepting new terms, which LGPD does not allow. |
| DL-010-04 | **An export covers the account's own data and the journeys it sees, never office data.** | A member's export includes their office's data. | A member's export of office data would let a member about to be removed take the whole client base, which defeats RNF-29 and RNF-16. The office's clients are not the member's personal data. |
| DL-010-05 | **The retention clock starts at closing and treats every closed journey the same, including those lost and those cancelled** (D-41). | No retention for journeys closed with a losing bid or cancelled. | The PRD speaks of "documentos de jornadas encerradas" (documents of closed journeys) without distinction. A losing bid can still involve payments and deposits worth proving. One rule is simpler to explain and to verify. |
| DL-010-06 | **Exports are automatic and delivered within the LGPD deadline (15 days, art. 19, II).** | Produced on the spot. Produced manually by support. | Producing an export on the spot can be heavy for an investor with many journey files. Manual exports do not scale and put the team in contact with personal data for no reason. Automatic production with the legal deadline as the ceiling covers both. |
| DL-010-07 | **Legal-analysis features stay disabled in production until the lawyer's validation is recorded.** | Launch, and validate afterwards. | RNF-23 says the validation must happen before the F1 launch and has not been done. Risk RI-04 is sanctions and loss of trust. A recorded gate makes "not yet validated" visible and blocking instead of a forgotten note. |
| DL-010-08 | **Office records of a deleted investor: profiles with no journey are deleted; journeys are kept for the retention period, with the investor's name replaced by "usuário removido" and a stable pseudonym** (D-53). | Delete every office record about the investor. Keep everything with no limit. Keep the journeys with the investor's name (the earlier rule). | Deleting journeys would wipe the office's record of a purchase it is still conducting, or has closed and must be able to prove. Keeping everything with no limit ignores the 30-day rule for data with no legal reason to stay. A profile without a journey has no such reason. Keeping the name keeps identifying a person who asked to be erased, when the office needs the record of what happened but not who the person is by name. This needs the lawyer's confirmation (Q-21). |
| DL-010-09 | **Journey history and office records replace a deleted or removed person's name with "usuário removido" and a stable per-person pseudonym inside the journey** (D-53, replaces keeping the name). | Keep the name as written (the earlier rule); remove authorship entirely | The history must still show that the same person did several things, which is what the evidence for a purchase needs (RNF-15), and a stable pseudonym does that without the name. Keeping the name keeps identifying a person who asked to be deleted, or who left the office. Removing authorship would make the history useless as evidence. Its retention follows the journey's. This needs the lawyer's confirmation (Q-21). |
| DL-010-10 | **The product shows only the current version of the terms and the policy; older versions are kept but have no page.** A new version is accepted again through the re-acceptance step (BR-010-05). | Show a list of all published versions and a page per version (the first frames). | Owner feedback on the DS-30 frames (issue #10, 2026-11-22): readers need the current text only, and a new version reaches everyone through re-acceptance. Keeping every published version, unchanged and with its acceptance records, still gives the proof LGPD accountability needs (art. 8º §2º), without a screen for it. |
