---
course: ai-long-conversations-ug
stage: 02-deck
module: 01
author: deck-writer
date: 2026-12-08
outcomes: LO-1, LO-2, LO-3, LO-4, LO-5
structure: three-concept
---

# Compact a 30-message conversation without losing the facts that matter

## Slide 1: Learning goals: you will fit a long chat into a token budget and keep the facts that matter
- Count tokens and compute the history budget
- Diagnose a "forgotten" fact in the history sent
- Compare truncation with summarization on one history
- Decide what goes to memory, then build compact.py
Visual: Three concepts in dependency order, each feeding the compact.py capstone.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <rect x="30" y="60" width="220" height="130" rx="10" class="box"/>
  <text x="140" y="105" text-anchor="middle" class="label label-strong">1 Tokens and</text>
  <text x="140" y="130" text-anchor="middle" class="label label-strong">the window</text>
  <text x="140" y="165" text-anchor="middle" class="label label-sm">sets the budget</text>
  <rect x="290" y="60" width="220" height="130" rx="10" class="box"/>
  <text x="400" y="105" text-anchor="middle" class="label label-strong">2 Truncation vs</text>
  <text x="400" y="130" text-anchor="middle" class="label label-strong">summarization</text>
  <text x="400" y="165" text-anchor="middle" class="label label-sm">shows what survives</text>
  <rect x="550" y="60" width="220" height="130" rx="10" class="box"/>
  <text x="660" y="105" text-anchor="middle" class="label label-strong">3 Memory outside</text>
  <text x="660" y="130" text-anchor="middle" class="label label-strong">the window</text>
  <text x="660" y="165" text-anchor="middle" class="label label-sm">keeps what must last</text>
  <line x1="250" y1="125" x2="290" y2="125" class="connector" marker-end="url(#arrow)"/>
  <line x1="510" y1="125" x2="550" y2="125" class="connector" marker-end="url(#arrow)"/>
  <line x1="140" y1="190" x2="300" y2="330" class="connector" marker-end="url(#arrow)"/>
  <line x1="400" y1="190" x2="400" y2="330" class="connector" marker-end="url(#arrow)"/>
  <line x1="660" y1="190" x2="500" y2="330" class="connector" marker-end="url(#arrow)"/>
  <rect x="250" y="335" width="300" height="100" rx="10" class="box-accent"/>
  <text x="400" y="380" text-anchor="middle" class="label label-strong label-mono">compact.py</text>
  <text x="400" y="408" text-anchor="middle" class="label label-sm">passes all four fact checks</text>
</svg>
```
Notes: This module has one product: a script called compact.py that takes a thirty-message chat and shrinks it to fit a token budget without losing four facts. Notice the order of the three concepts. You cannot judge whether a history is too long until you can count it, so tokens and the window come first. Once you know the budget, the two ways of fitting a history under it, cutting the oldest messages or summarizing them, make sense, and you can see which facts each one loses. Some facts are too important to trust to either, so the third concept stores them outside the window. Here, the history means all earlier messages that are sent along with a new request. Judge your progress by one test: can you say, for any fact, whether it was in the text that was sent?
Covers: LO-1, LO-2, LO-3, LO-4, LO-5

## Slide 2: Definition 1: A token is a piece of text, and the context window caps the tokens in one request
- Token: a text piece from a vocabulary (SP-1.1)
- Encoding: the named vocabulary and splitting rules (SP-1.5)
- Context window: most tokens one request holds (SP-1.9)
- History budget: window minus reserved reply room
Visual: A toy 800-token window split into a 600-token history budget and a 200-token reply reserve.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <text x="400" y="80" text-anchor="middle" class="label label-strong">Toy window: 800 tokens</text>
  <line x1="60" y1="110" x2="740" y2="110" class="connector"/>
  <rect x="60" y="140" width="510" height="110" rx="10" class="box-accent"/>
  <text x="315" y="190" text-anchor="middle" class="label label-strong">History budget</text>
  <text x="315" y="218" text-anchor="middle" class="label">600 tokens</text>
  <rect x="570" y="140" width="170" height="110" rx="10" class="box"/>
  <text x="655" y="190" text-anchor="middle" class="label label-strong">Reply</text>
  <text x="655" y="218" text-anchor="middle" class="label">200 tokens</text>
  <text x="400" y="305" text-anchor="middle" class="label label-sm">The reply shares the window with the history (SP-1.9)</text>
  <text x="400" y="360" text-anchor="middle" class="label label-sm">Real windows: 200k to 1M tokens (SP-0.2, SP-1.11)</text>
  <text x="400" y="390" text-anchor="middle" class="label label-sm">Scaled down here so 30 messages show the effect</text>
</svg>
```
Notes: A token is a piece of text, not a word. The vendor builds a fixed vocabulary of pieces, and a tokenizer cuts any text into them. OpenAI's help page gives a rule of thumb for English: about four characters per token, or three quarters of a word (SP-1.1). The context window is the cap on how many tokens one request can hold, and it counts the reply as well as your input (SP-1.9). So you subtract a reserve for the reply to get the history budget. Real windows run from 200 thousand to one million tokens (SP-0.2, SP-1.11). We scale the window down to 800 tokens so the effect shows in 30 messages. Judge a budget by arithmetic: 800 minus 200 is 600, and exactly 600 still fits.
Covers: LO-2

## Slide 3: Mechanism 1: The model keeps nothing between requests, so the history is resent and grows every turn
- Stateless: the model keeps nothing between requests (SP-0.4)
- Your program resends every prior turn (SP-1.13)
- Server-chained history is still billed again (SP-1.12)
- Input grows each turn until it overflows
Visual: Three requests as bars, each taller than the last, with the third crossing the window limit.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <text x="400" y="50" text-anchor="middle" class="label label-strong">Each request resends everything so far</text>
  <text x="400" y="85" text-anchor="middle" class="label label-sm">m = a role (user, assistant, system) plus its text</text>
  <line x1="60" y1="200" x2="740" y2="200" class="connector dashed"/>
  <text x="60" y="190" class="label label-sm">window limit</text>
  <line x1="60" y1="420" x2="740" y2="420" class="connector"/>
  <rect x="100" y="340" width="140" height="80" rx="6" class="box"/>
  <text x="170" y="386" text-anchor="middle" class="label label-sm">m1</text>
  <rect x="330" y="260" width="140" height="160" rx="6" class="box"/>
  <text x="400" y="346" text-anchor="middle" class="label label-sm">m1, m2, m3</text>
  <rect x="560" y="140" width="140" height="280" rx="6" class="box-accent"/>
  <text x="630" y="286" text-anchor="middle" class="label label-sm">m1 to m5</text>
  <text x="170" y="455" text-anchor="middle" class="label label-sm">Request 1</text>
  <text x="400" y="455" text-anchor="middle" class="label label-sm">Request 2</text>
  <text x="630" y="455" text-anchor="middle" class="label label-sm">Request 3</text>
