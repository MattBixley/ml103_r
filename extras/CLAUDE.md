# ml103-penguins

@AGENTS.md

## Data Rule

- Never read, copy or upload whakapapa, genetic or health data. Work from column
  descriptions or synthetic data.

## Project Facts

- RStudio Project: `ml103-penguins.Rproj`. Work from this folder.
- Data: `palmerpenguins::penguins` (columns such as `bill_length_mm`,
  `flipper_length_mm`, `body_mass_g`).
- `analysis.R`: the working script. It creates these objects:
  - `penguins_clean`: penguins without the 11 rows that have missing `sex`,
    plus a `body_mass_kg` column (333 rows).
  - `species_summary`: n, mean and sd of bill length, flipper length and body
    mass by species.
  - `p_bill`: bill length vs bill depth, coloured by species, with per-species
    `lm` lines.
  - `p_mass` (only if the script started from `r/checkpoints/after-06.R` or
    later): body mass by species, boxplot plus jittered points, split by sex.
- `mass_model`: `lm(body_mass_g ~ species, data = penguins_clean)`. Not in
  `analysis.R`; the report fits it (optional episode 08).
- `penguins_report.qmd`: the Quarto report. Render with
  `quarto render penguins_report.qmd` (HTML output). It must keep its
  Limitations and AI-use statement sections.
- `figures/`: saved plots.
