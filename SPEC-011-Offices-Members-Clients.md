# SPEC-011 — Advisor Offices, Members & Clients

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#11](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/11) |
| **PRD source** | [Contas e planos](RF-Contas-e-Planos) (RF-CON-07–12, RF-CON-17–19), [Público-alvo](Público-Alvo), [Decisões](Questões-em-Aberto-e-Decisões) (D-06, D-07, D-09, D-10, D-27, D-28, D-41, D-45, D-46, D-47, D-53) |
| **Depends on** | [SPEC-001](SPEC-001-Accounts-Authentication), [SPEC-002](SPEC-002-Access-Control-Isolation), [SPEC-008](SPEC-008-Email-Notifications-Digest), [SPEC-012](SPEC-012-Plans-Subscriptions) |
| **Required by** | [SPEC-013](SPEC-013-Investor-Profile-Radar), [SPEC-015](SPEC-015-Manual-Legal-Analysis), [SPEC-016](SPEC-016-Acquisition-Journey) |
| **Milestone** | M3 (RF-CON-10 and RF-CON-11 are F2 and ship with M5) |

# Description

Who works for whom. This spec covers the advisor *escritório* (office), its members, the clients it registers, the link between an office and an investor, and the self-advised investor who acts as their own advisor.

The constraint that shaped it is that **the unit that pays and owns data is the office, while the unit that logs in is the person** (D-27). An office has many members, each with their own login and the same role. Clients, investor profiles, analyses and journeys belong to the office, so they outlive any member's departure. An investor is also a person, and can be the client of several offices at once (D-06). That person must see everything conducted *for them*, while each office sees only what *it* conducts. That holds even when two offices serve the same investor, and even when the investor also runs purchases alone. Every rule below follows from keeping these scopes apart. The isolation mechanism itself is SPEC-002's. This spec defines the scopes it isolates.

To name those scopes, the spec uses **conductor**: the party that owns and conducts profiles, analyses and journeys. A conductor is either an office or a self-advised investor acting for themselves. Self-advised mode (RF-CON-11) and ending a link (RF-CON-10) are F2 behaviours. They are specified here so the ownership model is complete from M3, and they ship with the journey work in M5.

Two decisions made after the first draft change the shape of the links. A client link is **an invitation the investor must accept**, not something an advisor can impose, and **either side can end it** (D-45). A self-advised account can **leave** the mode, but only when it has no journey in progress (D-46). When the office's plan lapses the office becomes read-only after a grace period, which this spec respects but SPEC-012 defines (D-47).

# Business rules

## Office

| ID | Rule |
|---|---|
| BR-011-01 | An **Office** is a conductor. It owns its clients, the investor profiles it creates, its legal analyses and the journeys it conducts. Data created by any member belongs to the office, not to that member. (RF-CON-17, D-27) |
| BR-011-02 | An office is created when the provider confirms the first advisor-plan payment made by an account that is not a member of any office (SPEC-012, BR-012-07). The subscribing account becomes its only member. A self-employed professional is an office with one member. (RF-CON-06, RF-CON-17) |
| BR-011-03 | An office has a name, given at creation and editable by any member. |
| BR-011-04 | An account is a member of at most one office at a time. |
| BR-011-05 | Every member has the same role and the same permissions. Any member can manage the office's clients, members, profiles, analyses, journeys and plan. The system has no owner, manager or read-only member. (RF-CON-12, RF-CON-18, D-09) |
| BR-011-06 | The plan and its limits belong to the office (SPEC-012, BR-012-06). (RF-CON-18) |
| BR-011-07 | Every change to office data records which member made it. After a member is removed or leaves, the history keeps their actions but shows the name as "usuário removido", with a stable per-person pseudonym inside the office so actions by the same person remain distinguishable. Pending lawyer confirmation (Q-21). (RF-CON-18, D-53, RNF-15) |

## Members

