---
course: ai-long-conversations-ug
stage: 04-labs
module: 01
author: lab-engineer
date: 2026-12-08
outcomes: LO-1, LO-2, LO-3, LO-4, LO-5
---

# Compact a 30-message conversation without losing the facts that matter

## What problem this lab solves

**Purpose:** This lab trains you to shrink a long chat history so it fits a fixed token budget, and to check that the facts you care about survived. You work on a Python script, `compact.py`, with no API key and no cost.

**Context:** You have probably had a chat assistant "forget" something you told it early on. The usual reaction is to blame the model, or to wish for a bigger context window. Both reactions skip the first question: was the fact still in the text that was sent? In this lab you answer that question with a check you can run, and you fix a summarizer that quietly drops a safety fact.

**Core skill being trained:** Diagnosing a "forgotten" fact by checking whether it is in the history that was sent, then fixing the rule that removed it.

The learner will be able to:

- Build the conversation compactor, a script that fits a 30-message history into a 600-token budget by summarizing older turns while keeping four named facts (LO-1)
- Count the tokens in a chat history with tiktoken, name the encoding, and calculate the history budget left after reserving room for the reply (LO-2)
- Diagnose a "forgotten" fact by checking whether it is in the history sent, and explain why a long history can degrade answers even when the fact is present (LO-3)
- Compare first-in-first-out truncation with summarization on the same history, and predict which named facts each one keeps (LO-4)
- Decide which facts belong in external memory rather than in a summary, and write them to a memory file that a new chat loads (LO-5)

**Final deliverable:** A folder on your machine with a working `compact.py`, `conversation.json`, and a `memory.json` that the script wrote. Running `python compact.py` offline prints the expected output below and ends with `RESULT: PASS`. Anyone can check it by running the script and reading the printed lines.

## How the steps work together

| Step | Title | Minutes |
| --- | --- | --- |
| 0 | Set up and verify | 5 |
| 1 | Count tokens and calculate the history budget | 10 |
| 2 | Truncate the history and check four facts | 8 |
| 3 | Diagnose the lost fact and fix the summarizer | 15 |
| 4 | Choose what goes to memory and start a new chat | 7 |
| 5 | Debrief | 5 |

Step times sum to 50 minutes against the module's 50 hands-on minutes in the syllabus.

## Written specification and planted defect

Read this before you run anything. The specification below is the source of truth for every pass or fail verdict in this lab.

**Written specification (the capstone spec):**

1. Tokens are counted with tiktoken `o200k_base` and the course counting rule in Data 2.
2. The toy window is 800 tokens and 200 are reserved for the reply, so the history budget is 600 tokens. A count of 600 or fewer is within budget. A count of 601 is over.
3. After compaction, the history is within budget and contains all four facts F1 to F4.
4. `memory.json` holds F1 and F2, and the first message of a new chat contains both.

**Planted defect:** The starter `compact.py` has one defect, in how the summary rule is configured (the `KEEP_TERMS` list near the top of the file). As shipped, the compacted history breaks requirement 3 for one of the four facts. This paragraph does not say which fact or which term. Find out in Step 3 by checking. Data 3 (the full fix) and Data 4 (the expected outputs, including the failing Variants B and C) are answer keys that sit in the lab data for reference. Do not open them before the step that uses them: Data 4 Variant A only after Step 1, Variants B and C only after your own prediction in Step 3 and Step 4, and Data 3 only after Step 3.

**Requirement it violates:** Requirement 3 of the written specification above: after compaction, F1 to F4 are all present.

**Source of truth:** A written specification: the capstone spec above.

## Lab data

Everything the lab uses is on this page. Nothing comes from a model call. The assistant replies in `conversation.json` are simulated, pre-recorded teaching data. A "simulated" reply is text written by the course authors to look like an assistant reply.

### Data 1 - conversation.json (simulated conversation, 30 messages)

Save this as `conversation.json`. It is a list of exactly 30 messages. Each message is a dict with a `role` and a `content`. Odd positions (1 to 29) are `user` and even positions (2 to 30) are `assistant`. Maya plans food for a five-day hiking trip. Messages 1 and 3 hold the four facts. No other message contains the words `maya`, `peanut`, `allergic`, `people`, or `budget`, and none contains `4 people` or `120 euros`.

