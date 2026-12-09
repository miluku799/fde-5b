---
course: ai-long-conversations-ug
stage: 03-assessments/instructor
module: 01
author: assessment-designer
date: 2026-12-08
outcomes: LO-1, LO-2, LO-3, LO-4, LO-5
---

# Instructor key: quiz-m01

Instructor only. Never copy into the student tree. A person marks every item. Nothing here is graded by an agent.

## Q1 - Answer: B

- A: a student choosing this thinks a token is a word, so six tokens for three words looks like an error (misconception "a token is a word"; SP-1.1, SP-1.3).
- **B is correct.** The count is the length of the list `encode()` returns for that encoding (SP-1.4). Counts differ by encoding and vendor, so the encoding is named with the number (SP-1.3, SP-1.5, SP-1.7). The `True` is the expected decode round trip: encoding is reversible and lossless (SP-1.2). The item attributes the 6 to the Cookbook, and no one has run the script.
- C: a student choosing this thinks two tokenizers give the same count for the same text (SP-1.3, SP-1.7).
- D: a student choosing this thinks `len(encode(text))` includes the chat overhead. The overhead of 3 per message and 3 for priming is added by the counting rule, not by `encode` (SP-1.8). With the rule, two such messages count 3 + (3 + 6) + (3 + 6) = 21, never 6.

## Q2 - Answer: B

- A: a student choosing this thinks the history may use the whole window and forgets that the reply shares it (SP-1.9, SP-1.10).
- **B is correct.** Budget = 800 minus 200 = 600. The written specification says 600 or fewer is within budget and 601 is over, so 601 prints `OVER budget` (lab spec, requirement 2).
- C: a student choosing this thinks the reply reserve is added to the window instead of subtracted.
- D: a student choosing this thinks that because counts are estimates (SP-1.8) the boundary is soft. The script compares with `<=` and has no tolerance.

Boundary check: exactly 600 is within budget; 601 is over.

## Q3 - Answer: B

- A: a student choosing this thinks the model keeps state between requests and runs out of space (misconception "the model remembers earlier messages on its own").
- **B is correct.** Each request is independent and continuity exists only because the history is sent again (SP-0.4, SP-1.13). The code overwrote the list with one message, so the allergy was never in the request.
- C: a student choosing this thinks forgetting is always a window-size problem and a bigger window fixes it (SP-1.15, SP-1.17). Here the fact was never sent, so no window size helps.
- D: a student choosing this confuses the counting tool with the sending code. tiktoken only counts; it removes nothing (SP-1.4).

## Q4 - Answer: B

- A: a student choosing this thinks a present fact is always used equally well, so length does not matter (SP-1.17, SP-1.18).
- **B is correct.** Same facts, only the irrelevant history differed, and every model scored better on the focused prompt (SP-1.18). Length and clutter hurt even when the fact is present (SP-1.17). The result is from tests on specific models in 2025, so the course states it as evidence, not as a law.
- C: a student choosing this thinks Lost in the Middle proves the middle is always missed. Chroma's needle experiment found no notable position effect, and position results depend on task and model (SP-1.14, SP-1.19).
- D: a student choosing this thinks more context always helps (SP-1.15, SP-1.18).

Boundary check: the item claims "can be worse", not "always worse".

## Q5 - Answer: D

- A: a student choosing this thinks truncation trims only a little. Messages 5 to 30 alone count 926 or more (an inference: the data rules fix the word counts and each word costs at least one token, SP-1.3), which is over 600, so more than the first four messages must go.
- B: a student choosing this thinks truncation keeps important facts. It is blind to content and drops the oldest first (SP-1.13).
- C: a student choosing this thinks only message 1 goes first and message 3 survives. Messages 1 to 4 are all older than message 5, and the loop cannot stop before they are all gone.
- **D is correct.** Even with messages 1 to 4 removed, the remaining history counts 926 or more, so the loop keeps dropping. F1 and F2 (message 1) and F3 and F4 (message 3) are all gone. This matches the lab Truncation block, four `LOST` lines (SP-1.13).

## Q6 - Answer: B

Source of truth: the summarizer rule stated in the item, which is the starter's `summarize` function.
Working: message 1 splits into three sentences: "Hi, I'm Maya." (no keep term), "I'm planning a five-day hiking trip and need help with food." (no keep term), "I am allergic to peanuts, so nothing with peanuts please." (contains `allergic`, kept). Message 3 is one sentence containing `budget`, kept. The kept sentences contain `peanut` (F2), `4 people` (F3), and `120 euros` (F4). F1 `maya` appears only in the dropped first sentence of message 1, and no other user message contains it. Messages 27 to 30 hold no fact.

