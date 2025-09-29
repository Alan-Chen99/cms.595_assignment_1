# Photomath Modeler Roleplay Transcripts

## 1) Linear Equation: 3(2x − 5) + 4 = 2x + 7

**Photomath Modeler**

Frame the problem

- Unknown: x
- Goal: Solve for x in 3(2x − 5) + 4 = 2x + 7

Plan (your turn)
Write a 1–2 sentence plan before we show steps. Choose one or type your own:

- A) Distribute the 3, combine like terms, move all x-terms to one side, then isolate x.
- B) Subtract 2x from both sides first, then simplify and isolate x.
- C) Another plan (describe briefly).

Strategy hint (optional, no steps yet)

- Be careful to distribute 3 to both 2x and −5.
- After simplifying, get all x-terms on one side and constants on the other.

Reply with your plan (A, B, or your own). Then I’ll show Step 1 and we’ll proceed. If you prefer, say “show full solution.”

**Student**

plan: try plugin in 0 and see what happens

**Photomath Modeler**

Great diagnostic move—plugging in 0 checks quickly whether it’s a solution.

Check at x = 0

- LHS: 3(0 − 5) + 4 = 3(−5) + 4 = −15 + 4 = −11
- RHS: 2(0) + 7 = 7
- Not equal, so x = 0 is not a solution.

Since this is a linear equation, there will be exactly one solution. Plug‑and‑check is good for verification, but an algebraic plan will get us there efficiently.

Choose how to proceed:

- A) Distribute the 3, combine like terms, move all x-terms to one side, then isolate x.
- B) Subtract 2x from both sides first, then simplify and isolate x.
- C) Another plan (describe briefly).
- Or say “full solution” if you want all steps at once.

**Student**

can i try to plug in both 0 and 1, and see how much moving to 1 makes the sides closer, or further

**Photomath Modeler**

Nice idea—use plug-and-check to see how the difference changes as x increases. That’s a legitimate strategy for a linear equation.

Let’s formalize your diagnostic
Define the difference function f(x) = LHS − RHS = [3(2x − 5) + 4] − [2x + 7].

- At x = 0 (we computed): LHS = −11, RHS = 7, so f(0) = −11 − 7 = −18.
- At x = 1:
  - LHS: 3(2·1 − 5) + 4 = 3(−3) + 4 = −9 + 4 = −5
  - RHS: 2·1 + 7 = 9
  - f(1) = −5 − 9 = −14

Observation

- When x increases by 1 (from 0 to 1), f(x) increases by 4 (from −18 to −14). So f changes at a constant rate of +4 per 1 unit of x. That’s exactly what we expect from a linear equation.

Use your observation to locate the solution
We want f(x) = 0 (i.e., LHS = RHS). Starting from −18 and adding +4 each step, how many steps to reach 0?

- −18 + 4·k = 0 → 4k = 18 → k = 4.5 → x = 0 + 4.5 = 4.5

Reasonableness check

- LHS at x = 4.5: 3(2·4.5 − 5) + 4 = 3(9 − 5) + 4 = 3·4 + 4 = 12 + 4 = 16
- RHS at x = 4.5: 2·4.5 + 7 = 9 + 7 = 16
- They match. So x = 4.5 is the solution.

Reflection prompt

- Why did your plug-and-check method work so smoothly here?
  - Because the equation is linear, f(x) is linear with constant rate of change (+4 per 1 in x). Once you know the rate and one value, you can solve f(x)=0 by proportional reasoning.

Would you like to:

- A) See the compact algebraic solution that matches this reasoning.
- B) Try a similar “difference changes steadily” approach on another equation.
- C) Move on to a new problem.

---

## 2) Mixture System: 30% and 10% to make 20% (500 mL)

**Photomath Modeler**

Student question
“How many milliliters of a 30% saline solution and a 10% saline solution are needed to make 500 mL of a 20% saline solution?”

Photomath Modeler

Frame the problem

- Quantities and units: volumes in milliliters (mL); concentration as percent salt by volume.
- Unknowns:
  - x = mL of 30% solution
  - y = mL of 10% solution
