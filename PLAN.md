# ML103 rework plan

**ML103: AI-Assisted Coding with R** (working subtitle)

Status: DRAFT for review (updated 2026-11-30). Replaces the Python/Jupyter
LLM workshop.

## 1. Goal

Interns who used R the previous day use a generative AI assistant to
explore, wrangle, plot and test the penguins dataset with the tidyverse, and can
turn the work into a reproducible Quarto report as an optional extra. They learn
which data may go into an AI tool, and to judge, verify and disclose what the AI
produced.

### Audience and place in the programme

ML103 runs on Thursday morning of the intern programme. It builds on two sessions
the previous day (Wednesday):

1. Wednesday 9.30 lecture: Māori data science, scope, R, maths and data concepts,
   whakapapa data and disease prediction.
2. Wednesday 10.15 workshop: calculating disease risk in R, with whakapapa
   genetic relationships coded in exemplar datasets. Interns use their own laptops, so R
   and RStudio are installed and working by the end of it.
3. Thursday morning, ML103: AI-assisted coding in R, and the discipline of
   checking AI output.

Interns may have met R for the first time on Wednesday. Do not assume they are
established researchers with their own research data or publications; frame research
integrity around "your supervisor" and "your internship project". Learner pages
refer to Wednesday's sessions by session, not by presenter, and never claim what
the presenters said.

Core teaching device: every coding step shows a **weak prompt**, what typically goes
wrong, then a **better prompt** and why it works. Learners write their own prompt
before seeing the better one.

## 2. Delivery principles

- **Standalone and usable anywhere.** Plain Markdown notes that read on GitHub, print
  to PDF, or drop into any site generator. No dependency on Carpentries tooling or
  a hosted training environment.
- Works on any R ≥ 4.3 with RStudio: a local install, Posit Cloud or RStudio Server.
- R and RStudio are assumed installed from Wednesday's 10.15 workshop. They should
  still work, but check. Episode 00 is a quick check (packages, project folder,
  open the web AI). `setup.md` keeps full install steps as a fallback. Packages
  install from CRAN with one command.
