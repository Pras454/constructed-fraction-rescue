# Fraction Rescue — Misconception Map

ConstructEd 2026 entry (LeapOn, Devpost). Deadline: 28 Dec 2026 23:45 CST = **29 Dec 2026 12:45 WIB**.
Official page: https://constructed-2026.devpost.com/ · Rules: https://constructed-2026.devpost.com/rules

## The problem
A score of 5/8 tells a teacher nothing. Two learners with the same score can hold opposite
misconceptions — one thinks a bigger denominator means a bigger fraction, the other adds
tops and bottoms. Remediation aimed at the score misses both.

## What it does
1. **Diagnostic (8 items, 8 concepts).** Every wrong option is tagged with the specific
   misconception it reveals (e.g. `add-tops-add-bottoms`, `bigger-denominator-bigger-fraction`).
2. **Misconception map.** Concepts render green/red with the named misconception, so the
   learner and teacher see *which idea broke*, not just a percentage.
3. **Targeted repair.** A visual bar model (drag denominator/numerator) paired with a
   one-sentence explanation of the learner's first misconception.
4. **Parallel post-test.** Same 8 concepts, different surface numbers — gain is measured
   per concept, with a CSV export for the teacher.

## Design choices
- Single HTML file, offline, no account, no API key, phone-first — usable in a classroom
  with one shared phone and no connectivity.
- AI use disclosed per event rules: built with an AI coding assistant (explicitly permitted
  by ConstructEd; disclosure encouraged, no scoring penalty).

## Run
Open `index.html` in any browser. No build step.

## Evaluation plan
Pre/post parallel items per concept (built in). Classroom pilot metric: per-misconception
repair rate = share of learners whose tagged misconception disappears on the post-test,
reported per concept rather than as a class average. CSV export supports that analysis today.

## Limits / next
- 8 concepts, fractions only; item bank is hand-authored and small.
- Post-test is immediate; delayed retention test is the next step.
- Next: teacher class view aggregating misconception frequency across learners.
