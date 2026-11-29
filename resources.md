# Resources and References

This page collects the books, guides, datasets, policies and documentation that the ML103 workshop draws on. Use it after the session to keep learning R, to check the data rules before you put anything into an AI tool, or to cite the workshop and its data.

Each entry gives the title, the authors or publisher and the year where known, and a line on why it helps with this workshop.

## Learning R and the tidyverse

> [!TIP]
> **Main next step after the workshop:** [R for Data Science (2e)](https://r4ds.hadley.nz/). Start here if you want to build on what you learned. It covers the same tidyverse tools you used in the workshop, with more depth and exercises.

- [R for Data Science (2e)](https://r4ds.hadley.nz/). Hadley Wickham, Mine Çetinkaya-Rundel and Garrett Grolemund. O'Reilly, 2023. The free online book for the tidyverse workflow. These chapters match the workshop:
  - [Data transformation](https://r4ds.hadley.nz/data-transform.html): filtering, selecting, summarising and grouping, as in the `dplyr` steps of the analysis.
  - [Data visualisation](https://r4ds.hadley.nz/data-visualize.html): the grammar of graphics behind the `ggplot2` plots.
  - [Quarto](https://r4ds.hadley.nz/quarto.html): writing reproducible reports, as in the penguins report.
  - [Workflow: getting help](https://r4ds.hadley.nz/workflow-help.html): how to ask for help and write a good reprex when an AI answer does not run.
- [Introduction to R](https://genomicsaotearoa.github.io/Introduction-to-R/). Genomics Aotearoa. A free introductory course on base R. Work through it to build on the R you used today.
- [tidyverse style guide](https://style.tidyverse.org/). The naming, spacing and pipe conventions used in the workshop code.
- [ggplot2 documentation](https://ggplot2.tidyverse.org/). Reference for every plotting function and argument, with examples you can run.
- [dplyr documentation](https://dplyr.tidyverse.org/). Reference for the data verbs such as `filter()`, `mutate()` and `summarise()`.
- [Posit cheatsheets](https://posit.co/resources/cheatsheets/). One-page PDF references for the tidyverse and other Posit tools. Keep the `dplyr` and `ggplot2` sheets next to your keyboard.

## Reporting with Quarto

Quarto renders a single source file into HTML, PDF or Word documents, and runs R code inside it. The workshop uses it for the penguins report.

- [Get started with Quarto](https://quarto.org/docs/get-started/). Installation and your first document. Follow it if Quarto is not already installed.
- [Quarto: R computations](https://quarto.org/docs/computations/r.html). How code cells, chunk options and figure sizes work for R.
- [R Markdown](https://rmarkdown.rstudio.com/). The earlier R reporting format that Quarto replaces. Use it only if you need to maintain an existing `.Rmd` file.

## The data

The workshop uses the Palmer Archipelago penguin data, collected by Kristen Gorman and colleagues at Palmer Station, Antarctica.

- [palmerpenguins package](https://allisonhorst.github.io/palmerpenguins/). Allison Horst, Alison Hill and Kristen Gorman. The R package that provides `penguins`. Use its documentation to check what each column means.
- Horst AM, Hill AP, Gorman KB (2020). *palmerpenguins: Palmer Archipelago (Antarctica) penguin data*. R package. [doi:10.5281/zenodo.3960218](https://doi.org/10.5281/zenodo.3960218). Cite this when you use the dataset.
- Gorman KB, Williams TD, Fraser WR (2014). Ecological sexual dimorphism and environmental variability within a community of Antarctic penguins (genus *Pygoscelis*). *PLoS ONE* 9(3): e90081. [doi:10.1371/journal.pone.0090081](https://doi.org/10.1371/journal.pone.0090081). The original study that the data come from.

> [!NOTE]
> R 4.5.0 and later include a smaller `penguins` dataset in the base `datasets` package, with different column names such as `bill_len` and `body_mass`. The workshop uses `palmerpenguins::penguins`. Check which one you have loaded with `head(penguins)`.

## Using AI for coding and research

### Carpentries lessons on AI

Three Carpentries lessons shaped parts of this workshop. All are CC BY 4.0.

- [Learning to Code with AI Chatbots](https://carpentries-incubator.github.io/coding-with-llms-novice/). The Carpentries Incubator, 2026 (pre-alpha). A novice R lesson on prompting a chatbot for code and checking what it returns. Good next step for prompting patterns, predicting output before you run code, review-only prompts, and avoiding the illusion of competence. Ideas adapted in episodes 01, 03 and 05 to 10.
- [Trustworthy AI: Validity, Fairness, Explainability, and Uncertainty Assessments](https://carpentries-incubator.github.io/fair-explainable-ml/). The Carpentries Incubator, 2023 (alpha). An intermediate Python lesson on whether a machine learning model is valid, fair, explainable and honest about uncertainty. Read episodes 1, 2, 6 and 8 for bias, subgroup evaluation, uncertainty and documentation. Ideas adapted in episodes 01, 07 and 08.
- [GenAI in Workshops: Instructor Training Bonus Module](https://carpentries.github.io/instructor-training-genai/). The Carpentries, 2026. For instructors: how chatbots change practice, feedback and cognitive load in workshops, and how to teach with AI in the room. Ideas adapted in episode 00 and the instructor notes.

### AI tools used in the workshop

- [Claude Code documentation](https://docs.claude.com/en/docs/claude-code/overview). Anthropic. Setup, commands and permissions for Claude Code, the terminal agent used in the optional Track B.
- [Google Search](https://www.google.com/). The Track A tool. Open a private window, select **AI Mode**, and paste your prompt.
- [Duck.ai](https://duck.ai). A backup chat tool for Track A if AI Mode is not available in your region.

## Data rules, data sovereignty and research integrity

These are the sources behind [episode 02](episodes/02-rules-of-the-road.md). Read them before you put any data that is not open, like the penguins, into an AI tool.

Readings from this morning's sessions: <!-- add links from the presenters -->

### Māori data sovereignty

<!-- REVIEW: check with the morning presenters -->
Whakapapa and genetic data are taonga. They never go into a web AI tool, including the exemplar data from this morning's disease-risk workshop, unless the data's kaitiaki explicitly agree. These sources explain why, and how Māori and Indigenous data should be governed.

- [Te Mana Raraunga](https://www.temanararaunga.maori.nz/). Te Mana Raraunga – Māori Data Sovereignty Network. *Principles of Māori Data Sovereignty*, 2018. Principles for the governance of Māori data. Read them before you work with data about whānau, hapū, iwi or Māori communities.
- [CARE Principles for Indigenous Data Governance](https://www.gida-global.org/care). Global Indigenous Data Alliance, 2019. Collective benefit, authority to control, responsibility and ethics. Read them alongside Te Mana Raraunga when you work with Indigenous data.
- Carroll SR et al. (2020). The CARE Principles for Indigenous Data Governance. *Data Science Journal* 19: 43. [doi:10.5334/dsj-2020-043](https://doi.org/10.5334/dsj-2020-043). The journal article that sets out the CARE Principles in full.
- Hudson M et al. (2016). *Te Nohonga Kaitiaki: Guidelines for genomic research with Māori*. Guidance on consent, kaitiakitanga and benefit sharing when research uses Māori genetic data. Read it before you work with genomic or whakapapa data.

### Privacy and health information

- [Privacy Act 2020](https://www.privacy.org.nz/). Office of the Privacy Commissioner. The New Zealand law on collecting, using, storing and sharing personal information. Pasting someone's details into an AI tool can count as disclosing them.
- [Health Information Privacy Code 2020](https://www.privacy.org.nz/). Office of the Privacy Commissioner. The rules for health information, which apply in place of the general privacy principles. Check it before you use a supervisor's health dataset with any tool.

### Research integrity

- [Guidelines for the best practice use of GenAI in research](https://www.royalsociety.org.nz/assets/Guidelines-for-the-best-practice-use-of-GenAI-in-research_Royal-Society-Te-Aparangi_June-2025_English-.pdf). Royal Society Te Apārangi, 2025. New Zealand guidance on the best practice use of generative AI in research. Read it before you use an AI tool on your internship project.

## Workshop materials

- [Source repository](https://github.com/MattBixley/ml103_r). The R code, episodes and instructor notes for ML103. Open an issue there if you find an error.
- [Licence](LICENSE.md). The written content is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0). The code is licensed under the MIT Licence. The `palmerpenguins` data is released under CC0 1.0 and is not covered by either licence.

### How to cite this workshop

Use this citation if you reuse or adapt the workshop material:

```text
Bixley M (2026) ML103: AI-Assisted Coding with R. REANNZ. https://mattbixley.github.io/ml103_r/
```

Cite the `palmerpenguins` package and data as well, using the entries in [The data](#the-data).
