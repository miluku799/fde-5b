# Course Factory Lite: challenge task reference

> [!IMPORTANT]
> This repo is for **task 5b** of the FDE Learning Kit. If you have not yet, read
> [Page 05](https://github.com/AzurePartnersOrg/fde-learning-kit/blob/main/ai-course-factory/05-hands-on-practice/README.md)
> first. Then follow the steps below.

## Your task

Pick a course topic and let the pipeline make a deck for it. That is your before. Find something
in the deck that does not teach well, change the agent or template that caused it, and make the
deck again. That is your after. The mentor compares the two PDFs.

## Steps

1. **Pick your topic:** one of the three set topics in the 5b brief (section 2). Read
   `submission/README.md` first, then replace it with your own and write your topic there.
2. **Make your before deck.** Start a new `claude` session in this folder and run
   the exact `/new-course` command for your topic from the brief. At Gates 0 and 1, answer its
   questions in one message, then approve with a plain "yes" in a message of its own. When Gate 2
   opens, do not approve it yet: any "yes" there publishes the course. Copy
   `courses/<slug>/dist/02-deck/deck-m01.pdf` to `submission/deck-before.pdf` and
   `courses/<slug>/qa/qa-report.md` to `submission/qa-report-before.md`. Run
   `python scripts/check_package.py <slug> --through package --no-pdf` and paste its output at the
   end of `qa-report-before.md`. Commit.
3. **Find the cause** of one weak part of the deck, in its agent in `.claude/agents/` or its
   template in `templates/`.
4. **Change the pipeline,** never the deck itself. Write your prediction in `submission/report.md`
   and commit before you rerun.
5. **Make your after deck** from the pipeline at your final commit, on the same topic: rerun from
   the stage you changed, or do a second full run. If you made your own theme, render the deck
   again with it. Copy the new deck PDF and QA report into `submission/`, and paste the checker
   output at the end of `qa-report-after.md`.
6. **Write it up and record a 3 to 5 minute video.** See `submission/README.md`.

The [5b challenge brief](https://github.com/AzurePartnersOrg/fde-learning-kit/blob/main/ai-course-factory/05-hands-on-practice/5b-challenge-brief.md)
has the full steps, rules, ideas for what to improve, and the commands.

## Good to know

- One full run of a one-module course used about 1.1 to 1.3 million subagent tokens in the
  project's tests, and three agents are set to Opus. Always ask for one module.
- The sample course `courses/intro-python-lists-hs/` is for practice. You can test a change on it
  first by rerunning only the stage you changed. It is not graded.
- Doing task 5a instead? This repo has the finished quiz agent. Write yours before you open
  `.claude/agents/assessment-designer.md` here.
- Below is the general project manual. Use it for setup (**What you need**) and when something goes
  wrong (**Troubleshooting**).

---

## About the project

Turn one request into a reviewed course package: a viability brief, a syllabus, a lecture deck,
a quiz with an answer key, a hands-on lab, and a QA report. Every output is a markdown file and a
PDF. Three human gates keep a person in charge, and a TA agent supports students after publish.

It runs inside Claude Code in the terminal. Claude Desktop's Code tab opens the same project folder,
which should read the same `CLAUDE.md`, agents and commands, but that has not been tested here.

This is a lighter rebuild of an earlier pipeline. `PLAN.md` explains what was kept and cut, and
`docs/dry-run-1.md` records the first full run.

## What you need

- Git, [uv](https://docs.astral.sh/uv/), Google Chrome (the renderer prints PDFs through it), and
  Claude Code signed in.
- Python 3.9 or newer on your path, for the check scripts.
- Cost: a one-module course used about 1.1 million subagent tokens in the first run on Sonnet.
  Three agents are set to Opus in their files, so a default run costs more. Edit the `model:` line
  of an agent to change it.

Check your machine:

```
powershell -File scripts/readiness-check.ps1     # Windows
bash scripts/readiness-check.sh                  # macOS or Linux
```

## Commands

| Command | What it does |
| --- | --- |
| `/new-course <topic>, level: <level>[, modules: N][, capstone: ...]` | Start a course and open Gate 0 |
| `/continue [slug]` | Do the next step, or show the gate you owe a reply on |
| `/status [slug]` | Show where courses stand |
| `/render <slug> [stage]` | Render PDFs |
| `/qa <slug>` | Rerun the checker and the QA review |
| `/ask-ta <slug> <question>` | Ask the TA as a student would |
| `/ta-digest <slug>` | Write the digest of student questions |

## What you get

```
courses/<slug>/
  STATUS.md  APPROVALS.md
  00-viability/   viability-brief.md  source-pack.md
  01-syllabus/    syllabus.md
  02-deck/        deck-m01.md
  03-assessments/ student/quiz-m01.md
                  instructor/quiz-m01-key.md  ta-feedback-pack-m01.md
  04-labs/        lab-m01.md
  qa/             qa-report.md  alignment-matrix.md  ta-grounding-manifest.md
  maintenance/    ta-log.md  ta-digest-<date>.md
  dist/           the PDFs (git ignores this folder)
```

Markdown is the master. Edit the markdown and render again, never the PDF. The decks come as two
PDFs: one for students, and one with the speaker notes for the instructor. Instructor files carry an
"Instructor only" banner and are never shown to students or to the TA.

## How it keeps itself honest

- **Gates.** Agents cannot approve anything. Only your reply to a pending gate (Gate 0, Gate 1 or
  Gate 2) is logged, in your own words, by `scripts/approve.py`. A hook blocks agents from writing
  out of order.
- **Sources.** Every product claim has an `SP-` ID, a mechanism and a source the researcher opened.
  Gaps are declared, not filled.
- **Checks.** `scripts/check_package.py` runs the mechanical rules at no token cost, and a QA agent
  does the judgment checks: worked examples, boundaries, level fit, and answer leaks.
- **Labs are written, not run.** Every lab step is marked as an unexecuted teaching sample, and
  nothing guesses at a tool's exact output. Run the lab yourself before teaching it.
- **TA.** It answers only from the files in the grounding manifest, never grades, never reveals a
  key, and escalates what it cannot answer. Treat its answers as a first line, not the last.

## The pieces

| Path | What it is |
| --- | --- |
| `CLAUDE.md` | The main session's playbook: states, gates, fix loop |
| `.claude/agents/` | Eight agents: producer, researcher, curriculum architect, deck writer, assessment designer, lab engineer, QA reviewer, TA |
| `.claude/commands/` | The slash commands |
| `.claude/settings.json` | Hooks and a short allowlist of safe commands |
| `STYLE.md` | House rules every agent follows |
| `templates/` | The skeleton for every artifact |
| `build/` | The markdown to PDF renderer and its themes |
| `scripts/` | The checker, the approval and log scripts, hooks, and all tests |
| `courses/_fixture/` | A sample course the tests use. Do not edit it casually |

## Tests

```
python -m unittest discover -s scripts -p "test_*.py"
```

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `Agent type 'course-producer' not found` | Agents load when a session starts | Quit and start a new `claude` session in this folder |
| The slash commands do not appear | Same, or you are in the wrong folder | Start `claude` in the folder that holds `CLAUDE.md` |
| `error: Chrome not found` | Chrome is somewhere unusual | Set `CHROME_PATH` to the Chrome program |
| The first render takes minutes | `uv` is fetching packages | Wait once. Later renders take seconds |
| Red "NativeCommandError" text in PowerShell | `uv` prints a notice to stderr | Use `./run.ps1`, which silences it, or ignore the text |
| `stage guard: ... cannot be written until Gate N` | An agent tried to write ahead of a gate | Working as intended. The producer approves the gate first |
| `refused: ... reads as hedged` | Your reply had "but", a question, or similar | Reply with a plain "yes", or give the changes you want |
| A checker `PDF-STALE` finding | Markdown changed after its PDF | `/render <slug>` |
| A checker blocking finding | A rule was broken | The finding names the owner. The producer sends it back, up to three times |
| `Could not resolve host: github.com` | A network blip | Retry the push |
| A TA question never shows in the digest | The log line was refused | The script says why. Fix the line and run it again |

If a command asks for permission to run `scripts/ta_log.py`, approve it, or add
`Bash(python scripts/ta_log.py:*)` to the allowlist in `.claude/settings.json`.

## Limits

- Tested end to end on one topic, on Sonnet. See `docs/dry-run-1.md` for what is and is not proven.
- Hooks and slash commands are tested as scripts. A fresh live session is the real test.
- The agents cannot run code, so software labs are unverified until a person runs them.
- Hooks are guardrails, not security. The main session can run commands and could write around them.
