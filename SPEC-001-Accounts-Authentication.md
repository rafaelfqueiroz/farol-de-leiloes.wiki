# SPEC-001 — Accounts & Authentication

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#1](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/1) |
| **PRD source** | [Contas, papéis e planos](RF-Contas-e-Planos) (RF-CON-01–05), [Requisitos não funcionais](Requisitos-Não-Funcionais) (RNF-11, RNF-13), [Decisões](Questões-em-Aberto-e-Decisões) (D-45, D-55, D-63) |
| **Depends on** | — |
| **Required by** | [SPEC-002](SPEC-002-Access-Control-Isolation), [SPEC-007](SPEC-007-Favorites-Saved-Filters-Reminders), [SPEC-008](SPEC-008-Email-Notifications-Digest), [SPEC-009](SPEC-009-Support-Account-Admin), [SPEC-010](SPEC-010-Privacy-Data-Rights), [SPEC-011](SPEC-011-Offices-Members-Clients), [SPEC-012](SPEC-012-Plans-Subscriptions), [SPEC-014](SPEC-014-Viability-Calculator) |
| **Milestone** | M0 |

# Description

The account: one login per person, created with email and password or with Google, with email confirmation, password recovery and a small editable profile. Every other spec hangs its data and permissions on it.

The account is an identity, and that is all it is. One account changes persona over time: it starts as a searcher, becomes an investor when it accepts an advisor's client invitation (SPEC-011, D-45), becomes an advisor when its *escritório* (advisor office) subscribes to a plan (SPEC-012), and can be several of these at once. Each of those changes grants access to paid features or to other people's data. So the account itself must never be able to grant them. This is RNF-13, and it shaped the spec. The profile form accepts a short, closed list of fields and rejects everything else. A session proves who the person is and nothing more. Personas, office membership, plan and admin capability are checked against current server-side state on every request (SPEC-002, BR-002-15). A removed office member therefore loses access on their next request, not when a token expires (RNF-29).

The second constraint is that two sign-in methods meet on one email address. Google sign-in and email/password lead to the same account, and the rule that links them is where account takeover happens. If someone pre-registers a victim's email with a password of their own, and Google later links to that account, the attacker keeps a working password. The linking rule closes that gap.

# Business rules

## Account and identity

| ID | Rule |
|---|---|
| BR-001-01 | An account is identified by one email address. Email addresses are unique without regard to letter case, and leading or trailing spaces are ignored. One email can never belong to two accounts (RF-CON-01, RF-CON-02). |
| BR-001-02 | Sign-up with email and password requires a name, an email, a password and acceptance of the current terms of use and privacy policy (SPEC-010, BR-010-01) (RF-CON-01). The sign-up screen also offers the optional WhatsApp consent, which is not needed to create the account (SPEC-010, BR-010-27, D-55). |
| BR-001-03 | Every new account starts with the **searcher** persona only, and with no other persona, office membership, plan or admin capability. This holds however the account was created: email and password, Google, or acceptance of an advisor's invitation (SPEC-011) (RF-CON-05). |

## Email confirmation

| ID | Rule |
|---|---|
| BR-001-04 | A new email-and-password account gets an email with a confirmation link. Until the email is confirmed, the account can sign in, edit its profile and ask for a new link. It cannot use any feature that requires an account (favorites, saved filters, alerts, reminders, calculator, support form, client and journey features), and it receives no notifications except account notifications (RF-CON-01). |
| BR-001-05 | A confirmation link works once and expires **24 hours** after it is issued. Once a new link has been sent, every earlier unused link for the same account stops working. A send that fails removes no link (RNF-11). |
| BR-001-06 | An unconfirmed account can ask for a new confirmation link. Each account can have it resent at most once every 2 minutes and 5 times per hour; the email sent at sign-up does not count. Over the limit nothing is sent, and the person sees how long to wait, with the resend button disabled and counting down. A resend that fails is not shown as sent (RF-CON-01). |
| BR-001-07 | Confirmation and recovery emails are account notifications. They are always sent, whatever the notification preferences (SPEC-008) (RF-CON-01, RF-CON-03). |

