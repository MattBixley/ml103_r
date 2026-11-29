# 02. Rules of the Road: Data Rules and Guidelines for AI Use

**Time:** 15 min · **Track A** (web AI) and **Track B** (agents, optional)

**Questions**
- What data can you put into an AI tool, and what must stay out?
- Why do whakapapa and genetic data need special care?
- How can you get help with your code without sharing your data?

**Objectives**
- Sort data into "fine", "ask first" and "never" for a web AI tool.
- Explain in one sentence why whakapapa and genetic data are taonga.
- Describe a dataset to an AI with column names and types, not rows.
- Decide whether a scenario is safe, and say why.

## Where your text goes

When you type into a web AI tool, your text leaves your laptop. It goes to a company's servers, usually outside Aotearoa New Zealand, and you cannot take it back. The company may keep it, and may use it to train future models. Treat anything you paste as published to someone you have never met.

You are responsible for what you paste, even when the AI asked for it.

## Three lights for your data

| Light | Examples | What to do |
|---|---|---|
| Green: fine | Open data with no people in it, such as `palmerpenguins`. Code that contains no data. Column names and types from `glimpse()` on an empty data frame. Error messages that show no data values. | Paste it. |
| Amber: ask first | Your supervisor's or team's data, even if it looks harmless. Unpublished results. Code that hard-codes file paths, names or IDs. Anything covered by an agreement you have not read. | Ask your supervisor, and the data's kaitiaki where there is one, before it goes anywhere. Assume the answer is no until you hear yes. |
| Red: never | Identifiable health information. Genetic, genomic or whakapapa data, including the exemplar data from yesterday's disease-risk workshop. Data you hold under a data-sharing, ethics or consent agreement. Passwords, API keys and tokens. | Keep it out of every AI tool. Use synthetic data or describe the structure instead. |

This course uses penguins precisely because they are open data with no people in them.

## Māori data sovereignty

<!-- REVIEW: check with Wednesday's presenters -->
Whakapapa and genetic data are taonga. They connect people to their tūpuna and to living whānau who never agreed to take part, so they belong to collectives, not only to the person who gave a sample. Whakapapa and genetic data never go into a web AI tool, even the exemplar data from Wednesday's 10.15 disease-risk workshop, unless the data's kaitiaki explicitly agree.

<!-- REVIEW: check with Wednesday's presenters -->
Two frameworks set out how to care for this data:

