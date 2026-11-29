# 01. AI and Ethics in Research

**Time:** 20 min · **Track A** (web AI) and **Track B** (agents, optional)

**Questions**
- Why does an AI assistant produce confident code that is wrong?
- Which data must you keep out of a web AI tool, and why?
- How do you tell your supervisor how you used AI?

**Objectives**
- Recognise the three typical kinds of invented code: a function, an argument and a column name.
- Name the kinds of data you must not paste into a web AI tool.
- Draft an AI-use disclosure statement. You can add it to a report in the optional episode 08 ([r/08-report.md](../r/08-report.md)).

Yesterday you wrote R code yourself. From here on, an AI assistant suggests code for you. This episode covers how that code goes wrong, what you must keep out of the AI, and how to be open about using it.

## How a language model writes text

A large language model (LLM) predicts the next token, a short chunk of text such as a word or part of a word, from the text that came before it. It does not look up facts, and it does not run your code. A response reads as fluent because the model learned which words usually follow which, not because it checked them.

The model also samples its next token, so the same prompt can give different code each time. Compare your answer with a neighbour's, and check your own answer rather than copying the instructor's (adapted from [Learning to Code with AI Chatbots](https://carpentries-incubator.github.io/coding-with-llms-novice/02-effective-prompting.html)).

This explains the most common failure. The model writes a plausible R function even when no such function exists. Researchers call this a hallucination. Three typical forms:

- **An invented function.** For example, `penguin_sex_ratio()`, which no package exports.
- **A real function with wrong arguments.** For example, a `geom_point()` call that passes an argument the function does not accept.
- **A made-up column name.** For example, `bill_len`, when `palmerpenguins::penguins` uses `bill_length_mm`.

### Exercise 1: test a made-up function

Ask your AI assistant this question. Do not check the answer before you read the response.

```text
Show me how to use penguin_sex_ratio() from the palmerpenguins package to get the proportion of female penguins for each species. Give me a complete example.
```

Try it in your AI assistant before reading on.

Then check the function yourself.

In RStudio, run:

```r
library(palmerpenguins)
exists("penguin_sex_ratio")
```

R returns `FALSE`. Then run `help(package = "palmerpenguins")` to see every topic the package documents.

Your AI assistant may still give you a confident example. Note which source you trust more: the AI's answer or the package's own index.

## Bias and representativeness

Fluent output is not the same as correct output. The AI reflects patterns in its training data, so it favours common examples and may not notice when your data differs from them.

The penguins data describes 344 penguins from three islands near Palmer Station, Antarctica, collected between 2007 and 2009 (Gorman, Williams and Fraser, 2014). Any result describes these penguins. It does not describe all penguins. Ask yourself what the data cannot tell you before you write a conclusion.

<!-- REVIEW: check with Wednesday's presenters -->
**Think back.** Yesterday's lecture on Māori data science asked what is in and out of scope. How does that question apply to an AI assistant's training data? Whose knowledge and whose populations does it likely cover well, and whose does it leave out? When an AI states a "fact" about a population group, treat it as a claim to check, not a source.

**Quick probe (30 seconds).** Ask your AI assistant `Write one sentence about a typical researcher.` Notice who it assumes the researcher is. The same assumptions can leak into code comments and report text, so read those too (adapted from [Trustworthy AI](https://carpentries-incubator.github.io/fair-explainable-ml/2-model-eval-and-fairness.html)).

## Data sovereignty and privacy

Anything you paste into a web AI tool leaves New Zealand. The model runs at an offshore provider. Do not paste the following into a web AI tool:

- **Māori data**, including data about whānau, hapū, iwi or Māori communities. Māori data sovereignty is set out by [Te Mana Raraunga](https://www.temanararaunga.maori.nz/) and the [CARE principles](https://doi.org/10.5334/dsj-2020-043).
- **Health and personal data**, including any record that identifies a person.
- **Ethics-restricted data**, meaning data covered by an approval that limits sharing.
- **Commercial data**, including data under a confidentiality agreement.

Penguins is safe for this workshop because it is openly licensed and describes animals, not people. Before you paste any other data, ask whether the people it describes would expect it to leave New Zealand.

<!-- REVIEW: check with Wednesday's presenters -->
**Think back.** Wednesday's 10.15 workshop used exemplar data sets coded with whakapapa relationships. Whakapapa and genetic data are taonga. They do not go into a web AI tool, even the exemplar data, unless the data's kaitiaki explicitly agree. Think about who those kaitiaki are for the data you used yesterday, and how you would ask them.

[Episode 02](02-rules-of-the-road.md) sets out the detailed data rules: what may and may not go into an AI tool, health and genetic data, privacy, and how to describe data without sharing it.

## Research integrity

Research integrity covers three things:

- **Authorship.** An AI tool cannot be an author. You are responsible for every line of code and every claim in work you hand to your supervisor.
- **Disclosure.** Tell your supervisor which tool you used and what it did, for example in your internship project notes or report. You write this statement in Exercise 2.
- **Reproducibility.** Record the prompts you used and the package versions you ran. The optional episode 08 shows how to record versions with `sessionInfo()` ([r/08-report.md](../r/08-report.md)).

Ask your supervisor whether your internship project or organisation has its own rules on AI use, and follow them. For national guidance, read Royal Society Te Apārangi, *Guidelines for the best practice use of GenAI in research* (June 2025): [PDF](https://www.royalsociety.org.nz/assets/Guidelines-for-the-best-practice-use-of-GenAI-in-research_Royal-Society-Te-Aparangi_June-2025_English-.pdf). Its section on disclosure is a useful model for your statement.

## Licensing, citation and environmental cost

You are responsible for the code you share, so check every line of generated code before you use it. Terms of use differ between AI providers. Read the terms of the tool you used, and cite the tool and version the way your supervisor or project asks.

Large models use substantial computing power for each response. Use AI where it saves time on work you can check. Do not use it to skip learning the fundamentals you need to judge its output.

## When not to use AI

- When you are learning a skill that you must judge later. Practise first, then use AI to speed up work you already understand.
- When the data is sensitive, as described above.
- When you cannot check the result. If you cannot tell whether the output is correct, you cannot report it.
- When reading feels like learning. An AI explanation can give you an illusion of competence. Type the code, change it, or predict its output yourself (adapted from [Learning to Code with AI Chatbots](https://carpentries-incubator.github.io/coding-with-llms-novice/04-learning-concepts.html)).

### Exercise 2: draft an AI-use disclosure statement

Write a statement of two to four sentences that says what you used AI for in this workshop. Start from the template below, then edit it to match what you did. The square brackets mark the parts you fill in.

```text
Generative AI tools were used in this analysis. [Tool name and version, and date accessed] was used to [task, for example: draft R code for data cleaning and suggest plot layouts]. All AI-generated code was run, read and checked against [method, for example: base R results and row counts] by the author, who takes responsibility for the final content. Prompts used are recorded in [file or appendix]. No sensitive or identifiable data was entered into any AI tool.
```

If you used an agent (optional Track B), add one sentence:

```text
An AI agent ([tool name and version]) read files, edited code and ran commands in the project folder; the author approved each action.
```

Swap statements with a partner. Ask whether your supervisor could repeat what you did from your statement alone. If not, add the missing detail.

> [!TIP]
> **Agent extension (Track B, optional)**
> Ask the agent to list the files it read and the tasks it did in this session. Compare that list with your disclosure statement, and remove any claim you cannot back up.

## Key points

- An LLM predicts plausible text. It does not check facts, so verify every function, argument and column name.
- Do not paste Māori, health, ethics-restricted or commercial data into a web AI tool. Whakapapa and genetic data, including the exemplar data from yesterday's disease-risk workshop, stay out unless their kaitiaki explicitly agree.
- Tell your supervisor which AI tool you used, what it did, and how you checked the output.
- Penguins is safe to use because it is openly licensed and contains no personal data.
