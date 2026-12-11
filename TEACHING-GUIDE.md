# Teaching guide (for the big brother)

You teach on the whiteboard. Claude drills them afterwards.

**Priority: functions.** The girls said functions (Topic 3) is what they
most need help with, so it gets the most time.

| Day | Whiteboard |
|---|---|
| Thu Dec 10 | Topic 1 (1-1 to 1-5) and Topic 2 (2-1 to 2-3): done |
| Fri Dec 11 | Day off |
| Sat Dec 12 morning | Topic 3: 3-1 Relations and functions, 3-2 Linear functions (the priority: take your time) |
| Sat Dec 12 evening | Topic 4: Systems (they just had the class test, so it can go quicker) |
| Sun Dec 13 morning | No board: full mock exam with Claude, then go over mistakes |
| Sun Dec 13 afternoon | No board: second full mock exam (new questions), then go over mistakes |
| Mon Dec 14 | Day off, or light review of Sunday's mistakes only |
| **Tue Dec 15** | **Final exam** |

## The method: I do, we do, you do (about 15 min per lesson)

This is the standard way teachers introduce a skill ("gradual release").

1. **I do (3 min):** Write the rule on the board. Solve ONE example out loud,
   saying every step: "I distribute the 3 to both terms…"
2. **We do (4 min):** Do a second example together. You hold the marker,
   **they tell you each step**. Don't write a step until one of them says it.
3. **You do (5 min):** They each solve 2 problems **alone**, on paper or on
   their own small whiteboards. Then they **hold them up at the same time**,
   so nobody copies and you see every mistake at once.
4. **Check (1 min):** Ask one sister to explain one answer to the others.
   If two of the three got it wrong, re-teach with a new example before
   moving on.

Then they go to Claude: **"I'm Aya. Practice 2-2."** You move on to the next
lesson or take a break.

Tips:
- Ask "why?" a lot: "Why did the sign flip?" The answer matters more than the number.
- When one is wrong, ask "Where's the mistake?" before saying where it is.
- Keep the **vocab word** in a corner of the board for each lesson (the
  teacher says vocab is important), and have them say it out loud.
- Have Desmos on a laptop or TV to show graphs (the teacher says Desmos is
  important too).

---

## Topic 1 (Solving equations and inequalities)