</svg>
```
Notes: Many learners think the model remembers the chat. It does not. Each request is independent, so the program that calls the model must send the earlier messages again (SP-0.4). A message here is one entry in a list, with a role such as user, assistant, or system, and the text itself. A system message carries notes from the program, not from the person. Anthropic states that each turn's input holds all previous history plus the new message (SP-1.13). Even when a server chains the history for you, OpenAI says the old input tokens are billed again (SP-1.12). That is why the third bar in the picture is taller than the first. When a request is too long, Anthropic's API returns an error instead of cutting it silently (SP-1.10). To judge a bug report, ask what the program actually sent.
Covers: LO-2, LO-3

## Slide 4: Mechanism 1: The same text counts differently under different encodings, so name the encoding
- Same text, different encodings, different counts (SP-1.3)
- tiktoken is exact only for OpenAI encodings (SP-1.5)
- Claude counts differ; tiktoken is a proxy (SP-1.7)
- Our counting rule omits role-name tokens (SP-1.8)
Visual: Horizontal bars showing one Japanese string at 14, 9, and 8 tokens under three encodings.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <text x="400" y="60" text-anchor="middle" class="label label-strong">One Japanese string, three encodings (Cookbook, SP-1.3)</text>
  <text x="190" y="142" text-anchor="end" class="label label-mono label-sm">r50k_base</text>
  <rect x="200" y="110" width="280" height="50" rx="6" class="box"/>
  <text x="340" y="141" text-anchor="middle" class="label">14 tokens</text>
  <text x="190" y="222" text-anchor="end" class="label label-mono label-sm">cl100k_base</text>
  <rect x="200" y="190" width="180" height="50" rx="6" class="box"/>
  <text x="290" y="221" text-anchor="middle" class="label">9 tokens</text>
  <text x="190" y="302" text-anchor="end" class="label label-mono label-sm">o200k_base</text>
  <rect x="200" y="270" width="160" height="50" rx="6" class="box-accent"/>
  <text x="280" y="301" text-anchor="middle" class="label">8 tokens</text>
  <text x="400" y="385" text-anchor="middle" class="label label-sm">Same text, so the count depends on the encoding</text>
  <text x="400" y="415" text-anchor="middle" class="label label-sm">The course uses o200k_base as a proxy for other vendors (SP-1.7)</text>
</svg>
```
Notes: A token count only means something with an encoding named beside it. An encoding is the vocabulary plus the splitting rules, and each gives its own count. The Cookbook example splits one Japanese string into 14, 9, and 8 tokens under three encodings (SP-1.3). tiktoken is OpenAI's tokenizer library and is exact only for OpenAI models that use the matching encoding (SP-1.5). Claude has its own tokenizer, and Anthropic says newer models produce roughly 30 percent more tokens for the same text (SP-1.7). So our tiktoken count is a proxy, a close stand-in, for other vendors, not their real count. Our course counting rule is simplified from the Cookbook counter and leaves out role-name tokens, the extra tokens that label who is speaking (SP-1.8). Judge any count by asking: which encoding, which rule?
Covers: LO-2

## Slide 5: Mechanism 1: Long inputs can degrade answers, and studies partly disagree about position
- Liu 2023: middle positions scored lowest (SP-1.14)
- Chroma 2025: no notable needle position effect (SP-1.19)
- Chroma: more length and clutter, lower accuracy (SP-1.18)
- Older models tested; treat neither as a law
Visual: Two schematic accuracy-by-position panels, one U-shaped and one flat, labelled as shapes only.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <rect x="30" y="70" width="340" height="300" rx="10" class="box"/>
  <text x="200" y="102" text-anchor="middle" class="label label-strong">Lost in the Middle</text>
  <line x1="70" y1="330" x2="340" y2="330" class="connector"/>
  <line x1="70" y1="330" x2="70" y2="140" class="connector"/>
  <path d="M70 170 Q205 420 340 170" class="connector fill-none"/>
  <text x="85" y="135" class="label label-sm">accuracy</text>
  <text x="70" y="355" text-anchor="middle" class="label label-sm">start</text>
  <text x="205" y="355" text-anchor="middle" class="label label-sm">middle</text>
  <text x="340" y="355" text-anchor="middle" class="label label-sm">end</text>
  <rect x="430" y="70" width="340" height="300" rx="10" class="box"/>
  <text x="600" y="102" text-anchor="middle" class="label label-strong">Context Rot, 2025</text>
  <line x1="470" y1="330" x2="740" y2="330" class="connector"/>
  <line x1="470" y1="330" x2="470" y2="140" class="connector"/>
  <path d="M470 220 L740 220" class="connector fill-none"/>
  <text x="485" y="135" class="label label-sm">accuracy</text>
  <text x="470" y="355" text-anchor="middle" class="label label-sm">start</text>
  <text x="605" y="355" text-anchor="middle" class="label label-sm">middle</text>
  <text x="740" y="355" text-anchor="middle" class="label label-sm">end</text>
  <text x="400" y="425" text-anchor="middle" class="label label-sm">Schematic shapes only, not measured values</text>
</svg>
```
Notes: Longer is not safer. Liu and colleagues in 2023 moved the one useful passage through a long input and saw accuracy highest at the start or end and lowest in the middle (SP-1.14). Chroma's 2025 report tested 18 models, and in a needle test, which hides one fact, the needle, in long filler text, it found no notable position effect (SP-1.17, SP-1.19). The two partly disagree, because tasks and models differ, so teach neither as a law. Both support that more input and clutter cost accuracy, and a larger window raises how much fits, not how well it is used (SP-1.15, SP-1.18). Briefly: attention, where every token is compared with every other, grows with the square of length (SP-0.15), and models grow less reliable over many turns (SP-1.20). Judge a claim by its date and models.
Covers: LO-3

## Slide 6: Worked example 1: One message counts 12 tokens, which fits a 380-token budget
- Requirement: course counting rule, a written specification
- Rule: 3 + (3 + tokens) per message
- Input: window 500, reserve 120, one message
- Verdict: 12 fits the 380 budget, so passes
```python
import tiktoken
enc = tiktoken.get_encoding("o200k_base")
text = "tiktoken is great!"
ids = enc.encode(text)
print(len(ids))                      # 6
print(enc.decode(ids) == text)       # True
print(3 + (3 + len(ids)))            # 12
print(500 - 120)                     # 380
# 6 is the Cookbook count (SP-1.4).
# Unexecuted teaching sample: no one has run this.
```
Notes: The source of truth is our counting rule, written on the slide: three tokens to prime the reply, then three plus the token count for each message. The one message is the Cookbook's example text, and it encodes to six tokens with o200k_base (SP-1.4). The second print line shows decode giving back the original text, which is the lossless round trip (SP-1.2). The total is three plus three plus six, which is 12. The budget is 500 minus 120, which is 380, and 12 is well within it. Notice what the rule leaves out: the real chat format adds role-name tokens, so treat 12 as an estimate (SP-1.8). The six and the True come from the sources, and no one has run this code here.
Covers: LO-2

## Slide 7: Check 1: Is a six-message history within an 80-token window with 30 reserved?
- Window is 80 tokens, reserve is 30.
- History: six messages of "tiktoken is great!"
- Use the counting rule and o200k_base.
- Is the history within budget?
Visual: Three question boxes for budget, count, and verdict, with the verdict highlighted.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <rect x="40" y="170" width="210" height="110" rx="10" class="box"/>
  <text x="145" y="215" text-anchor="middle" class="label label-strong">Budget</text>
  <text x="145" y="243" text-anchor="middle" class="label label-sm">window minus</text>
  <text x="145" y="263" text-anchor="middle" class="label label-sm">reserve = ?</text>
  <rect x="295" y="170" width="210" height="110" rx="10" class="box"/>
  <text x="400" y="215" text-anchor="middle" class="label label-strong">Count</text>
  <text x="400" y="243" text-anchor="middle" class="label label-sm">prime + per</text>
  <text x="400" y="263" text-anchor="middle" class="label label-sm">message = ?</text>
  <rect x="550" y="170" width="210" height="110" rx="10" class="box-accent"/>
  <text x="655" y="215" text-anchor="middle" class="label label-strong">Verdict</text>
  <text x="655" y="245" text-anchor="middle" class="label label-sm">within or over?</text>
  <line x1="250" y1="225" x2="295" y2="225" class="connector" marker-end="url(#arrow)"/>
  <line x1="505" y1="225" x2="550" y2="225" class="connector" marker-end="url(#arrow)"/>
</svg>
```
Notes: Work this out on paper before I show the answer. The budget is the window minus the reserve, so 80 minus 30 is 50. Each message costs three plus six, which is nine, and six messages cost 54. Add three to prime the reply and the history counts 57. Fifty-seven is more than 50, so the history is over budget. The common wrong answer forgets the overhead and computes six times six, which is 36 and looks within budget. The second wrong answer compares 57 with 80 and forgets the reply reserve. If you got either, reread the definition slide: the reply lives inside the window. Judge your own answer by checking that you used all three parts: the prime, the per-message overhead, and the reserve.
Covers: LO-2

