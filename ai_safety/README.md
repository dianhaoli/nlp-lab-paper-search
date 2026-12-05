# AI safety work

This branch (`claude/ai-safety-probe-evasion-review`) holds AI safety / interpretability research, kept apart from the self-improving-agents work on `claude/intelligent-albattani-ud8va3`.

## Contents
- `lit_review/`: adversarial novelty review (Dec 2026) of RL-learned probe evasion and how it transfers to held-out monitors (flagship direction A), plus candidate directions B–J (escape-cost geometry, catching and undoing evasion, baseline-inflation attacks, implicit pathways to evasion, eval awareness under RL, concept tracking, auditing RL-implanted behaviors, white-box vs black-box auditing, J-space vs CoT monitors).
  - `REPORT.md`: verdicts, scorecard, combinations, 2-week first result, scoop risk, access gaps
  - `MASTER_TABLE.md`: every relevant work, with targets touched and Direct/Partial/Adjacent
  - `FACT_CARDS.md`: per-paper cards with quotes and section locations
- The earlier sweep on self-improvement × safety/alignment/interpretability is at `research/safety_alignment/` (included in this branch's history).
