---
course: ai-long-conversations-ug
stage: qa
module: n/a
author: qa-reviewer
date: 2026-12-08
outcomes: all
---

# QA report: ai-long-conversations-ug

## Verdict

PASS WITH FIXES

Script checker: pass, 0 findings (0 blocking, 0 minor, run through `production`). Blocking issues: 0. Minor: 2.
Previous run: round 1 FAIL, 3 blocking and 14 minor. All 17 round 1 issues were re-verified. 15
are closed. Round 1 QA-10 is partly closed: its lab half remains as QA-2 below. Round 1 QA-15 is
closed with a correction still needed, carried as QA-1 below. No new defects came from the fixes.

## Numbers

| Measure | This run | Previous |
| --- | --- | --- |
| Empty alignment cells | 0 | 0 |
| Uncited claims out of sampled | 0 of 16 | 1 of 16 |
| Longest abstract slide run, per deck | m01: 1 | m01: 1 |
| Narration gap per module, minutes | m01: -0.5 | m01: -0.9 |
| Blocking / minor issues | 0 / 2 | 3 / 14 |

## Issues

| ID | Location | Severity | Description | Owner |
| --- | --- | --- | --- | --- |
| QA-1 | lab-m01 "Planted defect" paragraph (line 54), opening-order note | minor | The note says "Data 4 Variant A only after Step 1". Variant A contains the Truncation block, which answers Step 2 Prediction (a). It also contains `Compaction: 30 -> 5 messages` with all four facts kept, which answers the Step 3 predictions. Change it to "Variant A only after Step 3", the point where the Step 3 Evidence first sends the learner to it. Step 1 Evidence already shows the three lines Step 1 needs. | lab-engineer |
| QA-2 | lab-m01 Step 3 Prediction (c) | minor | Prediction (c) asks how many messages the compacted history has. For the same input, the deck already shows the answer: slide 21 "summary plus four recent messages", slide 22 (summary plus messages 27 to 30), and slide 23 `30 -> 5 messages`. Slide 23 rightly stays, because it is the required end state. Replace (c) with a prediction the slides do not answer, for example whether `<n4s>` will be larger or smaller than `<n4>`, and why. | lab-engineer |

## Round 1 re-verification

| Round 1 ID | Owner | Status | Evidence |
| --- | --- | --- | --- |
| QA-1 slide 25 SVG overlap | deck-writer | closed | Definitions shortened to 36 to 47 characters. The main session's raster of page 25 shows no overlap or edge overflow. |
| QA-2 slide 20 SVG overflow | deck-writer | closed | Columns re-ruled at 210, 400, and 590, with cells wrapped to 15 characters or fewer per line. The page 20 raster is clean. |
| QA-3 slide 19 no criterion | deck-writer | closed | Bullet 4 now reads "Rule: facts true next time go to memory". The notes' verdict follows from it. |
| QA-4 SVG text in slides 5, 7, 17, 19, 21, 22, 24 | deck-writer | closed | Text shortened or wrapped. The rasters show everything inside its box. Slide 19 "C: daughter Ana" and the slide 22 summary box are tight but inside. |
| QA-5 slide 5 mis-citation | deck-writer | closed | Bullet 3 now reads "Chroma: more length and clutter, lower accuracy (SP-1.18)", which SP-1.18 supports. The notes cite SP-1.15 and SP-1.18 for "both", and each supports its half. |
| QA-6 slide 12 boundary | deck-writer | closed | The requirement bullet reads "300 or fewer". Truncation stopping at exactly 300 now follows from the slide. |
| QA-7 slide 13 requirement by reference | deck-writer | closed | The requirement is restated on the slide: "sam, shellfish, 300 or fewer". |
| QA-8 slide 14 no source of truth | deck-writer | closed | New bullet: "Rule: a sentence survives with a keep term". |
| QA-9 slides 13 and 18 unlabelled output | deck-writer | closed | Both code blocks now open with the unexecuted label. |
| QA-10 deck pre-reveals lab predictions | deck-writer | closed for the deck | Slide 24 now runs the diagnosis on the Sam example (keep term `sam` only), which re-derives correctly: "I cannot eat shellfish." is dropped. Slide 22 no longer has the bullet "Five messages replace thirty". The deck-writer's reason for keeping `30 -> 5 messages` on slide 23 is accepted, because it is the end state. The leftover overlap is with the lab's prediction, now QA-2 (lab-engineer). |
| QA-11 Q8 answers Q5 and the Predict prompt | assessment-designer | closed | The Truncation block is removed and the excerpt says so. The Predict prompt now targets the Step 4 empty-list run, which Q8 does not show. Q8 still shows `F2 peanut: LOST`, which is correct: the item asks the learner to judge that line. |
| QA-12 Q5 926 basis | assessment-designer | closed | The stem adds "(from the data rules, counting at least one token per word)". |
| QA-13 lab 926 overstated | lab-engineer | closed | Step 1 Evidence and Step 2 Prediction now say "if each word costs at least one token (an inference from SP-1.3)". |
| QA-14 Q1 unexecuted output | assessment-designer | closed | The stem attributes the 6 to the Cookbook and the round trip to the README, and states "No one has run the script here." |
| QA-15 lab "not told" contradiction | lab-engineer | closed, with QA-1 | The contradiction is gone. See the judgment on the opening-order note below. |
| QA-16 deck vocabulary | deck-writer | closed | Defined at first use: "system" role on the slide 3 SVG and in its notes, "role-name tokens" in slide 4 notes, "needle" and "attention" in slide 5 notes. |
| QA-17 lab `system` role | lab-engineer | closed | Data 2 adds: "A system message carries instructions or context from the program rather than from the user." |