- A: a student choosing this thinks the summarizer keeps a whole message when any part matches. It works sentence by sentence (SP-1.22: only what the rule keeps survives).
- **B is correct.** F2, F3, and F4 are kept and F1 is lost.
- C: a student choosing this thinks only the keep term itself is kept, not the whole sentence.
- D: a student choosing this recalls the starter's result (F2 lost) from the lab and reuses it without reading the new keep terms. It is the pattern-match answer.

Boundary check: the sentence "I am allergic to peanuts, so nothing with peanuts please." has `allergic`, so the allergy is kept. The sentence "Hi, I'm Maya." has neither term, so the name is lost.

## Q7 - Answer: B

- A: a student choosing this thinks every vendor compaction is a readable string (SP-1.21 is readable, SP-1.23 is not).
- **B is correct.** OpenAI's compaction item is documented as opaque and not human-interpretable (SP-1.23), so the team cannot run the check on it. Whatever the summary does not keep is gone (SP-1.22), and Anthropic recommends pairing compaction with memory so what must survive does (SP-1.25).
- C: a student choosing this reads "opaque" as "lossy". Opaque means unreadable, so you cannot tell either way.
- D: a student choosing this thinks a summary keeps everything that matters (misconception from the source pack; SP-1.22, SP-1.24).

Do not state or test any claim about what ChatGPT or claude.ai do to old turns (SP-U2 is not established). This item concerns documented API compaction only.

## Q8 - Answer: the run fails requirement 3 on F2; the cause is in the history sent, not the model

Source of truth: a written specification, the capstone spec.
Requirement quoted from the item: "after compaction, the history is within the 600-token budget (600 or fewer is within, 601 is over) and contains all four facts F1 to F4".
Model answer: Requirement 3 fails for F2. The lines that show it are `F2 peanut: LOST` in the Compaction block and `RESULT: FAIL (F2 lost after compaction)`. The Compaction line prints `within budget`, so the budget half of requirement 3 holds. Requirement 4 holds: the new chat line reads `F1 and F2 present`. The fact was in the original history (message 1), and it is missing from the history sent after compaction, so the cause is the summary rule (no keep term matches the allergy sentence), not the model. This lab makes no model call.
Boundary check: the new chat holding F2 in memory does not satisfy requirement 3, because the new chat is a different history from the compacted one. A learner who passes the run because `F1 and F2 present` appears has confused requirement 4 with requirement 3. The Truncation lines are deliberately left out of the excerpt so Q5 is not answered on the page.
Accept as "does not prove" any one of: the assistant would answer well once the fix is made (no model is called); the count equals a vendor's count (the counting rule is an estimate, SP-1.8; the counts are placeholders); that no other useful sentence was dropped; which keep term is the right fix.
Marking note: the output is the lab's Variant B with the Truncation block removed, an unexecuted teaching sample, and the item shows placeholders as the lab does. The quiz Predict prompt now targets the Step 4 empty-list run, which Q8 does not show. No invented numbers appear.

## Q9 - Answer: B

- A: a student choosing this thinks memory is a bigger context window (misconception "memory is a bigger window"; SP-0.8, SP-1.28).
- **B is correct.** The file lives outside the window, so it costs no window space until it is read (SP-1.25, SP-1.26), and the allergy no longer relies on the summary rule (SP-1.22).
- C: a student choosing this thinks memory records everything. ChatGPT's memory "does not retain every detail from every conversation", and the compactor's file holds only the facts the learner chose (SP-1.28).
- D: a student choosing this forgets that requests are stateless. Code has to read the file and put its text in the request (SP-0.4); the lab's new-chat line is built by the script.

## Q10 - Answer: items 3 and 4 go to memory; items 1 and 2 stay in the summary

Source of truth: the course's design rule for what goes to `memory.json`, stated in the lab: facts that stay true on every future job or trip go to memory, and facts about this job stay in the summary.
Model answer: Memory file: "My name is Sam" and "I am allergic to latex, so no latex gloves." Both hold on every future job, and the allergy is a safety fact that should not depend on a summary rule. Summary: the tap washer job and the 40-euro budget, which belong to this job only. The test: does the fact stay true in future chats, or only for this job?
Boundary check: the budget of 40 euros is a number like Maya's 120 euros, and it stays in the summary for the same reason.
What a learner who pattern-matched the capstone would answer: "the first two facts" (the capstone memory file holds the first two facts listed, F1 and F2), or "all four facts", instead of applying the stays-true test. The facts are ordered so that the positional answer is wrong.
