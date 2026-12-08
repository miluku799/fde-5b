---
course: ai-long-conversations-ug
stage: 00-viability
module: n/a
author: research-analyst
date: 2026-12-08
outcomes: n/a
---

# Source pack: How AI handles long conversations: context windows, summarization, and memory

Pass 1 holds the claims the viability brief cites, as `SP-0.n`. Pass 2 (2026-12-08, after Gate 0) adds the module 01 claims as `SP-1.n` and fills the sections below the claims.

## Open findings

Unsourced claims: 2. Each is listed below under the `SP-U` series.

Pass 2 notes for downstream agents:

1. tiktoken is not offline on first use. It downloads its vocabulary file from an OpenAI blob store the first time an encoding loads, then caches it (SP-1.6). The Gate 0 decision requires an offline lab, so Step 0 must pre-fetch the file while online or the course must ship the cache. That is a design choice for curriculum-architect and lab-engineer, not a sourced fact.
2. tiktoken counts are exact only for OpenAI encodings. For Claude they are a proxy (SP-1.4, SP-1.7). Any lab output that names a token count must name the encoding.
3. Anthropic's two compaction modes carry different beta headers: on demand uses `compact-2026-09-04` (SP-0.3) and threshold uses `compact-2026-01-12` (SP-1.21).
4. Lost in the Middle and Context Rot disagree on position. Liu et al. found a strong position effect (SP-1.14); Chroma's needle-question experiment found no notable position effect (SP-1.19). Teach both, do not flatten them into one rule.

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
| Liu et al., Lost in the Middle, full text (ar5iv HTML rendering of the arXiv paper) | https://ar5iv.labs.arxiv.org/html/2307.03172 | arXiv 2307.03172 | 2026-12-08 |
| Chroma, Context Rot, report body | https://www.trychroma.com/research/context-rot | Published 2025-07-14 | 2026-12-08 |
| OpenAI, tiktoken README (GitHub) | https://github.com/openai/tiktoken | main branch as served | 2026-12-08 |
| OpenAI, tiktoken source, `tiktoken/load.py` | https://raw.githubusercontent.com/openai/tiktoken/main/tiktoken/load.py | main branch as served | 2026-12-08 |
| OpenAI, tiktoken source, `tiktoken_ext/openai_public.py` | https://raw.githubusercontent.com/openai/tiktoken/main/tiktoken_ext/openai_public.py | main branch as served | 2026-12-08 |
| PyPI, tiktoken project page | https://pypi.org/project/tiktoken/ | 0.14.0, released 2026-08-17 | 2026-12-08 |
| OpenAI Cookbook, How to count tokens with tiktoken | https://developers.openai.com/cookbook/examples/how_to_count_tokens_with_tiktoken | Archived page as served | 2026-12-08 |
| OpenAI Help Center, What are tokens and how to count them | https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them | Page as served | 2026-12-08 |
| Anthropic, Token counting (Claude API docs) | https://platform.claude.com/docs/en/build-with-claude/token-counting | Page as served | 2026-12-08 |
| Anthropic, Context windows (Claude API docs), reopened | https://platform.claude.com/docs/en/build-with-claude/context-windows | Page as served | 2026-12-08 |
| OpenAI, Conversation state (API docs), reopened | https://developers.openai.com/api/docs/guides/conversation-state | Page as served | 2026-12-08 |
| Google, Long context (Gemini docs; `ai.google.dev` redirects here) | https://aistudio.google.com/docs/long-context | Page as served, no date shown | 2026-12-08 |
| Anthropic, Compaction overview (Claude API docs), reopened | https://platform.claude.com/docs/en/build-with-claude/compaction | On demand: `compact-2026-09-04` | 2026-12-08 |
| Anthropic, Compaction at a token threshold (Claude API docs) | https://platform.claude.com/docs/en/build-with-claude/compaction-threshold | Beta header `compact-2026-01-12`; first 100,000 characters read | 2026-12-08 |
| OpenAI, Compaction (API docs) | https://developers.openai.com/api/docs/guides/compaction | Page as served | 2026-12-08 |
| OpenAI, Context management (API docs) | https://developers.openai.com/api/docs/guides/context-management | Page as served | 2026-12-08 |
| Anthropic Engineering, Effective context engineering, reopened | https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents | Published 2025-09-29 | 2026-12-08 |
| Anthropic, Memory tool (Claude API docs) | https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool | Tool type `memory_20250818` | 2026-12-08 |
| Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks | https://arxiv.org/abs/2005.11401 | arXiv 2005.11401, abstract | 2026-12-08 |
| LLMs Get Lost In Multi-Turn Conversation | https://arxiv.org/abs/2505.06120 | arXiv 2505.06120, submitted 2025-05-09, abstract only | 2026-12-08 |
| OpenAI Help Center, Memory FAQ, reopened | https://help.openai.com/en/articles/8590148-memory-faq | Page as served | 2026-12-08 |
| OpenAI Community forum threads (misconception evidence only) | See the Misconceptions table for each URL | Threads dated 2023 to 2026 | 2026-12-08 |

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
- **Version:** Beta header `compact-2026-09-04` applies to compaction on demand; threshold compaction uses `compact-2026-01-12` (pass 2 correction, see SP-1.21)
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
- **Mechanism:** The authors varied where the relevant information sat in a long input and measured accuracy at each position, so the drop is tied to position rather than to the content itself. Pass 2 confirmed the tasks from the paper body: see SP-1.14 to SP-1.16.
- **Source:** https://arxiv.org/abs/2307.03172, abstract
- **Version:** arXiv 2307.03172; TACL 2023
- **Opened:** 2026-12-07
- **Serves:** Course level, concept 1

