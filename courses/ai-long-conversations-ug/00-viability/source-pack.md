---
course: ai-long-conversations-ug
stage: 00-viability
module: n/a
author: research-analyst
date: 2026-12-07
outcomes: n/a
---

# Source pack: How AI handles long conversations: context windows, summarization, and memory

Pass 1 holds the claims the viability brief cites, as `SP-0.n`. Pass 2, after Gate 0, adds module claims and fills the sections below the claims.

## Open findings

Unsourced claims: 1. Each is listed below under the `SP-U` series.

## Canonical sources

| Source | URL | Version covered | Opened |
| --- | --- | --- | --- |
| Anthropic, Context windows (Claude API docs) | https://platform.claude.com/docs/en/build-with-claude/context-windows | Page as served on the opened date | 2026-12-07 |
| Anthropic, Compaction overview (Claude API docs) | https://platform.claude.com/docs/en/build-with-claude/compaction | Beta header `compact-2026-09-04` | 2026-12-07 |
| OpenAI, Conversation state (API docs) | https://developers.openai.com/api/docs/guides/conversation-state | Page as served on the opened date | 2026-12-07 |
| Anthropic Engineering, Effective context engineering for AI agents | https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents | Published 2025-09-29 | 2026-12-07 |
| Liu et al., Lost in the Middle: How Language Models Use Long Contexts | https://arxiv.org/abs/2307.03172 | arXiv 2307.03172, TACL 2023 | 2026-12-07 |
| Hong, Troynikov, Huber (Chroma), Context Rot | https://www.trychroma.com/research/context-rot | Published 2025-07-14 | 2026-12-07 |
| Packer et al., MemGPT: Towards LLMs as Operating Systems | https://arxiv.org/abs/2310.08560 | arXiv 2310.08560, revised 2024-02-12 | 2026-12-07 |
| OpenAI Help Center, Memory FAQ | https://help.openai.com/en/articles/8590148-memory-faq | Page as served on the opened date | 2026-12-07 |
| Claude Help Center, Use Claude's chat search and memory | https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context | Page as served on the opened date | 2026-12-08 |

## Claims

### SP-0.1

- **Claim:** Anthropic defines the context window as all the text a model can reference when generating a response, including the response itself, and states that accuracy and recall degrade as token count grows, which it calls context rot.
- **Mechanism:** Each turn's input contains the full prior history plus the new message, and the reply joins the history for the next turn, so the window fills progressively. Anthropic also names server-side compaction as the primary strategy for long conversations.
- **Source:** https://platform.claude.com/docs/en/build-with-claude/context-windows, sections "How the context window works" and the opening paragraph
- **Version:** n/a (live documentation)
- **Opened:** 2026-12-07
- **Serves:** Course level, concept 1 (the context window)

### SP-0.2

- **Claim:** On the opened date, Anthropic lists several current Claude models with a 1M-token context window and states that other Claude models have a 200k-token window.
- **Mechanism:** The window size is a per-model property set by the vendor, so it differs between models and changes with new releases.
- **Source:** https://platform.claude.com/docs/en/build-with-claude/context-windows, section "Context window sizes by model"
- **Version:** Model list as served on 2026-12-07
- **Opened:** 2026-12-07
- **Serves:** Course level, durability risk

### SP-0.3

- **Claim:** Anthropic's compaction replaces the older turns of a conversation with a summary Claude writes on the server, and both compaction modes (on demand and at a token threshold) are in beta.
- **Mechanism:** Swapping many old turns for one shorter summary block frees space in the window, so the conversation can continue; the trade-off is that only what the summary keeps survives.
- **Source:** https://platform.claude.com/docs/en/build-with-claude/compaction, opening paragraphs and the "Choose how to compact" table
- **Version:** Beta header `compact-2026-09-04`
- **Opened:** 2026-12-07
- **Serves:** Course level, concept 2 (summarization and compaction)

### SP-0.4

- **Claim:** OpenAI's API documentation states that each text generation request is independent and stateless, so a multi-turn conversation requires the client to send prior turns or use a stored-state feature.
- **Mechanism:** The model holds nothing between requests; continuity exists only because earlier turns are included again, either resent by the client or chained by the server through `previous_response_id` or the Conversations API.
- **Source:** https://developers.openai.com/api/docs/guides/conversation-state, sections on manually managing state and on `previous_response_id`
- **Version:** n/a (live documentation)
- **Opened:** 2026-12-07
- **Serves:** Course level, audience fit (stateless request model)

### SP-0.5

- **Claim:** Liu et al. (2023) found that language model performance is often highest when relevant information sits at the beginning or end of the input and drops when it sits in the middle, even for long-context models.
- **Mechanism:** The authors varied where the relevant information sat in a long input and measured accuracy at each position, so the drop is tied to position rather than to the content itself. Pass 2 should confirm the exact tasks from the paper body.
- **Source:** https://arxiv.org/abs/2307.03172, abstract
- **Version:** arXiv 2307.03172; TACL 2023
- **Opened:** 2026-12-07
- **Serves:** Course level, concept 1

### SP-0.6

- **Claim:** Chroma's 2025 Context Rot report tested 18 LLMs and found that performance grows increasingly unreliable as input length grows, even on simple tasks.
- **Mechanism:** The report finds the decline even on simple tasks, which points to input length itself, not task difficulty, as the cause. Pass 2 should confirm the experimental design from the report body.
- **Source:** https://www.trychroma.com/research/context-rot, summary and introduction
- **Version:** Published 2025-07-14
- **Opened:** 2026-12-07
- **Serves:** Course level, concept 1 and durability risk

