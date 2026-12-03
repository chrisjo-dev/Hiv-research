# Project 1. IPDA / Q4 primer and probe mismatch

The main project. Status: plan. No code has been written, no sequences have been downloaded, and there are no results. The rough effort is 6–10 weeks. That week count is not a schedule. Public page: [index.html](index.html). The procedure figure on that page is a schematic of the plan, not a predicted failure rate.

## Question

How much does the rate at which IPDA and Q4 primers and probes fail to bind, because of sequence mismatch, differ by HIV-1 subtype and region? Can a binding-failure model fit to published failure cases predict that rate? How far does that prediction support a degenerate-primer proposal?

Confirming a new primer in an experiment is not part of this project. That confirmation needs a wet lab, and this repository has no wet-lab collaborator.

## Why this question

One reason the association between intact provirus count and time to rebound is weak is that the measurement drops out on sequence polymorphism. The numbers below are published results. They were not recalculated in this folder.

- In a North American subtype B cohort, IPDA failed in 13/46 (28%). A probe mismatch or a mismatch at the primer 3′ end was confirmed in all 13. Where material was available, replication-competent virus was recovered in all 11 cases tested. Excluding the failures moved the IPDA–QVOA correlation from ρ = 0.03 (p = 0.83) to ρ = 0.35 (p = 0.07). Kinloch et al., *Nature Communications* 2021. <https://doi.org/10.1038/s41467-020-20442-3>
- In another 39 people, IPDA primer and probe failure was 7/39 (18%). Gaebler et al., *Journal of Virology* 2021. <https://journals.asm.org/doi/10.1128/jvi.01986-20>
- Subtypes A1/D required an IPDA-A1D with degenerate bases. Lee et al., *Nature Communications* 2024. <https://www.nature.com/articles/s41467-024-48985-9>
- Current mismatch rules called experimental success with sensitivity 18–53%. The three definitions were 53%, 47%, and 18%, and specificity was 67%, 67%, and 100%. This is not sensitivity for calling failure. Arikatla et al., *Viruses* 2025. <https://pubmed.ncbi.nlm.nih.gov/41305478/>
- Q4PCR / Q4ddPCR, which uses four targets and next-generation sequencing, is less sensitive to variation. Q4ddPCR quantified 93 of 99 samples (94%). Gaebler et al., *Journal of Experimental Medicine* 2019, <https://pubmed.ncbi.nlm.nih.gov/31350309/>. Scheck et al., *Nature Communications* 2026, <https://www.nature.com/articles/s41467-026-69413-0>

A 3′-end mismatch recurs in the Kinloch et al. failures, so the model weights position, especially the 3′ end, together with the mismatch count. The numerical weights are not chosen yet.

## Planned method

Not run yet.

1. Copy the IPDA and Q4 primer and probe sequences from the cited papers. Do not write the sequences in this README in advance. Record them, with the source sentence, at the moment they are copied.
2. Download the public sequences under Data below. Do not commit the original files. Write the access date and the search terms in [data/README.md](data/README.md).
3. At each sequence’s binding site, count the mismatches and record their positions. Mark the 3′ end separately.
4. Build a binding-failure model weighted by position and count. Fix in writing, before looking at the model, which published failure cases are used to fit and which are used to check. That split is not chosen now.
5. The cases used to check are the Kinloch, Gaebler 2021, Lee, and Arikatla reports above. Failure rates outside this list are not treated as a validation answer key.
6. Tabulate predicted failure by subtype and region. A figure is made only after that table exists.
7. Write degenerate primer sequences as a proposal. Mark the proposal as a computational result, not as a primer confirmed in an experiment.

There is no code file yet. The packages in `requirements.txt` are comments, and they have not been installed or run.

## Data

The work starts from fully public material.

- [Los Alamos HIV Sequence Database](https://www.hiv.lanl.gov/)
- Near-full-length proviral sequences in GenBank reported by Scheck et al. (2026). Accession ranges: MN090187–MN090943, MT189273–MT191008, MT191115–MT191120, MW059111–MW059266, MW059441–MW059533, MW059602–MW059688, MW060242–MW063069
- Range reported by Lu et al. (2018): MK114635–MK116224. <https://pmc.ncbi.nlm.nih.gov/articles/PMC6275529/>

Material not being requested:

- Individual-level ACTG A5345 data. A request to SDAC and ACTG approval are required.
- Proviral sequences from Einkauf et al. (2022). They are not public and require a coded tissue agreement. Integration-site tables are in the paper’s supplement.

An institutional signature can be hard to obtain without an affiliation. Those two data sets are therefore not a condition for starting.

Public resources noted alongside. Listing them does not mean they have already been chosen as inputs to this project.

- [Retrovirus Integration Database](https://rid.cancer.gov/)
- GEO: [GSE144334](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE144334), [GSE168337](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE168337), [GSE187515](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE187515), [GSE268010](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE268010), [GSE290636](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE290636)

## Limits

- A predicted failure rate, if one is produced, is a calculation on sequence mismatch. Whether that sequence is missed in an experiment can be known only from a wet-lab test. That prediction does not exist yet.
- Public sequences from blood do not represent the tissue reservoir. Only 1–2% of lymphocytes circulate, and more than 98% are in tissue (Massanella and Richman, *JCI* 2016, <https://pmc.ncbi.nlm.nih.gov/articles/PMC4731179/>).
- Laboratories define intact differently (White et al., *PLoS Pathogens* 2022, <https://pubmed.ncbi.nlm.nih.gov/36074794/>).
- This analysis does not build an equation for time to rebound. The theoretical ceiling on that question is [project 2](../rebound-ceiling/README.md).
