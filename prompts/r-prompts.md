# R Prompt Library

Copy-paste prompts from the R episodes 04 to 07, plus the optional extra
episode 08. Each pair shows the quick version a learner might type and a better
version. Replace anything in `<angle brackets>` and `4.x` with your own details
before you send it.

> [!WARNING]
> Paste code, error messages and `glimpse()` output from the penguins data only.
> Never paste whakapapa, genetic or health data into a web AI, including
> a dataset you've been given to practise with, and never paste your supervisor's or internship
> project's data without permission. Describe the data in words, or use
> synthetic data, instead. Read an error message before you paste it: it can
> contain real values.
<!-- REVIEW: Māori data content -->

## 04. Load and Explore

Episode: [`r/04-explore.md`](../r/04-explore.md)

### Explore the Data

**Quick version**

```text
analyse the penguins data in R
```

**Better version**

```text
I am using R 4.x in RStudio with the tidyverse and the palmerpenguins package.
I ran library(tidyverse), library(palmerpenguins) and glimpse(penguins).
This is the output:

<paste your glimpse(penguins) output here>

Using only the column names shown above, write R code that:
1. counts the penguins of each species
2. counts the missing values in every column

Use tidyverse functions and the native pipe |>. Do not use other packages.
```

## 05. Wrangle with dplyr

Episode: [`r/05-wrangle.md`](../r/05-wrangle.md)

### Clean and Summarise

**Quick version**

```text
clean the penguins data and summarise it
```

**Better version**

```text
I am using R 4.x with the tidyverse and palmerpenguins. The data frame is
`penguins` with these columns:
<paste your glimpse(penguins) output here>

Write tidyverse code with the native pipe |> that:
1. creates penguins_clean: remove only the rows where sex is NA, then add a
   column body_mass_kg = body_mass_g / 1000
2. creates species_summary: for each species, the number of penguins (n) and
   the mean and standard deviation of bill_length_mm, flipper_length_mm and
   body_mass_g. Use .groups = "drop".

Use filter(), mutate(), group_by() and summarise(). Do not use drop_na(),
na.omit() or na.rm = TRUE: penguins_clean should have no missing values left.
After the code, give me base R lines (nrow, table, tapply) that I can use to
check the results.
```

## 06. Visualise with ggplot2

Episode: [`r/06-visualise.md`](../r/06-visualise.md)

### Bill Length vs Bill Depth

**Quick version**

```text
plot penguins in ggplot
```

**Better version**

```text
I am using R 4.x with ggplot2 4.x (tidyverse) and the data frame
penguins_clean (palmerpenguins columns, no missing values).

Write ggplot2 code that creates an object called p_bill:
- x = bill_length_mm, y = bill_depth_mm, points coloured by species
- one straight-line fit per species: geom_smooth(method = "lm",
  formula = y ~ x, se = FALSE), using linewidth not size
- a colour-blind-safe palette (scale_colour_viridis_d)
- axis labels with units: "Bill length (mm)", "Bill depth (mm)"; legend title "Species"
- theme_minimal()
Then print p_bill and save it with
ggsave("figures/bill_length_depth.png", p_bill, width = 7, height = 5, dpi = 300),
creating the figures folder if it does not exist.
Give the complete code in one block.
```

## 07. Statistics

Episode: [`r/07-statistics.md`](../r/07-statistics.md)

### Bill Length and Bill Depth

**Quick version**

```text
Is there a relationship between bill length and bill depth in penguins? Give me R code.
```

**Better version**

```text
I am using R with the tidyverse and the data frame penguins_clean
(palmerpenguins columns). The data contain three species.

I want to know how bill_depth_mm relates to bill_length_mm.
1. Fit the relationship for all penguins together, then separately within
   each species, using lm() and the native pipe |>.
2. Tell me whether the two answers could disagree, and why.
3. List the variables in this dataset that could confound the relationship.
Do not state a conclusion until I have run the code.
```

### Confounders Without Sharing Data

Describe the analysis in words. Do not paste any rows, names, records or output
from the data.

```text
I am planning an analysis in R. I cannot share the data, so this is a
description only. The dataset has disease status for each person, their
family relationships, and a few covariates such as age and sex.

I want to estimate whether <the exposure you are studying> is associated with
disease status.
1. List the variables or study features that could confound this association.
2. For each one, say why it could confound the result and how I could check
   for it in R.
3. Say whether related people can be treated as independent observations.
Do not ask me for any data. Do not make claims about particular population
groups.
```

## 08. Assemble the Quarto Report (Optional Extra)

Self-paced, outside the 90-minute session.
Episode: [`r/08-report.md`](../r/08-report.md)

### Build the Report

**Quick version**

```text
write a report about the penguins data
```

**Better version**

```text
I have an R script analysis.R (tidyverse, palmerpenguins, native pipe |>) that
creates penguins_clean, species_summary and p_bill, and fits the overall and
per-species slopes of bill_depth_mm on bill_length_mm. Here is the script:

<paste analysis.R>

Turn it into a Quarto document penguins_report.qmd that renders to HTML with
`quarto render penguins_report.qmd`.
- YAML header: title, author, date: today, format: html with
  embed-resources: true, code-fold: true and toc: true
- A setup chunk that loads the packages (message: false)
- Sections: Introduction and data source; Data cleaning; Summary tables
  (by species, island and sex, using knitr::kable); Figures; Simple comparison
  (overall vs per-species slopes); Limitations; AI-use statement;
  Session information (sessionInfo())
- In Simple comparison, also fit a new model in the report:
  mass_model <- lm(body_mass_g ~ species, data = penguins_clean)
- Use Quarto #| chunk options with labels, figure captions and fig-width: 7,
  fig-height: 5
- Create every object inside the document. No install.packages(), setwd() or
  rm(list = ls()).
- Use inline R code for every number in the text.
Leave the Limitations and AI-use statement sections as headings with a
placeholder sentence: I will write those myself.
```
