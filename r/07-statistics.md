# 07. Statistics: Code You Can Run but Do Not Understand

**Time:** 10 min · **Track A** (web AI) · **Track B** (agents, optional)

**Questions**
- Why is a confident AI answer to a statistics question dangerous?

**Objectives**
- Show Simpson's paradox in the penguins data with `lm()`, and check the AI's
  answer yourself.
- Ask an AI to suggest confounders for a disease-risk analysis without sharing
  any data, and judge its answer.

An AI assistant makes statistical output easy to produce, not to interpret.
The rule: **if you cannot explain it, it does not go in the report.**

## Bill Length and Bill Depth

A quick prompt such as "Is there a relationship between bill length and bill
depth in penguins?" usually gets one regression for all penguins and a
confident "longer bills are shallower". That is backwards for every species:
species is a confounder, and pooling reverses the relationship
(**Simpson's paradox**).

### Prompt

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

| Part of the prompt | What it fixes |
|---|---|
| `The data contain three species` | Puts the grouping in front of the AI |
| `all together, then within each species` | Asks for both fits, so you can compare them |
| `Do not state a conclusion until I have run the code` | You see the numbers before any interpretation |

<!-- example-output: replace with your own test results -->
<details>
<summary>Example AI output (instructor testing)</summary>

**Tool:** [AI tool, e.g. Google Search AI Mode] · **Date tested:** [YYYY-MM-DD]

**Code returned:**

```r
# 1a. All penguins together
fit_all <- lm(bill_depth_mm ~ bill_length_mm, data = penguins_clean)
coef(fit_all)

# 1b. Separately within each species
penguins_clean |>
  group_by(species) |>
  summarise(
    intercept = coef(lm(bill_depth_mm ~ bill_length_mm))[1],
    slope = coef(lm(bill_depth_mm ~ bill_length_mm))[2]
  )
```

**Output when run:**

```text
   (Intercept) bill_length_mm
   20.78664867    -0.08232675
# A tibble: 3 × 3
  species   intercept slope
  <fct>         <dbl> <dbl>
1 Adelie        11.5  0.177
2 Chinstrap      7.57 0.222
3 Gentoo         5.12 0.208
```

**Notes:** Overall slope −0.082; within-species slopes 0.177, 0.222 and 0.208, matching the Check it values. Read the AI's explanation of why they disagree before accepting it.

</details>

### Check it

Run both fits and compare the slopes:

```r
coef(lm(bill_depth_mm ~ bill_length_mm, data = penguins_clean))

penguins_clean |>
  group_by(species) |>
  summarise(slope = coef(lm(bill_depth_mm ~ bill_length_mm))[2])
```

Across all 333 penguins, the slope is **−0.082** mm of depth per mm of length.
Within species, the slopes are **0.177** (Adelie), **0.222** (Chinstrap) and
**0.208** (Gentoo). All three are positive. Look back at `p_bill` from episode 06:
each species' line slopes up, while the three clusters as a whole run downhill.

Catch-up file: [`checkpoints/after-07.R`](checkpoints/after-07.R).

> [!TIP]
> **Agent extension (Track B, optional)**
> ```text
> Add a "07 Statistics" section to analysis.R with the overall and per-species
> slopes of bill_depth_mm on bill_length_mm. Run the script. Acceptance: the
> overall slope is negative and all three species slopes are positive.
> ```

## The Same Trap in Disease-Risk Data

<!-- REVIEW: Māori data content -->
The penguins showed a pooled estimate that disagrees with every within-group
estimate. Disease-risk analyses can fall into the same statistical trap. In
genetic disease-risk work, population structure and relatedness (for example,
people who share whakapapa) can confound an association: the pooled estimate
may reflect who is related to whom, not the effect you are trying to measure.
Penguin species are not a stand-in for people or groups of people. The point
is that the statistics fail in the same way.

Picture a disease-risk analysis that uses family relationships and a few
covariates to estimate the association between an exposure and a disease.

1. On your own, list the variables or study features that could confound that
   association.
2. Write a prompt that asks your AI assistant to suggest confounders. Describe
   the outcome, the exposure and the study design in words. Do not paste any
   data, names, records or output from a real data set.
3. Judge the answer against your list:
   - Did it mention population structure and relatedness, and say how to
     check for them?
   - Which suggestions fit your analysis, and which are generic filler?
   - What did it miss that you listed?
   - Did it ask for, or assume, data you should not share?

## Key points

- Pooling groups can reverse a relationship (Simpson's paradox). Ask the AI
  about grouping and confounders, then fit both ways.
- Population structure and relatedness can confound a disease-risk
  association in the same way. Describe the analysis to the AI, never the data,
  and judge its list of confounders against your own.
- If you cannot explain a result, it does not go in the report.

Next: [10. Verify and wrap up](../episodes/10-verify-wrap-up.md). If you have
time afterwards, [08. Quarto report](08-report.md) is an optional extra.
