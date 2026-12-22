# SPEC-009 — Support & Account Administration

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#9](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/9) |
| **PRD source** | [Suporte e administração](RF-Suporte-e-Administração) (RF-SUP-01, RF-SUP-02, RF-ADM-03) |
| **Depends on** | [SPEC-001](SPEC-001-Accounts-Authentication), [SPEC-002](SPEC-002-Access-Control-Isolation) |
| **Required by** | — |
| **Milestone** | M2 |

# Description

A public FAQ, a contact form that opens a support request and confirms it by email, and the admin's tools to look up, deactivate and reactivate accounts.

A support request is more than a message to a mailbox. It is the only way the admin can ever see client data (SPEC-002, BR-002-24). It must therefore be a stored record with an identity and a status, and it must hold the requester's explicit permission for support to look at their data. When a request is closed, or its permission withdrawn, the door closes. An emailed message cannot carry any of that.

Account administration has the same tension in a smaller form. The admin has to find accounts and switch them off (RF-ADM-03) without the account screen turning into a window on client data (RF-ADM-06). The admin therefore sees the account record (who the person is, how they sign in, what status and personas they have) and nothing they keep in the product. Every lookup is logged. Deactivation is reversible and deletes nothing. An advisor's account can be the only key to an office whose investors still need their journeys, and deletion has its own rules (SPEC-010).

# Business rules

## FAQ

| ID | Rule |
|---|---|
| BR-009-01 | A frequently-asked-questions page about the platform and about Caixa sales is available to everyone, without an account (RF-SUP-01). |
| BR-009-02 | The FAQ covers at least: how each Caixa sale *modalidade* (sale type) works; that the platform does not place bids or make payments to Caixa; what each persona can do; how to contact support; and how to exercise privacy rights (SPEC-010). Answers about plans and features describe only what is currently offered (RF-SUP-01). |
| BR-009-03 | The support page shows the support email address, for people who cannot sign in (RF-SUP-01, RF-SUP-02). |

## Support requests

| ID | Rule |
|---|---|
| BR-009-04 | A signed-in account with a confirmed email (SPEC-001, BR-001-04) can open a support request with a **subject** and a **message**. Visitors see the FAQ, the support email address and an invitation to sign in (RF-SUP-02). |
| BR-009-05 | The subject has 3 to 200 characters and the message 10 to 5,000 characters. Both are required (RF-SUP-02). |
| BR-009-06 | Each request is stored with: a protocol number unique across the platform, the requesting account, subject, message, time opened, status (open or closed) and the data-access permission (BR-009-08) (RF-SUP-02). |
| BR-009-07 | The requester gets a confirmation email at the account's email address. It carries the protocol number, the subject and a copy of the message, and is sent whatever the notification preferences. If sending fails, the request is still stored, the protocol is still shown, and sending is retried (RF-SUP-02). |
| BR-009-08 | The form has an option, unticked by default, that allows the support team to view the data in the product needed to solve the request. The form explains in plain words what this allows (SPEC-002, BR-002-24, BR-002-25). While the request is open, the requester can withdraw the permission, which ends any grant at once (SPEC-002, BR-002-26) (RF-SUP-02). |
| BR-009-09 | The requester can see their own requests with protocol, subject, date, status and data-access permission (RF-SUP-02). |
| BR-009-10 | Each new request is sent to the support team's mailbox with protocol, requester name and email, subject and message. Nothing from the requester's data in the product is added automatically (RF-SUP-02). |
| BR-009-11 | Text typed by the user is always shown as plain text, in emails and in admin screens, and never interpreted as formatting or code (RF-SUP-02). |
| BR-009-12 | The support team answers by email, outside the product. The admin can mark a request as closed, which ends any support access grant tied to it (SPEC-002, BR-002-26) (RF-SUP-02). |

## Account administration