### 1-1 Operations with real numbers
**Board:** a nested picture: Real numbers → Rational (Integers → Whole → Natural) and, separately, Irrational.
Rule: rational = fraction, or a decimal that ends or repeats. Irrational = π, √ of a non-perfect square.
Closure: rational + irrational = irrational; rational × irrational (not 0) = irrational.
**I do:** sort 7, −3, 0.5, 1/3, √9, √7, π. (√9 = 3, so it's natural. √7 and π are irrational. Everything else is rational.)
**You do:** Is 4·√3 rational? → *irrational*. Is 1/2 + 0.25 rational? → *rational*.
**Watch for:** calling √9 irrational because it has a √.
**Vocab:** rational, irrational, integer, closure

### 1-2 Solving linear equations
**Board:** distribute → combine like terms → undo + / − → undo × / ÷ → check.
**I do:** 3(x + 2) − x = 14 → 3x + 6 − x = 14 → 2x + 6 = 14 → 2x = 8 → x = 4
**We do:** 5x − 2(x − 4) = 23 → 5x − 2x + 8 = 23 → 3x = 15 → x = 5
**You do:** 2(3x − 1) + 4 = 26 → *x = 4*. And x/3 − 4 = 2 → *x = 18*.
**Watch for:** −2(x − 4) becoming −2x − 8 (it's +8); distributing to the first term only.
**Vocab:** coefficient, constant, like terms, solution

### 1-3 Variables on both sides
**Board:** get x on one side. Three possible endings: x = number (one solution); true like 6 = 6 (identity, infinitely many); false like 1 = 5 (no solution).
**I do:** 4(x − 3) = 2x + 6 → 4x − 12 = 2x + 6 → 2x = 18 → x = 9
**You do:** 7x − 5 = 3x + 11 → *x = 4*. 3(x + 2) = 3x + 6 → *infinitely many*. 2x + 4 = 2(x + 1) → *no solution*.
**Vocab:** identity

### 1-4 Literal equations and formulas
**Board:** "Solve for a letter the same way you solve for x. Everything else is just a number."
**I do:** A = ½bh for h → 2A = bh → h = 2A / b
**You do:** P = 2l + 2w for w → *w = (P − 2l) / 2*. 4x − 2y = 10 for y → *y = 2x − 5*.
**Watch for:** dividing only one term: (10 − 4x)/(−2) must divide BOTH terms.
**Vocab:** literal equation, formula

### 1-5 Inequalities in one variable
**Board:** same steps as equations. **Multiply or divide by a negative → flip the sign.** Number line: open circle for < >, closed circle for ≤ ≥.
**I do:** −3x + 5 > 17 → −3x > 12 → x < −4, open circle at −4, arrow left
**You do:** 2x − 7 ≤ 9 → *x ≤ 8, closed, arrow left*. −4x + 1 ≥ 13 → *x ≤ −3, closed, arrow left*. 6 > −2x → *x > −3, open, arrow right*.
**Watch for:** flipping when dividing by a positive just because the answer is negative.
**Vocab:** inequality

---

## Topic 2 (Linear equations)

### 2-1 Slope-intercept form, y = mx + b
**Board:** draw a slope triangle: m = rise / run = (y₂ − y₁)/(x₂ − x₁). Draw four small lines: up = positive, down = negative, flat = 0, vertical = undefined. b is where the line crosses the y-axis.
**I do:** slope through (2, 1) and (6, 9) → 8/4 = 2. Then graph y = −2x + 3: start at 3 on the y-axis, go down 2 and right 1.
**You do:** slope through (−1, 4) and (3, −4) → *−2*. Write the line with slope 1/2 and y-intercept −4 → *y = ½x − 4*.
**Desmos:** type the line and click it to see the intercepts.
**Vocab:** slope, rate of change, y-intercept, x-intercept

### 2-2 Point-slope form, y − y₁ = m(x − x₁)
**Board:** "Use it when you have a point and a slope." Circle the minus signs in the formula.
**I do:** through (1, 3) and (4, 9) → m = 2 → y − 3 = 2(x − 1) → y = 2x + 1
**You do:** slope −3 through (2, 5) → *y − 5 = −3(x − 2) → y = −3x + 11*. Through (−2, 1) and (2, 9) → *y − 1 = 2(x + 2) → y = 2x + 5*.
**Watch for:** the point (−2, 1) written as (x − 2). It must be (x + 2).
**Vocab:** point-slope form

### 2-3 Standard form, Ax + By = C
**Board:** intercepts trick: cover x (x = 0) to get the y-intercept; cover y (y = 0) to get the x-intercept.
**I do:** 3x + 2y = 12 → (4, 0) and (0, 6), then draw the line through them
**You do:** 2x − 5y = 10 → *(5, 0) and (0, −2)*. Write y = 3x − 7 in standard form → *3x − y = 7*.
**Vocab:** standard form

---

## Topics 3 and 4 (Topic 3 = FUNCTIONS, the priority)

### 3-1 Relations and functions
**Board:** a mapping diagram (inputs oval → outputs oval). "Each input gets exactly ONE output." Draw the vertical line test on two graphs: a line (passes) and a sideways U (fails).
**I do:** {(1, 4), (2, 5), (1, 6)} → not a function (input 1 has two outputs)
**You do:** {(2, 3), (4, 3), (6, 5)} → *function; domain {2, 4, 6}; range {3, 5}*.
**Watch for:** "two inputs share an output, so it's not a function." Wrong: that's fine.
**Vocab:** relation, function, domain, range, independent/dependent variable, discrete/continuous

### 3-2 Linear functions
**Board:** f(x) = 3x − 4. "f(2) means plug in 2. f(x) = 8 means solve."
**I do:** f(−2) = 3(−2) − 4 = −10. f(x) = 8 → 3x − 4 = 8 → x = 4.
**You do:** g(x) = −2x + 7: g(3) → *1*; g(x) = 15 → *x = −4*. Table x: 0, 1, 2, 3 and y: 2, 6, 10, 14 → *f(x) = 4x + 2*.
**Vocab:** function notation, linear function

### Topic 4: Systems (they just had this unit's test, so go quick)
**Board:** "The solution is where the two lines cross, a point (x, y) that works in both."
**I do:** substitution: y = 2x + 1 and x + y = 10 → (3, 7)
**We do:** elimination: 3x + 2y = 16 and x − 2y = 0 → add them → (4, 2)
**You do:** y = x + 2 and 2x + y = 11 → *(3, 5)*. x + y = 8 and x − y = 2 → *(5, 3)*. Check both answers in Desmos.
**Watch for:** finding x and forgetting y; writing (y, x).
**Vocab:** system, solution of a system, consistent/inconsistent

---

## Sunday: no whiteboard

Morning and afternoon, they each do **"mock exam, full"** with Claude. The
second one uses new questions and leans on the first one's weak topics. After each, go over the
mistakes together on the board, only the lessons that came up wrong. Write down what
they missed: that is Monday's light review, if you do one.

## Your 5-minute nightly check

- Look at github.com/mmsoby/algebra-practice/blob/main/progress.md. Mock
  exams should be heading to **78%+**.
- Ask each one: "What's one mistake you fixed today?" and "Explain [a
  lesson] to me."

## When you're not around

If a sister is stuck on something alone, she says **"teach me 2-2
point-slope form"** and Jane Street's tutor teaches it by asking questions.
