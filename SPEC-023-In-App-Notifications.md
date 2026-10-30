# SPEC-023 — In-App Notifications

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#23](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/23) |
| **PRD source** | [Notificações](RF-Notificações) (RF-NOT-04, channels table, events table), [RNF](Requisitos-Não-Funcionais) (RNF-11, RNF-29), [Decisões](Questões-em-Aberto-e-Decisões) (D-41, D-55) |
| **Depends on** | [SPEC-008](SPEC-008-Email-Notifications-Digest), [SPEC-016](SPEC-016-Acquisition-Journey) |
| **Required by** | — |
| **Milestone** | M7 |

# Description

Every notification the platform sends is also available inside the platform, in a per-user inbox with an unread indicator (RF-NOT-04). In F1 notifications only go out by email (SPEC-008); F2 adds the journey events — phase advance, late phase, new document or photo, journey closed — that investors and advisors expect to find when they log in, not only in their mailbox.

The constraint that shaped this spec is that **the inbox is a mirror, not a new notification system.** Which events exist, who receives them, whether they are grouped into the daily digest or sent individually, and each user's per-event preferences are all decided by SPEC-008. The inbox records the same occurrences with the same grouping. A user who reads an email and then opens the inbox must find the same thing, once.

The second constraint is that the inbox outlives the access it was created under. An office member who is removed, or an investor whose relationship ended, still has old notifications about data they can no longer see (RNF-29, D-28). The inbox therefore checks access when it is read, not only when an entry is created.

# Business rules

| ID | Rule |
|---|---|
| BR-023-01 | Every notification occurrence dispatched to a user under SPEC-008 creates exactly one in-app entry for that user, whether or not any external channel (email, WhatsApp) is enabled for that event type (RF-NOT-04, channels table). |
| BR-023-02 | The in-app entry follows the user's choice of **whether** to receive each event type (RF-NOT-03, SPEC-008). If the user turned an event type off entirely, no in-app entry is created; if the user only turned off external channels, the in-app entry is still created. The in-app channel cannot be switched off on its own (RF-NOT-04). |
| BR-023-03 | Account notifications that carry single-use links — email confirmation and password recovery — are not mirrored in the inbox, and no single-use token is ever stored in or shown through an in-app entry. An advisor invitation addressed to an existing account is mirrored as an entry saying the user was added as a client of the office (RF-NOT-05, RNF-11). |
| BR-023-04 | The in-app entry keeps the grouping of the dispatch: one entry per daily digest, listing its items (new properties for a saved filter, new Radar opportunities, relevant changes), and one entry per individual event (property date reminder, phase advance, phase overdue, new document or photo, journey closed) (RF-NOT-06, RF-NOT-07). |
| BR-023-05 | The entry is created at the moment the occurrence is dispatched, independently of the external delivery result: an email that fails or bounces does not prevent or delay the in-app entry (RF-NOT-04). |
| BR-023-06 | Each entry has event type, title, short text, creation date and time in Brasília time, a link to its target (journey, property, Radar profile or saved filter) and a read/unread state (RF-NOT-04, RNF-10). |
| BR-023-07 | Read state is per user. When an office-addressed event reaches several members of the office (SPEC-008), each member has their own entry and reading it does not mark it read for the others (RF-NOT-04, D-27). |
| BR-023-08 | An entry becomes read when the user opens it. The user can also mark all entries as read. Entries are never marked read merely because the list was displayed (RF-NOT-04). |
| BR-023-09 | Every authenticated page shows the unread count, computed from the current inbox each time the page is loaded; the count only includes entries the user can still access (BR-023-10) (RF-NOT-04). |
| BR-023-10 | Access is checked when the inbox is read. An entry whose target belongs to data the user can no longer access — a removed office member's entries about the office's clients, profiles and journeys; an investor's entries about an in-progress journey of an office whose relationship ended — is not listed and not counted. Entries about closed journeys the investor keeps under SPEC-021 remain, cancelled journeys included (RNF-29, RNF-16, D-28, D-41). |
| BR-023-11 | The inbox lists entries newest first, paginated, and shows only the requesting user's entries. No user or office member can read another user's inbox; administrator access happens only under the logged support-access rules of SPEC-002 (RF-NOT-04, RNF-19). |
| BR-023-12 | Dispatch retries for the same occurrence never create a second entry: the occurrence identifier is unique per user (RF-NOT-04). |
| BR-023-13 | The F2 journey events of the PRD events table — phase advance with the new phase's explanation and expected duration when there is one, phase overdue (only when there is an average duration), new document or photo, journey closed (with the final statement, the cost statement or the cancellation described in BR-023-15) — each appear in the inbox of their recipients as defined in SPEC-008 (RF-NOT-04, events table). |
| BR-023-14 | There is one phase-advance entry per phase-advance event (SPEC-016, BR-016-29). Its text is the text of the JourneyMessage created for each phase that event started (SPEC-021, BR-021-15): one message when one phase started, both messages in the same entry when two phases started together (RF-NOT-04, RF-INV-04). |
| BR-023-15 | The journey-closed event produces one entry per recipient whatever the outcome. For a cancelled journey the entry says the journey was cancelled by the conductor, carries the reason the conductor wrote, links to the journey and mentions no statement; for a journey "encerrada sem venda" it refers to the cost statement without profit; for a lost bid it states that outcome (SPEC-016, BR-016-52; SPEC-018, BR-018-25, BR-018-29; D-41). |