| ID | Rule |
|---|---|
| BR-011-08 | Any member can invite a person to the office by email. The invitation email is an account notification that cannot be turned off (SPEC-008). (RF-CON-19) |
| BR-011-09 | An invitation can be used once and expires 7 days after it is sent. Any member can revoke a pending invitation. Re-sending an invitation invalidates the previous one. (RF-CON-19) |
| BR-011-10 | To accept, the invitee signs in, or creates an account, with the invited email address, and that email must be confirmed (SPEC-001). Being signed in as a different email is not enough. An account that already belongs to another office, or is in self-advised mode, cannot accept (BR-011-04, BR-011-31). (RF-CON-18, RF-CON-19) |
| BR-011-11 | Any member can remove any other member, and any member can leave. The last remaining member can neither be removed nor leave. (RF-CON-19) |
| BR-011-12 | Removal takes effect immediately. From that moment every request by the removed account for office data is refused, even if the account still has a valid session (SPEC-002). (RF-CON-19, RNF-29) |
| BR-011-13 | A removed member's account keeps existing, with whatever access it has outside the office: searcher features, its own investor links, its own simulations. Clients, profiles, analyses and journeys the member created stay with the office, and the member's name on them is anonymized (BR-011-07). (RF-CON-17, RF-CON-19, D-53) |
| BR-011-14 | The members page lists the current members and the pending invitations, with who sent each invitation and when. (RF-CON-18) |

## Clients

| ID | Rule |
|---|---|
| BR-011-15 | A member registers a client by email. An office has at most one client per email address, so registering an email that is already its client is refused with an explanation. (RF-CON-07) |
| BR-011-16 | Registering a client sends an **invitation** by email that names the office. The client is `pending` and the link is **not active** until the invited person **accepts**. On acceptance, the account gains **investor** access for that link. Nothing is linked without acceptance, whether or not an account with that email already exists. (RF-CON-07, D-10, D-45) |
| BR-011-17 | To accept, the person signs in, or creates an account, with the invited email address, and that email must be confirmed (SPEC-001). Being signed in as a different email is not enough. The office can create investor profiles for a pending client (SPEC-013), and they are attached to the account on acceptance. (RF-CON-07, D-45) |
| BR-011-18 | Becoming an investor never creates a second account. The same login keeps its searcher features and gains the investor's view. (RF-CON-07, D-10) |
| BR-011-19 | An investor can be linked to several offices at once, and each link is independent of the others. (RF-CON-08, D-06) |
| BR-011-20 | An office sees, for each investor, only what it created: the client record, the profiles, the analyses it shares through journeys, and the journeys it conducts. It never sees another office's profiles or journeys for the same person. It never sees the person's self-advised data, favorites, saved filters, reminders or simulations, or any account data beyond name, email and phone. (RF-CON-08, RNF-16) |
| BR-011-21 | The client list shows, for each client: link status (`pending` = invitation awaiting acceptance, `active`, `ended`) and, when `pending`, whether the invitation has expired, the profiles the office created (active or paused), and the journeys the office conducts or has conducted for them. (RF-CON-09) |
| BR-011-22 | The office cannot change an investor's account data. Name, email and phone belong to the account (SPEC-001). For a pending client the office records a display name, which the account's own name replaces once the invitation is accepted. (RF-CON-09, RNF-13, D-45) |
| BR-011-35 | A client invitation can be used once and expires 7 days after it is sent, like a member invitation (BR-011-09). Any member can revoke a pending client invitation or re-send it, and re-sending invalidates the previous one. An expired invitation leaves the client `pending` and flagged as expired until it is re-sent or the client is removed. (RF-CON-07, D-45) |
| BR-011-36 | The investor can end any of their links from their own account, and sees which offices they are linked to. When the investor ends a link, the office's client list shows it as `ended` and records that the investor ended it. (RF-CON-10, D-45) |

## Ending a link (F2)

| ID | Rule |
|---|---|
| BR-011-23 | **Either side** can end a link: any member of the office, or the investor. The effects in BR-011-24 to BR-011-27 are the same whichever side ends it. (RF-CON-10, D-45) |
| BR-011-24 | Journeys in progress for that client stay with the office, which can keep conducting them. The investor stops seeing them immediately. (RF-CON-10, D-28, D-45) |
| BR-011-25 | The investor keeps **read-only** access to the office's journeys for them that had already ended when the link ended (closed, lost or cancelled), including those journeys' documents and final statements. (RF-CON-10, D-28, D-41, D-45) |
| BR-011-26 | The office's profiles for that client are paused automatically, and the investor stops seeing them. (RF-CON-10) |
| BR-011-27 | Ending the link of a pending client cancels that client's invitation. An investor who declines a pending invitation ends it the same way. (RF-CON-07, RF-CON-10, D-45) |
| BR-011-28 | Registering the same email again sends a new invitation, and the new link needs the investor's acceptance like any other. Journeys that were in progress when the earlier link ended do not become visible to the investor again. (RF-CON-10, D-28, D-45) |

