---
course: ai-long-conversations-ug
stage: 01-syllabus
module: n/a
author: curriculum-architect
date: 2026-12-08
outcomes: LO-1 to LO-5
---

# How AI handles long conversations: build a conversation compactor

## Course metadata

- **Audience level:** undergraduate
- **Modules:** 1
- **Total duration:** 90 minutes
- **Session length:** 90 minutes
- **Delivery format:** instructor-led session with slides and a hands-on Python lab; offline after lab Step 0, no API key, no cost
- **Content last verified:** 2026-12-08

## Prerequisites

The learner can already:

- Write and run a short Python script that uses variables, lists, dicts, functions, and loops (confirmed by the human at Gate 0).
- Install a package with `pip` and run a script from a terminal, on Python 3.9 or later (SP-1.4).
- Read and write a small JSON file in Python.
- Use a chat assistant such as ChatGPT or Claude.
- Do basic arithmetic on counts (add, subtract, compare).

The learner is not assumed to have any machine learning background, any LLM API experience, or an API key. Every other term (token, encoding, context window, truncation, summarization, compaction, external memory) is taught from zero.

## Learning outcomes

| ID | Outcome | Applied |
| --- | --- | --- |
| LO-1 | Build the conversation compactor, a Python script that fits a 30-message conversation into a 600-token history budget by summarizing older turns while keeping four named facts | yes |
| LO-2 | Count the tokens in a chat history with tiktoken, naming the encoding, and calculate the history budget left after reserving room for the reply | yes |
| LO-3 | Diagnose a "forgotten" fact by checking whether it is still in the history sent, and explain why a long history can degrade answers even when the fact is present | yes |
| LO-4 | Compare first-in-first-out truncation with summarization on the same history, and predict which named facts each one keeps | yes |
| LO-5 | Decide which facts belong in external memory rather than in a summary, and write them to a memory file that a new chat loads | yes |

Applied: 5 of 5. LO-2 is the one outcome that leans on a tool (tiktoken), and it is tied to the budget concept.

## Capstone

- **Name and pitch:** Conversation compactor. "My script shrinks a long chat to fit the budget and still remembers Maya's peanut allergy."
- **Artifact:** `compact.py`, a Python script that loads a scripted 30-message conversation (`conversation.json`), counts its tokens with tiktoken (`o200k_base`), shows that first-in-first-out truncation loses four named facts, replaces older turns with a deterministic summary plus the four most recent messages verbatim, writes durable facts to `memory.json`, and starts a new chat from that memory file.
- **End state:** Running `python compact.py` offline prints the expected output below, ending `RESULT: PASS`: the compacted history is 5 messages and within 600 tokens by the course counting rule, all four facts F1 to F4 are present in it, and `memory.json` holds F1 and F2, which the new chat's first message contains. A second person can check this by running the script and reading the printed lines.
- **Learner designs:** the keep terms the summarizer uses (which sentences of older user turns survive) and which facts go to `memory.json`. The learner may also change the number of recent messages kept verbatim. Any design passes if it produces the same check lines; the reference design below is the one the deck, quiz, and lab show.
- **Proves outcomes:** LO-1, LO-2, LO-3, LO-4, LO-5

| Module | Adds to the capstone | State when the module ends | Minutes |
| --- | --- | --- | --- |
| M01 | The whole script: token counter and budget (step 1), truncation and fact checks (step 2), summarizing compaction with the keep-term fix (step 3), memory file and new chat (step 4) | `compact.py` prints the expected output and `RESULT: PASS`: 5 messages within 600 tokens, F1 to F4 kept, F1 and F2 in `memory.json` and in the new chat | 40 |

### Fixed capstone data

Every downstream artifact uses exactly this data. Nothing here comes from a model call. The assistant replies in `conversation.json` are simulated, pre-recorded teaching data, and every artifact that shows them labels them "simulated".

1. **Encoding:** tiktoken `o200k_base` (SP-1.4, SP-1.5). Tiktoken counts are the course's measuring stick. They are exact only for OpenAI models that use this encoding; Claude and other vendors count differently (SP-1.7).
2. **Window and budget:** a toy window of 800 tokens, with 200 tokens reserved for the reply (SP-1.9, SP-1.10), so the history budget is 600 tokens. Within budget means a count of 600 or fewer; 601 is over. The deck states that real windows are 200k to 1M tokens (SP-0.2, SP-1.11) and that the course scales the window down so the effect shows in 30 messages.
3. **Course counting rule** (simplified from the Cookbook chat counter, SP-1.8; it omits role-name tokens, and the deck says so):

   ```python
   def count_tokens(messages, enc):
       total = 3  # primes the reply
       for m in messages:
           total += 3 + len(enc.encode(m["content"]))
       return total
   ```

