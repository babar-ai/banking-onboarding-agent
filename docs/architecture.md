# Architecture plan: business account onboarding agent

Status: draft for review (branch `architecture-planning`)

## 1. What we're building

An agent that reviews a new business customer's account-opening file. It checks the file against the bank's identity and ownership rules, screens every party against the OFAC SDN list, proposes a risk rating and drafts a request for anything missing. **A compliance analyst makes every decision**: the agent only recommends, and shows its evidence for each check.

The system follows the same pattern as the prior authorization agent: documents, then rules, then a human decision. The plan is to split that code into a **shared core** plus **industry packs**. Banking becomes the second pack, not a second project.

### Definition of done
- A live demo with three example files: clean, missing owner, and possible sanctions match
- An eval report on the 50-case held-out test set
- A README section, "Adding a new industry in four weeks", listing what was reused and what was new
- One post on the sanctions-screening trade-off between missed matches and false alarms

## 2. Pipeline

```mermaid
flowchart LR
    A[Intake] --> B[OCR + page classification]
    B --> C[Redaction]
    C --> D[Extraction]
    D --> E[Entity matching<br/>across documents]
    E --> F{Six checks}
    F --> G[Recommendation rules<br/>+ draft letter]
    G --> H[Reviewer screen]
    H --> I[Analyst decision]
    I --> J[(Audit log)]
```

Facts flow one way. Every extracted fact keeps a pointer to its document, page and text, so the reviewer screen and the eval harness can both check citations.

## 3. Shared core and banking pack

| Part | Status | Banking change |
|---|---|---|
| Intake, OCR, page classification | Reused | New document types: formation docs, ownership certification, IDs, EIN letter, website text |
| Redaction | Reused | Add recognizers for EIN and ID numbers |
| Extraction | Reused | New schema (see §5) |
| Criteria-check agent loop | Reused | New criteria (see §4) |
| Recommendation rules, drafts | Reused | New rules and request-for-information letter templates |
| Reviewer screen, audit log, eval harness, CI | Reused | Labels only |
| **Ownership graph builder** | New | Follows corporate owners down to individuals and sums effective ownership |
| **Sanctions screening service** | New | Name normalization, transliteration variants, fuzzy and phonetic matching |
| **Risk scoring** | New | Plain rules with a written reason for each factor |
| **Entity matching** | New | Decides whether "J. Smith" on one form is "John A. Smith" on another |

**An industry pack contains:** a schema, a criteria file, a risk policy (banking only), document-type definitions, letter templates, industry-specific tools and an eval set. The core must not import anything from a pack. Packs are loaded through a registry.

## 4. The six checks

| # | Check | Rule behind it | Output |
|---|---|---|---|
| 1 | Identify the business | CIP, 31 CFR 1020.220 | Legal name, address and EIN; flags mismatches across documents. `pass` / `fail` / `missing` |
| 2 | Identify the owners | FinCEN CDD rule: every individual with 25% or more, plus one control person | Beneficial owner list with effective %; flags a missing owner, a missing control person or shares that don't total 100% |
| 3 | Verify each person | CIP for individuals | Name, date of birth, address and ID number checked across the ID card and certification; flags expired IDs and inconsistent details |
| 4 | Screen for sanctions | OFAC SDN list | `clear` / `possible_match` / `match` for the business and each person, with the candidate SDN entries |
| 5 | Rate the risk | Our own risk policy (`risk_policy.yaml`) | Tier plus a written reason for each factor |
| 6 | Decide | Compliance analyst | Approve, request info, or escalate to enhanced due diligence (EDD) |

**Recommendation** is one of `approve`, `request_info` or `escalate_edd`. These rules are code, not model output:
- Any `match` or `possible_match` that hasn't been cleared → `escalate_edd`
- Any check `fail` or `missing` → `request_info`, with `missing_items` filled in for the letter
- A high risk tier → `escalate_edd`
- **Hard guardrail:** the agent never recommends `approve` when a check has failed. This is enforced after the model runs and is tested in CI.

## 5. New components

### 5.1 Ownership graph builder
- Built with NetworkX as a directed graph. Edges run owner → owned and carry a percentage.
- Effective ownership is the sum, over every path from a person to the applicant, of the product of edge percentages. For example, P2 owns 50% of Holdco, which owns 60% of the applicant, so P2's effective share is 30%.
- Supports one or two corporate layers, as the dataset does, and guards against cycles.
- Checks: direct ownership of each entity totals 100%, every person with 25% or more is on the certification, and a control person is named.

### 5.2 Sanctions screening service
A standalone module with its own tests. One missed match outweighs everything else in the eval.

1. **Normalize:** case-fold, strip accents and punctuation, and standardize business suffixes (LLC, Inc., Ltd.).
2. **Generate variants:** transliteration variants, token reordering, and initials or dropped middle names.
3. **Find candidates:** use token-based and phonetic keys (for example Double Metaphone) to pull candidates from the SDN snapshot.
4. **Score:** compute a RapidFuzz similarity (token-sort or token-set ratio) for each candidate.
5. **Disambiguate:** use date of birth and country to downgrade lookalikes. A downgraded name is still reported as `possible_match` with the reason; it is never silently dropped.
6. **Pick the threshold:** tune it on the dev set only, and plot missed matches against false alarms across thresholds. Requirement: zero missed true matches. Target: half the false-alarm rate of plain string matching.

