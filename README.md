# ML103

## AI-Assisted Coding with R

<div align="center">
  <img src="REANNZ_logo.png" alt="REANNZ logo" width="200"/>
</div>

In this 90-minute workshop you use a generative AI assistant to explore, wrangle, plot and test the penguins dataset in R. An optional extra shows you how to turn the work into a reproducible Quarto report. You also learn to judge, check and disclose what the AI produces. Each coding step shows a weak prompt, the failures it typically causes, and a better prompt that fixes them. You write your own prompt before you see the better one.

## Who This Is For

These notes are for interns attending the programme. ML103 runs on Thursday morning. It builds on two sessions on Wednesday: the 9.30 lecture on Māori data science and the 10.15 workshop on calculating disease risk in R. You used R on Wednesday; this session adds AI-assisted coding, and the habit of checking what the AI gives you.

You may have met R for the first time on Wednesday. That is fine. Each episode explains the R it uses, and you never need to write a long script from memory.

You need:

- Your laptop with R and RStudio, as set up for Wednesday's 10.15 workshop. It should still work, but check it before the session. Posit Cloud also works.
- Internet access and a web browser. The in-class AI tool needs no sign-in (see [Two Tracks](#two-tracks)).

[Setup](setup.md) lists the quick checks to do before the session, and has full install steps if your laptop is not ready.

If you want to build your R skills after today, work through the GA [Introduction to R](https://genomicsaotearoa.github.io/Introduction-to-R/) course.

## Two Tracks

Everyone works through Track A in class. Track B is an optional extra for anyone who already has access to Claude Code. You do not need a Claude account for this session.

| | Track A: Web AI (in class) | Track B: Agents (optional extra) |
|---|---|---|
| Who it is for | Everyone | Anyone with Claude Code access |
| Tool | Google Search AI Mode, with Duck.ai or logged-out ChatGPT as backups | Claude Code, run in a terminal |
| How you work | Write a prompt, copy the code, paste it into RStudio, run it, check it | The agent reads your project, edits files and runs R. You approve each action. |
| Rules that apply | The data rules in episode 02, and your organisation's AI policy | The same, plus a rules file for the agent (an example `AGENTS.md` is in `extras/`) |

Most episodes have an optional **Agent extension** callout for Track B (in the R episodes, 07 and the optional 08). It sets the same task as an agent task with acceptance criteria. Track B also asks the agent to render, review and fix its own output. Skip these callouts if you are on Track A.

## Schedule

The workshop runs for 90 minutes, with no break.

| # | Episode | Minutes |
|---|---|---|
| 00 | [Welcome and setup check](episodes/00-welcome.md) | 5 |
| 01 | [How LLMs work and AI ethics in research](episodes/01-ai-and-ethics.md) | 20 |
| 02 | [Rules of the road: data rules and guidelines for AI use](episodes/02-rules-of-the-road.md) | 15 |
| 03 | [Anatomy of a good prompt](episodes/03-prompt-anatomy.md) | 10 |
| 04 | [Load and explore penguins](r/04-explore.md) | 5 |
| 05 | [Wrangle with dplyr](r/05-wrangle.md) | 10 |
| 06 | [Visualise with ggplot2](r/06-visualise.md) | 10 |
| 07 | [Statistics, code you can run but do not yet understand](r/07-statistics.md) | 10 |
| 10 | [Verify and wrap up](episodes/10-verify-wrap-up.md) | 5 |
| | **Total** | **90** |

Episode 08, [Assemble the Quarto report and AI-use statement](r/08-report.md), is an optional extra. Work through it after the workshop, or at your own pace if you are learning alone.

Episodes 04 to 07 build one analysis, and episode 08 turns it into a report. If you fall behind, copy the checkpoint file for the episode you missed from `r/checkpoints/` and carry on. Instructors can find a minute-by-minute plan in [instructors/timing.md](instructors/timing.md).

## How to Use These Notes

You can work through the notes alone, follow them in a taught session, or use them as reference later. They are plain Markdown, so they read on GitHub, print to PDF or open in any site generator. They depend on no particular platform, so you can use them on a laptop, Posit Cloud or a shared RStudio Server.

Start with [episodes/00-welcome.md](episodes/00-welcome.md). Work through the episodes in order. Each episode gives you:

1. A weak prompt to try yourself.
2. The failure patterns that prompt typically produces.
3. A better prompt, with a table that explains which part fixes which problem.
4. A **Check it** step, where you verify the AI's code against something you already know.
5. A reference solution, hidden in a collapsible block until you want to compare.

Do the **Check it** step every time. Skipping it is the most common way to end up with a wrong report.

## Repository Layout

```
ml103_r/
├── README.md                 This file
├── setup.md                  R setup, for local, Posit Cloud and servers
├── episodes/                 Episodes 00 to 03 and 10
├── r/                        R steps for episodes 04 to 07, and the optional episode 08
│   ├── checkpoints/          Catch-up files for each episode
│   └── solutions/            Reference analysis.R and Quarto report
├── prompts/                  Copy-paste library of weak and better prompts
├── extras/                   Deeper Track B material, and example agent rules files
└── instructors/              Timing, AI failure modes and demo notes
```

## Licence

The written content is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/legalcode). The code is licensed under the MIT Licence. The palmerpenguins data is released under CC0 by its authors. [LICENSE.md](LICENSE.md) gives the details and the full MIT text.

## Acknowledgements

- **Palmer Penguins data.** The workshop uses the `palmerpenguins` R package. Cite it as Horst AM, Hill AP, Gorman KB (2020). *palmerpenguins: Palmer Archipelago (Antarctica) penguin data*. R package. doi:[10.5281/zenodo.3960218](https://doi.org/10.5281/zenodo.3960218). The original data comes from Gorman KB, Williams TD, Fraser WR (2014). Ecological sexual dimorphism and environmental variability within a community of Antarctic penguins. *PLoS ONE* 9(3): e90081. doi:[10.1371/journal.pone.0090081](https://doi.org/10.1371/journal.pone.0090081).
- **Genomics Aotearoa** for the [Introduction to R](https://genomicsaotearoa.github.io/Introduction-to-R/) course that these notes build on.
- **The Carpentries** for three CC BY 4.0 lessons that some ideas are adapted from: [Learning to Code with AI Chatbots](https://carpentries-incubator.github.io/coding-with-llms-novice/) (The Carpentries Incubator), [GenAI in Workshops: Instructor Training Bonus Module](https://carpentries.github.io/instructor-training-genai/) (The Carpentries), and [Trustworthy AI: Validity, Fairness, Explainability, and Uncertainty Assessments](https://carpentries-incubator.github.io/fair-explainable-ml/) (The Carpentries Incubator).
- **REANNZ**, the course provider, for the logo and for supporting the development of ML103.

Copyright © 2026 Matt Bixley.
