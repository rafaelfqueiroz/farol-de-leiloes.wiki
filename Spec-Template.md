# SPEC-NNN — Spec title

| | |
|---|---|
| **Status** | Draft |
| **Issue** | [#N](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues/N) |
| **PRD source** | [PRD page](Page-Name) (RF-XXX-01–nn), [RNF](Requisitos-Não-Funcionais) (RNF-nn) |
| **Depends on** | [SPEC-NNN](SPEC-NNN-Name), [SPEC-NNN](SPEC-NNN-Name) |
| **Required by** | [SPEC-NNN](SPEC-NNN-Name) |
| **Milestone** | Mn |

# Description

<!--
What this covers and why it exists. Two or three paragraphs.

State the design tension the spec resolves, not just the feature name. If there is a
constraint that shaped everything else — a data source that doesn't exist, a legal limit,
a cost ceiling — say it here rather than leaving it to be rediscovered.
-->

# Business rules

<!--
Defines the rules that must be obeyed according to the functional and non-functional
requirements.

Numbered BR-NNN-nn in a table. Group under `##` subheadings when there are more than
about ten. Each rule is one obligation, stated so a reviewer can tell whether the built
system obeys it. Cite the PRD requirement or decision it comes from, e.g. (RF-RAD-02, D-30).
Cross-reference other specs as (SPEC-NNN, BR-NNN-nn).
-->

| ID | Rule |
|---|---|
| BR-NNN-01 | |
| BR-NNN-02 | |

# Acceptance Criteria

<!--
The checklist of what is required in the feature to define it as completed.

Checkboxes, each independently verifiable. Prefer a stated observable outcome over a
restated rule. Include the edge cases that would otherwise be discovered in production.
-->

- [ ] 
- [ ] 

# Out of Scope

<!--
Defines what is not in the scope of this spec. Avoids inflating the scope.

List what a reasonable reader might assume is included but isn't. Where the thing lives
elsewhere, name the spec; where it's deferred or TBD in the PRD, say so with its Q-xx.
-->

- 

# Decision Logs

<!--
Avoids ambiguity and multiple-choice decision.

One row per decision that could reasonably have gone another way. Record the alternatives
actually considered. The rationale should explain what breaks under the alternative, so a
future reader can tell whether the reasoning still holds.
-->

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-NNN-01 | | | |

---

# Conventions for this project

*Not part of the template — delete this section when copying.*

## Language

Specs are written in **English** (PRD decision D-02: technical artifacts in English). The
[PRD](Home) stays in Portuguese and is the source of truth for behavior. Domain terms with no
good English equivalent stay in Portuguese, italicized on first use: *arremate*, *ITBI*,
*matrícula*, *edital*, *Radar*, *escritório*, *carteira*. Journey phases keep their
Portuguese names: Arremate, Regularizar, Desocupar, Reformar, Vender.

## What a spec contains

Specs describe **target behavior** as the PRD defines it, independent of the current code.
Concepts and entities are named; file paths, frameworks and libraries are not. What the
existing code already does, and how the spec will be built, lives in the spec's **GitHub
issue** (sections *Current state*, *Modules*, *Data model*, *Key details*, *Test plan*).

## Numbering

| Prefix | Meaning | Scope |
|---|---|---|
| `SPEC-NNN` | Spec, zero-padded to three digits | Project |
| `BR-NNN-nn` | Business rule; `NNN` matches the spec | Spec |
| `DL-NNN-nn` | Spec-level decision; `NNN` matches the spec | Spec |
| `RF-XXX-nn` | PRD functional requirement | [Requisitos funcionais](Requisitos-Funcionais) |
| `RNF-nn` | PRD non-functional requirement | [Requisitos não funcionais](Requisitos-Não-Funcionais) |
| `D-nn` / `Q-nn` | PRD decision / open question | [Questões em aberto e decisões](Questões-em-Aberto-e-Decisões) |

**IDs are stable identifiers, not a reading order.** A rule added during review takes the
next free number rather than triggering a renumber, so references from other specs stay
valid.

## Header table

`Status`, `Issue`, `PRD source` and `Milestone` are required. `Depends on` and `Required by`
are included where they exist — they drive the build order in the [Specs index](Specs), so
keep them accurate when adding a spec.

Milestones: M0 Foundation, M1 Data & search, M2 Searcher account, M3 Offices & plans, M4
Pre-auction analysis (M0–M4 = PRD phase F1); M5 Journey, M6 Journey finances & durations,
M7 Investor (= F2); M8 = F3.

## Issue tracking

Every spec has exactly one issue in
[farol-de-leiloes](https://github.com/rafaelfqueiroz/farol-de-leiloes/issues), titled
`SPEC-NNN — Title`, labelled `spec` and its milestone (`M0`…`M8`), and added to the
[Auctions Manager V2](https://github.com/users/rafaelfqueiroz/projects/4) project. The issue
tracks implementation progress; the spec's `Issue` row links to it. Bugs and follow-ups found
while building a spec get their own issues that cite the spec and the rule IDs they touch.

## Traceability

Every PRD requirement that isn't TBD must be covered by at least one spec. Run from the wiki
clone root after adding or editing a spec:

```bash
python3 - <<'EOF'
import re, glob
ID = r'(RF-[A-Z]+-\d+|RNF-\d+)'
def expand(text):
    out = set()
    for m in re.finditer(r'(RF-[A-Z]+-|RNF-)(\d+)[–-](\d+)', text):
        for n in range(int(m.group(2)), int(m.group(3)) + 1):
            out.add(f'{m.group(1)}{n:02d}')
    out.update(re.findall(ID, text))
    return out
covered = set()
for f in glob.glob('SPEC-*.md'):
    covered |= expand(open(f, encoding='utf-8').read())
prd, tbd = set(), set()
for f in glob.glob('RF-*.md') + ['Calculadora-de-Viabilidade.md', 'Requisitos-Não-Funcionais.md']:
    for line in open(f, encoding='utf-8'):
        m = re.match(r'^\| \*?\*?' + ID, line)
        if m:
            (tbd if line.rstrip().endswith('TBD |') else prd).add(m.group(1))
missing = sorted(prd - covered)
print(f'PRD requirements: {len(prd)} (+{len(tbd)} TBD)  covered: {len(prd & covered)}  UNCOVERED: {len(missing)}')
print(missing)
EOF
```

Template compliance — all five sections, spelled exactly:

```bash
for f in SPEC-*.md; do n=$(grep -cE '^# (Description|Business rules|Acceptance Criteria|Out of Scope|Decision Logs)$' "$f"); [ "$n" -eq 5 ] || echo "FAIL $f ($n/5)"; done
```

## When adding a spec

1. Copy this page to `SPEC-NNN-Kebab-Case-Title`, delete this Conventions section.
2. Fill the header, including `Depends on` — dependencies drive build order.
3. Create its issue (title, labels, project) and put the link in the `Issue` row.
4. Add it to the table and build order in the [Specs index](Specs) and to the sidebar.
5. Run both checks above.