**Judgment on the lab-engineer's QA-15 choice:** acceptable, with no physical move required.

- The false claim ("You are not told which fact or which term") is gone.
- The new note tells the learner, before any step, when each answer section may be opened.
- Data 3 also carries its own "Do not open this section until you have finished Step 3" line.
- Data 1 and Data 2 must sit before the steps anyway, and every step's Evidence block already
  shows expected output after its Prediction.
- A reading-order instruction is therefore consistent with how the rest of the lab works.
- The one defect is the Variant A timing (QA-1), a one-phrase fix.

## Judgment checks

1. **Alignment:** five outcomes, every cell filled, no orphans, `Empty cells: 0`. Every practise
   topic maps to a lab step. See `qa/alignment-matrix.md`.

2. **Claim spot check:** 16 claims sampled, including every claim the fixes touched. 0 failed.
   - Slide 2 notes, four characters per token: SP-1.1, supported.
   - Slide 2 bullet 3, the window: SP-1.9, supported.
   - Slide 3 bullet 1, stateless: SP-0.4, supported.
   - Slide 3 bullet 3, rebilled: SP-1.12, supported.
   - Slide 3 notes, API error and no silent cut: SP-1.10, supported.
   - Slide 4 visual, 14, 9, and 8 tokens: SP-1.3, supported.
   - Slide 4 notes, about 30 percent more tokens: SP-1.7, supported.
   - Slide 5 bullet 1, middle lowest: SP-1.14, supported.
   - Slide 5 bullet 2, no notable needle position effect: SP-1.19, supported.
   - Slide 5 bullet 3, length and clutter: SP-1.18, supported (was the round 1 failure).
   - Slide 5 notes, "both support ...": SP-1.15 and SP-1.18, supported.
   - Slide 10 bullets, 300 versus 113,000: SP-1.18, supported.
   - Slide 11, 150,000 trigger and 50,000 minimum: SP-1.21, supported.
   - Slide 11 and Q7, the opaque item: SP-1.23, supported.
   - Slide 16, no window cost until read: SP-1.25, supported.
   - Slide 24 notes, look at length and clutter next: SP-1.17 and SP-1.18, supported.

   **SP-U2:** still never stated as fact. Slide 8 notes keep "does not claim to know what any
   particular app does".

   **Lost in the Middle versus Context Rot:** fair. Slide 5 states one result per study, "treat
   neither as a law", and a schematic labelled "not measured values".

