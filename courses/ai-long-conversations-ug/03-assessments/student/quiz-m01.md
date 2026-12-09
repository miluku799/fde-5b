---
course: ai-long-conversations-ug
stage: 03-assessments/student
module: 01
author: assessment-designer
date: 2026-12-08
outcomes: LO-1, LO-2, LO-3, LO-4, LO-5
---

# Quiz: Compact a 30-message conversation without losing the facts that matter

Answer every question. Multiple choice questions have one correct answer unless stated. Short-answer questions need two to five sentences. A person reads and marks your answers.

Running case for the whole quiz: Maya's simulated hiking-trip chat has 30 messages, and `compact.py` must fit it into a 600-token history budget while keeping four facts. F1 is her name, `maya`. F2 is her peanut allergy, `peanut`. F3 is her group size, `4 people`. F4 is her food budget, `120 euros`. Message 1 reads: "Hi, I'm Maya. I'm planning a five-day hiking trip and need help with food. I am allergic to peanuts, so nothing with peanuts please." Message 3 reads: "There will be 4 people in our group, and our total food budget is 120 euros for the whole trip."

## Question 1

<!-- item: Q1 | outcome: LO-2 | difficulty: basic -->

In the lab, `check_tokens.py` encodes the text `tiktoken is great!` with tiktoken and the `o200k_base` encoding. A token is a piece of text from a fixed vocabulary. The Cookbook reports 6 tokens for this text under `o200k_base`, and the tiktoken README describes encoding as reversible, so decoding the list is expected to give back the same text (`True`). No one has run the script here. Which statement is right?

A. The text has three words, so six tokens means something went wrong, because one word is always one token.
B. Six is the count for this text under `o200k_base` only. Another encoding or another vendor's tokenizer can give a different count, so you report the encoding with the number.
C. Six is the count under every tokenizer, including the one Claude uses, because the text is the same.
D. Six includes three tokens of per-message overhead, so the text alone is three tokens.

## Question 2

<!-- item: Q2 | outcome: LO-2 | difficulty: basic -->

`compact.py` uses a toy window of 800 tokens and reserves 200 tokens for the assistant's reply. It prints `within budget` when the history count is at or below the history budget, and `OVER budget` above it. A history counts 601 tokens by the course counting rule. What is the history budget, and what does the script print for 601?

A. The budget is 800, so it prints `within budget`.
B. The budget is 600, so it prints `OVER budget`.
C. The budget is 1000, so it prints `within budget`.
D. The budget is 600, but 601 prints `within budget` because token counts are only estimates and one token of difference does not count.

## Question 3

<!-- item: Q3 | outcome: LO-3 | difficulty: basic -->

A developer builds a chat app around Maya's food planner. On every turn the code sends only Maya's newest message to the model. On the sixth turn the assistant suggests a recipe with peanuts. What is the most likely cause?

A. The model stores every earlier message itself, but its memory fills up after about 30 messages.
B. Each request is independent. The model sees only what the request holds, so the code must send the earlier messages again each turn.
C. The context window is too small, so the only fix is a model with a bigger window.
D. tiktoken removed message 1 while it was counting tokens.

## Question 4

<!-- item: Q4 | outcome: LO-3 | difficulty: standard -->

In Chroma's 2025 Context Rot report, every model tested scored significantly better on a focused prompt of about 300 tokens, holding only the relevant conversation, than on a full prompt of about 113,000 tokens that held the same relevant facts plus irrelevant history. Suppose Maya's whole 30-message history fits in a model's window and still contains F2. Which conclusion do the course materials support?

A. The answers will be as good as with a short history, because the fact is present and the model reads every part of the input equally well.
B. The answers can still be worse than with a shorter, focused history, because accuracy fell as input length and irrelevant text grew, even though the fact was present.
C. The answers will be worse only if F2 sits in the middle of the history, because the middle of a long input is always the part that is missed.
D. The answers will be better, because more history gives the model more context to work with.

## Question 5

<!-- item: Q5 | outcome: LO-4 | difficulty: basic -->

First-in-first-out truncation drops the oldest message, one at a time, until the count is 600 or fewer. F1 and F2 sit in message 1. F3 and F4 sit in message 3. Messages 5 to 30 alone already count 926 tokens or more by the course counting rule (from the data rules, counting at least one token per word). After truncation, which of F1 to F4 are still in the history?

A. All four, because only the oldest few messages are removed.
B. F1 and F2 only, because a name and an allergy are the most important facts.
C. F3 and F4 only, because message 3 is newer than message 1.
D. None of them.

