# Example: before and after the three-concept deck structure

Two decks for the same course, made by the pipeline. Use them as a reference for what the
`structure: three-concept` rule in `deck-writer.md` changes on the slides.

**Topic:** How AI Handles Long Conversations: Context Windows, Summarization, and Memory
**Audience:** Undergraduate
**Modules:** 1

| File | How it was made | Slides |
| --- | --- | --- |
| `deck-before-original.pdf` | The pipeline before this branch: the deck opens and closes on the capstone's state | 20 |
| `deck-after-three-concept.pdf` | The pipeline on this branch: learning goals, then three concepts (definition, mechanism, worked example, check), then summary, capstone application, diagnostic sequence and glossary | 21 |

Both decks come from the same approved syllabus and the same lab and quiz, and both pass
`check_package.py` with no findings. Neither course was approved at Gate 2.

## Read with care

- **The layout is not a fair comparison.** The after deck had one extra round in which the deck
  writer fixed text overflowing its boxes. The before deck did not. Its slides 11 and 12 overlap
  badly, and several others have text running out of a box. Compare the teaching, not the look.
- **Token counts on the slides were measured by an AI assistant** with tiktoken (`o200k_base`),
  not re-checked by a person.
- **The after deck's worked examples use the capstone data**, so some numbers the lab and quiz ask
  learners to predict are already shown on the slides.
- **One run each.** A second run of either pipeline would give a different deck.