# Acceptance Criteria

- [ ] A user with email enabled for saved-filter alerts receives one daily digest email and finds one digest entry in the inbox with the same items.
- [ ] A user who disabled the email channel for Radar opportunities but still receives the event type finds the daily digest only in the inbox.
- [ ] A user who turned off the "phase advance" event type entirely gets neither an email nor an inbox entry for it.
- [ ] Password recovery and email confirmation never produce an inbox entry; no inbox payload contains a recovery or confirmation token.
- [ ] An investor whose journey advances from Regularizar to Reformar gets one individual inbox entry with the same text as the journey message.
- [ ] A phase-advance email that fails to send still leaves the inbox entry, created at the dispatch time.
- [ ] Retrying a failed dispatch does not create a duplicate inbox entry.
- [ ] Two members of an office both receive a Radar digest entry; one opens it and the other still sees it unread.
- [ ] Opening the inbox list does not reduce the unread count; opening one entry reduces it by one; "mark all as read" sets it to zero.
- [ ] A member removed from an office no longer sees, on the next page load, any entry about that office's clients, profiles or journeys, and the unread count drops accordingly.
- [ ] After a relationship ends, the investor's entries about that office's in-progress journey disappear, while entries about its closed journeys remain.
- [ ] An entry created at 23:30 Brasília time on 31/12 shows 31/12, not 01/01.
- [ ] A phase-overdue entry is never created for a phase whose conductor has no average duration.
- [ ] Cancelling a journey creates one inbox entry for the investor saying the journey was cancelled, with the reason, linked to the journey, and no entry about a final statement.
- [ ] After the relationship ends, the investor still finds the entry about a journey that was cancelled before the end, and no entry about one cancelled after it.
- [ ] The unread count is announced by screen readers on every authenticated page (SPEC-003).

# Out of Scope

- Which events exist, their recipients, preference management, digest timing and email delivery — SPEC-008.
- WhatsApp delivery, its consent and its enablement — SPEC-025 (D-55). The inbox does not depend on whether WhatsApp is enabled for a user.
- Real-time push (live update of the count without a page load), browser push and mobile push — not in the PRD; the count refreshes on page load.
- Deleting or archiving inbox entries, and an inbox retention period — not in the PRD. Removal of entries when an account is deleted follows SPEC-010.
- Messages written by users to each other — not in the PRD.
- The journey message history shown inside a journey — SPEC-021.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-023-01 | **The in-app entry follows the "receive this event type" preference but not the external channel choice; in-app cannot be switched off alone.** | In-app records every event regardless of preferences; in-app is one more channel the user can switch off | The PRD says every notification is also available in the platform, and lets the user choose per event whether to receive it (RF-NOT-03). Recording events the user opted out of would ignore that choice; making in-app switchable would let a user lose a notification from every channel while believing they still receive it. |
| DL-023-02 | **Email confirmation and password recovery are not mirrored.** | Mirror every notification literally, including account emails | Those emails carry single-use tokens (RNF-11); copying them into the inbox creates a second place a token can leak from. Password recovery is used by someone who cannot log in, so the entry would be useless anyway. This narrows "every notification" in the channels table and is listed as a PRD point to confirm. |
| DL-023-03 | **Access is checked when the inbox is read, and inaccessible entries are hidden.** | Keep all entries forever as delivered; delete entries when access ends | Keeping them shows a removed member data of the office they left, against RNF-29. Deleting them at the moment access ends needs every access change (removal, relationship end) to know about the inbox, and is irreversible if a member is re-added. A read-time check needs no coupling and is always correct. |
| DL-023-04 | **The unread count refreshes on page load, not in real time.** | Live updates over a persistent connection | The PRD asks for an unread indication, not immediacy; most events are daily digests or advisor actions the investor reads later. A persistent connection adds infrastructure for no stated need and can be added later without changing these rules. |
| DL-023-05 | **Opening an entry marks it read; displaying the list does not.** | Mark everything read when the list opens | Marking on display makes a user lose track of entries they scrolled past without reading, which defeats the unread indicator. |