- **Te Mana Raraunga**, the Māori Data Sovereignty Network, sets out [Principles of Māori Data Sovereignty](https://www.temanararaunga.maori.nz/) (2018). Māori data is subject to Māori governance, and Māori have rights over how it is collected, used and shared.
- **The [CARE Principles](https://www.gida-global.org/care)** for Indigenous Data Governance (Global Indigenous Data Alliance, 2019) are Collective benefit, Authority to control, Responsibility and Ethics. They sit alongside the FAIR principles, which cover how findable and reusable data is.

For genomic research with Māori, *Te Nohonga Kaitiaki: Guidelines for genomic research with Māori* (Hudson et al., 2016) is the place to start.

Think back to yesterday's lecture on Māori data science. What did it say was in scope and out of scope? How would pasting a dataset into a chatbot fit with Authority to control?

## Health and personal information

The Privacy Act 2020 controls how personal information is collected, used, stored and sent overseas. The Health Information Privacy Code 2020 sets stricter rules for health information. Both are explained at [privacy.org.nz](https://www.privacy.org.nz/).

A web AI tool sends your text overseas. That is a disclosure of the information, and people did not agree to it when they gave their data to a clinic or a study. Removing names is not enough: age, postcode and diagnosis together can identify a person.

## Describe, don't share

An AI needs to know the shape of your data to write good code. It does not need the rows. Give it the column names and types from an empty copy of the data:

```r
glimpse(my_data[0, ])
```

`[0, ]` keeps every column and drops every row, so `glimpse()` prints names and types but no values. Read the output before you paste it. Column names can reveal sensitive things too, and `str()` prints factor levels, which may be iwi, hapū or clinic names.

If you need example rows, make them up. Build a small synthetic data frame with the same columns and invented values, and share that. Episode 03 uses `glimpse()` output in every prompt.

> [!TIP]
> **Agent extension (Track B, optional)**
> An agent such as Claude Code can read every file in the folder you start it in, and sends what it reads to the model provider. Keep sensitive data out of any folder where you run an agent. Start the agent in a project folder that holds only code and open or synthetic data.

## Is this safe?

Decide each scenario before you open its answer.

> [!NOTE]
> **Instructor note:** if you are short of time, use cards 1, 3 and 4 as the core set. Cards 2, 5 and 6 can be read after the session.

### Card 1: the exemplar whakapapa data

Your disease-risk code from Wednesday's 10.15 workshop gives an error. You paste the script and the exemplar whakapapa data into Google AI Mode and ask it to fix the code.

<details>
<summary>Answer</summary>

**Not safe.** Whakapapa data is taonga, even when it is exemplar data for teaching. It needs the explicit agreement of its kaitiaki before it goes anywhere. Paste the code and the error message only, or the `glimpse()` output from an empty copy. Ask the workshop presenters whether the exemplar data may be shared at all.

</details>

### Card 2: the supervisor's spreadsheet

Your supervisor sends you a spreadsheet of patient ages, postcodes and diagnoses and asks for some summary plots. You want AI help with the ggplot2 code.

<details>
<summary>Answer</summary>

**Not safe to paste.** This is health information under the Health Information Privacy Code 2020, and age, postcode and diagnosis together can identify people. Describe the columns and types, practise the plot on penguins or synthetic data, then run the finished code on the real data yourself. Check with your supervisor what the data agreement allows.

</details>

### Card 3: the error message

Your code fails and R prints an error that includes three real rows of the data. You copy the whole Console output into the AI.

<details>
<summary>Answer</summary>

**Not safe as written.** Error messages and warnings often print real values. Read the output first and replace any data values with placeholders, such as `<value>`, or reproduce the error on synthetic data. The error text and the line of code are usually all the AI needs.

</details>

### Card 4: the confident fact

You ask an AI why a disease is more common in one population group. It gives a confident answer with a percentage and a reference, and you want to put it in your internship report.

<details>
<summary>Answer</summary>

**Not safe to use unchecked.** AI tools often invent statistics and references, and claims about population groups can reinforce harmful stereotypes. Find the original source yourself and check that it says what the AI claims. Differences between groups are often driven by access to care, deprivation and other confounders, not by the group itself. Ask your supervisor before you write anything about a population group.

</details>

### Card 5: the synthetic copy

You make a data frame with the same column names as your supervisor's data, fill it with invented values from `sample()` and `rnorm()`, and paste it into the AI to get help with a join.

<details>
<summary>Answer</summary>

**Safe.** This is the right approach. Check that no real values slipped in, such as real IDs or rare category labels copied across. Run the AI's code on the synthetic data first, then on the real data on your own laptop.

</details>

### Card 6: the online tool

The AI suggests you upload your data to a free website that converts files or makes plots automatically.

<details>
<summary>Answer</summary>

**Not safe.** Uploading the data to an unknown website is the same disclosure as pasting it into the AI, often with even less control over where it goes. Do the conversion in R on your own laptop. Ask the AI for the R code instead of the website.

</details>

## Key points

- Anything you paste into a web AI tool leaves your laptop, usually leaves New Zealand, and cannot be taken back.
- Green: open data, code and column names. Amber: ask first. Red: health, genetic, whakapapa and agreement-bound data, and credentials.
- Whakapapa and genetic data are taonga. They stay out of AI tools unless the data's kaitiaki explicitly agree.
- Describe, don't share: give the AI `glimpse(my_data[0, ])` output or synthetic data, not real rows.
- Check AI claims about people and populations against original sources before you use them.