## Slide 8: Definition 2: Truncation drops the oldest messages, while summarization replaces them with a shorter one
- Truncation: drop the oldest messages first (SP-1.13)
- Summarization: replace older turns with one shorter message
- Keep term: a word that saves its sentence
- Compaction: summary plus recent messages, word for word
Visual: Two strategies side by side, one dropping old messages and one replacing them with a summary.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <text x="40" y="80" class="label label-strong">Truncation: oldest first</text>
  <rect x="40" y="100" width="300" height="80" rx="10" class="box dashed"/>
  <text x="190" y="146" text-anchor="middle" class="label">dropped: the oldest</text>
  <rect x="380" y="100" width="380" height="80" rx="10" class="box"/>
  <text x="570" y="146" text-anchor="middle" class="label">kept: the newest messages</text>
  <text x="40" y="260" class="label label-strong">Compaction: summary plus recent</text>
  <rect x="40" y="280" width="300" height="80" rx="10" class="box-accent"/>
  <text x="190" y="326" text-anchor="middle" class="label">one summary message</text>
  <rect x="380" y="280" width="380" height="80" rx="10" class="box"/>
  <text x="570" y="326" text-anchor="middle" class="label">recent messages, word for word</text>
  <text x="400" y="430" text-anchor="middle" class="label label-sm">Older turns are replaced, not only removed</text>
</svg>
```
Notes: Two strategies fit a long history under the budget. Truncation drops messages, oldest first, until the count fits. Anthropic notes chat interfaces can manage the window this way, first in, first out (SP-1.13). This course does not claim to know what any particular app does with your older turns. Summarization replaces older turns with one shorter message and keeps the newest turns word for word. A keep term is a word the summarizer looks for: a sentence of an older user message survives only if it contains one. Our summarizer is a deterministic stand-in for a model-written summary, so the lab runs offline. Judge a strategy by one question: which facts does it keep, and which rule decides?
Covers: LO-4

## Slide 9: Mechanism 2: A summary keeps only what its rule keeps, so the rule decides what the chat remembers
- Course summarizer scans older user messages only
- It keeps sentences containing a keep term
- Everything else is gone after the swap (SP-1.22)
- Models write the real summaries (SP-0.3)
Visual: Older turns flow through a summarize step into one summary, which joins the newest messages in the compacted history.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <rect x="20" y="110" width="170" height="80" rx="10" class="box"/>
  <text x="105" y="157" text-anchor="middle" class="label">Older turns</text>
  <rect x="250" y="110" width="200" height="80" rx="10" class="box-accent"/>
  <text x="350" y="145" text-anchor="middle" class="label label-strong">summarize</text>
  <text x="350" y="170" text-anchor="middle" class="label label-sm">with keep terms</text>
  <rect x="520" y="110" width="190" height="80" rx="10" class="box"/>
  <text x="615" y="145" text-anchor="middle" class="label">One summary</text>
  <text x="615" y="170" text-anchor="middle" class="label label-sm">system message</text>
  <rect x="250" y="300" width="200" height="80" rx="10" class="box"/>
  <text x="350" y="335" text-anchor="middle" class="label">Last 4 messages</text>
  <text x="350" y="360" text-anchor="middle" class="label label-sm">word for word</text>
  <rect x="520" y="300" width="190" height="80" rx="10" class="box"/>
  <text x="615" y="335" text-anchor="middle" class="label">Compacted</text>
  <text x="615" y="360" text-anchor="middle" class="label label-sm">history</text>
  <line x1="190" y1="150" x2="250" y2="150" class="connector" marker-end="url(#arrow)"/>
  <line x1="450" y1="150" x2="520" y2="150" class="connector" marker-end="url(#arrow)"/>
  <line x1="450" y1="340" x2="520" y2="340" class="connector" marker-end="url(#arrow)"/>
  <line x1="615" y1="190" x2="615" y2="300" class="connector" marker-end="url(#arrow)"/>
  <text x="400" y="440" text-anchor="middle" class="label label-sm">Only sentences with a keep term survive</text>
</svg>
```
Notes: Why does a summary lose facts? Because after the swap, the summary is all the model has of the earlier turns. Anthropic says custom compaction instructions replace the default prompt entirely, so what the prompt does not ask to keep is gone (SP-1.22). Our stand-in scans only user messages in the older part, splits them into sentences, and keeps any sentence containing a keep term, in original order. Models write the real thing (SP-0.3), but the principle is identical. Anthropic advises tuning for recall first, keeping too much and then trimming (SP-1.24). To judge a summary, do not ask if it reads well. Ask whether each named fact is still in it. A summary can look complete and be missing one safety sentence.
Covers: LO-1, LO-4

## Slide 10: Mechanism 2: A short focused history can give better answers than a long cluttered one
- Chroma LongMemEval: about 300 tokens versus 113,000 (SP-1.18)
- Same question, same relevant facts
- Focused prompts won for every model tested
- So summarizing can help, not only save space
Visual: A small relevant-only prompt beside a very large prompt with irrelevant history, not drawn to scale.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <rect x="60" y="150" width="200" height="120" rx="10" class="box-accent"/>
  <text x="160" y="200" text-anchor="middle" class="label label-strong">About 300 tokens</text>
  <text x="160" y="228" text-anchor="middle" class="label label-sm">relevant text only</text>
  <text x="160" y="320" text-anchor="middle" class="label label-strong">Better answers</text>
  <rect x="340" y="100" width="400" height="220" rx="10" class="box"/>
  <text x="540" y="180" text-anchor="middle" class="label label-strong">About 113,000 tokens</text>
  <text x="540" y="210" text-anchor="middle" class="label label-sm">relevant text plus</text>
  <text x="540" y="235" text-anchor="middle" class="label label-sm">irrelevant history</text>
  <text x="540" y="360" text-anchor="middle" class="label label-strong">Worse answers</text>
  <text x="400" y="440" text-anchor="middle" class="label label-sm">Not to scale. Chroma LongMemEval test (SP-1.18)</text>
