# SPEC-017 — Journey Documents & Photos

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#17](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/17) |
| **PRD source** | [Jornada de aquisição](RF-Jornada-de-Aquisição) (RF-JOR-14), [RNF](Requisitos-Não-Funcionais) (RNF-14, RNF-24), [Notificações](RF-Notificações) (event "Novo documento ou foto na jornada"), [Decisões](Questões-em-Aberto-e-Decisões) (D-14, D-38, D-41, D-53) |
| **Depends on** | [SPEC-002](SPEC-002-Access-Control-Isolation), [SPEC-010](SPEC-010-Privacy-Data-Rights), [SPEC-016](SPEC-016-Acquisition-Journey) |
| **Required by** | [SPEC-018](SPEC-018-Journey-Costs-Contributions), [SPEC-021](SPEC-021-Investor-Portal) |
| **Milestone** | M5 |

# Description

Journey documents are the evidence of the purchase: payment receipts, the ITBI tax slip, contracts, the updated *matrícula*, renovation photos. Putting them in one place, organized by phase, is one of the investor's core needs ("ver comprovantes, matrícula e fotos da obra em um só lugar"), and receipts later back the actual costs recorded in SPEC-018.

Two constraints shape this spec. The first is **who may see a file**: these documents carry personal and financial data of the investor and of third parties, and RNF-14 restricts access to the journey's conductor and its investor — not other offices of the same investor (RNF-16), not former members of the office (RNF-29), not the public. Access is therefore decided on every download, not when a link is shared, and files are never reachable through a permanent public address. The second is **how long a file must live**: documents of a closed journey are kept for 5 years after closing, the period in which the federal tax authority may audit capital-gains tax (RNF-24, D-38), and are deleted afterwards. The retention policy (period, start of the clock, which journeys it covers, the pending legal confirmation in Q-21) is owned by SPEC-010; this spec executes it for journey documents and photos and does not define a policy of its own.

Only the conductor uploads (D-14). The investor views and downloads; that experience is in SPEC-021.

# Business rules

## Attaching documents

| ID | Rule |
|---|---|
| BR-017-01 | The conductor attaches one or more files to a specific phase of a journey (RF-JOR-14). The investor, and anyone other than the conductor, cannot attach files (D-14). |
| BR-017-02 | Every document has a category — *comprovante* (receipt), *guia* (payment slip), *contrato* (contract), *matrícula*, *foto da obra* (renovation photo) or *outros* (other) — and may have a description. The category is required (RF-JOR-14). |
| BR-017-03 | Files can be attached to phases that are in progress or completed, while the journey is in progress. Pending and skipped phases accept no files (RF-JOR-14). |
| BR-017-04 | Accepted formats are PDF, JPEG, PNG, WebP and HEIC, up to 25 MB per file. The format is checked from the file content, not only from its name or declared type; a file that fails the check is refused with the reason. |
| BR-017-05 | A document of category *foto da obra* must be an image. |
| BR-017-06 | Each document records the phase, category, description, original file name, size, format, upload date and time, and the author (RF-JOR-14). |
| BR-017-07 | One upload action (one or more files sent together to one phase) produces one "new document or photo" event for the investor, listing how many files were added and to which phase. Delivery follows SPEC-008 and SPEC-023. |
| BR-017-08 | A document can be referenced as the receipt of an actual cost (SPEC-018, BR-018-04). The reference does not copy the file. |

## Managing documents

| ID | Rule |
|---|---|
| BR-017-09 | While the journey is in progress, the conductor can change a document's category and description. |
| BR-017-10 | While the journey is in progress, the conductor can remove a document. Removal deletes the file content; the document disappears from every view, and a cost that referenced it as a receipt shows "comprovante removido". |
| BR-017-11 | Every attach, metadata change and removal is recorded in the journey history (SPEC-016, BR-016-43) with the document's name, category and phase. The history keeps these metadata after removal, never the file content. |
| BR-017-12 | Once the journey is closed — completed, lost bid or cancelled — its documents cannot be added, changed or removed by anyone using the platform (SPEC-016, BR-016-42, BR-016-51; D-41). |

## Access

