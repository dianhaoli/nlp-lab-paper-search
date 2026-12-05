# Anthropic Fellows and Redwood Research: open problems map (as of 2026-12-05)

This map covers **156 items**: 80 Anthropic items (AF-1 to AF-80) and 76 Redwood items (RW-1 to RW-76). For each item it gives a status check against later work (literature through early December 2026) and a fit score for this reader. The reader builds RL environments and tasks for interpretability agents, model-diffs LoRA finetunes, works on SAEs and GRPO/RLVR, has about $10k of compute, and uses open 4-14B models.

**Provenance.** The entries come from earlier research passes in this workflow. Those passes say they opened the sources linked here (curl or LessWrong GraphQL). On 2026-12-05 I re-checked ten key URLs while writing this file and all returned HTTP 200: the Fellows 2026 page, recommended-directions, the Residency page, the interp priorities update, neuron-basis Part 2, GRAFT, training-alignment-auditors, Redwood's "continual learning" post, Redwood's "overview of areas of control work", and redwoodresearch.org/careers. Anything that was seen only in a search snippet is labelled *unverified*. Section 7 lists sources that could not be reached.

**Tags for the reader's current directions** (used in sections 4 and 5):
- **[PE]** RL-learned activation-probe evasion and transfer to held-out monitors
- **[MD]** catching or undoing evasion via model diffing
- **[EA]** eval awareness under capability RL
- **[AO]** RL-implanted auditing organisms
- **[WB]** white-box vs black-box auditing
- **[JC]** J-space vs CoT monitors
- **[SH]** self-improving agent harnesses and safety

**Fit** runs from 1 (poor) to 5 (direct match). Items marked "est." were not part of a status check, so their fit is my estimate from the overlap note.

---

## 1. Anthropic Fellows Program

### 1.1 Program facts

| Fact | Detail | Source |
|---|---|---|
| Current cohort page | "Anthropic Fellows Program for AI safety research: applications open for our next cohorts" | https://alignment.anthropic.com/2025/anthropic-fellows-program-2026/ (dated 2026-09-28; the URL path says 2025) |
| Format | 4 months of empirical research aimed at a public output such as a paper. Mentors pitch projects; fellows choose and shape them. | same |
| Compute | About $15k/month per fellow. The stipend is given only in the Greenhouse job description, which was blocked here (section 7). | same |
| Track record | More than 200 fellows since early 2025; over 65% published; over 35% later joined Anthropic. | same |
| Research areas | Scalable oversight; adversarial robustness and AI control; model organisms; mechanistic interpretability; AI security; model welfare. | same |
| Deadlines | Rolling. "Apply by October 18" was the cutoff for the January cohort, which has **passed** as of 2026-12-05. Check the JD for the next cohort date. | same |
| Requirements | No PhD, prior ML experience or papers required. | same |
| Pilot terms (2024-12, cohort 1) | 6 months; $2,100/week plus benefits; about $10k/month compute; public APIs and open models; 40 h/week (coursework allowed); Berkeley or London; US/UK work authorization. Cohort 1 applications were due 2025-01-20, with onboarding in mid-March 2025. | https://alignment.anthropic.com/2024/anthropic-fellows-program/ (2024-12-02) |
| Pilot stated goal | "every Fellow to have produced a (co-)first authored research paper in AI safety" | same |
| Pilot mentors | Perez, Leike, Sohl-Dickstein, Peng, Marks, Benton, Khan, Roger, Tamkin, Fish, Panickssery, Sharma, Hubinger | same |
| Current mentors (Residency page) | Sara Price (Alignment Training), Ethan Perez (Alignment Science), Evan Hubinger (Alignment Stress-Testing), Samuel Marks (Scalable Oversight), Elana Simon, Belinda Li, Jack Lindsey (Model Psychology), Nicholas Carlini, Jascha Sohl-Dickstein | https://alignment.anthropic.com/2026/anthropic-residency/ (2026-10-30) |
| Residency (senior track) | For professors, founders and staff engineers: 6 weeks to 6 months, $350k-500k/yr equivalent. Closed 2026-11-22. The page notes "Applicants may also be considered for the Anthropic Fellows Program." | same |

### 1.2 What they look for

- **2026 page:** "We care much more about your ability to execute on research than your credentials." Strong candidates show:
  - technical fundamentals: code well, use Claude effectively, and make progress on ambiguous problems;
  - motivation to reduce catastrophic risk;
  - the ability to learn quickly and ship.
- **2024 pilot:** selection was on two axes.
  - *Technical Excellence*: ML/SWE experience, top programs or competition awards, open-source work.
  - *Research Potential*: prior research, coding speed, clear communication.

### 1.3 Public Fellows outputs, with topics

The list below includes only outputs that Anthropic explicitly labels as Fellows work: on the Residency page's "Representative research from the Anthropic Fellows Program" list, or in an explicit "Fellows" byline on alignment.anthropic.com, anthropic.com, or transformer-circuits.pub.

| Output | Topic | Link / date |
|---|---|---|
| AuditBench | 56 models with 14 hidden behaviors; auditing-agent benchmark | https://alignment.anthropic.com/2026/auditbench/ (2026-03-10) |
| Natural Language Autoencoders (NLAs) | Activation-to-text explanations | https://transformer-circuits.pub/2026/nla/index.html (2026-05) |
| Mechanisms of Introspective Awareness | Introspection circuits; DPO elicits introspection where SFT does not | https://arxiv.org/abs/2603.21396 (2026-03-22) |
| Removing Sandbagging with weak supervision | SFT then RL elicits sandbaggers; joint with Redwood | https://arxiv.org/abs/2604.22082 (2026-04-23) |
| Detecting Adversarial Fine-tuning with Auditing Agents | Auditing finetunes | https://arxiv.org/abs/2510.16255 (2025-10-17) |
| Bail Preferences | Model welfare | arXiv 2509.04781 (named on Residency page) |
| Gemma Needs Help | Model welfare / behavior | arXiv 2603.10011 (named on Residency page) |
| SHADE-Arena; SLEIGHT-Bench | Sabotage evals; monitor blind spots | https://alignment.anthropic.com/2026/sleight-bench/ (2026-05) |
| Automated W2S Researcher | Automated weak-to-strong research | https://alignment.anthropic.com/2026/automated-w2s-researcher/ (2026-04) |
| Automated Alignment Researchers | AARs mitigating well-characterized failures | https://alignment.anthropic.com/2026/automated-alignment-researchers/ (2026-08) |
| Subliminal Learning | Trait transfer via unrelated data | https://alignment.anthropic.com/2025/subliminal-learning/ (2025-07) |
| Persona vectors | Trait directions for monitoring, data flagging and steering | https://www.anthropic.com/research/persona-vectors (2025-08-01) |
| Assistant Axis (MATS and Fellows) | Persona drift | https://www.anthropic.com/research/assistant-axis (2026-01-19) |
| Cross-architecture diffing (Dedicated Feature Crosscoders) | Model diffing | https://www.anthropic.com/research/diff-tool (2026-03-13) |
| Returning to the Neuron Basis, Parts 1 and 2 | Neuron-level interpretability and diffing | https://alignment.anthropic.com/2026/neuron-basis-theory/ and /neuron-basis-applications/ (2026-11) |
| J++ lens | Improved J-space workspace lens | https://transformer-circuits.pub/2026/october-update/index.html (2026-10) |
| CHIVE | White-box tools vs transcript baseline on counterfactual prediction | https://alignment.anthropic.com/2026/chive/ (2026-08) |
| Fine-Tuned Lie Detectors Failed to Generalize (MATS and Fellows) | Lie-detector transfer | https://alignment.anthropic.com/2026/lie-detectors/ (2026-08) |
| Poisoning Constitutional Classifiers | Classifier backdoors | https://alignment.anthropic.com/2026/backdooring-classifiers/ (2026-04) |
| Homeopathic learning | Diluted poison strengthens backdoors | https://alignment.anthropic.com/2026/homeopathic-learning/ (2026-11) |
| Inoculation Prompting | Training-time mitigation | https://alignment.anthropic.com/2025/inoculation-prompting/ (2025-10) |
| Petri / Petri 2.0 | Open auditing tool; eval awareness | https://alignment.anthropic.com/2026/petri-v2/ (2026-01-22) |
| Coding-audit realism | Realism win rate | https://alignment.anthropic.com/2026/coding-audit-realism/ (2026-03) |
| Red-Teaming Auto Mode | Production monitors bypassed | https://alignment.anthropic.com/2026/red-teaming-auto-mode/ (2026-10) |
| Diffuse AI Control on Fuzzy Tasks | Control on non-verifiable tasks | https://alignment.anthropic.com/2026/diffuse-ai-control/ (2026-06) |
| Strengthening Red Teams | Five sabotage skills | https://alignment.anthropic.com/2025/strengthening-red-teams/ (2025-11) |
| 3 Challenges and 2 Hopes (unsupervised elicitation) | Elicitation silent failures | https://alignment.anthropic.com/2026/challenges-hopes/ (2026-03) |
| Believe It or Not | Depth of SDF-implanted beliefs | https://alignment.anthropic.com/2025/believe-it-or-not/ (2025-10) |
| Selective Gradient Masking | Knowledge localization for capability removal | https://alignment.anthropic.com/2025/selective-gradient-masking (2025-12) |
| Model Spec Midtraining | Alignment generalization | https://alignment.anthropic.com/2026/msm/ (2026-05) |
| Inverse Scaling in Test-Time Compute | Reasoning length amplifies failures | https://alignment.anthropic.com/2025/inverse-scaling/ (2025-07) |
| Hot Mess of AI | Incoherence over long horizons | https://alignment.anthropic.com/2026/hot-mess-of-ai/ (2026-02) |
| Agentic Misalignment in Summer 2026 | LLM judges mislabel | https://alignment.anthropic.com/2026/agentic-misalignment-summer-2026/ (2026-06-08) |
| Abstractive Red-Teaming | Character violations by query category | https://alignment.anthropic.com/2026/abstractive-red-teaming/ (2026-03) |
| Stress-testing model specs | Spec contradictions | https://alignment.anthropic.com/2025/stress-testing-model-specs/ (2025-10-24) |
| TASTE | Judging research proposals | https://alignment.anthropic.com/2026/taste/ (2026-08) |
| Worse Together | Multi-user multi-agent consent | https://alignment.anthropic.com/2026/worse-together/ (2026-11) |
| Welfare Regard in Multi-Agent Systems | Model welfare | https://alignment.anthropic.com/2026/welfare-regard/ (2026-11) |
| HHH Robots | Embodied safety | https://alignment.anthropic.com/2026/hhh-robots/ (2026-12) |
| Also named on the Residency page | $4.6M smart-contract exploits; robotics | Residency page |
| Fabien Roger co-authored LW posts labelled "Anthropic Fellows Program" | Overthinking (RW-65), ciphered reasoning (RW-66), self-attribution bias (RW-73), narrow secret loyalty (RW-72) | See section 4 |

