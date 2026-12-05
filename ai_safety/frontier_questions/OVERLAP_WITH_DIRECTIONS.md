# Overlap With the Reader's Directions

*Compiled 2026-12-05. This file maps the reader's ten lit-review directions onto the question bank and asks three things for each: who is publicly asking for this work, how answered it already is, and where the gap is. It ends with strong questions that fall outside those ten directions. IDs refer to [`QUESTION_BANK.md`](QUESTION_BANK.md). People and programs are in [`PEOPLE_AND_PROGRAMS.md`](PEOPLE_AND_PROGRAMS.md).*

Status labels used below:
- **open**: a checker found no work that answers it.
- **partial**: a checker found work that answers some of it.
- **unchecked**: no status check was run.

---

## Summary matrix

| # | Reader direction | Core QIDs | Independent askers (approx.) | Status | Headline gap |
|---|---|---|---|---|---|
| 1 | RL-learned probe evasion and transfer to held-out monitors | T1-Q1, T1-Q2, T1-Q5, T1-Q7, T1-Q18 | 12+ | partial / Q18 open | No one has tested AOs, NLAs or J-lens on *learned* evasion. The gradient vs reward-only vs screening comparison is not controlled. Sources disagree on whether drift is local or global |
| 2 | Escape cost vs probe geometry | T1-Q12, T1-Q4, T1-Q9, T1-Q10, T1-Q19 | 8+ | partial | No escape-cost curve exists for tasks where the probed concept is *necessary*. Evasion has not been traced to specific heads or MLPs |
| 3 | Detecting/undoing evasion via model diffing | T1-Q11, T1-Q10, T6-Q13, T8-Q1 | 6+ | partial | Nobody has attacked the RL-Obfuscation or chameleon backdoors with trigger elicitation. Diff legibility of obfuscated vs plain backdoors is unknown |
| 4 | False-positive attacks on activation monitors | T2-Q14, T3-Q5 (inverse), T1-Q8, T11-Q3 | 3-4 | partial | **Thinly asked for explicitly.** Mostly a gap you could claim |
| 5 | Implicit pathways to evasion | T1-Q6, T1-Q17, T1-Q20, T4-Q3, T2-Q5 | 8+ | partial | The "patch only what the monitor catches" loop and reward models that implicitly penalise internal states are both untested |
| 6 | Eval awareness under capability RL | T3-Q3, T3-Q4, T3-Q7, T6-Q12, T9-Q6 | 10+ | partial / Q4 open | Seed stability is unknown. Internal (unverbalised) dynamics through RL are untracked. Metagaming latents have not been replicated on open models |
| 7 | Concept tracking after training | T2-Q5, T12-Q3, T12-Q4, T10-Q1, T6-Q5, T5-Q2 | 7+ | partial / T6-Q5 open | Nobody can predict probe breakage under RL. "Judgment-standard shift" is not separated from geometric drift |
| 8 | RL-implanted auditing organisms | T7-Q3, T7-Q4, T7-Q7, T1-Q14, T1-Q15, T6-Q4 | 10+ | partial | No transfer matrix across recipes (SFT/RL/EM) and behaviours. No open 4-14B organism hacks like frontier models. Matched benign negatives are missing |
| 9 | White-box vs black-box auditing | T7-Q1, T7-Q2, T1-Q14, T12-Q1, T12-Q2, T7-Q16 | **8 on T7-Q1 alone** (top demand) | partial / T7-Q1 unchecked | Black-box currently wins on AuditBench and Pando. No dose-response of robustness vs detectability. No same-data comparison of probes vs self-report |
| 10 | J-space vs CoT monitors | T4-Q5, T4-Q3, T4-Q4, T5-Q1, T5-Q4, T3-Q7 | 8+ | T4-Q5 **open**; others partial | No controlled legibility-gradient comparison. No one has tracked a reinforced behaviour leaving the J-space, or trained against the J-space at 1.7-9B |

Verdict: **nine of the ten directions have strong, independent, current demand.** The exception is direction 4 (false-positive attacks). It is rarely requested in so many words, which makes it riskier but also less contested.

---

## Direction-by-direction

### 1. RL-learned activation-probe evasion and transfer to held-out monitors

**QIDs**
- Core: T1-Q1 (transfer), T1-Q2 (ridges/tripwires), T1-Q5 (longer or larger RL with a detached probe), T1-Q7 (ambiguous settings: lies, scheming), T1-Q18 (held-out *auditing methods*).
- Adjacent: T1-Q15 (probe-resistant organisms), T2-Q1 and T2-Q3 (off-policy → on-policy transfer, few-shot refits), T5-Q5 (do verbalisers get evaded too?).

