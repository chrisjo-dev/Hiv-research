# Project 2. Ceiling on predicting time to rebound

A parallel project. No external data file is required. Status: plan. The simulation has not been run, and there are no results. The rough effort is 4–8 weeks. That week count is not a schedule. Public page: [index.html](index.html). The procedure figure on that page is a schematic of the plan, not simulation output.

## Question

Once person-to-person differences in reactivation rate and growth, Poisson counting noise, and a measurement-failure rate are included, how high can the correlation between measured reservoir size and time to rebound after treatment stops go?

In the A5345 chronic-treatment group, Spearman r = −0.37 was reported between IPDA intact proviral DNA and time to rebound (P = 0.04 in the text; 30 people with an IPDA value) (Li et al., *JCI Insight* 2024, <https://pmc.ncbi.nlm.nih.gov/articles/PMC10967395/>). Whether a value near this r is a limit of measurement or a limit of reactivation biology is the question the simulation would ask. There is no answer yet.

## Ranges taken from the literature

The items below are published estimates. They were not refit by this project, and they are not simulation output.

- Hill et al., *PNAS* 2014. An estimate that the reservoir would need to be reduced about 2,000-fold for most people to go a year without rebound. <https://www.pnas.org/doi/10.1073/pnas.1406663111>
- Pinkevych et al., *PLoS Pathogens* 2015. An estimate that reactivation occurs about once every 6 days (5.1–7.6 days). An estimate that a 50–70-fold reduction would be needed to expect about a year. <https://journals.plos.org/plospathogens/article?id=10.1371%2Fjournal.ppat.1005000>
- Pinkevych et al., *eLife* 2019. In SIV, about 100-fold higher PBMC DNA was associated with about a 2-fold reactivation frequency. <https://pubmed.ncbi.nlm.nih.gov/31650954/>
- Candidate measurement-failure rates are the published proportions cited by [project 1](../ipda-q4-mismatch/README.md). Kinloch et al., 13/46 (28%); Gaebler et al., 7/39 (18%); Arikatla et al., sensitivity 18–53%. Which value is the default is fixed in this note before code is written. It is not fixed now.

The distribution of reactivation rate and growth across people is not chosen yet. Before a form is chosen, that choice and the sentence that justifies it are written in this README. Only the correlation that comes after the choice is written as a result.

## Planned method

Not run yet.

1. Give each person a reactivation time drawn from their own rate, and give post-rebound growth its own value for each person. The name and width of the distribution are not chosen before sentence 1 is written.
2. Add Poisson counting noise to the observed reservoir size.
3. Drop or misread some observations as measurement failures. The failure rate is chosen from the published proportions above.
4. See how high the correlation between observed size and time to rebound can go.
5. Write the case with noise and failure rate set to zero beside the case that uses a published failure rate. Only then can a result say whether r ≈ −0.37 sits on the measurement-limit side or the biology side. That comparison does not exist yet.

There is no code file yet. The packages in `requirements.txt` are comments, and they have not been installed or run. Where output files would go is described in [data/README.md](data/README.md), and that place is empty now.

## Limits

- This simulation is not a reanalysis of a clinical trial. Individual-level A5345 data are not used.
- The ceiling is the ceiling of the assumptions that were put in. No number is written before the distribution is chosen.
- Hill’s roughly 2,000-fold and Pinkevych’s 50–70-fold are different estimates. This project has not adopted either, and the question is not to estimate those folds again.
- Reservoirs outside the blood, immune responses, and residual drug are not in the default terms of this simulation. Leaving them out does not mean they are small.
