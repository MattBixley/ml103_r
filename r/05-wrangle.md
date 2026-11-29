# 05. Wrangle with dplyr

**Time:** 10 min · **Track A** (web AI) · **Track B** (agents, optional)

**Questions**
- How do dplyr verbs relate to the base R subsetting I already know?
- How do I make an AI state exactly what it does with missing values?

**Objectives**
- Read `filter()`, `mutate()`, `group_by()` and `summarise()` as base R operations.
- Create `penguins_clean` and `species_summary` with a prompt that names the
  verbs, the NA policy and the pipe, then check them against base R.

## From Base R to dplyr

dplyr gives each common subsetting job its own verb, and the pipe `|>` passes
the result of one step into the next. Read `|>` as "and then". Inside a verb
you write `sex`, not `penguins$sex`.

| Job | Base R | dplyr |
|---|---|---|
| Keep rows | `penguins[!is.na(penguins$sex), ]` | `penguins \|> filter(!is.na(sex))` |
| Add a column | `penguins$body_mass_kg <- penguins$body_mass_g / 1000` | `penguins \|> mutate(body_mass_kg = body_mass_g / 1000)` |
| Summarise by group | `tapply(penguins$body_mass_g, penguins$species, mean)` | `penguins \|> group_by(species) \|> summarise(mean = mean(body_mass_g))` |

## Clean and Summarise

### Prompt 1: the quick version

```text
clean the penguins data and summarise it
```

### What typically goes wrong

The AI chooses an NA policy for you, often `drop_na()`, `na.omit()` or
`na.rm = TRUE` everywhere, and rarely says which rows it removed. On penguins
this happens to give the right 333 rows; on data from your internship project
it may not.

<!-- REVIEW: check with Wednesday's presenters -->
The NA policy is your decision, not the AI's. When the rows are people or
whānau, who you drop changes whose story the data tells.

### Prompt 2: a better version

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

| Part of the prompt | What it fixes |
|---|---|
| `remove only the rows where sex is NA` | You choose the NA policy, not the AI |
| Object names `penguins_clean`, `species_summary` | Later episodes depend on these names |
| `Do not use drop_na(), na.omit() or na.rm = TRUE` | No hidden row loss; a leftover NA shows up as `NA` |
| `give me base R lines … to check` | Builds the cross-check into the answer |

<!-- example-output: replace with your own test results -->
<details>
<summary>Example AI output (instructor testing)</summary>

**Tool:** [AI tool, e.g. Google Search AI Mode] · **Date tested:** [YYYY-MM-DD]

**Output when run:**

```text
# A tibble: 3 × 8
  species       n mean_bill_length sd_bill_length mean_flipper_length
  <fct>     <int>            <dbl>          <dbl>               <dbl>
1 Adelie      146             38.8           2.66                190.
2 Chinstrap    68             48.8           3.34                196.
3 Gentoo      119             47.6           3.11                217.
# ℹ 3 more variables: sd_flipper_length <dbl>, mean_body_mass <dbl>,
#   sd_body_mass <dbl>
```

**Notes:** The code matched the reference solution below, apart from column
names: the AI chose `mean_body_mass`, not `body_mass_mean`. Rename them if
later code expects the reference names.

</details>

### Check it

Compare the dplyr results with base R:

```r
nrow(penguins_clean)            # expect 333 (344 minus 11 with missing sex)
table(penguins_clean$species)   # Adelie 146, Chinstrap 68, Gentoo 119
colSums(is.na(penguins_clean))  # all zero
tapply(penguins_clean$body_mass_g, penguins_clean$species, mean)
```

The `tapply()` means (Adelie 3706.164, Chinstrap 3733.088, Gentoo 5092.437)
should equal `body_mass_mean` in `species_summary`.

<details>
<summary>Reference solution</summary>

```r
penguins_clean <- penguins |>
  filter(!is.na(sex)) |>
  mutate(body_mass_kg = body_mass_g / 1000)

species_summary <- penguins_clean |>
  group_by(species) |>
  summarise(
    n = n(),
    bill_length_mean = mean(bill_length_mm),
    bill_length_sd = sd(bill_length_mm),
    flipper_length_mean = mean(flipper_length_mm),
    flipper_length_sd = sd(flipper_length_mm),
    body_mass_mean = mean(body_mass_g),
    body_mass_sd = sd(body_mass_g),
    .groups = "drop"
  )
```

Catch-up file: [`checkpoints/after-05.R`](checkpoints/after-05.R).

</details>

> [!TIP]
> When code fails, give the AI the code, the full error, the R and package
> lines from `sessionInfo()`, and the result you expected. Ask for the
> smallest fix, not a rewrite.

## Key points

- dplyr verbs do the same jobs as base R `[ , ]`, `$<-` and `tapply()`. Pipe
  them together with `|>`.
- State your NA policy in the prompt. Do not let the AI choose `drop_na()` or
  `na.rm = TRUE` for you.
- Check row counts and group means with `nrow()`, `table()` and `tapply()`.