## Self-advised investor (F2)

| ID | Rule |
|---|---|
| BR-011-29 | A searcher or investor account can turn on **self-advised mode** (*investidor autoassessorado*). Whether this needs a paid plan is TBD in the PRD (Q-15, SPEC-012). (RF-CON-11, D-07) |
| BR-011-30 | In self-advised mode the account is a conductor for itself only. It can create its own investor profiles, use the Radar, record legal analyses, and conduct journeys in which it is both conductor and investor. It cannot register clients or invite members. (RF-CON-11) |
| BR-011-31 | Self-advised mode and office membership exclude each other at any moment. An office member cannot turn self-advised mode on, and a self-advised account cannot accept an office invitation until it has left self-advised mode (BR-011-37). (RF-CON-11, BR-011-04, D-46) |
| BR-011-32 | Self-advised data (profiles, analyses, journeys) belongs to the account and is isolated from every office, including offices the person is a client of. Those offices never see it, and it never appears inside their data. (RF-CON-11, RNF-16) |
| BR-011-33 | A self-advised account can have at most **3** self-advised journeys in progress at the same time. A new one can start only once another ends, which includes a journey that is cancelled or whose bid is lost (D-41). The limit is fixed (D-07), it does not count journeys that offices conduct for the same person, and SPEC-016 enforces it on the server when a journey starts. (RF-CON-11, D-07) |
| BR-011-34 | A self-advised account that is also an office's client keeps its investor view of that office's journeys, alongside its own. (RF-CON-08, RF-CON-11) |
| BR-011-37 | A self-advised account can **leave** self-advised mode only when it has **no journey in progress** as conductor. Otherwise the request is refused, telling the person to finish or cancel those journeys first (SPEC-016). Its closed journeys (including lost and cancelled) stay visible to it, read-only, and its profiles are paused and kept. Afterwards the account can join an office (BR-011-10) or turn self-advised mode on again, which resumes its profiles. (RF-CON-11, D-46, D-41) |
| BR-011-38 | While the office is **read-only** because its plan lapsed past the grace period (SPEC-012, BR-012-21), members cannot register clients, create or change profiles, analyses, journeys or documents, and cannot end a client link from the office side. Members can still read everything, manage members (invite, remove, leave) and manage the plan, so the office can pay and can revoke a departed colleague's access. The investor can still end a link, and investors keep read access to their journeys. (RF-CON-18, D-47) |

# Acceptance Criteria