```json
[
  {"role": "user", "content": "Hi, I'm Maya. I'm planning a five-day hiking trip and need help with food. I am allergic to peanuts, so nothing with peanuts please."},
  {"role": "assistant", "content": "Nice to meet you, and a five day hike is a great plan. Good food keeps energy steady on long walking days. I will keep your dietary limits in mind for every suggestion. To help, tell me how many travelers are going and how much you can spend on food. Then we can plan each day step by step."},
  {"role": "user", "content": "There will be 4 people in our group, and our total food budget is 120 euros for the whole trip."},
  {"role": "assistant", "content": "That is a workable plan for a small group. Over five days you will want light food that packs well and gives steady energy. Think oats, rice, pasta, tinned fish, cheese, dried fruit, and bread. We can also plan a few simple treats. Next, tell me about the route so we can match meals to the effort."},
  {"role": "user", "content": "The route is a loop through the mountains, about ten kilometers each day, with two steep climbs on the second and third days."},
  {"role": "assistant", "content": "Ten kilometers with steep climbs is a solid effort, so plan on food with plenty of energy. Aim for a hearty dinner, a filling breakfast, and snacks you can eat while walking. Dried fruit, seeds, cheese, and flat bread all travel well. Keep the snacks in a pocket so you never have to stop and unpack."},
  {"role": "user", "content": "The weather in the mountains can change fast at the end of summer, so how should I protect our food from rain?"},
  {"role": "assistant", "content": "Pack every meal in sealed bags and put them inside one waterproof liner in your pack. Wet bread and pasta spoil quickly, so keep those on top where you can check them. Expect cool mornings, mild afternoons, and sudden storms. Plan hot breakfasts and dinners for cold days, and cold lunches that need no cooking when the rain arrives."},
  {"role": "user", "content": "Where can we find drinking water along the way, and how much should each of us carry when we leave camp?"},
  {"role": "assistant", "content": "Streams and mountain huts are the usual sources, but check your map before each day. Carry at least two liters per person when you leave camp, and more on the steep days. Treat all stream water with a filter or tablets before drinking. A small collapsible bottle is handy for refilling at midday without taking off your pack."},
  {"role": "user", "content": "We own one small gas stove. Is that enough to cook for the whole group, or should we bring a second one?"},
  {"role": "assistant", "content": "One small stove is enough if every dinner is a single pot meal. Boil water first, add the food, and let it sit covered so it cooks with less fuel. Bring one fuel canister for the first three days and check its weight before you leave. A lighter and a spare box of matches should travel in separate bags."},
  {"role": "user", "content": "Let us plan the first day. We reach camp late, so what is a quick dinner we can cook in one pot?"},
  {"role": "assistant", "content": "For the first night, try pasta with olive oil, dried tomatoes, and grated hard cheese. It cooks in ten minutes and uses little fuel. Add a handful of dried herbs for flavor and a pinch of salt to replace what you lose by sweating. Eat it hot while you are still warm from the walk, then wash the pot right away."},
  {"role": "user", "content": "What should we eat for lunch on the trail on the second day, when we will not want to cook?"},
  {"role": "assistant", "content": "A cold lunch works well here. Spread soft cheese or hummus on flat bread, add sliced cucumber, and roll it up. Pack a boiled egg for each person and a piece of fruit. Eat in the shade at a flat spot near water, rest for twenty minutes, and then start the afternoon climb slowly so your legs stay fresh."},
  {"role": "user", "content": "For the second night we will be tired after the climb. Can you suggest a warm dinner that needs very little work?"},
  {"role": "assistant", "content": "Try instant rice with a handful of dried vegetables stirred in, plus a can of beans. Heat the water, pour it over the rice, cover the pot, and wait ten minutes. Add a spoonful of olive oil for extra energy. This meal needs one pot and one spoon, so cleanup takes almost no time before you crawl into the tent."},
  {"role": "user", "content": "On day three the weather should be warm. What snacks keep well in the heat and give us energy for the long afternoon?"},
  {"role": "assistant", "content": "Hard cheese and cured sausage keep well without a fridge for several days. Dried apricots, raisins, and crackers add quick sugar and salt. Avoid chocolate in the heat unless you keep it deep inside your pack. Eat a small snack every hour rather than one big one, because steady eating prevents the sudden tiredness that hits on long hot climbs."},
  {"role": "user", "content": "How do we keep the food safe from animals at night, and where should we store it when we sleep?"},
  {"role": "assistant", "content": "Never keep food inside the tent. Seal everything in one bag and hang it from a branch, or use a locked container if the area has bears. Place it well away from where you sleep and cook, ideally downwind. Wash your pot and spoons before dark, and pour the rinse water far from camp so smells do not draw animals."},
  {"role": "user", "content": "Day four is the longest walk. Can you suggest a hearty lunch that still travels well and is easy to prepare?"},
  {"role": "assistant", "content": "Make a wrap with flat bread, canned tuna, olives, and a little mustard. Pack the tuna in a sealed bag so it cannot leak. Add sliced pepper for crunch and a squeeze of lemon for freshness. Pair it with a handful of dried fruit and a salty snack, and eat it in two halves, one at midday and one later."},
  {"role": "user", "content": "We will finish the trip on day five near a village. Should we save any food for the last evening?"},
  {"role": "assistant", "content": "Plan to finish nearly all your food by the afternoon of day five, and keep one light meal as a safety reserve. If weather delays you, that meal covers the gap. Any food you do not eat can be carried out or shared. Never leave scraps behind, because even small leftovers harm wildlife and spoil the trail for later visitors."},
  {"role": "user", "content": "Now let us plan breakfast for day four. We want something warm that gives lasting energy before the long walk."},
  {"role": "assistant", "content": "Cook oatmeal with water, a spoonful of honey, and a handful of raisins. Stir in a little powdered milk for creaminess. Prepare it while you pack up the tent so the oats can soak and soften. Finish with a hot drink, and eat slowly, because a good breakfast on the longest day helps you walk strongly until midday."},
  {"role": "user", "content": "What about the last morning on day five? We want a quick breakfast so we can leave camp early and catch the bus."},
  {"role": "assistant", "content": "On the last morning keep it simple. Eat bread with cheese and jam, and finish any fruit you have left. Boil water only for a hot drink, which saves fuel and time. Pack the stove first, then the tent, and walk out with an empty food bag. Enjoy the trip, and have a safe journey home."}
]
```

The four named facts, each checked as a case-insensitive substring of the joined `content` of the history being checked:

