---
course: ai-long-conversations-ug
stage: 03-assessments/instructor
module: 01
author: assessment-designer
date: 2026-12-08
outcomes: LO-1, LO-2, LO-3, LO-4, LO-5
---

# TA feedback pack: module 01

Safe for the ta-agent. Contains criteria and misconception explanations only. No literal answers,
no solutions, no answer letters. Write it assuming a student will read it. A human instructor marks
the quiz and the lab. This pack helps a TA coach a learner. It does not grade anything.

## What each quiz item measures

| Item | Outcome | What it checks | Common confusion, explained without the answer |
| --- | --- | --- | --- |
| Q1 | LO-2 | Reading a token count and knowing what it is a count of | A token is a piece of a fixed vocabulary, not a word. Ask which encoding produced the number, and what the counting rule adds on top of the text. |
| Q2 | LO-2 | Budget arithmetic from the toy window and the reply reserve, and the edge case at the limit | The reply shares the window with the history. Reread what the script compares, and whether the comparison includes the limit itself. |
| Q3 | LO-3 | Tracing a "forgotten" fact back to what the request held | Chat apps feel continuous, so learners credit the model with a memory. Ask what a single request contains, and who builds it. |
| Q4 | LO-3 | Explaining why a long history can hurt answers when the fact is present | Learners blend two research results. Reread what each study held fixed and what it varied, and what each one claims about position. |
| Q5 | LO-4 | Predicting what first-in-first-out truncation keeps | Truncation reads no content. Ask which messages come first in the list, and how many must go before the count reaches the limit. |
| Q6 | LO-1 | Applying the keep-term rule by hand to messages 1 and 3 | The rule works on sentences, not on whole messages and not on single words. Split each message into sentences first, then test each sentence against the terms. |
| Q7 | LO-4 | Comparing a readable summary with an unreadable one, and what that means for checking a fact | Learners treat "unreadable" and "lossy" as the same thing. Ask what you can check in each case, and what you cannot. |
| Q8 | LO-3 | Judging output against a written requirement, and locating the cause | Learners test every printed line against the requirement, including lines the requirement does not cover. Reread which block the requirement is about. Then ask whether the model ran at all in this lab. |
| Q9 | LO-5 | Explaining what a memory file does for a fact | The word "memory" is shared by products and by this script, and the two work differently. Ask what in the script puts the file's text into the next request. |
| Q10 | LO-5 | Using the course's test for memory versus summary in a new setting | Learners copy the position or the names of the capstone facts. Ask what question the lab used to decide, then apply that question to each of the four statements. |

## Lab rubric criteria

Mark each as observed or not observed. A person checks them by running the script, reading the
files, and reading the learner's notes.

- Step 1: the learner's notes name the encoding `o200k_base` next to every token count they report.
- Step 1: the learner's written prediction of the history budget, written before the run, is a number with the arithmetic shown.
- Step 1: `check_tokens.py` printed three lines, and the learner can point to which line is the decode round trip.
- Step 2: the learner's written prediction for each of F1 to F4 exists in their notes before the Truncation block was read, and the notes give a message number for where each fact lives.
- Step 3: the learner ran `diagnose.py` and recorded its output line, and the notes state whether the missing fact was in the original history.
- Step 3: the learner's notes name the rule that removed the fact, and name something other than the model.
- Step 3: the submitted `compact.py` has a `KEEP_TERMS` list that differs from the starter, and each added term is lowercase and appears in a sentence of message 1 or 3.
- Step 3: running `python compact.py` prints no `LOST` in the Compaction block and ends in `RESULT: PASS`.
- Step 3: the printed Compaction line says `5 messages` and `within budget`.
- Step 4: the learner's notes give one reason for each fact they chose to store or not store, in terms of what stays true later.
- Step 4: the learner ran the empty-list experiment and the notes show the failing last line.
- Step 4: `memory.json` opens as valid JSON with a `facts` list, and the joined text of the list contains `maya` and `peanut` in any case.
- Step 4: the last two output lines are the new-chat line reporting F1 and F2 present, and `RESULT: PASS`.
- Whole lab: no invented numbers in the notes. Every token count quoted came from the learner's own run.
- Debrief: the learner states the source of truth for the planted defect as a written specification, and names the requirement it broke.

## Hints that do not give the answer

- Q1: "What does `len(enc.encode(text))` count, and what does the course counting rule add around it?"
- Q2: "What is the script comparing the count against, and does that comparison include the limit?"
- Q3: "What exactly is in one request? Who writes the list that goes into it?"
- Q4: "In the study, what stayed the same between the short prompt and the long prompt? What changed?"
- Q5: "Which messages sit first in the list? Can the loop stop before they are gone?"
- Q6: "Write each sentence of message 1 on its own line. For each one, does it contain any term on the list?"
- Q7: "Which of the two summaries can you search for a word? What do you have left to rely on when you cannot?"
- Q8: "Which block does the requirement talk about? Was a model called anywhere in this lab?"
- Q9: "In `compact.py`, which line reads the file? What would happen without that line?"
- Q10: "What question did the lab ask about each fact before choosing memory or summary? Ask it of each of these four."
- Step 2: "Which message numbers does the loop remove first? Count how many must go before the total can reach the limit."
- Step 3: "Is the fact in the history after compaction? Copy the sentence of message 1 that holds it. Which word in that sentence could become a keep term?"
- Step 3, if a learner adds a very common word: "What happened to the token count? What does the budget say about it?"
- Step 4: "Which of these facts would still be true on a different trip? Which only matter for this one?"
- Any step: "Write down what you expect before you run it. What did you see instead?"
