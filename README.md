# HIV Therapeutics Research (Computational)

Early-stage, non-commercial, open computational research on HIV antiretroviral therapy. This repository is a public project description. It does not report results.

**Wonsang Jo** — independent researcher, South Korea. No institutional affiliation.  
GitHub: [@chrisjo-dev](https://github.com/chrisjo-dev)

| | |
| --- | --- |
| Status | Early-stage. Work described here is planned, not completed. |
| Scope | Computational only. Public data. No patient data. |
| Use | Non-commercial open science. Not medical advice and not a clinical study. |
| License | [MIT License](LICENSE) © 2026 Wonsang Jo |

A short public page for this project lives in [`index.html`](index.html).

## Research problem

Combination antiretroviral therapy lets many people with HIV live long lives, but two problems remain open.

**Drug resistance.** HIV replicates through an error-prone reverse transcriptase, so mutations that reduce susceptibility to a drug can be selected during treatment. A regimen can lose effect, and later options become narrower.

**Long-term toxicity.** Antiretroviral drugs are taken for life. Cumulative adverse effects — metabolic, renal, cardiovascular, bone, and others, depending on the drug class — matter as much as antiviral activity when treatment lasts for decades.

This project asks a computational question only: using public bioactivity, structure, and resistance data, can candidate molecules be compared in a way that accounts for both predicted activity and known resistance liabilities? No experimental measurements, animal studies, or clinical claims are part of this repository.

## Targets

The planned scope is four HIV-1 proteins that antiretroviral drugs already act on, or that are established directions in antiviral research:

| Target | Role in the virus | Why it is in scope |
| --- | --- | --- |
| Protease | Cuts viral polyproteins into mature proteins | Long-standing drug target with extensive public structures, bioactivity, and resistance annotation |
| Reverse transcriptase | Copies viral RNA into DNA | Target of nucleoside and non-nucleoside inhibitors; resistance is densely documented |
| Integrase | Inserts viral DNA into the host genome | Target of integrase strand-transfer inhibitors; resistance remains an active problem |
| Capsid | Forms the viral core and takes part in trafficking | Newer inhibitor class, included so the same public-data workflow can be tried beyond the three classical enzymes |

Inclusion of a target does not mean a compound, pose, or ranking exists yet.

## Methods

All methods below are the planned workflow. None of them has been run for this project.

- **Public data.** Bioactivity and assay records from [ChEMBL](https://www.ebi.ac.uk/chembl/), experimental structures from the [Protein Data Bank](https://www.rcsb.org/), and resistance annotations from the [Stanford HIV Drug Resistance Database (HIVDB)](https://hivdb.stanford.edu/). Source licenses and access dates will be recorded with any curated table.
- **Molecular docking.** Reproducible docking against public structures, used as a baseline geometric hypothesis rather than as evidence of activity.
- **ML activity models.** Models trained only on public assay data, with the split, metric, and failure cases written down before any model is treated as a baseline.
- **Resistance-aware candidate ranking.** A ranking that combines an activity estimate with HIVDB resistance annotations, so a molecule that looks active but sits on known resistance liabilities is not ranked as if those liabilities were absent.
- **AI-assisted workflow.** Language models may help with literature triage, code, and documentation. The researcher checks sources and outputs. Model text is not a result and is not cited as evidence.

No new biological materials are generated. The project does not design, synthesize, or culture virus.

## Roadmap

| Phase | Name | Aim |
| --- | --- | --- |
| 1 | Data curation | Assemble public ChEMBL, PDB, and HIVDB records for the four targets. Document identifiers, access dates, filters, and redistribution terms. |
| 2 | Baseline docking and ML models | Fix a docking protocol and simple activity models on the curated public sets. Publish the protocol, including where the baseline fails. |
| 3 | Resistance-aware ranking | Rank candidates by predicted activity together with known resistance annotations. Treat the list as a computational research output, not as evidence of efficacy. |
| 4 | Open report and release | Write a methods-first open report and release code and redistributable derived tables under the MIT License. |

Every phase is planned. This repository does not mark any phase as started or finished, and it contains no performance numbers.

## Open science

- The project is independent, non-commercial, and not affiliated with a university, company, hospital, or funder.
- Inputs are public databases. Patient-identifiable data, clinical records, and unpublished proprietary sets are out of scope.
- Curated tables will carry the upstream license and will be omitted where redistribution is not allowed.
- Methods, code, negative findings, and the limits of each baseline are meant to be published with the same visibility as any ranking.
- Nothing in this repository should be read as a measured result, a preprint, or a publication. There are none yet.
- Questions and corrections are welcome via [GitHub issues](https://github.com/chrisjo-dev/Hiv-research/issues).

This project is not medical advice. It does not recommend starting, stopping, or changing antiretroviral therapy.

## Planned repository structure

Only `README.md`, `index.html`, and `LICENSE` are in the repository today. The tree below is the intended layout once work begins. Those directories have not been created.

```text
.
├── README.md                  # project overview
├── index.html                 # public project page
├── LICENSE                    # MIT License
├── data/                      # planned: curated public tables and source notes
│   ├── chembl/
│   ├── pdb/
│   └── hivdb/
├── notebooks/                 # planned: exploratory analysis
├── src/                       # planned: executable workflow
│   ├── docking/
│   ├── models/
│   └── ranking/
├── targets/                   # planned: notes per target
│   ├── protease/
│   ├── reverse-transcriptase/
│   ├── integrase/
│   └── capsid/
└── docs/                      # planned: methods notes and the open report
```

## License

Released under the [MIT License](LICENSE). Copyright © 2026 Wonsang Jo.
