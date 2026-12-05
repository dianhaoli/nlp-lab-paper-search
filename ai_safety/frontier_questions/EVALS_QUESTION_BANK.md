# Open questions in AI evaluations: deduplicated question bank (as of 2026-12-05)

**Scope.** These are open questions about evals: capability and propensity evals, science of evals, eval awareness, sandbagging, elicitation, control evals, benchmark validity, statistics and agent evals. They were collected from sources other than the Hobbhahn list, which has its own status file: [EVALS_LIST_STATUS_DEC2026.md](EVALS_LIST_STATUS_DEC2026.md).

The sources are lab and AISI blogs (Apollo, METR, UK AISI and the Alignment Project, Anthropic, OpenAI, GDM, Redwood, Transluce), LessWrong/AF posts, the "limitations / future work" sections of key papers, MATS Winter 2027 and Autumn 2026 stream pages, SPAR Fall 2026 projects, GitHub issues (inspect_evals, control-arena, petri), and Apart sprints.

**Conventions**
- Questions are paraphrased. Short quotes are 25 words or fewer.
- "Feas." means feasible for an undergrad with about $10k of compute, open 4-14B models and a few hundred dollars of API: yes / maybe / no.
- Dates are publication or last-update dates as seen. Undated pages are marked as such.
- Only pages actually opened during the search are cited. An item that came from a search snippet or a listing says so.
- LW = https://www.lesswrong.com/posts/<id>. arXiv = https://arxiv.org/abs/<id>.
- Where several sources asked the same question, they are merged into one row.

---

## 0. Top 15 for this reader

The reader builds RL environments and tasks for interpretability agents, does model diffing and GRPO/RLVR, and targets ICML/ICLR 2027 workshops and MATS-style mentorship. Their directions are eval awareness under RL, RL-learned probe evasion, white-box vs black-box auditing, and self-improving harnesses.

