# SPEC-008 — Email Notifications & Daily Digest

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#8](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/8) |
| **PRD source** | [Notificações](RF-Notificações) (RF-NOT-01, RF-NOT-03, RF-NOT-05–07, [events table](RF-Notificações#eventos)), [Análise pré-arremate](RF-Análise-Pré-Arremate#busca-de-imóveis) (RF-BUS-09), [Decisões](Questões-em-Aberto-e-Decisões) (D-21, D-37, D-41, D-45, D-49, D-55) |
| **Depends on** | [SPEC-001](SPEC-001-Accounts-Authentication), [SPEC-004](SPEC-004-Caixa-Daily-Import), [SPEC-007](SPEC-007-Favorites-Saved-Filters-Reminders) |
| **Required by** | [SPEC-011](SPEC-011-Offices-Members-Clients), [SPEC-013](SPEC-013-Investor-Profile-Radar), [SPEC-016](SPEC-016-Acquisition-Journey), [SPEC-023](SPEC-023-In-App-Notifications), [SPEC-025](SPEC-025-WhatsApp-Notifications) |
| **Milestone** | M2 |

# Description

This spec is the platform's notification service. It defines the full list of notification events, who receives each, how each is delivered, the user's per-event preferences, and the email channel, the only active channel in F1 (D-21). WhatsApp becomes a per-event channel option as soon as it ships, with no admin switch (D-55). Other specs **emit** events: the Radar (SPEC-013), reminders (SPEC-007) and, in F2, the journey specs. This spec **delivers** them. It also produces one event family itself, the saved-filter alerts (RF-BUS-09), because they are computed from the daily import (SPEC-004) and the saved filters (SPEC-007), not by a feature of their own.

One constraint shaped the delivery rules: **property data changes once a day, in bulk, while journey events and reminders happen one at a time and are time-sensitive.** The PRD answers this with two modes (D-37). All property alerts (saved filters, Radar, changes to followed properties) go into **one daily digest**, sent right after the import and the Radar finish (RF-NOT-06, RNF-01). Reminders and journey events go out **individually**, when they happen (RF-NOT-07). The digest rules exist to keep it trustworthy: it reports each new property and each change once, never repeats yesterday's news, never floods the user when the import misbehaves, and never misses something because a day was skipped.

The second constraint is that a notification must reach only someone who still has the right to see it. An office member removed yesterday must not receive today's Radar opportunities for that office's clients (RNF-29). So eligibility is checked when a notification is sent, not when the event was emitted.

# Business rules

## Channels and preferences

| ID | Rule |
|---|---|
| BR-008-01 | Email is the active channel from F1, and every notification in this spec can be delivered by email (RF-NOT-01, D-21). |
| BR-008-02 | For each event type in the events table (BR-008-13) that is not an account notification, each user has a preference: receive it or not, and on which of the active channels (RF-NOT-03). |
| BR-008-03 | Only channels that exist are offered. WhatsApp is not offered before it ships (SPEC-025). Once it has shipped, it is offered as a channel option **per event type**, with no administrator switch, only to users who have consented to WhatsApp and have a verified phone number (SPEC-010, SPEC-025). It is never on by default. Account notifications stay email only (BR-008-07). In-app display (SPEC-023) is not a channel that can be switched off on its own: it follows the user's choice to receive the event type or not (RF-NOT-03, D-21, D-55). |
| BR-008-04 | Until a user changes them, all preferences are on, by email. No event is on by WhatsApp until the user turns it on (RF-NOT-03, D-55). |
| BR-008-05 | The preferences page lists the event types that can reach the user given their current personas. For example, a searcher does not see Radar or journey events (RF-NOT-03). |
| BR-008-06 | Preferences are checked on the server when a notification is sent. A change takes effect from the next send, including the same day's digest if it has not gone out yet (RF-NOT-03). Turning reminder emails off while reminders are scheduled asks for confirmation first, saying how many there are and that they will be cancelled (SPEC-007, BR-007-19). With none scheduled it turns off at once. |
| BR-008-07 | Account notifications are always sent, by email, right away. They cannot be turned off and appear on the preferences page as not optional (RF-NOT-05). |
| BR-008-08 | Account notifications are: email confirmation and password recovery (emitted by SPEC-001), and advisor invitations (emitted by SPEC-011), meaning both an office inviting a client (RF-CON-07) and an office inviting a new member (RF-CON-19) (RF-NOT-05, D-45). |
| BR-008-09 | Every other notification is sent only to email addresses that are confirmed. An account whose email is not confirmed receives only account notifications (RF-NOT-01). |
| BR-008-10 | Deactivated accounts (SPEC-009) receive no notifications (RF-NOT-01). |
| BR-008-11 | When a notification is sent, the platform checks again that the recipient still qualifies: the account is active, the user still owns the favorite or filter, is still a member of the office, or is still linked as the journey's investor. Recipients who no longer qualify are skipped (RF-NOT-01; RNF-29). |
| BR-008-12 | Every notification that is not an account notification says why it was received (which saved filter, favorite, profile, reminder or journey) and links to the preferences page (RF-NOT-03). The daily digest and reminder emails also carry an unsubscribe link and the mail client's one-click unsubscribe. Neither needs sign-in, and each turns off only the kind of email it came from. Account notifications never carry them. |

## Events

| ID | Rule |
|---|---|
| BR-008-13 | The notification events are exactly those in the table below. Each emitting spec defines the content of its events beyond what the table says. This spec defines delivery (RF-NOT-01, RF-NOT-05–07, [events table](RF-Notificações#eventos)). |

| Event | Recipient | Delivery | Phase | Emitted by |
|---|---|---|---|---|
| Account: email confirmation | The account holder | Individual, not optional | F1 | SPEC-001 |
| Account: password recovery | The account holder | Individual, not optional | F1 | SPEC-001 |
| Account: advisor invitation (client or office member) | The invited person | Individual, not optional | F1 | SPEC-011 |
| New properties matching a saved filter with alerts on | Filter owner | Daily digest | F1 | This spec (BR-008-14 to BR-008-16) |
| New Radar opportunities for a profile | Advisor (or self-advised investor) | Daily digest | F1 | SPEC-013 |
| Relevant change in a followed property: started accepting financing or FGTS, price dropped, modality or round changed, new date, became unavailable; for favorites also became available again | Advisor (through the Radar, SPEC-013). Owner of a favorite or of a filter with alerts on (this spec, BR-008-17) | Daily digest | F1 | SPEC-013 for Radar profiles; this spec for favorites and filters |
| Property date reminder | Reminder owner | Individual | F1 | SPEC-007 |
| Journey phase advanced, explaining the new phase and, when available, its expected deadline | Investor | Individual | F2 | SPEC-016 (expected deadline from SPEC-019) |
| Phase overdue (only when there is an average duration, RF-JOR-11) | Advisor and investor | Individual | F2 | SPEC-019 |
| New document or photo in the journey | Investor | Individual | F2 | SPEC-017 |
| Journey closed (completed, lost bid or cancelled), with final statement when there is one | Investor | Individual | F2 | SPEC-016 (final statement from SPEC-018) |

| ID | Rule |
|---|---|
| BR-008-14 | The owner of a saved filter can turn alerts on or off for it. Alerts are off when a filter is saved. Deleting the filter ends its alerts (RF-BUS-09). |
| BR-008-15 | When alerts are turned on, the properties already matching the filter at that moment are recorded as already known and are not reported as new (RF-BUS-09). |
| BR-008-16 | The first time a property matches a filter while alerts are on, it is reported under that filter once. It is reported as **new** when Caixa listed it for the first time, when it returned, or when it matches because data that was unknown has now been collected. It is reported as **changed**, naming the change, when it matches because of a relevant change (for example a price drop into the filter's range), in the same way as the Radar (SPEC-013). When it starts matching for any other reason (for example a price increase into the filter's range), it is reported as **new**. After that the filter follows it, and it is never reported as new again for that filter, with one exception: once a property has been off Caixa's list for 6 months the filter forgets it, and if it returns later it is reported as new (RF-BUS-09). |
| BR-008-17 | A user follows: (a) their favorited properties (SPEC-007, BR-007-07), and (b) for each of their filters with alerts on, the properties that matched it as of the previous digest. Relevant changes to followed properties are reported. A property that stops matching a filter because of a change (for example it became unavailable) is reported once with that change, and then the filter stops following it. A property that only passes its auction date is not such a change: the filter stops following it without reporting it, and a later removal by Caixa is reported to those who favorited it, not under the filter (RF-BUS-09). |
| BR-008-18 | Relevant changes are only the types listed in the events table, read from the import's change entries (SPEC-004, BR-004-26). No other change is reported to favorite or filter owners, with one addition: a favorited property that had left Caixa's list and comes back is reported as "voltou a ficar disponível" (RF-BUS-09, RF-NOT-06). |
| BR-008-19 | Within one digest, a change to a property is reported once per user, even if the user follows the property in several ways. The item names every way the user follows it (RF-NOT-06). |
| BR-008-20 | Radar events (new opportunities and changes, per profile) have their recipients and content defined by SPEC-013 and are delivered in the daily digest (RF-NOT-06). |
| BR-008-21 | Journey events have their recipients and content defined by the specs that emit them (SPEC-016, SPEC-017, SPEC-018, SPEC-019) and are delivered individually (RF-NOT-07). |
| BR-008-35 | The **journey closed** event also covers a journey the conductor cancelled (D-41). Its content states the result (completed, lost bid or **cancelled**) and, for a cancellation, the reason the conductor entered. A cancellation is not a separate event type and has no separate preference. The final statement is included when the journey has costs to show. The content is defined by SPEC-016 and SPEC-018. (RF-NOT-07, D-41) |
| BR-008-36 | The **client invitation** email names the office, says that the link between the office and the person is created only if the person accepts, shows when the invitation expires (7 days, SPEC-011), and tells a person with an account to sign in with the invited email, and a person without one to create it. The text is the same whether or not an account exists. (RF-NOT-05, RF-CON-07, D-45) |

## Daily digest

| ID | Rule |
|---|---|
| BR-008-22 | The daily digest is put together and sent right after the platform signals that the daily update is complete (SPEC-004, BR-004-23). Once the Radar exists, it waits until that day's Radar run has finished, successfully or not (RF-NOT-06, RNF-01). |
| BR-008-23 | Digest events are never sent individually. Each user receives at most one digest per Brasília calendar day (RF-NOT-06, D-37). |
| BR-008-24 | A user's digest covers every digest event since that user's previous digest. No event is lost and none is repeated, except that nothing is kept for a pause: what happens while a filter's alerts are off, the account's email is not confirmed, the account is deactivated or that kind of notice is turned off in the preferences (each kind on its own) is never sent later. After the pause the user receives only what happens from then on (RF-NOT-06). The other exceptions are the operator's switch (BR-008-39) and a digest that keeps failing (BR-008-40). |
| BR-008-25 | A day without a successful daily update has no digest. This includes weekends and national holidays, when a missing Caixa list is "no update" (SPEC-004, BR-004-03). Events accumulate and go out with the next digest (RF-NOT-06, RNF-03, D-49). |
| BR-008-26 | If a user has nothing to report, no digest is sent (RF-NOT-06). |
| BR-008-27 | The digest is grouped into sections: one per saved filter with alerts on, one per Radar profile (SPEC-013), and one for changes to followed properties. Each item links to the property page. Each section shows at most a configured number of items (default 10), plus a link to see the rest on the platform. From a filter's section that link opens the search with that filter applied, which shows everything that matches at that moment, not only the new properties. From the followed changes it opens the favorites page. The subject and heading give the Brasília date of the data update (RF-NOT-06). |
| BR-008-28 | Running the digest more than once on the same day never sends a second digest to someone whose digest of that day is recorded as sent. If the job stops between sending a digest and recording it, that digest is sent again: a rare duplicate is accepted, a missed digest is not (RF-NOT-06). |
| BR-008-39 | The operator can switch the digest on and off for everyone. Every time it is switched on, the first time included, the first run sends nothing: it records what already matches each user's filters and favorites, and the starting point. Digests begin with the next completed daily update. Nothing from while it was off is ever sent, however short the pause. |
| BR-008-40 | When one user's digest fails on 7 days in a row, the events kept for that user are dropped. The digest is still tried every day, with that day's news only. A successful send, or a day with nothing to send, resets the count. |
| BR-008-41 | The app sets no daily limit on the number of digests. The runbook has a check of the sender's quota, to run before the digest is switched on and as the number of recipients grows. |

## Individual notifications

| ID | Rule |
|---|---|
| BR-008-29 | Reminders and journey events are sent individually, when they happen: a reminder at its send time (SPEC-007, BR-007-21), a journey event when it is emitted (RF-NOT-07, D-37). |
| BR-008-30 | An individual notification is delivered no later than 15 minutes after its send time or emission (RF-NOT-07). |
| BR-008-31 | An individual notification is delivered at most once per recipient per channel (RF-NOT-07). One exception: if the server stops between sending a reminder and recording it, that reminder is sent again. A rare duplicate is accepted, a missed reminder is not. |
| BR-008-32 | A failed send is retried a configured, limited number of times. If every attempt fails, the failure is recorded, and a reminder's status becomes **failed** (SPEC-007, BR-007-17) (RF-NOT-07). Sending respects the sender's rate limit: an account notification does not wait behind a batch, and a message the sender refuses because of the rate is retried later. |
| BR-008-33 | Every send attempt is logged with event type, recipient, channel, time and outcome (RF-NOT-01). A successful outcome means the sender accepted the message, not that it was delivered. The log keeps the sender's id of the message when it gives one. |
| BR-008-34 | Notifications are written in Brazilian Portuguese, with amounts in reais and dates in Brazilian format in Brasília time (RF-NOT-01; RNF-09, RNF-10). Their wording is approved by the owner and kept in one text file in the product's repository. The digest and the reminder name a property as the website does, by its short name ("Casa em Lagoa Nova", with the same fallbacks when a detail is missing). |
| BR-008-37 | Opening the unsubscribe link changes nothing: the page says what will stop and the person confirms. The mail client's one-click button acts at once. The link only turns emails off; they are turned on again in the notification preferences, signed in. The page shows no name, address or count. Each link has its own limit of requests; the limit per network address counts only requests whose link does not open. |
| BR-008-38 | Turning reminder emails off with one click cancels no reminder at once: each scheduled one is cancelled at its send time if the emails are still off. |

## Every email

These rules apply to every email the platform sends, including those outside the events table (the support emails, the failed payment and the import alert).

| ID | Rule |
|---|---|
| BR-008-42 | Every email is sent from a no-reply address on the product's domain. Only the two support emails set a reply address (Reply-To): on the confirmation of a support request it is the support mailbox, and on the notice of that request to the team it is the requester (SPEC-009, BR-009-07, BR-009-10). No other email sets one. |
| BR-008-43 | Emails carry no images: the brand is text, and there are no property photos. They use the website's dark colors where the mail program allows it. No email carries hidden preview text. Every email has an HTML and a plain-text version. |
| BR-008-44 | Where an email greets the person, it uses their name only once the recipient's address is confirmed. Otherwise the greeting is "Olá.". |
| BR-008-45 | The plain-text version of the two support emails quotes the person's message with "> " at the start of each line, the way mail programs quote text. |
| BR-008-46 | The email confirmation, the password recovery, the failed payment and the reminder carry the line "Este é um e-mail automático, por favor não responda. Para falar com o suporte, escreva para {SUPPORT_EMAIL}.", where {SUPPORT_EMAIL} is the published support address. The daily digest, the import alert and the two support emails do not carry it. |
| BR-008-47 | The reminder email has no "Local:" line. |

# Acceptance Criteria

- [ ] The daily update completes at 06h40 Brasília and the Radar finishes at 06h55. Each recipient gets one digest, sent after 06h55, combining their filter, Radar and followed-property items.
- [ ] Before the Radar exists (SPEC-013 not yet delivered), the digest goes out right after the daily update completes.
- [ ] The Radar run fails. The digest still goes out with filter and followed-property items, and the Radar items are not lost (they come with the next successful run, per SPEC-013).
- [ ] The Monday import fails. No digest is sent Monday. Tuesday's digest includes everything since the last digest, with nothing duplicated.
- [ ] On a Saturday, a Sunday or a national holiday with no Caixa list, the run is "no update" (SPEC-004). No digest is sent and no one is alerted. The next business day's digest includes everything since the last digest.
- [ ] A truncated Caixa list is rejected by the import (SPEC-004). No "became unavailable" item appears in any digest.
- [ ] A user turns on alerts for a filter that currently matches 120 properties. The next digest does not list those 120 as new.
- [ ] A property newly listed by Caixa that matches the filter appears under that filter in the next digest, and never again as new.
- [ ] A property whose price drops into the filter's price range is reported once under that filter as changed ("price dropped"), not as new. A later price drop on it is reported as a change again, and it is never listed as new for that filter.
- [ ] A property newly collected with "accepts financing" appears as new for a filter requiring financing on the day it was collected, not before.
- [ ] A favorited property that becomes unavailable appears once in the changes section and not again.
- [ ] A property that is both favorited and followed through an alert filter gets one change item, naming both the favorite and the filter.
- [ ] A user with no new items and no changes receives no digest that day.
- [ ] Running the digest twice on the same day sends nothing new the second time.
- [ ] The digest is switched on for the first time, with users who already have favorites and alert filters. The first run sends nothing. The next completed daily update sends each user only what happened since that first run.
- [ ] The digest is switched off for a day and on again. Nothing from that day is sent, then or later.
- [ ] One user's digest fails 7 days in a row. The eighth day's digest holds only that day's news. A user whose digest failed 3 days in a row receives all of it on the fourth.
- [ ] A property that a filter already reported leaves Caixa's list for more than 6 months and returns. It is reported as new under that filter.
- [ ] A section with 25 new properties shows 10 and links to the rest on the platform.
- [ ] Turning off "new properties for saved filters" in preferences at 05h00 removes that section from that morning's digest. The filters keep their alert setting.
- [ ] Password-recovery and email-confirmation emails go out even with every preference off. Neither appears as switchable on the preferences page.
- [ ] An account whose email is not confirmed receives no digest and no reminders, but does receive its confirmation email.
- [ ] A deactivated account receives nothing, including reminders already scheduled.
- [ ] An office member removed today receives no Radar items for that office's profiles in the next digest (SPEC-013 recipients, BR-008-11).
- [ ] An investor with two advisors receives individual phase-advance emails for journeys from both offices, each naming its advisor (F2, with SPEC-016).
- [ ] A reminder with send time 10h00 Brasília is delivered by 10h15, with the auction date shown in Brasília time and Brazilian format.
- [ ] With the email provider down, a reminder is retried. After the last attempt fails, it shows **failed** in the user's reminder list, and the attempts are in the delivery log.
- [ ] The preferences page offers only email as a channel while WhatsApp has not shipped. Once it has shipped, a user with WhatsApp consent and a verified phone sees it as an option on each event type that supports it, and a user without consent or a verified phone does not. Account notifications show email only. No event is on by WhatsApp by default.
- [ ] Cancelling a journey (SPEC-016) sends the investor the journey-closed email, which states the result "cancelada" and the reason the conductor gave, and which has no final statement when there are no costs to show.
- [ ] The client invitation email names the office, says the link is created only if the person accepts, shows the 7-day expiry, and sends the same text to a person with an account and to one without. Neither can switch it off.
- [ ] A searcher's preferences page shows no Radar or journey event types.
- [ ] Every non-account notification states why it was received and links to the preferences page.
- [ ] Using the unsubscribe in a digest turns off the digest only; reminders still arrive. Opening its link without confirming changes nothing.
- [ ] A filter's section with more than 10 properties links to the search with that filter's criteria applied. The followed changes link to the favorites page.
- [ ] Before the digest is switched on, the emails are checked in real Gmail and Apple Mail, in light and dark.
- [ ] After unsubscribing, the page offers no undo: it links to the notification preferences, which need sign-in.
- [ ] The email confirmation greets "Olá.". A password recovery greets by name when the address is confirmed, and with "Olá." when it is not.
- [ ] A support request whose message has three lines: in the text version of both support emails, each of the three lines starts with "> ".
- [ ] Every email comes from the no-reply address. The confirmation of a support request sets the support mailbox as its reply address, and the notice to the team sets the requester. No other email sets a reply address.
- [ ] The email confirmation, the password recovery, the failed payment and the reminder show the automatic-email line with the support address. The daily digest, the import alert and the two support emails do not.
- [ ] The reminder email has no "Local:" line.
- [ ] Turning reminder emails off with two reminders scheduled asks for confirmation naming two. Confirming cancels both, and the list shows why. Turning the emails on again leaves them cancelled.
- [ ] An account deactivated for a week and then reactivated receives nothing about that week. Its next digest holds only what happened after reactivation. The same applies after an email stays unconfirmed, and after a filter's alerts are turned off and on again.
- [ ] A user turns off "new properties in saved filters" for a week and leaves "changes in followed properties" on. Changes keep arriving. After turning it on again, only properties that start matching from then on are listed as new. The same holds the other way round.
- [ ] A property in an alert filter passes its auction date. No digest item appears for the filter, then or when Caixa removes it. If it is also a favorite, its removal appears once, naming the favorite.
- [ ] A property's price rises into a filter's price range. It appears under that filter as new.
- [ ] A favorited property that left Caixa's list and comes back appears once as "voltou a ficar disponível".

# Out of Scope

- In-app notifications and the unread indicator (SPEC-023, RF-NOT-04).
- WhatsApp delivery, its consent and its verified-phone requirement (SPEC-025, SPEC-010, RF-NOT-02).
- Recipients and content of Radar events (SPEC-013), and of journey events (SPEC-016, SPEC-017, SPEC-018, SPEC-019). This spec lists those events and delivers them.
- Detecting property changes (SPEC-004) and creating reminders (SPEC-007).
- The admin alert for a failed import (SPEC-004, BR-004-29) and the support request confirmation (SPEC-009). Both are operational emails, not user-configurable events.
- Billing or subscription emails (SPEC-012). They are not in the PRD's events table.
- SMS. Not a channel in the PRD.
- Marketing or promotional email.
- Plan-based limits on alerts (for example alerts per week): TBD in PRD (Q-15).

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-008-01 | **Property alerts go in one daily digest. Reminders and journey events go individually** (D-37, RF-NOT-06, RF-NOT-07). | Send every alert individually. Digest everything. | Property data changes in one daily batch, so individual alerts would mean dozens of emails at once every morning. A reminder or a phase advance is time-sensitive and loses its value if it waits for tomorrow's digest. |
| DL-008-02 | **The digest waits for the Radar to finish, whether it succeeds or fails.** | Send a separate Radar email. Wait for a successful Radar run however long it takes. | A separate email breaks "um resumo diário" (RF-NOT-06). Waiting for success would let a Radar bug hold back every searcher's alerts. Waiting for the run to *finish* keeps one email and caps the delay. |
| DL-008-03 | **No successful update, no digest, including on weekends and holidays (D-49). Events carry over.** | Send anyway with whatever changes exist. Send a "no update today" email. | Without a new list there is nothing reliably new to report. A "no update" email is noise for the user and belongs to the admin alert (SPEC-004). Carrying events over ensures nothing is lost (BR-008-24). |
| DL-008-04 | **Alerts are off when a filter is saved, and turned on explicitly.** | Turn alerts on for every saved filter. | RF-BUS-09 says the user *activates* alerts on a saved filter. Turning them on automatically would send digests nobody asked for, the fastest way to get emails marked as spam. |
| DL-008-05 | **Properties matching when alerts are turned on are not reported.** | Report every current match in the first digest. | The user just saw those properties in the search they saved. Listing 120 of them as "new" is wrong and buries the genuinely new ones. |
| DL-008-06 | **A filter reports a property the first time it matches.** It is labelled "new" if newly listed, returned or newly collected, and "changed" if a relevant change brought it in. | Report only properties newly listed by Caixa. Label everything that enters the filter as "new". | With "newly listed only", a price drop that brings a property into the user's price range goes unreported, which is exactly what the user wants to hear (P5). Labelling it "new" would hide why it appeared, and would disagree with the Radar section of the same email, which shows such properties as changed (SPEC-013). Tracking what each filter has reported keeps any property from showing up as new twice. |
| DL-008-07 | **A filter follows the properties it matched, and reports a property leaving once.** | Follow only properties that currently match, so a property that just stopped matching is never reported. | Under that alternative, a property that becomes unavailable would vanish from the filter with no alert, the "ficou indisponível" case the PRD lists. Reporting the leaving change once, then dropping it, gives the news without repeats. |
| DL-008-08 | **Preferences start on, by email.** | Start off, so users opt in. | Every digest event already needs an explicit action (turning on alerts, favoriting, creating a profile), and reminders are created on purpose. Starting off would make those actions silently do nothing until the user also found the preferences page. |
| DL-008-09 | **Only confirmed email addresses receive notifications other than account ones.** | Send to any address on the account. | An unconfirmed address may be mistyped or someone else's. Sending property alerts and, later, journey details there leaks data and harms sender reputation. Google sign-in addresses count as confirmed (SPEC-001). |
| DL-008-10 | **Individual notifications are delivered within 15 minutes.** | Exact to the minute. Within an hour. | "No momento em que acontecem" (RF-NOT-07) needs a testable bound. Fifteen minutes is close enough for reminders set days or hours ahead and allows batched delivery. An hour could make a 1-hour reminder useless. |
| DL-008-11 | **Each digest section shows at most 10 items (configurable), plus a link to the rest.** | List everything. | A broad filter can match hundreds of new properties on a big Caixa day. Listing them all makes an email clients clip and nobody reads. The platform shows the full list. |
| DL-008-12 | (Superseded by DL-008-23.) **Emails link to the preferences page. There is no one-click unsubscribe without signing in.** | One-click unsubscribe for the event type from the email. | Signing in to change preferences is the more conservative choice: no unauthenticated action on the account. One-click unsubscribe is better for deliverability and may be required by large mail providers as volume grows, so this should be revisited before launch. |
| DL-008-13 | **"Advisor invitation" covers both client invitations and office-member invitations, and a client invitation asks the person to accept (D-45).** | Only client invitations (RF-CON-07). | Both are invitations sent by an advisor, and both are useless if they can be switched off: the invited person has no account yet and so no preferences. Treating both as account notifications is the safer reading of RF-NOT-05. |
| DL-008-14 | **A change is reported once per property per digest, naming every reason the user follows it.** | Report it once under each favorite and each filter. | The same "price dropped" repeated under a favorite and two filters looks like three events, and it trains users to skim. One item with its reasons keeps the context. |
| DL-008-15 | **WhatsApp appears as a per-event channel option as soon as it ships, with no administrator switch** (D-55, replaces the "disabled initially" part of D-21). | Keep it hidden behind an admin switch until the operator enables it | A switch adds an operator step that can be forgotten while the feature is built and paid for. Per-event choice (RF-NOT-03) and the required consent and verified phone already keep it off for anyone who did not ask for it. |
| DL-008-16 | **A cancelled journey is delivered as the journey closed event, with the reason in its content, not as a new event type** (D-41). *(Which of the two is spec-level.)* | A separate "journey cancelled" event | The PRD events table already lists "cancelada" under the closed event. A separate event would add a preference nobody needs, because the investor wants every ending of a journey explained, not a choice to hear only some endings. |
| DL-008-17 | **A pause keeps nothing for later.** After alerts were off, the email unconfirmed, the account deactivated or a kind of notice turned off in the preferences, the digest reports only what happens from then on (owner, 2026-12-16). | Send everything that piled up during the pause. | Weeks of old news in one email is noise. |
| DL-008-18 | **Passing the auction date is not news for a filter.** A favorite is told when Caixa removes the property (owner, 2026-12-16). | Report it for filters and favorites. | A broad filter would fill the digest with ended auctions every day. Someone who favorited the property chose to follow that one. |
| DL-008-19 | **A match for a reason the spec does not name is reported as new** (owner, 2026-12-16). | Report it as changed, naming the reason. Do not report it. | The user sees the property under the filter for the first time, and nothing is hidden. |
| DL-008-20 | **A favorite that returns to Caixa's list is reported** (owner, 2026-12-16). | Say nothing, as before. | The user was told it was gone, so its return is the news they want. |
| DL-008-21 | **E-mail templates stay in the product's repository (owner, 2026-12-22).** The system builds each email and hands the finished message to a sender. No provider hosts or edits the content. | A third-party notification service that holds the content and delivers it. | The wording and layout stay under the same review and tests as the rest of the product, and no further company holds them. |
| DL-008-22 | **Email is sent through Amazon SES, from the São Paulo region (owner, 2026-12-22).** SMS and WhatsApp are decided later. | Another email provider. | Cost, sending from São Paulo, and it works with the sending method the product already uses. |
| DL-008-23 | **Optional emails carry a one-click unsubscribe that needs no sign-in (owner, 2026-12-22).** It turns off only the kind of email it came from. | Only the link to the preferences page (DL-008-12). Turn off every optional email. | Large mail providers expect it, and a person who wants one kind stopped keeps the others. |
| DL-008-24 | **The unsubscribe link has no undo (owner, 2026-12-25).** Emails are turned on again in the notification preferences, signed in. | An undo on the page, for 24 hours. | The preference has one home, and a link that needs no sign-in can only turn emails off. |
| DL-008-25 | **The digest's first run is silent (owner, 2026-12-25).** | Send what already matches on the first day. | The first email would list properties the user already knows. |
| DL-008-26 | **The digest always starts fresh after being switched off (owner, 2026-12-25).** This concerns the operator's switch only. A failed or missed send while the digest is on still carries its events over (BR-008-24). | Send what happened during a short pause. | One rule for every pause, the same as for a user's own (DL-008-17). |
| DL-008-27 | **After 7 failed days in a row, the kept events are dropped (owner, 2026-12-25).** | Keep them until a send works. Stop trying for that user. | What is kept does not grow without end, and the user gets the digest again as soon as sending works. |
| DL-008-28 | **"See the rest" opens the search with the filter applied, or the favorites page for followed changes (owner, 2026-12-25).** It replaces the saved filters page, used until the email layouts were decided. | The saved filters page. A new page with only the new properties. | The search exists and opens without signing in. A new page would need each digest's items to be stored. |
| DL-008-29 | **No daily cap on digests in the app (owner, 2026-12-25).** The runbook carries a quota check. | A daily limit in the app. | The quota belongs to the sender and changes there. The check runs before the digest is switched on and as recipients grow. |
| DL-008-30 | **The approved wording lives in the product's repository (owner, 2026-12-23 and 2026-12-25).** One text file on the server holds it, and a change needs a new approval. | Wording inside each email's code. The website's message file. | It is approved and checked in one place. |
| DL-008-31 | **The digest prefers a duplicate to a miss (owner, 2026-12-22).** | Record the send first, and risk a digest that never arrives. | A rare repeated email does less harm than a missed one. |
| DL-008-32 | **A filter forgets a property gone for 6 months (owner, 2026-12-22).** | Remember it forever. | After that long, its return is news. |
| DL-008-33 | (Superseded by DL-008-40.) **One sender address, with replies to the support mailbox (owner, 2026-12-22).** | A no-reply address. | No reply is lost. |
| DL-008-34 | **Emails name a property by the website's short name (owner, 2026-12-25).** | Caixa's full description. | The reader recognizes what they saw on the site, and it is short. |
| DL-008-35 | **No images in emails (owner, 2026-12-25).** The brand is text with the amber line. | The logo inside the message. The logo hosted on the site. | Text is never blocked and reads well in light and dark. |
| DL-008-36 | **The website's dark colors where the mail program allows it (owner, 2026-12-25).** The emails are checked in real Gmail and Apple Mail before the digest is switched on. | Always ask for light. Leave it to each program. | Gmail ignores the request and converts by itself, so the light version must survive that too. |
| DL-008-37 | (Superseded by DL-008-40.) **"Do not reply" is replaced by an invitation to reply (owner, 2026-12-25)** in the reminder, the email confirmation, the password recovery and the failed payment. The import alert only loses the old line. | Remove the line everywhere. Keep it. | Replies reach support (DL-008-33). |
| DL-008-38 | **No hidden preview text (owner, 2026-12-25).** The inbox shows the start of the email. | A hidden summary line. | Google advises senders against hidden content. |
| DL-008-39 | **The wording of the other seven emails is approved, with four style changes (owner, 2026-12-25).** The import alert's other results and reasons are approved too. | Approve it as it was in the code. | The emails follow the style of the website. |
| DL-008-40 | **Emails are sent from a no-reply address, and only the two support emails set a reply address (owner, 2026-12-25).** The reminder, the email confirmation, the password recovery and the failed payment ask the reader not to reply and give the support address. The daily digest keeps its approved footer and gets no new line. This replaces DL-008-33 and DL-008-37. | One sender address, with replies to the support mailbox. | Automatic emails do not come from a mailbox anyone reads. The support address is shown instead. |
| DL-008-41 | **A reminder prefers a duplicate to a miss (owner, 2026-12-26).** | Record the send first, and risk a reminder that is never sent. | A repeated reminder does less harm than missing the date the person asked to be reminded of. The same choice as for the digest (DL-008-31). |