## Google sign-in

| ID | Rule |
|---|---|
| BR-001-08 | Google sign-in is accepted only when Google reports the email as verified. Otherwise sign-in is refused and the person is told to use email and password (RF-CON-02). |
| BR-001-09 | Google sign-in with an email that has no account creates a new account once the person accepts the current terms (SPEC-010, BR-010-01), with the same optional WhatsApp consent offered (BR-001-02, D-55). The account starts with its email already confirmed (RF-CON-02). |
| BR-001-10 | Google sign-in with an email that already has an account links Google to that account. If the account's email had **not** been confirmed, linking confirms it, deletes its existing password and ends all its sessions. Whoever set that password never proved they owned the address (RF-CON-02). |
| BR-001-11 | Once linked, a Google identity is matched by Google's permanent account identifier, not by email. Changing the email on the Google side does not move the link to another account. The email of the account itself never changes (BR-001-26) (RF-CON-02). |

## Passwords and sign-in

| ID | Rule |
|---|---|
| BR-001-12 | Passwords are stored only as the output of a salted, slow hashing algorithm built for passwords. They are never stored, logged, emailed or returned in plain or reversible form (RNF-11). |
| BR-001-13 | A password has at least **8** and at most **128** characters. No rules about which kinds of characters it must contain (RF-CON-01). |
| BR-001-14 | A failed sign-in gives the same message whether the email is unknown or the password is wrong (RF-CON-01). |
| BR-001-15 | Failed sign-ins are throttled. After **10** failures within **15 minutes** for the same email, or from the same origin, further attempts are refused for **15 minutes**, even with the correct password. The account is not locked. Throttling expires on its own (RF-CON-01). |
| BR-001-16 | An account that has been deactivated (SPEC-009, BR-009-15) or closed (SPEC-010, BR-010-14) cannot sign in by any method. Its existing sessions are refused on their next request (RF-CON-01, RF-CON-02). |

## Sessions

| ID | Rule |
|---|---|
| BR-001-17 | A session identifies the account and nothing else. Personas, office memberships, plan, admin capability and account status are not stored in the session. They are read from current server state on every request (SPEC-002, BR-002-15) (RNF-13). |
| BR-001-18 | A session expires **7 days** after sign-in. Signing out ends that session on the server at once: a copy of it no longer works (RF-CON-01). |
| BR-001-19 | Changing or resetting the password ends every other session of the account (RNF-11). |
| BR-001-20 | Session credentials never appear in a URL, including on the return from Google sign-in (RF-CON-02). |

## Password recovery

| ID | Rule |
|---|---|
| BR-001-21 | A recovery request gets the same visible response whether or not an account exists for the email. An email goes out only when one does (RF-CON-03). Each account receives at most one recovery email every 2 minutes and 5 per hour. Over the limit nothing is sent and the response is the same. |
| BR-001-22 | A recovery link works once and expires **1 hour** after it is issued. Once a new link has been sent, earlier unused links stop working. A send that fails removes no link. A successful reset makes every outstanding recovery link stop working (RF-CON-03, RNF-11). |
| BR-001-23 | Confirmation and recovery links contain a random token of at least 128 bits from a cryptographically secure source. The platform stores only a one-way hash of the token (RNF-11). |
| BR-001-24 | Recovery works for accounts that only use Google too. Finishing it adds email-and-password sign-in to the account (RF-CON-03). |

## Profile

| ID | Rule |
|---|---|
| BR-001-25 | The account holder can edit exactly these profile fields: **name** and **phone**. The email is shown but is read-only (BR-001-26) (RF-CON-04, D-63). |
| BR-001-26 | The email address of an account **cannot be changed** by anyone: not by the account holder, whatever the sign-in method, and not by the admin (SPEC-009, BR-009-21). The email is the account's unique sign-in identity (BR-001-01). A request to change it is refused (D-63). |
| BR-001-27 | Phone is optional. When given, it must be a valid Brazilian number with area code (DDD) (RF-CON-04). |
| BR-001-28 | Changing the password requires the current password on accounts that have one (RF-CON-04, RNF-11). |

## Protected attributes