| ID | Rule |
|---|---|
| BR-009-13 | The admin can search accounts by name or email and open an account record. The record shows: name, email, phone, creation date, sign-in methods, whether the email is confirmed, account status, personas held, names of the offices it is a member of, and the plan and subscription status. Nothing else: no client lists, profiles, journeys, documents, figures, favorites, filters, reminders or simulations (RF-ADM-03, RF-ADM-06). |
| BR-009-14 | Every account search and every account record viewed by the admin is logged with the admin, the account or search terms, and the time. The log follows the rules of the admin access log (SPEC-002, BR-002-27) (RF-ADM-03). |
| BR-009-15 | The admin can deactivate an account, with a required reason. From the account's next request: it cannot sign in by any method (SPEC-001, BR-001-16), its existing sessions are refused, it receives no notifications, and its pending reminders are not sent (RF-ADM-03). |
| BR-009-16 | Deactivation deletes nothing and moves nothing. The account's data, its office memberships and the history of its changes all stay, unless an admin closes the account under BR-009-22. While the account is deactivated, its memberships give no access. Investors of an office whose members are deactivated keep their own access to their journeys (SPEC-002, BR-002-05). Deactivation does not cancel any subscription (SPEC-012) (RF-ADM-03). |
| BR-009-17 | The admin can reactivate a deactivated account, which restores sign-in with memberships as they were. Reminders whose time passed while the account was deactivated are not sent late. Every deactivation and reactivation is recorded with the admin, time and reason (RF-ADM-03). |
| BR-009-18 | A deactivated account keeps its email address, which cannot be used to create another account (RF-ADM-03). |
| BR-009-19 | An admin cannot deactivate the account they are signed in with. The platform always keeps an active admin: an admin cannot close their own account (SPEC-010, BR-010-13), and the admin capability cannot be revoked, when no other active admin would remain. Closing a deactivated account under BR-009-22 never removes an active admin, because a deactivated account is not one, and the admin who closes it must still be an active admin when the closure is made (RF-ADM-03). |
| BR-009-20 | After valid credentials, a deactivated account's sign-in attempt shows that the account is deactivated and gives the support email address. Invalid credentials get the usual failure message (SPEC-001, BR-001-14) (RF-ADM-03). |
| BR-009-21 | Account administration is limited to viewing, deactivating, reactivating and, under BR-009-22, closing a deactivated account. The admin cannot edit an account's profile, email, personas, memberships or plan. Those change only through their own flows (SPEC-001, BR-001-30) (RF-ADM-03). |
| BR-009-22 | **Closing and erasing a deactivated account.** A deactivated account cannot sign in, so its holder cannot delete it themselves (SPEC-010, BR-010-13). When the holder asks the support team for deletion, an admin can close the account from its page. Only a deactivated account can be closed this way. The admin states how the person asked, confirms the request came from the account's registered e-mail address and types that address. The effects are those of SPEC-010, BR-010-14: the account is closed at once and for good, sessions end, nothing is sent again, and the personal data is deleted or anonymized within 30 days (BR-010-15). The closure is recorded in the account's history with the admin, the time and the text the admin wrote. The text is deleted with the account's data; the record of who closed it and when is kept as BR-010-23 says. No e-mail is sent to the holder. |

# Acceptance Criteria

