# Handoff note (from the cloud Claude Code session, Dec 10, 2026)

Paste this into a local Claude Code session on the Mac, or say "read HANDOFF.md".

## First thing to do

```
git clone https://github.com/mmsoby/algebra-practice
open algebra-practice/lesson-plans.html
```

(If it's already cloned: `git -C algebra-practice pull`.)

## Who and what

- The user is helping his three sisters (13, 8th grade, Bryant Middle School,
  Dearborn Public Schools, Michigan) with two things.
- Claude accounts are 18+, so the sisters use his Claude account in Claude
  Code. Aya's GitHub account is **Ayasoby**.

## Repo 1: `mmsoby/arabic-reading` (private, done)

- Each day a sister photographs an English book page; Claude translates it
  into simple MSA with full harakat; she reads it aloud.
- `CLAUDE.md` (settings: `harakat_level: 1`, `daily_goal: 1`),
  `.claude/skills/read-page/SKILL.md`, `books/<book>/` with `pages/p-NNN.md`
  (shared across sisters), `vocab.md`, `progress.md`.
- Ayasoby was invited as a collaborator.
- Phase 2 idea (not started): simple HTML reader with record-yourself audio.

## Repo 2: `mmsoby/algebra-practice` (private, just pushed)

**Test: Algebra 1 Common Assessment (Semester 1 final), Tuesday Dec 15, 2026.
Target 78%+** (Bryant's past bar for high school Algebra 1 credit).

From the teacher's calendar (textbook looks like enVision Algebra 1):
- Topic 1: 1-1 real numbers, 1-2 linear equations, 1-3 variables both sides,
  1-4 literal equations, 1-5 inequalities
- Topic 2: 2-1 slope-intercept, 2-2 point-slope, 2-3 standard form
- Topic 3: 3-1 relations and functions, 3-2 linear functions
- Topic 4: systems (lessons not listed; assumed graphing/substitution/
  elimination; class test was Dec 10). Not yet confirmed with the girls.
- Teacher's handwritten notes: **vocab and Desmos IMPORTANT, word problems
  NOT important.**
- **The girls said they most need help with functions (Topic 3)**, so the
  plan puts functions first.

Files:
- `lesson-plans.html`: the brother's click-through page. Week plan, then one
  screen per lesson: board text, I do / we do, watch for, vocab, Desmos tip,
  10 questions with reveal-able answers. **This is what he wants open.**
- `TEACHING-GUIDE.md`: same lesson plans as text. He teaches on a
  whiteboard using I do / we do / you do.
- `plan.md`: day-by-day schedule (Thu 3-1; Fri 2-1 + 3-2; Sat 2-2, 2-3,
  Topic 1 review; Sun Topic 4 + functions review; Mon full mock exam).
- `CLAUDE.md` + skills: `practice` (8 problems one at a time),
  `mock-exam` (10 or 20 questions, no hints, results vs 78%), and
  `socratic-tutor` (Jane Street's open-source skill, MIT, unchanged; "teach
  me ___").
- `topics/`: one file per Topic, plus `vocab.md` and `desmos.md`.
- `progress.md`: score log the skills append to.

## Still to do

1. Open `lesson-plans.html` for him (above).
2. He adds Ayasoby as a collaborator:
   github.com/mmsoby/algebra-practice/settings/access
3. Confirm with the girls that Topic 4 is systems; adjust `topics/topic-4-systems.md`
   and the page if not.
4. Tonight (Thu Dec 10) he was about to teach **3-1 Relations and functions**.
   Next: Fri 2-1 then 3-2.
5. Not yet tested end to end with a real session ("I'm Aya. Practice 3-1.").

## Preferences noted

- He wants files on his machine / in repos, not claude.ai artifacts. (An
  artifact copy of the lesson page exists; he may want it deleted.)
- Keep things simple and lightweight; prefer tried-and-tested open-source
  skills over custom ones.
