# SPEC-002 — Access Control & Tenant Isolation

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#2](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/2) |
| **PRD source** | [Contas, papéis e planos](RF-Contas-e-Planos) (RF-CON-16), [Suporte e administração](RF-Suporte-e-Administração) (RF-ADM-06), [Requisitos não funcionais](Requisitos-Não-Funcionais) (RNF-12, RNF-14–19, RNF-29), [Decisões](Questões-em-Aberto-e-Decisões) (D-45, D-47, D-53) |
| **Depends on** | [SPEC-001](SPEC-001-Accounts-Authentication) |
| **Required by** | [SPEC-009](SPEC-009-Support-Account-Admin), [SPEC-010](SPEC-010-Privacy-Data-Rights), [SPEC-011](SPEC-011-Offices-Members-Clients), [SPEC-012](SPEC-012-Plans-Subscriptions), [SPEC-016](SPEC-016-Acquisition-Journey), [SPEC-017](SPEC-017-Journey-Documents-Photos) |
| **Milestone** | M0 |

# Description

Who may see and change what. This spec makes "each advisor sees only their own clients" a security boundary, not a query habit. Later specs build on it: offices (SPEC-011), plans (SPEC-012), journeys (SPEC-016), documents (SPEC-017), the investor portal (SPEC-021).

Two facts shaped it. First, a company linked to the platform's operation also works as an advisor (RNF-17). Other advisors will bring their clients only if isolation holds against that company and against the platform operator too (risk RI-05). Second, one investor can be the client of several competing offices at once (RF-CON-08). The person is shared; the data is not. The unit of isolation is therefore not the person and not the individual member. It is the **conducting party**: the *escritório* (advisor office) that owns its clients, investor profiles, legal analyses and journeys (RF-CON-17), or the self-advised investor who conducts their own journeys (RF-CON-11). The investor is the one viewer allowed across offices, and only into the journeys where they are the investor (RNF-18).

The admin sits outside every conducting party. The admin cannot see client data, with one narrow, logged exception: a support request the data's owner opened and in which they allowed support to look (RF-ADM-06, RNF-19). Until support requests exist (SPEC-009), that exception does not exist either. Before SPEC-009 the admin has no path to client data at all, which is the safe direction to fail.

Terms used here: **owner**, the conducting party a record belongs to. **Member**, an account that belongs to an office (SPEC-011). **Investor of a journey**, the client account a journey is conducted for. **Client data**, everything an owner holds about its clients: client lists, investor profiles, Radar matches, legal analyses, journeys and everything inside them (phases, checklists, documents, photos, costs, contributions, messages, statements).

# Business rules

## Ownership

| ID | Rule |
|---|---|
| BR-002-01 | Every client data record has exactly one owner, set when the record is created. It is either an office or a self-advised investor. No product action ever changes the owner, so ownership never moves between offices (RF-CON-17, RNF-16). |
| BR-002-02 | An account's own data belongs to that account alone. No office sees it, not even an office that has the account as a client. This covers favorites, saved filters, alerts, reminders, calculator simulations not attached to a journey, and notification preferences (RNF-16, RNF-18). |

## Who may see what

