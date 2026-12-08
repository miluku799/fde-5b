# Status: ai-long-conversations-ug

Current state only. 60 lines maximum. No decision log: make the decision and move on.

- **Course:** How AI Handles Long Conversations: Context Windows, Summarization, and Memory
- **Level:** undergraduate
- **Modules:** 1
- **Capstone artifact:** Conversation compactor (`compact.py`): offline script that fits a 30-message chat into a 600-token history budget by summarizing older turns, keeps four named facts, writes two to `memory.json`, prints `RESULT: PASS`.
- **Render theme:** neutral
- **State:** awaiting-gate-1
- **Owner:** human (Gate 1 decision)
- **Entered:** 2026-12-08
- **Awaiting:** gate-1

## Gate 0 decisions (human, verbatim)

- (b) "No live API calls in the lab. Use local/offline tools only (e.g., a local tokenizer like tiktoken, and simulated or pre-recorded model responses), so every learner can run it without an API key or cost."
- (c) "Yes, learners know basic Python (variables, lists, dicts, functions, loops), but no prior ML or LLM API experience."

## Gates

| Gate | Stage | State |
| --- | --- | --- |
| 0 | viability | approved 2026-12-08 |
| 1 | syllabus | requested 2026-12-08 |
| 2 | package | pending |

## Stages

| Stage | Owner | State | Artifacts present |
| --- | --- | --- | --- |
| viability | research-analyst | done (pass 2: 44 sourced claims plus SP-U1, SP-U2) | 00-viability/viability-brief.md, 00-viability/source-pack.md, dist/00-viability/viability-brief.pdf, dist/00-viability/source-pack.pdf |
| syllabus | curriculum-architect | draft done, awaiting Gate 1 (checker through syllabus: 0 content findings, 46 claims, 109 citations) | 01-syllabus/syllabus.md, dist/01-syllabus/syllabus.pdf |
| deck | deck-writer | not started | |
| assessments | assessment-designer | not started | |
| labs | lab-engineer | not started | |
| qa | qa-reviewer | not started | |

## Blockers

none. dist/STATUS.pdf and dist/APPROVALS.pdf are stale until the producer renders them as the gate opens.

## Next step

Wait for the human's reply to the Gate 1 request. On approval, run lab-engineer first to fix the starter, finished file, and expected output, then deck-writer and assessment-designer.
