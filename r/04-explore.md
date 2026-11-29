# 04. Load and Explore the Penguins

**Time:** 5 min · **Track A** (web AI) · **Track B** (agents, optional)

**Questions**
- How do I make sure the AI uses the right dataset and column names?

**Objectives**
- Paste `glimpse()` output into a prompt so the AI sees the real column names.
- Check AI-written code against base R (`nrow()`, `table()`, `is.na()`).

## Explore the Data

In your `ml103-penguins` RStudio Project, create `analysis.R` (you will add to it
in episodes 04 to 07). Run `library(tidyverse)`, then `library(palmerpenguins)`,
then `glimpse(penguins)`, and keep the output on screen. These are the same R
skills you used yesterday, now with an AI helper. The penguins are open data
with no people in them, which is why we use them.

<!-- REVIEW: check with Wednesday's presenters -->
> [!WARNING]
> Paste code, error messages and `glimpse()` output into a web AI. Do not paste
> real data from your internship project, and never whakapapa, genetic or health
> data, including the exemplar data from yesterday's disease-risk workshop.

### Prompt: a better version

A quick prompt such as "analyse the penguins data in R" gives the AI no question
and no column names, so you often get a long tour you cannot check. Replace `4.x`
below with your version (run `R.version.string`).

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

<!-- example-output: replace with your own test results -->
<details>
<summary>Example AI output (instructor testing)</summary>

**Tool:** [AI tool, e.g. Google Search AI Mode] · **Date tested:** [YYYY-MM-DD]

**Code returned:**

```r
penguins |>
  count(species)

penguins |>
  summarise(across(everything(), ~ sum(is.na(.x))))
```

**Output when run:** species counts 152, 68 and 124; 2 `NA`s in each
measurement column and 11 in `sex`.

**Notes:** Matches the base R check. `~ sum(is.na(.x))` and `\(x)` both work.

</details>

### Check it

Check the AI's answers with base R you already know. If the counts differ, find
out why before you go on.

```r
nrow(penguins)            # 344
table(penguins$species)   # Adelie 152, Chinstrap 68, Gentoo 124
colSums(is.na(penguins))  # 2 in each measurement column, 11 in sex
```

**The two-penguins trap.** Since R 4.5, base R has its own `penguins` with short
names (`bill_len`, `flipper_len`). `palmerpenguins` uses `bill_length_mm` and
`flipper_length_mm`, and masks the base R version once loaded. If the AI's code
uses `bill_len`, or you forget `library(palmerpenguins)`, expect errors such as
``Column `bill_length_mm` doesn't exist``.

Reference solution and catch-up file: [`checkpoints/after-04.R`](checkpoints/after-04.R).

## Key points

- Paste `glimpse()` output into the prompt so the AI uses your real column names.
- Load `palmerpenguins` and use its names (`bill_length_mm`, not `bill_len`).
- Check every AI answer with base R you trust: `nrow()`, `table()`, `is.na()`.