The SDN data comes from a dated snapshot in `reference/sdn_snapshot/`. Labels are only valid against that snapshot.

### 5.3 Risk scoring
- Factors come from `risk_policy.yaml`: industry (NAICS), geography, number of ownership layers and cash intensity.
- The score is a weighted sum mapped to tiers (low / medium / high). Every factor contributes a written reason that appears on the reviewer screen.
- Risk scoring is deterministic and uses no LLM.

### 5.4 Entity matching across documents
- Groups name and address mentions into people and entities, for example "J. A. Smith" and "John A. Smith".
- Combines name similarity with supporting fields: date of birth, address and ID number.
- When it isn't sure, it raises a mismatch for the analyst instead of merging the mentions.

## 6. Data model

The case schema follows the dataset's `truth.json` and is defined as Pydantic models shared by the generator, the agent's output and the eval harness:

- `business`: legal name, entity type, state, formation date, EIN, address, NAICS code, expected monthly volume, cash-intensive flag
- `entities[]`: corporate owners
- `people[]`: name, name variants, date of birth, address, country, ID document (number, expiry)
- `ownership_edges[]`: owner, owned entity, percentage
- `control_person`
- `expected` / agent output: beneficial owners, check results, sanctions results, missing items, risk tier, risk factors, recommendation
- `evidence[]`: field, document, page and text

## 7. Dataset (summary)

The full spec is in the private dataset plan. In short:
- 150 synthetic cases: 100 dev and 50 test. The test split is frozen at the end of week 14 and stored in its own folder.
- 5–8 documents per case (about 1,000 in total). About 30% are rendered as scans, and about 20 cases have a second issue.
- Ten case types: clean, missing 25% owner, missing control person, shares that don't add up, nested owner, true sanctions match, lookalike non-match, expired ID, mismatch across documents, and high-risk but complete.
- Labels come first: the generator builds the record in code, plants the defect, then renders documents. The LLM only writes prose around facts it's given.
- No real personal data. SDN names are the only real names, and all synthetic people come from Faker. IDs and EINs use a fixed fake prefix, and ID cards are clearly marked SAMPLE.
- Customer files never go into Git (see `.gitignore`).

## 8. Evaluation targets (50-case test set)

| Metric | Target |
|---|---|
| Missed true sanctions matches | **0** |
| Lookalikes flagged as matches | Reported; aim for half the rate of plain string matching |
| Beneficial owner list exactly right | ≥ 90% |
| Extraction field accuracy | ≥ 92% |
| Missing-item detection recall | ≥ 95% |
| Risk rating matches the label | ≥ 85% |
| `approve` recommended when a check failed | **0** |

We'll also report citation accuracy: every evidence text must appear on the cited page.

Model risk documentation (versioning, the eval report and monitoring) should map onto Federal Reserve SR 26-2.

## 9. Proposed repository layout

```
banking-onboarding-agent/
├── core/                    # industry-agnostic, ported from prior authorization
│   ├── intake/  ocr/  classify/  redact/  extract/
│   ├── agent_loop/          # criteria-check loop
│   ├── recommend/           # rules engine + letter drafting
│   ├── review_ui/  audit/
│   └── eval/                # harness and metrics
├── packs/
│   └── banking/
│       ├── schema.py        # Pydantic case and output models
│       ├── criteria.yaml
│       ├── risk_policy.yaml
│       ├── doc_types.yaml
│       ├── templates/       # request-for-information letters
│       └── tools/
│           ├── ownership_graph.py
│           ├── sanctions/
│           ├── risk_scoring.py
│           └── entity_matching.py
├── dataset_generator/       # seeded case builder (code only; output is ignored)
├── banking_dataset/         # generated cases: ignored by git
├── tests/
└── docs/
```

## 10. Tech stack

Python 3.13, Pydantic, NetworkX, RapidFuzz, a phonetic matching library, Jinja2 and WeasyPrint for documents, Augraphy or Pillow and OpenCV for scan effects, Faker, and pytest. The OCR, LLM and UI choices are inherited from the shared core.

## 11. Plan, weeks 13–16

- **Week 13:** split the shared core from the healthcare pack; write `criteria.yaml`, `risk_policy.yaml` and the Pydantic schema; download the SDN snapshot; build the sanctions service and ownership graph
- **Week 14:** document templates, renderer with evidence tracking, scan effects; generate all 150 cases; run quality checks; freeze test as v1.0
- **Week 15:** wire the banking pack into the pipeline, update the reviewer screen, run evals and analyze errors
- **Week 16:** tune the screening threshold; write the eval report, the data card and the "new industry in four weeks" README section; publish the post

## 12. Open questions

1. **Shared core source:** this repo starts empty. Will the prior-authorization core be copied in, added as a git submodule, or installed as a package?
2. **Policy file location:** the dataset plan puts `criteria.yaml` and `risk_policy.yaml` under the dataset's `policy/` folder. Should the dataset reference the pack's copies so there is one source of truth?
3. **Dataset folder name:** the repo uses `banking_dataset/`, while the dataset plan calls it `banking-onboarding-dataset/`. Pick one.
4. **SDN snapshot in Git:** the list is public, but committing a dated snapshot makes results reproducible. Should we commit it, or store only a download script and a hash?