</svg>
```
Notes: Summarizing is not only about saving space. In Chroma's LongMemEval test, every model did significantly better on a focused prompt of about 300 tokens than on a full prompt of about 113,000 tokens that included irrelevant history (SP-1.18). The question and the relevant facts were identical, so the clutter explains the gap. Chroma also found that even one distractor, a plausible near-match, lowered accuracy (SP-1.18). This is why a fact being present does not guarantee a good answer: that is the second half of diagnosing a forgotten fact. The picture is not to scale. Judge the claim carefully: the models tested are older, so treat the direction as the lesson, not the size of the gap.
Covers: LO-3, LO-4

## Slide 11: Mechanism 2: Vendors compact on the server, and one keeps a readable summary while another keeps an opaque item
- Anthropic: readable summary block, beta (SP-0.3, SP-1.21)
- Default trigger 150,000 input tokens (SP-1.21)
- OpenAI: encrypted item, opaque to developers (SP-1.23)
- Custom instructions replace the default prompt (SP-1.22)
Visual: Two columns comparing a readable Anthropic compaction block with an opaque OpenAI compaction item.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <rect x="30" y="100" width="340" height="220" rx="10" class="box-accent"/>
  <text x="200" y="145" text-anchor="middle" class="label label-strong">Anthropic</text>
  <text x="200" y="190" text-anchor="middle" class="label">readable summary block</text>
  <text x="200" y="220" text-anchor="middle" class="label label-sm">you can inspect what stayed</text>
  <text x="200" y="265" text-anchor="middle" class="label label-sm">beta, 150,000 default trigger</text>
  <rect x="430" y="100" width="340" height="220" rx="10" class="box"/>
  <text x="600" y="145" text-anchor="middle" class="label label-strong">OpenAI</text>
  <text x="600" y="190" text-anchor="middle" class="label">encrypted compaction item</text>
  <text x="600" y="220" text-anchor="middle" class="label label-sm">docs call it opaque</text>
  <text x="600" y="265" text-anchor="middle" class="label label-sm">you cannot inspect what stayed</text>
  <text x="400" y="400" text-anchor="middle" class="label label-sm">Beta features change: check dates before repeating a number</text>
</svg>
```
Notes: Vendors now offer compaction on their servers. Anthropic's compaction writes a readable summary block, and both modes are in beta (SP-0.3). Its threshold mode triggers at 150,000 input tokens by default, accepts no lower than 50,000, and then drops everything before the block (SP-1.21). OpenAI's compaction returns an encrypted item that its docs call opaque, not meant to be human-interpretable (SP-1.23). The difference matters for diagnosis: with a readable block you can check which facts survived, with an opaque item you cannot. Whatever the vendor, custom instructions replace the default prompt (SP-1.22). These are beta features, so check the dates before repeating a number. We do not use them in the lab, because they need keys.
Covers: LO-4

## Slide 12: Worked example 2: Truncating a six-message chat drops both of Sam's facts
- Requirement: written spec, sam, shellfish, 300 or fewer
- Input: six messages, assume 100 tokens each
- Output: messages 4 to 6 remain
- Verdict: within budget, but both facts LOST
Visual: Message 1 holds both facts, messages 1 to 3 are dropped, and messages 4 to 6 remain.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <rect x="40" y="40" width="720" height="80" rx="10" class="box"/>
  <text x="400" y="68" text-anchor="middle" class="label label-sm">Message 1 (user), our own example data</text>
  <text x="400" y="100" text-anchor="middle" class="label">Hi, I'm Sam. I cannot eat shellfish. I like jazz.</text>
  <line x1="220" y1="120" x2="220" y2="190" class="connector" marker-end="url(#arrow)"/>
  <rect x="40" y="195" width="360" height="110" rx="10" class="box dashed"/>
  <text x="220" y="240" text-anchor="middle" class="label label-strong">Messages 1 to 3 dropped</text>
  <text x="220" y="268" text-anchor="middle" class="label label-sm">count: 600, 500, 400, then 300</text>
  <rect x="440" y="195" width="320" height="110" rx="10" class="box-accent"/>
  <text x="600" y="240" text-anchor="middle" class="label label-strong">Messages 4 to 6 kept</text>
  <text x="600" y="268" text-anchor="middle" class="label label-sm">300 tokens, within budget</text>
  <text x="400" y="360" text-anchor="middle" class="label label-strong">Check strings: sam LOST, shellfish LOST</text>
  <text x="400" y="395" text-anchor="middle" class="label label-sm">Assumed 100 tokens per message, arithmetic only</text>
</svg>
```
Notes: The source of truth is the specification on the slide: after trimming, the history must hold Sam's name and the shellfish allergy and fit 300 tokens. This is our own six-message example, separate from the capstone data. To keep the arithmetic visible, assume each message costs exactly 100 tokens and ignore the priming tokens, so these are teaching numbers, not tiktoken counts. Truncation drops one message at a time: 600 tokens, then 500, then 400, then 300. At 300 it stops, since 300 is within budget. Messages four to six remain. Message one held both facts, so both check strings print LOST. The verdict has two parts: the budget is met, and the specification is not. Within budget does not mean the assistant still knows the user.
Covers: LO-3, LO-4

## Slide 13: Worked example 2: Summarizing with the right keep terms keeps Sam's facts in 240 tokens
- Requirement: written spec, sam, shellfish, 300 or fewer
- Input: summarize messages 1 to 4, keep 2
- Assume summary 40 tokens, others 100 each
- Verdict: 3 messages, 240 tokens, both kept
```python
# Unexecuted teaching sample: no one has run this.
# history: six messages, m1 as on the last slide
# m3 is a user message with no keep term
older = history[:-2]                 # m1 to m4
keep_terms = ["sam", "shellfish"]
summary = summarize(older, keep_terms)
print(summary["content"])
# Summary of earlier turns: Hi, I'm Sam. I cannot eat shellfish.
compacted = [summary] + history[-2:]
print(len(compacted))                # 3
# tokens: 40 + 100 + 100 = 240, within 300
# sam: kept   shellfish: kept
```
Notes: Same input, same specification, new strategy. We keep the two newest messages word for word and summarize messages one to four. The summarizer splits message one into three sentences. Hi, I'm Sam contains the keep term sam. I cannot eat shellfish contains shellfish. I like jazz contains neither, so it is dropped. Message three is a user message with no keep term, so it adds nothing, and the assistant messages are never scanned. The summary is one message, and the compacted history has three messages. With the stated assumption of 40 tokens for the summary and 100 for each recent message, the total is 240, within 300. Both check strings are present, so the specification is met. Notice the cost: the jazz sentence is gone, by design.
Covers: LO-1, LO-4

## Slide 14: Check 2: Which of Lena's two facts survive a summary with one keep term?
- Keep terms: lena only
- Older user message: two sentences, shown right
- Rule: a sentence survives with a keep term
- Which check prints LOST?
Visual: Two sentences from one message feed a result box asking which check strings are kept.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <text x="400" y="70" text-anchor="middle" class="label label-sm">Older user message 1, our own example</text>
  <rect x="60" y="100" width="320" height="90" rx="10" class="box"/>
  <text x="220" y="152" text-anchor="middle" class="label">My name is Lena.</text>
  <rect x="420" y="100" width="320" height="90" rx="10" class="box"/>
  <text x="580" y="152" text-anchor="middle" class="label">I use a wheelchair.</text>
  <line x1="220" y1="190" x2="320" y2="290" class="connector" marker-end="url(#arrow)"/>
  <line x1="580" y1="190" x2="480" y2="290" class="connector" marker-end="url(#arrow)"/>
  <rect x="200" y="295" width="400" height="90" rx="10" class="box-accent"/>
  <text x="400" y="348" text-anchor="middle" class="label label-strong">lena: ?     wheelchair: ?</text>
  <text x="400" y="440" text-anchor="middle" class="label label-sm">Keep terms: lena</text>
</svg>
```
Notes: Apply the rule sentence by sentence. The summarizer splits the message after each period, then tests each sentence for a keep term on its own. The first sentence contains lena, so it is kept. The second sentence contains no keep term, so it is dropped even though it sits in the same message. The name check prints kept and the wheelchair check prints LOST. The common wrong answer says both are kept because they came from one message. The rule works on sentences, not messages. To fix the loss, a keep term that appears in the second sentence, such as wheelchair, would save it. Judge your answer by listing, for each sentence, which keep terms it contains.
Covers: LO-3, LO-4

