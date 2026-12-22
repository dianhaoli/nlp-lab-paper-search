# Projects I'm interested in: short version

Scores are out of 5, averaged over novelty, feasibility, impact and fit. Full detail: [lit_review/REPORT.md](lit_review/REPORT.md) (A-J, scorecard in section 4), [lit_review/NEW_DIRECTIONS.md](lit_review/NEW_DIRECTIONS.md) (N1, N3), [frontier_questions/CATCHING_SCHEMING.md](frontier_questions/CATCHING_SCHEMING.md) (section 4, 12 ranked projects).

## Main project: "Evasion Forensics" (A + C combined)

- **Question:** when RL teaches a model to fool one probe, which other monitors go blind, where did the concept go, and can you spot and undo it from the weights?
- **Setup:** Qwen3-4B on Wong et al.'s open reward-hacking code ([ariahw/rl-rewardhacking-ext](https://github.com/ariahw/rl-rewardhacking-ext)).
- **First result:** about 2 weeks and 150 H100-hours.
- **Main risk:** other groups are close (Aether/Redwood, Tadepalli, Gaskins).

## Directions A-J, ranked

- **C (4.25): catch and undo evasion.** Detect it without labels by diffing the finetune, then unplant it. Best fit for my skills.
- **A (4.0): does RL-learned evasion transfer?** Same-concept probes at other layers and poolings are done. SAEs, activation oracles, NLAs, J-lens and other-concept probes are open.
- **H (3.75): hidden behaviors implanted by RL vs SFT.** Are they harder to audit?
- **B (3.5): is evasion cheaper for some probe directions?** Goodfire covered part of it.
- **D (3.5): make monitors useless by triggering false alarms.** Best as one arm of A.
- **I (3.5): white-box vs black-box auditing,** controlling for how much the model admits. Heavy engineering.
- **G (3.25): track where a concept moves after training.** Best as validation for C.
- **J (3.25): J-lens vs chain-of-thought monitors for sabotage.** High scoop risk.
- **E (3.0): evasion learned indirectly,** through documents, distillation or eval awareness. Likely to give null results.
- **F (3.0): why capability RL raises eval awareness.** Important, but the most crowded.

## Add-ons that reuse the same setup

- **Deployed probes:** does evasion beat the probe designs OpenAI and GDM actually use?
- **Probe staleness:** how much do probes decay under normal RL with no penalty? The main project needs this control anyway.
- **N3:** split evasion into "said something different" vs "represented it differently". Cheap, and looks novel.
- **N1:** does evolution strategies (ES) learn deeper evasion than GRPO? Also looks novel.
- **Leakage curve:** how much accidental training on chain of thought does it take before a model hides its reasoning?

## Recommendation

- Do A + C, with N3 as the analysis and probe staleness as the control. Skip E, F and J for now.
- Before committing, read "Probes as Training Signals" (NeurIPS 2026, [listing](https://neurips.cc/virtual/2026/166021)). It has not been read yet and could overlap with A.
