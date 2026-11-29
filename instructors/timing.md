# Timing Plan

The workshop runs for 90 minutes, with no break. The table counts elapsed time from the start. Adjust the clock times to suit your session.

| Elapsed | Episode | Minutes | Notes |
|---|---|---|---|
| 00:00 to 00:10 | [00 Welcome and setup](../episodes/00-welcome.md) | 10 | Check that every learner can open RStudio and run `library(tidyverse)`, `library(palmerpenguins)` and `head(penguins)` |
| 00:10 to 00:30 | [01 How LLMs work and AI ethics](../episodes/01-ai-and-ethics.md) | 20 | Discussion, then draft the disclosure statement |
| 00:30 to 00:45 | [02 Rules of the road](../episodes/02-rules-of-the-road.md) | 15 | Scenario cards. Track B learners lead the discussion |
| 00:45 to 00:55 | [03 Anatomy of a good prompt](../episodes/03-prompt-anatomy.md) | 10 | Live demo, see [demo-script.md](demo-script.md). Show the follow-up prompts on screen rather than running each one |
| 00:55 to 01:00 | [04 Load and explore penguins](../r/04-explore.md) | 5 | Include the `datasets::penguins` column-name check |
| 01:00 to 01:10 | [05 Wrangle with dplyr](../r/05-wrangle.md) | 10 | Keep the base R cross-check |
| 01:10 to 01:20 | [06 Visualise with ggplot2](../r/06-visualise.md) | 10 | Learners often lose time on palette and size arguments |
| 01:20 to 01:25 | [07 Statistics](../r/07-statistics.md) | 5 | Simpson's paradox: the pooled slope, then the per-species slopes |
| 01:25 to 01:30 | [10 Verify and wrap up](../episodes/10-verify-wrap-up.md) | 5 | Hand out the human checklist, point to [resources.md](../resources.md) and collect the sticky-note feedback |

[Episode 08, Assemble the Quarto report](../r/08-report.md), is an optional extra with no slot in the schedule. Point learners to it in episode 10 as the next step after the workshop. It reuses the disclosure statement from episode 01.

Episodes 04 to 07 share 30 minutes of hands-on R, so keep the episode 03 demo short and let learners start typing.

## Where to Cut When You Run Late

Cut in this order. Each cut saves time without removing the verification step, which the workshop depends on.

1. **Episode 02, scenario cards.** Use three of the eight cards, not all eight. Choose Card 1 (the overnight session), Card 2 (the patient records) and Card 4 (the SSH key).
2. **Episode 01, disclosure draft.** Ask learners to write it after the session. Show one example in class.
3. **Episode 03, follow-up prompts.** Show one follow-up prompt, not all three.
4. **Episode 06, plot styling.** Accept the first readable plot. Leave palette and label changes for later.

Do not cut the **Check it** steps in episodes 04, 05, 06 and 07. Learners who skip them produce analyses that are not reliable.

**Catch-up rule.** A learner who falls behind copies the checkpoint for the episode they missed from `r/checkpoints/` and carries on. Do not wait for them.

**Episode 10 is fixed.** Keep it to 5 minutes, even if the session runs late. Its checklist is short, so learners can finish it later.
