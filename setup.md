# Setup

If you were at the 10.15 workshop on Wednesday, R and RStudio are already installed on your laptop. They should still work, but check: run these package checks, open your AI tool, and you are ready. The full install steps further down are a fallback for anyone whose laptop is not ready.

## Quick check (start here)

Open RStudio, and in the Console run:

```r
R.version.string
install.packages(c("tidyverse", "palmerpenguins"))
library(palmerpenguins)
head(penguins)
```

1. `R.version.string` must show R version 4.3.0 or later.
2. `install.packages()` is safe to run even if the packages are already installed. It can take several minutes on a slow connection.
3. `head(penguins)` prints the first six rows, with columns such as `species`, `island` and `bill_length_mm`.

Then make a new folder for this session, for example `ml103`, and open your AI tool in a browser tab (see [Track A](#track-a-google-search-ai-mode)).

If any step fails, work through [Full install](#full-install) below, or ask a helper.

## Full install

Use this section only if R or RStudio is not yet working on your laptop.

### Install R and RStudio

You need R 4.3.0 or later and RStudio. Install R first, then RStudio.

1. Download R from [CRAN](https://cran.r-project.org/) and install it for your operating system.
2. Download RStudio Desktop from [posit.co/download/rstudio-desktop](https://posit.co/download/rstudio-desktop/) and install it.

Check your R version. Open RStudio, and in the Console run:

```r
R.version.string
```

The output must show R version 4.3.0 or later. If it does not, install the newer R, then restart RStudio.

If you cannot install software on your computer, use one of these options instead:

- **Posit Cloud** at [posit.cloud](https://posit.cloud), a hosted RStudio that runs in your browser.
- **Your institution's RStudio Server** or Open OnDemand. Ask your IT team for the address and sign-in details.

### Install Quarto

Quarto builds the report in [episode 08](r/08-report.md), an optional extra that you can do after the workshop. Recent versions of RStudio include Quarto. To check, open the **Terminal** tab in RStudio (or any terminal) and run:

```bash
quarto check
```

The command reports the Quarto version it finds and checks the supporting software. If it reports that Quarto is missing, install it from [quarto.org](https://quarto.org/docs/get-started/), then run `quarto check` again.

### Install the R packages

In the RStudio Console, run:

```r
install.packages(c("tidyverse", "palmerpenguins"))
```

The tidyverse contains the packages you use for data wrangling and plotting. It can take several minutes. Confirm the install with:

```r
library(palmerpenguins)
head(penguins)
```

## Set up your AI tools

Everyone uses Track A in class. Track B is optional.

### Track A: Google Search AI Mode

Google Search AI Mode needs no sign-in. Open a private window and search at [google.com](https://www.google.com/). Select **AI Mode**. If it is not available, use Duck.ai at [duck.ai](https://duck.ai), or a logged-out ChatGPT at [chatgpt.com](https://chatgpt.com).

### Track B (optional): Claude Code

Skip this section unless you already have access to Claude Code. You do not need a Claude account for this session. Track B requires a Claude account with access to Claude Code. Install Claude Code by following the instructions on [Claude Code overview](https://docs.claude.com/en/docs/claude-code/overview). After the install, check that the `claude` command runs:

```bash
claude --version
```

If the command is not found, the install did not add Claude Code to your path. Reopen the terminal and try again, or follow the install steps on the overview page once more.

Track B agents must follow the data rules in [episode 02](episodes/02-rules-of-the-road.md). Give the agent a rules file before you start; `extras/AGENTS.md` is an example.

## Check your setup

Before the session starts, confirm each item:

- [ ] `R.version.string` reports R 4.3.0 or later.
- [ ] `library(palmerpenguins)` and `head(penguins)` run in RStudio.
- [ ] Your AI tool answers a test question.
- [ ] Optional, for episode 08 only: `quarto check` runs without reporting a missing Quarto.