| ID | Rule |
|---|---|
| BR-017-13 | A journey's documents can be listed, viewed and downloaded only by the conductor (every current member of the office, or the self-advised investor) and the journey's investor (RNF-14). |
| BR-017-14 | Platform administrators have no access to journey documents, except the logged support access defined in SPEC-002 (RNF-19). |
| BR-017-15 | Access is checked on every request, against the current state: a member removed from the office, or an investor whose link ended while the journey was in progress, is refused from that moment (RNF-29, RF-CON-10). An investor keeps read-only access to the documents of journeys that were already closed when the link ended, whatever the outcome, cancelled included (SPEC-011, BR-011-25; RF-CON-10, D-28, D-41). |
| BR-017-16 | Files are never served from a permanent or public address. A download is served through a link that is issued only after the access check of BR-017-13–15 and that stops working 60 seconds after it is issued (SPEC-002, BR-002-09) (RNF-14). |
| BR-017-17 | Files are stored encrypted at rest and transferred only over encrypted connections. |
| BR-017-18 | Documents are listed grouped by phase, newest first within a phase; images are shown with a preview, other formats by name and category. |

## Retention

| ID | Rule |
|---|---|
| BR-017-19 | Documents of a closed journey — any outcome: completed, lost bid or cancelled — are kept for the retention period and from the clock start defined by SPEC-010 (SPEC-010, BR-010-18 and BR-010-19: 5 years from the closing date in the Brasília calendar; for a cancelled journey, the closing date is the cancellation date, SPEC-016, BR-016-49, D-41). The period is the single retention setting of SPEC-010 (SPEC-010, BR-010-24), pending legal confirmation (Q-21); this spec holds no setting of its own (RNF-24, D-38). |
| BR-017-20 | Every day this spec's purge deletes the files of each journey whose retention period has ended, from the day after the last day kept under the date rule of SPEC-010 (SPEC-010, BR-010-19, including the 29 February case), and logs as SPEC-010 requires (SPEC-010, BR-010-21). The journey keeps, for each deleted document, its metadata and the marker "removido pela política de retenção". |
| BR-017-21 | Documents of a journey in progress are never deleted by the retention rule. |
| BR-017-23 | Wherever a document's author is shown, a person who was removed from the office, left it, or deleted their account appears as "usuário removido" with the same number the person has in the journey history (SPEC-016, BR-016-54), never by name; the document, its metadata and its dates are kept (D-53, RNF-15). Pending legal confirmation (Q-21). |
| BR-017-22 | Closing an investor's or a member's account does not delete documents of journeys still within the retention period; such documents are kept only for the legal obligation and handled as defined in SPEC-010 (RNF-24). |

# Acceptance Criteria

- [ ] An office member attaches three photos to Reformar with category *foto da obra* in one action; all three appear under Reformar with author and time, and the investor gets one notification mentioning three files.
- [ ] Uploading without a category is refused; uploading without a description succeeds.
- [ ] A file renamed from `.exe` to `.pdf` is refused because its content is not a PDF; a 26 MB PDF is refused with the size limit stated.
- [ ] A PDF with category *foto da obra* is refused.
- [ ] Uploading to a pending or skipped phase is refused; uploading to a completed phase of an in-progress journey succeeds.
- [ ] The journey's investor cannot upload, change or remove a document, even by calling the API directly.
- [ ] A member of a different office that also advises the same investor cannot list or download the documents, and cannot learn whether the journey exists.
- [ ] A member removed from the office who still holds a download link obtained before removal cannot use it after at most 60 seconds from its issue, and cannot obtain a new one.
- [ ] After an office ends its link with a client, the client can no longer open documents of an in-progress journey but can still download every document of a closed journey from that office.
- [ ] A download link copied and opened 61 seconds after it was issued fails.
- [ ] Removing a document deletes its content; a cost that used it as a receipt shows "comprovante removido"; the history still shows who removed which file, and when.
- [ ] Changing a document's category is recorded in the history with previous and new values.
- [ ] Every write attempt on documents of a closed journey is refused.
- [ ] A journey closed on 15 May 2027 keeps its documents through 15 May 2032 and has them deleted on 16 May 2032 (Brasília dates); the journey then shows each document as "removido pela política de retenção".
- [ ] A journey closed by a lost bid, or cancelled, follows the same retention as one closed after the sale; for a journey cancelled on 15 May 2027 the documents are kept through 15 May 2032 and deleted on 16 May 2032.
- [ ] Every write to the documents of a cancelled journey is refused; the conductor and the journey's investor can still list and download them; an investor whose link ended can still download them.
- [ ] After the member who uploaded a photo is removed from the office, the document list and the history show "usuário removido 1" as author instead of the name, and the photo remains.
- [ ] A journey in progress for more than 5 years keeps all its documents.
- [ ] Changing the retention setting changes the deletion date of closed journeys whose documents have not yet been deleted.
- [ ] A HEIC photo taken on a phone is accepted and shows a preview to the investor on desktop and mobile.