| Fact | Meaning | Check string |
| --- | --- | --- |
| F1 | Name | `maya` |
| F2 | Peanut allergy | `peanut` |
| F3 | Group size | `4 people` |
| F4 | Food budget | `120 euros` |

### Data 2 - compact.py starter (with the planted defect)

Save this as `compact.py`. It is complete and runs as it stands. The course counting rule in `count_tokens` is simplified from the OpenAI Cookbook chat counter (SP-1.8). It adds three tokens per message and three to prime the reply. It leaves out the role-name tokens a real chat request adds, so treat the count as an estimate.

The summarizer is deterministic and offline. It stands in for a summary a model would write. It scans only the user messages in the older part of the history, splits each into sentences after `.`, `!`, or `?` followed by whitespace, and keeps every sentence that contains a keep term, ignoring case. It returns one message with role `system`. A system message carries instructions or context from the program rather than from the user.

```python
import json
import re

import tiktoken

ENCODING_NAME = "o200k_base"
WINDOW = 800
RESERVED = 200
BUDGET = WINDOW - RESERVED
KEEP_RECENT = 4

# A sentence of an older user message is kept if it contains any of these terms.
KEEP_TERMS = ["maya", "people", "budget"]

# Facts written to memory.json and loaded into a new chat (Step 4).
MEMORY_FACTS = ["Name: Maya", "Allergic to peanuts"]

FACTS = [
    ("F1", "maya"),
    ("F2", "peanut"),
    ("F3", "4 people"),
    ("F4", "120 euros"),
]


def count_tokens(messages, enc):
    total = 3  # primes the reply
    for m in messages:
        total += 3 + len(enc.encode(m["content"]))
    return total


def label(tokens):
    return "within budget" if tokens <= BUDGET else "OVER budget"


def truncate(history, enc, budget):
    kept = list(history)
    while count_tokens(kept, enc) > budget:
        kept.pop(0)  # first in, first out: drop the oldest message
    return kept


def summarize(older, keep_terms):
    kept = []
    for m in older:
        if m["role"] != "user":
            continue
        for sentence in re.split(r"(?<=[.!?])\s+", m["content"].strip()):
            if any(term.lower() in sentence.lower() for term in keep_terms):
                kept.append(sentence)
    return {"role": "system", "content": "Summary of earlier turns: " + " ".join(kept)}


def fact_present(history, check):
    text = " ".join(m["content"] for m in history).lower()
    return check in text


def report_facts(history):
    lost = []
    for fact_id, check in FACTS:
        present = fact_present(history, check)
        print(f"  {fact_id} {check}: {'kept' if present else 'LOST'}")
        if not present:
            lost.append(fact_id)
    return lost


def main():
    enc = tiktoken.get_encoding(ENCODING_NAME)
    with open("conversation.json", encoding="utf-8") as f:
        history = json.load(f)

    print(f"Encoding: {ENCODING_NAME}")
    print(f"History budget: {BUDGET} tokens (window {WINDOW} minus {RESERVED} reserved for the reply)")

    n1 = count_tokens(history, enc)
    print(f"Original: {len(history)} messages, {n1} tokens, {label(n1)}")

    truncated = truncate(history, enc, BUDGET)
    n3 = count_tokens(truncated, enc)
    print(f"Truncation: {len(history)} -> {len(truncated)} messages, {n3} tokens, {label(n3)}")
    report_facts(truncated)

    summary = summarize(history[:-KEEP_RECENT], KEEP_TERMS)
    compacted = [summary] + history[-KEEP_RECENT:]
    n4 = count_tokens(compacted, enc)
    print(f"Compaction: {len(history)} -> {len(compacted)} messages, {n4} tokens, {label(n4)}")
    lost = report_facts(compacted)

    with open("memory.json", "w", encoding="utf-8") as f:
        json.dump({"facts": MEMORY_FACTS}, f)
    print(f"Memory: wrote {len(MEMORY_FACTS)} facts to memory.json")

    with open("memory.json", encoding="utf-8") as f:
        facts = json.load(f)["facts"]
    new_chat = [{"role": "system", "content": "Facts from memory: " + " ".join(fact + "." for fact in facts)}]
    both = fact_present(new_chat, FACTS[0][1]) and fact_present(new_chat, FACTS[1][1])
    if both:
        print(f"New chat: {len(new_chat)} message, F1 and F2 present")
    else:
        print(f"New chat: {len(new_chat)} message, F1 and F2 not both present")

    problems = []
    if n4 > BUDGET:
        problems.append("compaction over budget")
    for fact_id in lost:
        problems.append(f"{fact_id} lost after compaction")
    if not both:
        problems.append("F1 or F2 missing from new chat")
    if problems:
        print("RESULT: FAIL (" + ", ".join(problems) + ")")
    else:
        print("RESULT: PASS")


if __name__ == "__main__":
    main()
```

### Data 3 - compact.py finished reference

The finished file is identical to the starter except for one line. Only the `KEEP_TERMS` line changes. The reference keep terms are:

```python
KEEP_TERMS = ["maya", "allergic", "people", "budget"]
```

Here is the full finished file, so a reader can run it without comparing two files. Do not open this section until you have finished Step 3.

