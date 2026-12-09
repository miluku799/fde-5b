# Status: ai-long-conversations-ug

Current state only. 60 lines maximum. No decision log: make the decision and move on.

- **Course:** How AI Handles Long Conversations: Context Windows, Summarization, and Memory
- **Level:** undergraduate
- **Modules:** 1
- **Capstone artifact:** Conversation compactor (`compact.py`): offline script that fits a 30-message chat into a 600-token history budget by summarizing older turns, keeps four named facts, writes two to `memory.json`, prints `RESULT: PASS`.
- **Render theme:** neutral
- **State:** qa-review
- **Owner:** qa-reviewer (mode REVIEW)
- **Entered:** 2026-12-08
- **Awaiting:** nothing

## Gate decisions (human, verbatim)

- Gate 0 (b): "No live API calls in the lab. Use local/offline tools only (e.g., a local tokenizer like tiktoken, and simulated or pre-recorded model responses), so every learner can run it without an API key or cost."
- Gate 0 (c): "Yes, learners know basic Python (variables, lists, dicts, functions, loops), but no prior ML or LLM API experience."
- Gate 1: "yes". Covers the syllabus as presented: fixed capstone data, provisional tiktoken setup (Step 0 online, then offline), 90-minute timing.

## Gates

| Gate | Stage | State |
| --- | --- | --- |
| 0 | viability | approved 2026-12-08 |
| 1 | syllabus | approved 2026-12-08 |
| 2 | package | pending |

## Stages

| Stage | Owner | State | Artifacts present |
| --- | --- | --- | --- |
| viability | research-analyst | done (44 sourced claims plus SP-U1, SP-U2) | 00-viability/viability-brief.md, 00-viability/source-pack.md, dist/00-viability/viability-brief.pdf, dist/00-viability/source-pack.pdf |
| syllabus | curriculum-architect | done, approved at Gate 1 | 01-syllabus/syllabus.md, dist/01-syllabus/syllabus.pdf |
| labs | lab-engineer | done (6 steps, 50 minutes) | 04-labs/lab-m01.md, dist/04-labs/lab-m01.pdf |
| deck | deck-writer | done (25 slides, notes 3136 words vs 3250 budget) | 02-deck/deck-m01.md, dist/02-deck/deck-m01.pdf, dist/02-deck/deck-m01-instructor.pdf |
| assessments | assessment-designer | done (TA pack 10 items) | 03-assessments/student/quiz-m01.md, 03-assessments/instructor/quiz-m01-key.md, 03-assessments/instructor/ta-feedback-pack-m01.md, dist/03-assessments/student/quiz-m01.pdf, dist/03-assessments/instructor/quiz-m01-key.pdf, dist/03-assessments/instructor/ta-feedback-pack-m01.pdf |
| qa | qa-reviewer | next (REVIEW) | |

Checker through production: 0 blocking, 0 minor after one fix round.

## Blockers

none.

## Open items for Gate 2

- Token counts n1 to n4 and n4s remain placeholders unless a human runs the reference `compact.py` once. Disclose as an unexecuted-lab note.
- The 926 lower bound and the 2-tokens-per-word (492) upper bound are unconfirmed.
- Q6 depends on messages 5 to 30 not containing maya, peanut, allergic, people, budget. Lab-engineer says it grep-confirmed this.
- Q7 cites OpenAI compaction wording that is on the rot watch.

## Next step

Run qa-reviewer in REVIEW mode with the checker output, then render `qa` and check through `package`.