| ID | Rule |
|---|---|
| BR-001-29 | The profile update accepts only the fields in BR-001-25. A request that contains any other field is rejected as a whole and changes nothing. Examples: persona, role, office, plan, subscription status, email-confirmed flag, admin capability, account status, linked sign-in methods (RNF-13). |
| BR-001-30 | Protected attributes change only through the server-side flow that owns them. Plan and subscription status change on payment-provider confirmation (SPEC-012). The investor persona changes through accepting a client invitation (SPEC-011, D-45), office membership through office flows (SPEC-011), and account status through account administration (SPEC-009, BR-009-15) or account closure (SPEC-010, BR-010-14). Admin capability changes only through platform operations outside the product (RNF-13). |
| BR-001-31 | BR-001-29 covers every operation that writes to the account, not only the profile form. Sign-up, Google sign-in and password operations accept no protected attribute either (RNF-13). |

# Acceptance Criteria

- [ ] Registering `Ana@Example.com ` and then `ana@example.com` gives one account. The second sign-up is rejected, and sign-in works with either spelling.
- [ ] An account created by email and password, one created by Google and one created by accepting an advisor's invitation each have only the searcher persona, checked through the API.
- [ ] An unconfirmed account can sign in, but adding a favorite is refused with a message asking to confirm the email. After confirmation the same action succeeds.
- [ ] A confirmation link used a second time fails. A link opened 24 hours and 1 minute after it was issued fails. After a new link has been sent, the earlier one fails.
- [ ] A recovery request for an unknown email gives the same response as one for a known email, and no email is sent.
- [ ] A recovery link fails on second use and 61 minutes after it was issued. When two links are requested, only the newest works.
- [ ] After a password reset on one device, a session open on another device is refused on its next request.
- [ ] After sign-out, replaying a copy of the old session credential is refused.
- [ ] A session used 7 days and 1 minute after sign-in is refused.
- [ ] Google sign-in with a new verified email asks for terms acceptance, then creates a confirmed searcher account.
- [ ] Google sign-in matching an existing **confirmed** account links it, and the account's password still works afterwards.
- [ ] Google sign-in matching an existing **unconfirmed** account links and confirms it. The password set at sign-up no longer works, and sessions opened with that password are refused.
- [ ] Google sign-in where Google reports the email as unverified is refused.
- [ ] Google sign-in reaches the account by Google's permanent identifier: a second sign-in with the same Google identity reaches the same account even when the Google account's email has changed since.
- [ ] `PATCH` on the profile with `{ "name": "X", "role": "admin" }` is rejected. Neither name nor role changes. The same holds for plan, subscription status, email-confirmed flag, persona, office, account status and sign-in methods, one test per field.
- [ ] Sign-up with an extra `role` or `plan` field is rejected and no account is created.
- [ ] `PATCH` on the profile with an `email` different from the account's is rejected and nothing changes; with the account's own email it is accepted and nothing changes. The profile shows the email as read-only for password accounts and Google accounts alike.
- [ ] Database inspection shows no plain-text password or link token. Logs from a full sign-up, sign-in and recovery cycle contain no password and no link token.
- [ ] No session credential appears in browser history or in any URL after a Google sign-in.
- [ ] The 11th failed sign-in within 15 minutes is refused even with the correct password. Sign-in works again once the window has passed.
- [ ] A deactivated account cannot sign in by password or by Google, and a session opened before deactivation is refused on its next request.
- [ ] A password of 7 characters is rejected; one of 8 characters with no digits or symbols is accepted.
- [ ] A phone number without area code is rejected; `(84) 99999-1234` is accepted.

# Out of Scope

