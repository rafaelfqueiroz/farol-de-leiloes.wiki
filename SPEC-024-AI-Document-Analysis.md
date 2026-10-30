# SPEC-024 — AI Document Analysis

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#24](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/24) |
| **PRD source** | [Análise pré-arremate](RF-Análise-Pré-Arremate) (RF-ANA-03–05, RF-ANA-06), [RNF](Requisitos-Não-Funcionais) (RNF-20, RNF-23, RNF-25), [Decisões](Questões-em-Aberto-e-Decisões) (D-20, D-24, D-54) |
| **Depends on** | [SPEC-004](SPEC-004-Caixa-Daily-Import), [SPEC-015](SPEC-015-Manual-Legal-Analysis) |
| **Required by** | — |
| **Milestone** | M8 |

# Description

The AI reads a property's *edital* (the sale notice that sets conditions, deadlines and who pays what) and *matrícula* (the property's registry record, with owners, liens and restrictions) and points out risks before a bid: occupation, debts and who pays them, liens and restrictions, lawsuits affecting the property, and area or address divergences (RF-ANA-03). Any account holder can run and read it (visitors only see that one exists, D-54); an advisor can review, correct and complete it and register it as their own analysis (RF-ANA-04, SPEC-015).

Two constraints shaped everything. First, **the AI points out risks; it does not give legal advice** (RNF-25, D-24). Users treating an AI output as a guarantee is a named product risk (RI-03). So the AI produces no favourable/unfavourable conclusion, every risk must cite the exact passage it came from, a risk the AI cannot anchor in the document is not shown, and a document the AI could not read is never presented as "no risks found".

Second, **privacy of third parties.** Matrículas and editais name owners and occupants. The platform must not build a record or profile of any person from a CPF, and looks at lawsuits only as far as they are tied to the property and its matrícula (RNF-20, RF-ANA-06). The AI therefore reads only those two documents, consults no external source about any person, and its output has no person-level fields. The treatment of third-party data still needs the lawyer's validation required by RNF-23 (Q-21) before this goes live.

# Business rules

## Input and privacy

| ID | Rule |
|---|---|
| BR-024-01 | The AI analyses only the property's edital and matrícula as obtained from Caixa for that property (SPEC-004). It reads no other document and queries no external source — courts, credit bureaus, registries or search engines — about the property or any person (RF-ANA-03, RNF-20, D-24). |
| BR-024-02 | Lawsuits are reported only when they are mentioned in the edital or matrícula as affecting the property (for example, a registered *penhora*). The AI does not search for lawsuits involving the owner or occupant (RF-ANA-03, RF-ANA-06, RNF-20). |
| BR-024-03 | The analysis output has no field holding a person's name, CPF or other identifier. CPF numbers that appear inside a quoted excerpt are masked before the excerpt is stored or shown. No list, index or search of people is built from analysed documents (RNF-20, RF-ANA-06, D-24). |
| BR-024-04 | If the edital or matrícula is not available for a property, the analysis runs on the available one and states which document was missing and which risk categories could therefore not be checked. With neither document available, no analysis is produced and the user is told why (RF-ANA-03). |

## Output