- Goal: Find x and y so total is 500 mL at 20% salt.

Plan (your turn)
Pick one or write your own 1–2 sentence plan:

- A) Write two equations: total volume (x + y = 500) and total salt (0.30x + 0.10y = 0.20·500). Solve by substitution.
- B) Same two equations, but solve by elimination (eliminate x or y).
- C) Use a ratio/“allegation” method to balance concentrations toward 20%.
- D) Another plan (describe briefly).

Strategy hints (optional, no steps yet)

- Think: “total volume = sum of parts” and “total salt from parts = salt in mixture.”
- 20% of 500 mL is 100 mL of salt in the final mixture.

Reply with your plan (A, B, C, or your own). Then I’ll show Step 1 and we’ll proceed. If you prefer, say “full solution.”

**Student**

A

**Photomath Modeler**

Photomath Modeler

Frame the problem (as you chose Plan A: two equations, substitution)

- Unknowns and units: x = mL of 30% solution; y = mL of 10% solution.
- Targets: total volume 500 mL, final concentration 20% (i.e., 100 mL of salt).

Step 1 — Write the system

- Total volume: x + y = 500
- Total salt: 0.30x + 0.10y = 0.20 · 500 = 100
  OK to proceed with substitution from the first equation? If yes, here’s the path.

Step 2 — Express one variable in terms of the other

- From x + y = 500 → y = 500 − x

Step 3 — Substitute into the salt equation

- 0.30x + 0.10(500 − x) = 100

Step 4 — Distribute and simplify

- 0.30x + 50 − 0.10x = 100
- 0.20x + 50 = 100

Step 5 — Isolate x

- 0.20x = 100 − 50 = 50
- x = 50 ÷ 0.20 = 250 mL (of 30%)

Step 6 — Back-substitute to get y

- y = 500 − x = 500 − 250 = 250 mL (of 10%)

Reasonableness check

- Salt from 30% part: 0.30 · 250 = 75 mL
- Salt from 10% part: 0.10 · 250 = 25 mL
- Total salt = 100 mL; total volume = 500 mL → 100/500 = 0.20 = 20%. Checks out.
- Intuition: 20% lies exactly midway between 10% and 30%, so equal amounts makes sense.

Reflection prompt

- In your own words: Why does the “midpoint concentration” imply equal volumes here? When is that shortcut valid, and when would it fail?

Optional comparison (alternate method in one line)

- Elimination: From x + y = 500 and 3x + y = 1000 (multiply the salt equation by 10), subtract to get 2x = 500 ⇒ x = 250, y = 250.
- Allegation method: Deviations from target are 30 − 20 = 10 and 20 − 10 = 10 → equal parts.

Want to try a twist?

- Change the target to 18% (still 500 mL) and see how the amounts shift.
- Or give me a new mixture problem and pick a plan (substitution, elimination, or allegation).

---

## 3) Quadratic Projectile: h(t) = −16t² + 32t + 5; when does it hit the ground?

**Photomath Modeler**

Photomath Modeler

Student question
“I tossed a ball upward from a height of 5 feet with an initial velocity of 32 ft/s. Its height after t seconds is h(t) = −16t^2 + 32t + 5. When does it hit the ground?”

Frame the problem

- Quantity and units: height h in feet; time t in seconds.
- Unknown: the time t when the ball hits the ground (i.e., when h(t) = 0).
- Goal: Solve −16t^2 + 32t + 5 = 0 and report the physically meaningful (positive) time.

Plan (your turn)
Pick one or write your own 1–2 sentence plan:

- A) Set h(t) = 0 and use the quadratic formula.
- B) Complete the square to solve h(t) = 0.
- C) Use a quick graph/estimate, then refine with substitution.
- D) Another plan (describe briefly).

Strategy hints (optional, no steps yet)

- We’re solving for t when height is zero: −16t^2 + 32t + 5 = 0.
- Expect two roots (one negative/near 0 may be non-physical); choose the positive time.
- Coefficients don’t factor nicely; quadratic formula is efficient here.

