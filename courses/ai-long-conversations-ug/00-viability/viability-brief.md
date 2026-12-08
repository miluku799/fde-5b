---
course: ai-long-conversations-ug
stage: 00-viability
module: n/a
author: research-analyst
date: 2026-12-07
outcomes: n/a
---

# Viability brief: How AI handles long conversations, undergraduate

## Recommendation

GO. Confidence: medium.

1. The mechanisms are documented in primary sources and stable enough to teach: a context window (all the text a model can reference while answering, including its reply) degrades as it fills (SP-0.1, SP-0.5, SP-0.6).
2. Both major chat products now ship user-facing memory, so learners meet the topic in daily use (SP-0.8, SP-0.9).
3. Every visible competitor is an intermediate, developer-oriented course about building agents. None teaches the concepts first at undergraduate level (SP-0.10 to SP-0.14).

Confidence is medium, not high, because I found no direct demand data for this audience (SP-U1).

## Demand signals

Evidence is indirect.

- Supply: a June 2026 roundup says formal courses here are still scarce (SP-0.14).
- Products: OpenAI and Anthropic both document consumer memory features with user controls (SP-0.8, SP-0.9).
- Platforms: Anthropic documents server-side compaction (automatic summarization of older turns) as its primary strategy for long conversations (SP-0.1, SP-0.3).

Could not verify job postings, search trends, or student usage figures; a Pew Research page returned an access error (SP-U1). My interpretation: interest is rising, but I cannot quantify it.

## Audience fit

Yes, this can be taught honestly at undergraduate level if the course stays concept-first and uses short, readable code.

Prerequisites this level implies:

- Has used a chat assistant such as ChatGPT or Claude.
- Can read and run a short Python script (variables, lists, functions). Needed only if the lab uses code.
- Comfort with basic arithmetic on counts, for token budgets (a token is a chunk of text the model counts, roughly part of a word).

These are realistic for a second-year undergraduate. The course teaches from zero: tokens, the stateless request model (the client resends history each turn, SP-0.4), summarization, and external memory. Transformer internals stay at "mention" depth; the quadratic attention cost (SP-0.15) needs no linear algebra.

One module holds three concepts: the window and why it degrades, summarization and compaction, and memory outside the window (SP-0.7).

## Durability risk

Estimated shelf life: concepts 24 months or more, vendor specifics six to nine months (my estimate, not a sourced figure).

Most likely to go stale first:

1. Context window sizes per model. Anthropic lists models at 1M and 200k tokens today (SP-0.2), and these numbers change with each release.
2. Compaction API details. Anthropic compaction is in beta with a dated beta header (SP-0.3).
3. Consumer memory behaviour and plan availability, which the Claude help page shows changing by date and plan (SP-0.9).

Degradation reported in 2023 still appears in 2025 tests of 18 models (SP-0.5, SP-0.6), so the core lesson has held.

## Competitor scan

| Course | Format | Depth | Price | Gap this course fills |
| --- | --- | --- | --- | --- |
| DeepLearning.AI, LLMs as Operating Systems: Agent Memory (SP-0.10) | Video, 1h 32m, code notebooks | Intermediate, Python, built on one framework | Free during beta; certificate needs Pro | Teaches one framework's memory model; no grounding in why windows degrade |
| DeepLearning.AI with Chroma, Context Engineering (SP-0.11) | Video, about 20 hours, 6 graded assignments | Intermediate, agent harnesses from scratch | Pro, $25 per month billed annually | Long and builder-focused; assumes tool calling and retrieval |
| Educative, Context Engineering for AI Agents and Multi-Agent Systems (SP-0.12) | Text and code, 37 lessons, about 9 hours | Intermediate, for software engineers | Subscription, $59 per month | Production scope (security, evaluation, multi-agent) far beyond a newcomer |
| Coursera, Packt, Context Engineering for Multi-Agent Systems (SP-0.13) | Video, 10 modules, about 9 hours | Intermediate, multi-agent systems | Coursera Plus; price not shown | Centred on multi-agent architecture, not on the single conversation |
| Scrimba, Learn Context Engineering (SP-0.14) | Interactive, about 59 minutes | Code-first | Partly free; full course needs Pro, price not shown | Developer-oriented; I could not open its syllabus directly |

The gap, in my words: a short, concept-first course that explains why long conversations degrade, what summarization keeps and loses, and how memory differs from the context window, for learners who are not yet agent builders.

## Build cost

One module, one lab, one quiz. The deck is the expensive stage: three mechanisms and three complete worked examples, with product output as supplied captures or labelled reconstructions. The lab is moderate with a simulated token counter and costlier with a live API, which adds credentials. I recommend no live API keys.

## Proposed capstone

Not fixed here. Candidate directions for the curriculum-architect:

1. A short Python script that keeps a scripted conversation under a stated token budget by replacing older turns with a summary. Checkable end state: the final history stays under budget and still contains named facts from early turns.
2. A context budget audit: given a supplied long transcript, the learner marks what fills the window, writes a compaction summary, and lists which facts must move to external memory. Checkable against a rubric listing required facts.

Both fit one module. Option 1 is more applied. Option 2 suits learners without Python.

## Limitations

- Could not verify any demand statistic (SP-U1).
- Could not open the Udemy context engineering course page (access error), so it is excluded.
- Could not open the Scrimba course page itself; its details come from Scrimba's own roundup (SP-0.14).
- I did not open Google Gemini or OpenAI model pages, so window sizes are cited for Claude only.
- Shelf-life estimates are my judgement.