| ID | Rule |
|---|---|
| BR-002-03 | An office member can read and act on all data the office owns. Every member has identical permissions (D-09). A member cannot see anything another office owns (RNF-16). |
| BR-002-04 | An office never sees data another office owns about the same person. It also never learns whether that person is a client of another office or conducts self-advised journeys. No response, count, error message, search result, suggestion or notification reveals it (RNF-16, RF-CON-08). |
| BR-002-05 | An investor can read the journeys where they are the investor: those of every office that conducts one for them, plus their own self-advised journeys. They see nothing else the offices own, such as other clients, office lists or the office's internal data (RNF-18). What an investor sees inside a journey is defined by SPEC-021. |
| BR-002-06 | Investor access to a journey conducted by an office is read-only. The investor never changes phases, checklists, costs or contributions, and never uploads documents or photos to it (D-14, RNF-14). |
| BR-002-07 | When a link between an office and an investor ends, whichever side ends it (SPEC-011, BR-011-23), the investor loses access to that office's in-progress journeys at once. They keep read-only access to that office's journeys that were already closed when the link ended, including documents and the final statement (SPEC-011, BR-011-25; D-28, D-45, RNF-18). |
| BR-002-08 | Only the conducting party (the office's members, or the self-advised investor) and the investor of the journey can read a journey's documents and photos. Each file access is authorized at the moment it happens. No journey file is ever reachable through a permanent or public link (RNF-14). |
| BR-002-09 | A link to download a journey file is issued only to an authorized account, at the moment it asks, and stops working **60 seconds** after it is issued. Such links are never stored, emailed or included in notifications. Notifications link to the journey page, which checks access (RNF-14, RNF-29). |

## Server-side enforcement

| ID | Rule |
|---|---|
| BR-002-10 | The server checks every permission on every request, whatever the interface shows or hides: persona capability, ownership, plan entitlement and plan limit. A hand-crafted request for something the account may not do is refused (RF-CON-16, RNF-12). |
| BR-002-11 | The owner a request acts on is derived on the server from the authenticated account's current memberships and links. It is never taken from an office, owner or account identifier supplied in the request path, query, body or headers (RNF-16). |
| BR-002-12 | A request for a record the account may not access gets exactly the same response as a request for a record that does not exist. The response never confirms that the record exists (RNF-16). |
| BR-002-13 | Plan entitlements and limits come from the office's plan (SPEC-012) or from the self-advised limit (SPEC-011). A limit check and the action it guards happen as one step: concurrent requests can never push the count past the limit (RF-CON-16, RNF-12). |
| BR-002-14 | Personas are derived from relationships, not stored as a role the account can hold or claim. **Searcher**: every active account. **Advisor**: a member of an office with an active advisor plan (SPEC-012). **Investor**: an account with at least one **active** client link (a pending invitation grants nothing) or one journey as investor (SPEC-011, D-45). **Self-advised investor**: as defined in SPEC-011. One account may hold several personas at once (RNF-12, D-10). |
| BR-002-15 | Authorization uses current state on every request, never a copy taken at sign-in. After a member is removed from an office, every later request from that account for the office's data is refused. This includes requests from sessions opened before the removal, and download links (BR-002-09) (RNF-29). |
| BR-002-16 | A removed member keeps their account and their own data (BR-002-02). They lose all access to the office's data: lists, journeys, documents and figures. They stop receiving notifications about the office's clients and journeys, including digests generated after the removal (RNF-29). |
| BR-002-30 | The server refuses every write to an office's journeys, profiles, clients and documents while the office is **read-only** (its plan has been lapsed beyond the 10-day grace period, SPEC-012, BR-012-28). Reads, member management and plan management stay allowed, and an investor's own link can still be ended. The state is read from the stored subscription on each request (RF-CON-16, D-47). |

## Change history

| ID | Rule |
|---|---|
| BR-002-17 | Every change to a journey, a cost or a contribution (*aporte*, money the investor puts into the purchase) is recorded with the time, the individual account that made it (never only the office), and the values before and after. Times are shown in Brasília time (SPEC-003, BR-003-23) (RNF-15). |
| BR-002-18 | History entries are append-only. No product action edits or deletes them, including actions by the admin. Deleting a cost or a contribution adds an entry recording the deletion. The only change to an existing entry is the anonymization of its author's name when that person is removed or deleted (BR-002-19), which never alters the entry's values or time (RNF-15, D-53). |
| BR-002-19 | Changes made by a member who is later removed, who leaves, or whose account is deleted stay in the history, visible to the office, but the person's name is replaced by "usuário removido". Each person keeps a stable pseudonym inside the journey, so entries by the same person remain distinguishable from entries by others. The same applies to an investor whose account is deleted. Pending lawyer confirmation (Q-21) (RNF-15, RNF-29, D-53). |

## Platform-linked advisors

| ID | Rule |
|---|---|
| BR-002-20 | Offices of companies linked to the platform's operation have exactly the same permissions as any other office. No flag, plan, setting or configuration lets an office access more than its own data (RNF-17). |
| BR-002-21 | An account with admin capability cannot be an office member, cannot be an investor and cannot conduct journeys. An account that is any of those cannot have admin capability. A person who does both uses two separate accounts (RNF-17, RNF-19). |
| BR-002-22 | The terms of use state the isolation guarantee, including that platform-linked advisors get no extra access (SPEC-010, BR-010-07) (RNF-17). |

## Admin access

| ID | Rule |
|---|---|
| BR-002-23 | Admin capability grants the platform-operation functions: import monitoring (SPEC-004), account administration (SPEC-009), calculator defaults (SPEC-014) and coupons (SPEC-026). It grants no access to client data and no access to accounts' own data (BR-002-02) (RF-ADM-06, RNF-19). |
| BR-002-24 | The admin can see client data only through a **support access grant**. A grant can exist only for a support request opened by the account whose data it is, in which that account explicitly allowed the support team to view its data (SPEC-009, BR-009-08). There is no other path (RF-ADM-06, RNF-19). |
| BR-002-25 | A support access grant is read-only. It never covers more than the requesting account can see itself. For an office member, it covers what that member can see of their office. For an investor, it covers their own journeys as they see them (RF-ADM-06). |
| BR-002-26 | A grant ends at the first of: the support request is closed, the requester withdraws permission (SPEC-009, BR-009-08), or **7 days** pass since the grant was opened (RF-ADM-06, RNF-19). |
| BR-002-27 | Every read of client data under a grant is logged with the admin account, the support request, the owner, the record read and the time. The log is append-only. No product action edits or deletes it, including actions by the admin. If the log entry cannot be written, the read is refused (RNF-19). |
| BR-002-28 | Application logs and error reports contain no client data: no journey content, document content, financial figures, investor profiles or support-request messages. Reading them would otherwise be admin access with no grant and no log entry (RNF-19). |

## Background processing

| ID | Rule |
|---|---|
| BR-002-29 | Jobs that work across owners, such as the daily Radar, digests and reminders, deliver each owner's data only to accounts entitled to it **at delivery time**. A job never writes one owner's data into another owner's records or messages (RNF-16, RNF-29). |

# Acceptance Criteria

- [ ] Offices A and B both have investor X as a client. A member of A sees X with A's profile and A's journeys only. A request from A's member for one of B's journeys gets the same status and body as a request for a random nonexistent identifier.
- [ ] When office A registers X's email while X is already B's client, nothing in A's responses, emails or screens reveals B.
- [ ] Investor X sees journeys from A, from B and their own self-advised journeys in one list. A request from X for a journey of another client of A is answered as nonexistent.
- [ ] Investor X's attempts to advance a phase, tick a checklist item, record a cost or upload a document in A's journey are refused through the API.
- [ ] A request from a member of A that puts B's office identifier in the body, query or a header returns no B data and acts on A or on nothing.
- [ ] A self-advised investor's own journeys and profile are not visible to any office they are a client of.
- [ ] Favorites, saved filters, reminders and loose simulations of investor X are not visible to office A.
- [ ] A member of A is removed. Their next request, from a session opened before the removal, is refused for every A record. The next digest they receive contains no A data.
- [ ] A file link issued to a member 30 seconds before their removal stops working no later than 60 seconds after it was issued. No file link appears in any email.
- [ ] A journey file link opened 61 seconds after it was issued is refused. No API response contains a permanent or public URL for a journey file.
- [ ] Changes made by a removed member, or by one whose account was deleted, stay in the journey history with the name replaced by "usuário removido" and the same pseudonym on each of that person's entries, different from other people's. Times and before and after values are unchanged (D-53).
- [ ] Deleting a cost leaves a history entry with author, time in Brasília time, and the deleted values. No API, including admin APIs, edits or deletes a history entry.
- [ ] An office whose plan has lapsed is refused a paid feature through a hand-crafted API request, even while the interface still shows the old plan from cache.
- [ ] Two simultaneous requests to start a journey, made when the office is one below its limit, result in exactly one success.
- [ ] An investor whose link with A ended, ended by A or by the investor, no longer sees A's in-progress journeys, and still sees A's closed journeys read-only with documents and final statement. A client whose invitation is still pending sees nothing of A's and is not yet an investor of A (D-45).
- [ ] A write request for a journey, profile, client or document of an office that is read-only after its grace period (SPEC-012, BR-012-28) is refused, including one crafted directly against the server. Reads, member management and plan management still work (D-47).
- [ ] An admin account without a grant is refused on every client data endpoint, read or write.
- [ ] An admin cannot open a grant for a support request whose requester did not allow data access.
- [ ] Under a grant from investor X's support request, the admin sees X's journeys read-only. Write attempts are refused. Each read produces one access log entry. After the request is closed, the next admin read is refused.
- [ ] A grant opened 7 days and 1 minute ago is refused even if the support request is still open.
- [ ] Trying to add an admin account as an office member, or to give admin capability to an office member, is rejected.
- [ ] No configuration value, plan or flag lets an office read another office's data. This is checked by reviewing every setting that affects access.
- [ ] Seeded marker values (an investor profile field, a cost amount, a document name, a support message) are run through a full journey, digest and support cycle. They do not appear in application logs or error reports.
- [ ] An automated isolation test exists for every owned record type and goes through the API, not only the storage layer. Adding a new owned record type without one fails the build.

# Out of Scope

- Creating offices, inviting and removing members, linking and unlinking clients, and the self-advised status (SPEC-011). This spec defines what those relationships grant.
- Plan definitions, prices and limit values. TBD in PRD (Q-15); see SPEC-012.
- What the investor sees inside a journey (SPEC-021) and how the change history is shown (SPEC-016).
- The anonymity rules of the public advisor portfolio (RNF-28, SPEC-027).
- The support request lifecycle (SPEC-009) and data subject rights over data an office holds (SPEC-010).
- Roles within an office. All members are equal (D-09).
- Access at the infrastructure level: database consoles, backups, the hosting provider's tools. This is operational procedure, not a product path, and is listed as an open point.
- Encryption at rest, network firewalls and other infrastructure controls.
- Impersonation (an admin acting as a user). Not built.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-002-01 | **The unit of isolation is the conducting party (office or self-advised investor), not the person or the member.** (RF-CON-17, D-27) | Each member owns the records they create. The investor owns their journeys. | Member ownership breaks team continuity and RNF-29: a removed member would take their clients' records along, or leave them stranded. Investor ownership would let every office see the other offices' journeys for a shared client, which RNF-16 forbids. |
| DL-002-02 | **Records owned by someone else respond exactly like nonexistent records.** | Respond "forbidden". | A "forbidden" answer confirms the record exists. Applied to journey or client identifiers, it tells office A that a person has a relationship elsewhere, which BR-002-04 forbids. |
| DL-002-03 | **Personas are derived from relationships, not stored as a role.** | One role field on the account (for example free, standard, premium, admin). | One field cannot express "investor of office A and member of office B". It also goes stale when a link ends or a plan lapses, and it is exactly the attribute that RNF-13 forbids users to change. If it does not exist, it cannot be tampered with. |
| DL-002-04 | **Admin access goes only through an opt-in support grant: read-only, never wider than the requester's own view, and limited in time.** (RF-ADM-06, RNF-19) | Admin may browse anything as long as it is logged. The support request alone authorizes access, without opt-in. Impersonation. | Logged browsing breaks "only to answer a support request". Access without opt-in surprises users who wrote about billing and did not expect their journeys to be opened. Impersonation allows writes and would put the admin's actions under the user's name in the history (RNF-15). The 7-day ceiling stops a forgotten open request from keeping a door open. |
| DL-002-05 | **Admin accounts and client accounts are separate.** | One account may be both admin and advisor or investor. | The platform-linked advisor of RNF-17 is the obvious case. A person who is both admin and Efetive advisor would have a silent path into competitors' data through admin screens. With separate accounts, every crossing is a grant with a log entry. |
| DL-002-06 | **Journey file links are issued on demand and expire in 60 seconds.** | Permanent public URLs. Signed links valid for an hour. Stream every file through the application. | Public URLs leak when forwarded and keep working after a member is removed. Hour-long links break the "immediately" of RNF-29. Streaming every photo through the application is the strictest option but loads the application servers with large media for little gain over 60 seconds. |
| DL-002-07 | **Logs carry no client data.** | Allow client data in logs and restrict who reads them. | Whoever reads the logs is the platform team, so client data in logs is unlogged admin access by construction. That defeats RNF-19 no matter how log access is controlled. |
| DL-002-08 | **An account's own data (favorites, filters, reminders, loose simulations) is invisible to its advisors.** | Advisors see their clients' favorites to help them. | The PRD gives advisors their clients' list, profiles and journeys (RF-CON-09), nothing else. Exposing a client's private browsing to every office they work with, including competing ones, is the conservative line to avoid crossing without a product decision. |
| DL-002-09 | **The history is append-only, even for the admin, with one exception: a removed or deleted person's name is anonymized** (D-53). | Allow the admin to correct entries. Keep every name visible forever (the earlier rule). | The history exists so an investor can trust who did what and when (RNF-15). If anyone can edit it, it proves nothing. Mistakes are corrected with a new change, which is itself recorded. Anonymizing a name does not change what was done or when, and the stable pseudonym keeps "who did what" provable between entries, while the person's data rights (SPEC-010) are respected. |
