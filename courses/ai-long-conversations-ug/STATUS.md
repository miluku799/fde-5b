# Status: ai-long-conversations-ug

Current state only. 60 lines maximum. No decision log: make the decision and move on.

- **Course:** How AI Handles Long Conversations: Context Windows, Summarization, and Memory
- **Level:** undergraduate
- **Modules:** 1
- **Capstone artifact:** Conversation compactor (`compact.py`): offline script that fits a 30-message chat into a 600-token history budget by summarizing older turns, keeps four named facts, writes two to `memory.json`, prints `RESULT: PASS`.
- **Render theme:** neutral
- **State:** awaiting-gate-2
- **Owner:** human (Gate 2 decision)
- **Entered:** 2026-12-08
- **Awaiting:** gate-2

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
| labs | lab-engineer | done (6 steps, 50 of 50 minutes) | 04-labs/lab-m01.md, dist/04-labs/lab-m01.pdf |
| deck | deck-writer | done (25 slides, notes 3183 of 3250 words) | 02-deck/deck-m01.md, dist/02-deck/deck-m01.pdf, dist/02-deck/deck-m01-instructor.pdf |
| assessments | assessment-designer | done (TA pack 10 items) | 03-assessments/student/quiz-m01.md, 03-assessments/instructor/quiz-m01-key.md, 03-assessments/instructor/ta-feedback-pack-m01.md, dist/03-assessments/student/quiz-m01.pdf, dist/03-assessments/instructor/quiz-m01-key.pdf, dist/03-assessments/instructor/ta-feedback-pack-m01.pdf |
| qa | qa-reviewer | done: round 1 FAIL (3 blocking, 14 minor, all fixed); round 2 PASS WITH FIXES (0 blocking, 2 minor) | qa/qa-report.md, qa/alignment-matrix.md, dist/qa/qa-report.pdf, dist/qa/alignment-matrix.pdf |

Whole course rendered: 13 PDFs in dist/.
Checker through package: 0 blocking, 0 minor. 46 claims, 306 citations, 0 empty alignment cells.

## Blockers

none.

## Open items for Gate 2

- QA-1 (lab-engineer, minor): lab opening-order note says Data 4 Variant A "only after Step 1"; should be "only after Step 3".
- QA-2 (lab-engineer, minor): Step 3 Prediction (c) is answered by slides 21 to 23; replace it.
- Token counts n1 to n4 and n4s are placeholders (unexecuted teaching sample). No one has run the lab code.
- The 926 lower bound (inference) and the 492 upper bound (planning assumption) are unconfirmed.
- Q7 cites OpenAI compaction wording that is on the rot watch.

## Next step

Wait for the human's reply to the Gate 2 request. On approval: tag `ai-long-conversations-ug-v1.0` locally, run qa-reviewer TA-MANIFEST, render `qa`, check through `published`, set state to `maintenance`. On a request for the fixes: send QA-1 and QA-2 to lab-engineer, re-render, re-check, reopen Gate 2.