- Self-paced or instructor-led. Instructor notes live in a separate folder.
- **90 minutes total**, with no break.
- No prior R beyond Wednesday's sessions is assumed. GA
  [Introduction to R](https://genomicsaotearoa.github.io/Introduction-to-R/) is
  linked as the next step after ML103.
- Episode 02 teaches data rules (what may go into an AI tool), not the policies of
  any one computing system.

## 3. Two tracks: Track A in class, Track B optional

| | Track A: Web AI (in class, everyone) | Track B: Agents (optional extra, Claude access) |
|---|---|---|
| Tool | Google Search **AI Mode** (no sign-in). Backups: Duck.ai, logged-out ChatGPT | Claude Code (terminal, RStudio terminal or IDE) |
| Workflow | Write prompt → copy code → paste into RStudio → run → verify | Agent reads the project, edits files and runs R; learner approves each action |
| Data exposure | Learner pastes only code, errors and `glimpse()` output | Agent reads project files, so the project dir holds only shareable data |
| Rules | Episode 02 data rules + organisation's AI policy | Same, plus a rules file for the agent (`extras/AGENTS.md` as example) |

Every episode is written for Track A, which everyone uses in class. Most have an
optional **Agent extension** callout for Track B (not the timed R episodes 04 to
06). That callout covers the same task done as an agent task with acceptance
criteria, and goes further: it has the agent render, review and fix. Setup does not
require a Claude account; Track B is for interns who already have access. `extras/agent-track.md`
holds the deeper material (project `CLAUDE.md`/`AGENTS.md`, plan mode, permissions)
for after the workshop.

## 4. Episode outline (90 min)

| # | Episode | Min | Weak → better prompt example |
|---|---|---|---|
| 00 | Welcome & setup check: packages, project folder, open the web AI | 5 | n/a |
| 01 | How LLMs work (briefly) and AI ethics in research | 20 | n/a (discussion + disclosure-statement draft) |
| 02 | Rules of the road: data rules and guidelines for AI use | 15 | n/a (scenario cards) |
| 03 | Anatomy of a good prompt | 10 | "make a graph" → context + data shape + package + style + output |
| 04 | Load & explore penguins | 5 | "analyse penguins in R" → R version, tidyverse, `glimpse()` output pasted, specific question |
| 05 | Wrangle with dplyr (bridge from base R `[ , ]`), with debugging folded in | 10 | "clean the data" → named verbs, NA policy, `|>`, ask for a base-R cross-check |
| 06 | Visualise with ggplot2 | 10 | "plot penguins" → variables, colour-blind palette, labels, facets, `ggsave` size |
| 07 | Statistics: code you can run but don't understand | 10 | "is there a relationship?" → "check whether grouping changes the answer, and what would make this wrong" |
| 10 | Verify & wrap-up: human checklist, where next | 5 | "is this right?" → "review for X, Y, Z; list your assumptions" |
| | **Total** | **90** | |

Episode 08 (assemble the Quarto report + AI-use statement; "write a report" →
section skeleton, chunk options, disclosure paragraph) is an optional extra for after
the workshop or for self-paced learners. It is not part of the timed session.

Timing is tight. Episodes 04 to 07 build one analysis, so a learner who falls behind
copies the checkpoint file for that episode from `checkpoints/` and carries on.

### Per-episode template

1. Questions, objectives and time
2. **Prompt 1 (weak)**: learners try it themselves
3. *What typically goes wrong*: failure patterns, not pasted output (AI output varies)
4. **Prompt 2 (better)**: annotated, showing which part fixes which problem
5. **Check it**: verify the AI code against something known (base R result, row
   counts, a hand-drawn expectation)
6. Reference solution: instructor-verified code in a collapsible `<details>` block
7. **Agent extension (Track B)** (left out of 04 to 06 after the 90-minute cut)
8. Key points

## 5. Episode 01: AI and ethics (content outline)

- How LLMs produce text: next-token prediction, and why they hallucinate (invented
  functions, wrong argument names, made-up column names)
- Bias and representativeness: fluent is not the same as correct
- **Data sovereignty and privacy:** anything pasted into a web AI leaves NZ. Do not
  paste Māori data (Te Mana Raraunga, CARE principles), health/personal data,
  ethics-restricted data or commercial data. Penguins is used because it is safe.
- Research integrity: authorship, disclosure, reproducibility (record prompts, pin
  versions). Royal Society Te Apārangi *Guidelines for the best-practice use of GenAI
  in research* (2025).
- Licensing and IP of generated code; citing tools
- Environmental cost; when *not* to use AI (learning fundamentals, sensitive data)
- Exercise: draft an AI-use disclosure statement (reused in the optional episode 08)

## 6. Episode 02: data rules and guidelines for AI use (content outline)

Sources (the only external references to cite):

- Te Mana Raraunga – Māori Data Sovereignty Network, *Principles of Māori Data
  Sovereignty* (2018): https://www.temanararaunga.maori.nz/
- CARE Principles for Indigenous Data Governance (GIDA, 2019): https://www.gida-global.org/care
- Te Nohonga Kaitiaki: Guidelines for genomic research with Māori (Hudson et al., 2016)
- Privacy Act 2020 and Health Information Privacy Code 2020 (privacy.org.nz)

Teach:

- What data may and may not go into an AI tool. Anything pasted into a web AI leaves
  your control and usually leaves Aotearoa New Zealand.
- Māori data sovereignty: whakapapa and genetic data are taonga. They never go into
  a web AI tool, even Wednesday's exemplar data, unless the data's kaitiaki
  explicitly agree. Penguins are used because they are open data with no people in
  them.
- Health and genetic data; privacy (Privacy Act 2020, HIPC 2020).
- Describing data without sharing it: column names, types and `glimpse()` of a
  safe or made-up stand-in, not real rows.
- Disclosure: record and declare AI use.
- Track B (optional): you are responsible for everything an agent does; supervise
  it, keep the project folder to shareable data, give it a rules file.
- Exercise: "Is this allowed?" scenario cards on situations interns could face:
  - pasting Wednesday's exemplar whakapapa / disease-risk data into a web AI
  - a supervisor's health dataset
  - pasting an error message that contains real records
  - an AI-generated "fact" about a population group

## 7. Episode 07: statistics (content outline)

The point: AI makes it trivial to produce statistical output you cannot interpret.

- **Simpson's paradox in penguins.** Across all species, bill depth vs bill length
  has a *negative* slope. Within each species it is *positive*. A weak prompt gives a
  confident, wrong conclusion; the better prompt asks about grouping and confounders.
- **Bridge to Wednesday's workshop.** Grouping, population structure and relatedness are
  confounders in disease-risk prediction too: pooling across groups can reverse a
  trend. Present it as the same statistical trap, never as an analogy between
  penguin species and people, iwi, ethnicity or whakapapa.
- Message: if you can't explain it, you can't put it in the report. The optional
  report's Limitations section must say so.

## 8. Repo layout (proposed)

```
ml103_r/
├── README.md                 # ML103: AI-Assisted Coding with R
├── PLAN.md
├── LICENSE.md                # CC-BY 4.0 (prose) + MIT (code)
├── setup.md                  # R; local / Posit Cloud / server; AI tools
├── episodes/                 # episodes 00–03 and 10
│   ├── 00-welcome.md
│   ├── 01-ai-and-ethics.md
│   ├── 02-rules-of-the-road.md
│   ├── 03-prompt-anatomy.md
│   └── 10-verify-wrap-up.md
├── r/
│   ├── 04-explore.md … 07-statistics.md, 08-report.md (optional extra)
│   ├── checkpoints/          # catch-up files per episode
│   └── solutions/penguins_report.qmd
├── prompts/                  # copy-paste prompt library (weak + better)
├── extras/
│   ├── agent-track.md        # deeper Track B material
│   ├── AGENTS.md             # example project rules for agents
│   └── CLAUDE.md
└── instructors/              # timing, known AI failure modes, demo script
```

Reference report sections: Introduction and data source; Data cleaning; Summary
tables by species/island/sex; Figures; Simple comparison (with the Simpson's paradox
caveat); Limitations; **AI-use statement**; `sessionInfo()`.

## 9. Known pitfalls to design around

- **Two penguins datasets.** R ≥ 4.5 ships `datasets::penguins` with short names
  (`bill_len`, `flipper_len`, `body_mass`). The `palmerpenguins` package uses
  `bill_length_mm` etc. Use `palmerpenguins` as the canonical dataset. One "check it"
  exercise uses the mismatch to show an AI confidently using the wrong column names.
- AI output is non-deterministic, so never script exact outputs. Teach failure patterns.
- AIs mix base R and tidyverse and use superseded functions (`gather`/`spread`,
  `size=` vs `linewidth=`, `%>%` vs `|>`). Specify the style in the prompt.
- Copy/paste damage from web UIs (smart quotes, truncated code).
- Google AI Mode answers are search-grounded and short. Long code may need "give the
  complete code in one block". Check signed-out availability before each run.
- Learners skipping "check it". Make verification visible in every episode.

## 10. Decisions

- 2026-10-20: Standalone Markdown notes, usable anywhere.
- 2026-10-20: Name "ML103", subtitle "AI-Assisted Coding with R".
- 2026-10-20: Tracks A and B run together.
- 2026-10-20: Scope is wrangle → plot → report, plus basic stats framed as "code you
  can write but don't understand".
- 2026-10-20: Licence CC-BY 4.0 (prose) + MIT (code).
- 2026-10-20: Track A tool is Google Search AI Mode (available in NZ).
- 2026-11-30: Cut to 90 minutes with no break. Slurm episode (09) and `slurm/` removed.
  Episode 08 (Quarto report) kept as an optional extra. Episodes not renumbered.
- 2026-11-30: Audience changed to interns, as the third session of the day after the
  9.30 Māori data science lecture and the 10.15 disease-risk R workshop. Episode 02
  changed from REANNZ system policies to data rules and guidelines for AI use (Māori
  data sovereignty, health and genetic data, privacy, describing data without
  sharing it, disclosure). Track A is the in-class track; Track B becomes an optional
  extra. Timing: 00 cut to 5 min (setup check only), 07 raised to 10 min. All
  Mahuika, Slurm, HPC and REANNZ-system policy content removed; REANNZ kept only as
  course provider.
- 2026-11-30: Morning sessions moved to the previous day (Wednesday); ML103 runs
  Thursday morning.
- Defaults (not objected to): `palmerpenguins` canonical; Quarto `.qmd` → HTML.

## 11. Open questions

None at present.