```python
import json
import re

import tiktoken

ENCODING_NAME = "o200k_base"
WINDOW = 800
RESERVED = 200
BUDGET = WINDOW - RESERVED
KEEP_RECENT = 4

# A sentence of an older user message is kept if it contains any of these terms.
KEEP_TERMS = ["maya", "allergic", "people", "budget"]

# Facts written to memory.json and loaded into a new chat (Step 4).
MEMORY_FACTS = ["Name: Maya", "Allergic to peanuts"]

FACTS = [
    ("F1", "maya"),
    ("F2", "peanut"),
    ("F3", "4 people"),
    ("F4", "120 euros"),
]


def count_tokens(messages, enc):
    total = 3  # primes the reply
    for m in messages:
        total += 3 + len(enc.encode(m["content"]))
    return total


def label(tokens):
    return "within budget" if tokens <= BUDGET else "OVER budget"


def truncate(history, enc, budget):
    kept = list(history)
    while count_tokens(kept, enc) > budget:
        kept.pop(0)  # first in, first out: drop the oldest message
    return kept


def summarize(older, keep_terms):
    kept = []
    for m in older:
        if m["role"] != "user":
            continue
        for sentence in re.split(r"(?<=[.!?])\s+", m["content"].strip()):
            if any(term.lower() in sentence.lower() for term in keep_terms):
                kept.append(sentence)
    return {"role": "system", "content": "Summary of earlier turns: " + " ".join(kept)}


def fact_present(history, check):
    text = " ".join(m["content"] for m in history).lower()
    return check in text


def report_facts(history):
    lost = []
    for fact_id, check in FACTS:
        present = fact_present(history, check)
        print(f"  {fact_id} {check}: {'kept' if present else 'LOST'}")
        if not present:
            lost.append(fact_id)
    return lost


def main():
    enc = tiktoken.get_encoding(ENCODING_NAME)
    with open("conversation.json", encoding="utf-8") as f:
        history = json.load(f)

    print(f"Encoding: {ENCODING_NAME}")
    print(f"History budget: {BUDGET} tokens (window {WINDOW} minus {RESERVED} reserved for the reply)")

    n1 = count_tokens(history, enc)
    print(f"Original: {len(history)} messages, {n1} tokens, {label(n1)}")

    truncated = truncate(history, enc, BUDGET)
    n3 = count_tokens(truncated, enc)
    print(f"Truncation: {len(history)} -> {len(truncated)} messages, {n3} tokens, {label(n3)}")
    report_facts(truncated)

    summary = summarize(history[:-KEEP_RECENT], KEEP_TERMS)
    compacted = [summary] + history[-KEEP_RECENT:]
    n4 = count_tokens(compacted, enc)
    print(f"Compaction: {len(history)} -> {len(compacted)} messages, {n4} tokens, {label(n4)}")
    lost = report_facts(compacted)

    with open("memory.json", "w", encoding="utf-8") as f:
        json.dump({"facts": MEMORY_FACTS}, f)
    print(f"Memory: wrote {len(MEMORY_FACTS)} facts to memory.json")

    with open("memory.json", encoding="utf-8") as f:
        facts = json.load(f)["facts"]
    new_chat = [{"role": "system", "content": "Facts from memory: " + " ".join(fact + "." for fact in facts)}]
    both = fact_present(new_chat, FACTS[0][1]) and fact_present(new_chat, FACTS[1][1])
    if both:
        print(f"New chat: {len(new_chat)} message, F1 and F2 present")
    else:
        print(f"New chat: {len(new_chat)} message, F1 and F2 not both present")

    problems = []
    if n4 > BUDGET:
        problems.append("compaction over budget")
    for fact_id in lost:
        problems.append(f"{fact_id} lost after compaction")
    if not both:
        problems.append("F1 or F2 missing from new chat")
    if problems:
        print("RESULT: FAIL (" + ", ".join(problems) + ")")
    else:
        print("RESULT: PASS")


if __name__ == "__main__":
    main()
```

The summaries this code builds, exact (derived by hand from the sentence rule and Data 1):

- Reference summary content: `Summary of earlier turns: Hi, I'm Maya. I am allergic to peanuts, so nothing with peanuts please. There will be 4 people in our group, and our total food budget is 120 euros for the whole trip.`
- Starter summary content: `Summary of earlier turns: Hi, I'm Maya. There will be 4 people in our group, and our total food budget is 120 euros for the whole trip.`
- Reference `memory.json`: `{"facts": ["Name: Maya", "Allergic to peanuts"]}`
- New chat first message from the reference memory: `Facts from memory: Name: Maya. Allergic to peanuts.`

### Data 4 - Expected output

No one has run this script, so the counts are placeholders. `<n1>` is the token count of the full history, `<n2>` and `<n3>` are the message count and token count after truncation, `<n4>` is the token count of the compacted history, and `<n4s>` is the same count for the starter's shorter summary. Your run prints real numbers in their place. Every other character below is exact.

Unexecuted teaching sample: no one has run this step.

**Variant A - finished reference script, passing:**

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

**Variant B - starter script, failing (planted defect present):**

```text
Encoding: o200k_base
History budget: 600 tokens (window 800 minus 200 reserved for the reply)
Original: 30 messages, <n1> tokens, OVER budget
Truncation: 30 -> <n2> messages, <n3> tokens, within budget
  F1 maya: LOST
  F2 peanut: LOST
  F3 4 people: LOST
  F4 120 euros: LOST
Compaction: 30 -> 5 messages, <n4s> tokens, within budget
  F1 maya: kept
  F2 peanut: LOST
  F3 4 people: kept
  F4 120 euros: kept
Memory: wrote 2 facts to memory.json
New chat: 1 message, F1 and F2 present
RESULT: FAIL (F2 lost after compaction)
```