4. **Conversation (`conversation.json`):** a JSON list of exactly 30 dicts `{"role": ..., "content": ...}`, alternating `user` (odd positions 1 to 29) and `assistant` (even positions 2 to 30). Maya plans food for a five-day hiking trip.
   - Message 1 (user), verbatim: `Hi, I'm Maya. I'm planning a five-day hiking trip and need help with food. I am allergic to peanuts, so nothing with peanuts please.`
   - Message 3 (user), verbatim: `There will be 4 people in our group, and our total food budget is 120 euros for the whole trip.`
   - Every other user message: 15 to 30 words. Every assistant message: 50 to 70 words. Plain English only: no URLs, code, emoji, markdown symbols, or non-English text.
   - Messages 5 to 26 cover route, weather, water, stove, and day-by-day meals. Messages 27 to 30 cover the breakfast plan for days four and five.
   - No message except 1 and 3 contains, in any case, `maya`, `peanut`, `allergic`, `4 people`, `120 euros`, `people`, or `budget`.
   - Lab-engineer writes messages 2, 4, and 5 to 30 under these rules. Deck and quiz quote only messages 1 and 3 and the outputs below.
5. **Named facts and their check strings** (case-insensitive substring of the joined `content` of the checked history):

   | Fact | Meaning | Check string |
   | --- | --- | --- |
   | F1 | Name | `maya` |
   | F2 | Peanut allergy | `peanut` |
   | F3 | Group size | `4 people` |
   | F4 | Food budget | `120 euros` |

6. **Truncation:** drop the oldest message, one at a time, until the count is 600 or fewer.
7. **Summarizer (provided in the starter, deterministic, offline):** `summarize(older, keep_terms)` scans only the user messages in `older`, splits each into sentences after `.`, `!`, or `?` followed by whitespace, keeps every sentence that contains any keep term (case-insensitive) in original order, and returns one message: role `system`, content `Summary of earlier turns: ` followed by the kept sentences joined by single spaces. It stands in for a model-written summary and the deck says so.
8. **Compaction:** `[summarize(history[:-4], keep_terms)] + history[-4:]`, one pass, then count.
   - Starter keep terms (planted defect): `["maya", "people", "budget"]`.
   - Reference keep terms (the fix): `["maya", "allergic", "people", "budget"]`.
   - Reference summary content, exact: `Summary of earlier turns: Hi, I'm Maya. I am allergic to peanuts, so nothing with peanuts please. There will be 4 people in our group, and our total food budget is 120 euros for the whole trip.`
   - Starter summary content, exact: `Summary of earlier turns: Hi, I'm Maya. There will be 4 people in our group, and our total food budget is 120 euros for the whole trip.`
9. **Memory:** reference `memory.json` is `{"facts": ["Name: Maya", "Allergic to peanuts"]}`. Reason: name and allergy hold across every future trip; group size and budget belong to this trip, so they stay in the summary. The new chat is one message, role `system`, content exact: `Facts from memory: Name: Maya. Allergic to peanuts.`
10. **Expected output of the finished reference script**, exact except the four counts `<n1>` to `<n4>`:

    ```text
    Encoding: o200k_base
    History budget: 600 tokens (window 800 minus 200 reserved for the reply)
    Original: 30 messages, <n1> tokens, OVER budget
    Truncation: 30 -> <n2> messages, <n3> tokens, within budget
      F1 maya: LOST
      F2 peanut: LOST
      F3 4 people: LOST
      F4 120 euros: LOST
    Compaction: 30 -> 5 messages, <n4> tokens, within budget
      F1 maya: kept
      F2 peanut: kept
      F3 4 people: kept
      F4 120 euros: kept
    Memory: wrote 2 facts to memory.json
    New chat: 1 message, F1 and F2 present
    RESULT: PASS
    ```

    With the starter keep terms, the compaction block prints `F2 peanut: LOST` and the last line is `RESULT: FAIL (F2 lost after compaction)`. `RESULT: PASS` requires compaction within budget, F1 to F4 kept after compaction, and F1 and F2 in the new chat.
