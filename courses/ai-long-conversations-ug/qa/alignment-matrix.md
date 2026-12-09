---
course: ai-long-conversations-ug
stage: qa
module: n/a
author: qa-reviewer
date: 2026-12-08
outcomes: all
---

# Alignment matrix

Round 2. Rebuilt from the revised deck, quiz, and lab. Every cell names a specific slide range,
item IDs, or lab steps. An empty cell is blocking.

| Outcome | Deck | Quiz | Lab |
| --- | --- | --- | --- |
| LO-1 | m01 slides 1, 9, 13, 21, 22, 23, 25 (summary rule, Sam compaction, capstone pipeline, exact summary, PASS end state) | m01 Q6 | m01 steps 1 to 4 (script built across all four; step 3 adds the keep-term fix that makes it pass) |
| LO-2 | m01 slides 1, 2, 3, 4, 6, 7, 25 (token, encoding, window, budget, worked example 1, check 1) | m01 Q1, Q2 | m01 step 1 (`check_tokens.py`, budget arithmetic, first three `compact.py` lines) |
| LO-3 | m01 slides 1, 3, 5, 10, 12, 14, 20, 24, 25 (stateless, degradation evidence, focused prompt, Sam diagnostic sequence) | m01 Q3, Q4, Q8 | m01 step 2 (within budget yet all facts LOST), step 3 (`diagnose.py`, cause located in history sent) |
| LO-4 | m01 slides 1, 8, 9, 10, 11, 12, 13, 14, 20, 22, 25 (truncation vs summarization, vendor compaction, Sam truncation and compaction) | m01 Q5, Q7 (Q6 also exercises the summarizer, tagged LO-1) | m01 step 2 (truncation), step 3 (compaction on the same history) |
| LO-5 | m01 slides 1, 15, 16, 17, 18, 19, 20, 23, 25 (external memory, durable facts, consumer memory, Sam memory file, Rui check) | m01 Q9, Q10 | m01 step 4 (`MEMORY_FACTS` design, empty-list experiment, new chat) |

## Orphans

None of the slides, quiz items, or lab steps is an orphan:

- Every slide carries a `Covers:` line with real outcome IDs.
- Every quiz item carries an outcome tag.
- Lab steps 1 to 4 each map to at least one outcome.

Lab Step 0 (setup) and Step 5 (debrief) carry no outcome by design (STYLE: setup is never an
outcome). The quiz predict and reflect prompts now attach to lab step 4.

Empty cells: 0.
