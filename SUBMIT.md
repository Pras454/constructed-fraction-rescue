# SUBMIT — ConstructEd 2026 (Devpost) — paste-ready

Official: https://constructed-2026.devpost.com/ — deadline 28 Dec 2026 23:45 CST = 29 Dec 2026 12:45 WIB.
Prizes: 1st $250 / 2nd $150 / 3rd $100 cash. Only required item: project write-up.
AI assistants explicitly permitted; disclose (done below). Payout method/timing: NOT stated on official page — ask organizer if selected.

## Browser steps for parent
1. Open official page → Join hackathon (existing Devpost account).
2. Create project → paste fields below → add GitHub repo link + prototype link (GitHub Pages) after pushing this folder.
3. Optional but recommended: 60–90s screen-recording demo (captions, no voice needed — video is "if possible", not required) → YouTube unlisted → paste link.
4. Submit before deadline; screenshot confirmation.

## Project name
Fraction Rescue — Misconception Map

## Tagline
A score tells a teacher nothing. Fraction Rescue names the exact misconception behind every wrong answer — then repairs that one idea.

## Project write-up (paste)
### The educational problem
Fraction scores hide more than they reveal. Two learners can both score 5/8 while holding opposite misconceptions: one believes a bigger denominator means a bigger fraction, the other adds numerators and denominators straight across. Teaching aimed at the score misses both learners, and the misconception survives into algebra.

### The solution
Fraction Rescue is a misconception map, not a score machine:
1. An 8-item diagnostic across 8 fraction concepts, where every wrong option is tagged with the specific misconception it reveals (add-tops-add-bottoms, bigger-denominator-bigger-fraction, numerator-only, and five more).
2. A visual map showing each concept green or red with its named misconception.
3. A targeted repair: an interactive bar model (drag numerator/denominator) with a one-sentence explanation of the learner's first misconception.
4. A parallel post-test — same concepts, different numbers — so gain is measured per misconception, with CSV export for the teacher.

### Process
Built as a single offline HTML file: no account, no API key, phone-first, so it runs in a classroom with one shared phone and no connectivity. Item distractors were authored from well-documented fraction misconceptions, each mapped to a repair explanation and a parallel post-test item.

### AI disclosure
Built with an AI coding assistant, as explicitly permitted by ConstructEd 2026. Concept selection, misconception taxonomy, and evaluation design were directed by the entrant.

### Evaluation and future plans
The built-in pre/post design measures per-misconception repair rate rather than a class average; CSV export supports classroom pilot analysis today. Next steps: delayed retention test, a teacher class view aggregating misconception frequency, and expanding the bank beyond fractions.

## Built with
HTML, CSS, vanilla JavaScript (single file, offline)