- Authorization and tenant isolation: which persona may do what, and who sees whose data (SPEC-002).
- Investor persona, office membership and invitations (SPEC-011). Plans, the advisor persona and subscription status (SPEC-012).
- Content and versioning of the terms of use and privacy policy. This spec only requires acceptance at sign-up (SPEC-010).
- Account deactivation by the admin (SPEC-009). Account deletion requested by the account holder (SPEC-010).
- Notification preferences (SPEC-008).
- Sign-in providers other than Google (Apple, Microsoft, Facebook), two-factor authentication and passwordless email links.
- Unlinking Google from an account.
- Phone number verification (by SMS or WhatsApp).
- Cleanup of accounts that never confirm their email.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-001-01 | **The session carries identity only. Permissions are evaluated per request.** | Put the role or plan in the session token. | A token carrying the role keeps granting it until the token expires. With a 7-day session, a removed office member would keep access for up to a week, which breaks RNF-29. A cancelled plan would keep unlocking paid features. Reading current state per request costs one lookup the server already does. |
| DL-001-02 | **Google links to an existing account only for a Google-verified email. Linking to an unconfirmed account deletes its password and sessions.** | Always auto-link by email. Never auto-link and require a password sign-in first. | Always auto-linking lets someone who pre-registered the victim's email keep a working password after the victim signs in with Google (pre-hijacking). Never auto-linking leaves users who forgot their password stuck. Neither path proves ownership. The chosen rule trusts only proven ownership of the address. |
| DL-001-03 | **A request with a protected field is rejected as a whole.** | Silently drop unknown fields and apply the rest. | Silently dropping fields hides tampering and client bugs, and depends on every endpoint remembering to drop them. Rejection makes the contract explicit and testable field by field. RNF-13 exists because a forgotten filter on this exact endpoint grants admin. |
| DL-001-04 | **The email of an account cannot be changed (owner decision, 15/11/2026, D-63).** | Apply the change at once. Change it only after the new address is confirmed through a link (the original BR-001-26). Allow it for password accounts and not for Google accounts. | The email is the unique sign-in identity. Applying a change at once lets a typo lock the user out and turns a stolen session into a takeover (change the email, then reset the password). The confirmed two-step change removes that, but still adds a second way to reach the account and a flow to keep secure, and the owner decided the identity should not move at all. A wrong address is handled by creating a new account or by support (outside this spec). |
| DL-001-05 | **Unconfirmed accounts can sign in but cannot use account features.** | Block sign-in until confirmation. Allow everything. | Blocking sign-in stops the person from fixing a mistyped email or asking for a new link. Allowing everything sends alerts and digests to addresses nobody proved they own, which turns the platform into a spam source and hurts email deliverability. |
| DL-001-06 | **Link lifetimes: 24 hours for confirmation, 1 hour for recovery.** | Longer lifetimes. No expiry. | RNF-11 requires expiry but gives no number. A recovery link grants account control, so it gets the shortest lifetime people can still use. Confirmation grants nothing new, so it can wait for someone who reads email once a day. |
| DL-001-07 | **Minimum 8 characters, no rules about character kinds.** | 6 characters. Rules requiring digits or symbols. | 6 characters is too easy to brute-force offline if the hashes leak. Rules about character kinds push users to predictable patterns (`Senha@123`) without real gain, and current password guidance advises against them. |
| DL-001-08 | **Temporary throttling of failed sign-ins, without account lockout.** | Lock the account after N failures. CAPTCHA. | Lockout lets anyone deny service to a known user by typing wrong passwords. A CAPTCHA adds a third-party dependency and an accessibility barrier (SPEC-003, BR-003-14). Throttling slows guessing without giving an attacker a lockout lever. |
| DL-001-09 | **7-day sessions, revocable on the server.** | Long-lived sessions that cannot be revoked. Short access sessions with a refresh mechanism. | A session the server cannot revoke makes sign-out cosmetic, and a password reset leaves the attacker logged in. A refresh mechanism is more machinery than the product needs now. A server-side record checked per request gives revocation at no extra cost. |
| DL-001-10 | **Recovery emails are limited per account (owner, 2026-12-16).** At most one every 2 minutes and 5 per hour. The limit per origin stays. | A limit per origin only. | The number of recovery emails one person receives stays small and predictable. |
| DL-001-11 | **Confirmation email resends are limited per account, with a visible wait (owner, 2026-12-17).** At most one every 2 minutes and 5 per hour, counted apart from recovery emails. | No limit per account. Refuse without saying how long to wait. | The person is signed in, so telling them when they can ask again discloses nothing, and they do not press a button that cannot send. |