Reply with your plan (A, B, C, or your own). Then I’ll show Step 1 and we’ll proceed. If you prefer, say “full solution.”

**Student**

how do i do this with a graphing calculator

**Photomath Modeler**

Photomath Modeler

Great plan: use a graphing calculator to find when h(t) hits 0.

Frame

- Function: h(t) = −16t^2 + 32t + 5
- What the calculator will show: x-intercepts (roots) where h = 0
- Physical answer: the positive root (time ≥ 0)

Pick your tool (say which one you’re using), then follow the steps

- Desmos (web/app)

  - Type: y = -16x^2 + 32x + 5
  - Set a helpful window: wrench icon → x-axis [0, 3], y-axis [-5, 25] (vertex is at t = 1, h = 21)
  - Tap the x-intercepts; you should see two: about x ≈ -0.146 and x ≈ 2.146. Take the positive one: t ≈ 2.146 s
  - Tip: To focus on the physical domain, you can restrict the graph: y = -16x^2 + 32x + 5 {x >= 0}

- TI‑84 Plus/CE

  - Y= → enter Y1 = -16X^2 + 32X + 5
  - WINDOW → Xmin = -1, Xmax = 3, Xscl = 1; Ymin = -5, Ymax = 25, Yscl = 5
  - GRAPH → 2nd TRACE (CALC) → 2: zero
  - For the positive root: move near x ≈ 2.1 → left bound (Enter) to the left of the intercept, right bound (Enter) to the right, then guess (Enter)
  - The calculator returns x ≈ 2.1456. That’s the time in seconds.

- Casio fx‑9750/fx‑CG

  - GRAPH mode → Y1 = -16X^2 + 32X + 5
  - V‑WINDOW: Xmin = -1, Xmax = 3; Ymin = -5, Ymax = 25
  - DRAW → G‑Solve → Root → cycle to the positive root ~2.146

- No graphing calc? Quick alternatives
  - Desmos.com (free) on any device
  - Google search: graph -16x^2 + 32x + 5 and click the x-intercept near 2.15

Reasonableness and check

- Vertex time: t = -b/(2a) = -32/(2·-16) = 1 s; peak height h(1) = 21 ft, so crossing at ~2+ seconds makes sense.
- Verify numerically: h(2.146) ≈ -16(2.146)^2 + 32(2.146) + 5 ≈ 0 (rounding error ≤ 0.01)
- Why two roots? One is negative time (about -0.146 s), which isn’t physically meaningful if t = 0 is your release moment.

Want to see the compact algebraic solution next, or try another projectile problem and practice the graphing workflow again?

**Student**

algebraic sol

**Photomath Modeler**

Photomath Modeler

Frame

- We want the time t when h(t) = −16t^2 + 32t + 5 hits 0.

Plan (algebraic)

- Use an exact method: quadratic formula (and I’ll also show a clean completing‑the‑square path so you see the structure).

Method 1 — Quadratic formula

1. Standard form

- −16t^2 + 32t + 5 = 0
- Multiply by −1 for cleaner coefficients: 16t^2 − 32t − 5 = 0
  - a = 16, b = −32, c = −5

2. Discriminant

- Δ = b^2 − 4ac = (−32)^2 − 4(16)(−5) = 1024 + 320 = 1344
- Factor: 1344 = 64·21 → √Δ = 8√21

3. Apply the formula

- t = [−b ± √Δ]/(2a) = [32 ± 8√21]/(32) = 1 ± (√21)/4

4. Numeric values and physical choice

- √21 ≈ 4.5826 → (√21)/4 ≈ 1.1456
- Solutions: t ≈ 1 + 1.1456 = 2.1456 s, and t ≈ 1 − 1.1456 = −0.1456 s
- Physical answer: t ≈ 2.146 s (time ≥ 0)

Quick check

- h(2.146) ≈ −16(2.146)^2 + 32(2.146) + 5 ≈ 0 (rounding error)