| ID | Rule |
|---|---|
| BR-024-05 | Each risk has a category (occupation; debts and who pays them; liens and restrictions in the matrícula; lawsuits affecting the property; area or address divergence), a description in Portuguese, the source document, the quoted excerpt and its location in the document (page) (RF-ANA-03). |
| BR-024-06 | Every excerpt is verified to appear in the source document's text before the risk is shown. A risk whose excerpt cannot be found in the document is discarded (RF-ANA-03, RNF-25). |
| BR-024-07 | For each of the five categories the output states one of: the risks found; "nothing found in the documents analysed"; or "not checked", with the reason (document missing, unreadable or not covering that subject). A document that could not be read never yields "nothing found" (RF-ANA-03, RNF-25). |
| BR-024-08 | The AI output has no overall conclusion (favourable, favourable with reservations, unfavourable) and no recommendation to bid or not. Only an advisor's registered analysis has a conclusion (SPEC-015) (RF-ANA-05, RNF-25, D-24). |
| BR-024-09 | Every view of an AI analysis shows, prominently and without a way to dismiss it, that it points out risks and **is not legal advice**. The notice also appears on any printout or download of the analysis (RF-ANA-05, RNF-25). |
| BR-024-10 | The analysis shows the date it was produced and which documents (with their Caixa publication or retrieval date) it was based on (RF-ANA-03). |
| BR-024-11 | One AI analysis exists per property and document version and is the same for every user who requests it; it contains no data about the requester. Running it again for the same document versions returns the existing analysis (RF-ANA-03). |
| BR-024-12 | When the import (SPEC-004) detects a new version of the edital or matrícula, the existing AI analysis is marked outdated and is shown with that label until a new analysis for the new version is produced on the next request (RF-ANA-03). |
| BR-024-13 | Production is asynchronous: the property page shows that the analysis is in progress, then the result or a failure message stating that no risks were assessed. A failure never shows an empty risk list (RF-ANA-03). |

## Advisor review and registration

| ID | Rule |
|---|---|
| BR-024-14 | Any account holder can request and view the AI analysis of a property. Only an advisor (any member of an office) or a self-advised investor can review it and register it as their own analysis (RF-ANA-03, RF-ANA-04, RF-ANA-01). |
| BR-024-15 | In review, the advisor can edit or remove any AI risk, add risks, write observations, attach files and choose the conclusion required by SPEC-015. Registering creates a legal analysis owned by the advisor's office (or the self-advised investor) under SPEC-015; if that owner already has an analysis of the property, registering saves a new revision of it (SPEC-015, BR-015-05 and BR-015-06) (RF-ANA-04). |
| BR-024-16 | An in-progress review and the registered analysis are visible only to the office (or self-advised investor) that made them, and to the investor of a journey under SPEC-015/SPEC-021. They never change the shared AI analysis and are never visible to another office (RF-ANA-04, RNF-16). |
| BR-024-17 | A registered analysis that started from an AI analysis keeps the marker "prepared with AI support, reviewed by the advisor" and keeps the not-legal-advice notice of BR-024-09 wherever it is shown, including to the investor (RF-ANA-05, RNF-25). |
| BR-024-18 | The terms of use describe the role of the AI (points out risks), the advisor (responsible for the registered analysis) and the platform (RNF-25). |
| BR-024-19 | Reading an AI analysis requires an account. A visitor who is not signed in sees on the property page that an AI analysis exists for the property, with an invitation to create an account or sign in, and nothing of its content — no risks, categories, excerpts, counts or dates — and cannot request a new analysis. The server returns no analysis content to an unauthenticated request (D-54, RF-ANA-03). |

# Acceptance Criteria

- [ ] For a matrícula with a registered *penhora* and a usufruct, the analysis lists both under "liens and restrictions", each with a quoted excerpt that is found verbatim in the matrícula text and its page number.
- [ ] A risk returned by the model whose excerpt does not occur in the document is not shown.
- [ ] For an edital stating that condominium debts are the buyer's responsibility, the analysis shows a "debts and who pays them" risk quoting that clause.
- [ ] A scanned matrícula with no readable text shows its categories as "not checked: document unreadable", never "nothing found".
- [ ] A property with an edital but no matrícula produces an analysis that states the matrícula was missing and lists the categories not checked.
- [ ] The analysis output, stored and returned, contains no person-name or CPF field, and an excerpt containing "123.456.789-00" is shown with the CPF masked.
- [ ] Network inspection during analysis shows no request to courts, credit bureaus or search services.
- [ ] No AI analysis shows a favourable/unfavourable conclusion or a bid recommendation.
- [ ] The not-legal-advice notice is visible on the analysis screen at phone and desktop widths, cannot be closed, and is present in the downloaded version.
- [ ] Two different users requesting the analysis of the same property and document versions get the same analysis, produced once.
- [ ] After the import brings a new matrícula version, the old analysis is shown as outdated and a new request produces a new analysis.
- [ ] An advisor edits one AI risk, deletes another, adds a third, chooses "favourable with reservations" and registers: the registered analysis appears in SPEC-015 for that office with the AI-support marker and the notice; the shared AI analysis is unchanged.
- [ ] Another office opening the same property sees the shared AI analysis but not the first office's review or registered analysis.
- [ ] A searcher can view the AI analysis but has no option to register it.
- [ ] A visitor who is not signed in sees on the property page that an AI analysis exists, with a prompt to sign in or sign up, and no content; the analysis endpoint answers an unauthenticated request with an authentication error and no analysis data (D-54).
- [ ] A failed production shows a failure message and no empty risk list.