### SP-0.6

- **Claim:** Chroma's 2025 Context Rot report tested 18 LLMs and found that performance grows increasingly unreliable as input length grows, even on simple tasks.
- **Mechanism:** The report finds the decline even on simple tasks, which points to input length itself, not task difficulty, as the cause. Pass 2 confirmed the design from the report body: see SP-1.17 to SP-1.19.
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

### SP-1.1

- **Claim:** OpenAI's help page gives three estimates for English text: one token is about four characters, about three quarters of a word, and 100 tokens are about 75 words.
- **Mechanism:** A tokenizer splits text into pieces from a fixed vocabulary, so common words fit in one piece and rarer words take several. The ratios are averages over typical English, which is why the page calls them estimates and says counts vary with model, encoding, and language.
- **Source:** https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them, rules of thumb section
- **Version:** n/a (live help page)
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 1 (tokens and the context window)

### SP-1.2

- **Claim:** The tiktoken README describes byte pair encoding (BPE) as a way of converting text into tokens that is reversible and lossless, works on arbitrary text, and averages about four bytes per token.
- **Mechanism:** BPE starts from bytes and merges frequent pairs into larger vocabulary entries, so any text can be encoded (unknown text falls back to smaller pieces) and decoding the token list gives back the exact original. The README says this lets the model see common subwords.
- **Source:** https://github.com/openai/tiktoken, README section on what BPE is
- **Version:** main branch as served
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 1; lab (round trip check with `decode`)

### SP-1.3

- **Claim:** The OpenAI Cookbook shows the same Japanese string encoding to 14 tokens with `r50k_base`, 9 with `cl100k_base`, and 8 with `o200k_base`, and states that English tokens commonly range from one character to one word.
- **Mechanism:** Each encoding has its own learned vocabulary, so a newer, larger vocabulary can cover a string in fewer pieces. Spaces usually attach to the start of the following word (" great"), which is why a word with a leading space is a different token from the bare word.
- **Source:** https://developers.openai.com/cookbook/examples/how_to_count_tokens_with_tiktoken, sections comparing encodings and on English token length
- **Version:** Archived cookbook page; the page warns it may reference outdated models
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 1; worked example on why counts differ

### SP-1.4