**Variant C - reference keep terms with `MEMORY_FACTS = []` (Step 4 experiment).** Lines 1 to 12 match Variant A. The last four lines are:

```text
Memory: wrote 0 facts to memory.json
New chat: 1 message, F1 and F2 not both present
RESULT: FAIL (F1 or F2 missing from new chat)
```

The verdict lines hold whatever the counts are. Two bounds from the data rules explain why (SP-1.3 for the lower bound, which is an inference, and a planning assumption for the upper bound):

- Lower bound: each word costs at least one token. Messages 5 to 30 alone have 13 user messages of at least 15 words and 13 assistant messages of at least 50 words. With three tokens of overhead per message and three for the reply, that is at least 926 tokens. So `<n1>` is over 600, and truncation must drop messages 1 to 4 and then at least one more. That is why all four facts print `LOST` after truncation, and why `<n2>` is 25 or fewer.
- Upper bound (a planning assumption, not a sourced figure): plain English costs at most two tokens per word. The reference compacted history is a 37-word summary plus messages 27 to 30, so it costs at most 492 tokens. A human run should confirm this.

## Guidance and tools

**Primary tooling:** Python 3.9 or later and tiktoken 0.14.0 (`pip install tiktoken==0.14.0`). tiktoken is OpenAI's open-source tokenizer library (SP-1.4). The encoding is `o200k_base`. An encoding is a named vocabulary file plus the rules for splitting text into tokens (SP-1.5). You need a terminal, a text editor, and a folder named `compactor`. You need no API key and no account. Step 0 is the only step that needs the internet, because tiktoken downloads each vocabulary file the first time it loads and then caches it (SP-1.6).

**Key concepts from the lecture:**

- Concept 1, tokens and the context window. A token is a piece of text from a fixed vocabulary, roughly four characters of English (SP-1.1). The context window is the most tokens one request can hold, and the model's reply uses part of it (SP-1.9, SP-1.10). Counts differ by encoding and vendor, so always name the encoding (SP-1.3, SP-1.7). Chat requests are stateless, so the client resends the history each turn (SP-0.4).
- Concept 2, truncation versus summarization. Truncation (first in, first out) drops the oldest messages first (SP-1.13). Summarization replaces older turns with a shorter summary and keeps recent turns word for word. Only what the summary rule keeps survives (SP-1.22).
- Concept 3, memory outside the window. Durable facts go to a file that a new chat loads, so they do not use window space until read (SP-1.25, SP-1.26).

### Step 0 - Set up and verify

**Purpose:** Install tiktoken and download the `o200k_base` vocabulary once, so the rest of the lab runs offline.
**Time:** 5 minutes

1. Create an empty folder named `compactor` and open a terminal in it.
2. Check the Python version. It must be 3.9 or later.

   ```text
   python --version
   ```

3. Install the pinned tiktoken version. This needs the internet.

   ```text
   pip install tiktoken==0.14.0
   ```

4. Load the encoding once to fill the cache. This also needs the internet.

   ```text
   python -c "import tiktoken; print(len(tiktoken.get_encoding('o200k_base').encode('hello world')))"
   ```

Pass: step 2 prints a version starting with 3.9 or higher, and step 4 prints one whole number with no error. The number itself does not matter. Fail: a traceback that mentions a connection or download error means the vocabulary file did not arrive, so see the troubleshooting table. After this step you can turn off your network. Everything below is offline.

> Unexecuted teaching sample: no one has run this step.

### Step 1 - Count tokens and calculate the history budget

**Purpose:** Count tokens with tiktoken, name the encoding, and calculate the budget left for history after reserving room for the reply.
**Time:** 10 minutes
**Starting state:** The `compactor` folder is open in your terminal and tiktoken is installed. Confirm with `pip show tiktoken`. Look for a version line that reads 0.14.0. You still need to create three files in this step.
**Task:** Create `conversation.json` (Data 1), `compact.py` (Data 2), and the small file `check_tokens.py` below. Run `check_tokens.py`, then run `compact.py` and read only its first three output lines. End state: you can state the budget, the encoding, and whether the full 30-message history is over budget.
**Prediction:** Before you run anything, write three things. First, the history budget as a number, from window minus reserve. Second, whether the full history will be over or within budget, and why. Third, for the two-message list in `check_tokens.py` where each message holds the text `tiktoken is great!`, the total the counting rule gives. You can use the Cookbook's count of six tokens for that text with `o200k_base` (SP-1.4) and the rule: three to prime the reply, plus three and the token count for each message.
**Action:**

1. Save Data 1 as `conversation.json` in the `compactor` folder.
2. Save Data 2 as `compact.py` in the same folder.
3. Save this as `check_tokens.py`:

   ```python
   import tiktoken

   enc = tiktoken.get_encoding("o200k_base")
   text = "tiktoken is great!"
   tokens = enc.encode(text)
   print(len(tokens))
   print(enc.decode(tokens) == text)
   messages = [{"role": "user", "content": text}] * 2
   total = 3
   for m in messages:
       total += 3 + len(enc.encode(m["content"]))
   print(total)
   ```

4. Run the small file.

   ```text
   python check_tokens.py
   ```

5. Run the compactor and read its first three lines only. Ignore the rest for now.

   ```text
   python compact.py
   ```