# Out of Scope

- Manual registration of analyses, their conclusion and attachments, and showing the analysis to the investor — SPEC-015 and SPEC-021.
- Property dossier with human review (RF-ANA-07) — TBD in PRD (Q-17).
- Checking the property against Caixa's financing rules (RF-ANA-08) — TBD in PRD (Q-18).
- Lookups of lawsuits, debts or people in external systems — excluded by RNF-20 and D-24.
- Analysing documents other than the edital and matrícula (journey documents, contracts, photos).
- Limits on how many AI analyses each plan may run — plans and limits are TBD in PRD (Q-15).
- The lawyer's validation of third-party data treatment (RNF-23, Q-21) — a launch prerequisite, not a feature.
- Natural-language search — SPEC-006.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-024-01 | **The AI reads only the edital and matrícula and consults no external source** (D-24, RNF-20). | Enrich with court and debt lookups by address or CPF | External lookups by CPF are forbidden; lookups by address would still return lawsuits about people, not only the property, which is the profile RNF-20 forbids. The PRD's own risk list is satisfiable from the two documents. |
| DL-024-02 | **A risk is shown only if its quoted excerpt is verified in the document.** | Show every risk the model returns; show unverified risks with a warning | Language models can state plausible risks that are not in the document. An unverifiable risk presented by the platform is the "AI as guarantee" failure of RI-03 in reverse. Verifying the excerpt costs little and makes every risk checkable by the user. |
| DL-024-03 | **Each category is "found", "nothing found" or "not checked".** | Only list risks found | A bare list cannot tell "no lien" from "could not read the matrícula". The second presented as the first is the most damaging possible output of this feature. |
| DL-024-04 | **The AI produces no conclusion.** | Have the AI suggest favourable/unfavourable | A conclusion about whether to proceed is the core of legal advice, which RNF-25 and D-24 exclude. The conclusion belongs to the advisor's registered analysis (SPEC-015). |
| DL-024-05 | **One shared AI analysis per property and document version.** | Run the AI per request or per user | The output depends only on the documents, so per-user runs cost more and can give two users different risk lists for the same property, which undermines trust. Sharing is safe because the analysis holds no requester data; advisor reviews stay private (BR-024-16). |
| DL-024-06 | **CPFs inside excerpts are masked and the output has no person fields.** | Show excerpts verbatim | The excerpt's purpose is to locate the risk, not to identify the person; a verbatim CPF stored in a structured analysis is a step toward the record RNF-20 forbids. Names are left inside excerpts because removing them can make a lien unintelligible; this is part of what RNF-23's legal validation must confirm. |
| DL-024-07 | **A registered analysis that started from AI keeps the AI marker and the notice.** | Drop the marker once the advisor registers it | RF-ANA-05 requires the notice on every analysis "made by the AI"; after review, parts may still be unedited AI text. Keeping the marker is the conservative reading; it can be relaxed if the lawyer confirms the advisor's registration transfers responsibility. |
| DL-024-08 | **Reading the analysis requires an account; visitors see only that one exists** (D-54). | Public like search; advisors only; hide its existence from visitors | The PRD's access summary gives AI analysis to every persona (searcher included) but RF-BUS-12 lists only search and property pages as public. A public analysis would expose third-party data from matrículas (RNF-20, Q-21) to anonymous scraping, with no account to attach the not-legal-advice acceptance to (RNF-25). Advisors-only contradicts the searcher's access. Showing that an analysis exists gives visitors a reason to sign up, and an account also keeps per-plan limits possible once Q-15 is answered. |