3. **Worked example soundness:** every worked example now states its requirement on the page, the
   verdicts follow, and every expected result comes from a written specification, the Cookbook
   count, or hand derivation from disclosed code and data.
   - **Slide 6:** requirement on the slide. Source: written specification. 12 ≤ 380.
   - **Slide 7:** rule named on the slide. 57 > 50, so over budget.
   - **Slide 12:** "300 or fewer" is on the slide. 600, 500, 400, 300, then stop. Correct at
     the boundary.
   - **Slide 13:** requirement restated on the slide. 240 ≤ 300, and both check strings are kept.
   - **Slide 14:** rule on the slide. "lena" is kept and "wheelchair" is LOST.
   - **Slide 18:** requirement on the slide. Both check strings are in "Facts from memory: Name:
     Sam. Allergic to shellfish."
   - **Slide 19:** rule on the slide. Facts A and C stay true next time and B does not, which
     matches the notes.
   - **Slide 23:** source of truth on the slide, labelled unexecuted, with the `<n4>` placeholder.
   - **Slide 24:** with keep term `sam` only, Sam's message 1 keeps "Hi, I'm Sam." and drops "I
     cannot eat shellfish.", so the symptom and conclusion follow.
   - **Lab:** the specification, including "600 or fewer ... 601 is over", is stated before any
     evidence. The code uses `<=` and `>`, which is consistent.
   - **Quiz:**
     - Q2 says "at or below" and tests 601.
     - Q5 states the rule and the basis for its bound.
     - Q6: by hand, `["allergic", "budget"]` loses only F1, and the key follows (pass, not
       quoted).
     - Q8 quotes requirements 3 and 4 with the boundary. Its excerpt matches Variant B minus the
       Truncation lines, and the item says so.
   - **Boundary wording:** consistent everywhere: 600 is within and 601 is over, and Sam's 300 is
     within.
   - **926 bound:** labelled an inference in every place it appears: syllabus, lab Data 4, lab
     Steps 1 and 2, slide 23 notes, Q5, and the key.
   - **492 bound:** labelled a planning assumption everywhere. The arithmetic is unchanged and
     still correct.

4. **Depth marks bind:**
   - "Attention cost" (mention) appears in slide 5 notes only.
   - "Retrieval" (mention) appears on slide 17 only. Neither has a quiz item or a lab step: pass.
   - "First-in-first-out truncation" (practise) has lab step 2: pass.

5. **Level fit:**
   - Slide 3 is now one idea with the roles named, and fits undergraduates.
   - Slide 9 ties the principle to the exact rule learners edit, and fits.
   - Slide 5 now defines needle and attention in passing, and fits.

6. **Vocabulary:** no remaining findings. Every load-bearing term is defined at first use. "System"
   role is defined on slide 3 and in lab Data 2, "role-name tokens" on slide 4, and "needle" and
   "attention" on slide 5. The rest are as in round 1: token, encoding, context window, history
   budget, stateless, message, proxy, truncation, summarization, keep term, compaction,
   distractor, opaque, external memory, durable fact, retrieval, and simulated.

7. **Notes substance:** I re-sampled the changed notes and re-checked the unchanged ones. None
   restates its bullets.
   - Slide 3: "A system message carries notes from the program, not from the person ... To judge
     a bug report, ask what the program actually sent." Supplies how to judge it.
   - Slide 5: "The two partly disagree, because tasks and models differ, so teach neither as a
     law." Supplies why, and what students get wrong.
   - Slide 7: "The common wrong answer forgets the overhead and computes six times six." Supplies
     what students get wrong.
   - Slide 12: "The verdict has two parts: the budget is met, and the specification is not."
     Supplies how to judge it.
   - Slide 16: "Because a file costs no tokens until something reads it back." Supplies why.
   - Slide 24: "One check separates them: search the original history for shellfish, then search
     the compacted history." Supplies how to judge it.

8. **Capstone continuity:**
   - 8 of 10 quiz items name `compact.py` or Maya's chat.
   - The syllabus end state, the M01 contribution row, the lab deliverable, and slides 21 to 23
     describe one artifact.
   - The data is unchanged and consistent across lab, deck, quiz, key, and TA pack. The Q8
     excerpt matches Variant B lines exactly.
   - Messages 2 and 4 to 30 still contain none of the six restricted words. The Data 1 block was
     not edited.
   - No invented counts.
   - Pre-reveals: the deck-to-lab overlap left is QA-2, and the lab's internal ordering is QA-1.
     The quiz-internal overlap is closed.

9. **Student and instructor wall:** pass.
   - A search of the deck, lab, and student quiz for "instructor", "quiz-m01-key", "ta-feedback",
     "feedback pack", and "answer key" finds only the lab's own phrase "answer keys that sit in the
     lab data", which refers to lab Data 3 and 4, not to the instructor tree.
   - The TA pack's revised Q8 confusion and hint lines contain no answer: pass.

10. **Unexecuted labs:**
    - Lab steps 0 to 4 and Data 4 carry the label: pass.
    - Deck slides 6, 13, 18, and 23, and quiz Q1 and Q8 are labelled or attributed.

## Checker output

```
check_package: ai-long-conversations-ug through package
metrics:
  claims in source pack: 46, citations: 306
  deck m01: 25 slides, longest abstract run 1, notes 3183 words vs budget 3250, narration gap -0.5 min
  lab m01: step minutes 50 vs hands-on 50
  alignment empty cells: 0
result: 0 blocking, 0 minor
```