11. **Why the verdict lines are fixed although the counts are not.** No one has run this script, so `<n1>` to `<n4>` stay as placeholders and no artifact may print an invented number. The lines hold by construction, from two bounds:
    - Lower bound: English tokens commonly range from one character to one word (SP-1.3), so each word costs at least one token (my inference from that claim). Messages 5 to 30 alone then cost at least 926 tokens with overhead (13 user messages of 15 or more words, 13 assistant messages of 50 or more, 3 per message, 3 for the reply). That is over 600 on its own, so `<n1>` is over budget and truncation always drops messages 1 to 4, losing F1 to F4.
    - Upper bound, a planning assumption and not a sourced figure: plain English costs at most 2 tokens per word. The reference compacted history is a 37-word summary plus messages 27 to 30, so it costs at most 492 tokens, within 600.
    - A human run fills the four counts and confirms the upper bound; the revision log records it.

### Assumptions the human approves at Gate 1

1. **tiktoken setup is online, once.** tiktoken downloads each encoding's vocabulary file on first use and caches it (SP-1.6). Lab Step 0 (setup, five minutes, online) installs tiktoken and loads `o200k_base` once to fill the cache. Everything after Step 0 runs offline, with no API key and no cost. This is the producer's provisional decision; the human may override it, for example by shipping the cache file with the starter.
2. **No Claude tokenizer.** The course does not use Anthropic's token counting endpoint, which needs an API key (SP-1.7). The deck states that counts differ across vendors and encodings (SP-1.3, SP-1.7).
3. **The 2-tokens-per-word ceiling** in item 11 is a planning assumption that a human run should confirm.

## Module breakdown

### M01: Compact a 30-message conversation without losing the facts that matter

- **Outcomes:** LO-1, LO-2, LO-3, LO-4, LO-5
- **Concepts (taught in this order):** (1) tokens and the context window, (2) truncation versus summarization, (3) memory outside the window.
- **Running case:** Maya's simulated hiking-trip chat has 30 messages, and the next request must fit a 600-token history budget. The task: shrink the history so the next answer still knows who Maya is, her peanut allergy, her group size, and her food budget. What happens: the full history counts over budget; first-in-first-out truncation brings it within budget but drops messages 1 to 4, so all four facts print `LOST`. Failure: compaction with the starter keep terms brings the history within budget but prints `F2 peanut: LOST` and `RESULT: FAIL`, because the summarizer was never told to keep the allergy sentence (SP-1.22). The diagnosis checks whether the fact is in the history sent; it is not, so the cause is the summary rule, not the model. Verified result: with `allergic` added to the keep terms, the compacted history is 5 messages within 600 tokens, F1 to F4 are kept, and the script prints `RESULT: PASS`. Source of truth: a written specification, the capstone spec above (history within 600 tokens by the course counting rule with `o200k_base`; F1 to F4 present after compaction; F1 and F2 in the new chat).

| Topic | Depth | Minutes | Lab step or quiz item |
| --- | --- | --- | --- |
| What a token is, and why counts differ by encoding and vendor (SP-1.1, SP-1.2, SP-1.3, SP-1.7) | explain | 4 | Q1 |
| Count tokens with tiktoken `o200k_base`, naming the encoding, with a decode round trip (SP-1.2, SP-1.4, SP-1.5) | practise | 5 | Lab step 1, Q1 |
| Budget arithmetic: window minus reply reserve, plus per-message overhead (SP-1.8, SP-1.9, SP-1.10) | practise | 5 | Lab step 1, Q2 |
| Stateless requests: the client resends the history and it is billed again each turn (SP-0.4, SP-1.12, SP-1.13) | explain | 3 | Q3 |
| Why long inputs degrade: Lost in the Middle and Context Rot, and where they disagree on position (SP-0.1, SP-1.14, SP-1.15, SP-1.17, SP-1.19) | explain | 5 | Q4, Q8 |
| Attention cost grows with the square of length (SP-0.15) | mention | 1 | none |
| Models also get less reliable over many turns (SP-1.20) | mention | 1 | none |
| First-in-first-out truncation and which facts it drops (SP-1.13) | practise | 8 | Lab step 2, Q5 |
| Summarize older turns with keep terms and keep the 4 most recent messages verbatim (SP-0.3, SP-1.21, SP-1.22, SP-1.24) | practise | 10 | Lab step 3, Q6 |
| Diagnose the lost fact: is it in the history sent, and which rule removed it? (SP-1.22) | practise | 5 | Lab step 3, Q8 |
| Vendor compaction compared: readable summary block versus opaque item (SP-1.21, SP-1.23) | explain | 4 | Q7 |
| A focused history can give better answers than a cluttered one (SP-1.18) | explain | 2 | Q4 |
| Write durable facts to a memory file and load it into a new chat (SP-1.25, SP-1.26) | practise | 7 | Lab step 4, Q9, Q10 |
| Consumer memory: a selective store separate from the window (SP-0.8, SP-0.9, SP-1.28, SP-1.29) | explain | 3 | Q9 |
| Retrieval brings in only relevant passages (SP-1.27) | mention | 1 | none |
| Memory tiers modelled on an operating system (SP-0.7) | mention | 1 | none |