- [ ] After the first advisor-plan payment is confirmed, an office exists with the subscriber as its only member, and the subscriber can rename it.
- [ ] Member A invites an email with no account. The person signs up with that email, confirms it, accepts, and then sees the office's clients and journeys like A does, with the same actions available.
- [ ] A removed member B's name in office history and records is replaced by "usuário removido". Every action by B carries the same pseudonym, which differs from other removed members' pseudonyms. Journeys and records themselves are intact.
- [ ] Accepting an invitation while signed in as a different email is refused. An unconfirmed account with the invited email cannot accept until its email is confirmed.
- [ ] An invitation opened on day 8 is refused as expired. After a re-send, the new link works and the old link is refused.
- [ ] An account that is a member of office X cannot accept an invitation to office Y until it leaves X.
- [ ] Member B is removed while B has an open session. B's next request for any office client, profile, analysis or journey is refused. B is not logged out, and can still search and use their favorites.
- [ ] A journey started by B before B's removal remains in the office and is still conducted by the other members. Its history shows B's actions as "usuário removido" under one stable pseudonym, not as B's name (D-53).
- [ ] The last member of an office cannot leave, and cannot be removed by an API call.
- [ ] Registering a client by the email of an existing confirmed account sends an invitation and leaves the link `pending`. Until the person accepts, the office sees no data of theirs beyond the email and display name the office entered, and the person sees nothing from the office. After they accept, the link is active and the office sees the client's name, email and phone, but none of their favorites, saved filters or other offices.
- [ ] Registering a client by the email of an unconfirmed account sends the invitation, but acceptance is refused until that email is confirmed.
- [ ] Registering a client by an email with no account sends an invitation. The office creates a profile for the pending client. After the person signs up, confirms and accepts, the link is active and the profile is attached to the new account.
- [ ] A client invitation opened on day 8 is refused as expired and the client shows as pending with an expired invitation. After a re-send, the new link works and the old one is refused. A member can revoke a pending client invitation, and the invitation is then unusable.
- [ ] Accepting a client invitation while signed in as a different email is refused.
- [ ] Registering the same email twice in one office is refused. Registering it from a second office creates a second, independent link: an investor with two advisors.
- [ ] With two offices serving one investor, each office's client view shows only its own profiles and journeys. A request by office X for office Y's journey with that investor, crafted directly against the server, is refused.
- [ ] The client list shows link status, the profiles and the journeys for each client.
- [ ] Ending a link from the office side (F2): the investor immediately stops seeing the in-progress journey, still sees an ended journey (including a cancelled one) read-only with its documents and final statement, and every write attempt is refused. The office's profiles for that client are paused.
- [ ] Ending a link from the investor's side (F2) has exactly the same effects. The office's client list shows `ended` and that the investor ended it, and the office keeps conducting the in-progress journeys. An investor who declines a pending invitation leaves the link `ended` and the invitation unusable.
- [ ] After a link is ended and the same email registered again, the journey that was in progress at the time is still not visible to the investor.
- [ ] Ending a pending link from the office side makes its invitation unusable.
- [ ] Self-advised (F2): a searcher turns on self-advised mode, creates their own profile and starts 3 journeys. A 4th start is refused (SPEC-016). Once one ends or is cancelled, a new start succeeds. Journeys an office conducts for the same person neither count towards the 3 nor are blocked by them.
- [ ] An office that has the self-advised person as a client sees none of that person's self-advised profiles, analyses or journeys.
- [ ] Leaving self-advised mode (F2) with one journey in progress is refused with the reason. After that journey closes or is cancelled, leaving succeeds: the closed journeys (including cancelled and lost) stay visible read-only, the profiles are paused, and the account can now accept an office invitation or turn the mode on again.
- [ ] Office read-only (after the grace period, SPEC-012): a request by a member to register a client, change a profile or edit a journey is refused, reading still works, and a member can still remove a colleague and update the plan. An investor can still end a link.
- [ ] An office member's attempt to turn on self-advised mode is refused. A self-advised account's attempts to register a client or invite a member are refused by the server.

# Out of Scope

