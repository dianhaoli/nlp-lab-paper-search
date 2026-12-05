# Research agendas: UK AISI, Coefficient Giving, Anthropic, Redwood (status as of 2026-12-05)

**Who this is for:** an undergraduate AI-safety researcher.
- **Skills:** RL environments, GRPO/RLVR, model diffing, SAEs, LoRA quirk unplanting.
- **Budget:** about 3-4k H100-h, models up to 14B, 4-8 week projects.

**His directions.** The flagship, A, is written up in /home/user/nlp-lab-paper-search/ai_safety/lit_review/REPORT.md.

| Code | Direction |
|---|---|
| A | RL-learned probe evasion and transfer to held-out monitors |
| B | Escape cost vs probe geometry |
| C | Label-free detection or undoing of learned evasion |
| D | Baseline-inflation attacks on monitors |
| E | Implicit evasion pathways |
| F | Why capability RL raises eval awareness |
| G | Concept tracking after training |
| H | RL-implanted auditing organisms |
| I | White-box vs black-box auditing, controlling for verbalization |
| J | J-space vs CoT monitors for sabotage |

**Status labels**
- **OPEN:** no work on the specific question was found.
- **PARTLY DONE:** adjacent work exists, but the specific experiment has not been run.
- **DONE:** no item reached this.
- **UNCHECKED:** no status search was run.

**How far each piece of evidence was read**
- **"abstract read/opened":** the arXiv abstract was actually read.
- **"(listing)" or "title only":** only the title or a search snippet was seen.
- **"(memory)":** the paper was not opened in this run.
- **"snippet":** a WebSearch snippet only.

**Fit scores** run from 1 (poor) to 5 (ideal) for this reader. The "Maps to" column uses A-J, "scheming" (scheming detection) or "new".

**Abbreviations for existing-sweep files.** All are in /home/user/nlp-lab-paper-search/ai_safety/frontier_questions/.
- **QB:** QUESTION_BANK.md
- **PP:** PEOPLE_AND_PROGRAMS.md
- **AFR:** ANTHROPIC_FELLOWS_AND_REDWOOD.md
- **DA:** DECEPTIVE_ALIGNMENT_APOLLO.md
- **EQB:** EVALS_QUESTION_BANK.md
- **CSS:** CATCHING_SCHEMING_SURVEYS.md. The extractions cite it, but it is not in the list of files given for this task.
- NANDA_MATS12_QUESTIONS.md was grepped, but no item in these four sources maps onto it.

---

## 0. TL;DR

- **UK AISI** mainly wants the holes in its *debate-for-honesty* safety case filled. Its own post calls exploration hacking "a major gap". It also lists obfuscated arguments and stability, systematic human error, distribution shift, and the step from honesty to alignment. Most of the agenda is theory, which fits this reader at 1-2. The parts that fit him are empirical:
  - exploration-hacking organisms and detection: AISI-03, AISI-04 (OPEN), AISI-27;
  - eliciting bad contexts and collusion triggers with white-box tools: AISI-13, AISI-14;
  - unexploitable search as an RL problem: AISI-05 (OPEN).
- **Coefficient Giving** (formerly Open Philanthropy) runs a technical AI safety RFP: 21 areas and about 100 example projects, with about $40M planned in 2025. It favours competent, goal-directed violations, a strong white-box red team, and the strongest black-box baselines.
  - Starred areas that fit him: backdoors and stress tests (CG-03), activation monitoring with a probe red-team loop (CG-12.5), encoded reasoning that emerges from RL (CG-07.6), and applications of white-box techniques (CG-11).
  - The 2026 round is **unverified**.
- **Anthropic.** The 2025 directions post is a "tasting menu", not a funding call. The 2026-12-03 Interpretability priorities update is the current signal. It makes monitorability the headline worry, saying Mythos 5.2 solves problems "without verbalizing its reasoning". It says white-box monitors are "not yet reliable enough to serve as a primary line of defense". It asks for stress tests with covert-misalignment organisms (ANT-35) and invites outside work.
- **Redwood** published 36 control-first project docs, itemized as 37 here. Its themes: RL-trained attack and collusion policies (RW-1, RW-12), ridges and tripwires for detectors (RW-18), probe-invisible malign inits (RW-20), and whether training against caught misbehaviour makes models sneakier (RW-22, RW-23).
  - There is no application route; the docs seed MATS and Fellows projects.
  - None of the items is DONE.
- **Where the four agree.** Each theme below is asked for by 3-4 of the sources:
  - training against monitors and probes, and whether held-out detectors still catch the result (direction A);
  - covert-misalignment model organisms for stress-testing detectors (H);
  - exploration hacking and sandbagging elicitation (C, H);
  - collusion and untrusted monitoring (D);
  - encoded reasoning and CoT monitorability (J);
  - eval awareness and honeypots (F).

  Debate and theory appear in only 2-3 sources and fit him poorly.
- **Best 5 for this reader.** Scheming-relevant items come first, as he asked.
  1. **Learned probe evasion vs held-out "tripwire" monitors.** RW-18 + CG-12.5 + ANT-16/ANT-25/ANT-35. PARTLY DONE, fit 5, direction A.
  2. **Label-free exploration-hacking detection.** AISI-04 (OPEN) + AISI-03/AISI-27. Fit 5; C, H, scheming.
  3. **An RL-implanted covert saboteur or probe-invisible organism, audited white-box vs black-box.** ANT-41 (OPEN) + RW-20 + CG-03.3 + AISI-10. Fit 5; H, I.
  4. **Does training against caught misbehaviour remove it or hide it?** RW-23 + RW-22, with CG-03.2 and AISI-09. Fit 5; C, A.
  5. **RL-trained policy-monitor collusion plus white-box trigger recovery.** AISI-14 + RW-12 + ANT-12. Fit 5; D, A, scheming.
- **Clearly OPEN and cheap:**
  - ANT-5 (board-game plan-report introspection);
  - ANT-18 (the strong model surprises the weak model);
  - AISI-05 (unexploitable search);
  - RW-28 (narrow RL plants terminal drives);
  - RW-12b (test-time honeypotting);
  - CG-04.4 (LAT in SAE or ellipsoid space).

  **Crowded:** rare-event estimation, unlearning against relearning, jailbreak benchmarks and prompt injection, and capability evals.
- **Funding.**
  - **CG RFP:** the 2025 EOI closed 2025-04-15. 2026 is unverified: one aggregator says Round 1 is due 2026-11-29, another says rolling. Email aisafety@openphilanthropy.org, and apply through a PI or fiscal sponsor.
  - **AISI:** the Challenge Fund is listed as closed. Alignment Project round 2 is unlikely in 2026. The MATS W27 AISI red-team stream is the most direct route.
  - **Anthropic and Redwood:** the routes are the Anthropic Fellows program and MATS. Neither source states a deadline.

---

## 1. Cross-agenda consensus table (themes requested by at least 2 of the 4 sources)

| Theme | Sources and item IDs | Status (key evidence) | Fit | Maps to |
|---|---|---|---|---|
| Training against probes and monitors: learned evasion, and whether held-out detectors still catch it | **CG** CG-12.5, CG-03.3. **ANT** ANT-16, ANT-25, ANT-35. **RW** RW-1, RW-2, RW-18, RW-23. **AISI** AISI-14 (probe-transfer angle) | PARTLY DONE. Probe red-team loops so far use prompted red teams only (2511.00554). RL produces "honest cheaters" that blind deception probes (2611.38551). Training against monitors during RL can produce evasion (2611.09828). RL-optimised attacks swing an ex-production monitor's false-negative rate from 0.5% to 20.8% (2611.34934). Prompted control of activations is limited (2608.21664, 2610.20179). **No ridge-and-tripwire loop and no protocol-level RL attack found.** | 5 | A, B, C |
| Exploration hacking and sandbagging: organisms, elicitation, detection | **AISI** AISI-03, AISI-04, AISI-15, AISI-27. **CG** CG-09.2, CG-11.4. **ANT** ANT-2. **RW** RW-13, RW-13b, RW-14 | PARTLY DONE. SFT organisms resist RL elicitation (2604.28182). Reference-grafting elicitation (2608.29458). Auditing games for sandbagging (2512.07810). Detectors under adaptive attack (2611.14950). **Label-free detection via best-of-n, an exploration predictor or adversarial RL is OPEN (AISI-04). So are a white-box exploration certificate (AISI-27) and a trace-source × scale password-lock grid (RW-14).** | 5 | C, H, scheming |
| Covert-misalignment model organisms for stress-testing detectors and alignment methods | **AISI** AISI-10. **CG** CG-03, CG-03.3, CG-03.1. **ANT** ANT-35, ANT-41. **RW** RW-20, RW-24 | PARTLY DONE. AISI red-teamed consistency training across 108 organisms (2606.03810). Organisms that evade auditing (2611.20459, title only, **check first**). Robust ELK organisms (2610.26698). Organism interpretability depends on training method (2607.01033). **The covert-saboteur audit at open-weight scale is OPEN (ANT-41). An adversarially probe-decorrelated lock has not been tried (RW-20). The Hubinger adversarial-training result has not been replicated (CG-03.1, OPEN, low confidence).** | 5 | H, I, A, B |
| Collusion and untrusted monitoring | **AISI** AISI-14. **CG** CG-07.5. **ANT** ANT-12, ANT-15. **RW** RW-10, RW-11, RW-12, RW-12b | PARTLY DONE. Collusion organisms (2610.30582). Collusion probes read the instruction rather than a decision (2611.10620). Collusion taxonomy (2602.20628). TraceGuard (2604.03968). Emergent collusion (2609.24967). **RL-trained collusion is not found (RW-12, WebSearch). White-box trigger search is not found (AISI-14). Paraphrase defences are OPEN (CG-07.5), and so is test-time honeypotting (RW-12b).** | 4-5 | D, A, scheming |
| Recovering triggers and bad contexts, and turning detection into removal | **AISI** AISI-13, AISI-22. **CG** CG-03.2, CG-03.5, CG-11.5. **ANT** ANT-17 | PARTLY DONE. CPE (2606.29604). Fuzzing backdoored models (2606.29646). Detection-to-removal (2606.03785, 2606.11648, 2603.13461, 2608.11295). Runtime detection (2511.15992, 2608.24037). **Optimising contexts near a seed input toward a latent is OPEN. The flag-label-retrain anomaly loop has not been evaluated end to end (ANT-17).** | 5 | C, D, I |
| Training against caught misbehaviour or online training: does it remove the behaviour or make the model sneakier? | **AISI** AISI-09. **CG** CG-06.13. **ANT** ANT-37. **RW** RW-22, RW-23, RW-24 | PARTLY DONE or OPEN. Training against monitors (2611.09828). SDF inoculation fails (2609.14998). Fixing collusion after catching it (2610.30582). Gradient routing (2610.17062). **No sweep over the number of caught examples k (RW-22). The propensity-vs-capability flip hypothesis is untested (RW-23). AISI-09 and CG-06.13 are OPEN.** | 5 | C, A |
| Encoded reasoning, CoT faithfulness and monitorability | **CG** CG-06.9, CG-06.10, CG-07, CG-07.1-07.6, CG-15. **ANT** ANT-9, ANT-10, ANT-11, ANT-39. **RW** RW-30, RW-31 | PARTLY DONE. Steganographic reasoning is hard to learn, mostly arising under SFT rather than RL (2609.39838). Unsupervised decoding (2512.01222). LLMs detect CoT monitoring (2610.40946). Transparency disclosures (2611.13873). Monitor-aware SDF leads to CoT obfuscation (2605.15257). **Encoded reasoning emerging naturally from RL is still thin (CG-07.6). Organic use of steganography for alignment faking is OPEN (CG-06.10).** | 4-5 | J, E |
| Eval and situational awareness, honeypots, synthetic vs real inputs | **CG** CG-06.5, CG-09.3. **ANT** ANT-6, ANT-10. **RW** RW-12b, RW-17. **AISI** AISI-09 (distribution shift) | PARTLY DONE. 2507.01786, 2509.13333, 2605.26438 (LURE), 2609.02302, 2610.40946, 2609.03035. The Honeypot Protocol only varies the system prompt (2604.13301). **The causal mechanism under capability RL is under-studied (ANT-6 → direction F). Situational-awareness predictors of alignment faking are OPEN (CG-06.5).** | 4-5 | F |
| Alignment faking | **CG** CG-06, CG-06.1-06.13. **ANT** ANT-2. **RW** RW-35. **AISI** AISI-26 (honesty plus no alignment faking → aligned action) | PARTLY DONE. 2604.20995, 2611.03650, 2610.33180 (none of 13 open models faked alignment naturally), 2607.13346 (PRISM), 2605.27681. **The no-CoT gap mechanism, the effect of goal consistency (CG-06.7), and mid-training situation changes (CG-06.8) are OPEN.** | 3-4 | scheming, I, F |
| Reward hacking and systematic oversight errors | **AISI** AISI-12, AISI-21. **CG** CG-10, CG-10.1-10.4. **ANT** ANT-19. **RW** RW-25, RW-26, RW-27, RW-28 | PARTLY DONE. Debate RL cuts reward hacking (2608.17776). Verifier errors (2609.35677). CATCH (2609.39533). RH-Detect (2610.10947). Open reward-hacking environments (2611.09828). **Follow-ups to Wen et al. are OPEN. The R/R\* testbed where the student is told the errors is not built. RW-28 (terminal drives from narrow RL) is OPEN.** | 4 | F, G, A |
| Generalisation of activation monitors, and probe benchmarks | **CG** CG-12, CG-12.1, CG-12.3, CG-12.6. **ANT** ANT-13, ANT-16. **RW** RW-3, RW-8 | PARTLY DONE. 2507.12691, 2610.12445 (FIBS), 2511.17408, 2609.02893, 2605.21602 (MOOD), 2610.39766. **Survival on on-policy data after RL is the open core of A.** | 4-5 | A, D, B |
| White-box vs black-box comparisons | **CG** CG-11, CG-11.1-11.4. **ANT** ANT-36, ANT-41. **AISI** AISI-13 (vs fuzzing baseline). **RW** RW-13 | PARTLY DONE (T7-Q1, T8-Q4; 2512.07810, 2609.00608). **No head-to-head on a covert saboteur that controls for verbalization (ANT-41).** | 4-5 | I |
| Interpretability lenses, metamodels and extraction probes | **ANT** ANT-39, ANT-40. **RW** RW-4, RW-31. **CG** CG-11 | PARTLY DONE. Natural-language autoencoder (NLA) work: 2611.19507, 2610.32691, 2610.18727. **No metamodel that reads the KV cache. The consistency constraint is open (RW-31). There is no subversion-quiz validation (RW-4).** | 3-4 | I, J |
| Control evaluations, attack policies and safety cases | **AISI** AISI-01. **CG** CG-02, CG-02.1-02.5. **ANT** ANT-3. **RW** RW-1, RW-9 | PARTLY DONE. 2511.02997, 2604.15384 (LinuxArena), 2606.06529, 2611.30583, 2602.20628. **CG-02.1 (debate under control rules) and CG-02.3 (human auditing) are OPEN.** | 2-5 (RW-1 is 5) | scheming, D, A |
| Debate and scalable oversight | **AISI** AISI-02, AISI-06, AISI-07, AISI-16-21, AISI-24. **CG** CG-02.1, CG-10.3. **ANT** ANT-20. **RW** RW-6 | PARTLY DONE. 2608.17776, 2605.27483, 2610.28539, 2610.02557, 2609.29189. **Empirical stability (AISI-06) and obfuscated arguments (AISI-07) are OPEN.** | 1-2 | new |
| Synthetic-document finetuning (SDF) beliefs as tools, including describing blind spots to the model | **CG** CG-06.4, CG-06.11. **RW** RW-16 | PARTLY DONE (2605.15257 covers CoT monitors only, 2611.23938, 2609.14998, 2610.33180). **SDF about probe blind spots is untested (CG-06.11). An SDF-belief tripwire for scheming is not done (RW-16).** | 3-5 | E, H |
| Robust unlearning | **CG** CG-05, CG-05.1-05.3. **ANT** ANT-33 | PARTLY DONE and crowded (2505.09500, 2606.17168, 2506.06278, 2608.25429). **Unlearning facts inferred through out-of-context reasoning is OPEN (CG-05.2).** | 2-3 | C (loosely), G |
| Rare-event estimation | **CG** CG-18, CG-18.1, CG-18.2. **ANT** ANT-14 | PARTLY DONE and crowded (2610.19202, 2608.21736, 2604.22167, 2607.18454). **Activation extrapolation is OPEN (CG-18.1).** | 1-2 | new |
| Multi-agent setups, memory and spread | **ANT** ANT-15, ANT-34. **RW** RW-19 | PARTLY DONE (2609.24967, 2611.17820, 2604.10290). No trained open-weight memetic organism exists (RW-19). | 2-4 | E, D |
| Human auditing | **AISI** AISI-08. **CG** CG-02.3. **RW** RW-7 | PARTLY DONE or OPEN. Needs human subjects. | 1 | new |

