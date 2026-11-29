# Instructor Notes

These notes support the instructor running ML103 in a room on Thursday morning. The learners are interns, some of whom used R for the first time at Wednesday's 10.15 disease-risk workshop. Everyone works on Track A (a free web AI tool); Track B (Claude Code agents) is an optional extra for anyone who already has access. Learner content lives in [episodes/](../episodes/) and [r/](../r/). Read [timing.md](timing.md) and [ai-failure-modes.md](ai-failure-modes.md) before the session, and keep [demo-script.md](demo-script.md) open while you teach.

| File | Use it for |
|---|---|
| [timing.md](timing.md) | The minute-by-minute plan, and what to cut when you run late |
| [ai-failure-modes.md](ai-failure-modes.md) | Common AI mistakes with this workshop, and how to turn each into a teaching moment |
| [demo-script.md](demo-script.md) | Live-coding demo for episodes 03 to 07 (plus the optional episode 08), and how to support optional Track B learners |

## Pre-Workshop Checklist

Complete these steps the day before, and again on Thursday morning if the room or network has changed.

- [ ] **Test Google Search AI Mode signed out.** Open a private window, sign out of any Google account, and connect from an NZ network. Run the better prompt from episode 04 and the Prompt 2 block from episode 05. Check that each returns code in a single block. If AI Mode cuts code short or gives no code, prepare the fallback in [ai-failure-modes.md](ai-failure-modes.md#truncated-code-in-ai-mode).
- [ ] **Check the backups.** Confirm that Duck.ai and logged-out ChatGPT both load and answer a simple question for Track A learners who cannot use AI Mode.
- [ ] **Coordinate with Wednesday's presenters.** Contact Prof Phillip Wilcox and Alastair Lamont before Wednesday. Confirm which R version and packages Wednesday's 10.15 workshop installs on the interns' laptops, so episode 00 is a quick check rather than an install. Ask them to review the Māori data content marked `REVIEW` in the episodes and instructor notes (search with `grep -rn "REVIEW" episodes r instructors extras`), and make the changes they ask for.
- [ ] **Check R and the packages.** Run these commands in an R session on a laptop set up the same way as the interns':

  ```r
  R.version.string
  packageVersion("palmerpenguins")
  packageVersion("tidyverse")
  ```

  R must report 4.3.0 or later. Install any missing package with `install.packages(c("tidyverse", "palmerpenguins"))`. If the 10.15 workshop did not install `palmerpenguins`, ask the interns to install it in episode 00, and allow for it in the timing. Quarto is needed only for the optional episode 08: run `quarto --version` in a terminal if you plan to show it.

- [ ] **Track B (optional).** If any learner has Claude Code access and wants to try the agent extension, check that they have read [episodes/02-rules-of-the-road.md](../episodes/02-rules-of-the-road.md). Nobody needs a Claude account for the session.
- [ ] **Check the catch-up checkpoints.** In a fresh R session for each file, run `r/checkpoints/after-04.R`, `after-05.R`, `after-06.R`, `after-07.R` and `after-08.qmd` (for the optional episode 08). Each file must run without help. Learners rely on them to catch up.
- [ ] **Print or share the references.** Make the schedule in [timing.md](timing.md) and the failure list in [ai-failure-modes.md](ai-failure-modes.md) available to you on paper or on a second screen.

## Helpers

Helpers support learners at their desks. These habits are adapted from [GenAI in Workshops: Instructor Training Bonus Module](https://carpentries.github.io/instructor-training-genai/feedback.html).

- At the start, check that each laptop still runs R from the 10.15 session: RStudio opens, the packages load and `head(penguins)` prints.
- Ask what the learner tried before they asked the AI.
- If a learner's AI answer differs from the one on the projector, compare the two aloud. AI output varies, so a different answer is not a wrong answer.
- Watch for signs of pasted code the learner has not read: functions not yet taught, heavy comments on every line, or a learner who cannot explain a line.
- Note the common AI mistakes you see, and pass them to the instructor to share with the room.