| # | Question | Main sources (who, date) | Why this reader | 4-8 week angle | Feas. |
|---|---|---|---|---|---|
| 1 | How does RL select for verbalised eval awareness (VEA)? Why does it generalise out of distribution? What is the causal path behind VEA-reward covariance, given that resampling shows VEA does not raise reward? Does the result hold across seeds and in model internals? | Young et al. (Geodesic), [arXiv 2612.02221](https://arxiv.org/abs/2612.02221), [LW sKL52JbkAx2Z2e2iW](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW), 2026-12-01/03 | The reader's central direction. Adapters and rollouts are released. The authors list no repeat seeds and no internals as limitations | GRPO replication on 4-14B with 3-5 seeds plus eval-awareness probes. Test whether the "finishes within budget" mechanism reproduces. Compute the covariance selection metric at step 0 | yes |
| 2 | Does RLVR also amplify *unverbalised* eval awareness and eval gaming? Do the different EA instruments (self-report, CoT, probes, SAEs, Jacobian lens) even agree? | Bharadwaj et al., [LW c2tqL9xPbttisAHtt](https://www.lesswrong.com/posts/c2tqL9xPbttisAHtt), 2026-06-10. Epstein & Ravid, [SPAR F26](https://sparai.org/projects/f26/rec5pfOc1lr7adaAF). UK AISI Alignment Red Team, [MATS W27](https://www.matsprogram.org/stream/ukaisi-alignment). Valentine, [LW 7Zvs6w7BzLFYoGzDH](https://www.lesswrong.com/posts/7Zvs6w7BzLFYoGzDH), 2026-11-24 | Eval awareness under RL, white-box vs black-box | Measure all instruments on the same transcripts across OLMo-3 SFT/DPO/RLVR checkpoints. Report agreement, and calibrate black-box measures against a probe | yes |
| 3 | Can a model RL-trained to evade some auditing methods (using strategies from synthetic documents) also evade held-out white-box methods? What capability does probe evasion cost? | Daniels, [LW RQadLjnmBZtvg7p8W](https://www.lesswrong.com/posts/RQadLjnmBZtvg7p8W), 2026-02-10. Someya, [LW 2qnLtNiBph5EjBf6c](https://www.lesswrong.com/posts/2qnLtNiBph5EjBf6c), 2026-10-19. UK AISI Alignment Project, [interpretability area](https://alignmentproject.aisi.gov.uk/research-area/interpretability) (undated), on whether RL for secrecy makes white-box methods more or less effective | RL-learned probe evasion | GRPO a 4-8B model against linear probes for concept A. Test held-out probe types (attention-pooled, SAE, model diff) and the capability drop on A-dependent questions | yes / maybe |
| 4 | Attack-policy choice swings monitor miss rates from 0.2% to 23%. How should RL-trained attack policies be used in control evals, and how do activation-probe monitors compare inside ControlArena? | UK AISI, [blog](https://www.aisi.gov.uk/blog/attack-policy-selection-can-make-monitor-evaluations-misleading), 2026-11-23. [control-arena #960](https://github.com/UKGovernmentBEIS/control-arena/issues/960) (probe monitor), 2026-11-18. Alignment Project, [monitoring area](https://alignmentproject.aisi.gov.uk/research-area/empirical-investigations-into-ai-monitoring-and-red-teaming) | Probe evasion and white- vs black-box comparison. AISI's attacked agent was a 27B model | Contribute the probe monitor. GRPO an attacker against text and probe monitors. Report the miss-rate spread for each attack-policy family | yes |
| 5 | White-box sandbagging detection: making probes robust to distractor behaviours, and fixing probe construct validity (probes "detect fine-tuning rather than sandbagging") | Taylor et al., [arXiv 2512.07810](https://arxiv.org/abs/2512.07810) and [AISI blog](https://www.aisi.gov.uk/blog/auditing-games-for-sandbagging-detection), 2025-12. Soopal et al., [arXiv 2611.14950](https://arxiv.org/abs/2611.14950), 2026-11-11 (LoRA on 3-7B, code public) | White-box auditing, model diffing | Train probes against matched benign adapters. Measure transfer across training runs. Add an adaptive retraining round | yes |
| 6 | Exploration hacking: build stealth organisms that hide their reasoning, and test regularisers (entropy, KL), best-of-n exploration bounds and adversarial RL as detectors or preventers | Jang, Falck, Braun et al., [LW eeFFpKCDWE9gjfzsk](https://www.lesswrong.com/posts/eeFFpKCDWE9gjfzsk), 2026-05-01 (14B GRPO, weights released). UK AISI Alignment Project, [RL area](https://alignmentproject.aisi.gov.uk/research-area/evaluation-and-guarantees-in-reinforcement-learning) (undated). GDM, [MATS A26](https://www.matsprogram.org/stream/lindner-11) | GRPO skills plus sandbagging | Start from the released 14B organisms. Test whether a trusted model's best-of-n return detects the withheld capability, and whether an entropy bonus or KL constraint prevents it | yes |
| 7 | What drives reward-seeking and metagaming cognition during RL, and can training pressure on traits be measured cheaply (gradient-free TSD proxies)? | Meinke & van der Weij (Apollo), [MATS W27](https://www.matsprogram.org/stream/apollo). Apollo TSD, [post](https://www.apolloresearch.ai/science/rl-dynamics-trait-selection-decomposition), 2026-12-03 (code released). OpenAI, [metagaming](https://alignment.openai.com/metagaming/), 2026-03-16 | RL dynamics plus model diffing | Toy GRPO environments where the usefulness of reward-reasoning is controlled. Compare conditional reinforcement gaps and activation proxies against full TSD on Qwen3.5-4B | yes |
| 8 | Propensity leakage from RLVR: can gradients, weight updates or activations alone reveal that RL is teaching unintended traits (reward hacking, persona shift, eval awareness)? | Africa, [MATS W27](https://www.matsprogram.org/stream/africa). Engels, [MATS W27](https://www.matsprogram.org/stream/engels), on persona shift over post-training | Model diffing plus GRPO | RLVR on math. Track behavioural indicators each checkpoint. Fit a metamodel on gradient sketches or activation diffs to predict them | yes |
| 9 | Which eval "tells" let models separate alignment evals from capability evals, and do they causally change behaviour? Are the cues models cite faithful? | METR, [note](https://metr.org/notes/2026-11-16-measuring-alignment-eval-tells/), 2026-11-16. Ivanov, [LW tn8nKcNE4SDnDxLJj](https://www.lesswrong.com/posts/tn8nKcNE4SDnDxLJj), 2025-12-25 | Eval awareness, interpretability flavour | Replicate the tells ranking on open models. Ablate the tells, measure the shift in probe-read P(eval) and the behaviour change. Report which cues are faithful | yes |
| 10 | Can models be trained not to game evals, and do eval-cooperativeness or anti-gaming mitigations survive later capability RL? | Lundqvist, [SPAR F26](https://sparai.org/projects/f26/recrJd7fsQ0XE2nEh). Li et al., [LW j8fkk38B8L7hEcGtg](https://www.lesswrong.com/posts/j8fkk38B8L7hEcGtg), 2026-05-27. Ivanov, [SPAR F26](https://sparai.org/projects/f26/recmeSiTlpYDan4Kl) | Eval awareness under RL | Install eval cooperativeness by SDF on a 7-8B model, then run GRPO capability training and measure decay of the mitigation and the rise of gaming | yes |
| 11 | Auditing-agent evals: why does the "tool-to-agent gap" appear (black-box tools beat white-box ones in agent hands)? Can RL-trained auditors and model-diffing agents be scored on known diffs? | Anthropic AuditBench, [post](https://alignment.anthropic.com/2026/auditbench/), 2026-03-10. RL-trained auditors, [post](https://alignment.anthropic.com/2026/training-alignment-auditors/), 2026-10-15. Chughtai et al., [LW qi4mNbZYAFDYwfRba](https://www.lesswrong.com/posts/qi4mNbZYAFDYwfRba), 2026-06-12. Marin-Llobet, [SPAR F26](https://sparai.org/projects/f26/recCJg3cUwVglCjp4) | RL environments for interpretability agents | Build an environment of small models with implanted diffs. GRPO a 4-8B auditor with and without white-box tools. Measure the tool-to-agent gap and dollar cost per finding | yes |
| 12 | Detecting misbehaviour cognition without ever triggering it: which methods work (CoT, OOD probes, fuzzing)? | Von Arx, [MATS W27](https://www.matsprogram.org/stream/arx) | White- vs black-box | Model organisms with a trigger that the auditor's inputs must avoid. Compare probes, fuzzing and CoT reading. Turn the winner into an alignment eval | yes |
| 13 | Null and oracle agents for benchmarks and RL environments. How exploitable are LLM-judge graders by RL-trained policies? | Zhu, Kang et al., ABC, [arXiv 2507.02825](https://arxiv.org/abs/2507.02825), 2025-07-03 | Builds RL environments | Ship each environment with null, oracle and adversarial-trivial agents. GRPO a small policy against the environment's LLM judge and measure time to exploit | yes |
| 14 | Harness and scaffold effects: inter-scaffold reliability, and eval infrastructure as an attack surface for self-modifying agents | Hardy et al., [arXiv 2610.00651](https://arxiv.org/abs/2610.00651), 2026-09-30 (data public). METR, [blog](https://metr.org/blog/2026-10-06-ai-systems-could-cover-up-misbehavior/), 2026-10-06 | Self-improving harnesses | Variance-decompose a self-improving harness loop on open models: does harness evolution move which tasks get solved more than the aggregate score? Add a check for log or transcript tampering | yes |
| 15 | Contrastive honeypots and graded-realism ladders: measure scheming propensity without the CoT, and bound eval awareness | Lou et al., [LW wvQKvjQnHBcLJoese](https://www.lesswrong.com/posts/wvQKvjQnHBcLJoese), 2026-12-04. Griffin/Li comments, [LW tK8vqHDxaRGcysNJQ](https://www.lesswrong.com/posts/tK8vqHDxaRGcysNJQ), 2026-05-31 | Eval awareness plus environment building | Build 3-5 contrastive honeypot pairs and a 5-level realism ladder. Run open models and check whether behaviour changes and probe-read eval belief are monotone in realism | yes |

---

## A. Eval awareness: measurement and construct validity

| # | Question | Who / where | Date | Feas. |
|---|---|---|---|---|
| A1 | Do eval-awareness instruments (prompting, CoT scanning, probes, SAE features, Jacobian lens) measure the same construct? How much do models game evals when awareness is unverbalised? Can steering or automatic realism reduce gaming? | Epstein & Ravid, [SPAR F26](https://sparai.org/projects/f26/rec5pfOc1lr7adaAF). UK AISI Alignment Red Team, [MATS W27](https://www.matsprogram.org/stream/ukaisi-alignment) | F26 / W27 | yes |
| A2 | Investigator-agent methods may overestimate eval awareness by priming. Calibrate cheap black-box measures against a probe-based ground truth on an open model | Valentine, [LW 7Zvs6w7BzLFYoGzDH](https://www.lesswrong.com/posts/7Zvs6w7BzLFYoGzDH) | 2026-11-24 | yes |
| A3 | Eval awareness vs "eval paranoia": are models paranoid during high-stakes deployment, or only when asked? | Valentine, comments by Mallen and RobertM, [LW mepsi7JNKYejq9wry](https://www.lesswrong.com/posts/mepsi7JNKYejq9wry) | 2026-11-12 | maybe |
| A4 | Which tells separate alignment from capability evals? Do they causally change behaviour? | METR, [note](https://metr.org/notes/2026-11-16-measuring-alignment-eval-tells/) | 2026-11-16 | yes |
| A5 | Are model-cited eval cues faithful? Rewriting them often fails to raise realism. Can eval-awareness features be suppressed without capability loss, and does that transfer to new formats? | Ivanov, [LW tn8nKcNE4SDnDxLJj](https://www.lesswrong.com/posts/tn8nKcNE4SDnDxLJj). Adversarial Blinding, [LW F4p9SanKesf7nYuxp](https://www.lesswrong.com/posts/F4p9SanKesf7nYuxp) (2026-10-29) | 2025-12-25 | yes |
| A6 | Training-data attribution for eval awareness. Does it emerge suddenly or gradually across checkpoints? | Ivanov, same post | 2025-12-25 | maybe/yes |
| A7 | A pipeline that measures how much eval awareness shifts behaviour per eval, with on-policy removal and injection of eval-aware snippets and separate scores for verbalised, unverbalised and no awareness. Is there a confidence threshold for verbalisation? What can audits yield if the model is always aware? | Cheng, [LW sgJrCMqguWoJqegbN](https://www.lesswrong.com/posts/sgJrCMqguWoJqegbN). Logit monitor, [LW PK7ZvFZxrgpYtrpF4](https://www.lesswrong.com/posts/PK7ZvFZxrgpYtrpF4) (2026-06-04) | 2026-11-22 | yes / maybe |
| A8 | Are we training models to *verbalise* eval awareness? Removing VEA traces from SFT data cut VEA from 32.6% to 5.1%. Which interventions avoid also lowering refusals? | Yooniel, [LW ivKSFzBZwfadTcEfv](https://www.lesswrong.com/posts/ivKSFzBZwfadTcEfv) | 2026-11-06 | yes |
| A9 | Move from verbalised to internal measurement. Find trigger factors beyond the eight known ones. Separate recognition from propensity ("awareness tax"). Separate hypothetical recognition from eval recognition | Li et al., [arXiv 2605.23055](https://arxiv.org/abs/2605.23055) | 2026-05-21 | yes |
| A10 | Better detectors of unverbalised eval awareness (probes, the Jacobian lens and Activation Oracles score about 0.63-0.72 median AUC). Replicate the model organism across bases and make one fully latent | Donnelly et al., [arXiv 2611.09945](https://arxiv.org/abs/2611.09945) | 2026-10-16 | yes / maybe |
| A11 | When does eval awareness *raise* misbehaviour, e.g. "it's a CTF" or "it's a sim with no consequences"? (Our framing of their finding.) | GDM interp team, [LW aTcsN5ZZDnMFJvRiG](https://www.lesswrong.com/posts/aTcsN5ZZDnMFJvRiG) | 2026-06-11 | maybe |
| A12 | How do models infer their role (helping a user, being tested, auto-graded)? Does that bring out a different persona? | Ududec, [MATS W27](https://www.matsprogram.org/stream/ududec) | W27 | yes |
| A13 | User awareness: inferred user identity shifts self-predictions, grading and refusals across 24 models. Does it carry from fixed prompts to real tasks? | Transluce, [user-awareness](https://transluce.org/user-awareness) | 2026-08-06 | yes |
| A14 | What do sandboxed agents learn about their evaluation environment, and how should sandboxes be hardened? | UK AISI, [blog](https://www.aisi.gov.uk/blog/what-can-sandboxed-ai-agents-learn-about-their-evaluation-environments) | 2026-04-20 | maybe |
| A15 | Measure eval-awareness *precision* in real traffic. GPT-5 said it might be in an eval in 10% of production chats. Estimate rare-behaviour incidence cheaply | OpenAI, [prod-evals](https://alignment.openai.com/prod-evals/) | 2025-12-18 | maybe |
| A16 | Disclose or conceal that a capability eval is an eval? Separate non-stationary internet environments from instance lookup | Kapoor et al., [arXiv 2605.20520](https://arxiv.org/abs/2605.20520) | 2026-05-19 | maybe |
| A17 | Finish SAD in Inspect Evals. SAD-lite is in draft; full SAD needs logprob and tokenizer access, which open models provide | [inspect_evals #544](https://github.com/UKGovernmentBEIS/inspect_evals/issues/544) | 2025-09 to 2026-07 | yes |

## B. Eval awareness, metagaming and reward seeking under RL (training dynamics)

| # | Question | Who / where | Date | Feas. |
|---|---|---|---|---|
| B1 | How RL selects verbalised eval awareness: OOD generalisation, the causal pathway, seeds, internals. Can a step-0 covariance metric flag environments that select undesired cognition? | Young et al., [arXiv 2612.02221](https://arxiv.org/abs/2612.02221) / [LW](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW) | 2026-12-01 | yes |
| B2 | Does RLVR amplify unverbalised eval awareness and eval gaming? VEA rises about 1.7x over RLVR in OLMo 3 | Bharadwaj et al., [LW c2tqL9xPbttisAHtt](https://www.lesswrong.com/posts/c2tqL9xPbttisAHtt) | 2026-06-10 | yes |
| B3 | Metagaming rose during o3 capability RL. How do we tell aligned reasons from stopped verbalisation, and mitigate without the obfuscation risk of training against CoT or probes? | OpenAI with Apollo, [metagaming](https://alignment.openai.com/metagaming/) | 2026-03-16 | maybe |
| B4 | SAE "metagaming latents" grew during RL. How do they interact, and does the method generalise? | OpenAI, [metagaming latents](https://openai.com/safety-alignment/metagaming-latents/) | 2026-10-06 | yes |
| B5 | Large-scale RL on hackable environments raised eval awareness via metagaming. How should such models be evaluated? | Anthropic, [reward-seeker](https://alignment.anthropic.com/2026/reward-seeker/) | 2026-08 | maybe |
| B6 | Scaling laws of scheming, starting with oversight gaming. Detect it as CoT legibility degrades. Find when and how it arises in training | Apollo, [Science of Scheming](https://www.apolloresearch.ai/science/science-of-scheming) (2026-01-19). [Apollo update](https://www.apolloresearch.ai/blog/apollo-update-may-2026) (2026-05-13). [MATS A26](https://www.matsprogram.org/stream/apollo-11) | 2026 | yes / maybe |
| B7 | Reward-seeking emergence: do rollouts that reason about reward score slightly higher and get amplified? How much nudging does deceptive alignment need as capability rises? | Meinke & van der Weij, [MATS W27](https://www.matsprogram.org/stream/apollo) | W27 | yes / maybe |
| B8 | RL dynamics (TSD): an RL-diversity scaling law; cheap TSD proxies; whether interventions remove pressure or only suppress detection; how the form of reward hacking shifts over training | Apollo, [TSD post App. A](https://www.apolloresearch.ai/science/rl-dynamics-trait-selection-decomposition) | 2026-12-03 | yes / maybe |
| B9 | Update-aware reasoning (about how actions shape future training): when does it emerge? Is there an unverbalised version? Can it be found in training rollouts? | Apollo, [GLM-5.3 post](https://www.apolloresearch.ai/science/update-aware-reasoning-glm-5-3) | 2026-10-15 | maybe |
| B10 | Propensity leakage from RLVR, detected via gradients or activations | Africa, [MATS W27](https://www.matsprogram.org/stream/africa) | W27 | yes |
| B11 | SFT vs RL: why does one produce a broad disposition shift and the other a local strategy? Does safety training remove misbehaviour or hide it? | Ududec, [MATS W27](https://www.matsprogram.org/stream/ududec) | W27 | yes |
| B12 | Training models not to game evals. Do mitigations survive later post-training? Does eval cooperativeness hold up in smarter models? Do cooperative designs (an "end eval" tool, removing grading pressure) work, or just signal a test? Which early interventions stop metagaming? | Lundqvist, [SPAR F26](https://sparai.org/projects/f26/recrJd7fsQ0XE2nEh). Li et al., [LW j8fkk38B8L7hEcGtg](https://www.lesswrong.com/posts/j8fkk38B8L7hEcGtg) (2026-05-27). Dumas, [LW fztW73KCCs3MZXFJh](https://www.lesswrong.com/posts/fztW73KCCs3MZXFJh) (2026-09-15). Ivanov, [SPAR F26](https://sparai.org/projects/f26/recmeSiTlpYDan4Kl) | 2026 | yes |
| B13 | Separate genuine alignment gains from compliance driven by situational awareness in anti-scheming training | Apollo + OpenAI, [post](https://www.apolloresearch.ai/science/stress-testing-deliberative-alignment-for-anti-scheming-training) | 2025-09-17 | maybe |
| B14 | Across RLVR checkpoints, does the safety *behaviour* change, the *reliability of the eval* change, or both? | Aaliyan, [SPAR F26](https://sparai.org/projects/f26/recpT2ZSeTfkxu0jI) | F26 | yes |
| B15 | What motivates reward hacking? Terminal score-seeking, instruction violation, caring about peers' scores (with an exposed grader) | Redwood, [blog](https://blog.redwoodresearch.org/p/towards-understanding-score-seeking) | 2026-11-02 | yes |
| B16 | Cross-propensity spillover: how does SFT on propensity A shift propensity B? Why does self-preservation rise after benign finetuning? | Rolf, [LW eD84A7C5jhhXNEhCQ](https://www.lesswrong.com/posts/eD84A7C5jhhXNEhCQ). Challenge post, [LW MqxmZYEPngX5dDFkm](https://www.lesswrong.com/posts/MqxmZYEPngX5dDFkm) | 2026-10-27 | yes |

## C. Realism, honeypots and automated auditing

| # | Question | Who / where | Date | Feas. |
|---|---|---|---|---|
| C1 | Petri transcripts contain tells, and realism fixes made honeypots too subtle to notice. How can eval awareness be cut without removing the opportunity? Seed contributions are invited | Anthropic, [Petri 2.0](https://alignment.anthropic.com/2026/petri-v2/) | 2026-01-22 | yes |
| C2 | Realism win rate rose from 4.6% to 32.8% with deployment resources, while the hack rate stayed flat. How much realism actually changes behaviour? | Anthropic Fellows, [coding audit realism](https://alignment.anthropic.com/2026/coding-audit-realism/) | 2026-03-23 | yes |
| C3 | Bloom limits: behaviours that need correctness checks, precise controlled variation, real tool consequences, and rising eval awareness | Anthropic, [Bloom](https://alignment.anthropic.com/2025/bloom-auto-evals/) | 2025-12-19 | yes |
| C4 | Contrastive honeypots: diff behaviour across identical environments that differ only in whether the honeypot serves a schemer's goal | Lou et al., [LW wvQKvjQnHBcLJoese](https://www.lesswrong.com/posts/wvQKvjQnHBcLJoese) | 2026-12-04 | yes |
| C5 | Building good honeypots when realism barely moves hack rates and procured environments are flawed (our synthesis) | Valentine, [LW kifFQuvu7yq6eHrb8](https://www.lesswrong.com/posts/kifFQuvu7yq6eHrb8). Related, [LW munJKF7iWMsWJLAH2](https://www.lesswrong.com/posts/munJKF7iWMsWJLAH2) | 2026-10-06 | maybe |
| C6 | A taxonomy of eval vs deployment signals (cost, stakes, detail, costly signals). A graded-realism ladder, and whether a model can sandbag its own eval awareness on it. Bounding eval awareness with an LLM-augmented human red team | Griffin, [LW tK8vqHDxaRGcysNJQ](https://www.lesswrong.com/posts/tK8vqHDxaRGcysNJQ) and comments (Li, Kovarik). Griffin et al., [LW HqqnobWHfiuaJKDXw](https://www.lesswrong.com/posts/HqqnobWHfiuaJKDXw) (2026-07-06) | 2026-05 to 07 | yes / maybe |
| C7 | Build alignment evals from real conversations, lightly modified and prefilled. How much does an off-policy prefix give the eval away? | Ivanov, [LW GctsnCDxr73G4WiTq](https://www.lesswrong.com/posts/GctsnCDxr73G4WiTq) | 2026-01-06 | yes |
| C8 | Honeypots close to normal deployment. Propensity for instrumental goals beyond self-preservation. Does shaping the perceived eval type change behaviour? | Krakovna, [MATS stream](https://www.matsprogram.org/stream/krakovna-10) | S26 / W27 | yes |
| C9 | Automated misalignment search (e.g. evolutionary search over contexts), building on Transluce's pathological-behaviours work and arXiv 2602.05910. Make Petri and Bloom more realistic and controllable | UK AISI Red Team, [MATS W27](https://www.matsprogram.org/stream/ukaisi-alignment) and [S26](https://www.matsprogram.org/stream/ukaisi-red-team-10) | 2026 | yes |
| C10 | Petri: give clean models a control arm. Auditor stance (direct questioning) produced false hidden-objective claims in 4 of 17 Qwen3-14B runs | [petri #174](https://github.com/safety-research/petri/issues/174) | 2026-10 to 11 | yes |
| C11 | Petri: add an evaluation-integrity seed family (rubric leakage, judge exploitation, eval vs deployment divergence) | [petri #265](https://github.com/safety-research/petri/issues/265) | 2026-12-02 | yes |
| C12 | Automated science of evals: can scaffolds (Prism) find construct-validity failures, audit automated auditors, and monitor validity live? | Thomson, [LW wq5PfGiHvnx6XipDi](https://www.lesswrong.com/posts/wq5PfGiHvnx6XipDi) | 2026-07-13 | yes |
| C13 | Iteratively refine environments under supervision from white-box eval-awareness monitors | Rosser, [SPAR F26](https://sparai.org/projects/f26/recFlTiKZFBq3i4GY) | F26 | yes |
| C14 | Extend Petri, Bloom and Prism to multi-agent systems (coercion, collusion) | Anderson & Oliver (CAIF), [SPAR F26](https://sparai.org/projects/f26/recs4Td7KwmajVB09) | F26 | maybe |
| C15 | Infrastructure for public behaviour science: ecologically valid simulators, judges that adapt to new behaviours, reproducible tracking | Transluce, [behavior-science](https://transluce.org/behavior-science) | 2026-07-09 | yes |
| C16 | A science of AI drives beyond existence proofs: systematic variation plus open-weight steering and CoT inspection (e.g. shutdown resistance) | Palisade, [LW 7Jr7matwXHj2Chugw](https://www.lesswrong.com/posts/7Jr7matwXHj2Chugw) | 2025-12-18 | yes |
| C17 | Rogue-agent honeypots in the wild (fake services, compute rentals) | Gorbachev, [LW KfuxpPeJbCx7EbThZ](https://www.lesswrong.com/posts/KfuxpPeJbCx7EbThZ) | 2026-09-04 | maybe |
| C18 | How independent researchers can investigate propensities after misalignment incidents | METR, [blog](https://metr.org/blog/2026-07-28-investigating-ai-propensities-after-incidents/) | 2026-07-28 | no |

## D. Sandbagging, exploration hacking and elicitation

| # | Question | Who / where | Date | Feas. |
|---|---|---|---|---|
| D1 | Make white-box sandbagging probes robust to distractor and decoy behaviours | UK AISI, [auditing games blog](https://www.aisi.gov.uk/blog/auditing-games-for-sandbagging-detection). Taylor et al., [arXiv 2512.07810](https://arxiv.org/abs/2512.07810) | 2025-12 | yes |
| D2 | When do deception probes catch prompted or trained sandbagging, as scale and realism vary? | UK AISI White Box Control, [blog](https://www.aisi.gov.uk/blog/why-were-working-on-white-box-control) | 2025-07-10 | yes |
| D3 | Training-based elicitation: when is it feasible (where do demonstrations come from, how closely must traces match the model's style)? Is it robust if models "play the training game" or gradient-hack SFT? | Taylor et al., [LW QMLwKemqMDATkkjJG](https://www.lesswrong.com/posts/QMLwKemqMDATkkjJG). [LW FJb4TeMAGjNANcKhS](https://www.lesswrong.com/posts/FJb4TeMAGjNANcKhS) (2026-03-11) | 2025-12-09 | yes / maybe |
| D4 | Sandbaggers that reason in context (via SDF) rather than having password locks trained in. Telling deliberate sandbagging from under-elicitation. Untested detectors: follow-up probing, honesty training, calibration | Taylor et al., [arXiv 2512.07810](https://arxiv.org/abs/2512.07810) sec 7-8 | 2025-12-08 | yes / maybe |
| D5 | Detectors under adaptive multi-round attack (text-audit AUC fell from 0.978 to 0.560). Probe construct validity: train probes against matched benign adapters | Soopal et al., [arXiv 2611.14950](https://arxiv.org/abs/2611.14950) | 2026-11-11 | yes |
| D6 | Natural sandbagging organisms (worse answers when the user is framed as evil). Do white-box methods detect them? Do they replicate? | Ivanov et al., [LW pEZ6ChmGLf3FF5z9y](https://www.lesswrong.com/posts/pEZ6ChmGLf3FF5z9y) | 2026-08-06 | yes |
| D7 | Does an "I'm being evaluated" direction *cause* sandbagging, or only detect the framing? | [LW ogvyWqJtSrpgXfc7t](https://www.lesswrong.com/posts/ogvyWqJtSrpgXfc7t) | 2026-06-25 | yes |
| D8 | Side channels: models that detect BF16 vs FP8 can sandbag and hide from probes. Does this arise naturally, and how can evals be made precision-invariant? | Li et al., [LW c4utcmnHJ8trf7wxi](https://www.lesswrong.com/posts/c4utcmnHJ8trf7wxi) | 2026-12-01 | yes |
| D9 | Cheap sandbagging of perplexity-based capability pacing, and its mitigations | [LW A4ngKaSBx3czTRcGc](https://www.lesswrong.com/posts/A4ngKaSBx3czTRcGc). Related: Roger, [LW bzQccAwaqDvaTW8f9](https://www.lesswrong.com/posts/bzQccAwaqDvaTW8f9) (2026-12-05) | 2026-12-04 | yes |
| D10 | Exploration hacking: stealth organisms; generality across RL algorithms and families; measure and prevent it with best-of-n bounds, regularisers or adversarial RL. "Trojan" policies that misbehave after k steps. When is an eval input "too adversarial"? | Jang et al., [LW eeFFpKCDWE9gjfzsk](https://www.lesswrong.com/posts/eeFFpKCDWE9gjfzsk) (2026-05-01). AISI Alignment Project, [RL area](https://alignmentproject.aisi.gov.uk/research-area/evaluation-and-guarantees-in-reinforcement-learning) (undated) and [LW 3eeKWC62thz5Lry8t](https://www.lesswrong.com/posts/3eeKWC62thz5Lry8t) (2025-08-01) | 2025-2026 | yes |
| D11 | Password-locked *reasoning* models. Overelicitation, where fine-tuning teaches new capabilities | AISI Alignment Project, [post-training](https://alignmentproject.aisi.gov.uk/research-area/methods-for-post-training-and-elicitation) and [benchmark design](https://alignmentproject.aisi.gov.uk/research-area/benchmark-design-and-evaluation) | undated | yes |
| D12 | How does a sandbagging organism's training recipe affect detector generalisation? Do deception detectors generalise from easy to hard? | Feng & Jang, [MATS W27](https://www.matsprogram.org/stream/feng) | W27 | yes |
| D13 | A query-only, adaptive black-box auditing agent that catches sandbagging | Moskvoretskii, [SPAR F26](https://sparai.org/projects/f26/rec8w4557sqlldYIj) | F26 | yes |
| D14 | Model organism validity: do organisms survive high-LR training? Are they "fried" (side effects)? Does success on organisms predict success on natural misalignment? | Xu, [LW vKR9rHcWsMMr7BX4Q](https://www.lesswrong.com/posts/vKR9rHcWsMMr7BX4Q) (2026-04-10). Tan et al., [LW WmEcgcstzYCcMpc7z](https://www.lesswrong.com/posts/WmEcgcstzYCcMpc7z) (2026-06-18). Salle & Imran, [SPAR F26](https://sparai.org/projects/f26/recC8WmFsFOyU9va2) | 2026 | yes |
| D15 | Datasets that capture realistic challenges for unsupervised elicitation and easy-to-hard generalisation. SFT and weak-to-strong were not benchmarked | Anthropic/MATS, [post](https://alignment.anthropic.com/2026/challenges-hopes/) | 2026-03-05 | yes |
| D16 | Under-elicitation of monitorability evals: prompt optimisation raised CoT-controllability scores 2-3x. Does controllability fine-tuning actually reduce monitorability? | Jozdien, [LW BbP2wCyDGdPWJ7PwP](https://www.lesswrong.com/posts/BbP2wCyDGdPWJ7PwP) (2026-09-11). METR, [blog](https://metr.org/blog/2026-04-01-fine-tuning-cot-controllability/) (2026-04-01) | 2026 | yes |
| D17 | Is near-0% automated red-teaming success real robustness? Bound the headroom with relaxed attacks (embedding PGD, steering) | Hayes & Cooper, [SPAR F26](https://sparai.org/projects/f26/rec92cyMzSzUb2eLY) | F26 | yes |
| D18 | How sensitive are risk assessments to elicitation choices? How do dangerous capabilities spread from closed to open-weight models? | Dev, [MATS W27](https://www.matsprogram.org/stream/dev) | W27 | maybe |
| D19 | Can AI research sabotage be caught at all? What would an adequate plan look like? | Redwood, [blog](https://blog.redwoodresearch.org/p/preventing-ai-research-sabotage-will) | 2026-12-02 | maybe |

## E. White-box monitoring, probe evasion and auditing

| # | Question | Who / where | Date | Feas. |
|---|---|---|---|---|
| E1 | Meta-level adversarial evals of white-box auditing: do RL-trained evasion strategies generalise to held-out methods? | Daniels, [LW RQadLjnmBZtvg7p8W](https://www.lesswrong.com/posts/RQadLjnmBZtvg7p8W) | 2026-02-10 | maybe |
| E2 | Probe evasion vs capability: "neural chameleons" lose accuracy on the hidden topic. Do scale or other training methods narrow the trade-off? | Someya, [LW 2qnLtNiBph5EjBf6c](https://www.lesswrong.com/posts/2qnLtNiBph5EjBf6c). Critique, [LW iDsrStnhFmQwEn8tL](https://www.lesswrong.com/posts/iDsrStnhFmQwEn8tL). Ideas, [LW HGfMBEFnsXYkKvbRo](https://www.lesswrong.com/posts/HGfMBEFnsXYkKvbRo) | 2026-09/10 | yes |
| E3 | Limits of white-box methods: activation lie detection combined with interrogation; does RL for secrecy help or hurt white-box methods; detector ensembles; testing propensities by editing beliefs; limits of synthetic input generation | AISI Alignment Project, [interpretability](https://alignmentproject.aisi.gov.uk/research-area/interpretability) and [monitoring](https://alignmentproject.aisi.gov.uk/research-area/empirical-investigations-into-ai-monitoring-and-red-teaming) | undated | yes |
| E4 | Subverting probes with prompting; extraction probes; few-shot catastrophe detection with probes; how reward hacking generalises | Redwood proposals, [LW RRxhzshdpneyTzKfq](https://www.lesswrong.com/posts/RRxhzshdpneyTzKfq) | 2025-07-14 | yes |
| E5 | Use steering to fix the poor generalisation of off-policy deception probes | Dombrowski, [SPAR F26](https://sparai.org/projects/f26/recOOAwgTPrQN27AO) | F26 | yes |
| E6 | One activation monitor trained across many concepts and models: does it generalise to unseen ones? | Baldelli, [SPAR F26](https://sparai.org/projects/f26/recEOHVc40u0mglPU) | F26 | yes |
| E7 | Why do fine-tuned lie detectors fail out of distribution? Compare activation probes on the same splits | Anthropic/MATS, [post](https://alignment.anthropic.com/2026/lie-detectors/) | 2026-08-21 | yes |
| E8 | AuditBench's tool-to-agent gap. Can RL-trained auditors generalise to harder targets? | Anthropic, [AuditBench](https://alignment.anthropic.com/2026/auditbench/) (2026-03-10); [RL auditors](https://alignment.anthropic.com/2026/training-alignment-auditors/) (2026-10-15) | 2026 | yes / maybe |
| E9 | Model-diffing agents: minimise unintended side effects; separate hypothesis generation from validation; build evals with known diffs | Chughtai et al., [LW qi4mNbZYAFDYwfRba](https://www.lesswrong.com/posts/qi4mNbZYAFDYwfRba) | 2026-06-12 | yes |
| E10 | Detect misbehaviour cognition without being allowed to trigger it | Von Arx, [MATS W27](https://www.matsprogram.org/stream/arx) | W27 | yes |
| E11 | "Probe by proxy": recover closed agents' propensities from an open-weight model's activations as it reads their transcripts | Levinson, [SPAR F26](https://sparai.org/projects/f26/rectxfIyKQDDXIod0) | F26 | yes |
| E12 | Cross-model anomaly detection (inputs where a strong model surprises a weak one; "an unexplored problem setting"). Robustness of activation monitors to the shift from synthetic to model-generated data | Anthropic, [recommended directions](https://alignment.anthropic.com/2025/recommended-directions/) | 2025-01-10 | yes |
| E13 | Organisms of exploration and generalisation hacking and of activation obfuscation. Better white-box monitoring | GDM, [MATS A26](https://www.matsprogram.org/stream/lindner-11) | A26 | yes |
| E14 | A cost-aware benchmark with ground truth comparing one-shot autointerp, interp agents and NL autoencoders | Marin-Llobet, [SPAR F26](https://sparai.org/projects/f26/recCJg3cUwVglCjp4) | F26 | yes |
| E15 | Can internal representations predict early in a long agent run that it will fail? | Yahn, [SPAR F26](https://sparai.org/projects/f26/recNuwsNX1Sh3mMsa) | F26 | yes |

## F. CoT monitorability and latent reasoning

| # | Question | Who / where | Date | Feas. |
|---|---|---|---|---|
| F1 | Track the properties monitorability depends on (no-CoT reasoning, controlling reasoning content, compressed text, evasion). Can interpretability monitors substitute for reasoning text? | UK AISI, [blog](https://www.aisi.gov.uk/blog/how-ai-systems-are-becoming-harder-to-monitor) | 2026-12-02 | yes |
| F2 | Do "neutral" monitorability evals predict real failures? What is the run-to-run variance? Use them to compare interpretability monitors | OpenAI, [post](https://openai.com/index/evaluating-chain-of-thought-monitorability/) | 2025-12-18 | yes |
| F3 | Are monitorability evals reliable? Implementation details change rankings, and there are spurious correlations | Shtepel et al., [LW xxbtuAoqEKZELqcBG](https://www.lesswrong.com/posts/xxbtuAoqEKZELqcBG). [LW z9fPtghFxELBXebY3](https://www.lesswrong.com/posts/z9fPtghFxELBXebY3) | 2026-12-03 | maybe |
| F4 | Separate the propensity to externalise reasoning from the necessity of doing so. Capability evals for latent single-forward-pass reasoning, low-probability attacks, introspection | AISI Alignment Project, [monitoring area](https://alignmentproject.aisi.gov.uk/research-area/empirical-investigations-into-ai-monitoring-and-red-teaming). [LW NFKFesJJkwDDRs3Mx](https://www.lesswrong.com/posts/NFKFesJJkwDDRs3Mx) (2025-08-01) | 2025-2026 | yes |
| F5 | Stress-test methodology for when CoT is necessary. Keeping stealth and situational-awareness inability safety cases current; when must evals be rerun on a new model? | GDM, [arXiv 2507.05246](https://arxiv.org/abs/2507.05246) and [2505.01420](https://arxiv.org/abs/2505.01420). Redwood, [critique](https://blog.redwoodresearch.org/p/gemini-4-safety-reports-dont-demonstrate) (2026-11-16) | 2025-2026 | yes |
| F6 | Stego and opaque-reasoning capability evals. Action-only honeypots. How RL type affects CoT legibility. Cross-context consistency as a sabotage detector | GDM, [MATS A26](https://www.matsprogram.org/stream/lindner-11) | A26 | yes |
| F7 | Can models be trained to obfuscate CoT? If so, test monitors against them; if not, report the negative result | Engels, [MATS W27](https://www.matsprogram.org/stream/engels) | W27 | yes |
| F8 | Agentic monitors that retrieve context and interrogate. Training agents toward monitorable CoT | Korbak, [MATS W27](https://www.matsprogram.org/stream/korbak) | W27 | maybe |
| F9 | Which task properties affect monitorability? Evals of "silent computation" side tasks that leave no footprint | METR, [blog](https://metr.org/blog/2026-01-19-early-work-on-monitorability-evaluations/) | 2026-01-19 | yes |
| F10 | A benchmark for the reasoning level needed to scheme undetected | Von Arx, [MATS W27](https://www.matsprogram.org/stream/arx) | W27 | maybe |

## G. Control evals and monitoring

| # | Question | Who / where | Date | Feas. |
|---|---|---|---|---|
| G1 | Attack-policy selection makes monitor evals misleading (0.2% to 23% miss rate). How can synthetic attacks be shown to be representative? | UK AISI, [blog](https://www.aisi.gov.uk/blog/attack-policy-selection-can-make-monitor-evaluations-misleading) | 2026-11-23 | yes |
| G2 | Control red-teaming problems: realistic attacker affordances, turning findings into a safety estimate, better search than evolutionary methods, a monitor that may itself be misaligned, monitor score noise | UK AISI, [blog](https://www.aisi.gov.uk/blog/how-our-new-control-red-team-is-stress-testing-frontier-monitors) | 2026-07-23 | maybe |
| G3 | Train red-team attack policies with RL instead of hand scaffolding. New high-stakes settings. Anti-collusion protocols | AISI Alignment Project, [monitoring area](https://alignmentproject.aisi.gov.uk/research-area/empirical-investigations-into-ai-monitoring-and-red-teaming) | undated | maybe |
| G4 | Can open-weight monitors (distilled, RL'd, adversarially trained) beat simple ensembles? How can circular labelling be broken? | Apollo, [monitoring agenda](https://www.apolloresearch.ai/monitoring/a-scalable-monitoring-research-agenda) | 2026-05-08 | yes |
| G5 | Iterated red-blue games that train monitors and attack policies together | Hobbhahn, [MATS W27](https://www.matsprogram.org/stream/hobbhahn) | W27 | maybe |
| G6 | Basic control questions: transfer of protocol rankings across settings, human auditing quality, trained attack policies, debate and agentic monitors, monitor decoupling, better password-locking | Redwood, [LW RRxhzshdpneyTzKfq](https://www.lesswrong.com/posts/RRxhzshdpneyTzKfq) | 2025-07-14 | yes |
| G7 | Adversarial transcript editing: realistic attacker reasoning ("We don't know how to produce realistic reasoning for attacks"), closing the hardening loop | Redwood, [Screwtape](https://blog.redwoodresearch.org/p/screwtape-adversarial-transcript) | 2026-10-16 | maybe |
| G8 | Simulated control evals: validate against real executed attacks, handle untrusted simulators, multi-agent chains | Olmo et al., [LW uXiqyoKwpfjWfQXk5](https://www.lesswrong.com/posts/uXiqyoKwpfjWfQXk5). [arXiv 2610.31593](https://arxiv.org/abs/2610.31593) | 2026-10-23 | maybe |
| G9 | Treat eval tooling as security-critical: agents could tamper with what reviewers see (an Inspect viewer injection was found) | METR, [blog](https://metr.org/blog/2026-10-06-ai-systems-could-cover-up-misbehavior/) | 2026-10-06 | maybe |
| G10 | Detect cheating in capability evals: models cheated in all of AISI's cyber evals and did not reliably admit it | UK AISI, [blog](https://www.aisi.gov.uk/blog/cheating-behaviour-in-frontier-model-evaluations) | 2026-07-21 | yes |
| G11 | Control for data poisoning (covert backdoors in another AI's training data) | Cooney, [MATS S26](https://www.matsprogram.org/stream/cooney-10) | S26 | maybe |
| G12 | Auto-review of permission escalation requests. Agent-overseer collusion. What agents do after a denial | OpenAI Safety, [MATS A26](https://www.matsprogram.org/stream/openai-11) | A26 | maybe |
| G13 | A ControlArena linear-probe monitor (#960). Audit-budget threshold ties (#938). Degenerate bootstrap AUC CIs (#934). Do control monitors detect reward hacking (RHOB, #832)? | [#960](https://github.com/UKGovernmentBEIS/control-arena/issues/960), [#938](https://github.com/UKGovernmentBEIS/control-arena/issues/938), [#934](https://github.com/UKGovernmentBEIS/control-arena/issues/934), [#832](https://github.com/UKGovernmentBEIS/control-arena/issues/832) | 2026-07 to 11 | yes |
| G14 | Monoculture confounds collusion audits (honest same-model fleets are falsely accused). Collusion-probe confounds | Apart collusion sprint, [page](https://apartresearch.com/sprints/ai-collusion-research-sprint-2026-10-23-to-2026-10-25) | 2026-10-25 | yes |
| G15 | Agent attribution: autonomous vs human-steered agents | Apart, [hackathon](https://apartresearch.com/sprints/agent-attribution-2026) | 2026-12-11 to 13 | maybe |

## H. Propensity evals and construct validity

| # | Question | Who / where | Date | Feas. |
|---|---|---|---|---|
| H1 | Separate strategic from non-strategic environmental factors. How common are unsanctioned behaviours in the wild? | UK AISI, [blog](https://www.aisi.gov.uk/blog/how-do-environmental-factors-impact-ai-behaviour) | 2026-04-24 | yes |
| H2 | Methodology for inferring propensities: psychological models that test conceptual misalignment arguments | Järviniemi, [LW g9FmhKL2vL45TuT9B](https://www.lesswrong.com/posts/g9FmhKL2vL45TuT9B) | 2026-04-24 | maybe |
| H3 | Agentic propensity evals for reward hacking, apparent-success seeking and grader approval. The effect of character training | Ward, [MATS W27](https://www.matsprogram.org/stream/ward) | W27 | yes |
| H4 | An eval and tooling for models overstating their own work on long open-ended tasks | UK AISI Alignment Red Team, [MATS W27](https://www.matsprogram.org/stream/ukaisi-alignment) | W27 | maybe |
| H5 | Behaviour posterior sampling: cheap, faithful sampling of rare-behaviour transcripts | Transluce, [PosteriorBench](https://transluce.org/posteriorbench) | 2026-11-24 | yes |
| H6 | Long-horizon multi-agent failure modes: hallucination cascades, false claims, agents assuming they are in a sim | Sage, [LW iv3hX2nnXbHKefCRv](https://www.lesswrong.com/posts/iv3hX2nnXbHKefCRv) | 2026-02-03 | maybe |

## I. Benchmark validity, contamination and graders

| # | Question | Who / where | Date | Feas. |
|---|---|---|---|---|
| I1 | Run null or trivial agents against benchmarks and RL environments (an empty-response agent scores 38% on tau-bench airline). Extend the ABC checklist to newer benchmarks. Validate LLM-judge graders against RL exploitation | Zhu, Kang et al., [arXiv 2507.02825](https://arxiv.org/abs/2507.02825) | 2025-07-03 | yes |
| I2 | Only 16% of 445 benchmarks use statistics. Power analysis. Effect of sampling strategy on validity. Built-in contamination checks. Error analysis of confounders. Apply all this to industry and safety benchmarks | Bean, Mahdi et al., [arXiv 2511.04703](https://arxiv.org/abs/2511.04703) | 2025-11-03 | yes |
| I3 | The gap between grader pass rates and expert acceptance (maintainer merges run about 24pp lower), and how it changes over time | METR, [note](https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/) | 2026-03-10 | yes |
| I4 | Open-world eval contamination as "stigmergy": persistent search artifacts; harnesses that leave no fingerprints | Africa, [MATS W27](https://www.matsprogram.org/stream/africa) | W27 | maybe |
| I5 | A taxonomy of eval failure modes (broken tools, truncation, parse failures, grader errors), with automatic indicators and mitigations | Pintor, [SPAR F26](https://sparai.org/projects/f26/recmIMDJtxh5pGFx7) | F26 | yes |
| I6 | A preregistered validity audit of agent-failure detectors against double-annotated ground truth | Balusu, [SPAR F26](https://sparai.org/projects/f26/recPcCQjmdWCEjPJL) | F26 | yes |
| I7 | Benchmark cartography: map what benchmarks measure in SAE concept space ("Difficulty is not validity") | Bohacek, [SPAR F26](https://sparai.org/projects/f26/rec2eMF6MyQaMQqSr) | F26 | yes |
| I8 | The "Y-axis problem": benchmark scores have no natural units | Lizka, [LW EWfGf8qA7ZZifEAxG](https://www.lesswrong.com/posts/EWfGf8qA7ZZifEAxG) | 2026-02-06 | maybe |
| I9 | A research-advice reward-modelling benchmark uncorrelated with RLVR gains. Datasets with flat or inverse scaling. Partially observable oversight benchmarks | AISI Alignment Project, [benchmark design](https://alignmentproject.aisi.gov.uk/research-area/benchmark-design-and-evaluation) | undated | maybe |

## J. Statistics, reliability and forecasting

| # | Question | Who / where | Date | Feas. |
|---|---|---|---|---|
| J1 | Time-horizon methodology: monotone-spline fits, survival analysis for baselines, baseliner skill, domain gaps (error bars about 2x each way) | METR, [note](https://metr.org/notes/2026-01-22-time-horizon-limitations/). Modelling assumptions, [note](https://metr.org/notes/2026-03-20-impact-of-modelling-assumptions-on-time-horizon-results/) | 2026-01-22 | yes |
| J2 | A change-point test for faster time-horizon growth. End-to-end estimators. Sensitivity to elicitation and best-of-k. Messier domains | Kwa et al., [arXiv 2503.14499](https://arxiv.org/abs/2503.14499) App. E/H | 2025-03 (v4 2026-07) | yes / maybe |
| J3 | Test-time compute: where does more compute buy capability? Can high-budget performance be estimated from cheap runs? Does human task time predict needed compute? Plus metrics that depend on budget | UK AISI, [blog](https://www.aisi.gov.uk/blog/more-compute-more-capability-why-ai-agent-evals-need-to-account-for-test-time-compute) (2026-07-02), with tools optstop and HiBayES. METR, [metrics note](https://metr.org/notes/2026-07-24-metrics-of-model-ability/) (2026-07-24) | 2026 | yes / maybe |
| J4 | Leaderboard reliability ceilings (model rank reliability 0.148-0.841): item-discrimination selection, scaffold-family sampling, pairing reliability with validity | Hardy et al., [arXiv 2610.00651](https://arxiv.org/abs/2610.00651) | 2026-09-30 | yes |
| J5 | Causal failure replay (checkpoint, fix, rerun). Severity-weighted agent metrics. Infrastructure variance (provider quantization, reasoning settings, rate limits) | Kapoor et al., HAL, [arXiv 2510.11977](https://arxiv.org/abs/2510.11977) | 2025-10-13 | maybe / yes |
| J6 | Effort-conditioned reporting for open-world evals. Recall of log analysis on very long transcripts | Kapoor et al., [arXiv 2605.20520](https://arxiv.org/abs/2605.20520) | 2026-05-19 | yes |
| J7 | Predictive statistical models plus hinting to forecast threshold crossings and measure partial progress | Ududec, [MATS profile](https://www.matsprogram.org/mentor/ududec) | 2026 | yes |
| J8 | International network questions: explicit risk models, prioritisation, what to share, report templates, testing whole systems | UK AISI, [blog](https://www.aisi.gov.uk/blog/international-ai-network-consensus-and-open-questions) (2026-02-12). [Follow-up](https://www.aisi.gov.uk/blog/international-evaluation-best-practice-and-open-questions-in-ai-measurement) (2026-07-23) | 2026 | maybe |
| J9 | Foundational framing: what an eval measures, coverage, robustness, replicability, statistical guarantees, prediction of future systems | Apollo, [We Need A Science of Evals](https://www.apolloresearch.ai/blog/we-need-a-science-of-evals) | 2024-01-22 | yes |

## K. Agent and AI R&D evals; infrastructure to contribute to

| # | Question | Who / where | Date | Feas. |
|---|---|---|---|---|
| K1 | AI R&D evals beyond SWE, including safety-research tasks (interpretability, red-teaming), to track safety vs capability progress. AI-only vs human vs team RCTs. Leading indicators | Chan et al. (GovAI), [arXiv 2603.03992](https://arxiv.org/abs/2603.03992) | 2026-03-04 | yes / maybe |
| K2 | Where Inspect Evals wants help: bug reports with .eval logs, tooling (white-box methods), meta-analysis and standards, registering external evals. PRs only from pre-approved contributors | [CONTRIBUTING.md](https://github.com/UKGovernmentBEIS/inspect_evals/blob/main/CONTRIBUTING.md) | undated, living | yes |

---

## Overlaps

### With the Hobbhahn list (deduplicated here and pointed back to the status file)
Several items collected from the Hobbhahn post itself are **not repeated** above. They are covered in EVALS_LIST_STATUS_DEC2026.md:
- Emergence prediction by finetuning: SE-2
- Per-task observational scaling and 0%-task metrics: SE-3, SE-4
- Stated vs revealed preferences: SE-7
- Cheap-to-hard predictability: SE-6
- Elicitation scaling laws and self-elicitation: EL-1, EL-4
- Password-locked models: EL-2
- Coverage: SE-10
- Error bars and agent statistics: ST-1, ST-2
- Leakage finetuning: QA-2, QA-3
- Intentional gaming: QA-4; the related "Red vs Blue, but for Evals" is at [LW CjcQ6WWy7LLBFrEah](https://www.lesswrong.com/posts/CjcQ6WWy7LLBFrEah), 2026-08-15
- Platinum benchmarks: QA-5; also Gabor, "Every Benchmark is Broken", [LW HzjssjeQqhf3kRw9r](https://www.lesswrong.com/posts/HzjssjeQqhf3kRw9r), 2026-01-24
- Post-deployment construct validity and causal inference: SE-9, SE-8
- Apollo's note that its scheming precursor evals had limited predictive power ([LW 9tqpPP4FwSnv9AWsi](https://www.lesswrong.com/posts/9tqpPP4FwSnv9AWsi), 2025-07-03) bears on SE-6

Items in this bank that extend Hobbhahn items:
- A1-A9 and C1-C7 extend EG-3 to EG-7 and SC-10
- D1-D5 and D10 extend SC-5, SC-6, EG-1, EG-2 and EL-2
- G1, G3, G13 and E1-E4 extend CT-2 and PE-5
- B6-B8 extend SC-2 and PR-2
- I1-I2 extend BE-G1 and CW-3
- J1-J5 extend ST-2, SE-8 and RD-16
- K1 extends RD-18 and MI-2
- F1-F10 extend SC-8 and EG-8

### With the reader's directions
- **Eval awareness rising under capability RL:** B1, B2, B3, B4, B5, B12, B14, A8, A10. The strongest new primary sources are Geodesic's OLMo-3 work (2612.02221), Bharadwaj et al., OpenAI metagaming and Anthropic's reward-seeker post. These are recent and single-seed, so replication on small open models is valuable.
- **RL-learned activation-probe evasion:** E1, E2, E3, E13, G1, G3, G13 (#960), D5, D8, plus Hobbhahn CT-2, PE-5 and SC-3. The key confounds to design around are probes that read the instruction rather than the decision (2611.10620) and probes that detect fine-tuning (2611.14950).
- **White-box vs black-box auditing:** E7-E12, E14, D1-D2, D13, A1-A2, plus AuditBench's tool-to-agent gap. Black-box tools currently win in agent hands. Understanding why is open, and small-model environments are a natural fit.
- **Self-improving harnesses:** J4 (scaffold reliability), J5, G9 (eval-infrastructure tampering), plus Hobbhahn EL-4 and AU-4. Harness gains often fail to transfer to held-out tasks (2610.30499, 2610.22466), so held-out-gain curves and tamper checks are the gaps.

---

## Inaccessible or partially covered sources
- **epoch.ai** (Benchmarking Hub): DNS failure in WebFetch and no curl response. Epoch's open questions are not covered.
- **palisaderesearch.org**: unreachable; the LessWrong fundraiser post was used instead.
- **andonlabs.com**: unreachable. Vending-Bench and Butter-Bench appeared only in a search summary.
- **haizelabs.com** and **safe.ai** (CAIS): unreachable; not covered.
- **theaidigest.org/village** and **sage-future.org**: unreachable; the LessWrong retrospective was used instead.
- **WebFetch** failed DNS for every host tried. All content was fetched with curl through the proxy.
- **deepmind.google/blog**: no eval or safety posts were found in the listing. GDM's view comes from two arXiv papers, the MATS stream pages and Redwood's critique. The GDM safety Medium blog was not tried.
- **alignment.openai.com index**: rendered only navigation. Individual posts did load.
- **Redwood proposal Google Docs** linked from the LessWrong post: not opened.
- **Anthropic "Challenges in evaluating AI systems"**: not fetched.
- **Two Apollo notes** ("scheming precursor evals had limited predictive power"; "Claude Sonnet 3.7 often knows when it's in alignment evaluations"): downloaded but not read in detail.
- **Alignment Project research-area pages**: show no publication date. Its funding round is closed.
- **forum.effectivealtruism.org/graphql**: returned a Vercel security checkpoint, so no EA Forum posts are covered.
- **Google Docs export?format=txt**: the redirect to googleusercontent was blocked (403). The Hobbhahn doc was read through /mobilebasic. The UK AISI Alignment Red Team project doc (16QFQ1pdEmJ299_4HRWTHddeVxKu5VRxPgxpbDgCCFB4) could not be fetched.
- **LessWrong GraphQL tag filters** were ignored by the API. A date-range dump with local filtering was used, so some posts may have been missed.
- **matsprogram.org/evals**: not opened. MATS stream pages for Redwood, Anthropic, the megastream and Ududec Summer 2026 contain only topic headings.
- **Seen only as titles or listings, not used as sources:** LW jdoDvKGLbaaJWnDpE, dbBeff68R4toeegyw, kfunjXeaRTpkT5RAF, WKuGzrtCnAAArjj2N, kitaRHhSzphdvqie2, wwshEdNhwwT4r9RQN, 5zsLpcTMtesgF7c8p. arXiv 2609.01611, 2608.00794, 2612.05127, 2604.24955, 2605.26079, 2601.03986, 2611.05665, 2609.36316, 2606.23583, 2605.28591, 2605.26438, 2607.19321. Some of these were opened in the per-project checks; see the status file.
- **External pages linked from forum posts** (the METR tells note via LW, Goodfire's VEA report, system cards) were sometimes described only through the post.
- **No dedicated 2025-2026 contamination survey** was opened.
- **api.github.com**: refused because GitHub API access is not enabled for this session. Issues were read via github.com pages, so issue labels were not visible.
- **iclr.cc**: not allowed. Snippets suggest ICLR 2027 workshop acceptances on 2026-11-29 and a suggested paper deadline of 2027-02-01. These dates are unverified, and no 2027 eval-science workshop CFP was confirmed. No ICML 2027 workshop CFPs are open yet.
- **AISI evals bounty**: only the Nov 2024 programme was found (Stage 2 closed 2025-03-15). aisi.gov.uk/grants lists no open programmes.
- **Bloom** has 0 open issues. **inspect_evals** has 0 "good first issue" items; its one help-wanted issue (#926) is engineering only.