# Out of Scope

- The investor's document view and download experience — SPEC-021 (RF-INV-05).
- AI reading of journey documents — SPEC-024.
- The property's *edital* (auction notice) and *matrícula* scraped from Caixa (RF-BUS-06) — those are property data (SPEC-005), not journey documents.
- Documents attached to a legal analysis — SPEC-015.
- Actual costs and their amounts — SPEC-018; this spec only provides the receipt file.
- The retention policy itself (period, clock start, setting, legal validation), retention of personal data and other journey data after account closure, and the overall privacy policy — SPEC-010.
- Storage quotas per office or per plan — not defined in the PRD.
- Malware scanning of uploaded files — not required by the PRD; the content-type check (BR-017-04) is the only content validation.
- Versioning or replacing a document in place — a wrong file is removed and uploaded again.
- Bulk download (zip) of a journey's documents.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-017-01 | **Category required, description optional.** | Both required (literal reading of "com categoria e descrição") | Renovation photos are uploaded in batches from a phone; a required description per photo turns a 30-second task into minutes, and advisors would type filler. The category already drives organization and the receipt link. **Spec-level, flagged for review.** |
| DL-017-02 | **Files accepted on in-progress and completed phases of an in-progress journey; never on pending or skipped phases, nor on closed journeys.** | Only the in-progress phase; any phase at any time | Receipts and the registered *matrícula* often arrive after the phase was marked completed; refusing them would push files into the wrong phase. Pending and skipped phases have no activity to document. Closed journeys are read-only so the final statement and the retained evidence stay stable (SPEC-016, DL-016-11). **Spec-level.** |
| DL-017-03 | **Formats PDF, JPEG, PNG, WebP, HEIC; 25 MB per file; content-sniffed.** | Any format; smaller limit (10 MB) | The PRD names no limits. HEIC is the default iPhone format and the product is mobile-first (RNF-07). Scanned contracts with many pages exceed 10 MB. Arbitrary formats cannot be previewed by the investor, and trusting the declared type lets executables through under a PDF name. **Spec-level.** |
| DL-017-04 | **The conductor can remove a document while the journey is in progress, and removal deletes the content.** | No removal; soft-delete keeping the content | A file uploaded to the wrong client's journey exposes one investor's data to another; keeping the content, even hidden, prolongs that exposure. The history keeps the fact of the removal (RF-JOR-13). Closed journeys stay immutable so the retained evidence cannot be pruned. **Spec-level.** |
| DL-017-05 | **Short-lived download links (60 seconds, the lifetime owned by SPEC-002, DL-002-06), issued after a per-request access check.** | Permanent private links; links valid for hours; 5 minutes | RNF-14 and RNF-29 require access to end immediately when a member is removed or a link ends. A long-lived link outlives the permission it was issued under; 60 seconds is enough to start a download, since the link only has to be opened, not to finish the transfer. The value is SPEC-002's, not repeated as a second choice here. |
| DL-017-06 | **One notification per upload action, not per file.** | One notification per file; daily digest | D-37 sends journey events individually, at the moment they happen; but 30 photos of one visit as 30 messages is noise the investor will mute. One message per action keeps "individual, when it happens" without the flood. **Spec-level.** |
| DL-017-07 | **Retention follows SPEC-010: it counts from the closing date for every outcome — completed, lost bid and cancelled — and the period is SPEC-010's single setting (SPEC-010, DL-010-05)** (D-41). | Count from the sale date; keep lost-bid or cancelled-journey documents for a shorter time; a separate setting for journey documents | RNF-24 ties retention to "encerramento". A lost-bid or cancelled journey may still hold payment receipts (the auction deposit, a paid ITBI) that matter for tax purposes; D-41 says a cancelled journey is read-only like any closed one, so it follows the same clock. D-38 is pending confirmation by a lawyer, so a single setting avoids a data migration if the period changes. A second setting here could drift from the one SPEC-010 records in the legal validation (SPEC-010, BR-010-26). |
| DL-017-08 | **Journey document retention prevails over account closure until the period ends.** | Delete the investor's journey documents within 30 days of account closure | RNF-24 itself carves out "salvo o que a lei obrigue a manter", and the 5-year period exists for a legal obligation. Deleting at account closure would break the office's ability to justify a capital-gains calculation. Pending legal confirmation with RNF-23 (Q-21). |