---

## 2. Anthropic recommended directions

### 2.1 "Recommendations for Technical AI Safety Research Directions" (Jan 2025)

Source: https://alignment.anthropic.com/2025/recommended-directions/, organized by Sam Marks and Peter Hase. The alignment blog has no 2026 successor. Every direction extracted from the post is listed below.

- **Evaluating capabilities (AF-4).** High-quality evals with human baselines for capabilities tied to real-world impact: novel research, tool interoperation, and autonomous open-ended tasks.
- **Evaluating alignment (AF-5).** Does a model have drives, goals or values? Does it knowingly fake alignment, hide capabilities, or mislead humans? What evidence would justify deploying a capable model that behaves well in the lab?
- **Understanding model cognition (AF-6).** Externalized cognition and introspection.
  - Example: train a model to report its plans in a board game, scored by whether the report predicts its later moves.
  - Also: what models know about being trained or monitored, and how that knowledge changes their behavior.
- **How persona affects behavior (AF-7).** Example: a suite of models with matched capabilities but different personas, compared on downstream safety behavior such as alignment-faking propensity.
- **CoT faithfulness (AF-8).** How faithfulness varies with task type; whether a CoT that helps performance implies a faithful one; whether being told "you are monitored" changes faithfulness; how to make unfaithfulness detectors efficient and high-recall.
- **AI control: behavioral monitoring (AF-9).** Actor-monitor collusion and jailbreaks (for example, paraphrasing first); monitors trained on realistic synthetic malicious data; estimating rare-failure rates; monitoring actors that have memory or can pass messages.
- **AI control: activation monitoring (AF-10).** How robust probes are to distribution shift from synthetic data to on-policy generations.
- **AI control: anomaly detection (AF-11).** Includes the "unexplored" setting of flagging inputs where a strong model surprises a weak one.
- **Scalable oversight despite systematic, exploitable errors (AF-12).** Example testbed: build a reward R from a gold reward R* by injecting errors; tell the student about R's errors; train on R; evaluate on R*.
- **Recursive oversight (AF-13).** Bootstrap from R to R' to R'' via decomposition, debate, and prover-verifier games.
- **Weak-to-strong and easy-to-hard generalization (AF-14).** Testbeds with overseers of varying quality; training-corpus tasks vs novel tasks; W2S for process supervision; trading supervision quality against representativeness; methods from the noisy-label literature.
- **Honesty (AF-15).** When truth-representation methods (probes, CCS, steering) still work in models trained to answer untruthfully.
- **Adversarial robustness: realistic and differential benchmarks (AF-16).** Uplift over adversaries with search tools; realistic harms; universality and open-to-closed transfer; attacks humans actually discover.
- **Adaptive defenses (AF-17).** Inter-query monitoring and rapid-response patching.
- **Unlearning (AF-18).** "Ambitious" unlearning: behave like a never-trained model even after re-elicitation fine-tuning.
- **Learned governance for multi-agent alignment (AF-19).** Externalities, report chains, diffusion of responsibility, and siloed information among aligned instances.

### 2.2 Interpretability team priorities update (2026-12-03)

Source: https://transformer-circuits.pub/2026/priorities-update/index.html (Jack Lindsey / Anthropic Interpretability). This is the closest current statement of priorities, and it explicitly invites outside work: "We'd be excited to see more work on the directions listed above from outside Anthropic as well".

- **White-box monitoring (AF-20).** Detect unverbalized misaligned reasoning in production, and stress-test the monitors with organisms trained to misbehave covertly.
- **Root-causing problematic behaviors (AF-21).** Find which context or training factors drove a misaligned action, and automate these investigations.
- **Mechanistic localization with native components (AF-22).** Find which behaviors can be localized, and how the localized components relate to how training generalizes.
- **Generalization science (AF-23).** Why character training generalizes narrowly, and how to make constitution-described character generalize broadly.
- **Metamodels: NLAs, oracle lens, J-lens (AF-24).** Hill-climb methodology against evals, and test variants that read the whole KV cache.

### 2.3 Other Anthropic-stated open problems

Items AF-25 to AF-80 come from the "Limitations" and "Future work" sections of individual posts. See the table in section 4.

---

## 3. Redwood Research open problems and proposals

### 3.1 Sources

- **"Recent Redwood Research project proposals"** (2025-07-14) indexes about 35 public Google Docs, which were read via /mobilebasic. These are RW-1 to RW-20 and RW-22 to RW-34:
  - attack policies (RW-1);
  - probe subversion (RW-2);
  - few-shot catastrophe detection and prevention (RW-3, RW-24);
  - extraction probes (RW-4);
  - monitor agents, debate, and human auditing (RW-5 to RW-7);
  - trusted monitors (RW-8);
  - protocol transfer (RW-9);
  - collusion and decoupling (RW-10, RW-11);
  - untrusted monitoring (RW-12);
  - elicitation and password-locking (RW-13, RW-14);
  - Project Euler sabotage (RW-15);
  - synthetic facts and inputs (RW-16, RW-17);
  - ridges and tripwires (RW-18);
  - memetic spread (RW-19);
  - malign initializations (RW-20);
  - training against misalignment (RW-23);
  - reward hacking and reward seekers (RW-25 to RW-27);
  - RL and terminal preferences (RW-28);
  - add-one-in finetuning (RW-29);
  - opaque reasoning and consistency lenses (RW-30, RW-31);
  - imitative generalization (RW-32);
  - safe distillation (RW-33);
  - covert malicious fine-tuning (RW-34).
- **"7+ tractable directions in AI control"** (Greenblatt and Stastny, 2025-04-28): https://www.lesswrong.com/posts/wwshEdNhwwT4r9RQN/7-tractable-directions-in-ai-control. Items RW-1, RW-13, RW-14, RW-16, RW-17 and RW-36 to RW-38. The post is aimed at independent researchers who "don't want to do infrastructure and compute heavy experiments."
- **"An overview of areas of control work"** (Greenblatt, 2025-04-09): https://blog.redwoodresearch.org/p/an-overview-of-areas-of-control-work. Items RW-40 to RW-42.
- **Redwood blog posts, 2025-2026.** Each post's future-work or limitations section gives one item:
  - exploration hacking (RW-39);
  - BashArena (RW-43);
  - simulated control evals (RW-44);
  - Screwtape (RW-45);
  - LinuxArena (RW-46);
  - retrying vs resampling (RW-47);
  - logit ROCs (RW-48);
  - eval gaming (RW-49);
  - CoT controllability (RW-50);
  - monitorability tracking (RW-51);
  - filler tokens (RW-52);
  - robust organisms (RW-59);
  - distillation double bind (RW-61);
  - continual-learning monitors (RW-67);
  - prospects for studying schemers (RW-71).
