# Timing Plan

The workshop runs on Thursday morning for 90 minutes, with no break. The table counts elapsed time from the start. Adjust the clock times to suit your session.

| Elapsed | Episode | Minutes | Notes |
|---|---|---|---|
| 00:00 to 00:05 | [00 Welcome and quick check](../episodes/00-welcome.md) | 5 | R and RStudio are already installed from Wednesday's 10.15 workshop. Check that every learner can open RStudio, run `library(tidyverse)`, `library(palmerpenguins)` and `head(penguins)`, and open their web AI tool. Send anyone whose laptop is not ready to [setup.md](../setup.md) with a helper |
| 00:05 to 00:25 | [01 How LLMs work and AI ethics](../episodes/01-ai-and-ethics.md) | 20 | Discussion, then draft the disclosure statement |
| 00:25 to 00:40 | [02 Rules of the road: data rules and guidelines for AI use](../episodes/02-rules-of-the-road.md) | 15 | Data rules scenario cards. Link back to Wednesday's 9.30 lecture and the 10.15 workshop data |
| 00:40 to 00:50 | [03 Anatomy of a good prompt](../episodes/03-prompt-anatomy.md) | 10 | Live demo, see [demo-script.md](demo-script.md). Show the follow-up prompts on screen rather than running each one |
| 00:50 to 00:55 | [04 Load and explore penguins](../r/04-explore.md) | 5 | Include the `datasets::penguins` column-name check |
| 00:55 to 01:05 | [05 Wrangle with dplyr](../r/05-wrangle.md) | 10 | Keep the base R cross-check |
| 01:05 to 01:15 | [06 Visualise with ggplot2](../r/06-visualise.md) | 10 | Learners often lose time on palette and size arguments |
| 01:15 to 01:25 | [07 Statistics](../r/07-statistics.md) | 10 | Simpson's paradox: the pooled slope, then the per-species slopes. Then ask an AI for confounders without sharing data |
| 01:25 to 01:30 | [10 Verify and wrap up](../episodes/10-verify-wrap-up.md) | 5 | Hand out the human checklist, point to [resources.md](../resources.md) and collect the sticky-note feedback |

[Episode 08, Assemble the Quarto report](../r/08-report.md), is an optional extra with no slot in the schedule. Point learners to it in episode 10 as the next step after the workshop. It reuses the disclosure statement from episode 01.

Episodes 04 to 07 share 35 minutes of hands-on R, so keep the episode 03 demo short and let learners start typing. Some learners used R for the first time on Wednesday, so expect them to type slowly.

**Helpers at the start.** In the first 5 minutes, helpers walk the room and check that each laptop still runs R after Wednesday's workshop: RStudio opens, the packages load and `head(penguins)` prints. Overnight updates and flat batteries are the usual causes. Fix problems at the desk, so episode 00 does not run over.

## Where to Cut When You Run Late

Cut in this order. Each cut saves time without removing the verification step, which the workshop depends on.

1. **Episode 02, scenario cards.** Use the three core cards marked in episode 02, not the full set. Do not cut the episode itself: its data rules apply to every episode that follows.
2. **Episode 01, disclosure draft.** Ask learners to write it after the session. Show one example in class.
3. **Episode 03, follow-up prompts.** Show one follow-up prompt, not all three.
4. **Episode 06, plot styling.** Accept the first readable plot. Leave palette and label changes for later.

Do not cut the **Check it** steps in episodes 04, 05, 06 and 07. Learners who skip them produce analyses that are not reliable.

**Catch-up rule.** A learner who falls behind copies the checkpoint for the episode they missed from `r/checkpoints/` and carries on. Do not wait for them.

**Episode 10 is fixed.** Keep it to 5 minutes, even if the session runs late. Its checklist is short, so learners can finish it later.