### SP-0.7

- **Claim:** The MemGPT paper proposes managing multiple memory tiers, modelled on operating system memory hierarchies, so an LLM can work with information beyond its context window.
- **Mechanism:** Like an operating system paging data between fast and slow storage, the system moves information between the limited context window and larger external storage as needed.
- **Source:** https://arxiv.org/abs/2310.08560, abstract
- **Version:** arXiv 2310.08560, revised 2024-02-12
- **Opened:** 2026-12-07
- **Serves:** Course level, concept 3 (memory outside the window); candidate background for pass 2

### SP-0.8

- **Claim:** OpenAI's Memory FAQ states that ChatGPT saved memories are stored separately from chat history, so deleting the original chat does not remove a saved memory.
- **Mechanism:** Memory is a separate store that ChatGPT draws on in new conversations, not a longer context window, so it has its own deletion controls.
- **Source:** https://help.openai.com/en/articles/8590148-memory-faq, sections on saved memories and reference chat history
- **Version:** n/a (live help page)
- **Opened:** 2026-12-07
- **Serves:** Course level, demand signals and concept 3

### SP-0.9

- **Claim:** The Claude Help Center states that Claude saves memory as a set of individual topics as the user chats, and that memory is on by default on Free, Pro, Max, and Ultra plans.
- **Mechanism:** Memory is built from chats and carried into new conversations as a separate store with its own controls, distinct from the per-conversation context window.
- **Source:** https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context, memory sections
- **Version:** Page as served on 2026-12-08; describes a "current experience" and a "legacy experience"
- **Opened:** 2026-12-08
- **Serves:** Course level, demand signals, durability risk, concept 3

### SP-0.10

- **Claim:** DeepLearning.AI's "LLMs as Operating Systems: Agent Memory" is an intermediate short course of 1h 32m with code examples, requiring basic Python, free to enroll during the platform beta.
- **Mechanism:** Course facts as listed by the provider; they show the course targets developers building agents on one framework.
- **Source:** https://www.deeplearning.ai/short-courses/llms-as-operating-systems-agent-memory/, course summary and lesson list
- **Version:** Page as served on the opened date
- **Opened:** 2026-12-07
- **Serves:** Competitor scan

### SP-0.11

- **Claim:** DeepLearning.AI's "Context Engineering" course, built with Chroma, is intermediate, runs 19 hours 56 minutes, requires intermediate Python and familiarity with tool calling and retrieval, and is included in Pro at $25 per month billed annually.
- **Mechanism:** Course facts as listed by the provider; the prerequisites place it above an introductory audience.
- **Source:** https://www.deeplearning.ai/short-courses/context-engineering/, course summary, prerequisites, and pricing
- **Version:** Page last updated 2026-11-21
- **Opened:** 2026-12-07
- **Serves:** Competitor scan

### SP-0.12

- **Claim:** Educative's "Context Engineering for AI Agents and Multi-Agent Systems" has 37 lessons in eight modules, about nine hours, aimed at software engineers, through a subscription listed at $59 per month.
- **Mechanism:** Course facts as listed by the provider; its module list covers security, evaluation, and multi-agent isolation.
- **Source:** https://www.educative.io/courses/context-engineering, course overview and module list
- **Version:** Page as served on the opened date
- **Opened:** 2026-12-07
- **Serves:** Competitor scan

### SP-0.13

- **Claim:** Packt's "Context Engineering for Multi-Agent Systems" on Coursera is an intermediate course of 10 modules, about nine hours, included with Coursera Plus, updated June 2026.
- **Mechanism:** Course facts as listed by the provider; the module titles centre on multi-agent architecture.
- **Source:** https://www.coursera.org/learn/packt-context-engineering-for-multi-agent-systems, course summary and module list
- **Version:** Page as served on the opened date
- **Opened:** 2026-12-07
- **Serves:** Competitor scan

### SP-0.14

- **Claim:** A Scrimba roundup dated 2026-06-05 states that formal courses in context engineering are still scarce and lists Scrimba's "Learn Context Engineering" as an interactive course of about 59 minutes, partly free with the rest on Pro.
- **Mechanism:** This is a vendor's own survey of the field, so it is weak evidence of supply and may favour the vendor's course; I treat it as indirect.
- **Source:** https://scrimba.com/articles/best-context-engineering-courses-and-tutorials-2026/, course list and introduction
- **Version:** Article dated 2026-06-05
- **Opened:** 2026-12-07
- **Serves:** Demand signals, competitor scan

### SP-0.15

- **Claim:** Anthropic's engineering article explains that transformers let every token attend to every other token, giving n squared pairwise relationships for n tokens, which it describes as an attention budget that strains as context grows.
- **Mechanism:** The number of token pairs grows with the square of length, so doubling the context roughly quadruples the relationships the model must weigh.
- **Source:** https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents, section on context rot and attention budget
- **Version:** Published 2025-09-29
- **Opened:** 2026-12-07
- **Serves:** Audience fit, concept 1

### SP-U1

- **Claim:** Undergraduate students use AI chat assistants widely enough to create demand for this course.
- **Mechanism:** Not established. A Pew Research page on ChatGPT use returned an access error (HTTP 403), and I found no other primary source on student usage or job demand that I could open.
- **Source:** none opened
- **Version:** n/a
- **Opened:** n/a
- **Serves:** Demand signals

## Misconceptions and traps

| Misconception | Why it is plausible | Correction | SP- ID |
| --- | --- | --- | --- |

## Prerequisite map

## Rot watch

| Item | Why it may go stale | Where it will appear |
| --- | --- | --- |