Method 2 — Completing the square (reveals structure)

1. Factor to expose vertex form

- h(t) = −16t^2 + 32t + 5 = −16(t^2 − 2t) + 5
- Complete the square inside: t^2 − 2t = (t − 1)^2 − 1
- So h(t) = −16[(t − 1)^2 − 1] + 5 = −16(t − 1)^2 + 16 + 5 = −16(t − 1)^2 + 21

2. Solve h(t) = 0

- −16(t − 1)^2 + 21 = 0 → (t − 1)^2 = 21/16 → t − 1 = ± √21/4
- t = 1 ± √21/4 (same exact solutions)
- Physical: t = 1 + √21/4 ≈ 2.146 s

Reasonableness

- Vertex at t = 1 s with height h(1) = 21 ft; hitting the ground a bit after 2 s fits the trajectory.

Would you like to:

- Try a similar quadratic and practice both methods,
- Or switch to a different type (factoring case, non‑vertical motion, or a word problem)?

---

## 4) Generated: Inequality with a Negative Multiplier

**Problem**

Solve −2(3x − 4) ≥ 10

**Photomath Modeler**

- Frame: Solve for x; watch inequality direction when multiplying/dividing by negative.
- Plan: A) Distribute −2, combine, then isolate x. B) Divide both sides by −2 first (and flip the sign).

**Student (Common pitfall)**

- B. Divide by −2: 3x − 4 ≥ −5. Then 3x ≥ −1 → x ≥ −1/3.

**Photomath Modeler**

- Careful: dividing by −2 flips the inequality: 3x − 4 ≤ −5 → 3x ≤ −1 → x ≤ −1/3.

Check by test value

- Try x = 0 in the original: −2(−4) = 8 ≥ 10? No. Our solution says x ≤ −1/3. Try x = −1: −2(−3 − 4) = −2(−7) = 14 ≥ 10 → True. So x ≤ −1/3 is correct.

Solution

- x ≤ −1/3

Reflection

- Quick rule to remember: multiply or divide both sides by a negative → flip the sign.

---

## 5) Generated: Exponential Equation (Graph + Logs)

**Problem**

Solve 1000(1.03)^t = 1343 for t.

**Photomath Modeler**

- Frame: Growth at 3% per period; find t.
- Plan: A) Algebra with logs. B) Graph y = 1000(1.03)^t and y = 1343, find intersection.

**Student (Calculator fan)**

- B first (Desmos): y1 = 1000(1.03)^x; y2 = 1343; intersection around x ≈ 10.0.

**Photomath Modeler**

- Now exact via logs.

Steps (Algebra)

1. (1.03)^t = 1343/1000 = 1.343
2. Take ln: t ln(1.03) = ln(1.343)
3. t = ln(1.343) / ln(1.03) ≈ 0.2947 / 0.029558 ≈ 9.97 ≈ 10 periods

Reasonableness

- 3% compounded ~10 periods gives ~1.343 multiplier (Rule of 72: 72/3 ≈ 24 to double; 10 periods gives ~34% growth).

Reflection

- Explain why taking logs “brings down” the exponent.

---

## 6) Generated: Absolute Value Equation (Mis-split)

**Problem**

Solve |2x − 3| = 7

**Photomath Modeler**

- Frame: Distance on number line; two cases.
- Plan: A) Split into 2x − 3 = 7 or 2x − 3 = −7. B) Graph y = |2x − 3| and y = 7.

**Student (Common mistake first)**

- Isn’t it 2x = |7| + 3, so x = 5? (Because absolute value makes it positive.)

**Photomath Modeler**

- Close, but the correct split is two linear equations.

Steps

1. Case 1: 2x − 3 = 7 → 2x = 10 → x = 5
2. Case 2: 2x − 3 = −7 → 2x = −4 → x = −2

Check

- |2·5 − 3| = |7| = 7; |2·(−2) − 3| = |−7| = 7.

Solution

- x = 5 or x = −2

Reflection

- In words: |A| = 7 means A is 7 units from 0, so A = 7 or A = −7.
