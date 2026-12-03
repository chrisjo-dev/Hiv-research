# The HIV reservoir measurement problem

Cure trials have trouble judging whether a treatment worked, because the remaining replication-competent HIV cannot be measured accurately. This repository is a computational research plan for that one measurement problem. It does not report results.

**Wonsang Jo (Chris Jo)** — independent researcher, South Korea. No institutional affiliation. No wet lab.  
GitHub: [@chrisjo-dev](https://github.com/chrisjo-dev) · Public page: <https://chrisjo-dev.github.io/Hiv-research/>

| | |
| --- | --- |
| Status | Early stage. The two projects written here are plans, and neither has started. |
| Scope | Computation only. The work starts from public material. Identifiable patient data are not used. |
| Numbers | The statistics below are values from the cited papers. They are not results calculated by this repository. |
| Use | Non-commercial open science. Not medical advice, and not a clinical study. |
| License | [MIT License](LICENSE) © 2026 Wonsang Jo (Chris Jo) |

An earlier therapeutics survey (drug resistance, long-term toxicity, four protein targets) was not deleted. It was moved as it stood into the [background survey](background/survey.html).

## Research question

When antiretroviral therapy stops, viremia returns in most people. Cure trials look for an effect in whether that viral rebound is delayed or absent. That requires a measure, during therapy, of the remaining replication-competent HIV.

A widely assumed premise is that counting intact proviruses can predict the time to rebound after treatment stops. The material below does not support that premise. In ACTG A5345, among the 30 people in the chronic-treatment group who had an IPDA value, Spearman r = −0.37 was reported (P = 0.04 in the text, P = 0.044 in the table). In a larger pooled analysis, intact HIV DNA had no significant association with delayed rebound.

This repository asks two things.

1. How often do IPDA and Q4 primers and probes fail because of sequence mismatch by subtype and region?
2. Once biological variation in reactivation and noise in measurement are included, how high can the correlation between reservoir size and time to rebound go? Is the observed r ≈ −0.37 a limit of measurement, or a limit of the biology?

Neither question has an answer yet.

## Why it is still unsolved

Assays read the same sample differently, and no method counts the replication-competent reservoir as it is.

- **Counting intact DNA and growing out virus do not agree.** The IPDA–QVOA correlation was Pearson r = 0.48 (p = 0.003, n = 35). The figure has 36 samples and the correlation uses 35 (Bruner et al., *Nature* 2019).
- **On the same samples, the intact count can differ by tens of fold depending on the definition.** IPDA measured about 40-fold more intact proviruses than Q4PCR, and the estimated half-lives were 108 months and 65 months. Part of the model explains the difference as misclassification of defective proviruses (Reeves et al., *Nature Communications* 2023).
- **Growing virus out undercounts.** 11.7% of 213 non-induced clones had an intact genome, and the reservoir may be up to 60-fold larger (Ho et al., *Cell* 2013).
- **If the primer does not match the sequence, intact virus can be read as zero.** In North American subtype B, IPDA failed in 13/46 (28%), and all 13 had a probe mismatch or a mismatch at the primer 3′ end. Replication-competent virus was recovered in all 11 cases tested (Kinloch et al., 2021). In another cohort, 7/39 (18%) failed to amplify (Gaebler et al., 2021). That paper does not say that all 7 were 3′-end mismatches. Subtypes A1/D required an IPDA-A1D with degenerate bases (Lee et al., 2024). Current mismatch rules called experimental success with sensitivity 18–53% (53%, 47%, and 18% by definition) and specificity 67–100%. This is not sensitivity for calling failure (Arikatla et al., 2025).
- **Near-full-length sequencing does not have one fixed definition either.** The long outer PCR misses about 70% of full-length proviruses, and laboratories do not share one definition of intact (White et al., 2022).
- **Blood holds only some of the lymphocytes.** 1–2% of lymphocytes circulate, and more than 98% are in tissue (Massanella and Richman, *JCI* 2016).

A negative result in a cure trial is therefore hard to split into “the reservoir was unchanged” and “the measurement did not see it.”

## Evidence

A negative correlation (r < 0) means that a larger measured value goes with faster rebound. A hazard ratio (HR) above 1 means that, in that model, a higher measured value goes with a sooner event.

### Rebound and post-treatment control

| Study | Participants | Reported association | Source |
| --- | --- | --- | --- |
| Li et al., *JCI Insight* 2024 | ACTG A5345. 45 evaluable people (33 chronic treatment, 12 early treatment). Median rebound 22 days (range 13–230). The primary time point is confirmed plasma HIV RNA at or above 1,000 copies/mL | Among the 30 people in the chronic-treatment group with an IPDA value, intact proviral DNA and time to rebound had Spearman r = −0.37. Text P = 0.04, table P = 0.044. In all 45, unspliced cell-associated RNA (unspliced CA-RNA) r = −0.26, P = 0.08. In 12 early-treatment participants, residual viremia (iSCA) r = −0.68. Text P = 0.02, table P = 0.015 | [PMC10967395](https://pmc.ncbi.nlm.nih.gov/articles/PMC10967395/) |
| Ma et al., *Immunity* 2026 | 75 people. 41 from A5345 and 34 from three Danish cohorts (CLEAR, TEACH, REDUC) | No significant association between intact HIV DNA and delayed rebound. In the three Danish cohorts the trends pointed in different directions, and none was significant | [PMC13245417](https://pmc.ncbi.nlm.nih.gov/articles/PMC13245417/) |
| Lu et al., *PNAS* 2018 | Treatment interruption after broadly neutralizing antibodies (bNAbs), 12 people | The pre-infusion intact provirus count did not correlate with the time of rebound (P = 0.69). One person was excluded from the quantitative analysis because of insufficient sample. Rebound plasma sequences were largely explained as recombinants of intact proviruses | [PMC6275529](https://pmc.ncbi.nlm.nih.gov/articles/PMC6275529/) |
| Sharaf et al., *JCI* 2018 | 10 post-treatment controllers and 16 non-controllers | Total provirus separated sustained remission. Total provirus above 4 copies per 10^6 PBMCs was found in 81% of non-controllers and in none of the controllers. Intact count was not that criterion. The intact median was also about 7-fold lower (0.04 versus 0.28 per 10^6 PBMCs, P < 0.05). The correlation coefficient for that contrast was not carried over here | [PubMed 30024859](https://pubmed.ncbi.nlm.nih.gov/30024859/) |
| Williams et al., *eLife* 2014 | SPARTAC. The paper analyzed 154 participants. The survival curve for rebound to 400 copies/mL is n = 46. This hazard ratio is not read as a calculation on all 154 | Total HIV-1 DNA at treatment interruption, in a multivariable Cox model that also included CD4 count, predicted time to rebound to plasma HIV-1 RNA of 400 copies/mL. HR 2.68 (95% CI 1.31–5.48), p = 0.0069 | [PMC4199415](https://pmc.ncbi.nlm.nih.gov/articles/PMC4199415/) |

The chronic-treatment correlation in Li et al. points in the direction the premise expects, and P = 0.04 is for the 30 people with an IPDA value. That single result is not taken as evidence that the premise holds. In the same paper, the correlation for unspliced cell-associated RNA across all participants was P = 0.08. The larger analysis by Ma et al. did not find a significant association between intact HIV DNA and delayed rebound. In Lu et al., the intact count and the time of rebound had P = 0.69. In Sharaf et al., total provirus separated post-treatment control, and intact count was not that criterion. The intact median was also lower. The predictor in Williams et al. was total HIV-1 DNA at interruption, not intact DNA.

### Assay disagreement

| Fact | Number | Source |
| --- | --- | --- |
| IPDA–QVOA correlation | Pearson r = 0.48 (p = 0.003, n = 35). The figure has 36 samples | Bruner et al., *Nature* 2019. [PubMed 30700913](https://pubmed.ncbi.nlm.nih.gov/30700913/) |
| IPDA and Q4PCR on the same samples | IPDA measured about 40-fold more intact proviruses. Estimated half-lives 108 months and 65 months. The model attributes part of the difference to misclassification of defective proviruses | Reeves et al., *Nature Communications* 2023. [PubMed 37443365](https://pubmed.ncbi.nlm.nih.gov/37443365/) |
| Intact genomes missed by QVOA | 11.7% of 213 non-induced clones had an intact genome. The reservoir may be up to 60-fold larger | Ho et al., *Cell* 2013. [PubMed 24243014](https://pubmed.ncbi.nlm.nih.gov/24243014/) |
| IPDA primer and probe failure, North American subtype B | 13/46 (28%). All 13 had a probe mismatch or a mismatch at the primer 3′ end. Replication-competent virus was recovered in all 11 cases tested. Excluding the failures moved the IPDA–QVOA correlation from ρ = 0.03 (p = 0.83) to ρ = 0.35 (p = 0.07) | Kinloch et al., *Nature Communications* 2021. [doi:10.1038/s41467-020-20442-3](https://doi.org/10.1038/s41467-020-20442-3) |
| IPDA failure, another cohort | 7/39 (18%) | Gaebler et al., *Journal of Virology* 2021. [doi:10.1128/jvi.01986-20](https://journals.asm.org/doi/10.1128/jvi.01986-20) |
| Subtypes A1/D | An IPDA-A1D with degenerate bases was required | Lee et al., *Nature Communications* 2024. [s41467-024-48985-9](https://www.nature.com/articles/s41467-024-48985-9) |
| Prediction by current mismatch rules | Sensitivity 18–53% for experimental success (53%, 47%, 18%). Specificity 67%, 67%, 100%. Not sensitivity for calling failure | Arikatla et al., *Viruses* 2025. [PubMed 41305478](https://pubmed.ncbi.nlm.nih.gov/41305478/) |
| Q4PCR / Q4ddPCR | Four targets plus next-generation sequencing. Less sensitive to sequence variation. Q4ddPCR quantified 93 of 99 samples (94%) | Gaebler et al., *JEM* 2019, [PubMed 31350309](https://pubmed.ncbi.nlm.nih.gov/31350309/). Scheck et al., *Nature Communications* 2026, [s41467-026-69413-0](https://www.nature.com/articles/s41467-026-69413-0) |
| FLIPS and near-full-length sequencing | The long outer PCR misses about 70% of full-length proviruses. Laboratories do not share one definition of intact | White et al., *PLoS Pathogens* 2022. [PubMed 36074794](https://pubmed.ncbi.nlm.nih.gov/36074794/) |
| Blood sampling only | Only 1–2% of lymphocytes circulate. More than 98% of lymphocytes are in tissue | Massanella and Richman, *JCI* 2016. [PMC4731179](https://pmc.ncbi.nlm.nih.gov/articles/PMC4731179/) |

### Theoretical background

These folds are each paper’s estimate. They were not reproduced by this repository.

- Hill et al., *PNAS* 2014. An estimate that the reservoir would need to be reduced about 2,000-fold for most people to go a year without rebound. <https://www.pnas.org/doi/10.1073/pnas.1406663111>
- Pinkevych et al., *PLoS Pathogens* 2015. An estimate that reactivation occurs about once every 6 days (5.1–7.6 days). An estimate that a 50–70-fold reduction would be needed to expect about a year. <https://journals.plos.org/plospathogens/article?id=10.1371%2Fjournal.ppat.1005000>
- Pinkevych et al., *eLife* 2019. In SIV, about 100-fold higher PBMC DNA was associated with about a 2-fold reactivation frequency. <https://pubmed.ncbi.nlm.nih.gov/31650954/>

A large difference in DNA can go with only a small difference in reactivation frequency. The correlation between reservoir size and time to rebound can then stay low even if measurement is perfect. What that ceiling is is the question of project 2, and it has not been calculated.

## Two projects

Both are plans. There is no code, no fitted coefficient, no predicted failure rate, and no simulation output. The figures on the public pages are values from the cited papers and schematics of the plans. The expected week counts are rough estimates of effort, not a calendar.

### 1. Cross-subtype analysis of IPDA / Q4 mismatch (main project)

About 6–10 weeks of effort. Public page: [projects/ipda-q4-mismatch/index.html](projects/ipda-q4-mismatch/index.html). Working note: [projects/ipda-q4-mismatch/README.md](projects/ipda-q4-mismatch/README.md).

Count the positions and number of IPDA and Q4 primer and probe mismatches in public proviral sequences. Fit and check a binding-failure model that can put more weight on the 3′ end, using the public failure cases above. The weights, and the split between cases used to fit and cases used to check, are fixed in the project note before the model is looked at. They are not fixed now. The plan is then to summarize predicted failure by subtype and region and to propose degenerate primers.

Experimental confirmation of a proposal is out of scope. Whether a new primer actually binds can be known only from a wet-lab experiment, and this repository has no collaborator for that.

### 2. Theoretical ceiling on predicting time to rebound (parallel)

About 4–8 weeks of effort. No external data file is required. Public page: [projects/rebound-ceiling/index.html](projects/rebound-ceiling/index.html). Working note: [projects/rebound-ceiling/README.md](projects/rebound-ceiling/README.md).

A simulation with person-to-person differences in reactivation rate and growth, Poisson counting noise, and a measurement-failure rate asks how high the correlation between measured reservoir size and time to rebound can go. The form of the distribution and the default failure rate are fixed in the note before code is written. They are not fixed now. The plan is to set the zero-noise case beside the case that uses a published failure rate. Which side the observed r ≈ −0.37 is closer to is a result of that comparison, and it is not written here in advance.

## Data and access limits

The work starts from fully public material.

**Public sequences project 1 would take**

- [Los Alamos HIV Sequence Database](https://www.hiv.lanl.gov/)
- GenBank ranges reported by Scheck et al. (2026): MN090187–MN090943, MT189273–MT191008, MT191115–MT191120, MW059111–MW059266, MW059441–MW059533, MW059602–MW059688, MW060242–MW063069
- GenBank range reported by Lu et al. (2018): MK114635–MK116224

**Material not being requested now**

- Individual-level A5345 data require a request to SDAC (Statistical and Data Analysis Center) and ACTG approval.
- Proviral sequences from Einkauf et al. (*Cell*, 2022) are not public, because of participant confidentiality, and require a coded tissue agreement. Integration sites and transcriptional activity are in the paper’s supplementary tables. The GEO deposits below are public data from that paper, and they are not the sequences themselves. <https://pmc.ncbi.nlm.nih.gov/articles/PMC8809251/>

An institutional signature can be hard to obtain without an affiliation. Neither data set is a condition for starting. The scope is rewritten only if approval exists.

**Public resources noted alongside**

This list is public material that can be used. The contents of each set are not summarized here, and listing them does not mean they have already been chosen as project inputs.

- [Retrovirus Integration Database](https://rid.cancer.gov/)
- GEO [GSE144334](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE144334), [GSE168337](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE168337), [GSE187515](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE187515), [GSE268010](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE268010), [GSE290636](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE290636)

Received originals are not committed. Each project’s `data/README.md` repeats that rule.

## Limits

- No analysis is finished. A failure-rate map, a degenerate primer sequence, or a correlation ceiling should not be read as something this repository already knows.
- The work is computation only. It does not make virus, primers, or cells. A later primer proposal would still need experimental confirmation. There is no collaborator on this project to do that confirmation.
- This is independent work. There is no affiliation with a university, hospital, company, laboratory, or funding agency. This repository does not represent a degree or a grant.
- Without an affiliation, an institutional signature for the A5345 and Einkauf 2022 data may be hard to obtain. That constraint is why the work starts from public sequences.
- A large share of public sequences comes from blood. As Massanella and Richman (2016) wrote, most lymphocytes are in tissue. A sequence-database analysis does not represent the tissue reservoir.
- Intact is defined differently across papers (White et al., 2022). Project 1 does not claim to have collapsed those definitions into one.
- Hill’s roughly 2,000-fold and Pinkevych’s 50–70-fold are different estimates of the reduction needed to go about a year without rebound. Neither is a conclusion of this repository.
- A language model can be used to find literature and to edit sentences. The researcher checks sources and numbers. A sentence written by a model is not a result.
- This is not medical advice. It does not recommend starting, stopping, or changing treatment.

Questions and corrections go to [GitHub issues](https://github.com/chrisjo-dev/Hiv-research/issues).

## Repository layout

```text
.
├── README.md
├── index.html                          # Public page. GitHub Pages opens this file from the root of main
├── style.css
├── background/survey.html              # Earlier therapeutics survey
├── LICENSE
├── projects/README.md
├── projects/ipda-q4-mismatch/          # Project 1. Plan
│   ├── index.html                      # Public page. Schematic of the planned procedure
│   ├── README.md
│   ├── requirements.txt                # Comments only. Not installed or run
│   └── data/README.md                  # Originals are not committed. No data files
└── projects/rebound-ceiling/           # Project 2. Plan. No external data required
    ├── index.html                      # Public page. Schematic of the planned procedure
    ├── README.md
    ├── requirements.txt
    └── data/README.md
```

An analysis-code directory is created when the code is written. An empty source tree was not left standing in for a result.

## License

[MIT License](LICENSE). Copyright © 2026 Wonsang Jo (Chris Jo).