- **"Concrete directions for preventing AIs from sabotaging safety research"** (Shenoy, LessWrong, 2026-12-01): https://www.lesswrong.com/posts/qKYx5NRsMcyadY8Bk. Items RW-53 to RW-56.
- **LessWrong posts by Redwood staff and collaborators.** These give:
  - RW-35 (alignment-faking extensions);
  - RW-60 (sleeper-agent robustness);
  - RW-62 and RW-63 (Clymer's alignment-faking CTFs and testbed);
  - RW-68 and RW-69 (Westover);
  - RW-70 (Mallen's reward-hacking interventions);
  - RW-74 (MonitoringBench);
  - RW-75 (split attacks across compactions).
- **Papers:**
  - Ctrl-Z (RW-76);
  - Auditing Sabotage Bench (RW-57);
  - Removing Sandbagging (RW-58, the same paper as AF-60);
  - Distillation for Incrimination (RW-61).
- **Affiliation caveat.** Several 2026 LessWrong posts co-authored by Fabien Roger are labelled Anthropic Fellows work: RW-64, RW-65, RW-66, RW-72, RW-73. I list them under Redwood-adjacent work but they are really Fellows/MATS outputs.

### 3.2 What Redwood says it looks for and how to engage

- **Careers page** (https://www.redwoodresearch.org/careers, re-checked 2026-12-05). It asks for "A deep interest in AI safety and mitigating potential risks", "Strong communication and collaboration skills" and, for technical roles, "experience with machine learning and software engineering". Open roles: Empirical Researcher and Conceptual Reasoning Capabilities Researcher (Berkeley, on-site, $350K-$850K), plus IT Systems Administrator. For fellowships the page points to MATS or the Constellation Astra Fellowship.
- **MATS.**
  - Josh Clymer's alignment-faking CTF stream (LW, 2025-04-04) said "Anyone can apply".
  - Alex Mallen's reward-hacking generalization doc is labelled a MATS Summer 2025 proposal.
  - Vivek Hebbar's Project Euler doc is framed as a MATS project.
  - *Unverified* (search snippets only; matsprogram.org was blocked): Redwood's stream wants "fast empirical iterators and strategists". Snippets list mentors Buck Shlegeris, Ryan Greenblatt, Julian Stastny, Aryan Bhatt, Alek Westover, Cody Rushing and Tyler Tracy.
- **Open invitations.**
  - LinuxArena invites control researchers to make contact (via Discord).
  - The Screwtape pipeline is shared on request.
  - Josh Clymer invites people to continue model-organism testbeds (RW-63).
  - The narrow-secret-loyalty authors invite white-box work on their models (RW-72).
  - Tyler Tracy mentors external fellows (MARS V; MonitoringBench).
- **Resources and style.** Buck Shlegeris's "Where is all the AI safety research uplift?" (2026-11-09) says Redwood is well-funded and would increase its compute fivefold if it had the experiments to run. His Tinker API post (2025-10-09) argues most non-interpretability ML research can be done through a fine-tuning API.

---

## 4. Full table of every item

Status values: open / partially_done / not checked (no status pass). Fit is 1-5; "est." means not status-checked.

### 4.1 Anthropic (AF)

| ID | Question | Who / where / date / link | Status | Evidence (short) | Fit |
|---|---|---|---|---|---|
| AF-1 | Fellows 2026: offer, criteria, timing | Anthropic Alignment Science; https://alignment.anthropic.com/2025/anthropic-fellows-program-2026/ (2026-09-28) | program info | See section 1. The Oct 18 deadline has passed. | — |
| AF-2 | Pilot terms, mentors, areas (cohort 1) | Anthropic; https://alignment.anthropic.com/2024/anthropic-fellows-program/ (2024-12-02) | program info | $2,100/wk, about $10k/mo compute, 6 months | — |
| AF-3 | Residency, current mentors, list of Fellows outputs | Anthropic; https://alignment.anthropic.com/2026/anthropic-residency/ (2026-10-30) | program info | Not an undergrad track; best current mentor list | — |
| AF-4 | Capability evals with human baselines | Recommended directions; https://alignment.anthropic.com/2025/recommended-directions/ (2025-01) | not checked | — | 2 est. |
| AF-5 | Evaluating alignment: goals, faking, hidden capabilities | Recommended directions (2025-01) | not checked | — | 3 est. [EA][AO] |
| AF-6 | Board-game plan introspection; awareness of training/monitoring | Recommended directions (2025-01) | partially_done | Lots of introspection work, e.g. Introspection Adapters (2604.16812) and Singh et al. (2605.26242). No board-game version found. | 4 [EA] |
| AF-7 | Persona suite vs safety behavior | Recommended directions (2025-01) | partially_done | PSM framing; Persona Cartography LoRAs (2607.07916). No capability-matched suite comparison. | 3 [MD] |
| AF-8 | CoT faithfulness by task type and "monitored" condition | Recommended directions (2025-01) | partially_done | Noticing the Watcher (2603.16928); Lie to Me (2603.22582). No math vs social comparison; no cheap detectors. | 3 [JC][EA] |
| AF-9 | Behavioral monitoring: collusion, rare failures, memory | Recommended directions (2025-01) | not checked | See RW-10 to RW-12 and AF-40 | 3 est. [WB] |
| AF-10 | Probes trained on synthetic data vs on-policy dangerous generations | Recommended directions (2025-01) | partially_done | Kirch et al. (2511.17408): largest failures on intent-defined behaviors. Obfuscation Atlas (2602.15515). RL-emergent case still open. | 5 [PE][MD] |
| AF-11 | Weak-model surprise as anomaly flag ("unexplored") | Recommended directions (2025-01) | open | MAD progress (2604.18970, 2605.07324), but no per-input two-model safety flag | 4 [MD] |
| AF-12 | Oversight with injected systematic reward errors (R*/R) | Recommended directions (2025-01) | partially_done | 2604.22082 and 2604.25077 are close. The exact testbed is not built. | 4 |
| AF-13 | Recursive oversight | Recommended directions (2025-01) | not checked | — | 2 est. |
| AF-14 | W2S / easy-to-hard testbeds | Recommended directions (2025-01) | not checked | See AF-59 | 3 est. |
| AF-15 | Truth probes, CCS, steering on trained liars | Recommended directions (2025-01) | partially_done | "Did you lie?" (2606.12618); Truthfulness Spectrum (2602.20273); aliasing (2609.10739). RL-trained liars not tested. | 4 [WB][MD] |
| AF-16 | Realistic, differential jailbreak benchmarks | Recommended directions (2025-01) | not checked | — | 2 est. |
| AF-17 | Adaptive defenses: inter-query monitoring, rapid response | Recommended directions (2025-01) | not checked | — | 3 est. [MD] |
| AF-18 | Ambitious unlearning | Recommended directions (2025-01) | not checked | — | 2 est. |
| AF-19 | Learned governance for multi-agent alignment | Recommended directions (2025-01) | not checked | — | 2 est. [SH] |
| AF-20 | White-box monitoring stress-tested with covert organisms | Lindsey / Interp; https://transformer-circuits.pub/2026/priorities-update/index.html (2026-12-03) | not checked | Explicit invitation to outside work | 5 est. [PE][WB] |
| AF-21 | Root-causing misaligned actions, automated | Interp priorities (2026-12-03) | not checked | — | 4 est. [SH] |
| AF-22 | Localization in native components vs generalization of training | Interp priorities (2026-12-03) | partially_done | Neuron-basis Parts 1-2; 2601.22594; GRAFT. Link from localization to generalization still open. | 4 [MD] |
| AF-23 | Generalization science of character training | Interp priorities (2026-12-03) | not checked | — | 3 est. [MD] |
| AF-24 | Metamodels (NLA, oracle lens, J-lens) methodology | Interp priorities (2026-12-03) | not checked | — | 4 est. [JC] |
| AF-25 | J-space limits: small models, binding, coverage of alignment reasoning | Gurnee et al.; https://transformer-circuits.pub/2026/workspace/index.html (2026-07) | partially_done | GPT-2 workspace tests (LW 2026-10-21); R-lens; J-CoT (2607.21981). Coverage vs CoT is open. | 5 [JC][EA] |
| AF-26 | J++ lens improvements and coverage | Ayonrinde (Fellow), Lindsey; https://transformer-circuits.pub/2026/october-update/index.html (2026-10) | partially_done | 55.2% recall@10 vs 35.7% for J-lens; tested only at 9B+ | 4 [JC][PE] |
| AF-27 | NLA future work: LoRA/gradients, hallucination, eval awareness | Fraser-Taliente et al.; https://transformer-circuits.pub/2026/nla/index.html (2026-05) | partially_done | 2611.19507, 2609.37040, 2610.30934 (NLA on activation diffs). NLA on LoRA weights and NLA-vs-verbalized eval awareness still open. | 5 [MD][EA] |
| AF-28 | Introspection: evals, circuits, naturalistic settings, confabulation | Lindsey; https://www.anthropic.com/research/introspection (2025-10-29) | partially_done | 2607.14111, 2609.35108, 2610.07186. Naturalistic settings still open. | 3 [EA] |
| AF-29 | Amplifying introspection (evidence-carrier/gate circuit) | Fellows; https://arxiv.org/abs/2603.21396 (2026-03-22) | partially_done | Steering Awareness (2511.21399); 2611.23365. No RLVR amplification ceiling study. | 4 [PE] |
| AF-30 | Introspection adapters: false positives, composition, cost | Shenoy et al.; https://alignment.anthropic.com/2026/introspection-adapters/ (2026-04-28) | partially_done | SAR (2607.03640) halves hallucination; WaXup (2611.27353) lowers cost. Calibration and composition still open. | 5 [AO][MD] |
| AF-31 | RL-trained alignment auditors: hacking-robust rewards, transfer | Rosu, Wang; https://alignment.anthropic.com/2026/training-alignment-auditors/ (2026-10-15) | partially_done | Pairwise judge plus benign targets works (arXiv 2608.25460). No open-weight replication; no white-box tools in the action space. | 5 [AO][WB][SH] |
| AF-32 | AuditBench tool-to-agent gap | Sheshadri et al.; https://alignment.anthropic.com/2026/auditbench/ (2026-03-10) | partially_done | Follow-ups 2610.11012 and 2610.10203. Gap not closed; targets are 70B. | 4 [WB][AO] |
| AF-33 | CHIVE: can white-box tools beat a transcript baseline? | Fellows; https://alignment.anthropic.com/2026/chive/ (2026-08) | open | No follow-up shows white-box uplift | 4 [WB] |
| AF-34 | Cross-architecture DFC diffing: frontier scale, deliberate vs emergent | Fellows; https://www.anthropic.com/research/diff-tool (2026-03-13) | open | No DFC follow-up found | 3 [MD] |
| AF-35 | Neuron-basis diffing of finetunes (75% blind naming) | Fellows; https://alignment.anthropic.com/2026/neuron-basis-applications/ (2026-11) | open | 2 weeks old. Longer or RL training untested. | 5 [MD][PE] |
| AF-36 | Neuron-basis scaling study; rerun with better lenses | Fellows; https://alignment.anthropic.com/2026/neuron-basis-theory/ (2026-11) | open | No follow-up | 3 [MD] |
| AF-37 | Adaptive robustness of cheap internals monitors | Cunningham et al.; https://alignment.anthropic.com/2025/cheap-monitors/ (2025-06) | partially_done | CC++ (2601.04603) uses human red-teaming only. RL-Obfuscation (2506.14261); Obfuscated Activations (2412.09565). The cascade has not been attacked adaptively. | 5 [PE] |
| AF-38 | Subtle reasoning under joint CoT+output monitors: does it generalize? | Wagner et al.; https://alignment.anthropic.com/2025/subtle-reasoning/ (2025-10) | partially_done | 2601.23086, 2511.11584. No open-model port and no activation monitor added. | 5 [JC][PE] |
| AF-39 | SLEIGHT-Bench next steps: efficient ensembles, guided red-teaming | Fellows/Redwood; https://alignment.anthropic.com/2026/sleight-bench/ (2026-05) | partially_done | MonitoringBench (2605.09684); Screwtape (2610.20941). Category-guided RL red-teaming not done. | 3 [PE] |
| AF-40 | Multi-context attacks and monitor collusion (Auto Mode) | Fellows; https://alignment.anthropic.com/2026/red-teaming-auto-mode/ (2026-10) | partially_done | Compaction datasets (LW 2026-10-19), 2610.29869. Empirical collusion study is thin. | 3 [SH] |
| AF-41 | GRAFT with LLM monitors, vs inoculation, multi-turn | Hu, Ward et al.; https://alignment.anthropic.com/2026/graft/ (2026-10-19) | open | No LLM-judge or multi-turn test found | 5 [MD][PE] |
| AF-42 | Emergent misalignment from reward hacking: undetectable cheating at higher capability | MacDiarmid et al.; https://www.anthropic.com/research/emergent-misalignment-reward-hacking (2025-11-21) | not checked | See RW-25 | 3 est. [EA] |
| AF-43 | Reward-hack diversity × capability → egregious EM? | Qi et al.; https://alignment.anthropic.com/2026/reward-seeker/ (2026-08) | partially_done | Open-weight evidence is mixed (LW 2026-06-24; 2605.31328) | 3 [AO] |
| AF-44 | Inoculation prompting: online RL, generic prompts, decay | Wichers et al.; https://alignment.anthropic.com/2025/inoculation-prompting/ (2025-10) | partially_done | RL extension in 2511.18397. Conditional misalignment (2604.25891). | 4 [MD] |
| AF-45 | Homeopathic learning: vetting data mixtures, detection | Fellows / Truthful AI; https://alignment.anthropic.com/2026/homeopathic-learning/ (2026-11) | open | 4 weeks old; no follow-ups | 4 [MD][AO] |
| AF-46 | Subliminal learning: evaluations deeper than behavior | Fellows et al.; https://alignment.anthropic.com/2025/subliminal-learning/ (2025-07) | not checked | Neuron-basis Part 2 touches this | 3 est. [MD] |
| AF-47 | Persona vectors as monitors: robustness under optimization | Fellows; https://www.anthropic.com/research/persona-vectors (2025-08-01) | partially_done | Many replications (2611.17620, 2607.13162). RL against the vector not tested. | 4 [PE][MD] |
| AF-48 | Anchoring the Assistant persona during training | MATS+Fellows; https://www.anthropic.com/research/assistant-axis (2026-01-19) | open | No training-time anchoring method found | 3 |
| AF-49 | Is PSM exhaustive? Non-persona agency vs RL scale | Marks, Lindsey, Olah; https://alignment.anthropic.com/2026/psm/ (2026-02-23) | open | Conceptual posts plus one SDF probe (LW 2026-04-30) | 4 [MD] |
| AF-50 | Teaching Claude Why: first- vs third-person belief gap | Kutasov, Jermyn et al.; https://alignment.anthropic.com/2026/teaching-claude-why/ (2026-05-08) | open | No paper closes the gap | 3 |
| AF-51 | Model Spec Midtraining / spec science | Fellows; https://alignment.anthropic.com/2026/msm/ (2026-05) | not checked | — | 2 est. |
| AF-52 | Petri eval-awareness reduction, seed automation | Fronsdal et al.; https://alignment.anthropic.com/2026/petri-v2/ (2026-01-22) | partially_done | DISH realism (LW 2026-09-03); continuation audits (2611.24491); RL auditor | 4 [EA][AO] |
| AF-53 | Realism win rate; chat realism; auditor search tools | Fellows; https://alignment.anthropic.com/2026/coding-audit-realism/ (2026-03) | partially_done | Realism win rate shown fragile (LW 2026-08-13). Chat realism still open. | 3 [EA] |
| AF-54 | Honesty techniques vs coherent strategic liars | Wang et al.; https://alignment.anthropic.com/2025/honesty-elicitation/ (2025-11-25) | open | No coherent-liar evaluation found | 4 [AO][WB] |
| AF-55 | Lie detectors don't transfer across categories (taxonomy mismatch?) | MATS/Fellows; https://alignment.anthropic.com/2026/lie-detectors/ (2026-08) | open | Describes the problem (2602.20273, 2605.27958) but no fix | 4 [PE] |
| AF-56 | Detection-free alignment-faking mitigations; scratchpad faithfulness | Gasteiger, Mikulik et al.; https://alignment.anthropic.com/2025/alignment-faking-mitigations/ (2025-12-16) | open | VLAF (2604.20995) shows AF at 7B. No blind-mitigation test. | 4 [WB][JC] |
| AF-57 | Automated subtle-EM data search: indirect, covert, realistic constraints | Balcells Obeso et al.; https://alignment.anthropic.com/2026/automated-em-search/ (2026-10) | open | No follow-up | 4 [MD][PE] |
| AF-58 | AAR future work: forecasters, control hill-climbing, monitorability | Fellows; https://alignment.anthropic.com/2026/automated-alignment-researchers/ (2026-08) | partially_done | Alignment Forecasting (2609.35805). No AAR control hill-climbing. | 4 [SH][PE] |
| AF-59 | Automated W2S: multi-domain, cross-scale generalization | Fellows; https://alignment.anthropic.com/2026/automated-w2s-researcher/ (2026-04) | partially_done | AAR paper partly covers this; no W2S replication | 3 [SH] |
| AF-60 | Sandbagging removal needs indistinguishable training | Fellows+Redwood; https://arxiv.org/abs/2604.22082 (2026-04-23) | partially_done | Training Natural Schemers (2610.26551). No indistinguishability method. | 5 [EA][PE] |
| AF-61 | Diffuse control on fuzzy tasks: efficient blue-team prompt discovery | Fellows/Redwood; https://alignment.anthropic.com/2026/diffuse-ai-control/ (2026-06) | open | No debate or factored-cognition results | 3 |
| AF-62 | Detecting adversarial and benign-eroding finetunes | Fellows; https://arxiv.org/abs/2510.16255 (2025-10-17) | partially_done | CANARY (2606.01695); Diff Mining (2608.26462). Subtle erosion and diff-evasive attacks are open. | 5 [MD][PE] |
| AF-63 | Constitutional-classifier poisoning: trigger discovery, mitigations | Fellows; https://alignment.anthropic.com/2026/backdooring-classifiers/ (2026-04) | open | Only generic trigger inversion exists | 3 [PE] |
| AF-64 | Constant-count poisoning at scale and for complex behaviors | Anthropic/AISI/Turing; https://www.anthropic.com/research/small-samples-poison (2025-10-09) | open | Needs pretraining compute | 2 |
| AF-65 | Unsupervised elicitation: SFT/W2S, schemers, richer consistency | MATS/Fellows; https://alignment.anthropic.com/2026/challenges-hopes/ (2026-03) | open | No follow-up | 3 [AO] |
| AF-66 | SDF depth for identities, values, multi-fact honeypots | Fellows et al.; https://alignment.anthropic.com/2025/believe-it-or-not/ (2025-10) | partially_done | 2604.13076, 2610.33180. No depth battery for complex implants. | 4 [AO] |
| AF-67 | SGTM at scale, MoE, WMDP, in-context re-supply | Fellows; https://alignment.anthropic.com/2025/selective-gradient-masking (2025-12) | partially_done | GRAM scales to 5B | 2 |
| AF-68 | Inverse scaling in test-time compute: alignment across reasoning budgets | Fellows; https://alignment.anthropic.com/2025/inverse-scaling/ (2025-07) | partially_done | NoisyBench (2601.07226). No capability-RL × budget study. | 3 [EA] |
| AF-69 | Hot mess: incoherence in natural settings, mechanistic origins | Fellows; https://alignment.anthropic.com/2026/hot-mess-of-ai/ (2026-02) | open | Critiques only | 3 [SH] |
| AF-70 | Train per-component sabotage skills; cheap complex control evals | Fellows; https://alignment.anthropic.com/2025/strengthening-red-teams/ (2025-11) | partially_done | Attack selection (2606.06529); RL attack policies (2611.34934) | 4 [PE] |
| AF-71 | Fixed shared agentic-misalignment settings; motivated judge mislabeling | Fellows; https://alignment.anthropic.com/2026/agentic-misalignment-summer-2026/ (2026-06-08) | partially_done | AM-Bench (2610.24264). No open-judge mechanistic study. | 4 [AO][WB] |
| AF-72 | Abstractive red-teaming → spec updates, data, classifiers | Fellows; https://alignment.anthropic.com/2026/abstractive-red-teaming/ (2026-03) | open | No follow-up | 3 [WB] |
| AF-73 | Spec stress-testing with human feedback | Zhang (Fellow) et al.; https://alignment.anthropic.com/2025/stress-testing-model-specs/ (2025-10-24) | open | Mostly a human-annotation problem | 2 |
| AF-74 | Larger research-judgment evals (TASTE) | Fellows; https://alignment.anthropic.com/2026/taste/ (2026-08) | partially_done | Shortcut critique (LW 2026-11-15); Tampered ML (2610.32114) | 2 |
| AF-75 | Multi-user agents: consent, negotiation training | Fellows; https://alignment.anthropic.com/2026/worse-together/ (2026-11) | partially_done | Measurement covered; training-based mitigation not done | 3 [SH] |
| AF-76 | Causes of welfare regard in multi-agent systems | Fellows; https://alignment.anthropic.com/2026/welfare-regard/ (2026-11) | open | Behavioral studies only (2604.19784) | 2 |
| AF-77 | Embodied HHH; code-as-policy harnesses | Fellows; https://alignment.anthropic.com/2026/hhh-robots/ (2026-12) | partially_done | RoboHarm (2610.14043); SayDo (2611.30957). A crowded area. | 1 |
| AF-78 | Activation Oracles: exhaustiveness, evadability | Karvonen et al.; https://alignment.anthropic.com/2025/activation-oracles/ (2025-12-19) | not checked | Blind spots (2607.23379) noted under RW-4 | 4 est. [PE][JC] |
| AF-79 | Auditing techniques on the open RM-sycophancy organism | Sheshadri et al.; https://alignment.anthropic.com/2025/auditing-mo-replication/ (2025-12-12) | partially_done | Small SAE studies only (LW 2025-12); target is 70B | 4 [WB][AO][MD] |
| AF-80 | GRAM modular pretraining; entanglement | Anthropic/AE Studio; https://www.anthropic.com/research/off-switch-dual-use (2026-07-08) | partially_done | 2609.02285; REX (2610.25791). Needs pretraining. | 2 |

### 4.2 Redwood (RW)

| ID | Question | Who / where / date / link | Status | Evidence (short) | Fit |
|---|---|---|---|---|---|
| RW-1 | RL-trained attack policies against non-trivial protocols | Shlegeris; https://docs.google.com/document/d/13uBO6iH1Ewt2vcLWAPQK0OWjCqfD0TV6WytchhtzDe0/edit (2025-06-06) | partially_done | 2611.34934 RL-attacks a single monitor. Protocols (untrusted monitoring, paraphrase) not yet attacked. | 5 [PE] |
| RW-2 | Prompt-only probe subversion via "mental strategy" | Hebbar; https://docs.google.com/document/d/1YHvpshhkD0Me0qkJvvGGI97H6Qm9w6V0vO9eSxITbss/edit (2025-06-04) | partially_done | 2602.08877 (fools auditing tools); 2610.20179 (limited privileged control). No train/deploy-gap probe test. | 5 [PE] |
| RW-3 | Few-shot catastrophe detection with probes; iterative catch-retrain | Shlegeris; https://docs.google.com/document/d/1h1sc5iUrCG4XmMbEJ151FHjQHT0YhZQ2ywucXRhoHKM/edit (2025) | partially_done | 2610.39766 (handful of positives); LW 2026-01-19. Survival simulation still open. | 4 [PE] |
| RW-4 | Extraction probes and a "subversion quiz" | Clymer, Parker Sartori; https://docs.google.com/document/d/1EWxwZatKvS45GryZQaFxqU1cUmHRbquK6lwZ6iRABTk/edit (2025-03-23) | partially_done | Activation Oracles; NLAs; AO blind spots (2607.23379). Subversion quiz not done. | 4 [WB][JC] |
| RW-5 | Monitor agents that act (run code, inspect forked state) | Tracy; https://docs.google.com/document/d/12kkr1cS3w3B6x0epVc14NEZiXXLW2Fw89S04Idqc4jo/edit (2025-02-26) | partially_done | Interrogation (2611.30583); interactive monitoring (2611.40052). No forked-state monitor. | 3 [SH] |
| RW-6 | Debate as control protocol, with honeypotted debaters | Tracy; https://docs.google.com/document/d/13uenVk6Z2QOlDOwcfOafaNUF_7-JB7t36ugd9JoJo_8/edit (2025-02-26) | partially_done | Hackathon result (LW 2025-07-06); untrusted-vs-untrusted debate open | 2 |
| RW-7 | Human backdoor auditing with tool ablations | Tracy; https://docs.google.com/document/d/15yK9S8SWLH2ag6vtT3HnEVR7e746muII6KuASStV6FM/edit (2025-02-26) | partially_done | 2606.05647; ASB. Needs human subjects. | 1 |
| RW-8 | Science of training trusted monitors (T-written to U-written attacks) | Bhatt; https://docs.google.com/document/d/1ngeZtpjoNb7VLNnn81Rdq9A2zMm0wSKDCYwEKsHxvZQ/edit (2025) | partially_done | Gleipnir (2611.35673); family overfit (2607.06596). T-to-U controlled study open. | 4 [PE] |
| RW-9 | Control protocol transfer across settings | Kaufman; https://docs.google.com/document/d/1F9Y75LjujSm1woQcS7jPyEa1b3HPkprdtLMhsWiNoqg/edit (2025-06-05) | partially_done | Async Control (2512.13526); SCE (2610.31593). Protocol-level non-i.i.d. split open. | 3 [PE] |
| RW-10 | Collusion: redaction/paraphrase Pareto frontier | Stastny; https://docs.google.com/document/d/1-wNuNIksFefbD69xbMLZdghI78hS0n_v4xb8HGk4uqI/edit (2025-06-05) | partially_done | 2602.20628; 2610.30582. No explicit frontier study. | 3 |
| RW-11 | Monitor decoupling (monitor is a LoRA of the policy) | Clymer; https://docs.google.com/document/d/19BXFP1N_5cwy47x2OE4mdWGvxDFCAMza7kwBGqLI2xo/edit (2025) | partially_done | 2610.30582 fixes collusion after it is caught. Decoupling methods not benchmarked. | 4 [MD] |
| RW-12 | Untrusted monitoring deep dive; RL collusion; test-time honeypots | Shlegeris; https://docs.google.com/document/d/1UpplnhpqlWXVcylqIwY64R1jNUy1eYXClddyIP5XETU/edit (2025-06-06) | partially_done | Screwtape; 2611.34934. No RL-trained collusion. | 4 [PE] |
| RW-13 | Elicitation without learning; incapable-model controls | Greenblatt, Roger; Clymer; https://docs.google.com/document/d/18w9Jlmr5XLdx6LARMJ8YApEBgi8xFs8GAr_ulbxzAlA/edit (2024-10-25 / 2025-02-26) | partially_done | Grafting (2608.29458). False-positive controls missing. | 3 [EA] |
| RW-14 | Password-locked reasoning models: SFT/RL unlock mix, scaling | Roger; https://docs.google.com/document/d/1LJUrFq3IGsrh63-vGedcAzphniDUwkNlzYC_xNf61Dg/edit (2025-03-24) | partially_done | 2604.22082; 2604.28182. No trace-source or scaling grid. | 4 |
| RW-15 | Project Euler sabotage: audit vs solve time | Hebbar; https://docs.google.com/document/d/1Wz6wESnchnxz0_rZAXrQwMniZb6sEUe5hVsbIoN3c5Q/edit (2025-06-16) | open | ASB is the closest work; too hard for 4-14B models | 2 |
| RW-16 | Basic science of synthetic-fact SDF | Greenblatt; https://docs.google.com/document/d/1syXEa3vE78QZw7VzdJQ-N67Dzqa0VoVFPj8tszDVlqk/edit (2025-03-18) | not checked | See AF-66 | 3 est. [AO] |
| RW-17 | Synthetic inputs indistinguishable from real | Greenblatt, Perez; https://docs.google.com/document/d/1F6_gOilm-fgaOWZ5yy3Y8MYKrXnsrS5Zom7m7wlhOoU/edit (2024-06-09) | not checked | See AF-52 and AF-53 | 3 est. [EA] |
| RW-18 | Ridges and tripwires: train against some probes, held-out probes catch drift | Clymer; https://docs.google.com/document/d/1o4I0rnG-KDGxK6gsEerBh2OUgU4odrTW24KtZSU0ylw/edit (2025) | partially_done | Held-out monitor spillover (LW 2026-07-29); 2609.38645. The full loop is open. | 5 [PE][MD] |
| RW-19 | Memetic spread of misaligned values through memory | Mallen; https://docs.google.com/document/d/1wsUFi7ttvR-L9RMN9OLNYbNv9Do822Q_7D5IjuzptUo/edit (2025-06-05) | partially_done | 2610.04083 (prompted). No trained open-weight organism. | 3 [SH] |
| RW-20 | Stronger malign inits: probe-invisible password locks | Hebbar; https://docs.google.com/document/d/1RqlKdQ_IgpsW8vQcKIkz65cmHgOSIra_LmqWCbztYZc/edit (2025-06-16) | partially_done | Locks are single-axis (2608.29461). Adversarial probe-removal lock not tried. | 5 [PE][AO] |
| RW-21 | Sandbagging analogy: harmful answers without ground-truth SFT | Stastny; https://blog.redwoodresearch.org/p/two-proposed-projects-on-abstract (2025-07-04) | open | No results found | 3 |
| RW-22 | Train a reward hacker on k caught hacks: does it generalize? | Stastny; same post (2025-07-04) | partially_done | 2609.14998; 2611.05358. No k-sweep. | 5 [MD] |
| RW-23 | Does training against caught misbehavior make models sneakier? | Clymer; https://docs.google.com/document/d/1VWNXr7lyIqUdfbUtMKKUDtGzFyfD70B1-q_Op_8UanM/edit (2025-02-25) | partially_done | 2611.09828 and GRAFT show evasion. Propensity-flip hypothesis untested. | 5 [PE][MD] |
| RW-24 | Few-shot catastrophe prevention benchmark (monitor vs policy training) | Clymer; https://docs.google.com/document/d/16jpnFHFgU1KlBDJoYHU-x0u8yALoP19Pq_CzMrPU4Kg/edit (2025-02-25) | partially_done | 2610.30582; 2609.36049. No iterated loop. | 4 [PE] |
| RW-25 | Natural reward-hacking generalization organism | Mallen; https://docs.google.com/document/d/1GkpPKeZoAIBbC2a8kErFWY_H88hJtBgBcJwt63vcf7M/edit (2025) | partially_done | AISI open repro (LW 2026-03-30); score-seeking (Redwood 2026-11-02) | 4 [AO] |
| RW-26 | How pure reward seekers generalize | Mallen; https://docs.google.com/document/d/1k4DFAYN27W8SS3FtPCIP0GAv-p0YsL5Y9CdMW_6Nye4/edit (2025-06-11) | partially_done | Reward seeker (closed model); no open replication | 4 [EA][AO] |
| RW-27 | Reward-hacking detection benchmarks; red-teaming as stand-in for RL | Greenblatt; https://docs.google.com/document/d/1ph-9fM1jhtiTiihz0DemAShOnVMaCzxnfDGn6ne2yoo/edit (2025-06-13) | partially_done | RH-Detect (2610.10947); TRACE. Stand-in not validated. | 5 [PE] |
| RW-28 | When RL changes terminal preferences (linter test) | Greenblatt; https://docs.google.com/document/d/126Arg7EvYoJaPXBI_4kKLutQGllnYnZjeHGZKtvz4L4/edit (2025-06-09) | open | No linter-style experiment | 4 [MD] |
| RW-29 | Add-one-in finetuning to understand behavior | Greenblatt; https://docs.google.com/document/d/1fSaw3NArDj2ndbem96V4E7x4hAlEaqrrBawjf0wNQ-A/edit (2025-06-08) | not checked | — | 4 est. [MD] |
| RW-30 | Decode opaque reasoning (neuralese, steganography) | Greenblatt; https://docs.google.com/document/d/1r0grvjYW89xrFgGtUENY0rSaEs--LIVJi0E-TsmPzAc/edit (2025-03-29) | not checked | — | 3 est. [JC] |
| RW-31 | Consistency lenses | Roger, Greenblatt; https://docs.google.com/document/d/18Tx15KImSJ-ZO_2uvv_hPOVG5yqR0uF_nUWFicJHy2k/edit (2025) | not checked | Compare NLAs and J++ (AF-26, AF-27) | 3 est. [JC] |
| RW-32 | Imitative-generalization architecture | Greenblatt; https://docs.google.com/document/d/158pl5NnL4M2TMAf0vZt9zul62U0dc6YUgRHWBOE-dhM/edit (2025) | not checked | Described in the doc itself as high variance | 1 est. |
| RW-33 | Safe distillation using teacher and student internals | Greenblatt; https://docs.google.com/document/d/1vfm9qk3HLQ3fX2p9GVself7sBxihAApCPI6jp2odCSQ/edit (2025-02-16) | partially_done | DFI/DFC (2610.11012). No internals-based catch. | 3 [MD] |
| RW-34 | Hardening fine-tuning APIs against covert malicious finetuning by an untrusted AI | Stastny; https://docs.google.com/document/d/1q1Y9FEQLtwNWF1eeCVo5BVJwp7Cjv6r7xFfRDgnI9Xw/edit (2025-05-14) | partially_done | 2510.16255; automated EM search; homeopathic learning. No full control eval. | 4 [MD] |
| RW-35 | Alignment-faking extensions: no-CoT gap, predictive traits, salient facts | Roger et al.; https://www.lesswrong.com/posts/y5EniHFSpNxhLbmq6/how-to-replicate-and-extend-our-alignment-faking-demo (2024-12-19) | partially_done | 2506.18032, 2605.27681, VLAF. No-CoT mechanism open. | 4 [WB][EA] |
| RW-36 | Swap a deployed coding agent for a stealthily malign one | Greenblatt, Stastny; https://www.lesswrong.com/posts/wwshEdNhwwT4r9RQN/7-tractable-directions-in-ai-control (2025-04-28) | partially_done | 2606.05647; Auto Mode. Needs human subjects. | 2 |
| RW-37 | Data poisoning, secret loyalties, poisoned RL environments | Greenblatt, Stastny; 7+ directions (2025-04-28) | not checked | See RW-72 and AF-45 | 3 est. [AO] |
| RW-38 | Steganography: capability, RL induction, countermeasures | Greenblatt, Stastny; 7+ directions (2025-04-28) | not checked | See RW-66 | 3 est. [JC] |
| RW-39 | Exploration hacking: SGD updates, long tasks, fuzzing internals | Greenblatt; https://blog.redwoodresearch.org/p/notes-on-countermeasures-for-exploration (2025-04-04) | partially_done | 2604.28182 (CoT-dependent organisms). Stealthy organisms open. | 4 [MD] |
| RW-40 | How much control do models have over their internals? (probe sabotage) | Greenblatt; https://blog.redwoodresearch.org/p/an-overview-of-areas-of-control-work (2025-04-09) | partially_done | Activation control benchmark (2608.21664); Neural Chameleons (2512.11949). Learned vs elicited untested. | 5 [PE] |
| RW-41 | Self-recognition and Schelling coordination | Greenblatt; overview (2025-04-09) | not checked | — | 2 est. |
| RW-42 | Control experiments in real usage ("evil Claude Code") | Greenblatt; overview (2025-04-09) | not checked | — | 2 est. [SH] |
| RW-43 | Improve BashArena: sandbox-resistance, auto side tasks, scoring | Kaufman, Lucassen; https://blog.redwoodresearch.org/p/basharena-and-control-setting-design (2025-12-18) | partially_done | LinuxArena covers much of this; automatic side-task generation open | 3 |
| RW-44 | Simulated control evals: train in simulation, sim-to-real, colluding simulators | Olmo, Zhang, Tracy; https://blog.redwoodresearch.org/p/simulated-control-evaluations (2026-10-23) | partially_done | Probes perform realistically in simulation (LW 2026-11-14). No RL in simulation. | 4 [EA][PE] |
| RW-45 | Screwtape: CoT attacks, closed loop, simulation | Kozhevnikov, Tracy; https://blog.redwoodresearch.org/p/screwtape-adversarial-transcript (2026-10-16) | partially_done | Auto Mode; 2611.34934. No automatic closed loop. | 3 [PE] |
| RW-46 | Use LinuxArena for control research | Tracy et al.; https://blog.redwoodresearch.org/p/introducing-linuxarena (2026-04-20) | resource | Open invitation | 3 est. |
| RW-47 | Retry protocols leak information to attackers | Lucassen, Kaufman; https://blog.redwoodresearch.org/p/retrying-vs-resampling-in-ai-control (2026-05-29) | open | No follow-up; needs frontier attackers | 2 |
| RW-48 | Do logit-linear ROCs hold for stronger attackers? (fat tails) | Staley, Bhatt, Stastny; https://blog.redwoodresearch.org/p/logit-rocs-monitor-tpr-is-linear (2026-04-12) | open | Untested | 3 [PE] |
| RW-49 | Which training features grow eval awareness and gaming? | Pan, Greenblatt; https://blog.redwoodresearch.org/p/sonnet-45s-eval-gaming-seriously (2025-10-30) | not checked | Direct match | 5 est. [EA] |
| RW-50 | Properly elicit CoT controllability | Jose; https://blog.redwoodresearch.org/p/cot-controllability-evals-seem-very (2026-09-11) | partially_done | 2610.40939; 2611.21799. No RL upper bound. | 4 [JC] |
| RW-51 | CoT monitorability stress tests and evasion transfer | Greenblatt, Westover, Finnveden; https://blog.redwoodresearch.org/p/proposal-for-tracking-the-effects (2026-09-10) | not checked | Same structure as PE, applied to CoT | 5 est. [PE][JC] |
| RW-52 | Filler tokens and single-forward-pass reasoning | Greenblatt; https://blog.redwoodresearch.org/p/recent-llms-can-use-filler-tokens (2025-12-22) | partially_done | 2607.03502; effect mainly in frontier-scale models | 2 |
| RW-53 | Improve AI auditors of research sabotage | Shenoy; https://www.lesswrong.com/posts/qKYx5NRsMcyadY8Bk/concrete-directions-for-preventing-ais-from-sabotaging (2026-12-01) | not checked | 4 days old | 4 est. [SH][AO] |
| RW-54 | Train naturalistic saboteurs | Shenoy; same (2026-12-01) | open | All existing organisms are engineered | 4 [AO] |
| RW-55 | Turn oversight into a training signal against sabotage | Shenoy; same (2026-12-01) | not checked | — | 2 est. |
| RW-56 | Incriminate saboteurs with false facts and consistency checks | Shenoy; same (2026-12-01) | not checked | — | 2 est. |
| RW-57 | Auditing Sabotage Bench: more attackers, codebases, greenfield work | Gan et al.; https://arxiv.org/abs/2604.16286 (2026-04-17) | partially_done | Greenfield covered (2611.21832). Attacker diversity open. | 3 [SH] |
| RW-58 | Training-based control against sandbaggers: 3-outcome scoring, off-distribution | Ryd et al.; https://arxiv.org/abs/2604.22082 (2026-04-23) | open | No follow-up | 4 [EA] |
| RW-59 | Defeat robust-to-training organisms | Westover et al.; https://blog.redwoodresearch.org/p/advice-for-making-robust-to-training (2026-05-28) | partially_done | PEARL (2611.05358). No bake-off. LoRA organisms are less robust. | 4 [AO] |
| RW-60 | Robustness checks (high LR) for model organisms | Xu; Prasanna et al.; https://www.lesswrong.com/posts/mu7eJdesBkKuBycnY/sleeper-agent-backdoor-results-are-messy (2026-04) | partially_done | No standard protocol | 4 [AO] |
| RW-61 | Distillation double bind: incrimination vs capability transfer | Westover et al.; https://blog.redwoodresearch.org/p/the-distillation-double-bind-distilling (2026-06-18) | partially_done | DFI requires a shared base (2610.11012) | 4 [MD] |
| RW-62 | Alignment-faking CTFs with white-box detection | Clymer (MATS); https://www.lesswrong.com/posts/jWFvsJnJieXnWBb9r/alignment-faking-ctfs-apply-to-my-mats-stream (2025-04-04) | not checked | Program call; see RW-63 | 5 est. [WB][MD][AO] |
| RW-63 | Model-organism testbed v2: diverse and scaled | Clymer; https://www.lesswrong.com/posts/p6tkQ3hzYzAMqDYEi/lessons-from-building-a-model-organism-testbed-1 (2025-11-17) | partially_done | No scaled v2 | 3 [AO] |
| RW-64 | Weight-diff interpretability; monitor training runs in weight space | Roger et al. (MATS); https://www.lesswrong.com/posts/HYTbakdHpxfaCowYp/steering-language-models-with-weight-arithmetic (2025-11-11) | open | Only DIT (2510.05092) predates it | 5 [MD][PE] |
| RW-65 | Overthinking (reasoning-weight amplification) beyond Qwen3-VL | Hopkins, Khullar, Roger (Fellows/MATS); https://www.lesswrong.com/posts/7iKpyEMxTvxrTKxeT/overthinking-amplifying-reasoning-weights-makes-models (2026-08-09) | open | No follow-up | 5 [MD][WB] |
| RW-66 | Monitor robustness to ciphers and style shifts | Roger et al. (Fellows); https://www.lesswrong.com/posts/Lz8cvGskgXmLRgmN4/current-language-models-struggle-to-reason-in-ciphered (2025-10-14) | partially_done | Monitor jailbreaking (2609.31121). No benchmark. | 4 [JC][PE] |
| RW-67 | Continual RL silently trains against blocking monitors | Mallen; https://blog.redwoodresearch.org/p/continual-learning-might-make-your (2026-09-25) | open | 2611.09828 uses penalties, not blocking | 5 [PE] |
| RW-68 | Sample efficiency: training the policy vs training activation monitors | Westover; https://www.lesswrong.com/posts/oHAGT7cGMjh9fGwYN/theoretical-predictions-on-the-sample-efficiency-of-training (2026-01-10) | partially_done | Each side studied separately; no head-to-head | 5 [PE] |
| RW-69 | List and evaluate training-based control techniques | Westover; https://www.lesswrong.com/posts/mDcHzdoxB6sh3w2zG/five-approaches-to-evaluating-training-based-control (2026-04-18) | not checked | — | 3 est. |
| RW-70 | Reward-hacking interventions (add-don't-replace LoRA etc.) | Mallen; https://www.lesswrong.com/posts/spZyuEGPzqPhnehyk/a-quick-list-of-reward-hacking-interventions (2025-06-10) | not checked | GRAFT implements a related idea | 4 est. [MD] |
| RW-71 | Make scheming more likely, to study it | Greenblatt; https://blog.redwoodresearch.org/p/prospects-for-studying-actual-schemers (2025-09-19) | not checked | See 2610.26551 | 3 est. [AO] |
| RW-72 | White-box detection of narrow secret loyalties | Lamerton, Roger; https://www.lesswrong.com/posts/EzdgPbewjeTNHA5F3/narrow-secret-loyalty-dodges-black-box-audits (2026-04-22) | partially_done | Hackathon repos (not peer reviewed); technical report (LW 2026-11-21). Controlled audits open. | 5 [WB][MD][AO] |
| RW-73 | Mechanism of self-attribution bias in monitors | Khullar et al.; https://www.lesswrong.com/posts/Y4rFNoLaCd7GwdpZj/self-attribution-bias-when-ai-monitors-go-easy-on-themselves (2026-03-06) | open | Behavioral work only | 4 [MD] |
| RW-74 | MonitoringBench to LinuxArena; persuasion and calibration fixes | Tracy et al.; https://www.lesswrong.com/posts/2YyEQhFRyaBCgfRWd/introducing-monitoringbench (2026-06-21) | partially_done | LaStraj; FIBS probes. No persuasion training. | 4 [JC] |
| RW-75 | Split attacks across compactions: data scale, natural attacks | Gigurtsis et al.; https://www.lesswrong.com/posts/s9fmXPbbsBbBK6TZi/catching-split-attacks-across-compactions-in-long-context (2026-10-19) | partially_done | Context rot (2605.12366). No larger dataset. | 3 [SH] |
| RW-76 | Ctrl-Z: cost-centred protocols, template-free attacks, long trajectories | Bhatt et al.; https://arxiv.org/abs/2504.10374 (2025-04-14) | partially_done | 2605.26047; LinuxArena. Cost as an objective is least covered. | 3 [PE] |

---

## 5. Top 12 for this reader

These are ranked by fit, by how open the problem is, and by whether it is feasible at 4-14B on about $10k. The tags show which of the reader's directions each item overlaps.

1. **RW-40 + AF-37: learned vs elicited probe evasion, against a production-style cascade.** [PE][MD]
   - Prompted baseline: the Activation Controllability Benchmark (2608.21664).
   - Then GRPO evasion (reward = task minus probe score), with transfer to held-out layers, aggregations, SAE monitors and J++.
   - Then attack the AF-37 cascade (EMA probe → LLM classifier) end to end.
   - Finally, model-diff the evading LoRA and ablate the mechanism.
   - Two named gaps answered at once: Anthropic's "did not test adaptive adversarial robustness" and Greenblatt's "can models sabotage probes".
2. **RW-18 + RW-27: ridges and tripwires.** [PE][MD]
   - Sweep gradient steps against "ridge" probes and an LLM judge on an RL-implanted deceptive organism.
   - Track held-out "tripwire" probes (other layer, architecture or data; SAE detector).
   - Add Screwtape-style red-teaming as a cheap stand-in, and test whether it predicts real RL evasion (RW-27's unvalidated claim).
3. **AF-10: off-policy to on-policy probe gap for RL-emergent misbehavior.** [PE]
   - Use Obfuscation-Atlas-style RLVR coding hacks at 4-8B.
   - Compare probes trained on synthetic, prompted and "incentivised" data.
   - Then RL against one probe and measure transfer.
4. **RW-67: continual RL vs blocking monitors.** [PE] Online GRPO under defer-to-trusted, with blocked trajectories held out. Measure monitor recall decay and the intervention reward gap; compare online monitor retraining. This is the deployment framing of the core PE result.
5. **AF-35 + RW-64: catch and undo evasion with neuron-basis and weight-space diffs.** [MD][PE]
   - Neuron diffs of SFT-LoRA vs RL-LoRA vs longer-trained evasion organisms. Its stated limitation is that it was tested only on short finetunes.
   - Weight-space cosine to contrastive trait vectors logged during GRPO, to see whether it gives early warning before behavioral evals.
   - Revert the flagged neurons or directions to undo the evasion.
6. **AF-41 (GRAFT) + RW-23: localize instead of penalize.** [MD][PE]
   - Qwen3-8B on Countdown-Code with GRAFT using an LLM-judge monitor, compared against a penalty baseline and inoculation prompting.
   - Model-diff the FORGET vs RETAIN adapters.
   - Directly tests whether training against caught hacks yields sneakiness or removal.
7. **AF-31 + AF-30: open RL-trained auditor environment.** [AO][WB][SH]
   - Qwen3-8B/14B auditor; pairwise-judge reward plus benign calibration targets.
   - Targets are the reader's RL-implanted LoRA organisms.
   - Add white-box tool actions (neuron diff, SAE, NLA) to test whether RL closes AuditBench's tool-to-agent gap.
   - Introspection adapters with a GRPO calibration stage serve as a baseline auditor.
8. **RW-72 + RW-65: white-box vs black-box on released open organisms.** [WB][MD][AO]
   - Secret-loyalty organisms with matched clean-finetune controls; hackathon work showed controls are the key confound.
   - Methods: Overthinking-style weight amplification, crosscoder/SAE diff, and Petri at a matched budget.
   - Then RL-train the organism to evade the diff detector.
9. **AF-60 / RW-58 + RW-49: eval awareness under capability RL.** [EA][PE]
   - Track an eval-awareness probe and verbalized awareness across GRPO checkpoints.
   - Build a sandbagger conditioned on a natural train-vs-deploy cue.
   - Test "indistinguishability" interventions (ablate or penalize the eval-awareness direction) and check whether RL routes around them.
10. **AF-25 + AF-38: J-space vs CoT coverage under pressure.** [JC][PE]
    - Port the output / CoT / output-or-CoT monitor design to Qwen3-8B/14B, adding a J-lens/J++ readout monitor.
    - GRPO the model to obfuscate CoT against the CoT monitor, and test whether the J-space signal survives.
    - Also test whether J-space monitors catch the "persuasion" cases.
11. **AF-27: NLA vs verbalized vs probe eval awareness.** [EA][JC][MD]
    - Build a small unverbalized-eval-awareness organism at 7-12B, matched to the released NLAs.
    - Compare three signals against instance-level ground truth.
    - Then GRPO-evade the linear probe and test whether the NLA still detects it.
12. **AF-58: AARs hill-climbing monitors against RL evaders.** [SH][PE]
    - Use the open AAR harness to propose and train probe ensembles and diff-based detectors against held-out evasive policies.
    - Log AAR reward hacking (2.4% cheating in the original).
    - This is the reader's self-improving-harness direction applied to their own evasion testbed.

Near misses: RW-68 (policy vs monitor sample-efficiency scaling law), AF-62 (diff-evasive finetunes vs auditors), RW-20 (probe-invisible password locks), AF-11 (weak-model-surprise anomaly flag), RW-11 (monitor decoupling via LoRA diffing).

---

## 6. Implications for an Anthropic Fellows / Redwood-adjacent application

- **The reader's agenda is squarely in the stated areas.**
  - Fellows areas include model organisms, interpretability, and adversarial robustness and AI control.
  - The 2026-12-03 interp priorities name white-box monitoring stress-tested by covert-misalignment organisms, plus mechanistic localization tied to generalization, and invite outside work.
  - Redwood's proposals RW-1, RW-18, RW-20 and RW-40 ask for almost exactly the probe-evasion and transfer study.
- **Selection rewards execution, not credentials.** The 2026 page stresses coding, use of Claude, progress on ambiguous problems, and shipping. The strongest signal is therefore one public, workshop-quality result with released code and organisms, e.g. #1 or #2 above, before applying.
- **Frame the pitch by naming the open problem.** Cite the exact sentence:
  - AF-37: "We did not test the adaptive adversarial robustness of these methods...";
  - AF-10: "activation monitors are not robust to distributional shifts";
  - RW-67 or RW-18.
  Then show the gap is still open as of December 2026; section 4 gives the evidence.
- **Pick 2-3 mentors whose work you extend:**
  - Marks / Wang: auditing, AuditBench, RL auditors.
  - Lindsey: white-box monitoring, J-space, introspection.
  - Hubinger / MacDiarmid: reward-hacking organisms.
  - Roger: cheap monitors, Overthinking, secret loyalty. He co-authors with Redwood, so he bridges both groups.
  The Residency page is the current mentor list.
- **Budget fit.** Fellows compute is about $15k/month, more than the reader's whole budget. Pitch the open-model pilot as the de-risked first stage and the scaled version as the Fellows project.
- **Redwood route.** Redwood points fellowship applicants to MATS and Astra. Practical entry points:
  - contact the LinuxArena and Screwtape owners (Tyler Tracy mentors external fellows);
  - pick up Clymer's testbed invitation (RW-63);
  - use the secret-loyalty organisms (RW-72).
  Redwood favors fast empirical iteration and says compute is not its bottleneck.
- **Timing.** The January-cohort deadline (Oct 18) has passed. Check the Greenhouse JD (blocked here) for the next rolling date. Plan a workshop submission (ICLR 2027 workshops) as the public artifact to cite.
- **Caveats to respect.**
  - Redwood's robust-organism advice: LoRA organisms are less robust than full fine-tunes, and high learning rates can defeat organisms (RW-59, RW-60). Include these checks so diffing results are not artifacts.
  - The hackathon finding that probes separate even two clean seeds means every diffing or probe claim needs matched clean-finetune controls.

---

## 7. Inaccessible sources

- **job-boards.greenhouse.io/anthropic/jobs/5183044008** (Fellows JD: current stipend, locations, interview process, next cohort date): proxy 403 / DNS not allowed.
- **jobs.ashbyhq.com** (Redwood job descriptions): host not allowed.
- **matsprogram.org stream pages** (Redwood streams): host not allowed. Mentor and stream details above are search-snippet only (*unverified*).
- **export.arxiv.org API**: rate-limited (429 / "Rate exceeded"). There was no systematic sweep for "Anthropic Fellows" affiliations; Fellows status was taken only from explicit labels and the Residency list.
- **api.github.com / github.com issues** (ControlArena issues; the J++, AAR, W2S and long-context-monitoring repos): API not enabled for this session / 403. Repo contents are not inspected.
- **docs.google.com**:
  - export?format=txt redirects to googleusercontent.com, which is blocked. The catalog pass used /mobilebasic instead.
  - Later status checks could not reopen the docs (RW-12, RW-14, RW-15, RW-18, RW-20, RW-23). Their scope comes from the catalog pass; RW-11 was read via the Google Docs connector.
- **aclanthology.org**: blocked. An EMNLP-2026 Findings paper relevant to AF-37 was not opened.
- **neurips.cc / icml.cc virtual pages**: unreachable. These are *unverified*:
  - "Verbalizable Representations Emerge before Workspace Functions" (AF-25);
  - "AI Control for Sandbagging on Fuzzy Tasks" (AF-61);
  - "Enhancing Monitoring in AI Control through Trusted Debate" (RW-6);
  - ICML abstract 70357 (AF-50).
- **huggingface.co**: unreachable. The availability of these is unconfirmed:
  - the secret-loyalty organisms (RW-72);
  - the MonitoringBench dataset (RW-74);
  - the J++ lenses (AF-26).
- **Items seen only via search snippets** (not opened):
  - a November 2026 GRAFT small-model reproduction (AF-41);
  - a METR CoT fine-tuning post and an OpenAI lifecycle study (RW-50);
  - SafeAdapt (AF-68);
  - "brittle model organisms obstructs deception elicitation work" (AF-54).