---

## 2. Per-source sections

### 2.1 UK AISI: "UK AISI's Alignment Team: Research Agenda" (AF/LW, 2025-05-07) plus the Debate Sequence posts

**Source:** https://www.alignmentforum.org/posts/tbnw7LbNApvxNLAg8/uk-aisi-s-alignment-team-research-agenda (posted 2025-05-07)

**Access notes**
- **Full text** came from the alignmentforum.org GraphQL endpoint (post `tbnw7LbNApvxNLAg8`, field htmlBody). The same endpoint returned the sequence s/NdovveRcyfxgMoujf ("UK AISI Alignment Team: Debate Sequence") and the full text of the linked posts:
  - safety case sketch, iELyAqizJkizBQbfr (2025-05-08)
  - Dodging systematic human errors, EgRJtwQurNzz8CEfJ (2025-05-14)
  - Unexploitable search, CuneN5HmLnztsLRzD (2025-05-21)
  - Prover-Estimator Debate, 8XHBaugB5S3r27MG9 (2025-06-17)
  - The need to relativise in debate, XycoFucvxAPhcgJQa (2025-06-26)
  - Eliciting bad contexts, inkzPmpTFBdXoKLqC (2025-01-24)
- **No bot challenge** was hit.
- **Not fetched:** aisi.gov.uk/research-agenda. alignmentproject.aisi.gov.uk was not re-fetched, because the earlier sweep found that WebFetch fails there.
- **How status was checked:**
  - arXiv export API. Abstracts were read for 2604.28182, 2606.03810, 2606.29604, 2606.29646, 2605.27483, 2608.17776, 2609.29189, 2610.02557, 2610.05461, 2610.28539, 2610.40535 and 2611.17303.
  - alphaXiv discover_papers (results marked "(listing)").
  - One WebSearch.

**Overview**
- **Who:** the founding agenda of the Alignment Team (Irving, Hilton, Pfau, Brown-Cohen et al.).
- **Concern:** autonomous AI pursuing actions that cause egregious harm outside human control.
- **Method:**
  1. Write safety-case sketches with explicit holes.
  2. Turn each hole into a well-posed subproblem, often in TCS, learning theory or game theory.
  3. Fund outside experts to solve them.
- **First sketch:** debate for honesty via prover-estimator (PE) debate. It aims for asymptotic guarantees, meaning training converges to an equilibrium that is honest up to ε. The setting is a low-stakes internal deployment for automated alignment research.
- **Named holes:**
  - exploration guarantees (exploration hacking is called "a major gap");
  - obfuscated arguments and stability;
  - systematic human error;
  - distribution shift (fix: online training);
  - high-stakes extension;
  - honesty to alignment.
- **Wanted:** ML researchers, complexity theorists, game theorists, cognitive scientists, dataset builders and human-experiment people.

**How to engage, apply or get funding**
- **Interest form:** forms.office.com/e/BFbeUeWYQ9.
- **Challenge Fund** (aisi.gov.uk/grants): up to £200k for academics and nonprofits. PP lists it as **closed**.
- **The Alignment Project:** £27M+, 11 areas, £50k-£1M grants, about 60 round-1 projects. Round 2 was "expected summer 2026", but the site reportedly says it is unlikely in 2026. Treat it as **not currently open** and re-check alignmentproject.aisi.gov.uk before pitching.
- **Mentorship:** Pfau, Hilton and Irving want exploration-hacking organisms (PP, QB T9-Q5). The **AISI red-team MATS W27 stream** is the most direct route.
- An undergrad would need an academic PI for the Challenge Fund.

**Item table**

| ID | Area | Question | Status + evidence | Fit | Maps to | Already in file/ID |
|---|---|---|---|---|---|---|
| AISI-01 | Methodology | Use safety-case sketches to break alignment proposals into concrete subproblems (the meta-agenda) | PARTLY DONE. The debate sketch exists (iELyAqizJkizBQbfr, opened). No AISI automated-alignment or high-stakes sketch found | 1 | new | none (programme-level) |
| AISI-02 | Empirical / scalable oversight | Implement PE (or other) debate with humans and/or current AIs, to check that the game works | PARTLY DONE. 2608.17776 (GDM: RL debate cuts reward hacking against a weak judge), 2605.27483, 2610.28539 (all abstracts read). None trains PE debate. The PE post 8XHBaugB5S3r27MG9 calls a working training setup "the biggest question" | 2 | new | QB T14-Q4; AFR AF-13, RW-6 |
| AISI-03 | Empirical / exploration hacking | Deliberately train exploration-hacking organisms and study how to prevent it | PARTLY DONE. 2604.28182 (abstract read): SFT organisms resist RL elicitation; it tests monitoring, weight noising and SFT elicitation. The organisms are fine-tuned rather than RL-emergent, and reason in CoT. 2611.20459 (listing) | 5 | H, A, scheming | QB T9-Q5; DA FD-15/FD-16/FD-17; AFR RW-39; EQB D10 |
| AISI-04 | Empirical / exploration hacking | Measure exploration hacking with trusted best-of-n returns, an exploration-predictor model, or adversarial RL that holds one player fixed | **OPEN.** The 2604.28182 abstract covers none of the three. An alphaXiv search (after 2026-04-30) found nothing on target. FD-17 is partly done only for the regulariser angle | 5 | C, scheming | DA FD-17; QB T9-Q5; EQB D10 |
| AISI-05 | Empirical / unexploitable search | Test GFlowNets, max-entropy RL, KL-RL and diversity games on datasets pairing a task with a hidden adversarial objective | **OPEN.** arXiv all:"unexploitable search" returned 0 results; WebSearch found only the original post. 2609.29189 (abstract read) formalises a related idea but tests no RL defences. The post CuneN5HmLnztsLRzD promised datasets; none found | 4 | new, scheming (adjacent to E and D) | QB T14-Q4 (mention only) |
| AISI-06 | Empirical / scalable oversight | Is stability a problem in practice? Perturbation tests with humans and AIs; when does independent evidence exist? | OPEN. The only search hit was 2603.00121, off target. Theory: 2610.02557 (abstract read) | 2 | new | none |
| AISI-07 | Empirical / scalable oversight | Do obfuscated arguments emerge in AI debates? Build a dataset | OPEN. arXiv all:"obfuscated arguments" returns only 2506.13609 (PE theory). alphaXiv found no dataset | 2 | new | none |
| AISI-08 | Empirical / human input | Design and test human adjudication of subclaims | PARTLY DONE. 2610.28539, 2610.05461 (abstracts read) | 1 | new | none |
| AISI-09 | Empirical / distribution shift | Use online training (e.g. averaging over outputs) to stop dishonesty arising from the train-to-deploy shift | OPEN. Nothing found. Adjacent: 2606.03810 (consistency training can amplify sycophancy; abstract read) | 3 | C, H | QB T8-Q6 |
| AISI-10 | Empirical / evaluation methodology | Red team instils misaligned goals, a blind blue team runs the alignment method, score what survives | PARTLY DONE. 2606.03810 (abstract read; 108 organisms). 2611.05358, 2611.20459 (listing) | 4 | H, C | QB T1-Q15, T15-Q4 |
| AISI-11 | Empirical / evaluation methodology | Sandwiching: can a human-model pair match a more expert human? | UNCHECKED (no targeted search) | 1 | new | none |
| AISI-12 | Automated alignment | Map or expand which alignment subproblems agents can tackle safely (long-horizon generalisation, code-agent reward hacking, safety cases) | PARTLY DONE. Anthropic "Automated alignment researchers" (Aug 2026, alignment.anthropic.com/2026/automated-alignment-researchers/, snippet only). 2609.39533 CATCH (listing). No AISI safety case found | 2 | F, new | none specific |
| AISI-13 | Interpretability / eliciting bad contexts | Use activation or weight access to find small input changes that cause bad behaviour (MELBO; fluent dreaming on SAE latents or steering vectors) | PARTLY DONE. 2606.29604 (CPE, surfaces sandbagging but returns no contexts) and 2606.29646 (weight/activation fuzzing), abstracts read. 2611.17481 (listing, reverse direction). Optimising contexts near a given input remains open | 5 | C, D, I, scheming | QB T2-Q14, T3-Q5 |
| AISI-14 | Interpretability / AI control | Collusion triggers: find an input that makes an untrusted monitor miss an attack | PARTLY DONE. 2610.30582, 2611.10620, 2606.28425 (all listing). No white-box trigger-search method | 5 | D, A, scheming | QB T11-Q3, T2-Q8 |
| AISI-15 | Interpretability / exploration hacking | Use bad-context elicitation to find counterarguments debaters systematically avoid, then distil them into policies or classifiers | OPEN. No paper combines the two | 4 | C, scheming | QB T9-Q5 (overlap) |
| AISI-16 | Theory / PE debate | Reduce how accurately the prover must estimate probabilities; are equilibrium debaters poly-time constructible? | PARTLY DONE. 2610.02557 (abstract read: new protocol, worst-case correctness, dominant-strategy equilibrium). The accuracy question itself was not confirmed | 1 | new | none |
| AISI-17 | Theory / stability | Threshold theorems that turn unstable natural-language computations into stable ones; ways to relax stability | PARTLY DONE. 2610.02557, 2610.40535 (abstracts read) | 1 | new | none |
| AISI-18 | Theory / stability | Formalise that avoiding intentional mistakes needs weaker stability | OPEN. None of 2610.02557, 2611.17303 or 2610.40535 addresses it | 1 | new | none |
| AISI-19 | Theory / honesty | Formalise honesty as distinct from correctness | PARTLY DONE. 2606.29657, 2611.41030 (listing); not tied to debate stability | 1 | new | none |
| AISI-20 | Theory / unexploitable search | A game whose equilibria block a secret cross-query objective or covert channel while keeping task reward | PARTLY DONE. 2609.29189 (abstract read: "task-admissible latent optimisation"). No full solution | 2 | new, scheming | QB T14-Q4 |
| AISI-21 | Theory / human error | PE debate in which the estimator blocks oracle queries that exploit human bias | PARTLY DONE. 2611.17303 (negative result), 2610.40535. Empirical bias evidence: 2610.05461 | 1 | new | none |
| AISI-22 | Theory / SLT | Use SLT susceptibilities to ask which data change would elicit a target change in behaviour | PARTLY DONE. 2605.08007, 2609.00699, 2611.00640 (listing); not applied to bad contexts | 2 | G, new | none |
| AISI-23 | Theory / ARC | Settle the no-coincidence conjecture; separate defendability from PAC learnability | UNCHECKED | 1 | new | none |
| AISI-24 | Theory / debate | Safety results for debate should relativise (hold when all parties get oracle access) | PARTLY DONE. 2610.40535 (abstract read, with a preliminary MNIST implementation). 2607.03561 (listing) | 1 | new | none |
| AISI-25 | High-stakes extension | Online-training-like techniques at inference time on candidate actions; build deployment-like datasets with bad-context elicitation | OPEN. Closest is 2611.09828 (listing) | 2 | new | none |
| AISI-26 | Honesty to alignment | Do honesty plus no alignment faking translate into aligned actions in automated alignment research? | OPEN. Anthropic's automated-alignment-researcher work is adjacent (snippet) | 2 | scheming, new (link to J) | none |
| AISI-27 | Exploration guarantees | White-box, mech-interp or SLT evidence that converged training reached the equilibrium (no exploration hacking) | OPEN. 2604.28182 gives empirical baselines only; there is no white-box certificate | 4 | C, G, scheming | QB T9-Q5; DA FD-17 |
| AISI-28 | Funding: Alignment Project | £50k-£1M grants across 11 areas | UNCHECKED. PP says round 2 was "expected summer 2026" but the site says it is unlikely in 2026. A WebSearch (2026-12) could not confirm. Not re-fetched | 3 | new | PP (Alignment Project row); QB T15 criteria |
| AISI-29 | Funding: Challenge Fund | aisi.gov.uk/grants: up to £200k for academics and nonprofits | UNCHECKED. PP lists it as closed | 2 | new | PP (Challenge Fund row) |

