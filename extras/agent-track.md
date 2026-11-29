# Agent Track: Going Further with Claude Code

This page is optional. It is for anyone with Claude Code access who wants to go
further after the workshop, whether or not you tried the Track B **Agent extension**
callouts in class. Nobody needs a Claude account for the workshop itself.
The examples use Claude Code and the `ml103-penguins/` project, but the habits apply
to any coding agent.

Official documentation:

- Claude Code overview: <https://docs.claude.com/en/docs/claude-code/overview>

Commands and keys change between versions. If something here does not match what
you see, the official docs win.

## 1. Run Claude Code Inside Your RStudio Project

Claude Code runs in a terminal and works on the folder you start it in. Starting it
from your RStudio Project keeps its view of files the same as yours.

1. Install Claude Code by following the
   [overview page](https://docs.claude.com/en/docs/claude-code/overview).
2. Open `ml103-penguins.Rproj` in RStudio.
3. Open a terminal tab: **Tools > Terminal > New Terminal**. RStudio starts it in the
   project folder.
4. Run `claude`. Sign in when it asks.

You now have RStudio's editor, console and Viewer on one side and the agent in the
Terminal tab. When the agent edits a file, RStudio reloads it, so you can read every
change in the editor you already know.

> [!WARNING]
> The agent reads files in this folder and sends their contents to an offshore
> provider. Keep only data you could publish in the project folder. Never point an
> agent at whakapapa, genetic or health data, including this morning's exemplar
> whakapapa and disease-risk data, unless the data's kaitiaki explicitly agree.
> The same applies to other personal data, ethics-restricted data or commercial
> data: ask your supervisor first, and work from column descriptions or synthetic
> data instead.
<!-- REVIEW: check with the morning presenters -->

## 2. Give the Project a Memory File

Each session starts with no memory of the last one. A project memory file fixes
that. Claude Code reads `CLAUDE.md` from the project folder at the start of every
session. Many other agents read `AGENTS.md` instead.

A practical pattern:

- Put the rules in `AGENTS.md`, so any agent can use them.
- Make `CLAUDE.md` short: one line, `@AGENTS.md`, which imports the rules, plus facts
  only Claude Code needs.

Examples for this workshop: [`AGENTS.md`](AGENTS.md) and [`CLAUDE.md`](CLAUDE.md).
Copy both into `ml103-penguins/` and edit them.

The `/init` command asks Claude Code to read the project and draft a `CLAUDE.md`.
Treat the draft as a starting point. Delete anything vague and add the rules that
matter to you: the code style, which files it may touch, and what to do before it
claims success. Keep the file short; every line uses up context in every session.
Run `/context` to see what the agent has loaded.

## 3. Approve Actions Yourself

By default Claude Code asks before it edits a file or runs a command. Read each
request before you approve it:

- **File edits:** read the diff. Does it change only what you asked for?
- **Commands:** do you know what the command does? `Rscript analysis.R` is
  harmless; `rm -rf figures/` is not.
- **Package installs:** would you install this package yourself?

You can pre-approve safe commands and block risky ones in `.claude/settings.json`
(see the permissions section of the official docs, or run `/permissions`). For
example, you might allow `Rscript analysis.R`, ask before `rm`, and deny reading
`~/.ssh/`.

> [!WARNING]
> Do not use `--dangerously-skip-permissions`, auto mode, or any other mode that
> approves commands for you. It hands an agent your account with no checks.

## 4. Plan First, Then Edit

For anything bigger than a one-line fix, ask for a plan before any edits. Claude
Code has a **plan mode** for this (press Shift+Tab to cycle modes). In plan mode the
agent reads files and proposes steps but changes nothing.

```text
Plan only, do not edit yet. I want analysis.R to save p_bill to figures/ as a
PNG file. List the files you would change, the code you would add,
and how you will check it worked.
```

Read the plan. Correct it if it is wrong ("use `ggsave()`, not `png()`") and only then
let it make the edits. Fixing a plan costs far less than unpicking a wrong edit.

## 5. Give Acceptance Criteria

An agent stops when it believes it has finished. Tell it what "finished" means in
terms it can check:

```text
Add a summary table of body mass by species and sex to penguins_report.qmd.

Done means:
- the table uses penguins_clean, not penguins
- it shows n, mean and sd, rounded to 1 decimal place
- `quarto render penguins_report.qmd` finishes with no errors or warnings
- you show me the rendered table's first rows from the HTML or the R output
```

Each criterion is something you can confirm yourself in under a minute.

## 6. Make the Agent Run and Check Its Own Work

The rule "always run the code before you claim success" catches most agent
mistakes: misspelt columns, missing packages and code that was never executed. Put
it in `AGENTS.md`, and ask for evidence:

- "Run `Rscript analysis.R` and show me the last 20 lines of output."
- "Render the report and tell me the size of the HTML file and any warnings."
- "Check that `nrow(penguins_clean)` is 333 and show me the output."

Evidence from a command is not the same as correctness. A plot can render and still
show the wrong variable. You still open the HTML and look.

## 7. Review the Diff

Before you accept a change, see exactly what changed. In RStudio, the **Git** pane
shows a diff for each file. In the terminal, `git diff` does the same. Look for:

- changes to files you did not ask about
- deleted code or comments
- new packages in `library()` calls
- hard-coded paths, especially to someone else's home folder

## 8. Use Git Commits as Checkpoints

Commit before you hand the agent a task, and again when you accept the result.
If the agent makes a mess, you can return to the last good state with
`git restore <file>` or `git checkout -- <file>`.

```text
Before you start, show me `git status`. If there are uncommitted changes, stop and
ask me what to do.
```

Write the commit messages yourself, or read the agent's suggested message before
you accept it. Record AI help in the message if your group expects that (for
example, "Summary table drafted with Claude Code, checked by hand").

## A Session Checklist

1. Commit, or check `git status` is clean.
2. Start `claude` in the project folder. Check `/context` shows your rules.
3. Ask for a plan. Correct it.
4. Give the task with acceptance criteria.
5. Approve or refuse each action after reading it.
6. Ask for evidence that it ran: output, row counts, render log.
7. Read the diff. Open the output yourself.
8. Commit with a message you wrote or checked.
9. Quit the agent before you walk away.