## Slide 15: Definition 3: External memory is a store outside the window that a new chat loads
- External memory: facts stored outside the window (SP-1.25)
- Durable fact: stays true across future chats
- Task-specific fact: true only for this task
- New chat: starts empty, then loads memory
Visual: A chat window writes durable facts to a memory file, and a new chat loads the file.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <rect x="40" y="80" width="380" height="240" rx="10" class="box"/>
  <text x="230" y="125" text-anchor="middle" class="label label-strong">Context window of one chat</text>
  <text x="230" y="190" text-anchor="middle" class="label label-sm">history: many messages</text>
  <text x="230" y="220" text-anchor="middle" class="label label-sm">summary and recent turns</text>
  <rect x="520" y="80" width="240" height="110" rx="10" class="box-accent"/>
  <text x="640" y="125" text-anchor="middle" class="label label-mono">memory.json</text>
  <text x="640" y="155" text-anchor="middle" class="label label-sm">outside the window</text>
  <line x1="420" y1="135" x2="520" y2="135" class="connector" marker-end="url(#arrow)"/>
  <text x="470" y="122" text-anchor="middle" class="label label-sm">write</text>
  <rect x="520" y="240" width="240" height="80" rx="10" class="box"/>
  <text x="640" y="278" text-anchor="middle" class="label label-strong">New chat</text>
  <text x="640" y="302" text-anchor="middle" class="label label-sm">starts empty</text>
  <line x1="640" y1="190" x2="640" y2="240" class="connector" marker-end="url(#arrow)"/>
  <text x="665" y="220" class="label label-sm">load</text>
  <text x="400" y="410" text-anchor="middle" class="label label-sm">A new chat sees only what is loaded</text>
</svg>
```
Notes: External memory means storing facts outside the window, in a file or database, and loading them when needed. Anthropic's memory tool is one example: Claude creates, reads, updates, and deletes files that persist between sessions, and the application stores them (SP-1.25). A durable fact stays true across future chats, such as a name or an allergy. A task-specific fact is true only for the current task, such as how many nights a hotel is booked. A new chat starts with an empty history, so only what you load reaches it. The reason to separate these is that a summary keeps only what its rule keeps, while a file keeps what you wrote. Judge a candidate fact with one question: will this still be true next time?
Covers: LO-5

## Slide 16: Mechanism 3: A memory file costs no window space until a new chat loads it
- Files outside the window cost no space (SP-1.25)
- Loading puts only chosen facts back in
- Choose by lifetime: durable facts go to memory
- Anthropic pairs memory with compaction (SP-1.25)
Visual: Two lanes showing task-specific facts staying in the summary and durable facts going to the memory file.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <text x="400" y="60" text-anchor="middle" class="label label-strong">Where does each fact go?</text>
  <rect x="40" y="100" width="340" height="200" rx="10" class="box"/>
  <text x="210" y="150" text-anchor="middle" class="label label-strong">Summary</text>
  <text x="210" y="195" text-anchor="middle" class="label">task-specific facts</text>
  <text x="210" y="230" text-anchor="middle" class="label label-sm">kept only if a keep term hits</text>
  <rect x="420" y="100" width="340" height="200" rx="10" class="box-accent"/>
  <text x="590" y="150" text-anchor="middle" class="label label-strong">Memory file</text>
  <text x="590" y="195" text-anchor="middle" class="label">durable facts</text>
  <text x="590" y="230" text-anchor="middle" class="label label-sm">kept because you wrote them</text>
  <text x="400" y="380" text-anchor="middle" class="label">Ask: will this still be true next time?</text>
</svg>
```
Notes: Why does a memory file help the window? Because a file costs no tokens until something reads it back, and then you choose which lines to load (SP-1.25). Anthropic's engineering article describes the same pattern as structured note-taking, notes written outside the window and read later (SP-1.26). It also names the trade-off: lookups at run time are slower and need guidance (SP-1.26). Anthropic recommends pairing memory with compaction so memory preserves what must survive summarization (SP-1.25). The design decision is what goes where. Durable facts go to the file, so a safety fact never depends on a summarizer rule. Task-specific facts stay in the summary, so unrelated chats are not cluttered. Judge a design by listing each fact and asking where it will be next week.
Covers: LO-5

## Slide 17: Mechanism 3: Consumer memory is a selective store, not a bigger window
- ChatGPT saved memories live apart from chats (SP-0.8)
- It does not retain every detail (SP-1.28)
- Claude separates chat search from memory (SP-1.29)
- Retrieval fetches relevant passages only (SP-1.27)
Visual: Three stores side by side: the chat window, selective saved memory, and on-demand search or retrieval.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <rect x="30" y="130" width="220" height="150" rx="10" class="box"/>
  <text x="140" y="190" text-anchor="middle" class="label label-strong">This chat</text>
  <text x="140" y="220" text-anchor="middle" class="label label-sm">everything sent</text>
  <rect x="290" y="130" width="220" height="150" rx="10" class="box-accent"/>
  <text x="400" y="190" text-anchor="middle" class="label label-strong">Saved memory</text>
  <text x="400" y="220" text-anchor="middle" class="label label-sm">selected facts</text>
  <rect x="550" y="130" width="220" height="150" rx="10" class="box"/>
  <text x="660" y="180" text-anchor="middle" class="label label-strong">Search or</text>
  <text x="660" y="205" text-anchor="middle" class="label label-strong">retrieval</text>
  <text x="660" y="235" text-anchor="middle" class="label label-sm">relevant passages</text>
  <text x="140" y="320" text-anchor="middle" class="label label-sm">limit: the window</text>
  <text x="400" y="320" text-anchor="middle" class="label label-sm">has its own controls</text>
  <text x="660" y="320" text-anchor="middle" class="label label-sm">loaded on request</text>