- **Claim:** tiktoken is OpenAI's MIT-licensed "fast BPE tokeniser for use with OpenAI's models", installed with `pip install tiktoken`, and a token count is the length of the list that `encode()` returns.
- **Mechanism:** `tiktoken.get_encoding("o200k_base")` or `tiktoken.encoding_for_model(...)` loads a vocabulary; `enc.encode(text)` returns a list of integer token IDs, so `len(enc.encode(text))` is the count. The Cookbook's example "tiktoken is great!" gives 6 tokens with `o200k_base`.
- **Source:** https://github.com/openai/tiktoken, README description, install, and usage; example count from https://developers.openai.com/cookbook/examples/how_to_count_tokens_with_tiktoken
- **Version:** PyPI lists 0.14.0, released 2026-08-17, requiring Python 3.9 or later, with prebuilt wheels for Windows, macOS, and Linux (https://pypi.org/project/tiktoken/)
- **Opened:** 2026-12-08
- **Serves:** Module 01, lab Step 0 and the capstone token counter

### SP-1.5

- **Claim:** tiktoken's source defines the encodings `gpt2`, `r50k_base`, `p50k_base`, `p50k_edit`, `cl100k_base`, `o200k_base`, and `o200k_harmony`, and the Cookbook maps `o200k_base` to gpt-4o and `cl100k_base` to gpt-4 and gpt-3.5-turbo.
- **Mechanism:** An encoding is a named vocabulary file plus splitting rules; each OpenAI model family was trained with one, so the count is only exact when the encoding matches the model. `o200k_harmony` reuses the `o200k_base` vocabulary file.
- **Source:** https://raw.githubusercontent.com/openai/tiktoken/main/tiktoken_ext/openai_public.py, `ENCODING_CONSTRUCTORS`; model table at https://developers.openai.com/cookbook/examples/how_to_count_tokens_with_tiktoken
- **Version:** main branch as served; Cookbook table may lag newer models
- **Opened:** 2026-12-08
- **Serves:** Module 01, lab (which encoding to name)

### SP-1.6

- **Claim:** tiktoken downloads each encoding's vocabulary file from `openaipublic.blob.core.windows.net` the first time it loads, then reads it from a local cache in `TIKTOKEN_CACHE_DIR`, else `DATA_GYM_CACHE_DIR`, else a `data-gym-cache` folder in the system temp directory.
- **Mechanism:** The vocabulary is not bundled in the package; `load.py` hashes the file location with SHA-1 to name the cached copy and fetches it only when that copy is missing. Setting the cache variable to an empty string disables caching, so every load goes to the network. The Cookbook confirms the first run "will require an internet connection to download."
- **Source:** https://raw.githubusercontent.com/openai/tiktoken/main/tiktoken/load.py, cache lookup code; URLs from https://raw.githubusercontent.com/openai/tiktoken/main/tiktoken_ext/openai_public.py; Cookbook note at https://developers.openai.com/cookbook/examples/how_to_count_tokens_with_tiktoken
- **Version:** main branch as served
- **Opened:** 2026-12-08
- **Serves:** Module 01, lab Step 0 (offline constraint from Gate 0) and troubleshooting table

### SP-1.7

- **Claim:** Anthropic counts Claude tokens through an API endpoint whose result it calls an estimate, and states that Claude Opus 4.7 and later models use a newer tokenizer that produces roughly 30 percent more tokens for the same text than earlier models.
- **Mechanism:** Token counts depend on the vocabulary, and Claude's vocabulary is not tiktoken's, so the only exact Claude count comes from Anthropic's own endpoint for the named model. My interpretation: a tiktoken count is a reasonable offline proxy for Claude, not a Claude count.
- **Source:** https://platform.claude.com/docs/en/build-with-claude/token-counting, estimate note, tokenizer note, and "Token counts on Claude Fable and Claude Mythos models"
- **Version:** Page as served on 2026-12-08
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 1; lab interpretation step

### SP-1.8

- **Claim:** The Cookbook's chat token counter adds 3 tokens per message, 1 more when a message has a `name`, and 3 to prime the reply, and warns that its counts are "an estimate, not a timeless guarantee."
- **Mechanism:** A chat request wraps each message in formatting tokens that are not in the visible text, so the true count is higher than the sum of the message texts and the overhead can change between models.
- **Source:** https://developers.openai.com/cookbook/examples/how_to_count_tokens_with_tiktoken, section on counting tokens for chat messages
- **Version:** Archived cookbook page
- **Opened:** 2026-12-08
- **Serves:** Module 01, capstone (budget must allow per-message overhead)

### SP-1.9

- **Claim:** OpenAI defines the context window as the maximum number of tokens a single request can use, covering input, output, and for some models reasoning tokens.
- **Mechanism:** The model writes its reply into the same token sequence it reads, so the reply uses up space; a prompt that fills the window leaves no room, and OpenAI warns that tokens beyond the limit may be truncated.
- **Source:** https://developers.openai.com/api/docs/guides/conversation-state, section on managing the context window
- **Version:** n/a (live documentation)
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 1 (budget must reserve room for the reply)

### SP-1.10

- **Claim:** Anthropic counts the system prompt, every message, tool definitions, and the generated output toward the context window, and returns a 400 `invalid_request_error` ("prompt is too long") when the input alone exceeds the window.
- **Mechanism:** The window is the whole sequence the model processes, so anything sent or generated occupies it; an input already over the limit cannot be processed at all, so the API rejects it instead of silently cutting it.
- **Source:** https://platform.claude.com/docs/en/build-with-claude/context-windows, "How the context window works" and "Context window overflow behavior"
- **Version:** Page as served on 2026-12-08
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 1; diagnostic sequence (symptom: request rejected)

### SP-1.11

- **Claim:** Google's Gemini documentation states that many Gemini models have context windows of 1 million or more tokens, that on Gemini 4 models the 1M window is shared across input, thinking, and output, and that Gemini 3 and 2.5 models have 1M input and 64K output.
- **Mechanism:** Window size is a vendor property per model, and vendors differ in whether the output has its own budget or shares the window. This gives the course a non-Anthropic data point.
- **Source:** https://aistudio.google.com/docs/long-context (the `ai.google.dev` long-context URL redirects here), opening section
- **Version:** Page as served on 2026-12-08; no date shown on the page
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 1; rot watch

### SP-1.12

- **Claim:** OpenAI states that when a conversation is chained with `previous_response_id`, all previous input tokens in the chain are still billed as input tokens.
- **Mechanism:** The model itself holds nothing between requests (SP-0.4); the server re-feeds the stored history into each new request, so the old turns are processed and paid for again even though the client did not resend them.
- **Source:** https://developers.openai.com/api/docs/guides/conversation-state, `previous_response_id` section
- **Version:** n/a (live documentation)
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 1 (stateless request model, why cost grows each turn)

### SP-1.13

- **Claim:** Anthropic's context window page states that each turn's input contains all previous conversation history plus the current user message, and that chat interfaces such as claude.ai can manage the window on a rolling "first in, first out" basis.
- **Mechanism:** Because input grows with every turn, an interface must eventually drop or replace something; first in, first out (truncation) drops the oldest turns first, which is the simplest strategy and the one the capstone improves on.
- **Source:** https://platform.claude.com/docs/en/build-with-claude/context-windows, "How the context window works" and its footnote 1
- **Version:** Page as served on 2026-12-08
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 2 (truncation versus summarization)

### SP-1.14

- **Claim:** Lost in the Middle tested multi-document question answering on 2,655 NaturalQuestions-Open queries with 10, 20, or 30 Wikipedia passages, moving the one passage containing the answer from the start to the end of the input.
- **Mechanism:** The other passages were retrieved distractors that did not contain the answer, so only the answer's position changed between runs; the U-shaped accuracy curve (highest at start or end, lowest in the middle) is therefore attributed to position. The authors name this primacy and recency bias.
- **Source:** https://ar5iv.labs.arxiv.org/html/2307.03172, Section 2 (multi-document question answering) and Section 2.3 (results)
- **Version:** arXiv 2307.03172; models tested include GPT-3.5-Turbo, Claude-1.3, MPT-30B-Instruct, and LongChat-13B (16K)
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 1 (why long windows degrade)

### SP-1.15

- **Claim:** Lost in the Middle reports that GPT-3.5-Turbo's accuracy in the 20- and 30-document settings can fall below its closed-book accuracy of 56.1 percent, and that extended-context models are not necessarily better than their standard versions at using their input.
- **Mechanism:** Closed-book means answering with no passages at all, so falling below it shows that badly placed context can hurt rather than help. A larger window raises how much fits, not how well the model uses what is there.
- **Source:** https://ar5iv.labs.arxiv.org/html/2307.03172, Section 2.3
- **Version:** arXiv 2307.03172
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 1; misconception that a bigger window fixes forgetting

### SP-1.16

- **Claim:** Lost in the Middle's second task asked models to return the value for one key from a JSON object of 75, 140, or 300 random UUID key-value pairs, and placing the query both before and after the data dramatically improved this task but barely changed the multi-document results.
- **Mechanism:** Random identifiers remove meaning, so the task isolates pure retrieval by position. Seeing the question first lets the model know what to look for while reading, which helps exact lookup but not answering from prose.
- **Source:** https://ar5iv.labs.arxiv.org/html/2307.03172, Section 3 (key-value retrieval) and Section 4.2 (query-aware contextualization)
- **Version:** arXiv 2307.03172
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 1 (explain depth, optional)

### SP-1.17

- **Claim:** Chroma's Context Rot report tested 18 models from Anthropic, OpenAI, Google, and Alibaba, holding each task fixed and varying only the amount of irrelevant text, at 8 input lengths and 11 needle positions.
- **Mechanism:** Fixing the question and its answer while adding filler isolates input length as the variable, so a falling score points to length. Outputs were scored by a GPT-4.1 judge the authors report as over 0.99 aligned with human labels.
- **Source:** https://www.trychroma.com/research/context-rot, models list and shared experimental setup
- **Version:** Published 2025-07-14
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 1

### SP-1.18

- **Claim:** In Chroma's LongMemEval test, every model scored significantly better on focused prompts of about 300 tokens holding only the relevant conversation than on full prompts of about 113,000 tokens that included irrelevant history.
- **Mechanism:** The question and the relevant facts were the same in both forms; only the irrelevant history differed. Separately, the report found even one distractor (a plausible but wrong near-match) lowered accuracy, so irrelevant and similar text both cost accuracy. This is the evidence base for summarizing or trimming history.
- **Source:** https://www.trychroma.com/research/context-rot, LongMemEval and distractor experiments
- **Version:** Published 2025-07-14
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 2 (why summarization can improve answers, not only save space)

### SP-1.19

- **Claim:** In Chroma's needle-question similarity experiment, needle position had no notable effect, and the report states it did not determine the mechanism behind the degradation it observed.
- **Mechanism:** This contrasts with Lost in the Middle (SP-1.14): different tasks and newer models give different position results, so the stable lesson is that length and clutter hurt, while position effects depend on the setup. The authors list task difficulty and input length as not fully separated.
- **Source:** https://www.trychroma.com/research/context-rot, needle-question similarity results and limitations
- **Version:** Published 2025-07-14
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 1; misconception that position always decides recall

### SP-1.20

- **Claim:** The paper "LLMs Get Lost In Multi-Turn Conversation" reports, from over 200,000 simulated conversations, an average 39 percent performance drop in multi-turn versus single-turn settings across six generation tasks.
- **Mechanism:** The abstract splits the drop into a small loss of aptitude and a large rise in unreliability: models commit to early assumptions and do not recover from a wrong turn. This is a conversation effect, separate from running out of window.
- **Source:** https://arxiv.org/abs/2505.06120, abstract
- **Version:** arXiv 2505.06120, submitted 2025-05-09; full text not read
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 1 (mention depth)

### SP-1.21

- **Claim:** Anthropic's threshold compaction starts at 150,000 input tokens by default, accepts a trigger no lower than 50,000, uses the beta header `compact-2026-01-12`, and on later requests drops all content before the compaction block.
- **Mechanism:** When input crosses the trigger, Claude writes a readable summary into a compaction block; the API then continues from that block, so the older turns stop occupying the window and only what the summary kept survives.
- **Source:** https://platform.claude.com/docs/en/build-with-claude/compaction-threshold, basic usage and trigger sections (first 100,000 characters of the page read)
- **Version:** Beta header `compact-2026-01-12`
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 2 (compaction as vendors document it)

### SP-1.22

- **Claim:** Anthropic states that custom compaction instructions completely replace the default summarization prompt, and that thinking blocks from before a compaction block are not carried forward, so the summary is all the model has of that earlier work.
- **Mechanism:** Whatever the summarizer is not told to keep is gone after the swap, so the summary prompt decides what the conversation remembers. Anthropic's overview also offers keeping the most recent turns word for word and summarizing only older ones.
- **Source:** https://platform.claude.com/docs/en/build-with-claude/compaction-threshold, custom instructions and caveats; recent-turns option from https://platform.claude.com/docs/en/build-with-claude/compaction, "On-demand compaction options"
- **Version:** Beta, as served on 2026-12-08
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 2; capstone design (what the summary must keep)

### SP-1.23

- **Claim:** OpenAI's compaction produces an encrypted compaction item that its docs call "opaque and not intended to be human-interpretable", triggered server-side by `compact_threshold` or explicitly through a stateless `/responses/compact` endpoint.
- **Mechanism:** Unlike a readable summary, the item is meant only for the model to resume from, so a developer cannot inspect what was kept. Vendors therefore differ in whether compaction is auditable.
- **Source:** https://developers.openai.com/api/docs/guides/compaction, overview and both modes; confirmed on https://developers.openai.com/api/docs/guides/context-management
- **Version:** Page as served on 2026-12-08; no beta label found on the page
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 2 (vendor comparison)

### SP-1.24

- **Claim:** Anthropic's engineering article says Claude Code's compaction keeps key decisions, unresolved bugs, and implementation details while discarding redundant tool outputs, and advises tuning a compaction prompt for recall first, then precision.
- **Mechanism:** Overly aggressive compaction can drop details whose importance only shows later, so it is safer to start by keeping too much and then trim. The article calls clearing old tool results one of the lightest forms of compaction.
- **Source:** https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents, long-horizon techniques, compaction
- **Version:** Published 2025-09-29
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 2; capstone summary rules

### SP-1.25

- **Claim:** Anthropic's memory tool lets Claude create, read, update, and delete files under a `/memories` directory that persist between sessions, and the application, not Anthropic, runs and stores those files.
- **Mechanism:** Information moved out of the window into files costs no window space until it is read back on demand (just-in-time retrieval). Anthropic recommends pairing it with compaction so memory preserves what must survive summarization.
- **Source:** https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool, introduction, "How it works", and "Using with compaction"
- **Version:** Tool type `memory_20250818`, as served on 2026-12-08
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 3 (memory outside the window)

### SP-1.26

- **Claim:** Anthropic's engineering article describes structured note-taking, where an agent writes notes such as a to-do list or NOTES.md outside the context window and reads them back later, and just-in-time retrieval, where it keeps references such as file paths and loads data only when needed.
- **Mechanism:** Both keep the window small by storing a pointer or a note instead of the full content. The article names the trade-off: runtime lookups are slower and need guidance to avoid wasting context.
- **Source:** https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents, structured note-taking and just-in-time retrieval sections
- **Version:** Published 2025-09-29
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 3

### SP-1.27

- **Claim:** The retrieval-augmented generation (RAG) paper combines parametric memory (a pre-trained seq2seq model's weights) with non-parametric memory (a dense vector index of Wikipedia accessed by a neural retriever).
- **Mechanism:** Retrieval fetches only the passages relevant to the current question into the input, so knowledge can live outside both the model and the window. This is the origin of the term the course uses for "retrieval".
- **Source:** https://arxiv.org/abs/2005.11401, abstract
- **Version:** arXiv 2005.11401; full text not read
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 3 (mention or explain depth)

### SP-1.28

- **Claim:** OpenAI's Memory FAQ states that ChatGPT memory "does not retain every detail from every conversation" and that temporary chats do not create or update memories.
- **Mechanism:** Memory is a selective store that ChatGPT decides to write to, not a recording of every chat, so a fact the user mentioned once may never reach it. It is separate from the context window of the current chat (SP-0.8).
- **Source:** https://help.openai.com/en/articles/8590148-memory-faq, sections on what memory retains and on temporary chats
- **Version:** n/a (live help page)
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 3 (user-facing memory)

### SP-1.29

- **Claim:** The Claude Help Center distinguishes chat search, which looks through past conversations when asked, from memory, which carries saved topics into new chats, and states that each project has its own memory and incognito chats are not saved to memory.
- **Mechanism:** Chat search is retrieval on demand over stored chats; memory is a curated summary loaded into new chats. Scoping memory per project limits what enters each window.
- **Source:** https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context, chat search, memory, projects, and incognito sections
- **Version:** Page as served on 2026-12-08
- **Opened:** 2026-12-08
- **Serves:** Module 01, concept 3 (user-facing memory)

### SP-U1

- **Claim:** Undergraduate students use AI chat assistants widely enough to create demand for this course.
- **Mechanism:** Not established. A Pew Research page on ChatGPT use returned an access error (HTTP 403), and I found no other primary source on student usage or job demand that I could open.
- **Source:** none opened
- **Version:** n/a
- **Opened:** n/a
- **Serves:** Demand signals

### SP-U2

- **Claim:** ChatGPT and claude.ai silently summarize or drop older turns when a single conversation outgrows the model's context window.
- **Mechanism:** Not established for either consumer product. Anthropic says only that chat interfaces "can" manage the window first in, first out (SP-1.13), and I found no OpenAI page on ChatGPT's behaviour that I could open. Forum users suspect it (see Misconceptions) but cannot confirm it. The deck must not state this as fact.
- **Source:** none opened that settles it
- **Version:** n/a
- **Opened:** n/a
- **Serves:** Module 01, concept 2

## Misconceptions and traps

| Misconception | Why it is plausible | Correction | SP- ID |
| --- | --- | --- | --- |
| The model remembers earlier messages on its own, so a chatbot only needs to send the newest message. Sourced: https://community.openai.com/t/how-chatgpt-api-remember-the-whole-history/173193 (2023-04-22) and https://community.openai.com/t/my-chatbot-api-doesnt-take-into-account-previous-messages/82204 (2023-03-03), opened 2026-12-08. | Chat apps feel continuous, so learners assume the model keeps state. In the second thread the bot "forgot" because the code overwrote the message list each turn. | Each request is independent; continuity exists only because the history is sent again, and even server-chained history is billed again each turn. | SP-0.4, SP-1.12, SP-1.13 |
| A bigger context window would stop the assistant forgetting. Sourced: https://community.openai.com/t/chat-gpt-3-forgets-information-from-earlier-in-the-thread/43734 (2023-01-24 onward, poster hoped for a 400,000-token version), opened 2026-12-08. | Forgetting looks like running out of room, so more room looks like the fix. | A larger window holds more, but accuracy still falls with length and clutter, and extended-context models were not reliably better at using their input. | SP-1.15, SP-1.17, SP-1.18 |
| Two tokenizers give the same count for the same text. Sourced: https://community.openai.com/t/official-tokenizer-has-huge-count-difference-from-openai-tokenizer/407270 (2023-10-01; a web tool said about 12k, the API said 18,870), opened 2026-12-08. | "Token" sounds like one universal unit, and online counters do not always say which encoding they use. | Each encoding has its own vocabulary and gives different counts; tiktoken is for OpenAI models, and Claude uses its own tokenizer, which itself changed at Opus 4.7. Always name the encoding. | SP-1.3, SP-1.5, SP-1.7 |
| A summary keeps everything that matters. Sourced: https://community.openai.com/t/chatgpt-remembers-the-nouns-but-forgets-the-reasoning/1403357 (2026-10-05; poster says the model keeps facts but loses the reasoning that connects them, and does not know the cause), opened 2026-12-08. | Summaries read as complete, and facts such as names and dates do survive. | After compaction the summary is all the model has of earlier turns; whatever the summary prompt does not ask to keep, such as reasons behind decisions, is lost. Keep recent turns verbatim and move must-keep facts to memory. | SP-1.22, SP-1.24, SP-1.25 |
| A token is a word. Hypothesis, inferred by me, no forum source opened. | Most short English words are one token, and the word "token" suggests a whole unit. | English tokens range from one character to one word, about four characters on average, and other languages split very differently. | SP-1.1, SP-1.3 |
| Information in the middle of a long input is always the part the model misses. Hypothesis, inferred by me from how Lost in the Middle is commonly summarized. | Lost in the Middle is the best-known result and its U-shaped curve is memorable. | Position effects depend on task and model: Chroma's needle experiment found no notable position effect, while length and distractors still hurt. | SP-1.14, SP-1.19 |
| ChatGPT or Claude memory is a bigger context window that remembers everything. Hypothesis, inferred by me. | Memory features make new chats "know" old facts, which looks like an endless window. | Memory is a separate, selective store loaded into new chats; it does not keep every detail and can be scoped or switched off. | SP-0.8, SP-1.28, SP-1.29 |
| tiktoken works offline straight after `pip install`. Hypothesis, inferred by me; I saw third-party blog titles about tiktoken connection errors but did not open them. | It is a local Python library with no API key. | The first load of each encoding downloads its vocabulary file and caches it; without that cache an offline machine cannot load the encoding. | SP-1.6 |
| A count of the message texts is the count the API will use. Hypothesis, inferred by me. | The visible text is all the learner typed. | Chat formatting adds tokens per message and per reply, and the reply itself also occupies the window. | SP-1.8, SP-1.9, SP-1.10 |

## Prerequisite map

- Learner must already be able to (confirmed by the human at Gate 0): write and run a short Python script using variables, lists, dicts, functions, and loops; install a package with `pip`; run a script from a terminal. Has used a chat assistant such as ChatGPT or Claude.
- Learner is not assumed to have (confirmed at Gate 0): any machine learning background, any LLM API experience, or an API key.
- The course must teach from zero: what a token is and why counts differ by tokenizer (SP-1.1 to SP-1.3); using tiktoken to count tokens, including naming the encoding and pre-fetching its file (SP-1.4 to SP-1.6); what a context window is and that the reply shares it (SP-1.9, SP-1.10); that chat requests are stateless and history is resent and rebilled each turn (SP-0.4, SP-1.12, SP-1.13); why long inputs degrade, at the level of evidence rather than transformer internals (SP-0.15 mention only, SP-1.14 to SP-1.19); truncation versus summarization versus retrieval and external memory (SP-1.13, SP-1.21 to SP-1.27); what consumer memory features do and do not keep (SP-1.28, SP-1.29); the chat history as a list of alternating user and assistant messages that the client resends (SP-0.4); learners know lists and dicts but not this format.
- Interpretation (mine): no linear algebra, probability, or networking knowledge is needed if transformer attention stays at mention depth.

## Rot watch

| Item | Why it may go stale | Where it will appear |
| --- | --- | --- |
| Context window sizes per model (Claude 1M and 200k, Gemini 1M) | Vendors change sizes and model lists with each release; model names on these pages already differ from 2025 names | Deck concept 1 slides, any quiz item naming a size (SP-0.2, SP-1.11) |
| Claude tokenizer change and the "about 30 percent more tokens" figure | Tied to specific model generations; a later tokenizer would change it | Deck notes on why counts differ, lab interpretation step (SP-1.7) |
| tiktoken version, encodings, and model mapping | New encodings appear with new OpenAI models (`o200k_harmony` is already newer than the Cookbook table); the Cookbook page is marked archived | Lab Step 0, capstone starter code, troubleshooting table (SP-1.4, SP-1.5) |
| tiktoken first-use download location and cache variables | Download URL and cache logic live in source code and could change in any release | Lab Step 0 and troubleshooting (SP-1.6) |
| Anthropic compaction beta headers, default trigger, and minimum | Beta features with dated headers; on demand and threshold already use different headers | Deck concept 2 vendor slide (SP-0.3, SP-1.21, SP-1.22) |
| OpenAI compaction parameters and opacity | API surface is recent; parameters and endpoints may be renamed | Deck concept 2 vendor comparison (SP-1.23) |
| Consumer memory features and plan availability | Help pages already describe current and legacy experiences and dated org rules | Deck concept 3, quiz items on memory (SP-0.8, SP-0.9, SP-1.28, SP-1.29) |
| Research results on degradation | Tested models are now old (Claude-1.3, GPT-3.5); newer models may shift curves, though 2025 tests still show decline | Deck concept 1 evidence slides; keep dates on slides (SP-1.14 to SP-1.20) |
| Memory tool type string `memory_20250818` | Dated tool versions get superseded | Deck concept 3, if named (SP-1.25) |