- [ ] A visitor with no account opens the FAQ and sees the support email address. The contact form invites them to sign in instead of showing fields.
- [ ] An unconfirmed account cannot submit the form and is asked to confirm its email.
- [ ] Submitting a request shows a protocol number. The requester receives a confirmation email with the protocol, subject and message within 5 minutes, and the support mailbox receives the request.
- [ ] A message containing `<b>teste</b><script>` appears as literal text in both emails and in the admin screen.
- [ ] With email sending forced to fail, the request is stored and its protocol shown. The confirmation is delivered once sending recovers, and only once.
- [ ] A subject of 2 characters or a message of 5,001 characters is rejected.
- [ ] The data-access option is unticked when the form opens. Without it, the admin cannot open a support access grant for the request.
- [ ] With the option ticked, a grant can be opened. After the requester withdraws permission, the admin's next read under that grant is refused. After the admin closes the request, the same happens.
- [ ] The requester's list shows their own requests only. Another account's protocol requested through the API is answered as nonexistent.
- [ ] An admin search by part of an email returns account records. The API response contains only the fields in BR-009-13: no favorites, journeys or client fields. Every search and record view produces an access log entry.
- [ ] A non-admin account calling any account administration endpoint is refused.
- [ ] After deactivation, the account's open session is refused on its next request. Password and Google sign-in both fail, the second one showing the deactivated message and the support email. A reminder due the next day is not sent.
- [ ] A deactivated account's favorites, memberships and journey history are all still present when it is reactivated.
- [ ] When the only member of an office is deactivated, that office's investors still see their journeys read-only.
- [ ] After reactivation the account signs in again. A reminder that fell due during deactivation is not sent.
- [ ] Creating a new account with a deactivated account's email is rejected.
- [ ] An admin attempting to deactivate their own account is refused.
- [ ] No admin endpoint accepts changes to an account's name, email, personas, memberships or plan.
- [ ] An admin closes a deactivated account after giving how the person asked, confirming the request and typing the account's e-mail. The account's next request is refused, sign-in by any method fails, and the history shows the closure with the admin and the time.
- [ ] An active, pending or already closed account cannot be closed this way, and a different e-mail changes nothing.
- [ ] Two admins closing the same account at once produce one closure and one history entry; the other is refused as a conflict.
- [ ] After the purge has run, the closure's text is gone from the history and the entry with the admin and the time remains.

# Out of Scope

- The mechanics of the admin's access to client data: grants, their scope and the access log (SPEC-002). This spec provides the support request and permission they hang on.
- Replies inside the product, chat, ticket assignment, priorities and response-time commitments.
- Editing the FAQ from an admin screen. FAQ content changes with a release.
- Account deletion requested by the user (SPEC-010).
- Monitoring the Caixa import (SPEC-004), coupons (SPEC-026) and calculator defaults (SPEC-014), which are other admin functions.
- Admin editing of accounts, and impersonation.
- Support by phone or WhatsApp.
- Recovering an account whose holder lost access to its email.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-009-01 | **Support requests are stored records with protocol, status and data-access permission.** | Email the message to the support mailbox only. | An email cannot anchor RF-ADM-06. There would be nothing to tie a grant to, no status whose closing ends access, and nothing the user can withdraw. The protocol also gives the user a reference for follow-up. |
| DL-009-02 | **The contact form requires a signed-in account with a confirmed email. Everyone else uses the published support address.** | Open the form to visitors who type an email. | A form that sends a confirmation to any typed address lets anyone send platform-branded mail to strangers, which is abuse and hurts deliverability. A request without an account cannot anchor a grant either. The published address covers people who are locked out. |
| DL-009-03 | **The FAQ is public.** | FAQ only for signed-in users. | The FAQ answers questions people have before deciding to sign up. It exposes no personal data. RF-CON-20 lists what requires an account, and the FAQ is not on that list. |
| DL-009-04 | **Data access is an explicit opt-in on each request, and it can be withdrawn.** | Every support request implies permission. | Most requests (billing, how-to questions) need no data access. Assuming permission would open users' journeys to the team without them expecting it. See DL-002-04. |
| DL-009-05 | **Deactivation is reversible and deletes nothing.** | Deactivation deletes the account. | An advisor's account may be the only member of an office whose investors need their journeys (RNF-18). Deleting it would destroy data the investors rely on. Deletion is a data subject right with retention rules of its own (SPEC-010). A deactivation by mistake must be undoable. |
| DL-009-06 | **Admin lookups of account records are logged, even though account records are not client data.** | Log only reads of client data. | RNF-19 asks that every admin access to client data be logged. Whether account records count is debatable, and the log costs little. Logging them settles the question in the conservative direction. |
| DL-009-07 | **The admin can view, deactivate and reactivate accounts, but not edit them.** | The admin edits email, personas or plan to solve support cases. | Admin editing would bypass the flows that protect those attributes: email confirmation (BR-001-05), payment-provider confirmation for plans, client links for personas. It would also reopen the RNF-13 hole from the admin side. |
| DL-009-08 | **Replies happen by email, outside the product.** | Reply threads inside the product. | The PRD asks only for a form and an email confirmation (RF-SUP-02). A reply thread is a feature of its own, with notifications and an inbox, and nothing in the PRD calls for it. |