</svg>
```
Notes: Consumer products add memory, and it helps to say exactly what it is. OpenAI's FAQ says saved memories are stored separately from chat history, so deleting the chat does not delete the memory (SP-0.8). It also says memory does not retain every detail, and temporary chats do not create memories (SP-1.28). So a fact you mentioned once may never reach it. Claude's help page separates chat search, which looks through past conversations when asked, from memory, which carries saved topics into new chats, and scopes memory by project (SP-1.29). Retrieval means fetching only the relevant passages into the window (SP-1.27). The MemGPT paper models memory tiers on operating systems (SP-0.7). These features change often, so check the date. Memory is a selective store, not a bigger window.
Covers: LO-5

## Slide 18: Worked example 3: Sam's name and allergy go to a memory file and load into a new chat
- Requirement: written spec, new chat holds sam, shellfish
- Input: name, allergy, and a Friday hike
- Rule: durable facts go to the file
- Verdict: both check strings present, so passes
```python
# Unexecuted teaching sample: no one has run this.
facts = ["Name: Sam", "Allergic to shellfish"]
# The Friday hike is task-specific: it stays in the summary
json.dump({"facts": facts}, open("memory.json", "w"))
# memory.json: {"facts": ["Name: Sam", "Allergic to shellfish"]}
new_chat = [{"role": "system",
  "content": "Facts from memory: "
  + " ".join(f + "." for f in facts)}]
print(new_chat[0]["content"])
# Facts from memory: Name: Sam. Allergic to shellfish.
# sam: present   shellfish: present
```
Notes: The specification is on the slide: a new chat must contain the check strings sam and shellfish. Our own input has three facts. The name and the allergy are durable, so they go to the list, and the Friday hike is task-specific, so it stays in the summary. The code writes the list to memory.json, and the file reads exactly as the comment shows. The new chat is one system message built from the list: the prefix, then each fact followed by a period. Both check strings appear in it, ignoring case, so the specification is met. This output is derived by hand from the code, and no one has run it. Notice that the new chat holds no history at all, only the two facts.
Covers: LO-5

## Slide 19: Check 3: Which of Rui's three facts belong in a memory file?
- Fact A: I am vegetarian.
- Fact B: the hotel is booked, three nights
- Fact C: my daughter is called Ana.
- Rule: facts true next time go to memory
Visual: Three facts above two bins, a memory file and a summary, with the choice left open.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <rect x="40" y="80" width="210" height="80" rx="10" class="box"/>
  <text x="145" y="126" text-anchor="middle" class="label">A: vegetarian</text>
  <rect x="295" y="80" width="210" height="80" rx="10" class="box"/>
  <text x="400" y="126" text-anchor="middle" class="label">B: hotel stay</text>
  <rect x="550" y="80" width="210" height="80" rx="10" class="box"/>
  <text x="655" y="126" text-anchor="middle" class="label">C: daughter Ana</text>
  <text x="400" y="235" text-anchor="middle" class="label label-strong">Which bin for each?</text>
  <rect x="130" y="290" width="240" height="90" rx="10" class="box-accent"/>
  <text x="250" y="342" text-anchor="middle" class="label">memory file ?</text>
  <rect x="430" y="290" width="240" height="90" rx="10" class="box"/>
  <text x="550" y="342" text-anchor="middle" class="label">summary ?</text>
</svg>
```
Notes: Ask the lifetime question of each fact. Being vegetarian stays true next week, so it is durable and belongs in the memory file. The daughter's name also stays true. The hotel booked for three nights belongs to this trip only, so it stays in the summary. The common wrong answer is to store everything, since everything feels important. Storing the hotel would still pass a presence check, but it leaks trip details into unrelated chats and fills the load. The opposite wrong answer is to trust the summary with all three. A summary keeps only what its keep terms catch (SP-1.22), so a dietary fact can disappear. Judge your answer by giving one reason for each fact, not just a label.
Covers: LO-5

## Slide 20: Comparison summary: each concept answers a different question and fails in a different way
- Tokens: explains the limit; fails if miscounted
- Compaction: explains what survives; fails on omitted terms
- Memory: explains what persists; fails if unwritten
Visual: A three-row table giving what each concept explains, when it fails, and when it applies.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <rect x="20" y="30" width="760" height="380" rx="10" class="box"/>
  <rect x="20" y="190" width="760" height="110" class="box-accent"/>
  <line x1="210" y1="30" x2="210" y2="410" class="stroke-rule"/>
  <line x1="400" y1="30" x2="400" y2="410" class="stroke-rule"/>
  <line x1="590" y1="30" x2="590" y2="410" class="stroke-rule"/>
  <line x1="20" y1="80" x2="780" y2="80" class="stroke-rule"/>
  <line x1="20" y1="190" x2="780" y2="190" class="stroke-rule"/>
  <line x1="20" y1="300" x2="780" y2="300" class="stroke-rule"/>
  <text x="30" y="62" class="label label-strong">Concept</text>
  <text x="222" y="62" class="label label-strong">Explains</text>
  <text x="412" y="62" class="label label-strong">Fails when</text>
  <text x="602" y="62" class="label label-strong">Applies when</text>
  <text x="30" y="112" class="label label-sm">1 Tokens,</text>
  <text x="30" y="135" class="label label-sm">window</text>
  <text x="222" y="112" class="label label-sm">why a history</text>
  <text x="222" y="135" class="label label-sm">must fit a</text>
  <text x="222" y="158" class="label label-sm">budget</text>
  <text x="412" y="112" class="label label-sm">count skips</text>
  <text x="412" y="135" class="label label-sm">overhead, or</text>
  <text x="412" y="158" class="label label-sm">no encoding</text>
  <text x="602" y="112" class="label label-sm">before every</text>
  <text x="602" y="135" class="label label-sm">request</text>
  <text x="30" y="222" class="label label-sm">2 Truncation</text>
  <text x="30" y="245" class="label label-sm">and summary</text>
  <text x="222" y="222" class="label label-sm">which facts a</text>
  <text x="222" y="245" class="label label-sm">trimmed history</text>
  <text x="222" y="268" class="label label-sm">still holds</text>
  <text x="412" y="222" class="label label-sm">oldest facts</text>
  <text x="412" y="245" class="label label-sm">cut, or no</text>
  <text x="412" y="268" class="label label-sm">keep term hit</text>
  <text x="602" y="222" class="label label-sm">history is</text>
  <text x="602" y="245" class="label label-sm">over budget</text>
  <text x="30" y="332" class="label label-sm">3 Memory</text>
  <text x="30" y="355" class="label label-sm">outside window</text>
  <text x="222" y="332" class="label label-sm">which facts</text>
  <text x="222" y="355" class="label label-sm">persist into</text>
  <text x="222" y="378" class="label label-sm">a new chat</text>
  <text x="412" y="332" class="label label-sm">fact never</text>
  <text x="412" y="355" class="label label-sm">written to</text>
  <text x="412" y="378" class="label label-sm">the file</text>
  <text x="602" y="332" class="label label-sm">facts true</text>
  <text x="602" y="355" class="label label-sm">across chats</text>
