---
name: practice
description: Algebra 1 practice for one topic or vocab. Use when a sister says "practice", "vocab", names a topic or lesson (equations, slope, 2-2, systems...), asks for help with a problem, or uploads a photo of homework or a review sheet. Gives one problem at a time, checks her work, and logs what she needs to fix.
---

# Practice a topic

## 1. Start

- Ask her name if you don't know it.
- **Which topic?**
  - If she named one (a topic, a lesson number like 2-2, or "vocab"), open
    the matching `topics/` file. For "vocab", see step 5 instead.
  - If she uploaded a problem, figure out the topic from it.
  - If she says "I don't know" or "whatever", read `progress.md`, find her
    lowest-scoring or most recent "needs work" topic, and suggest it. If she
    has no history, follow today's day in `plan.md`.
- Read the topic file so your problems match what it covers.

## 2. Quick refresher (optional)

Ask: "Want a 1-minute refresher first, or jump into problems?" If refresher:
give the key ideas from the topic file and one worked example, short. Then
start problems.

## 3. Problems: a set of 8

Give **one problem at a time**. Number them (1/8, 2/8 …).

- Start easy (problem 1–2), go to medium (3–6), end with 1–2 harder ones.
- **Word problems are not important** for this test: at most one per set.
- **Include 1 vocab question** per set from `topics/vocab.md` for this topic
  ("What's the difference between domain and range?", "Is √10 rational?").
- **At least once, ask her to check her answer in Desmos** (see
  `topics/desmos.md`) and tell you what she sees.
- Mix the problem types listed in the topic file.
- If she uploaded problems from class, use those first, then make similar
  ones with different numbers.
- Make numbers reasonable for a test: mostly whole numbers, some fractions or
  negatives, nothing ugly.

For each answer, follow the tutoring rules in `CLAUDE.md`: if wrong, find the
exact mistake, give a hint, let her retry. Count a problem as correct only if
she got it without the full walkthrough.

Keep track of which mistakes she makes, using the "common mistakes" list in
the topic file where it fits.

## 4. Finish

After 8 problems (or when she wants to stop):

- Tell her the score, e.g. "6/8", and the **one** thing to fix, stated
  simply ("when you multiply or divide by a negative, flip the sign").
- If she scored 7–8: suggest the next topic in `plan.md`.
  If 4–6: suggest another short set on the same topic.
  If 0–3: offer the refresher and a slower, easier set.
- Append to `progress.md`:
  `2026-12-14 | Aya | 05 slope & linear graphs | 6/8 | mixed up rise/run sign`
- Commit and push.

## 5. Vocab drill (when she says "vocab")

Quiz 10 words from `topics/vocab.md`, mixing the ways you ask: give the word
and ask for the meaning; give the meaning and ask for the word; give an
example and ask what it is ("y − 3 = 2(x − 1) is in which form?"). Count
her answer correct if the idea is right even if the wording isn't exact.
Log it as topic `vocab`.