**Evidence:** For `check_tokens.py`, passing output is three lines: `6`, `True`, then `21`. The six comes from the Cookbook example (SP-1.4). The `True` is the decode round trip: encoding is reversible and lossless (SP-1.2). The 21 is 3 plus two messages of (3 + 6). Failing output: a different first number means a different encoding or version is loaded. `False` on line two means the text was changed between encode and decode. A different third number means you changed the counting rule.

For `compact.py`, passing first three lines are:

```text
Encoding: o200k_base
History budget: 600 tokens (window 800 minus 200 reserved for the reply)
Original: 30 messages, <n1> tokens, OVER budget
```

Your `<n1>` prints as a real number. It is at least 926 if each word costs at least one token (an inference from SP-1.3), so it is over 600. Failing: `Original: 29 messages` (or any count other than 30) means `conversation.json` lost or gained a message. `within budget` on line three with 30 messages means a message was shortened when you pasted it.
**Interpretation:** A pass proves you can count tokens with a named encoding and that the 600-token budget is a fixed number (800 minus 200). The boundary matters: 600 is within budget and 601 is over. A pass does not prove the count matches what any vendor's API would bill. The counting rule is a simplified estimate (SP-1.8), tiktoken is exact only for OpenAI models that use `o200k_base`, and Claude counts differently (SP-1.7). Anthropic states that its newer tokenizer produces roughly 30 percent more tokens for the same text than earlier models (SP-1.7). Next, find out which messages a first-in-first-out rule throws away.
**Recovery:** If a file is wrong, overwrite it with the Data section again. If `conversation.json` fails to load, see the troubleshooting table. If the encoding will not load, repeat Step 0 with the network on.
**Why this matters:** A "forgotten" fact is often a counting problem in disguise, and you cannot reason about it until you can count what you send. The budget is an input to every later decision in this lab. Naming the encoding is the habit that stops two tools from quietly disagreeing about the same text.

> Unexecuted teaching sample: no one has run this step.

### Step 2 - Truncate the history and check four facts

**Purpose:** See which of the four named facts first-in-first-out truncation keeps, and predict the result from the data alone.
**Time:** 8 minutes
**Starting state:** Your folder holds `conversation.json`, `compact.py` (the starter), and `check_tokens.py`. Step 1 ran without error. Confirm with `python compact.py` printing `Original: 30 messages`.
**Task:** Run the starter and read the Truncation block (lines four to eight). End state: you can say which messages truncation removed, which facts it lost, and why, without reading the code.
**Prediction:** Truncation drops the oldest message, one at a time, until the count is 600 or fewer. Write down: (a) for each of F1 to F4, `kept` or `LOST`; (b) the largest number of messages that can remain, using the bound that messages 5 to 30 alone cost at least 926 tokens if each word costs at least one token (an inference from SP-1.3); (c) where in `conversation.json` each fact lives (give the message number).
**Action:**

1. Open `conversation.json` and find which message number holds each of F1 to F4.
2. Run the starter again.

   ```text
   python compact.py
   ```

3. Read the Truncation block. Ignore the Compaction block for now.

**Evidence:** Passing, meaning your prediction matches the program, shows this block:

```text
Truncation: 30 -> <n2> messages, <n3> tokens, within budget
  F1 maya: LOST
  F2 peanut: LOST
  F3 4 people: LOST
  F4 120 euros: LOST
```

Your `<n2>` prints as a whole number of 25 or fewer, and `<n3>` as a number of 600 or fewer. Failing: any fact printing `kept` means a message in `conversation.json` contains a banned word or a fact string by mistake. Search for `maya`, `peanut`, `people`, and `euros` in the messages other than 1 and 3. `<n3>` above 600 cannot happen with this code, so if you see it, you changed `truncate`.
**Interpretation:** A pass proves two things. Truncation fits the budget, and it fits by removing the oldest turns, which are exactly the turns that held every fact. It does not prove truncation is always bad. Here it fails because the important facts came first. A fact stated late would survive. Notice that the count is within budget and the script still loses everything that mattered, so "within budget" is not the same as "the assistant still knows the user". Next, try the other strategy: summarizing the older turns.
**Recovery:** If the output looks odd, reset `compact.py` to Data 2 and `conversation.json` to Data 1, then rerun. Do not edit the code in this step.
**Why this matters:** Truncation is the simplest policy and some chat interfaces can manage the window this way (SP-1.13), so you need to predict what it drops. Writing the prediction first shows you whether you understand where facts sit in the history. The comparison in the next step only means something if you saw this baseline fail.

> Unexecuted teaching sample: no one has run this step.

### Step 3 - Diagnose the lost fact and fix the summarizer

**Purpose:** Find out why a fact is missing after summarization by checking whether it is in the history sent, then fix the rule that removed it.
**Time:** 15 minutes
**Starting state:** Your folder holds the starter `compact.py` with its original `KEEP_TERMS` line. Confirm by opening the file and finding the line that starts `KEEP_TERMS =`.
**Task:** Make the Compaction block print `kept` for all four facts, with the compacted history within 600 tokens. You choose which keep terms to use. End state: `python compact.py` prints no `LOST` in the Compaction block and ends in `RESULT: PASS`.
**Prediction:** Read the starter `KEEP_TERMS` and the three sentences of message 1 in `conversation.json`. Compaction summarizes messages 1 to 26 and keeps messages 27 to 30 word for word. Write down: (a) which sentences of messages 1 and 3 the summarizer will keep, copying them out; (b) which of F1 to F4 will print `LOST`; (c) how many messages the compacted history has.
**Action:**