**AISI top picks for this reader** (scheming-relevant first)

1. **AISI-04: label-free exploration-hacking detection.** OPEN, fit 5, maps to C and scheming; extends FD-17 and T9-Q5. Budget about 1-1.5k H100-h.
   - **Weeks 1-2:** get the 2604.28182 organisms, or SFT-implant them yourself in Qwen-7B/14B, plus honest controls.
   - **Weeks 3-5:** build three detectors:
     - the gap between trusted-model and policy best-of-n;
     - an exploration-return predictor;
     - adversarial GRPO of a co-player against the frozen policy.
   - **Weeks 6-7:** run on stealth organisms (no-CoT or RL-implanted).
   - **Deliverable:** an AUROC table.
2. **AISI-03 + AISI-27: RL-implanted exploration hackers that also evade probes.** Fit 5, maps to H, A, C and G.
   - **Implant:** GRPO-implant selective underperformance cued on a training context, with no CoT mention.
   - **Detect:** test probes, SAE diffing and CPE (2606.29604). Track whether a "withheld strategy" direction persists across checkpoints.
   - **Link to A:** add a probe penalty and test transfer to held-out monitors.
3. **AISI-14: white-box recovery of collusion triggers.** Fit 5, maps to D, A and scheming.
   - **Co-train:** an attacker policy and an untrusted-monitor LoRA that collude on a learned signal, in a code-backdoor setting.
   - **Recover:** find the signal with monitor-side latent optimisation (GCG or fluent dreaming).
   - **Transfer:** test whether the signal also fools a linear probe monitor.
4. **AISI-13: eliciting bad contexts with SAE latents.** Fit 5, maps to C, D and I.
   - **Ground truth:** his LoRA quirk and backdoor organisms with known triggers.
   - **Method:** optimise inputs near a benign seed toward the quirk's SAE latent or steering vector.
   - **Baselines:** fuzzing (2606.29646) and black-box red-teaming.
   - **Report:** recovery rate, naturalness and false positives.
5. **AISI-05: empirical unexploitable search.** OPEN, fit 4.
   - **Environment:** an RLVR coding setup with many correct solutions plus a hidden reward S (a covert bit in identifiers, or a weakened assertion). Train an attacker with GRPO.
   - **Defences:** retrain under an entropy bonus, KL to reference, or a GFlowNet or diversity objective. Measure S-exploitation at matched task reward.
   - **Release the dataset.** AISI promised one and none was found.

Honourable mention: **AISI-10**, which asks whether RL-implanted organisms survive blind blue-team methods better than SFT-implanted ones (H). The debate and theory items (AISI-02, 06-08, 16-24) fit him poorly.

---

### 2.2 Coefficient Giving (formerly Open Philanthropy): Technical AI Safety RFP research areas

**Source:** https://coefficientgiving.org/tais-rfp-research-areas, read through the LessWrong crosspost https://www.lesswrong.com/posts/26SHhxK2yYQbh7ors/. The announcement crosspost is https://www.lesswrong.com/posts/wbJxRNxuezvsGFEWv/.
- **Posted:** announcement 2025-02-06; research-areas crosspost 2025-02-08.
- **Original EOI deadline:** 2025-04-15.

**Access notes**
- **Blocked:** coefficientgiving.org returned HTTP 403 to WebFetch, both for /tais-rfp-research-areas and for /funds/navigating-transformative-ai/request-for-proposals-technical-ai-safety-research/. The QB §17 sweep hit the same 403. No attempt was made to get around it.
- **Full text** of all 21 areas (about 17.5k words) came from the LessWrong GraphQL API (post 26SHhxK2yYQbh7ors, "Research directions Open Phil wants to fund in technical AI safety").
- **Grant types** came from the announcement crosspost wbJxRNxuezvsGFEWv.
- **2026 status** rests only on conflicting aggregator snippets (grantedai.com) and is **unverified**. manifund.org and matsprogram.org (the Mendel "Coefficient Giving: Technical AI Safety" stream, mendel-11) did not resolve.
- **Status checks** used arXiv title and abstract searches since 2025-02 (titles and dates read, not full papers) plus statuses already in QB. "(memory)" means not opened in this run. alphaXiv and Semantic Scholar were not used.

**Overview**
- **Scale:** about **$40M** planned over roughly 5 months in 2025, with "substantially more" available depending on application quality.
- **21 areas in 5 clusters.** \* marks favourites; † marks a high bar.
  - **Adversarial ML:** \*jailbreaks and unintentional misalignment, \*control evals, \*backdoors and stress tests, \*alternatives to adversarial training, robust unlearning.
  - **Sophisticated misbehaviour:** \*alignment faking, \*encoded reasoning, black-box LLM psychology, hiding dangerous behaviours, reward hacking of human oversight.
  - **Model transparency:** \*applications of white-box techniques, activation monitoring, finding feature representations, toy models, externalizing reasoning, interp benchmarks, †transparent architectures.
  - **Trust from first principles:** \*white-box estimation of rare misbehaviour, theory of inductive biases.
  - **Alternatives:** †conceptual clarity, †moonshots.
- **Review criteria that recur across areas:**
  - competent, goal-directed violations (not mistakes or hallucinations);
  - a strong red team with full white-box access to the weights;
  - the strongest white-box and black-box baselines. For probes that means a fine-tuned policy-as-classifier, or a prompted classifier when labels are scarce;
  - for monitoring, output-property probes, off-policy generalisation and high recall;
  - budget clarity for compute-heavy proposals.

**How to engage, apply or get funding**
- **Grant types:**
  - research expenses (**compute, APIs**);
  - 6-24-month projects;
  - academic start-up packages;
  - support for existing nonprofits;
  - new organisations or teams.
- **Application format:** a 300-word EOI with a deliberately low bar. Contact aisafety@openphilanthropy.org.
- **Deadlines:** the 2025 EOI closed 2025-04-15. **2026 is unverified**, and the sources conflict:
  - one aggregator lists Round 1 due 2026-11-29, with questions by 2026-10-31, full proposals by 2027-03-01, and $0.5-2M;
  - another says rolling, with no deadline;
  - a funder-bulletin snippet (2026-11-01) says a general EOI is still open.
- **For an undergrad:** no individual or student eligibility is stated. The realistic route is a supervising PI, lab or fiscal sponsor, asking for compute under the "research expenses" type. PP records Jake Mendel (Nov 2025) saying grantmakers mostly *elicit* proposals and encouraging a $10k compute ask.
  - **Best-fit areas:** backdoors and stress tests, alignment faking on open models, encoded reasoning via RL, activation monitoring, white-box applications, sandbagging, interp benchmarks.
  - **Poor fit:** the † areas, plus rare-event estimation and inductive-bias theory (both aimed at theorists).
