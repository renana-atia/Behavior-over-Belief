# Behavior Over Belief: Data and Analysis Code

Data and analysis code for the manuscript "Behavior Over Belief: Separating the Dimensions of Counter-Stereotypical Minority Portrayals in the News".

## Contents

| File | Description |
|---|---|
| `analysis_code.Rmd` | R Markdown script reproducing the analyses reported in the manuscript |
| `data/Study1_Arab.sav`, `data/Study1_Arab.csv` | Study 1 (Arab context), N = 355 |
| `data/Study2_UltraOrthodox.sav`, `data/Study2_UltraOrthodox.csv` | Study 2 (Ultra-Orthodox context), N = 568 |

The `.sav` (SPSS) and `.csv` files contain the same data. The script reads the `.sav` files.

## Running the code

Open `analysis_code.Rmd` in RStudio with the repository's root folder as the working directory, and run or knit it. The script installs any missing R packages listed at the top of each section.

The script runs the Ultra-Orthodox study first (the order in which the analyses were originally written). Section headings give the study numbers used in the manuscript.

## De-identification

The files are de-identified copies of the analysis files used for the manuscript.

- Study 1 (Arab context): IP addresses, geolocation (latitude/longitude), Qualtrics response IDs, recipient/reference fields, an identifier field (`id`), and an open-text field (`MaritalS_6_TEXT`) were removed. Two test responses submitted by the research team (one in survey-preview mode, one on 29.03.2022, before data collection began) were removed.
- Study 2 (Ultra-Orthodox context): panel identifiers (`i.user1`, `i.user3`, `i.user9`) and two open-text fields (`MaritalS_6_TEXT`, `Q122`) were removed.
- A sequential variable `participant` was added in both files.

## Key variables

| Variable | Description |
|---|---|
| `cond` | 1 = control, 2 = attitudes, 3 = behavior, 4 = traits |
| `PolOr` | Political ideology, 1 (extreme right) to 7 (extreme left) |
| `thermometer_A` | Outgroup liking, 1 to 6 |
| `SDA` | Social distance (mean of `SDA_1` to `SDA_3`), 1 (distancing) to 6 (proximity) |
| `mc_discontempt` | Manipulation check: behavior item (1 to 6) |
| `mc_pride` | Manipulation check: traits item (1 to 6) |
| `mc_appreciation` | Manipulation check: attitudes item (1 to 6) |
| `Sex` | 1 = female, 2 = male |
| `Age`, `Edu`, `Income`, `relig`, `Region`, `MaritalS`, `NewsConsum`, `PolInterest` | Demographics |

Other variables were collected in the same questionnaires but are not analysed in the manuscript. Item wording appears in Appendix C of the manuscript, and the translated vignettes appear in Appendices B1 and B2.

## License and citation

The contents of this repository are released under the MIT License (see `LICENSE`), which requires that the copyright and license notice be kept in all copies. If you use the data or code, please cite the associated article, "Behavior Over Belief: Separating the Dimensions of Counter-Stereotypical Minority Portrayals in the News" (full reference to be added on publication).

## Contact

Questions can be sent to the corresponding author (contact details in the published article).