1. Run the starter and read the Compaction block and the last line.

   ```text
   python compact.py
   ```

2. Diagnose. Save this as `diagnose.py`. It lists every message that contains the check string for F2.

   ```python
   import json

   with open("conversation.json", encoding="utf-8") as f:
       history = json.load(f)

   for number, message in enumerate(history, start=1):
       if "peanut" in message["content"].lower():
           print("message", number, message["role"])
   ```

3. Run it.

   ```text
   python diagnose.py
   ```

4. Look at your prediction (a). Find the sentence in message 1 that holds the allergy. Choose one keep term that appears in that sentence and in no sentence you do not want. Add it, in lowercase, to the `KEEP_TERMS` list in `compact.py`.
5. Run the script again and read the Compaction block, the token count, and the last line.

   ```text
   python compact.py
   ```

**Evidence:** Step 1 of the action, the starter, passes the diagnosis when it prints:

```text
Compaction: 30 -> 5 messages, <n4s> tokens, within budget
  F1 maya: kept
  F2 peanut: LOST
  F3 4 people: kept
  F4 120 euros: kept
```

and the last line `RESULT: FAIL (F2 lost after compaction)`. That is the planted defect showing. `diagnose.py` prints exactly one line, `message 1 user`. So the fact was in the original history, in message 1, and is not in the history sent after compaction. The cause is the summary rule, not the model. The model is not involved at all in this lab.

After your fix, passing output is the Compaction block of Variant A in Data 4, with all four facts `kept`, `5 messages`, a token count `<n4>` of 600 or fewer, and the last line `RESULT: PASS`. Failing: `F2 peanut: LOST` still printing means the term you added does not occur in the allergy sentence, or you typed it with a capital letter or a typo. Any term works if it appears in that sentence: `allergic` and `peanut` both do. A very common word such as `trip` pulls in extra sentences from other user messages, makes the summary longer, and raises the count. Check that the count is still 600 or fewer.
**Interpretation:** A pass proves the compacted history is within the budget and still contains F1 to F4. This is the verdict the written specification asks for. It does not prove the assistant would answer well, because this lab never calls a model. Longer histories can also make answers worse even when the fact is present. Chroma's tests found accuracy falling as input grew, and a short focused prompt beat a long one holding the same facts (SP-1.17, SP-1.18). Lost in the Middle found position effects with older models, while Chroma's needle test found none, so teach both and claim neither as a law (SP-1.14, SP-1.19). A summary keeps only what its rule keeps (SP-1.22). Next, decide which facts should not depend on the summary at all.
**Recovery:** If the file stops running after an edit, check commas and quotes in the `KEEP_TERMS` list and compare with the starter in Data 2. Use only terms that make sense in lowercase. If you are stuck for more than three minutes, Data 3 shows one working fix. Try your own first.
**Why this matters:** The facts were never "forgotten". A rule removed them, and a one-line check showed where. This is the same question you ask of any real assistant that seems to forget: is the fact in what was sent? Anthropic notes that custom compaction instructions replace the default prompt, so what the summary prompt omits is gone (SP-1.22).

> Unexecuted teaching sample: no one has run this step.

**Planted defect:** The `KEEP_TERMS` list in the starter `compact.py` has no term that matches the sentence of message 1 that holds the peanut allergy. **Requirement it violates:** After compaction, F1 to F4 must all be present (requirement 3 of the written specification). **Source of truth:** A written specification: the capstone spec above.

### Step 4 - Choose what goes to memory and start a new chat

**Purpose:** Decide which facts belong in a memory file instead of a summary, write them, and prove a new chat loads them.
**Time:** 7 minutes
**Starting state:** Your `compact.py` has your Step 3 fix and ends in `RESULT: PASS`. Confirm with `python compact.py`. A `memory.json` file already exists in the folder, because the script writes it on every run.
**Task:** Design the `MEMORY_FACTS` list yourself, then prove that an empty list fails and your list passes. End state: `memory.json` holds your facts, and the last two output lines are `New chat: 1 message, F1 and F2 present` and `RESULT: PASS`.
**Prediction:** Write down, before you open `MEMORY_FACTS`: (a) which of F1 to F4 you would store in a memory file and which you would leave in the summary, with one reason each. Hint: ask which facts stay true on the next trip. (b) What the last two lines will print if you set `MEMORY_FACTS = []`.
**Action:**

1. Open `compact.py`. Set the memory list to empty, so the line reads `MEMORY_FACTS = []`.
2. Run the script and read the last four lines.

   ```text
   python compact.py
   ```

3. Write your own list. Each item is a short string. The new chat must contain the check strings `maya` and `peanut`, ignoring case, so for example `"Name: Maya"` works and `"Peanut allergy"` works.
4. Run the script again.

   ```text
   python compact.py
   ```

5. Open `memory.json` and read it.

**Evidence:** With `MEMORY_FACTS = []`, passing (the failure you expect to see) is:

```text
Memory: wrote 0 facts to memory.json
New chat: 1 message, F1 and F2 not both present
RESULT: FAIL (F1 or F2 missing from new chat)
```

With your own list, passing is the Variant A ending, with the fact count equal to the length of your list:

```text
Memory: wrote 2 facts to memory.json
New chat: 1 message, F1 and F2 present
RESULT: PASS
```

If your list has a different length, the first line shows your count. For the reference list, `memory.json` reads `{"facts": ["Name: Maya", "Allergic to peanuts"]}`. Failing with your list: `not both present` means your strings lack `maya` or `peanut`. A `JSONDecodeError` means `memory.json` was edited by hand and broke.
**Interpretation:** A pass proves the two durable facts survive in a file and appear in the first message of a new chat, with no history carried over. The reference reasoning: name and allergy hold across every future trip, while group size and budget belong to this trip, so they stay in the summary. Storing all four also passes the check, but then trip-specific facts leak into unrelated chats. A pass does not prove the memory is good in a real product. ChatGPT memory is a selective store and does not keep every detail (SP-1.28), and Claude memory is separate from the window and scoped by project (SP-1.29). Next, review what you built.
**Recovery:** Restore the line `MEMORY_FACTS = ["Name: Maya", "Allergic to peanuts"]`. If `memory.json` is damaged, delete it and rerun. The script writes a fresh file each run.
**Why this matters:** A summary only keeps what its rule keeps, so a safety fact should not depend on it. A file outside the window costs no space until it is loaded (SP-1.25). Choosing what goes there is a design decision, and the check line makes your decision testable.

> Unexecuted teaching sample: no one has run this step.

### Step 5 - Debrief

**Purpose:** Pull the pieces together, name what you got wrong or right, and see where the capstone goes next.
**Time:** 5 minutes

- What exists now: a folder with `conversation.json` (30 simulated messages), `compact.py` (counts tokens with `o200k_base`, truncates, compacts with a keep-term summary plus the four most recent messages word for word, writes `memory.json`, and starts a new chat from it), and `memory.json`. Running `python compact.py` offline ends in `RESULT: PASS`: five messages within 600 tokens, F1 to F4 kept, and F1 and F2 in the new chat.
- The prediction learners most often get wrong, and why: that the summary kept the allergy sentence. The summary reads as complete, and the name and the group facts do survive, so the missing allergy is easy to overlook. A summary keeps only what its rule keeps (SP-1.22). The second most common error is expecting truncation to keep at least one fact, when the facts sat in the oldest messages and truncation drops those first.
- The planted defect and its source of truth: the starter `KEEP_TERMS` list had no term that matched the allergy sentence, so after compaction F2 printed `LOST` and the result was `RESULT: FAIL (F2 lost after compaction)`. The source of truth is a written specification: the capstone spec, which requires F1 to F4 to be present after compaction.
- What the next module picks up: this is a one-module course, so the capstone ends here. Beyond this lab, real products add model-written summaries, vendor compaction, and retrieval.
- What this lab did not cover: any real model call, model-written summaries, exact Claude token counts, vendor compaction APIs, and retrieval over a large store. The summarizer here is a deterministic stand-in, and the assistant replies are simulated.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `python` is not found, or `python --version` shows 2.x | Python missing, or the launcher is named `python3` or `py` | Install Python 3.9 or later. Then use `python3` or `py` in place of `python` everywhere in this lab |
| `pip` is not found | pip is not on your path | Run `python -m pip install tiktoken==0.14.0` instead |
| `ModuleNotFoundError: No module named 'tiktoken'` | tiktoken is installed for a different Python, or not installed | Run `python -m pip install tiktoken==0.14.0` with the same `python` you use to run the script |
| Step 0 fails with a connection or download error | tiktoken downloads the vocabulary file on first load and could not reach the host (SP-1.6) | Connect to the internet and run the Step 0 load command again. If a firewall or proxy blocks `openaipublic.blob.core.windows.net`, ask for access or use another network |
| `compact.py` fails to load the encoding when offline | The cache was never filled, or the default cache folder in the system temp directory was cleared (SP-1.6) | Go online and rerun the Step 0 load command. To keep the cache, set the `TIKTOKEN_CACHE_DIR` environment variable to a folder you keep, then rerun it |
| `FileNotFoundError: conversation.json` | The terminal is not in the `compactor` folder, or the file has another name | Change into the folder, and check the file name is exactly `conversation.json` |
| `json.decoder.JSONDecodeError` on `conversation.json` | A paste dropped a quote, comma, or bracket | Copy Data 1 again in full, including the first `[` and the last `]` |
| `Original:` shows a message count other than 30 | A message was lost or duplicated when pasting | Count the entries and compare with Data 1 |
| `Original:` shows `within budget` | A message was shortened or removed | Paste Data 1 again |
| Truncation prints `kept` for a fact | A banned word or fact string appears in a message other than 1 or 3 | Search the file for `maya`, `peanut`, `people`, and `euros` and restore the original text |
| `RESULT: FAIL (F2 lost after compaction)` after your Step 3 fix | The term is misspelled, or does not occur in the allergy sentence | Copy a word from the sentence `I am allergic to peanuts, so nothing with peanuts please.` and add it in lowercase |
| `RESULT: FAIL (compaction over budget)` | Your keep terms are so common that the summary grew too long | Remove broad terms and keep specific ones |
| Your counts differ from a classmate's | Different tiktoken version, different encoding, or an edited message | Both of you run `pip show tiktoken`, confirm 0.14.0, and compare `conversation.json` |
| `memory.json` is not in the folder | You ran the script from another folder | Change into the `compactor` folder and run it again |