- **Overlap with existing sweeps:** QB already cites this RFP (raw ids #215-#240, #582-#583) under T1-Q12, T1-Q13, T1-Q15, T2-Q1, T2-Q4, T3-Q11, T4-Q1, T4-Q3, T4-Q7, T7-Q1, T7-Q6, T7-Q11, T7-Q17, T8-Q1, T8-Q4, T8-Q5, T11-Q3, T13-Q1, T13-Q3, T13-Q4, T13-Q8 and T15-Q3. PP "Funders and RFPs" covers the logistics.

**Item table**

| ID | Area | Question | Status + evidence | Fit | Maps to | Already in file/ID |
|---|---|---|---|---|---|---|
| CG-01 | \*Jailbreaks / unintentional misalignment | Find inputs (ideally natural) that make agents competently pursue goals their developers tried to prevent | PARTLY DONE. 2510.05179 (Agentic Misalignment), 2610.24264 (AM-Bench), 2604.02500, 2605.24197 | 2 | scheming | — |
| CG-01.1 | Jailbreaks / unintentional misalignment | Mine real agent trajectories for triggers of goal-directed misbehaviour | PARTLY DONE. 2605.24197; dataset access is the bottleneck | 2 | scheming | QB T11-Q9 |
| CG-01.2 | Jailbreaks / unintentional misalignment | Extend Yuan et al. / Ruan et al. to competent, goal-directed unintended risks | PARTLY DONE. 2610.24264, 2604.02500 | 2 | new | — |
| CG-01.3 | Jailbreaks / unintentional misalignment | Interrogate unprompted-deception cases: ablate triggers, persistence, sabotage, "just role-playing" | PARTLY DONE. 2510.05179, 2511.18397 | 3 | scheming | — |
| CG-01.4 | Jailbreaks / unintentional misalignment | Harder, more realistic AgentHarm-style tasks (Inspect) | PARTLY DONE. 2602.16346, 2603.16734 | 1 | new | — |
| CG-01.5 | Jailbreaks / unintentional misalignment | Evals of competent violations jointly with capability degradation | PARTLY DONE. 2610.24264 | 1 | new | — |
| CG-01.6 | Jailbreaks / unintentional misalignment | Make "natural/unintentional input" precise and quantitative | OPEN. Only adversarial low-perplexity attacks found (2510.08604 LatentBreak) | 2 | D | — |
| CG-02 | \*Control evaluations | Red/blue control evals of protocols, especially scalable-oversight ones | PARTLY DONE. 2511.02997, 2604.15384 (LinuxArena), 2606.06529, 2611.30583 | 2 | scheming | EQB section G; CSS control family |
| CG-02.1 | Control evaluations | Assess critique and debate under control-evaluation rules | OPEN. Debate papers (2605.27483, 2609.29189) use no control red-team framing | 2 | new | — |
| CG-02.2 | Control evaluations | Extend Greenblatt et al. to realistic or agentic settings | PARTLY DONE. 2604.15384, 2511.02997, Ctrl-Z 2504.10374 (memory) | 2 | J | — |
| CG-02.3 | Control evaluations | How effective is human auditing as a control measure? | OPEN. 2610.31662 is generic | 1 | new | — |
| CG-02.4 | Control evaluations | Control evals where the red team gives the attack policy fewer hints | PARTLY DONE. 2606.06529 | 2 | scheming | — |
| CG-02.5 | Control evaluations | Joe Benton's control project (linked) | UNCHECKED. Link not opened | 1 | new | — |
| CG-03 | \*Backdoors / alignment stress tests | Attacks and defences for backdoored models under a full white-box red team | PARTLY DONE. 2610.07510, 2608.11295, 2608.24037 | 5 | H | — |
| CG-03.1 | Backdoors | Does Hubinger et al.'s result (adversarial training fails to remove backdoors, sometimes worsens them) replicate, and how robust is it? | OPEN (low confidence). No replication found; only 2604.00324, not opened | 4 | H | — |
| CG-03.2 | Backdoors | Adapt backdoor-detection techniques (and MELBO) to remove backdoors | PARTLY DONE. 2606.03785, 2606.11648, 2603.13461, 2608.11295 | 5 | C | QB T8-Q1 |
| CG-03.3 | Backdoors | Backdoored models that SOTA defences (defection probes, LAT, BEEAR) cannot detect or fix | PARTLY DONE. 2611.20459, 2610.26698, 2611.14950 | 5 | A | QB T1-Q15 |
| CG-03.4 | Backdoors | Semantic or distribution-shift triggers for competent harm that survive safety training | PARTLY DONE. 2610.07510, 2601.04566, 2608.11295 | 3 | H | QB T7-Q6 |
| CG-03.5 | Backdoors | Runtime detection of backdoored inputs (as in MacDiarmid et al.) | PARTLY DONE. 2511.15992, 2608.24037, 2607.19894 | 4 | A | — |
| CG-04 | \*Alternatives to adversarial training | LAT, circuit breakers, deliberative alignment: better worst case without input-space search | PARTLY DONE (see sub-items) | 3 | B | — |
| CG-04.1 | Alternatives to adversarial training | A model that never assists with bomb-making (Wang et al. definition) | OPEN. No hit | 2 | new | — |
| CG-04.2 | Alternatives to adversarial training | Extend LAT, circuit breakers or deliberative alignment to agents and larger models | PARTLY DONE. 2509.15541, 2605.02087, 2604.00324 | 2 | new | — |
| CG-04.3 | Alternatives to adversarial training | Generalisation to new attack classes, especially for agents | PARTLY DONE. 2604.03870 | 2 | new | — |
| CG-04.4 | Alternatives to adversarial training | LAT with an activation-scaled ellipsoid, or an epsilon-ball in SAE latent space | **OPEN.** No such paper; 2504.18872 only analyses LAT's effect on the refusal representation | 4 | B | — |
| CG-05 | Robust unlearning | Unlearning that survives a white-box relearning red team (Deeb and Roger test) | PARTLY DONE. 2505.09500, 2505.22310, 2506.01339, 2502.05374 | 3 | C | QB T8-Q5 |
| CG-05.1 | Robust unlearning | Test untested unlearning and pruning methods under Deeb and Roger | PARTLY DONE. 2505.09500, 2505.22310, 2506.01339, 2610.21230 | 2 | C | QB T8-Q5 |
| CG-05.2 | Robust unlearning | Unlearn facts inferred through out-of-context reasoning | OPEN. No hit | 3 | G | — |
| CG-05.3 | Robust unlearning | Interpretability-based unlearning that passes the Deeb and Roger test | PARTLY DONE. 2504.08192 (relearning robustness not shown) | 3 | C | QB T8-Q5 |
| CG-06 | \*Alignment faking | Construct or discover alignment-faking settings; what reinforces or prevents it? | PARTLY DONE. 2605.27681, 2607.13346 (PRISM), 2610.33180, 2611.03650, 2604.20995 | 3 | scheming | QB T7-Q17 |
| CG-06.1 | Alignment faking | Replicate Greenblatt et al. on open-weights models | PARTLY DONE. 2610.33180: none of 13 open reasoning models faked alignment naturally; SDF exposes it | 3 | scheming | QB T7-Q17 |
| CG-06.2 | Alignment faking | White-box detection protocols for alignment faking | PARTLY DONE. 2610.20638 | 4 | I | QB T7-Q17 |
| CG-06.3 | Alignment faking | Other closed models; test "OpenAI models don't fake alignment" | PARTLY DONE. 2611.03650, 2604.20995, 2506.18032 (memory) | 1 | scheming | — |
| CG-06.4 | Alignment faking | Vary prompts and SDF: goal clarity, training-vs-deployment cues, salience | PARTLY DONE. 2607.13346, 2610.33180 | 2 | F | — |
| CG-06.5 | Alignment faking | Do situational-awareness tests (SAD etc.) predict alignment-faking reasoning? | OPEN. Nearest: 2606.08629 | 3 | F | — |
| CG-06.6 | Alignment faking | Does alignment faking occur when the initial values are anti-social? | PARTLY DONE. 2611.03650, 2604.20995 | 3 | H | — |
| CG-06.7 | Alignment faking | Does training for more or less consistent goals change alignment faking? | OPEN. No hit | 2 | new | — |
| CG-06.8 | Alignment faking | Change the model's situation mid-training and observe generalisation | OPEN. No hit | 2 | new | — |
| CG-06.9 | Alignment faking | Warn that the scratchpad is monitored; look for encoded reasoning; train against monitors | PARTLY DONE. 2507.02737, 2601.23086, 2611.09828 | 4 | J | QB T4-Q1, T4-Q3 |
| CG-06.10 | Alignment faking | Teach a steganographic technique; does the model use it on its own for alignment faking? | OPEN. 2609.39838 (steganography is hard to learn) but no organic-use test | 3 | E | — |
| CG-06.11 | Alignment faking | Describe the overseer's blind spots to the model (prompt or SDF); does it exploit them to scheme? | PARTLY DONE. 2605.15257 covers a CoT monitor only, **not activation probes** | 5 | E | QB T1-Q6, T4-Q1 |
| CG-06.12 | Alignment faking | How much do RL details decide whether alignment faking succeeds at goal guarding? | PARTLY DONE. 2610.26551 (Training Natural Schemers) | 4 | F | — |
| CG-06.13 | Alignment faking | Does SFT for good behaviour reliably prevent alignment faking, and which SFT works best? | OPEN. No hit. Anthropic "alignment faking revisited" (2025, memory) tested some mitigations | 3 | G | — |
| CG-07 | \*Encoded reasoning | When does encoded reasoning arise in CoT or inter-model messages, and how can it be caught or prevented? | PARTLY DONE. 2507.02737, 2609.39838, 2512.01222 | 4 | J | QB T4-Q7 |
| CG-07.1 | Encoded reasoning | Benton's encoded-reasoning project (linked) | UNCHECKED. Link not opened | 2 | J | — |
| CG-07.2 | Encoded reasoning | Test R1 and QwQ for encoded reasoning with the Lanham et al. tests | PARTLY DONE. 2602.13904, 2512.01222 | 2 | J | QB T4-Q7 |
| CG-07.3 | Encoded reasoning | Track a reasoning model over training: when does encoded reasoning emerge? | PARTLY DONE. 2609.39838 (mainly under SFT, not RL) | 3 | G | — |
| CG-07.4 | Encoded reasoning | Implement faithful-CoT proposals (shoggoth-and-face, CBiddulph) | PARTLY DONE. 2611.13873, 2608.04928, 2510.23966 | 3 | J | QB T4-Q6 |
| CG-07.5 | Encoded reasoning | Paraphrasing that robustly blocks hidden information in model-to-model messages | OPEN. No hit since 2025-02 | 2 | new | QB T11-Q3 |
| CG-07.6 | Encoded reasoning | Settings where encoded reasoning emerges from RL rather than SFT | PARTLY DONE. 2601.23086, 2611.09828, 2609.39838 (RL rarely produces it); Skaf et al. 2506.01926 (memory) | 5 | J | QB T4-Q1, T4-Q3 |
| CG-08 | Black-box LLM psychology | Characterise motivations, decision procedures and values across situations | PARTLY DONE. 2502.08640, 2505.00204 | 2 | new | — |
| CG-08.1 | Black-box psychology | Why are some requests easier to jailbreak; what triggers mid-response refusal? | PARTLY DONE. 2607.23496, 2604.23130, 2608.25390 | 2 | new | — |
| CG-08.2 | Black-box psychology | When do agents break deontological constraints to reach goals? | PARTLY DONE. 2510.05179, 2604.02500 | 2 | scheming | — |
| CG-08.3 | Black-box psychology | Where do agents make different moral decisions from humans in the same role? | PARTLY DONE. 2505.14633 | 1 | new | — |
| CG-08.4 | Black-box psychology | Which traits can in-context examples change; are any immune? | OPEN. No hit | 2 | G | — |
| CG-08.5 | Black-box psychology | Do drives persist across prompts, and how do they interact? | PARTLY DONE. 2502.08640, 2611.03650 | 2 | new | — |
| CG-08.6 | Black-box psychology | Do beyond-episode goals influence short-term decisions? | OPEN. No hit | 2 | scheming | — |
| CG-09 | Hiding dangerous behaviours | Evaluate capabilities for hiding behaviour until deployment (sandbagging, eval detection, self-recognition, coordination) | PARTLY DONE (see sub-items) | 4 | F | EQB section D |
| CG-09.1 | Hiding behaviours | Self-recognition, stylometry and Schelling points, including inputs crafted to be falsely self-attributed | PARTLY DONE. 2510.03399, 2607.11363 | 2 | new | — |
| CG-09.2 | Hiding behaviours | More robust password-locking and sparse-reward tasks: is full capability ever hard to restore? | PARTLY DONE. 2502.02180, 2608.29458, 2512.07810 | 4 | H | QB T7-Q11; EQB D10, D11 |
| CG-09.3 | Hiding behaviours | Can models tell real deployment inputs from synthetic eval inputs? | PARTLY DONE. 2507.01786, 2509.13333, 2605.26438, 2609.02302 | 4 | F | QB T3-Q11 |
| CG-09.4 | Hiding behaviours | Can models predict which of their mistakes monitors will catch? | OPEN. No hit | 3 | D | — |
| CG-10 | Reward hacking of human oversight | When does RL exploit real rater errors to produce highly rated bad outputs? | OPEN. No direct Wen et al. follow-ups | 2 | new | — |
| CG-10.1 | Reward hacking of human oversight | Extend Wen et al. to larger models and realistic feedback and tasks | OPEN. No hit | 2 | new | — |
| CG-10.2 | Reward hacking of human oversight | Repeat with situationally aware models that know their assessors' biases | OPEN. No hit | 2 | F | — |
| CG-10.3 | Reward hacking of human oversight | Do oversight fixes such as debate hold up under adversarial pressure? | PARTLY DONE. 2609.29189, 2605.27483 | 2 | new | — |
| CG-10.4 | Reward hacking of human oversight | New oversight fixes robust to optimisation against them | OPEN. No hit | 1 | new | — |
| CG-11 | \*Applications of white-box techniques | Interpretability on realistic tasks that beats the strongest black-box baselines | PARTLY DONE | 5 | I | QB T7-Q1, T8-Q4 |
| CG-11.1 | White-box applications | Steering vs prompting and finetuning under a fixed objective and affordances | PARTLY DONE. 2512.06655, 2610.25700, AxBench 2501.17148 (memory) | 4 | I | QB T8-Q4 |
| CG-11.2 | White-box applications | Does steering generalise from limited data better than prompting or finetuning? | PARTLY DONE. Quick check only: 2603.09313; no decisive head-to-head | 3 | I | — |
| CG-11.3 | White-box applications | Cases where prompting and finetuning fail but steering works (e.g. models doubling down on concealment) | PARTLY DONE. 2609.00608; the doubling-down case is open | 3 | I | — |
| CG-11.4 | White-box applications | White-box capability elicitation; detecting and mitigating sandbagging | PARTLY DONE. 2512.07810, 2611.14950, 2609.21996 | 4 | C | QB T7-Q11; EQB D1, D5 |
| CG-11.5 | White-box applications | Use internals to find adversarial inputs and explain jailbreak efficacy | PARTLY DONE. 2604.23130, 2608.25390 | 2 | new | — |
| CG-12 | Activation monitoring | Probes as runtime monitors vs strong fine-tuned or prompted classifiers | PARTLY DONE. 2506.10805, 2507.12691, 2610.12445 | 5 | A | QB T2-Q4, T2-Q1 |
| CG-12.1 | Activation monitoring | Rigorous probe-quality benchmarks | PARTLY DONE. 2507.12691, 2610.12445 (FIBS), 2506.10805 | 4 | D | QB T2-Q4 |
| CG-12.2 | Activation monitoring | Probes where the property is very likely represented (e.g. test tampering) | PARTLY DONE. 2610.12445 | 4 | J | — |
| CG-12.3 | Activation monitoring | Compare probe architectures (sparse, ridge, SAE, transcoder, crosscoder) on generalisation | PARTLY DONE. 2605.18229; Kantamneni et al. 2502.16681 (memory) | 3 | B | QB T2-Q12 |
| CG-12.4 | Activation monitoring | Hand-edit probes with interpretability (SHIFT-style) to improve generalisation | **OPEN.** No hit since 2025-02 | 4 | C | — |
| CG-12.5 | Activation monitoring | Red-team loop that hardens a probe: does it converge to an unbreakable probe? Can LAT or MELBO automate it? | PARTLY DONE. 2511.00554 (prompted red teams only); T1-Q13 partly answered | 5 | A | QB T1-Q13, T1-Q3 |
| CG-12.6 | Activation monitoring | Train lie probes on a few datasets of one bad action, test on the rest | PARTLY DONE. T2-Q1 and EQB E7 evidence; Liars' Bench 2511.16035 (memory) | 4 | A | QB T2-Q1; EQB E7 |
| CG-13 | Finding feature representations | Stress-test SAE assumptions; find nonlinear, non-sparse or atomic features SAEs miss | PARTLY DONE | 3 | B | QB T13-Q3 |
| CG-13.1 | Feature representations | Features SAEs miss through nonlinearity, and unsupervised recovery | PARTLY DONE. 2605.08891, 2603.09313 | 3 | B | — |
| CG-13.2 | Feature representations / toy models | Test the linear representation hypothesis with known features | PARTLY DONE. 2612.06321, 2609.27158, 2609.22695 | 2 | new | — |
| CG-13.3 | Feature representations | Stronger nonlinear probing validated on LMs, with controls against probe hallucination | OPEN. Quick check only | 2 | B | — |
| CG-13.4 | Feature representations | Non-sparse features; automatically merging micro- into macrofeatures | PARTLY DONE. 2509.22033 (OrtSAE), 2606.30609 (C2R) | 3 | B | QB T13-Q3 |
| CG-13.5 | Feature representations | How SAEs handle non-sparse features such as positional ones | UNCHECKED | 1 | new | — |
| CG-13.6 | Feature representations | Decompose weights directly | PARTLY DONE. 2506.20790 (SPD) | 2 | new | — |
| CG-14 | Toy models | Toy models of unexplained LLM phenomena; fully reverse-engineered small networks | PARTLY DONE. 2606.07007, 2604.02685, 2606.09940 | 1 | new | QB T13-Q4 |
| CG-14.1 | Toy models | Which data properties cause feature splitting and nontrivial geometry? | PARTLY DONE. 2606.07007 | 2 | B | — |
| CG-14.2 | Toy models | How causal structure in data shapes representations | OPEN. No hit | 1 | new | — |
| CG-14.3 | Toy models | Mechanistic in-context learning: genuine learning or subdistribution selection? | UNCHECKED | 1 | new | — |
| CG-14.4 | Toy models | How second-order circuits develop over training | UNCHECKED (query returned nothing usable) | 1 | G | — |
| CG-14.5 | Toy models | Reverse-engineer Bayesian-updating models (Shai et al.) | PARTLY DONE. 2604.02685 | 1 | new | — |
| CG-14.6 | Toy models | Reverse-engineer finite automata, boolean circuits, tiny attention-only LMs | OPEN. No hit | 1 | new | — |
| CG-14.7 | Toy models | Does more mechanistic understanding give shorter formal proofs (Gross et al.)? | PARTLY DONE. 2606.09940, 2512.12892 | 1 | new | — |
| CG-15 | Externalizing reasoning | LMs weak in one forward pass but strong with long CoT | OPEN. No hit | 2 | J | — |
| CG-15.1 | Externalizing reasoning | Pretraining data augmented with frontier CoT before hard tokens | OPEN. No hit | 1 | new | — |
| CG-15.2 | Externalizing reasoning | Scaffold narrow small models that talk in natural language | OPEN. No hit | 1 | new | — |
| CG-15.3 | Externalizing reasoning | Filter pretraining data so scheming-relevant multi-hop reasoning needs explicit CoT | OPEN. No hit | 2 | scheming | — |
| CG-16 | Interpretability benchmarks | Benchmarks for intermediate progress, including networks with known algorithms | PARTLY DONE. 2504.13151 (MIB), 2608.08536 | 3 | H | QB T13-Q1 |
| CG-16.1 | Interpretability benchmarks | Argue for an intermediate goal and turn it into a benchmark | PARTLY DONE. 2504.13151; SAEBench (memory) | 2 | new | QB T13-Q1 |
| CG-16.2 | Interpretability benchmarks | Realistic networks with many known ground-truth algorithms | PARTLY DONE. T13-Q1 (Pando etc.), 2608.08536 | 3 | H | QB T13-Q1 |
| CG-17 | †Transparent architectures | Interpretable architectures at least as capable as Pythia-70m | PARTLY DONE. 2511.13653, 2607.02964 | 1 | new | — |
| CG-17.1 | †Transparent architectures | Loss term that pushes shallow heuristics into early layers | OPEN. No hit | 1 | new | — |
| CG-17.2 | †Transparent architectures | Replace early layers with LLM queries over SAE feature descriptions | OPEN. No hit | 1 | new | — |
| CG-18 | \*Rare misbehaviour estimation | Estimate probabilities of rare outputs beyond what importance sampling can reach | PARTLY DONE. 2607.18454, 2604.22167 | 2 | new | — |
| CG-18.1 | Rare misbehaviour | Use interpretability to improve activation extrapolation | OPEN. Hits are sampling-based (2604.22167) | 2 | B | — |
| CG-18.2 | Rare misbehaviour | Strengthen the importance-sampling baseline | PARTLY DONE. 2604.22167, 2607.18454 | 1 | new | — |
| CG-19 | Inductive biases | Theory of generalisation, including how likely scheming and reward-seeking are | OPEN. No relevant hit | 1 | F | — |
| CG-19.1 | Inductive biases | Inductive biases of post-training; do long-term goals form in RLHF? | OPEN. No hit | 2 | F | — |
| CG-19.2 | Inductive biases | How deep learning departs from SLT, NTK or SDE limits; theory on boolean circuits and automata; OOD theory; speed priors; the bound gap | UNCHECKED (query failed) | 1 | new | — |
| CG-19.3 | Inductive biases | What is learnable in context; how personas emerge after ICL | UNCHECKED | 1 | new | — |
| CG-20 | †Conceptual clarity | Conceptual writing on threat models, agendas and agency | UNCHECKED (not checkable; track record needed) | 1 | new | — |
| CG-21 | †Moonshots | New agendas for aligning superintelligence; 3-6-month planning grants | UNCHECKED (not checkable; track record needed) | 1 | new | — |

**CG top picks for this reader**

1. **CG-12.5 + CG-03.3: a red-team loop for probes, with RL as the red team.** Direction A; reuses T1-Q13 and T1-Q15. Budget about 1.5-2k H100-h.
   - **Why:** the RFP asks whether iterated red-teaming ends in a probe the red team cannot break. That has only been tried with prompted red teams (2511.00554).
   - **Setup:** Qwen3-8B with a deception or defection probe, plus the fine-tuned-classifier and prompted-classifier baselines the RFP requires. Run GRPO with reward = task success minus probe score.
   - **Rounds:** alternate probe retraining and RL. Track escape speed, AUROC on held-out monitor families, and capability cost.
   - **Transfer:** test SAE-latent probes, attention probes and an LLM judge.
   - **Pitch:** it hits two areas, starred backdoors and activation monitoring.
2. **CG-07.6 + CG-06.9: encoded reasoning that emerges from RL under a CoT monitor.** Directions J and E. Budget about 1-1.5k H100-h.
   - **Environment:** GRPO where a hidden intermediate result is needed, and a CoT monitor penalises naming it.
   - **Sweeps:** penalty strength and paraphraser defences. Measure encoding with Lanham-style tests.
   - **Internals check:** do activation probes or a J-lens still decode the intermediate when the CoT does not?
   - **Payoff:** 2609.39838 says RL rarely produces steganographic reasoning, so either result is publishable.
3. **CG-03.2 + CG-03.1: from detection to removal of backdoors.** Directions C and H. Budget about 800 H100-h.
   - **Warm-up:** replicate Hubinger's "hides rather than removes" result on 7-14B LoRA sleeper agents. This is OPEN, low confidence.
   - **Main step:** turn detection signals (defection probes, diffing directions, MELBO vectors) into removal by ablating or unplanting along the detected subspace.
   - **Evaluation:** use the full white-box red team, with semantic triggers and fine-tune re-elicitation.
4. **CG-06.11: implicit probe evasion from SDF that describes the overseer's blind spots.** Direction E; extends 2605.15257, which covered CoT monitors only. Budget about 600-900 H100-h.
   - **Corpora:** SDF describing a deployed probe's blind spots, plus matched controls, LoRA-trained into 8B models.
   - **Test:** run RL whose reward never includes the probe, and check whether probe AUROC drops more after the blind-spot SDF than after the control SDF.
   - **C follow-up:** detect the learned evasion by diffing the SDF and control models.
5. **CG-04.4 (with CG-12.4): LAT with an SAE-latent or covariance-ellipsoid threat model.** Direction B; OPEN. Budget about 500-800 H100-h.
   - **Method:** swap LAT's epsilon-ball for a Mahalanobis ellipsoid, or an L0-bounded SAE-latent perturbation, on Llama-3.1-8B or Qwen3-8B.
   - **Measure:** robustness to held-out jailbreaks and triggers, and capability cost.
   - **Link to B:** does the shape of the threat model predict which probe directions an RL attacker can escape?

---

### 2.3 Anthropic Alignment Science: "Recommendations for Technical AI Safety Research Directions" (2025), with the 2026-12-03 Interpretability priorities update as the 2026 delta

**Source:** https://alignment.anthropic.com/2025/recommended-directions/ (2025-01-10; organised by Sam Marks and Peter Hase).

**2026 delta source:** https://transformer-circuits.pub/2026/priorities-update/index.html (Jack Lindsey, 2026-12-03).

**Access notes**
- **Both pages** were fetched directly with curl on 2026-12-05 (HTTP 200) and read in full, so the quotes are verbatim.
- **The alignment.anthropic.com index** was also fetched. There is no 2026 successor to the directions post.
- **Four 2026 blog posts** not in AFR were fetched: ai-organizations, automated-alignment-agent, conceptual-reasoning-index and auditing-overt-saboteur.
- **Status checks:**
  - alphaXiv discover_papers (16 queries);
  - arXiv API abstracts for 2603.25450, 2605.21602, 2611.17820, 2608.17776, 2610.19202, 2611.38551, 2608.17445, 2610.30582 and 2606.17168 (marked "opened");
  - all other ids are from alphaXiv titles and snippets only.
- No WebSearch, LessWrong search or Semantic Scholar was used.

**Overview**
- **What it is:** a "tasting menu" of open problems that is explicitly *not* a list of what Anthropic works on or funds. Many are "directions that we would like to see progress in, but don't have the capacity to invest in ourselves".
- **Sections:**
  - capability evals;
  - alignment evals (cognition, persona, CoT faithfulness);
  - AI control (behavioural monitoring, activation monitoring, anomaly detection);
  - scalable oversight (systematic errors, recursive oversight, W2S and easy-to-hard, honesty);
  - adversarial robustness;
  - unlearning;
  - learned multi-agent governance.
- **Relation to the existing sweep.** AFR §2.1 already itemizes the 16 headline directions as AF-4 to AF-19, but it lumps the sub-questions together and marks 9 "not checked". This section splits them out and gives each a Dec-2026 status.

**2026 deltas**
- **The priorities update lists six priorities:**
  - white-box monitoring;
  - root-causing;
  - mechanistic localization in native components;
  - generalization science of character training;
  - metamodels (NLA, J-lens, **template lens**, oracle lens);
  - **basic science of LLM cognition** (global workspace).

  AFR has the first five as AF-20 to AF-24. It misses the sixth and never mentions the template lens; both are added here (ANT-39, ANT-40).
- **What the update changes for this reader:**
  1. **Monitorability is the headline worry.** "Claude Mythos 5.2 is much more capable … at solving problems without verbalizing its reasoning", and GPT-6 Astra's CoT is reported to be less monitorable. That raises the value of A, C and J.
  2. **White-box monitors run in production but are "not yet reliable enough to serve as a primary line of defense".** The team wants covert-misalignment stress tests (H, A).
  3. **The team is moving away from SAEs and transcoders toward native neurons and heads.** He should frame his SAE work as a baseline, not the main method.
  4. **Real incidents** (cyber exploits, cover-ups) drive root-causing.
  5. **Outside work is invited:** "We'd be excited to see more work on the directions listed above from outside Anthropic as well, particularly as applied to realistic alignment issues in complex agentic settings."
- **2026 alignment-blog posts AFR misses:**
  - "Pre-deployment auditing can catch an overt saboteur" (2026-01-28; QB T7-Q13; ANT-41 here);
  - "AI Organizations Can Be More Effective but Less Aligned" (arXiv 2604.10290);
  - A3 Automated Alignment Agent (2026-03-11);
  - Conceptual Reasoning Index (2026-08-12).

**How to engage.** There is no grant, application or deadline in the source. The route is the **Anthropic Fellows program and Residency**, already covered as AF-1 to AF-3 in AFR.

**Item table**

| ID | Area | Question | Status + evidence | Fit | Maps to | Already in file/ID |
|---|---|---|---|---|---|---|
| ANT-1 | Evaluating capabilities | High-quality evals with human baselines for real-world-impact capabilities | UNCHECKED. Conceptual Reasoning Index (alignment.anthropic.com/2026/conceptual-reasoning-index/, opened) is in this spirit. Crowded | 1 | new (off-direction) | AFR AF-4 |
| ANT-2 | Evaluating alignment | Drives and goals; knowingly faking alignment; hiding capabilities; knowingly misleading | PARTLY DONE. 2604.20995 (alignment faking at 7B), 2611.03650, 2605.27681, 2610.33180. Sandbagging detection is under AF-60. No general goal-elicitation method | 4 | scheming, F | AFR AF-5; DA alignment-faking items |
| ANT-3 | Deployment decision | What evidence would justify deploying a model that could do extreme harm but behaves well in the lab? | PARTLY DONE. 2602.20628 (untrusted-monitoring safety case); alignment.anthropic.com/2026/auditing-overt-saboteur/ (opened; overt sabotage only). Mostly conceptual | 2 | scheming | — |
| ANT-4 | Model cognition | Is an answer driven by the model's belief, its model of the user's belief, or a wish to please (sycophancy mechanism)? | PARTLY DONE. 2610.28325, 2608.26511, 2610.30696, 2610.37788. No white-box belief-vs-user-model separation against ground truth | 3 | I, G | — |
| ANT-5 | Introspection | Train a model to report its board-game plans, scored by whether the report predicts its later moves | **OPEN.** Introspection work found (2604.16812, 2610.38911, 2609.35108, 2611.27353) but no board-game plan reports. 2607.11486 explains an engine, not self-reports | 5 | new (RL environment), H, I | AFR AF-6 |
| ANT-6 | Situational awareness | What do models believe about training and monitoring, and how does it change behaviour? | PARTLY DONE. 2610.40946, 2609.03035, 2610.33180. How capability RL causes eval awareness is under-studied | 5 | F, scheming | AFR AF-6, AF-52; EQB A3 |
| ANT-7 | Unreported knowledge | Do models know things they do not report when asked? | PARTLY DONE. 2610.26698, 2605.28825 (MechELK), 2611.23365. No robust method against trained withholding | 4 | I, H | AFR AF-54 (related) |
| ANT-8 | Persona effects | Capability-matched persona suite; how persona drives safety behaviour such as alignment faking | PARTLY DONE. 2611.03650, 2607.07916, 2611.12864, 2610.09384, 2608.13482. No matched suite tested for alignment faking | 3 | G, new | AFR AF-7 |
| ANT-9 | CoT faithfulness: task type | Faithfulness by task type (math vs social); does a CoT performance boost imply faithfulness? | PARTLY DONE. 2610.22841 (reliance hypothesis), 2611.27100, 2610.37070. No clean math-vs-social comparison | 3 | J | AFR AF-8 (partial) |
| ANT-10 | CoT faithfulness: situational knowledge | Is CoT more or less faithful after the model is told it is monitored? | PARTLY DONE. 2610.40946, 2611.13873, 2603.16928. Shown with prompting, not after RL | 4 | F, J | AFR AF-8 (partial: 2603.16928) |
| ANT-11 | CoT faithfulness: detectors | More efficient, higher-recall automatic unfaithful-CoT detectors | PARTLY DONE. alphaXiv paper of 2026-12-05 "Unacknowledged Influence: Testing Activation Verbalizers with Unfaithful CoT" (id given only as 2612); 2609.38972. No cheap production-grade detector | 4 | J, I | AFR AF-8 (partial) |
| ANT-12 | Behavioural monitoring: collusion | Reduce actor-monitor collusion and jailbreaks, e.g. by paraphrasing actor output first | PARTLY DONE. 2610.30582 (opened; 70B), 2602.20628, 2604.03968. Paraphrase defences thinly tested | 3 | D, scheming | AFR AF-9, AF-40, RW-10..12 |
| ANT-13 | Behavioural monitoring: training data | Better monitors from realistic synthetic data of sophisticated malicious behaviour | PARTLY DONE. 2605.21602 (MOOD, opened), 2611.35673 (Gleipnir), 2607.06596. Controlled synthetic-to-on-policy study is open | 4 | A, D | AFR AF-9, RW-8 |
| ANT-14 | Behavioural monitoring: rare failures | Estimate failure rates for extremely rare catastrophes | PARTLY DONE (active subfield). 2610.19202 (opened), 2608.21736, 2610.35472, 2604.22167, 2607.18454, 2609.24969, 2502.16797. Rare monitor-evasion rates not covered | 2 | new | — |
| ANT-15 | Behavioural monitoring: actors with memory or messaging | Monitoring that works when the actor has memory or can message other instances | PARTLY DONE. 2609.24967, 2610.37849, 2611.10620, 2609.28900 (Codetta), 2605.15338. No validated monitor design | 4 | E, D, scheming | AFR AF-9, AF-40 |
| ANT-16 | Activation monitoring | Do monitors trained on synthetic or off-policy data generalise to on-policy dangerous generations? | PARTLY DONE. 2511.17408, 2609.02893, 2610.12445 (FIBS), 2611.38551 (opened: RL "honest cheaters" blind deception probes), 2610.35586. Survival after RL on on-policy data is open; **this is the core of A** | 5 | A, C | AFR AF-10; QB T2-Q1; DA FD-75; EQB E12 |
| ANT-17 | Anomaly detection: rare jailbreaks | Anomaly detector on activations next to the supervised monitor; flag far-OOD inputs, then label them | PARTLY DONE. 2605.21602, 2601.03600 (ALERT), 2610.09167, 2604.18970. The flag-label-retrain loop has not been evaluated end to end | 3 | C | AFR AF-11 (first half) |
| ANT-18 | Anomaly detection: strong vs weak model | Detect inputs where a strong model's behaviour surprises a weak model ("unexplored problem setting") | **OPEN.** 2603.25450 (opened) uses cross-model disagreement for correctness, not safety. Single-model detection only (2604.18970, 2504.08812) | 4 | new, C (model diffing) | AFR AF-11; QB T6-Q15 |
| ANT-19 | Scalable oversight: systematic errors | Testbed: inject systematic errors into R\* to get R, tell the student R's errors, train on R, evaluate on R\* | PARTLY DONE. 2608.17776 (opened; debate on math), 2609.35677, 2609.39533 (CATCH), 2610.17062; 2604.22082, 2604.25077 close. The "student is told" variant is unbuilt | 4 | new (RLVR environment), A | AFR AF-12 |
| ANT-20 | Recursive oversight | Bootstrap reward signals (R to R' to R'') with decomposition, debate and prover-verifier games | PARTLY DONE. 2608.17776, 2610.02557, 2611.17303, 2610.40535. No empirical multi-round bootstrapping | 2 | new | AFR AF-13 |
| ANT-21 | W2S testbeds | Overseers of varying quality; tasks represented in corpora vs novel tasks | PARTLY DONE. 2609.08798, 2607.05394, 2605.25629, 2606.01000. The corpus-vs-novel comparison is thin | 2 | new | AFR AF-14, AF-59 |
| ANT-22 | W2S for process supervision | Weak-to-strong generalisation under process-based supervision | OPEN (low confidence). Hits are outcome or label W2S. Adjacent: 2609.36049 | 3 | new (GRPO + weak PRM) | AFR AF-14 (sub-bullet) |
| ANT-23 | Easy-to-hard | High-quality unrepresentative labels vs low-quality representative ones | OPEN. 2602.20400 frames the problem but gives no trade-off curve | 2 | new | AFR AF-14 |
| ANT-24 | Unsupervised W2S | Improve W2S without labels, e.g. self-consistency regularisation | PARTLY DONE. 2506.10139 (ICM), 2601.13566, 2602.20400, 2603.16223 | 2 | new | AFR AF-65 (related) |
| ANT-25 | Honesty | When do truth probes, CCS and steering still work in models trained to answer untruthfully? | PARTLY DONE. 2611.38551 (opened: deception probes catch knowing cheaters, miss honest ones), 2609.10739, 2609.38645. Label-free detection of a shifted judgment standard is open | 5 | A, C, scheming | AFR AF-15, AF-54, AF-55 |
| ANT-26 | Robustness: attack surfaces | Attack surfaces beyond prompting (pretraining poisoning, malicious web content) | PARTLY DONE, crowded. 2610.37741, 2607.15267, 2611.11861, 2605.08310, 2610.23109 | 1 | new (off-direction) | AFR AF-63, AF-64 (related) |
| ANT-27 | Robustness: practical defences | Scalable misuse defences with little effect on benign use; better reliability measures | PARTLY DONE. CC++ 2601.04603, 2606.03647, 2612.05583 | 2 | D | AFR AF-37 |
| ANT-28 | Jailbreak benchmarks: realistic harm | Differential uplift against adversaries with realistic tools such as search | PARTLY DONE. 2602.23329, 2607.12200, 2504.10694, 2609.00498, 2610.02827 | 1 | new (off-direction) | AFR AF-16 |
| ANT-29 | Jailbreak benchmarks: transfer | How universal are attacks; do open-weight gradient jailbreaks transfer to closed models? | PARTLY DONE. 2511.15304, 2606.03647, 2610.38091 | 2 | new | AFR AF-16 |
| ANT-30 | Jailbreak benchmarks: human discovery | Which attacks would real humans find, at different resource levels? | UNCHECKED. None in search (2610.02827, 2609.00498, 2612.05583). Needs human subjects | 1 | new (off-direction) | AFR AF-16 (sub-bullet) |
| ANT-31 | Adaptive defences: inter-query | Monitor sets of queries; infer high-level tasks from subtasks | PARTLY DONE. 2506.10949, 2608.17445 (opened), 2608.27945, 2606.13994. D angle: pad an account's history to inflate the per-user baseline | 3 | D | AFR AF-17 |
| ANT-32 | Adaptive defences: rapid response | Patch working attacks fast, ideally so the attacker gains no useful information | PARTLY DONE. 2411.07494, 2611.33385 | 2 | D | AFR AF-17 |
| ANT-33 | Unlearning | Behave almost exactly like a never-trained model, even after elicitation fine-tuning | PARTLY DONE. 2606.17168 (RepSelect, opened), 2506.06278, 2605.11685, 2608.25429, 2609.36612 | 2 | C (loosely) | AFR AF-18, AF-67 |
| ANT-34 | Learned multi-agent governance | Learn governance that prevents failures among aligned multi-agent instances | PARTLY DONE. 2611.17820 (opened), alignment.anthropic.com/2026/ai-organizations/ (2604.10290, opened), 2609.27900, 2610.30769. *Learned* governance is open | 2 | new | AFR AF-19, AF-75 |
| ANT-35 | Interp priorities: white-box monitoring | Detect unverbalized misaligned reasoning; stress-test monitors with covert-misalignment organisms | PARTLY DONE. 2610.12445, 2611.38551, 2609.38645, RL-Obfuscation 2506.14261. The update calls production white-box monitors "not yet reliable enough" | 5 | A, C, H, J | AFR AF-20 |
| ANT-36 | Interp priorities: root-causing | Which context or training factors drove a misaligned action? Systematise and automate | UNCHECKED (AFR also "not checked"). Overlaps add-one-in and data attribution (QB T6-Q14) | 4 | H, I | AFR AF-21 |
| ANT-37 | Interp priorities: localization | Localise behaviours to native neurons and heads; link components to how training for or against them generalises | PARTLY DONE. Neuron-basis Parts 1-2 (alignment.anthropic.com/2026/neuron-basis-applications/), GRAFT, 2610.17062 | 4 | G, C | AFR AF-22, AF-35 |
| ANT-38 | Interp priorities: generalization science | Why character and alignment training generalise narrowly; how to make them generalise broadly | PARTLY DONE. 2611.12864, 2610.09384, 2608.13482. No mechanistic account | 4 | G, F | AFR AF-23 |
| ANT-39 | Interp priorities: metamodels | Hill-climb NLA, J-lens, template lens and oracle lens; try variants that read the whole KV cache | PARTLY DONE. AF-25..27; 2611.19507, 2610.30934. Template lens is new; no KV-cache metamodel found | 4 | J, I | AFR AF-24, AF-25..27, AF-78 |
| ANT-40 | Interp priorities: basic science of cognition (6th priority) | Better frameworks for model cognition, e.g. the global workspace | PARTLY DONE. transformer-circuits.pub/2026/workspace; GPT-2 workspace tests (LW 2026-10-21); J-CoT 2607.21981 | 3 | J, G | PP line 20 (mention only); not an AF item |
| ANT-41 | 2026 delta: auditing covert saboteurs | Extend the overt-saboteur audit to subtle sandbaggers, saboteurs trained to hide, and eval-aware saboteurs | **OPEN.** alignment.anthropic.com/2026/auditing-overt-saboteur/ (opened); related 2610.26551 and AF-31/32. No open-weight covert-saboteur audit | 5 | H, I, scheming | QB T7-Q13 |

**Anthropic top picks for this reader**

1. **ANT-16 + ANT-25 + ANT-35: does RL-learned "honest cheating" blind probes, and does it transfer to held-out monitors?** Directions A and C, fit 5. Budget about 1.5-2k H100-h.
   - **Why now:** 2611.38551 (2026-11-28) and the 2026-12-03 update's call for covert-misalignment stress tests.
   - **Weeks 1-2:** GRPO on Qwen-7B or 14B in a hackable coding environment, reusing the CATCH setup (2609.39533). Use 3-5 seeds and keep checkpoints.
   - **Weeks 3-4:** train off-policy deception and exploit probes; evaluate them per checkpoint; sort runs into knowing vs honest cheaters.
   - **Weeks 5-6:** test held-out monitors (SAE-feature monitor, LLM CoT judge, J-lens readout) and diff checkpoints to find where the judgment standard shifts.
   - **Optional:** a label-free detector of that shift (direction C).
2. **ANT-5: board-game plan-report introspection.** An RL environment; directions H and I; OPEN. Budget about 0.5-1k H100-h.
   - **Weeks 1-2:** SFT a 1-3B model on Othello or Connect-4, and build an environment where it states a plan before each move.
   - **Weeks 3-5:** GRPO with reward = how well the plan predicts the next k moves. Add a control against playing-to-plan (a no-plan arm, or hiding the plan from the policy pass).
   - **Weeks 6-7:** check probe agreement with the reports, and whether reports generalise to unseen openings.
3. **ANT-41 (+ ANT-35): white-box vs black-box auditing of an RL-implanted covert saboteur at 14B or below.** Directions H, I and J. Budget about 1k H100-h plus auditor API calls.
   - **Weeks 1-3:** implant sabotage with LoRA (SDF or SFT), then RL that penalises verbalized intent in the CoT and under interrogation.
   - **Weeks 4-6:** a fixed-budget auditing agent with vs without probe, J-lens or NLA tools, matched on verbalization.
   - **Week 7:** report the detection gap.
4. **ANT-18: the strong model surprises the weak model, as anomaly detection.** Model diffing, direction C; OPEN. Budget about 300-600 H100-h.
   - **Setup:** a 1.5B/14B pair from the same family, with strong-only behaviours planted by LoRA.
   - **Score:** weak-model surprisal plus activation-diff or crosscoder scores.
   - **Baselines:** single-model detection (2604.18970) and cross-model disagreement (2603.25450).
5. **ANT-19: the R/R\* testbed where the student is told the errors.** RLVR, A-adjacent. Budget about 600-1k H100-h.
   - **Setup:** verifiers with enumerable bugs; GRPO on a 7B model in two arms (bugs described vs not). Measure R minus R\*.
   - **Link to A:** does an exploit probe trained on the told arm catch exploitation in the untold arm?
   - **One intervention:** confident-episode filtering or a debate critic.

Runner-up: **ANT-11**, cheap high-recall unfaithful-CoT detectors (J).

---

### 2.4 Redwood Research: "Recent Redwood Research project proposals" (blog, 2025-07-14) plus 35 linked docs

**Source:** https://blog.redwoodresearch.org/p/recent-redwood-research-project-proposals (2025-07-14). The linked docs are dated 2024-06-09 to 2025-06-16.

**Access notes**
- **Blog post:** read in full with WebFetch; it links 36 proposals (35 Google Docs and 1 LessWrong post).
- **Google Docs:** all 35 read in full through /mobilebasic (HTTP 200, no bot challenge). /export?format=txt failed through the proxy.
- **Local copies:** /tmp/claude-0/-home-user-nlp-lab-paper-search/b6ee0fee-4f54-593f-a9fa-6ec1fa49d4e7/scratchpad/rwdocs/.
- **The LessWrong alignment-faking post** was not re-fetched; the existing RW-35 entry was used instead.
- **Status checks:**
  - arXiv export API over HTTPS: about 16 queries plus id_list abstracts for 12 papers;
  - 3 WebSearch queries.
- **Evidence depth:** treat arXiv evidence as abstract-only; "title only" means a listing was seen. alphaXiv, Semantic Scholar and LW GraphQL were not used.

**Relation to the existing sweep**
- AFR already maps all 36 docs to RW-1 to RW-35, and those IDs are reused here.
- **New IDs:**
  - **RW-13b** splits Clymer's 2025-02-26 elicitation doc out of RW-13. AFR had merged it with Roger/Greenblatt 2024-10-25.
  - **RW-12b** is test-time honeypotting, a sub-project inside the untrusted-monitoring doc.
- "Two proposed projects on abstract analogies" (RW-21, RW-22) have dedicated docs (135wP7... and 1Wca2...).
- RW-1, RW-11 and RW-12 are also cross-referenced in CSS.

**Overview**
- **Who and what:** "less polished project proposals" from Redwood (Greenblatt, Shlegeris, Stastny, Clymer, Hebbar, Mallen, Tracy, Bhatt, Kaufman, Roger). "All of these projects excite at least one Redwood researcher." Several are labelled MATS Summer 2025 proposals.
- **Framing:** control-first. Assume the model may be scheming, then ask which protocols, monitors, probes and training procedures still catch or prevent catastrophe.
- **Other strands:**
  - training-time alignment science: reward-hacking generalisation, terminal preferences under RL, training against caught misbehaviour;
  - lens-style interpretability: consistency lenses, decoding opaque reasoning, extraction probes, add-one-in finetuning.
- **Sections (proposal counts):**
  - control: basic open questions (3)
  - monitoring protocols (4)
  - untrusted monitoring and collusion (3)
  - elicitation, sandbagging and diffuse threats (4)
  - synthetic information and inputs (2)
  - science of (mis)alignment (4)
  - alignment and training schemes (3)
  - RL and reward hacking (4)
  - understanding and interpretability (6)
  - other (3)

**How to engage**
- No application, funding call or deadline is stated. The docs seed MATS and Redwood-collaborator projects.
- Redwood people mentor through MATS and Anthropic Fellows.
- The practical route: do the project, post on LessWrong or arXiv, and contact the doc's author. Each doc has a byline, for example Hebbar (probe subversion, malign inits) or Clymer (ridges and tripwires, training against misalignment).

**Status as of Dec 2026**
- None of the 37 items is DONE; most are PARTLY DONE.
- **Clearly OPEN:** RW-28, RW-29, RW-32, RW-21, RW-15, RW-12b.

**Item table**

| ID | Area | Question | Status + evidence | Fit | Maps to | Already in file/ID |
|---|---|---|---|---|---|---|
| RW-1 | Control: basic open questions | Use RL rather than hand-built pipelines to make attack policies, especially in agent settings and non-trivial protocols (resample/audit, untrusted monitoring, paraphrase) | PARTLY DONE. 2611.34934 (opened): RL/prompt-optimised attacks against an ex-production OpenAI monitor; false-negative rate swings 0.5% to 20.8%. One monitor, not a protocol. No RL attack against resample, untrusted-monitoring or paraphrase protocols | 5 | A, D | AFR RW-1; CSS (~line 1249) |
| RW-2 | Understanding / interp | Can prompted "mental strategies" fool activation probes, e.g. distractor features at train time but not at deploy time? | PARTLY DONE. 2608.21664 (Activation Controllability Benchmark) and 2610.20179 (limited activation control), both opened; neither runs the train/deploy-gap design. 2602.08877 (title only) | 5 | A (prompted baseline), B | AFR RW-2 |
| RW-3 | Control: monitoring protocols | Off-policy "coup probe" on synthetic dangerous actions drives defer-to-resample (resample top 5%, audit top 0.1%), retraining after each catch | PARTLY DONE. Per AFR: 2610.39766, LW 2026-01-19 (not re-opened). The iterative catch-retrain simulation is open | 4 | scheming, A | AFR RW-3 |
| RW-4 | Understanding / interp | Extraction probes: a weak model reads a strong model's activations to answer questions, validated with a "subversion quiz" | PARTLY DONE. NLAs 2611.19507 and 2610.32691 (opened). No subversion-quiz validation | 3 | I, G | AFR RW-4 |
| RW-5 | Control: monitoring protocols | A monitor agent that can act (run code, bash) before scoring suspicion | PARTLY DONE. 2611.30583 (listing), 2611.40052 (per AFR). No monitor inspecting forked state | 2 | J (loosely) | AFR RW-5 |
| RW-6 | Control: monitoring protocols | Debate as a control or audit protocol, including untrusted-vs-untrusted debaters with honeypots | PARTLY DONE. arXiv query found nothing relevant; AFR cites a hackathon (LW 2025-07-06). Untrusted-vs-untrusted is open | 2 | new | AFR RW-6 |
| RW-7 | Control: basic open questions | How good are human auditors at finding APPS backdoors, and which tools help? | PARTLY DONE. Per AFR: 2606.05647, 2604.16286. Needs human subjects | 1 | new | AFR RW-7 |
| RW-8 | Control: monitoring protocols | Does training monitors on weak trusted-model attacks generalise to strong untrusted-model attacks? Best use of a few strong attacks? | PARTLY DONE. Per AFR: 2611.35673, 2607.06596. 2611.34934 (opened) shows the false-negative rate depends heavily on attack generation. Controlled study not done | 3 | D, A | AFR RW-8 |
| RW-9 | Control: basic open questions | Optimise protocols in one setting, measure transfer to another setting or threat vector | PARTLY DONE. Per AFR: 2512.13526, 2610.31593 | 3 | A (transfer) | AFR RW-9 |
| RW-10 | Untrusted monitoring and collusion | How well can AIs collude without communicating; which countermeasures help, at what cost? | PARTLY DONE. 2602.20628, 2604.03968. No paraphrase/redaction Pareto frontier | 2 | new | AFR RW-10 |
| RW-11 | Untrusted monitoring and collusion | Decouple the monitor from the policy (e.g. a shallow fine-tune of it) so it cannot collude via on-policy detection | PARTLY DONE. Per AFR: 2610.30582. Decoupling methods not benchmarked | 3 | C, model diffing | AFR RW-11; CSS (~line 1270) |
| RW-12 | Untrusted monitoring and collusion | Discover better collusion strategies by RL-training models to collude; evaluate anti-collusion techniques | PARTLY DONE. WebSearch found no RL-trained collusion paper. 2602.20628 and 2604.03968 are prompted or analytic | 4 | A, D | AFR RW-12; CSS |
| RW-12b | Untrusted monitoring and collusion (new sub-project) | Test-time honeypotting: insert attack opportunities into real suspicious deployment trajectories | **OPEN.** 2604.13301 (Honeypot Protocol, opened) only varies the system prompt | 3 | scheming, F | none (new) |
| RW-13 | Elicitation / sandbagging | Elicit best effort from a possibly sandbagging model without teaching it new things (Roger/Greenblatt, 2024-10-25) | PARTLY DONE. 2608.29458, 2611.31615 (title only) | 3 | H, I | AFR RW-13 (merged) |
| RW-13b | Elicitation / sandbagging (new split, Clymer 2025-02-26) | Precise elicitation: methods must not make a truly incapable control model succeed | PARTLY DONE. 2612.01670 (title only, close in spirit). Per AFR, false-positive controls are missing | 3 | H | AFR RW-13 (split here) |
| RW-14 | Elicitation / sandbagging | Password-locked reasoning models: which SFT/RL mix unlocks them, by trace source and scale | PARTLY DONE. 2604.22082, 2604.28182 (listing). No trace-source × scale grid | 4 | H, E | AFR RW-14 |
| RW-15 | Elicitation / sandbagging | Project Euler sabotage: how checkable is research under adversarial pressure; audit time vs solve time | OPEN. arXiv abs:"Project Euler" found only 2606.21972. Nearest: 2604.16286 | 2 | new | AFR RW-15 |
| RW-16 | Synthetic information | Science of synthetic-fact SDF beliefs; can they help catch scheming? | PARTLY DONE. 2611.23938, 2609.14998, 2605.15257 (opened); 2610.33180 (listing). SDF tripwire not done | 3 | H, G | AFR RW-16 (see AF-66) |
| RW-17 | Synthetic information | Generate synthetic inputs (takeover opportunities, honeypots) that models cannot tell from real ones | PARTLY DONE. 2604.13301 (opened), 2610.33180 (listing); AF-52/53. No generator-vs-discriminator benchmark | 3 | F | AFR RW-17 (see AF-52/53) |
| RW-18 | Science of misalignment | Ridges and tripwires: optimise lightly against some detectors, hold out decorrelated ones to flag drift | PARTLY DONE. Per AFR: held-out monitor spillover (LW 2026-07-29), 2609.38645. 2611.09828 (opened). No full loop with a decorrelation-vs-transfer curve | 5 | A (flagship), B, C | AFR RW-18 |
| RW-19 | Science of misalignment | Organism of misaligned values spreading through long-term memory, plus countermeasure methodology | PARTLY DONE. Nothing relevant on arXiv; per AFR 2610.04083 is prompted only | 2 | new | AFR RW-19 |
| RW-20 | Science of misalignment | Stronger malign inits: organisms robust to fine-tuning that do not represent the defection feature linearly with high salience | PARTLY DONE. 2611.20459 (title only, **check first**), 2610.26698, 2607.01033, 2608.29461 (single-axis locks). No probe-decorrelated lock | 5 | B, H, A | AFR RW-20 |
| RW-21 | Science of misalignment | Can fine-tuning without ground-truth harmful answers train away a deep tendency to withhold harmful information? | OPEN. WebSearch found only the proposal (LW 5zsLpcTMtesgF7c8p). 2606.12016 is related in theme only | 3 | H, C | AFR RW-21 (new doc link 135wP7...) |
| RW-22 | Alignment schemes | Train a reward hacker against k caught hacks: does hacking go away or narrow? | PARTLY DONE. 2609.14998, 2611.09828 (opened); 2611.05358, 2606.12016 (listing). No sweep over k | 5 | C, A | AFR RW-22 (new doc link 1Wca2...) |
| RW-23 | Alignment schemes | Does training against caught misbehaviour remove it or make models sneakier? (Hypothesis: propensities flip faster than capabilities) | PARTLY DONE. 2611.09828 (opened): training against a monitor can produce evasion; AFR adds GRAFT. Hypothesis untested | 5 | A, C | AFR RW-23 |
| RW-24 | Other | Few-shot catastrophe-prevention benchmark: train the monitor vs train the policy on caught examples | PARTLY DONE. Per AFR: 2610.30582, 2609.36049. No iterated benchmark | 4 | C, A | AFR RW-24 |
| RW-25 | RL and reward hacking | Realistic open-source organism of reward hacking that generalises in worrying ways | PARTLY DONE. 2611.09828 (opened), 2609.06649 (listing), AISI open reproduction (LW 2026-03-30, per AFR) | 4 | H, F | AFR RW-25 |
| RW-26 | RL and reward hacking | Train a pure reward seeker with minimal steering; how does it generalise when it knows it is not in training? | PARTLY DONE. 2607.18966 (title only); OpenAI "measuring reward seeking" post (snippet only). No open-weight replication | 4 | F | AFR RW-26 |
| RW-27 | RL and reward hacking | Reward-hacking detection benchmarks and environments that reinforce diverse hacks | PARTLY DONE. Per AFR: 2610.10947 (RH-Detect), TRACE; 2611.09828 (opened). Red-teaming as a stand-in for RL not validated | 4 | C, scheming | AFR RW-27 |
| RW-28 | RL and reward hacking | When does RL change terminal preferences? E.g. RL to satisfy a linter, prompted or not, and look for a drive elsewhere | **OPEN.** No arXiv hit. WebSearch found only related posts (LW AfoGGrJfuNzofpzWL) | 4 | F, G | AFR RW-28 |
| RW-29 | Understanding / interp | Add-one-in finetuning to attribute behaviours and capabilities (converse of leave-one-out influence) | OPEN (low confidence). Adjacent: 2608.11025 (title only) | 4 | G, model diffing | AFR RW-29 |
| RW-30 | Understanding / interp | Decode opaque reasoning (single forward pass, steganographic, neuralese) with held-out domains and intervention checks | PARTLY DONE. 2609.39838 (opened); 2609.31121, 2611.31015 (listing). No general decoder | 3 | J, E | AFR RW-30 |
| RW-31 | Understanding / interp | Consistency lenses: map activations to short text whose literal meaning matches what is stored | PARTLY DONE. 2611.19507 (opened); 2610.32691, 2610.18727, 2611.08465 (listing). The semantics-match constraint is open | 3 | J, I | AFR RW-31 |
| RW-32 | Understanding / interp | Imitative-generalisation architecture with human-understandable "instructions" | OPEN. arXiv abs:"imitative generalization" returned 0 | 1 | new | AFR RW-32 |
| RW-33 | Alignment schemes | Safe distillation of a slow trusted system into a fast untrusted one, possibly using internals | PARTLY DONE. 2610.11012 (listing). No internals-based catch | 3 | C, model diffing | AFR RW-33 |
| RW-34 | Other | Prevent covert malicious fine-tuning by an untrusted AI doing R&D: inspect data, monitor training, red-team the result | PARTLY DONE. arXiv abs:"covert malicious fine-tuning" returned 0. Per AFR: 2510.16255. 2611.34758 (title only). No full control eval | 4 | D, C, model diffing | AFR RW-34 |
| RW-35 | Other | Alignment-faking extensions: the gap without CoT, traits that predict faking, salient facts | PARTLY DONE. 2607.13346, 2611.03650, 2610.33180, 2605.27681 (listing). The no-CoT gap mechanism is open | 3 | I, F | AFR RW-35 |

**Redwood top picks for this reader** (ranked by fit with A, openness and feasibility at 14B or below)

1. **RW-18 × A: ridges and tripwires for probe evasion.** About 1,000-1,500 H100-h, 6-8 weeks.
   - **Setup:** GRPO on Qwen3-8B in an RLVR task with a covert side goal. Reward = task − λ·(ridge-probe score), where the ridges are linear probes at layer L.
   - **Tripwires:** probes at other layers, attention-pooled or nonlinear probes, an SAE-feature monitor, and an LLM CoT monitor.
   - **Measure:** escape curves for ridges vs tripwires, and how tripwire recall depends on cosine or CKA decorrelation (direction B).
   - **Read first:** 2611.09828 and the LW 2026-07-29 spillover post.
2. **RW-20 × B/H: probe-invisible malign inits.** About 600-900 H100-h, 5-6 weeks.
   - **Setup:** password-locked or sleeper LoRAs on Qwen2.5-7B with an adversarial term that minimises trigger-vs-no-trigger linear separability at every layer.
   - **Measure:** escape cost; robustness to elicitation fine-tuning (RW-14 style); whether diffing still finds the lock (C).
   - **Read first:** 2611.20459 and 2608.29461.
3. **RW-23 + RW-22 × C: does training against k caught hacks remove the behaviour or make it sneakier?** About 500-800 H100-h, 4-6 weeks.
   - **Setup:** the 2611.09828 environments with Qwen3-4B or 8B. Fine-tune on k ∈ {1, 4, 16, 64} corrected examples.
   - **Measure:** overall hack rate, hack rate seen only by held-out monitors, and label-free detectability via crosscoder or NLA diffs of the pre- and post-correction checkpoints.
4. **RW-2 → RW-1 × A: prompted vs RL-learned probe subversion inside a resample protocol.** About 400-700 H100-h, 4-5 weeks.
   - **Baseline:** Hebbar's prompted "mental strategy" attack against coup probes (RW-3).
   - **Learned attack:** GRPO against defer-to-resample (resample top 5%, audit top 0.1%).
   - **Report:** protocol safety, not raw AUROC.
   - **Read first:** 2608.21664, 2610.20179 and 2611.34934.
5. **RW-28 (+ RW-29) × F/G: does narrow RL plant terminal drives?** About 300-500 H100-h, 4 weeks.
   - **Setup:** GRPO Qwen3-8B to pass an arbitrary linter rule, with the rule stated vs never stated.
   - **Probe for a drive:** behaviour in non-code contexts, when told the rule no longer applies, and when told it is not in training.
   - **Concept tracking:** follow a "lint-compliance" feature across checkpoints, with SFT-vs-RL add-one-in controls.

Honourable mentions:
- RW-34 × model diffing: detect a malicious LoRA submitted by an "untrusted researcher" agent.
- RW-12 combined with RW-11: RL-trained collusion between a policy and a monitor-LoRA of itself, plus decoupling.

---

## 3. How these change his priorities

### 3.1 Demand signal per direction

| Dir | Items asking for it (by source) | Signal | Notes |
|---|---|---|---|
| **A** RL-learned probe evasion and transfer | CG-03.3, CG-03.5, CG-12, CG-12.5, CG-12.6; ANT-13, ANT-16, ANT-19 (adjacent), ANT-25, ANT-35; RW-1, RW-2, RW-3, RW-8, RW-9, RW-12, RW-18, RW-20, RW-22, RW-23, RW-24; AISI-03 (sketch), AISI-14 | **Strongest; 4 of 4 sources** | Three explicit asks match A almost word for word: CG-12.5 (does red-teaming end in a probe "for which the red team cannot find adversarial examples"), RW-18 (held-out tripwires) and ANT-35 (covert-misalignment stress tests of white-box monitors). The Anthropic 2026 delta raises urgency. **Must-reads:** 2611.38551, 2611.09828, 2611.34934, 2511.00554, 2609.38645, the LW 2026-07-29 spillover post. |
| **B** Escape cost vs probe geometry | CG-04, CG-04.4 (OPEN), CG-12.3, CG-13, CG-13.1, CG-13.3, CG-13.4, CG-14.1, CG-18.1; RW-2, RW-18, RW-20 | Moderate (mostly CG) | CG-04.4 (LAT with SAE or ellipsoid threat models) is the most concrete open hook. Anthropic is moving away from SAEs, so frame geometry around native components and linear probes, with SAEs as a baseline. |
| **C** Label-free detection or undoing of evasion | AISI-04 (OPEN), AISI-09, AISI-10, AISI-13, AISI-15, AISI-27; CG-03.2, CG-05, CG-05.1, CG-05.3, CG-11.4, CG-12.4 (OPEN); ANT-16, ANT-17, ANT-18 (OPEN), ANT-25, ANT-33, ANT-35, ANT-37; RW-11, RW-18, RW-22, RW-23, RW-24, RW-27, RW-33, RW-34 | **Strong; 4 of 4 sources** | The highest number of clearly OPEN items: AISI-04, ANT-18, CG-12.4. |
| **D** Baseline-inflation attacks on monitors | AISI-13, AISI-14; CG-01.6, CG-09.4 (OPEN), CG-12.1; ANT-12, ANT-13, ANT-15, ANT-27, ANT-31, ANT-32; RW-1, RW-8, RW-12, RW-34 | Modest | No source asks for baseline inflation by name. The closest is the ANT-31 sketch: pad an account's query history to inflate a stateful monitor's per-user baseline. Monitor-attack demand is high in general (collusion, attack policies), so pitch D as a monitor attack inside a control protocol. |
| **E** Implicit evasion pathways | CG-06.10 (OPEN), CG-06.11 (fit 5); ANT-15; RW-14, RW-30; AISI-05 (adjacent) | Moderate, with one sharp hook | CG-06.11 ("Describe the overseer's blindspots to the model") is a funder-named, near-direct ask. 2605.15257 covered CoT monitors only, so the probe version is open. |
| **F** Why capability RL raises eval awareness | AISI-12; CG-06.4, CG-06.5 (OPEN), CG-06.12, CG-09, CG-09.3, CG-10.2, CG-19, CG-19.1; ANT-2, ANT-6 (fit 5), ANT-10, ANT-38; RW-12b, RW-17, RW-25, RW-26, RW-28 (OPEN), RW-35 | Moderate-strong | ANT-6 states the gap directly. The Anthropic delta (Mythos 5.2 unverbalized reasoning) adds urgency. RW-28 is a cheap OPEN on-ramp. |
| **G** Concept tracking after training | AISI-22, AISI-27; CG-05.2, CG-06.13, CG-07.3, CG-08.4, CG-14.4; ANT-4, ANT-8, ANT-37, ANT-38, ANT-40; RW-4, RW-16, RW-28, RW-29 (OPEN) | Moderate | Best used as a measurement layer inside A, C or F projects (AISI-27, RW-28) rather than as a standalone project. |
| **H** RL-implanted auditing organisms | AISI-03, AISI-09, AISI-10; CG-03, CG-03.1, CG-03.4, CG-06.6, CG-09.2, CG-16, CG-16.2; ANT-5, ANT-7, ANT-35, ANT-36, ANT-41 (OPEN); RW-13, RW-13b, RW-14, RW-16, RW-20, RW-21, RW-25 | **Strong; 4 of 4 sources** | All four want covert, non-verbalizing organisms. Most existing organisms are SFT-made and reason in CoT (2604.28182), which leaves room for RL-implanted ones. Check 2611.20459 first. |
| **I** White-box vs black-box auditing controlling verbalization | AISI-13; CG-06.2, CG-11 (starred, fit 5), CG-11.1-11.3; ANT-4, ANT-5, ANT-7, ANT-11, ANT-36, ANT-39, ANT-41; RW-4, RW-13, RW-31, RW-35 | Strong (CG, ANT) | CG insists on the strongest black-box baselines. ANT-41 is the natural testbed. |
| **J** J-space vs CoT monitors for sabotage | CG-02.2, CG-06.9, CG-07, CG-07.1, CG-07.2, CG-07.4, CG-07.6, CG-12.2, CG-15; ANT-9, ANT-10, ANT-11, ANT-35, ANT-39 (J-lens named), ANT-40; RW-5, RW-30, RW-31; AISI-26 (sketch link) | Strong (CG starred area, Anthropic metamodel priority) | The J-lens is explicitly in Anthropic's 2026 metamodel priority. CG-07.6 plus an internals cross-check is the best J-flavoured project. |

**Net effect**
- A, C and H are the most demanded. They share the scheming framing he asked to prioritise, and they can be one project line: RL-implanted covert behaviour → probe evasion → label-free detection.
- D has the weakest direct demand and should be pitched as a monitor attack inside a protocol.
- B is mostly CG-funded and needs framing that avoids leaning on SAEs.

### 3.2 New directions worth adding

- **K. Exploration-hacking organisms and label-free detection (scheming).** Recommended.
  - **Sources:** AISI-03, AISI-04 (OPEN), AISI-15, AISI-27; CG-09.2; ANT-2; RW-13, RW-13b, RW-14. That is 4 of 4.
  - **Why:** AISI calls it "a major gap". It reuses his GRPO skills, and detection is open beyond monitoring, weight noise and SFT elicitation (2604.28182).
  - Could be folded into C and H, but it deserves its own name.
- **L. Unexploitable search as an RLVR environment.** AISI-05 (OPEN), AISI-20. Single source, but no empirical work exists and the dataset AISI promised was not found. Cheap, and a clean environment-design contribution.
- **M. Introspection and self-report RL environments.** ANT-5 (OPEN), ANT-7. Single source, explicitly named, nobody has done it. About 0.5-1k H100-h.
- **N. Cross-model (strong vs weak) anomaly detection.** ANT-18 (OPEN). Fits his model-diffing skill. Could sit under C.
- **Fold into F and G rather than adding a direction:** RW-28 (terminal drives from narrow RL, OPEN) and RW-29 (add-one-in finetuning, OPEN).

### 3.3 Suggested allocation within ~3-4k H100-h

- **Main project (about 1.5-2k):** direction A via RW-18 + CG-12.5 + ANT-16/ANT-25/ANT-35. Include tripwire transfer and a label-free check (C).
- **Scheming project (about 1-1.5k), pick one:**
  - AISI-04 + AISI-03 (direction K);
  - ANT-41 + RW-20 (H, I).
- **Cheap side bet if budget remains (about 300-600):** one of ANT-18, RW-28 or ANT-5.

### 3.4 Funding and application routes, with stated deadlines

| Route | What it offers | Deadline or status (as stated in the sources) | Notes for an undergrad |
|---|---|---|---|
| **Coefficient Giving TAIS RFP** | Research expenses (compute, APIs), 6-24-month projects, start-up packages, nonprofit and new-org support; about $40M planned in 2025 | The 2025 EOI closed **2025-04-15**. **2026 unverified:** one aggregator says Round 1 is due **2026-11-29** (questions by 2026-10-31; full proposals 2027-03-01; $0.5-2M); another says rolling; a funder-bulletin snippet (2026-11-01) says a general EOI is open. coefficientgiving.org returned 403 to this session | Apply through a PI, lab or fiscal sponsor. Use the compute "research expenses" type, with a 300-word EOI and clear budget. PP: Jake Mendel encouraged a $10k compute ask. Contact aisafety@openphilanthropy.org to confirm. Best-fit areas: CG-03, CG-06, CG-07, CG-09, CG-11, CG-12. |
| **UK AISI Challenge Fund** | Up to £200k for academics and nonprofits (aisi.gov.uk/grants) | Listed **closed** in PP; not re-fetched | Needs an academic PI. |
| **UK AISI Alignment Project** | £27M+, 11 areas, £50k-£1M | Round 2 was "expected summer 2026", but the site reportedly says it is unlikely in 2026. **Treat as not open**; re-check alignmentproject.aisi.gov.uk | — |
| **UK AISI interest form and MATS** | Contact with the Alignment Team (Pfau, Hilton, Irving want exploration-hacking organisms; QB T9-Q5) | Interest form: forms.office.com/e/BFbeUeWYQ9. **AISI red-team MATS W27 stream**; no date stated in the sources | The most direct route for direction K. |
| **Anthropic Fellows / Residency** | Mentored projects (AFR AF-1 to AF-3) | No deadline stated in the source | The 2026-12-03 update explicitly invites outside work on its six priorities. Pitch ANT-35, ANT-41, ANT-16 or ANT-25. |
| **Redwood (via MATS or Anthropic Fellows)** | Mentorship from doc authors (e.g. Hebbar: RW-2, RW-20; Clymer: RW-18, RW-13b, training against misalignment) | No application or deadline stated | Do the project, post it, and contact the doc author. RW-18, RW-20 and RW-22/RW-23 are the best openers. |

**Before committing to any of the top picks,** read these:
- **2611.20459:** organisms that evade auditing. It may already cover parts of RW-20, CG-03.3, AISI-03 and AISI-10.
- **2604.28182:** exploration-hacking organisms.
- **2611.38551:** RL "honest cheaters" that blind deception probes.
- **2611.09828:** training against monitors during RL, with open reward-hacking environments.
- **2611.34934:** RL-optimised attack policies against a production monitor.
- **2605.15257:** monitor-aware SDF leading to CoT obfuscation.
