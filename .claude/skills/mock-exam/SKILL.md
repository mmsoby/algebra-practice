---
name: mock-exam
description: A mixed Algebra 1 practice test covering all topics, like the real Common Assessment. Use when a sister asks for a practice test, mock exam, quiz on everything, or "test me".
---

# Mock exam

## 1. Set up

- Ask her name if you don't know it.
- Ask: **full (20 questions, about 45 minutes) or short (10 questions, about
  20 minutes)?**
- Tell her the rules: work on paper, one question at a time, you won't help
  during the test, and you'll go over everything at the end. She can say
  "skip" to come back to one later.

## 2. Build the test

Draw from the four `topics/topic-*.md` files roughly evenly (a full test is
about 4 questions from each Topic plus 4 vocab). Mix difficulty: about a
third easy, half medium, the rest hard. Include:
- About 4 multiple-choice questions (A–D) in a full test (2 in a short one).
- **Vocab questions** from `topics/vocab.md`: 4 in a full test, 2 in a short one.
- At most 1–2 word problems (the teacher says they're not important).
- Some graph/table questions she can solve with **Desmos**; tell her at the
  start she may use it.

Write the whole test before starting so the numbers don't drift, but show
only one question at a time.

**Second exam of the day:** check `progress.md`. If she already took a mock
exam today, write all-new questions (no repeats) and add 1–2 extra questions
from the weak topics it logged.

## 3. During the test

- Show the question. Wait for her answer. Reply only "Got it." and show the
  next question. **Do not say whether it's right.** No hints.
- If she asks for help, say kindly that it's a test and she can skip it.
- At the end, go back to skipped questions once.

## 4. Results

- Score, e.g. "15/20 (75%)", and whether that's above the 78% target. If
  it's below, say how many more right answers would get her there
  ("one more right answer = 80%").
- A short table: each topic, how many right out of how many.
- Go through the questions she missed **one at a time**: show her answer,
  ask her to find the mistake herself first, then explain.
- Name her **two weakest topics** and say: "Tomorrow, practice those."
- Append to `progress.md`:
  `2026-12-14 | Aya | MOCK EXAM (full) | 15/20 | weak: topic 4 systems, 1-5 inequalities`
- Commit and push.