- Plans, payment, the office's active-journey limit and the grace period before an office becomes read-only: SPEC-012.
- Creating journeys and enforcing the journey-start limits, both the office limit and the self-advised limit of 3: SPEC-016.
- The isolation mechanism, permission checks and audited admin access: SPEC-002.
- The investor's journey screens and holdings: SPEC-021 and SPEC-022.
- Different roles or permissions inside an office: excluded by the PRD (D-09).
- One account belonging to several offices, transferring or merging offices, and deleting an office. Not in the PRD.
- A member limit per plan. The PRD does not define one (Q-15).
- A searcher hiring an advisor from the portfolio (RF-POR-06): TBD in PRD (Q-22).
- What happens to links and office data when an account is deleted: SPEC-010.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-011-01 | **The office, not the member, owns clients, profiles, analyses and journeys** (RF-CON-17, D-27). | Member-owned data shared within the office | If members owned data, removing a member would orphan their clients' journeys mid-purchase, or force a transfer step the PRD never mentions. Office ownership makes removal a pure loss of access. |
| DL-011-02 | **Each member has their own login** (D-27). | One shared login per office | A shared login cannot say "who made each change" (the RF-CON user story), and it cannot remove one person's access (RNF-29) without changing the password for everyone. |
| DL-011-03 | **An account belongs to at most one office.** *(Spec-level.)* | Allow membership in several offices | With several memberships, one session would hold more than one office's data, and every action (registering a client, starting a journey) would first need an "acting as" choice. That raises the risk of breaking RNF-16 for a case the PRD never asks for. |
| DL-011-04 | **The last member cannot leave or be removed.** *(Spec-level.)* | Delete the office when it empties; allow an office with no members | An office with no members leaves its investors' in-progress journeys with nobody to conduct them, and deleting it would destroy documents that must be kept for 5 years (RNF-24). |
| DL-011-05 | **A client link becomes active only when the invited investor accepts, whether or not an account exists** (D-45, replaces RF-CON-07's automatic linking). The accepting email must be confirmed. *(The confirmation guard is spec-level.)* | Link an existing confirmed account immediately and only notify it (the earlier rule); link unconfirmed accounts too | An immediate link lets any advisor attach any person to their office and expose that person's presence and, later, journeys, without consent. Acceptance puts the person in control. Linking an unconfirmed account would let someone who registered another person's email first see the journeys meant for the real owner. |
| DL-011-06 | **Offices can create profiles for pending clients.** *(Spec-level.)* | Block profiles until the person has an account | Advisors take on clients before those clients sign up, and blocking would leave the Radar idle for exactly the clients being onboarded. The profile is office data either way, so creating it early exposes nothing to anyone else. |
| DL-011-07 | **Ending a link pauses the office's profiles for that client.** *(Spec-level.)* | Keep the profiles active; delete them | Leaving them active keeps running the Radar on someone who is no longer a client, which is processing nobody asked for. Deleting them destroys office data that may matter if the client returns. Pausing stops the processing and keeps the data. |
| DL-011-08 | **Re-linking does not reveal journeys that were in progress when the link ended.** *(Spec-level.)* | Restore visibility of all journeys the office conducted for that person | D-28 says in-progress journeys "ficam com o assessor". Silently restoring them would expose whatever the office recorded while the person was not a client. |
| DL-011-09 | **The self-advised investor is a personal conductor, separate from every office.** *(Spec-level.)* | Model it as a hidden one-member office with the person as its only client | A hidden office would inherit office behaviour the PRD denies the self-advised investor: inviting members, registering clients, and a limit set by plan instead of the fixed 3 of D-07. It would also blur RNF-16 when that person is also another office's client. |
| DL-011-10 | **Self-advised mode and office membership exclude each other at any moment, but an account can move between them by leaving self-advised mode first** (D-46). *(Exclusion is spec-level, from the literal RF-CON-11: "investidor ou buscador".)* | Let an office member also be self-advised; make self-advised mode permanent | When a member starts a journey, it would then be ambiguous whether it belongs to the office or to them personally, and which limit applies. RF-CON-11 names only searchers and investors. Because leaving needs no journey in progress (DL-011-15), the account never carries personal in-flight purchases into an office. |
| DL-011-11 | **Member invitations expire after 7 days and can be used once.** *(Spec-level.)* | No expiry; the same expiry as password-reset links | An invitation that never expires grants office access to whoever finds an old email. A password-reset expiry of one hour is too short for a colleague to act on. |
| DL-011-12 | **An office sees only the investor's name, email and phone.** *(Spec-level, from RF-CON-08 and RNF-16.)* | Show the investor's full account, including favorites and saved filters | Favorites and searches are the person's own activity and may involve other advisors. RNF-16 limits an office to its own data. |
| DL-011-13 | **Client invitations expire after 7 days, like member invitations.** (D-45) *(Expiry is spec-level.)* | No expiry; a different period | An old invitation email that never expires lets whoever finds it accept a link to the office. The same period as member invitations (DL-011-11) keeps one rule to explain. |
| DL-011-14 | **Either side can end a link, with the same effects** (D-45). | Only the advisor can end it (the earlier rule); the investor must ask the advisor | A person who did not ask for an advisor, or has changed advisors, would depend on the advisor's goodwill to stop being linked. Identical effects mean in-progress journeys stay with the office (D-28) whoever ends the link, so the investor's exit cannot orphan a purchase. |
| DL-011-15 | **Leaving self-advised mode is allowed only with no journey in progress; closed journeys stay readable, and profiles are paused and kept** (D-46). *(Pausing the profiles is spec-level.)* | Never allow leaving; allow leaving and close or transfer journeys; delete the profiles | Leaving with journeys in flight would strand real purchases with no conductor. Closed journeys are history the person is entitled to keep seeing. Deleting profiles destroys data the person may want if they return, and leaving them active keeps the Radar running for a conductor mode that is off. |
| DL-011-16 | **A read-only office can still manage members and the plan, and the investor can still end a link** (D-47). *(Spec-level.)* | Freeze every office action, including members and plan | The office cannot restore itself if it cannot update the plan, and it must be able to remove a departed colleague's access while locked. Letting the investor leave protects the person from a link to an office that can no longer serve them. |
| DL-011-17 | **A removed member's name in office history is replaced by "usuário removido" plus a stable per-person pseudonym** (D-53, replaces keeping the name visible; pending lawyer confirmation, Q-21). | Keep the name visible forever; remove authorship entirely | Keeping the name conflicts with the removed person's data rights (RNF-15). Dropping authorship loses the ability to tell which actions came from the same person, which an office needs when reviewing a journey's history. |
