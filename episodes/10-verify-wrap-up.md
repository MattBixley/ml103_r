# 10. Verify and Wrap-Up

**Time:** 5 min · **Track A** (web AI) and **Track B** (agents, optional)

**Questions**
- How do you know that the AI's output is correct?
- How does today's work fit with Wednesday's, and what do you do next?

**Objectives**
- Work through the verification checklist for your analysis.
- Find the next resource for the skill you want to build.

## Two days in one line

On Wednesday you wrote R yourself to calculate disease risk. Today you wrote R with an AI assistant. The same checks apply to both: code you wrote, code a classmate wrote and code an AI wrote all need to run cleanly, give row counts you can explain, and use data you are allowed to use.

## Verification checklist

Before you submit or share your analysis, tick each item. If you cannot tick an item, go back and fix it.

- [ ] The code runs from a clean session. Use **Session** > **Restart R**, then run the script from the top.
- [ ] The row counts are what you expect. The raw data has 344 penguins, and every count after a filter or join matches what you can explain.
- [ ] Every column name exists in the data. Check with `names(penguins)`.
- [ ] You can explain what each line of code does, without reading the AI's explanation again.
- [ ] You can explain each part of the statistical output, including the assumptions it makes.
- [ ] You have an AI-use statement from [episode 01](01-ai-and-ethics.md) to go with your analysis. If you build the report in the optional [episode 08](../r/08-report.md), include the statement in it.
- [ ] You did not paste any sensitive data into an AI tool.
- [ ] You allocated your rigour: most of your checking effort went on filters, joins and statistics, and less on plot styling (adapted from [Learning to Code with AI Chatbots](https://carpentries-incubator.github.io/coding-with-llms-novice/06-validation.html)).

## Where next

<!-- REVIEW: check with Wednesday's presenters -->
- **Go back to yesterday's code.** Run this checklist on your disease-risk script from Wednesday's 10.15 workshop. If you ask an AI for help with it, describe the data by its column names and types, or a made-up example, as in [episode 03](03-prompt-anatomy.md). Never paste the whakapapa or disease-risk rows.
- **Bring it to your internship project.** Ask your supervisor what the project's rules on AI use are, and share your AI-use statement from [episode 01](01-ai-and-ethics.md) with them.
- **Write it up.** To turn today's analysis into a reproducible Quarto report, work through the optional [episode 08](../r/08-report.md).
- **Read more.** For books, documentation and courses, see [Resources and References](../resources.md).

To keep practising, ask your AI assistant for exercises rather than answers (adapted from [Learning to Code with AI Chatbots](https://carpentries-incubator.github.io/coding-with-llms-novice/04-learning-concepts.html)):

```text
Give me three short exercises on dplyr using the penguins data. Give hints only, no answers unless I say I give up.
```

## Give feedback

On a sticky note, write one thing the AI got wrong today and how you caught it. Give it to your instructor, along with what worked and what did not. If you are working through these notes on your own, open an issue at https://github.com/MattBixley/ml103_r/issues with the same note, plus which step took the longest. That feedback improves the next version (adapted from [GenAI in Workshops: Instructor Training Bonus Module](https://carpentries.github.io/instructor-training-genai/feedback.html)).

> [!TIP]
> **Agent extension (Track B, optional)**
> Ask the agent to run the verification checklist on your project. For each item, the agent reports pass or fail, with the command it ran and the output it saw. Read the evidence before you accept a pass.

## Key points

- Verify every analysis from a clean session, check the row counts and column names, and explain each line.
- Include the AI-use statement, and confirm that no sensitive data went into an AI tool.
- The checks you used today apply to all your R code, whether you wrote it yourself on Wednesday or an AI suggested it.
- You are ready to explain, check and report AI-assisted R code, and to show your supervisor how you verified it.