## Question 6

<!-- item: Q6 | outcome: LO-1 | difficulty: standard -->

Here is the rule `compact.py` uses to summarize. It reads only the user messages in the older part of the history (messages 1 to 26). It splits each message into sentences after `.`, `!`, or `?` followed by a space. It keeps every sentence that contains any keep term, ignoring case, and drops the others. Messages 27 to 30 stay word for word. No user message except 1 and 3 contains `maya`, `peanut`, `allergic`, `people`, or `budget`.

A learner sets the keep terms to `["allergic", "budget"]`. Using messages 1 and 3 as quoted at the top of this quiz, which of F1 to F4 are in the compacted history?

A. All four, because message 1 and message 3 each contain a keep term, so each is kept whole.
B. F2, F3, and F4. F1 is lost.
C. Only F2 and F4, because only the keep terms themselves are kept.
D. F1, F3, and F4. F2 is lost.

## Question 7

<!-- item: Q7 | outcome: LO-4 | difficulty: stretch -->

Your summary in `compact.py` is a readable message, so you can run the `peanut` check on it. Anthropic's threshold compaction also writes a readable summary block. OpenAI's compaction returns an encrypted item that its documentation calls "opaque and not intended to be human-interpretable" (documentation read on 2026-12-08). A team uses the OpenAI item and wants to know whether Maya's peanut allergy survived. Which conclusion fits the course?

A. They can run the same substring check on the item, as `compact.py` does on its summary.
B. They cannot read what the item kept, so a safety fact should not depend on it alone. They should also store the allergy in a file they control and load it into the next request.
C. The allergy is surely lost, because encrypted items drop names and medical facts.
D. The allergy is surely kept, because vendor summaries always keep the facts that matter.

## Question 8

<!-- item: Q8 | outcome: LO-3 | difficulty: standard -->

**Requirement:** The source of truth is the written specification of the capstone. Requirement 3: after compaction, the history is within the 600-token budget (600 or fewer is within, 601 is over) and contains all four facts F1 to F4. Requirement 4: `memory.json` holds F1 and F2, and the first message of a new chat contains both.

Unexecuted teaching sample: no one has run this script. The counts `<n1>` and `<n4s>` are placeholders. The other characters are exact, and the starter `compact.py` is the script that prints them. The truncation lines are left out of this excerpt.

```text
Encoding: o200k_base
History budget: 600 tokens (window 800 minus 200 reserved for the reply)
Original: 30 messages, <n1> tokens, OVER budget
Compaction: 30 -> 5 messages, <n4s> tokens, within budget
  F1 maya: kept
  F2 peanut: LOST
  F3 4 people: kept
  F4 120 euros: kept
Memory: wrote 2 facts to memory.json
New chat: 1 message, F1 and F2 present
RESULT: FAIL (F2 lost after compaction)
```

Does this run meet the specification? Name the requirement that fails, the fact involved, and the line that shows it. Then say whether the cause lies in the history that was sent or in the model, and name one thing this output does not prove.

## Question 9

<!-- item: Q9 | outcome: LO-5 | difficulty: basic -->

`compact.py` writes F1 and F2 to `memory.json`, and the new chat's first message is built from that file. Why does a memory file help keep the allergy fact?

A. The file enlarges the context window, so all 30 messages fit again.
B. The file sits outside the window and costs no window space until the code loads it. The fact no longer depends on what the summary rule keeps.
C. The file records every detail of every chat automatically, so nothing needs to be chosen.
D. The model reads `memory.json` by itself at the start of every new chat, with no code that loads it.

## Question 10

<!-- item: Q10 | outcome: LO-5 | difficulty: stretch -->

**Transfer.** A home-repair assistant chats with a user about one job. Later in the same chat the assistant must summarize older turns to stay within its budget. The user has said four things, in this order:

1. "Today I am replacing the washer in my kitchen tap."
2. "My repair budget for this job is 40 euros."
3. "My name is Sam."
4. "I am allergic to latex, so no latex gloves."

Which of the four belong in a memory file that future chats load, and which can stay in the summary? Give the test you used, in one sentence.
 
## Predict and reflect

**Predict.** Before you run the Step 4 empty-list experiment (`MEMORY_FACTS = []`), write what you expect the last two output lines to say, and why.

**Reflect.** After the step, write what actually happened and whether your prediction held. Neither answer is graded for being right.
