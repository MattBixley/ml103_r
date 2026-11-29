# 00. Welcome and Setup

**Time:** 5 min · **Track A** (web AI) and **Track B** (agents, optional)

**Questions**
- How does this session build on the R you used yesterday?
- Is your laptop ready, and which AI tool do you use?

**Objectives**
- Open the `ml103-penguins` RStudio Project and load the two packages you need.
- Open your AI tool and confirm it answers a test question.
- Know the 90-minute schedule and what you can do afterwards.

## Where this session fits

ML103 follows on from Wednesday's two sessions. Yesterday's lecture asked what Māori data science covers and what is in or out of scope. In Wednesday's 10.15 workshop you used R to calculate disease risk from exemplar data sets. This session adds one more skill on top of that R: using a generative AI assistant to help you write code, and checking what it gives you.

## What you will build

In this session, you use a generative AI assistant to write a complete, reproducible analysis of the penguins dataset. You load and clean the data, make plots and check a statistical result. After the session, an optional extra shows you how to assemble the work into a Quarto report.

The penguins data is open, and it describes animals, not people. That is why you use it here instead of yesterday's disease-risk data. [Episode 02](02-rules-of-the-road.md) explains which data may go into an AI tool.

The goal is not to let the AI do the work for you. The goal is to judge what it produces, check it, and say how you used it.

Use the AI as a tutor or navigator, not an autopilot: ask it to explain, and you decide where the code goes. If an answer uses functions you have not met, add "I am new to R" to your prompt and ask again for the simplest version (adapted from [GenAI in Workshops: Instructor Training Bonus Module](https://carpentries.github.io/instructor-training-genai/expertise.html)).

## Your AI tool

Everyone works in **Track A** during the session. **Track B** is an optional extra for anyone who already has access to an AI agent.

| | Track A: web AI (everyone) | Track B: agents (optional) |
|---|---|---|
| Tool | Google Search AI Mode, signed out | Claude Code, in the RStudio Terminal |
| What you do | Copy code from the AI, paste it into RStudio, run it, check it | Approve each action while the agent reads your project and runs R |
| What the AI sees | Only what you paste | Every file in the project folder |

Some episodes end with an optional **Agent extension** callout for Track B. You do not need an agent, or a Claude account, to complete the session.

> [!TIP]
> Test Google AI Mode in a private window before the session starts. Private windows are signed out, so your answers are not linked to your account. If AI Mode does not answer, use Duck.ai (https://duck.ai), then a logged-out ChatGPT (https://chatgpt.com).

## The 90-minute schedule

The session runs for 90 minutes, with no break.

| Episode | Topic | Minutes | Starts at minute |
|---|---|---|---|
| 00 | Welcome and setup | 5 | 0 |
| 01 | How LLMs work and AI ethics | 20 | 5 |
| 02 | Rules of the Road: Data Rules and Guidelines for AI Use | 15 | 25 |
| 03 | Anatomy of a good prompt | 10 | 40 |
| 04 | Load and explore penguins | 5 | 50 |
| 05 | Wrangle with dplyr | 10 | 55 |
| 06 | Visualise with ggplot2 | 10 | 65 |
| 07 | Statistics: code you can run but do not understand | 10 | 75 |
| 10 | Verify and wrap-up | 5 | 85 |

Episode 08, [Assemble the Quarto report and AI-use statement](../r/08-report.md), is an optional extra. Work through it after the session, or at your own pace.

## Quick check: your laptop

You installed R and RStudio on your laptop for Wednesday's 10.15 workshop. They should still work, but check: this takes two minutes. If R or RStudio is not installed, or your R version is older than 4.3, follow [setup.md](../setup.md) and ask a helper.

**1. Create the RStudio Project**

1. Open RStudio, as you did yesterday.
2. Choose **File** > **New Project** > **New Directory** > **New Project**.
3. Type `ml103-penguins` in the **Directory name** box.
4. Choose where to save the folder, then select **Create Project**.

RStudio opens the project. The Files pane shows `ml103-penguins.Rproj`.

**2. Load the packages**

In the Console, run:

```r
library(tidyverse)
library(palmerpenguins)
head(penguins)
```

You see a table of six rows and eight columns. The first row has the species `Adelie` and the island `Torgersen`.

If you see `there is no package called 'tidyverse'` or `there is no package called 'palmerpenguins'`, install the missing package, then run the three lines again:

```r
install.packages(c("tidyverse", "palmerpenguins"))
```

Installing the tidyverse can take several minutes. Wait for the `>` prompt to return before you continue.

## Open your AI tool

### Track A: Google Search AI Mode

1. Open a private window and go to https://www.google.com.
2. Search for `what is ggplot2 in R`.
3. Select **AI Mode**, then ask: `Write R code that prints the first six rows of palmerpenguins::penguins.`

If AI Mode returns code, you are ready.

### Track B: Claude Code (optional)

Skip this section unless you already have Claude Code installed and an account to sign in with.

1. In RStudio, open the **Terminal** tab next to the Console. The Terminal opens in your project folder.
2. Run `claude` and follow the sign-in prompts.
3. Ask: `What files are in this project?` Approve any action the agent asks you to take.

> [!WARNING]
> **Track B:** the project folder is the agent's workspace, so the agent can read every file in it. Keep yesterday's whakapapa and disease-risk files out of the folder. [Episode 02](02-rules-of-the-road.md) explains why.

> [!TIP]
> **Agent extension (Track B, optional)**
> Ask the agent to list the packages it can see in your project, then ask it to run `library(palmerpenguins)` and report the result. You approve each command before it runs.

## Key points

- This session adds AI-assisted coding, and checking the AI's output, to the R you used yesterday.
- You use the `ml103-penguins` project for every episode from 04 onwards.
- Everyone uses Track A: Google Search AI Mode in a private window, with Duck.ai and a logged-out ChatGPT as backups.
- Track B, Claude Code in the RStudio Terminal, is optional. If you use it, you approve each action.
- The session runs for 90 minutes with no break. Episode 08, the Quarto report, is an optional extra for afterwards.