</svg>
```
Notes: Read the table by columns. Each concept answers a different question. Tokens and the window tell you whether a history fits, and they fail when the count is made with the wrong encoding or without the overhead. Truncation and summarization tell you what survives inside the window. Truncation fails on facts that were said first, and a summary fails on any fact whose sentence has no keep term (SP-1.13, SP-1.22). Memory tells you what survives across chats, and fails when a fact was never written down. They also depend on each other: the budget from concept one triggers concept two, and the gaps in concept two motivate concept three. A student who can say which question each answers can choose the right tool.
Covers: LO-3, LO-4, LO-5

## Slide 21: Capstone application: Three concepts combine into compact.py, which counts, compacts, and remembers
- Count with o200k_base against a 600 budget
- Compaction: summary plus four recent messages
- memory.json holds durable facts for a new chat
- End state: RESULT: PASS, offline
Visual: Pipeline from the 30 simulated messages through counting, compaction, and memory to a PASS result.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <rect x="20" y="140" width="128" height="100" rx="10" class="box"/>
  <text x="84" y="186" text-anchor="middle" class="label label-sm">30 chat</text>
  <text x="84" y="208" text-anchor="middle" class="label label-sm">messages</text>
  <rect x="173" y="140" width="128" height="100" rx="10" class="box"/>
  <text x="237" y="186" text-anchor="middle" class="label label-sm">Count and</text>
  <text x="237" y="208" text-anchor="middle" class="label label-sm">budget</text>
  <rect x="326" y="140" width="128" height="100" rx="10" class="box-accent"/>
  <text x="390" y="197" text-anchor="middle" class="label label-sm">Compact</text>
  <rect x="479" y="140" width="128" height="100" rx="10" class="box"/>
  <text x="543" y="186" text-anchor="middle" class="label label-sm">Memory</text>
  <text x="543" y="208" text-anchor="middle" class="label label-sm">+ new chat</text>
  <rect x="632" y="140" width="128" height="100" rx="10" class="box"/>
  <text x="696" y="186" text-anchor="middle" class="label label-sm">RESULT:</text>
  <text x="696" y="208" text-anchor="middle" class="label label-sm">PASS</text>
  <line x1="148" y1="190" x2="173" y2="190" class="connector" marker-end="url(#arrow)"/>
  <line x1="301" y1="190" x2="326" y2="190" class="connector" marker-end="url(#arrow)"/>
  <line x1="454" y1="190" x2="479" y2="190" class="connector" marker-end="url(#arrow)"/>
  <line x1="607" y1="190" x2="632" y2="190" class="connector" marker-end="url(#arrow)"/>
  <text x="237" y="280" text-anchor="middle" class="label label-sm">concept 1</text>
  <text x="390" y="280" text-anchor="middle" class="label label-sm">concept 2</text>
  <text x="543" y="280" text-anchor="middle" class="label label-sm">concept 3</text>
  <text x="696" y="280" text-anchor="middle" class="label label-sm">checked by you</text>
  <text x="400" y="370" text-anchor="middle" class="label label-sm">Offline after setup: no key, no cost</text>
  <text x="400" y="400" text-anchor="middle" class="label label-sm">Replies are simulated, and the summarizer is a stand-in</text>
</svg>
```
Notes: Here is how the three concepts produce compact.py. First, count the thirty simulated messages with o200k_base and compare with the 600 budget. Our counts are a proxy for other vendors (SP-1.7). Second, compare the two strategies on the same history: truncation fits but loses facts, while compaction replaces older turns with a summary and keeps four recent messages word for word. Third, write the durable facts to memory.json and start a new chat from it. The end state is checkable by someone else: run python compact.py offline and read the printed lines. The script needs no key and no cost, because the replies are simulated and the summarizer is a stand-in. The learner chooses the keep terms and the memory list, and any design passes if the check lines pass.
Covers: LO-1

## Slide 22: Capstone application: The compacted history is one summary plus the four newest messages
- Summary: three sentences from messages 1 and 3
- Plus the four newest, word for word
- One system message leads the history
- Every older assistant reply is dropped
Visual: The five-message compacted history, with the exact summary text above the four newest messages.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <rect x="30" y="40" width="740" height="170" rx="10" class="box-accent"/>
  <text x="400" y="72" text-anchor="middle" class="label label-strong">system message: the summary</text>
  <text x="400" y="100" text-anchor="middle" class="label label-sm">Summary of earlier turns: Hi, I'm Maya. I am allergic</text>
  <text x="400" y="126" text-anchor="middle" class="label label-sm">to peanuts, so nothing with peanuts please. There will</text>
  <text x="400" y="152" text-anchor="middle" class="label label-sm">be 4 people in our group, and our total food budget is</text>
  <text x="400" y="178" text-anchor="middle" class="label label-sm">120 euros for the whole trip.</text>
  <text x="400" y="250" text-anchor="middle" class="label label-sm">plus the four newest messages, word for word</text>
  <rect x="30" y="275" width="155" height="80" rx="10" class="box"/>
  <text x="107" y="312" text-anchor="middle" class="label label-sm">message 27</text>
  <text x="107" y="336" text-anchor="middle" class="label label-sm">user</text>
  <rect x="225" y="275" width="155" height="80" rx="10" class="box"/>
  <text x="302" y="312" text-anchor="middle" class="label label-sm">message 28</text>
  <text x="302" y="336" text-anchor="middle" class="label label-sm">assistant</text>
  <rect x="420" y="275" width="155" height="80" rx="10" class="box"/>
  <text x="497" y="312" text-anchor="middle" class="label label-sm">message 29</text>
  <text x="497" y="336" text-anchor="middle" class="label label-sm">user</text>
  <rect x="615" y="275" width="155" height="80" rx="10" class="box"/>
  <text x="692" y="312" text-anchor="middle" class="label label-sm">message 30</text>
  <text x="692" y="336" text-anchor="middle" class="label label-sm">assistant</text>
  <text x="400" y="420" text-anchor="middle" class="label label-sm">Simulated data, summary first</text>
</svg>
```
Notes: This is what the model would receive after compaction. The first message has the system role, meaning it comes from the program, and holds the summary, and the other four are the newest messages, kept word for word. The summary is exactly what the keep-term rule produces from the first and third user messages, because the other older user messages contain no keep term. Three sentences survive: the greeting with the name, the allergy sentence, and the group and budget sentence. Everything else older, including every assistant reply, is gone. The summary is a stand-in for what a model would write, and Anthropic's overview also offers keeping recent turns word for word (SP-1.22). Judge the result with the check strings: maya, peanut, 4 people, and 120 euros must each appear somewhere in these five messages, and the count must be 600 or fewer by the course counting rule.
Covers: LO-1, LO-4

## Slide 23: Capstone application: The finished script ends in RESULT: PASS with all four facts kept
- Source of truth: the written capstone specification
- Requirement: within 600 tokens, F1 to F4 kept
- Requirement: F1 and F2 in the new chat
- Verdict: every requirement holds, so PASS
```text
# Unexecuted teaching sample: no one has run this step
# <n4> is a placeholder for a count a real run prints
Compaction: 30 -> 5 messages, <n4> tokens, within budget
  F1 maya: kept
  F2 peanut: kept
  F3 4 people: kept
  F4 120 euros: kept