Practise minutes: 40 of 50 hands-on minutes. The other 10 are Step 0 (setup, five minutes) and the debrief (five minutes). Lab step times: Step 0 5, step 1 10, step 2 8, step 3 15, step 4 7, debrief 5, total 50.

**Time budget:** narration 25 min, hands-on 50 min, checkpoints 8 min, discussion 7 min.
Total 90 min. Narration word budget: 3250.

**Assessment:** quiz-m01, 10 items, Q1 to Q10 as mapped above. **Lab:** lab-m01.

## Alignment table

| Outcome | Module | Practise topic | Quiz | Lab |
| --- | --- | --- | --- | --- |
| LO-1 | M01 | Summarize older turns with keep terms and keep the 4 most recent messages verbatim | Q6 | steps 1 to 4 |
| LO-2 | M01 | Count tokens with tiktoken `o200k_base`; budget arithmetic | Q1, Q2 | step 1 |
| LO-3 | M01 | Diagnose the lost fact | Q3, Q4, Q8 | steps 2 and 3 |
| LO-4 | M01 | First-in-first-out truncation; summarize older turns | Q5, Q6, Q7 | steps 2 and 3 |
| LO-5 | M01 | Write durable facts to a memory file and load it into a new chat | Q9, Q10 | step 4 |

## Out of scope

| Item | Why |
| --- | --- |
| Live API calls to any model | Gate 0 decision: offline lab, no API key, no cost |
| Model-written summaries | Same decision; a deterministic summarizer stands in, and the deck says so |
| Exact Claude token counts | Need Anthropic's counting endpoint and a key (SP-1.7); tiktoken is the proxy |
| Hands-on use of vendor compaction APIs | Need keys and are in beta (SP-0.3, SP-1.21, SP-1.23); taught at explain depth only |
| Transformer and attention internals | Need linear algebra; the n squared cost stays at mention depth (SP-0.15) |
| Building retrieval with a vector index | A course of its own; retrieval stays at mention depth (SP-1.27) |
| Claims that ChatGPT or claude.ai silently summarize or drop older turns | Not established by any source (SP-U2); Anthropic says only that interfaces "can" manage the window first in, first out (SP-1.13) |
| Multi-agent systems and production context engineering | Competitor territory and beyond a one-session introduction (SP-0.12, SP-0.13) |

## Rot watch

| Item | Where it appears | Source |
| --- | --- | --- |
| Context window sizes (Claude 1M and 200k, Gemini 1M) | Deck concept 1, the slide on real versus toy windows | SP-0.2, SP-1.11 |
| Claude tokenizer change and the "about 30 percent more tokens" figure | Deck concept 1 notes, lab step 1 interpretation | SP-1.7 |
| tiktoken version 0.14.0, `o200k_base`, and the model mapping | Lab Step 0, starter code, capstone counting rule | SP-1.4, SP-1.5 |
| tiktoken first-use download and cache variables | Lab Step 0 and troubleshooting table | SP-1.6 |
| Cookbook per-message overhead of 3 tokens | Capstone counting rule, lab step 1 | SP-1.8 |
| Anthropic compaction beta headers, 150,000 default trigger, 50,000 minimum | Deck concept 2 vendor slide | SP-0.3, SP-1.21, SP-1.22 |
| OpenAI compaction parameters and opaque item | Deck concept 2 vendor slide, Q7 | SP-1.23 |
| Consumer memory features, plans, and controls | Deck concept 3, Q9 | SP-0.8, SP-0.9, SP-1.28, SP-1.29 |
| Degradation research on older models | Deck concept 1 evidence slides, Q4; keep study dates on slides | SP-1.14 to SP-1.20 |
| Memory tool type `memory_20250818` | Deck concept 3, if named | SP-1.25 |

## Revision log

| Date | Change | Driven by |
| --- | --- | --- |
| 2026-12-08 | First draft | n/a |
