# 00. Welcome and Setup

**Time:** 10 min · **Track A** (web AI) and **Track B** (agents)

**Questions**
- What will you build in this workshop?
- Which AI tool do you use, and how do you set up your project?

**Objectives**
- Create the `ml103-penguins` RStudio Project and install the two packages you need.
- Open your AI tool and confirm it answers a test question.
- Know the 90-minute schedule and what you can do afterwards.

## What you will build

In this workshop, you use a generative AI assistant to write a complete, reproducible analysis of the penguins dataset. You load and clean the data, make plots and check a statistical result. After the workshop, an optional extra shows you how to assemble the work into a Quarto report.

The goal is not to let the AI do the work for you. The goal is to judge what it produces, check it, and say how you used it.

Use the AI as a tutor or navigator, not an autopilot: ask it to explain, and you decide where the code goes. If an answer uses functions you have not met, add "I am new to R" to your prompt and ask again for the simplest version (adapted from [GenAI in Workshops: Instructor Training Bonus Module](https://carpentries.github.io/instructor-training-genai/expertise.html)).

## Two tracks, one room

You work in one of two tracks. Both tracks run the same episodes at the same time.

| | Track A: web AI | Track B: agents |
|---|---|---|
| Tool | Google Search AI Mode, signed out | Claude Code, in the RStudio Terminal |
| What you do | Copy code from the AI, paste it into RStudio, run it, check it | Approve each action while the agent reads your project and runs R |
| What the AI sees | Only what you paste | Every file in the project folder |

Most episodes have an **Agent extension** callout for Track B. In the R episodes, only 07 and the optional extra 08 have one; 04 to 06 leave it out.

> [!TIP]
> Test Google AI Mode in a private window before the session starts. Private windows are signed out, so your answers are not linked to your account. If AI Mode does not answer, use Duck.ai (https://duck.ai), then a logged-out ChatGPT (https://chatgpt.com).

## The 90-minute schedule

The workshop runs for 90 minutes, with no break.

| Episode | Topic | Minutes | Starts at minute |
|---|---|---|---|
| 00 | Welcome and setup | 10 | 0 |
| 01 | How LLMs work and AI ethics | 20 | 10 |
| 02 | Rules of the road | 15 | 30 |
| 03 | Anatomy of a good prompt | 10 | 45 |
| 04 | Load and explore penguins | 5 | 55 |
| 05 | Wrangle with dplyr | 10 | 60 |
| 06 | Visualise with ggplot2 | 10 | 70 |
| 07 | Statistics: code you can run but do not understand | 5 | 80 |
| 10 | Verify and wrap-up | 5 | 85 |

Episode 08, [Assemble the Quarto report and AI-use statement](../r/08-report.md), is an optional extra. Work through it after the workshop, or at your own pace.

## Set up your project

**1. Create the RStudio Project**

1. Open RStudio.
2. Choose **File** > **New Project** > **New Directory** > **New Project**.
3. Type `ml103-penguins` in the **Directory name** box.
4. Choose where to save the folder, then select **Create Project**.

RStudio opens the project. The Files pane shows `ml103-penguins.Rproj`.

**2. Install the packages**

In the Console, run:

```r
install.packages(c("tidyverse", "palmerpenguins"))
```

Installing the tidyverse can take several minutes. Wait for the `>` prompt to return before you continue.

**3. Run the quick check**

```r
library(palmerpenguins)
head(penguins)
```

You see a table of six rows and eight columns. The first row has the species `Adelie` and the island `Torgersen`.

If you see `there is no package called 'palmerpenguins'`, run the `install.packages()` line again and read any red errors in the Console. If your R version is older than 4.3, follow [setup.md](../setup.md) to update R.

## Open your AI tool

### Track A: Google Search AI Mode

1. Open a private window and go to https://www.google.com.
2. Search for `what is ggplot2 in R`.
3. Select **AI Mode**, then ask: `Write R code that prints the first six rows of palmerpenguins::penguins.`

If AI Mode returns code, you are ready for Track A.

### Track B: Claude Code

1. In RStudio, open the **Terminal** tab next to the Console. The Terminal opens in your project folder.
2. Run `claude` and follow the sign-in prompts.
3. Ask: `What files are in this project?` Approve any action the agent asks you to take.

If the Terminal reports `claude: command not found`, follow the Claude Code section of [setup.md](../setup.md).

> [!WARNING]
> **Track B:** the project folder is the agent's workspace. Keep only data that you are allowed to share with an agent in that folder. [Episode 02](02-rules-of-the-road.md) explains why.

> [!TIP]
> **Agent extension (Track B)**
> Ask the agent to list the packages it can see in your project, then ask it to run `library(palmerpenguins)` and report the result. You approve each command before it runs.

## Key points

- You use the `ml103-penguins` project for every episode from 04 onwards.
- Track A uses Google Search AI Mode in a private window, with Duck.ai and a logged-out ChatGPT as backups.
- Track B uses Claude Code in the RStudio Terminal, and you approve each action.
- The workshop runs for 90 minutes with no break. Episode 08, the Quarto report, is an optional extra for afterwards.
