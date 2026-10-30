# SPEC-015 — Manual Legal Analysis

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#15](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/15) |
| **PRD source** | [Análise pré-arremate](RF-Análise-Pré-Arremate) (RF-ANA-01, RF-ANA-02, RF-ANA-06), [Requisitos não funcionais](Requisitos-Não-Funcionais) (RNF-20), [Decisões](Questões-em-Aberto-e-Decisões) (D-14, D-20, D-24, D-53) |
| **Depends on** | [SPEC-005](SPEC-005-Public-Search-Property-Page), [SPEC-011](SPEC-011-Offices-Members-Clients) |
| **Required by** | [SPEC-013](SPEC-013-Investor-Profile-Radar), [SPEC-016](SPEC-016-Acquisition-Journey), [SPEC-021](SPEC-021-Investor-Portal), [SPEC-024](SPEC-024-AI-Document-Analysis) |
| **Milestone** | M4 |

# Description

The advisor records their legal opinion on a property before the bid: the risks found in the *edital* (the sale notice), the *matrícula* (the property's registry record), the debts and any lawsuits that affect the property, plus a conclusion. This is the manual half of the PRD's legal analysis (D-20). The AI half, which reads the documents itself, is F3 and lives in SPEC-024. That spec builds on this one: what the AI produces is reviewed and recorded as an analysis in the shape defined here.

The constraint that shaped this spec is **privacy** (RF-ANA-06, RNF-20, D-24). A legal analysis of a repossessed property naturally touches the people attached to it: the former owner, the occupant, parties to lawsuits. The PRD forbids building a profile of those people from their CPF (the individual taxpayer number). The analysis must concern the property and its *matrícula*, and nothing else. This spec enforces that through structure. The analysis has no field for a person, no lookup by CPF, and no search across analyses by person. Free-text fields are not scanned, because a scanner would block legitimate references to property-linked lawsuits. The legal validation of processing third-party data (RNF-23) is still pending and belongs to SPEC-010.

The second tension is **who sees the analysis, and when**. Before the bid, the analysis is the conductor's working material, visible only inside the office. Once a journey exists, it becomes "the opinion that grounded the purchase", and the investor must be able to see it (RF-ANA-02, F2). The analysis is therefore attached to the property, owned by the conductor, and revealed to an investor only through a journey that conductor runs for them.

# Business rules

## Recording

| ID | Rule |
|---|---|
| BR-015-01 | Only a conductor records analyses: an office member for their office, or a self-advised investor for themselves (SPEC-011, BR-011-30). Searchers and investors cannot record one, and the server refuses their attempts. (RF-ANA-01) |
| BR-015-02 | An analysis has: a **conclusion**, which is required and is one of favourable, favourable with reservations or unfavourable; a **list of risks found**, zero or more; **observations** in free text; and **attachments**. (RF-ANA-01) |
| BR-015-03 | Each risk has a category and a description. Categories: occupation; debts and who pays them; encumbrances and restrictions on the *matrícula*; lawsuits affecting the property; divergence of area or address; other. (RF-ANA-01) |
| BR-015-04 | A conclusion of "favourable with reservations" or "unfavourable" requires at least one risk. (RF-ANA-01) |
| BR-015-05 | An analysis is attached to one Caixa property and owned by the conductor that recorded it. A conductor has at most one analysis per property. (RF-ANA-01, RF-ANA-02) |
| BR-015-06 | Every save creates a new **revision** that records its author and time. Earlier revisions are kept and can be viewed. When the author is removed from the office, leaves it, or deletes their account, the revision stays but shows "usuário removido" with a stable pseudonym in place of the name, so revisions by the same person remain distinguishable (SPEC-002, BR-002-19). (RF-ANA-01, D-14, D-53) |
| BR-015-07 | Members of the owning conductor see the current analysis, and can open its history, from the property page and from the property's Radar opportunities (SPEC-013). Public property pages, searchers and other conductors never see it. (RF-ANA-01, RF-ANA-02) |
| BR-015-08 | An analysis remains available after its property becomes unavailable or leaves the Caixa listings. (RF-ANA-02) |
| BR-015-09 | An analysis can be deleted only while no journey run by the same conductor exists for that property. After that it can only be revised. (RF-ANA-02) |

## Investor visibility (F2)

| ID | Rule |
|---|---|
| BR-015-10 | When a conductor runs a journey for a property it has analysed, the journey's investor sees that analysis read-only: the current revision and its history, with conclusion, risks, observations, attachments, the conductor's name and the revision dates (SPEC-016). (RF-ANA-02) |
| BR-015-11 | An investor whose journeys are run by different offices sees, for each journey, only the analysis of the office running it, never another office's analysis of the same property. (RF-ANA-02, RNF-16) |
| BR-015-12 | Once a link ends, the investor sees an analysis only as part of the ended journeys they keep read-only (SPEC-011, BR-011-25). (RF-ANA-02, D-28) |
| BR-015-13 | The investor can never change an analysis or add to it, and the server refuses such attempts. (RF-ANA-02, D-14) |

## Attachments

| ID | Rule |
|---|---|
| BR-015-14 | Attachments can be PDF, JPEG or PNG files, up to 20 MB each and 20 per analysis. Other types or sizes are refused, with a message saying why. (RF-ANA-01) |
| BR-015-15 | Attachments are reachable only by members of the owning conductor and, through a journey, by its investor. Each download is authorised at the moment of the request, and the link it uses expires after a short time. No attachment has a public address. (RF-ANA-01, RF-ANA-02) |

## Privacy

| ID | Rule |
|---|---|
| BR-015-16 | An analysis concerns only the property and its *matrícula*. It has no field for a CPF, CNPJ (the company taxpayer number), or personal details of an occupant or owner. The server rejects any such field sent to it. (RF-ANA-06, RNF-20, D-24) |
| BR-015-17 | The platform performs no lookup by CPF or CNPJ and creates no record of a person (occupant, owner or party to a lawsuit) from an analysis. (RF-ANA-06, RNF-20) |
| BR-015-18 | A lawsuit is recorded as a risk only if it is linked to the property or its *matrícula*. The form says so where lawsuits are entered. (RF-ANA-06, RNF-20) |
| BR-015-19 | There is no search, filter, sort or aggregate over analyses by person name, CPF or CNPJ. Analyses are found only through their property. (RF-ANA-06, RNF-20) |
| BR-015-20 | The form tells the advisor that the content must concern the property. Free text is not scanned or blocked automatically. (RF-ANA-06) |

# Acceptance Criteria

- [ ] An office member records a "favourable with reservations" analysis with two risks (occupation; debts and who pays them), observations and a PDF. Every member of the office sees it on the property page.
- [ ] The same property's public page, a searcher, and a member of another office show no trace of that analysis. A request for it by identifier, crafted directly against the server, from another office returns "not found".
- [ ] Saving "favourable with reservations" or "unfavourable" with no risks is refused, with a message.
- [ ] Revising the analysis creates a second revision. The history shows both, each with its author and time, and the first is still viewable.
- [ ] Two offices analyse the same property independently, each sees only its own, and either can delete its own without affecting the other's.
- [ ] A self-advised investor records an analysis that only they can see.
- [ ] The analysis is reachable from the property's Radar opportunity for the conductor's members.
- [ ] A member removed from the office loses access to its analyses. Their revisions stay in the history, shown as "usuário removido" with a stable pseudonym instead of their name (D-53).
- [ ] Once the property becomes unavailable, the analysis is still accessible from the conductor's view.
- [ ] Deleting an analysis works while no journey exists. Once the conductor has started a journey for that property, deletion is refused and revision still works.
- [ ] (F2) The investor of a journey sees the analysis read-only with its history. A write attempt is refused. An investor with two offices sees, on each journey, only the analysis of the office running it.
- [ ] (F2) After the link ends, the investor still sees the analysis inside an ended journey, and not inside a journey that was in progress.
- [ ] A 25 MB PDF and a `.exe` file are both refused with a reason. An attachment link opened after it expires, or by an account outside the conductor, does not deliver the file.
- [ ] The analysis form has no CPF, CNPJ or person field. A request that includes a `cpf` field is rejected and nothing is stored.
- [ ] No endpoint or screen lets anyone find analyses by person name, CPF or CNPJ, confirmed by reviewing the API and the user interface.
- [ ] The lawsuit risk entry shows the "linked to the property or its *matrícula*" guidance.

# Out of Scope

- The AI reading the edital and *matrícula*, reviewing its output, and its disclaimer (RF-ANA-03–05): SPEC-024.
- The property dossier with human review (RF-ANA-07): TBD in PRD (Q-17).
- Checking the property against the Caixa normativo (RF-ANA-08): TBD in PRD (Q-18).
- The lawyer's validation of processing third-party data, and the retention period (RNF-23, RNF-24): SPEC-010. Retention of journey documents: SPEC-017.
- The journey screens on which the investor sees the analysis: SPEC-016 and SPEC-021. This spec defines what they show.
- Downloading or storing the edital and *matrícula* from Caixa: SPEC-004 and SPEC-005.
- Showing analyses to searchers, or making them public. Not in the PRD.
- Automated checks of the observations text for personal data (DL-015-06).

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-015-01 | **One analysis per conductor per property, with revisions.** *(Spec-level.)* | Several parallel analyses per office; overwrite in place without history | Parallel analyses inside an office would need someone to pick the "official" one, and that is a role, which D-09 forbids. Overwriting without history would silently change what an investor was shown when they decided to buy. |
| DL-015-02 | **The analysis is attached to the property, not to a journey** (RF-ANA-02). | Create the analysis inside the journey | The analysis exists *before* the bid, to decide whether to bid at all (RF-RAD-07). A journey-owned analysis could not exist until after the purchase it was meant to inform. |
| DL-015-03 | **The investor sees the current revision and the full history.** *(Spec-level.)* | Only the revision current at the journey's start; only the current revision | Showing only the revision from the journey's start hides risks found later. Showing only the current revision hides "o parecer que fundamentou a compra" (the PRD user story) once it is revised. The history shows both. |
| DL-015-04 | **Risks take a category from a fixed list that mirrors the AI's categories in RF-ANA-03.** *(Spec-level.)* | Free text only | With the same categories, SPEC-024 can produce analyses in this shape, and manual and AI risks read the same way. Free text alone cannot be summarised consistently. |
| DL-015-05 | **"With reservations" and "unfavourable" require at least one risk.** *(Spec-level.)* | No such constraint | A negative or qualified conclusion with no stated risk gives the investor a verdict without a reason, which is the opposite of what the analysis is for. |
| DL-015-06 | **Privacy is enforced by structure (no person fields, no person search). Free text is not scanned** (RNF-20). | Block text that matches a CPF pattern; flag names automatically | Pattern matching misfires on *matrícula*, lawsuit and registry numbers, which are legitimate property data, and it cannot recognise names reliably. A false block would stop an advisor recording a real lawsuit. Structure stops the profiling RNF-20 forbids: no person record is created and nothing is searchable by person. |
| DL-015-07 | **Deletion is locked once the conductor runs a journey for the property.** *(Spec-level.)* | Always deletable; never deletable | Deleting an analysis behind a running journey removes the investor's record of why they bought. Never allowing deletion keeps drafts an advisor abandoned before any bid. |
| DL-015-08 | **Attachments: PDF, JPEG or PNG, up to 20 MB each and 20 per analysis.** *(Spec-level numbers.)* | No limits; any file type | Executable or unknown file types are a malware path to investors' devices. Unbounded size and count make storage cost unpredictable. The limits cover scanned registry records and photographed notices, and can be revisited. |
| DL-015-09 | **A departed author's revisions stay, with the name replaced by "usuário removido" and a stable pseudonym** (D-53). | Keep the author's name visible (the earlier rule); delete or merge the revisions | The history of revisions is what lets the investor see how the opinion changed. The name of a person who has left, or who asked for erasure, is not needed for that, and the pseudonym still shows which revisions came from the same person. |