Memory: wrote 2 facts to memory.json
New chat: 1 message, F1 and F2 present
RESULT: PASS
```
Notes: This is the module's end state: the last eight lines the finished script prints. Unexecuted teaching sample: no one has run this step, so the count stays a placeholder. Read it as a checklist. The compaction line shows 30 messages became five, within budget. Four fact lines say kept. Two facts were written to memory, and the new chat's single message holds both. Only if every line holds does the last line read PASS. The verdicts do not depend on exact counts, for two reasons from the data rules. The full history costs at least 926 tokens, an inference from SP-1.3, so it is over 600. The compacted history costs at most 492 under a planning assumption of two tokens per word, which a human run should confirm.
Covers: LO-1, LO-5

## Slide 24: Diagnostic sequence: A lost allergy means checking the history sent before blaming the model
- Symptom: shellfish check prints LOST after compaction
- Check: search original, then compacted history, for shellfish
- Result: found in message 1, absent after compaction
- Conclusion: summary rule dropped it, not the model
Visual: Symptom, a check, and a conclusion in a row, with three candidate causes ruled in or out below.
```svg
<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <rect x="20" y="120" width="210" height="120" rx="10" class="box"/>
  <text x="125" y="155" text-anchor="middle" class="label label-strong">Symptom</text>
  <text x="125" y="188" text-anchor="middle" class="label label-sm">shellfish check</text>
  <text x="125" y="210" text-anchor="middle" class="label label-sm">prints LOST</text>
  <rect x="295" y="120" width="210" height="120" rx="10" class="box-accent"/>
  <text x="400" y="155" text-anchor="middle" class="label label-strong">Check</text>
  <text x="400" y="182" text-anchor="middle" class="label label-sm">search both</text>
  <text x="400" y="202" text-anchor="middle" class="label label-sm">histories for</text>
  <text x="400" y="222" text-anchor="middle" class="label label-sm">shellfish</text>
  <rect x="570" y="120" width="210" height="120" rx="10" class="box"/>
  <text x="675" y="155" text-anchor="middle" class="label label-strong">Conclusion</text>
  <text x="675" y="188" text-anchor="middle" class="label label-sm">the summary rule</text>
  <text x="675" y="210" text-anchor="middle" class="label label-sm">dropped it</text>
  <line x1="230" y1="180" x2="295" y2="180" class="connector" marker-end="url(#arrow)"/>
  <line x1="505" y1="180" x2="570" y2="180" class="connector" marker-end="url(#arrow)"/>
  <text x="400" y="300" text-anchor="middle" class="label label-strong">Candidate causes</text>
  <text x="400" y="335" text-anchor="middle" class="label label-sm">A: never said. Ruled out: found in message 1</text>
  <text x="400" y="365" text-anchor="middle" class="label label-sm">B: summary rule dropped it. Supported: absent after compaction</text>
  <text x="400" y="395" text-anchor="middle" class="label label-sm">C: model ignored it. Ruled out: it was never sent</text>
  <text x="400" y="450" text-anchor="middle" class="label label-sm">Our own Sam example, keep terms: sam only</text>
</svg>
```
Notes: Suppose Sam's summary used only the keep term sam, and the shellfish check prints LOST. Three causes are possible. The fact was never in the history, the summary rule dropped it, or the model had the fact and ignored it. One check separates them: search the original history for shellfish, then search the compacted history. The original has it in message one, so the first cause is out. The compacted history does not, so the model never received the fact, which rules out the third cause for this run. The conclusion the check supports is the summary rule: no keep term matched that sentence. Had the fact been present in what was sent, you would then look at length and clutter (SP-1.17, SP-1.18). In the lab you run this same check on compact.py. Always check what was sent first.
Covers: LO-3

## Slide 25: Glossary for this module
Visual: A two-column table of twelve terms, each with a one-sentence meaning and the slide where it first appears.
```svg
<svg viewBox="0 0 1200 420" xmlns="http://www.w3.org/2000/svg">
  <text x="30" y="40" class="label label-strong">Token (slide 2)</text>
  <text x="30" y="62" class="label label-sm">A text piece from a fixed vocabulary.</text>
  <text x="30" y="108" class="label label-strong">Encoding (slide 2)</text>
  <text x="30" y="130" class="label label-sm">The vocabulary and rules that decide a count.</text>
  <text x="30" y="176" class="label label-strong">Context window (slide 2)</text>
  <text x="30" y="198" class="label label-sm">Most tokens one request holds, reply included.</text>
  <text x="30" y="244" class="label label-strong">History budget (slide 2)</text>
  <text x="30" y="266" class="label label-sm">The window minus room reserved for the reply.</text>
  <text x="30" y="312" class="label label-strong">Stateless (slide 3)</text>
  <text x="30" y="334" class="label label-sm">The model keeps nothing between requests.</text>
  <text x="30" y="380" class="label label-strong">Message (slide 3)</text>
  <text x="30" y="402" class="label label-sm">One list entry: a role and its text.</text>
  <text x="620" y="40" class="label label-strong">Truncation (slide 8)</text>
  <text x="620" y="62" class="label label-sm">Dropping the oldest messages until it fits.</text>
  <text x="620" y="108" class="label label-strong">Summarization (slide 8)</text>
  <text x="620" y="130" class="label label-sm">Replacing older turns with one shorter message.</text>
  <text x="620" y="176" class="label label-strong">Keep term (slide 8)</text>
  <text x="620" y="198" class="label label-sm">A word that saves a sentence containing it.</text>
  <text x="620" y="244" class="label label-strong">Compaction (slide 8)</text>
  <text x="620" y="266" class="label label-sm">A summary plus recent messages, word for word.</text>
  <text x="620" y="312" class="label label-strong">External memory (slide 15)</text>
  <text x="620" y="334" class="label label-sm">Facts stored outside the window, loaded later.</text>
  <text x="620" y="380" class="label label-strong">Durable fact (slide 15)</text>
  <text x="620" y="402" class="label label-sm">A fact that stays true across future chats.</text>
</svg>
```
Notes: Two pairs get confused most. First, token and word: a token is a piece, often shorter than a word, and counts depend on the encoding, so the same text can cost different amounts under different encodings (SP-1.3). Second, the context window and external memory: the window is the limit on one request, and it includes the reply, while memory is a separate store outside it that you load selectively (SP-1.25, SP-1.28). A related pair is truncation and summarization: truncation drops the oldest messages, while summarization rewrites them under a rule. If a student cannot say which of two terms is meant, ask for an example from Sam or Maya. Use the slide numbers to find the first definition.
Covers: LO-1, LO-2, LO-3, LO-4, LO-5