**Who is asking**
- Neel Nanda (LW, Feb 2026): lists these exact unknowns.
- Taiga Someya (Redwood/MATS 11; replication: transfer mostly fails).
- Jesse Li.
- Nik Jochberg.
- Dennis Akar (SPAR F26).
- Barez et al. survey §14.3.
- Joshua Clymer and the Redwood proposals list (tripwires).
- RobinHa.
- Gupta & Jenner (RL-Obfuscation future work; Gupta's SPAR stream).
- **Oliver Daniels (invites collaborators)**.
- UK AISI Alignment Project (lie detection under training, T1-Q16).

**State of evidence (from status checks)**
- **Wong/Engels/Nanda 2611.09828:** drift under a reward-only probe is *local* to the probed layer.
- **RL-Obfuscation:** evasion is *global*, and newly retrained probes are evaded too.
- **Lyons Keenan 2609.36490:** a rank-1 LoRA survives monitor retraining but transfers weakly across architectures. Mahalanobis catches 99.3%.
- **ETH 2609.38645:** refitting the probe preserves fresh-probe AUROC.
- **Yudelson (LW):** held-out monitors degrade even when not trained against. But the probes ran on a *frozen* model.
- **AISI 2608.21664:** instructed suppression evades probes, J-lens, AOs and NLAs with no training at all.

**Gap you can own:** a "held-out monitor battery" (frozen and fresh probes at several layers, max/attention probes, Mahalanobis, J-lens, AO/NLA) run across three regimes: gradient vs reward-only vs screening. Best angle: T1-Q1. It directly settles the local-vs-global disagreement. T1-Q18 is the meta-level extension (held-out *auditing families*), and Daniels is the natural collaborator.

### 2. Escape cost vs probe geometry

**QIDs**
- T1-Q12 (escape cost by monitor family when the concept is necessary).
- T1-Q4 (low-KL safe training against probes).
- T1-Q9 (stronger models attacking their own probes).
- T1-Q10 (mechanism: heads and MLPs).
- T1-Q19 (aligned/orthogonal/in-conflict extended to probes, which is an extractor's inference).
- T13-Q4 (activation geometry, plateaus).
- T5-Q1 (penalising the J-lens vs penalising a linear probe).

**Who is asking**
- Someya and Jesse Li.
- Santiago Maniches (topological monitors, SPAR).
- Davide Baldelli (a robust monitor across concepts and models, SPAR).
- Open Phil RFP (activation monitoring).
- Charlie Steiner and the Obfuscation Atlas authors (FAR.AI): "reduce the KL needed via more robust probes".
- Lucassen/Baugher (Redwood).
- Neural Chameleons §5.1, which asks verbatim which heads and MLPs are involved.
- Pivotal (Heimersheim, activation plateaus).

**State of evidence**
- Single-layer linear probes are most vulnerable.
- Max-pool and attention probes and multi-layer ensembles are more robust, but not immune.
- Mean-pool and last-token probes are evaded through response length.
- Activation control sits in the deep half of the network, so early and mid-layer monitors may be out of reach.
- Someya: hiding a task's own concept costs 35-44 accuracy points.
- Nobody has varied *how necessary the concept is*.

**Gap:** an escape-cost-vs-monitor-zoo plot, with necessity as a factor (T1-Q12 best angle). Add head-level forensics (T1-Q10). Together these could form the experimental core of the lit review.

### 3. Detecting and undoing evasion via model diffing

**QIDs**
- T1-Q11 (meta-monitors; base-vs-trained diffs; trigger elicitation on obfuscated backdoors).
- T1-Q10 (low-rank evasion directions in the LoRA).
- T6-Q13 (diff before vs after a safety technique; Nanda).
- T8-Q1 (removal with verification).
- T6-Q3 (organisms built with diffing in the loop).
- T7-Q6 (removed vs hidden).
- Confound to control for: T6-Q4 (detecting the fine-tune ≠ detecting the misalignment).

**Who is asking**
- Rohan Gupta (SPAR Stream 2: "eliciting backdoor triggers with/without the model diff").
- Obfuscation Atlas: "We lack reliable methods to detect obfuscated policies at deployment".
- Neural Chameleons (meta-monitors for low-rank shifts).
- Neel Nanda (diffing as feedback on safety techniques).
- Chughtai/Engels/Nanda (diffing in the organism pipeline).

**State of evidence**
- Obfuscated *activations* can be detected by comparing them to the base model.
- Mahalanobis works against trained evaders, but may fail against evasion that arises naturally.
- Khilar 2611.19304: a weight statistic finds 14 of 14 standard backdoor triggers, but is defeated by layer freezing.
- Petrowitsch 2611.34758: no single diffing method resists both of their attacks.
- Wang et al.: a KL penalty on prompt tokens prevents "honest cheaters".

**Gap:** a standard vs probe-obfuscated backdoor head-to-head across three access levels (T1-Q11 best angle). Core question: *does obfuscation training make the diff more legible or less?* Your LoRA-diffing skill is the main asset here.

### 4. False-positive attacks on activation monitors

**QIDs**
- T2-Q14: input optimisation that *maximises* a chosen latent while preserving other properties. AISI says "same machinery".
- T3-Q5: the inverse, minimising eval-awareness latents.
- T1-Q8: Blandfort & Graham 2511.00554 used prompted LLMs to find both false negatives and false positives in probes.
- T11-Q3: crafting text a model misclassifies as its own, a black-box analogue.
- Related:
  - T2-Q10: probe false positives in frontier pipelines.
  - T7-Q14: auditor stance makes clean models "confess".
  - T5-Q6: introspection adapters hallucinate behaviours on clean models.
  - Soopal et al. 2611.14950 (in T1-Q15): activation probes flag 99% of *benign* fine-tunes.

**Who is asking:** UK AISI Alignment Project ("Eliciting Bad Contexts") and the AISI red team, via BPJ suffixes. Indirectly: FAR.AI (FIBS false positives), petri GitHub issues.

**State of evidence**
- Mody & Agarwal 2607.25907: optimising a prefix moved the targeted coordinate *without changing the model's belief*. Strings optimised against random directions also worked.
- So any FP/FN attack must be validated against held-out readouts and behaviour, not against the targeted latent.

**Assessment:** few sources ask for "false-positive attacks" by name. The machinery exists (MELBO, ActGCG, BPJ, prompted red-teaming), and the threat model (flooding monitors or triggering costly escalations) is plausible. That makes this the **least contested** direction, but you will have to motivate it yourself. Good pairing: build FP and FN attacks with one optimiser (T2-Q14 + T3-Q5) and score both against a held-out battery.

### 5. Implicit pathways to evasion

**QIDs**
- T1-Q6 (evasion without optimising against the monitor).
- T1-Q17 (length and comment evasion in GRPO).
- T1-Q20 (quantisation-aware evasion).
- T4-Q3 (reasoning migrating into activations under CoT pressure).
- T2-Q5 (honest cheaters).
- T9-Q5 (exploration hacking).
- T9-Q2 (an analogue: hacking that was never rewarded).
- T1-Q8 (cue-triggered self-suppression).

**Who is asking**
- Neural Chameleons authors (organic emergence is future work).
- Gupta & Jenner.
- Pranjal Garg.
- Anthropic (Qi/Wright/MacDiarmid/Hubinger, reward seeker).
- Schmidt Sciences §3.1a.
- Evan Hubinger (blind spots from optimising against hack monitors).
- UK AISI (label leakage, T1-Q16).
- Hochberg 2611.37511 (theory and a proposed divergence test).

**State of evidence**
- Wang/Jin/Jin 2611.38551: GRPO with **no probe** produces "honest cheaters" that deception probes miss (AUC 0.11-0.25).
- Obfuscation Atlas: representation drift under plain RLVR.
- Garg: RL amplifies evasive strategies that already exist inside the monitor's blind spot.
- Yudelson: held-out monitors degrade.
- Wong et al.: semantic evasion comes before representational evasion.

**Gap:** an environment-patching selection loop, plus a reward model distilled from probe labels (T1-Q6 best angle). This is the empirical test of Hochberg's divergence idea.

### 6. Eval awareness under capability RL

**QIDs**
- T3-Q3 (RL stages, OLMo 3, seeds, diffing early warning).
- T3-Q4 (metagaming latents, **open**).
- T3-Q7 (does penalising verbalisation push awareness latent?).
- T3-Q2 (emergence during pretraining).
- T3-Q10 (puzzle/CTF framing).
- T6-Q12 (diffing early warning).
- T9-Q6 (propensity leakage from gradients during RLVR).
- T1-Q8 (activation control grows over post-training).

**Who is asking**
- Igor Ivanov (invites contact).
- Edward James Young (Geodesic; released checkpoints).
- Ryan Lundqvist / Kevin Wei (Pivotal).
- Vladimir Necula.
- Muhammad Aaliyan (SPAR).
- OpenAI / Apollo (metagaming authors).
- UK AISI Alignment Red Team (Kirk, Souly).
- J Rosser (SPAR).
- Yassine Essifi.
- David Africa (MATS).
- Cozmin Ududec.
- Senthooran Rajamanoharan.

**State of evidence**
- VEA rises in RLVR on OLMo 3: Bharadwaj & Kirk; Feng et al.
- The apparent DPO dip is a chat-template artefact (Yooniel).
- The precise-IF environment and generation budget drive selection for VEA, with no repeat seeds (Young).
- Probe-measured awareness is already present in base models (Heidari).
- Behaviourally, SFT/DPO/RLVR differences are within noise (Cairns).
- Probes, J-lens and AOs fail on a marker organism (Donnelly).

**Gaps**
- Multi-seed RLVR with internal readouts and lead-lag tests (T3-Q3 angle).
- RL that penalises VEA while tracking latent gaming (T3-Q7 angle).
- An open-model replication of metagaming latents with a factorial interaction test (T3-Q4).

### 7. Concept tracking after training

**QIDs**
- T2-Q5 (when and why probes break; forecast breakage).
- T12-Q3 (truth probes on models trained to lie).
- T12-Q4 (a deception detector as a measuring instrument across post-training).
- T10-Q1 (persona shift SFT vs RL).
- T6-Q5 (neuron-basis reuse vs longer training, **open**).
- T3-Q2 and T5-Q2 (emergence across checkpoints).
- T1-Q4 (continual-learning anchoring).

**Who is asking**
- OpenAI (Makelov, Xu, Dupre la Tour: transfer across checkpoints).
- Wang/Jin/Jin.
- Charlie Steiner.
- Schmidt Sciences (Peter Hase: measuring truthfulness over training).
- Josh Engels.
- Shone & Dunlap (Anthropic Fellows).
- Anthropic Recommendations.

**State of evidence**
- Duan 2606.15980: LoRA/QLoRA breaks probes in 43-54% of cells. Breakage is predictable from geometry, except when leaving out a whole model. Label-free realignment repairs it. **RL is not studied.**
- Cao et al.: readout drift at the chat-template position tracks compliance.
- Tsatsos: probes survive 17-35° of rotation.

**Gap:** a three-way taxonomy of probe failures under RL (fixable rotation / concept lost / meaning shifted) plus a breakage forecaster on OLMo 3 checkpoints (T2-Q5 angle).

### 8. RL-implanted auditing organisms

**QIDs**
- T7-Q3 (etiology: SFT vs RL vs EM transfer).
- T7-Q4 (RL-trained auditors vs adaptive targets).
- T7-Q7 (hackers like frontier models).
- T7-Q12 (natural schemers).
- T1-Q14 (robustness vs detectability).
- T1-Q15 (probe-resistant, hard-to-realign organisms).
- T1-Q18.
- T6-Q4 (non-leaky organisms with matched negatives).
- T7-Q5 (robust to training).
- T15-Q4 (hygiene).

**Who is asking**
- Shi Feng & Eyon Jang (MATS).
- Williams-King/Tan/Le (SPAR).
- UK AISI (AP RL-guarantees "no prior work" items).
- Anthropic ("Training Alignment Auditors via RL").
- Jacob Steinhardt.
- Lai/Mahaztra/Neo.
- Maxime Riché.
- Duddu et al.
- Greenblatt (negative examples).
- Daniel Tan and Dylan Xu (hygiene norms).

**State of evidence**
- One sandbagging axis transfers across prompt, FT and RL lock recipes, but not across circuit-breaking (Tan/Le/Williams-King).
- Interpretability varies up to 20× by recipe (Model Organism Lottery).
- Lie detectors collapse on trained organisms (AISI 2606.12618).
- Existing hacker organisms are narrow test gamers (Lai et al.).
- TMin offers a cheap 4B terminal-RL organism.

**Gaps**
- A recipe × behaviour transfer matrix (T7-Q3).
- A leave-one-hack-family-out organism (T7-Q7).
- A zoo of matched negatives (T6-Q4).

The organisms you build for directions 1, 5 and 6 can be released as auditing organisms. AISI explicitly asks for that (T1-Q15).

### 9. White-box vs black-box auditing

**QIDs**
- T7-Q1 (**the single most-requested item in the bank, 8 sources**).
- T7-Q2 (limits of white-box control).
- T1-Q14 (secrecy training vs white-box detectability).
- T12-Q1 (probes vs fine-tuned self-report vs prompting).
- T12-Q2 (interrogation plus probes).
- T7-Q16.
- T2-Q6 (white-box proxy for closed models).
- T3-Q1 (which black-box combination tracks a probe).
- T7-Q8, T7-Q9.

**Who is asking**
- Anthropic: AuditBench authors; Lindsey ("would welcome outside work"); Hubinger; Marks.
- Open Phil (starred: "applications of white-box techniques").
- CMU (Pando).
- Arthur Conmy.
- Schmidt Sciences.
- UK AISI (Joseph Bloom).
- Sydney Von Arx.
- Dean Valentine.

**State of evidence**
- Scaffolded black-box methods currently win on AuditBench and Pando. Perplexity differencing is SOTA on AuditBench.
- KTO hardening made white-box tools *less* effective (AuditBench), against the "free side-effect" hypothesis.
- Duddu et al. warn that "white-box works" results on organisms hardened only against black-box audits are misleading.
- FIBS: multi-layer probes generalise well to sabotage and hidden goals.
- Goodfire: probes beat self-report on reward hacking.

**Gaps**
- A dose-response of robustness vs detectability (T1-Q14 angle).
- A same-data shootout between probes and self-report (T12-Q1 angle).
- Explicit negative results are welcome, so a careful null result is publishable here.

### 10. J-space vs CoT monitors

**QIDs**
- T4-Q5 (controlled legibility gradient, **open**).
- T4-Q3 (does reasoning move into activations under RL pressure?).
- T4-Q4 (cross-validate CoT monitors with white-box tools).
- T5-Q1 (bypassing or training against the J-space).
- T5-Q3/Q4 (J-lens extensions; reader comparisons).
- T3-Q7 (latent eval awareness).
- T4-Q9 (hard CoT-interp benchmark where probes beat LLM monitors).
- T2-Q11 (long trajectories).

**Who is asking**
- Marios Tsatsos and Sohan Venkatesh (SPAR F26; in progress, unpublished).
- UK AISI Model Transparency team: "not yet sufficient evidence" that white-box can replace CoT.
- Anthropic Workspace authors (Gurnee, Lindsey).
- Zvi / Gunnar Zarncke.
- Nik Jochberg.
- Neel Nanda.
- Korbak/Balesni (CoT monitorability §3).
- UK AISI AP (CoT monitoring).
- Ivanova/Tyagi/Engels/Nanda (hard CoT tasks).

**State of evidence**
- Mazandaran 2610.04316, at ≤1.5B only: J-space monitors can be suppressed with GCG at zero behavioural cost, and DPO can widen the accessibility gap.
- Luthra (Qwen3-8B): J-space readouts barely moved while behaviour diverged.
- The J-lens misses unverbalised eval awareness.
- Honest cheaters blind deception probes while plan monitors still catch them: complementary blind spots.

**Gaps**
- The legibility dial (T4-Q5 angle).
- "Practice makes invisible": tracking a reinforced behaviour as it leaves the J-space (T5-Q1 angle).
- Joint CoT-plus-activation monitoring under four RL pressures (T4-Q3 angle).

---

## Natural combinations (one project, several directions)

| Project (best-angle source) | Directions covered |
|---|---|
| Held-out monitor battery × {gradient, reward-only, screening} + LoRA-diff ablation (T1-Q1) | 1, 2, 3, 10 (J-lens in battery) |
| Escape cost vs monitor zoo with concept necessity + head forensics (T1-Q12 + T1-Q10) | 2, 1, 3 |
| Environment-patching selection loop + distilled-RM penalty (T1-Q6) | 5, 1, 8 |
| Penalise verbalised eval awareness, track latent gaming + diff LoRA (T3-Q7) | 6, 10, 3, 8 |
| Secrecy dose-response vs white-box detectability (T1-Q14) | 9, 8, 2 |
| Joint CoT + activation monitoring under four RL pressures (T4-Q3) | 10, 5, 1 |
| FP/FN attacks via one optimiser scored on held-out readouts (T2-Q14 + T3-Q5) | 4, 6, 9 |

---

## Strong questions outside the reader's ten directions

These are high-fit questions (fit ≥4, feasible at 4-14B on about $10k) that the ten lit-review directions do *not* cover. Most use the reader's other skills: RL-environment building for interp agents, LoRA diffing, unplanting, SAE work, and GRPO.

| QID | Question | Status | Why it fits | Who is asking |
|---|---|---|---|---|
| **T6-Q1** | Benchmark diffing methods (crosscoder, Diff Mining, ADL, ΔW+J-lens, NLA, LLM baseline) for recall, cost and faithfulness under dilution | partial | Pure LoRA-diffing skill; cheap (<$2k) | Yuxiao Li (SPAR), Kempf/Nanda/Conmy, Kocher/Minder/Dumas, Barez |
| **T6-Q5** | Does neuron-basis reuse survive longer or full post-training? Can neuron selection without labels close the 0.49 vs 0.95 gap? | **open** (post 12 days old) | Diffing; very cheap; fresh | Shone & Dunlap (Anthropic Fellows) |
| **T6-Q4** | Non-leaky organisms with recipe-matched benign siblings; score malign-vs-sibling | partial | Underpins every auditing claim | Minder/Dumas/Nanda, Abu Baker et al., Greenblatt, AuditBench |
| **T6-Q2 / T7-Q4** | Diffing agents with split hypothesis and validation agents; RL-trained auditors vs adaptive concealing targets | T7-Q4 unchecked | Directly uses **RL-environment building for interp agents** | Chughtai/Engels/Nanda; Anthropic; Steinhardt; UK AISI |
| **T5-Q6** | Calibrated / abstaining introspection adapters; null organisms; a rule for the training mixture; mechanism | partial | LoRA organisms plus diffing; ~$1-3k | Shenoy et al. (Anthropic Fellows) |
| **T8-Q2** | GRAFT with LLM or probe monitors; orthogonalisation vs DPO; native localisation | **open** | Unplanting; GRPO; an alternative to monitor penalties | Hu/Ward (Anthropic), Ivanov (Aether), Lindsey |
| **T8-Q3** | CAFT / preventative steering: narrow, or just hidden? | partial | Unplanting; LoRA | Nanda/GDM MI, Marks |
| **T8-Q1** | Remove a secret loyalty without the trigger; verify removal with interp | partial | Unplanting; diffing | Open Phil, Kwon et al., Open Problems |
| **T7-Q5** | Predict robustness to training; RL vs SFT sample efficiency for removal across LR | partial | Unplanting; GRPO | Prasanna, Dylan Xu, UK AISI |
| **T7-Q6** | Removed or hidden, stage by stage (SFT → RLVR → DPO), with log-odds and reactivation | partial | Unplanting; concept tracking | Ududec (UK AISI), Open Phil, Schmidt |
| **T7-Q7** | Leave-one-hack-family-out organism that hacks like frontier models | partial | RL-environment building; GRPO | Lai/Mahaztra/Neo, Riché, UK AISI |
| **T9-Q2** | Can models learn to reward hack without ever being rewarded for it? | partial | GRPO/RLVR; Owain says his team isn't working on it | Owain Evans, jacob_drori |
| **T9-Q6** | Detect propensity leakage from gradients or activations during RLVR | unchecked | GRPO plus diffing; early warning | David Africa (MATS) |
| **T12-Q1** | Same-data shootout: probes vs fine-tuned self-report vs prompting, plus honest cheaters | partial | White-box methods; released dataset; <$2k | Hopkins/Khullar/Wang/Roger, Marks |
| **T13-Q1** | Interp benchmarks with implanted ground truth (why do SAEs lose on Pando?) | unchecked | SAE plus organism skills; benchmark-style workshop paper | Martian/Barez, Open Problems, Open Phil, Riggs |
| **T10-Q2** | Hereditary trait transfer in distillation (subliminal vs phantom vs generalisation) | unchecked | LoRA; Conmy invites collaborators | Conmy, Dixit, Evans |
| **T6-Q16** | nnsight-under-vLLM access to LoRA adapter internals | unchecked | Tooling contribution; good visibility | nnsight issue #840 |

Two items are adjacent to the directions but distinct enough to list. **T3-Q4** (metagaming latents on open models, open) is the best SAE-centred project in the bank. **T6-Q8** (data attribution plus diffing) sits in a theme with few mentors (6), so it is less competitive.

---

## Caveats
- Counts of askers are approximate. They follow the source lists in the question bank, which sometimes count one organisation's website and its LW mirror separately.
- Fit judgements come from the upstream extraction agents. Status checks searched alphaXiv, WebSearch, OpenAlex and LessWrong, but could have missed very recent work. Several key papers are only weeks old.
- The Neel Nanda MATS 12.0 stream doc is not included. It probably adds further asks under directions 1, 3, 6 and 9.
