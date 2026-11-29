# 06. Visualise with ggplot2

**Time:** 10 min · **Track A** (web AI) · **Track B** (agents, optional)

**Questions**
- What does a plot prompt need so the first answer is close to publishable?
- How do I check that a plot shows all the data and the right relationship?

**Objectives**
- Create `p_bill` with a prompt that names the variables, mappings, labels and
  output size.
- Check a plot by counting its points and comparing it with a quick base R plot.

## Bill Length vs Bill Depth

### Prompt 1: the quick version

```text
plot penguins in ggplot
```

Try it in your AI assistant before reading on. The AI often picks its own
question, and if `colour = species` sits only inside `geom_point()`, you get one
trend line through all the penguins that slopes the wrong way (episode 07
explains why).

### Prompt 2: a better version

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

| Part of the prompt | What it fixes |
|---|---|
| `ggplot2 4.x` and `linewidth not size` | Current argument names, no deprecation warning |
| Exact `x`, `y` and `colour` mapping | The plot you need, with one line per species |
| `ggsave(… width = 7, height = 5, dpi = 300)` | The same file every time you run the script |

<!-- example-output: replace with your own test results -->
<details>
<summary>Example AI output (instructor testing)</summary>

**Tool:** [AI tool, e.g. Google Search AI Mode] · **Date tested:** [YYYY-MM-DD]

**Code returned:**

```r
p_bill <- ggplot(penguins_clean,
                 aes(x = bill_length_mm, y = bill_depth_mm, colour = species)) +
  geom_point() +
  geom_smooth(method = "lm", formula = y ~ x, se = FALSE, linewidth = 1) +
  scale_colour_viridis_d() +
  labs(x = "Bill length (mm)", y = "Bill depth (mm)", colour = "Species") +
  theme_minimal()

print(p_bill)

if (!dir.exists("figures")) dir.create("figures")
ggsave("figures/bill_length_depth.png", p_bill, width = 7, height = 5, dpi = 300)
```

**Output when run:**

```text
[plot: figures/bill_length_depth.png]
```

**Notes:** No warnings. Each species' line slopes upwards.

</details>

### Check it

A plot can look right and still be wrong. Check three things:

```r
nrow(layer_data(p_bill, 1))   # points drawn: should be 333, nrow(penguins_clean)
plot(bill_depth_mm ~ bill_length_mm, data = penguins_clean,
     col = penguins_clean$species)  # quick base R version of the same plot
file.exists("figures/bill_length_depth.png")
```

Both plots should show three clusters. In the ggplot2 version, each species'
line should slope *upwards*. If you see a single downward line, the colour
mapping is in the wrong place.

<details>
<summary>Reference solution</summary>

```r
p_bill <- ggplot(
  penguins_clean,
  aes(x = bill_length_mm, y = bill_depth_mm, colour = species)
) +
  geom_point(alpha = 0.7) +
  geom_smooth(method = "lm", formula = y ~ x, se = FALSE, linewidth = 1) +
  scale_colour_viridis_d(end = 0.85) +
  labs(
    x = "Bill length (mm)",
    y = "Bill depth (mm)",
    colour = "Species",
    title = "Bill depth increases with bill length within each species"
  ) +
  theme_minimal()

p_bill

dir.create("figures", showWarnings = FALSE)
ggsave("figures/bill_length_depth.png", p_bill, width = 7, height = 5, dpi = 300)
```

The catch-up file [`checkpoints/after-06.R`](checkpoints/after-06.R) also
creates `p_mass` (body mass by species and sex) and saves
`figures/body_mass.png`. Only the optional extra episode 08 uses them.

</details>

## Key points

- Name the variables, the mappings, the labels and the output size in the
  prompt.
- Check plots by counting points with `layer_data()` and comparing with a quick
  base R plot.
