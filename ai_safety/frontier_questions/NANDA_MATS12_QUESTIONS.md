# Neel Nanda MATS 12.0 stream: research questions, taste, and mapping to our directions

## 1. Provenance

- Source: Google Doc "Copy of Neel Nanda MATS 12.0 Stream - Admissions Procedure + FAQ" (Drive ID `1EjhpBuTIyWHPf9AsrNcjRvHfZF_UojbsSiv64AT1Doo`), read 2026-12-05. The copy came back complete (about 126k characters, ending with the IP FAQ), so the original doc was not needed.
- This is the stream doc for **MATS 12.0, Winter 2026-27** (applications were due Sept 4, 2026; exploration phase Sept 28 to Oct 30; research phase Jan 19 to Apr 10, 2027). Author: Neel Nanda, who leads the GDM mech interp team.
- Relevant tabs: "How my research interests have changed", "Suggested Research Problems", "What does a good application look like?", "Common Mistakes", and the past-application examples.
- **About the requested sections:** the doc has **no** sections titled "pragmatic interpretability", "auditing", "probes/monitoring", "eval awareness", "CoT" or "reasoning models" as such. Those topics appear inside other sections: Model Forensics (eval awareness, auditing agents), Model Biology > Reasoning Models (CoT), Applied Interpretability > Monitoring (probes), and Basic Science (reasoning models). Pragmatic interpretability is the framing he uses throughout, with a link to his "A Pragmatic Vision for Interpretability" post. The section labels below are the doc's own headings.
- All questions below are paraphrased. Quotes are 25 words or fewer.

---

## 2. Research questions and problems, by category

### 2.0 Framing: how his interests changed ("How my research interests have changed")
- Shift 1: within interp he is "fairly pessimistic about ambitious reverse-engineering". He wants interp that "tries to do something useful, measured against baselines, on models and problems that matter (or are good proxies…)".
- Shift 2: he is now also interested in safety research that is only loosely related to interp, as long as it "involve[s] needing to do good science, have empirical feedback" and has a plausible path to reducing x-risk. Named areas: science of model character, model forensics, science of post-training, alignment training, science of generalization.
- Changes since MATS 10.0: the application task is now "an interesting AI safety research problem of your choice". Interp projects are still welcome, and the problem list has been "heavily revised".
- Interp methods he names as exciting: model biology, generally useful techniques "(e.g. J-Lens)", and applied interpretability ("rigorously doing useful things with interp").

### 2.1 Model Forensics (headline section)
Definition: when a model takes a sketchy action, work out why. Was it real misalignment, or something benign like confusion? (Model Forensics paper, arXiv 2606.26071.)
- **F1. Deep-dive forensics.** Take one real instance of sketchy behavior (settings from the forensics paper, the task-gaming post, Transluce weird-chat, SWE-chat) and reach a rigorously supported conclusion about what drove it. Studying a transcript on a different model is acceptable only if resampling with that model recreates the behavior.
- **F2. Cases where the simple methods fail.** In the paper, reading the CoT and running precise counterfactual edits worked best. He wants settings where the model acts "plausibly deceptively and this does *not* work". Can CoT resampling or internals-based methods do better there?
- **F3. Automated forensics agents.** Build an agent that does forensics, starting from Anthropic's auditing agents or Petri.
- **F4. SDF for forensics.** Use synthetic document finetuning to plant false facts and use them to do better forensics (arXiv 2607.18966). "How useful is this? How well does it work? What else can you do with it?"
- **F5. Eval awareness in open models.** Characterize "eval awareness in the best open source models" (see the post on verbalized eval awareness inflating measured safety).
  - F5a. How well does steering against eval awareness work? What are the side effects? "Should we trust this in a real eval?"
  - F5b. How well can probes detect it in real models? "If we ran this over evals where only 1% showed eval awareness, would we just get tons of false positives?"
- **F6. Weird but benign behavior.** Deep dives into odd behavior that is not necessarily misaligned (for example, 9.8 > 9.11), ideally ending in a fix.

### 2.2 Model Biology > Reasoning Models (CoT)
- **R1. CoT faithfulness as a safety strategy.** Find evidence for or against "just read the CoT".
  - R1a. What can examples of unfaithful CoT teach us (Arcuschin et al.; Chen et al.)?
  - R1b. Create situations with suspicious reasoning, for example "training the CoT to be distorted, or telling it that its chain of thought is being monitored". Does the model still do the bad behavior, just without suspicious reasoning? How complex can that behavior get?
  - R1c. "I would love to see someone use synthetic document fine-tuning to train a model to believe that it should have unfaithful chain of thought", and then interpret what is happening.
  - R1d. Design monitors or metrics that check whether the CoT tells us what we think it does.
  - R1e. Detect when the CoT was causally important for the answer. This is subtle: editing the CoT pushes the model off-distribution.
  - R1f. Separate the different kinds of unfaithfulness: rationalizing a preset answer, unacknowledged hint use, illogical shortcuts in proofs, last-minute answer flips.
- **R2. Thought anchors and resampling.** Use the sentence-level resampling paradigm: extend it, apply it to find something new, or find its limits.
- **R3. Steganography.** Can a model encode information in its CoT? Can we train a model to reason in a way we don't understand, then decode it with interp? It only counts if the CoT is needed for the task: "needs to allow the model to do tasks it couldn't do without a chain of thought".

### 2.3 Model Biology > Interesting phenomena
- **P1. User models.** What else do LLMs represent about the user, how do they infer it, and how does it shape behavior? Do they track dynamic attributes (emotion, what the user knows)? Stretch goal: do they try to manipulate those attributes?
- **P2. Out-of-context reasoning and emergent misalignment.** Is "single direction plus the general solution is more efficient" the whole story? Why are some solutions easier to learn? Does this show up in real use? Also: what is SDF actually doing, and how robust is it?
- **P3. Concept representations.** Truth probes that generalize to real situations; deception probes; how uncertainty is represented; "Why on earth is there a misalignment direction?"; how eval awareness is represented ("Nemotron 49B seems like a good model to study here").
- **P4. Conflicting information.** How do models resolve conflicts between instructions, goals, prior knowledge and context?

### 2.4 Model Biology > Circuit analysis
- **C1. Attribution graphs.** Are they pragmatically useful? Can they find things that guess-and-check cannot? When does their precision matter?
- **C2. Baselines.** Push simple guess-and-check methods further: automated, scaled probing over layers and positions; scaled CoT reading and aggregation (Docent); best practices for behavioral prompting.
- **C3. Automation.** Automate hypothesis generation (LLMs guessing causal graphs, reading attribution graphs) and validation (auto-designed probes, interventions, OOD inputs).

### 2.5 Model Biology > Objectively Measuring Interpretability
- **M1. Eliciting latent or secret knowledge.** Beat prior black-box and white-box methods on the taboo-word models (Gemma-2-9B taboo collection on HF).
- **M2. Understanding-based downstream tasks.** Find other objective tasks that test whether we actually understand a model.

### 2.6 Model Biology > Model Diffing
- **D1. Black-box diffing agents.** He says these work "surprisingly well". He "really liked the idea of introspection adapters". There is room to do better and to find real use cases.
- **D2. Diffing for alignment training.** Use diffing to find what changed in alignment training and to find dataset bugs. "Can you improve character training or model spec midtraining?"
- **D3. Narrow-finetuning traces.** Why does narrow finetuning leave readable traces in activation differences? "Is that diff vector just a bias term… or something deeper?"

### 2.7 Science of Model Character
- **MC1. Character deep dives.** Explain striking results, for example value leakage (arXiv 2607.14345). Where do values intervene? Can the model be made to disclose them, or the effect be switched off? Is there a causal linear direction behind it?
- **MC2. Value rankings.** Do they predict behavior, and where do they come from? Do models follow their stated principles or constitutions?
- **MC3. The assistant axis.** Where does it come from and what does it do? Can SAEs or J-Lens show what post-training changes, and how does that differ across models?

### 2.8 Improved Interpretability Methods
- **IM1. Red-teaming new methods.** Improve and red-team methods such as activation oracles, J-Lens and NLAs: use them in realistic, complex cases, look for flaws, and build evals for them.
- **IM2. J-Lens.** What can it do in practice? Do the multi-token lenses (template, oracle) fix the "crippling" single-token limitation? What is J-Lens actually doing compared with logit and tuned lens, and how much does it hallucinate? Open-source lenses cover models from Qwen 3.5 4B up to DeepSeek v4 flash.
- **IM3. Natural language autoencoders.** Do they work on tasks we care about? Can the reconstructor score description quality, for example by dropping claims that hurt reconstruction, to reduce confabulation? (The open NLA is for Qwen 3.6 27B.)
- Always compare to baselines.

### 2.9 Science of Post-training
- **PT1. Distillation and inheritance.** Students inherit "hereditary diseases" from teachers, and naive SFT filters fail. "Can you build a clean model organism of filtering failing, and find something that works?"
- **PT2. What each stage does.** Most of Gemini's safety behavior comes from SFT, not RL. What else about how pretraining, SFT and RL split the work is not what we assume? "Olmo 3 think is a good model to study here."
- **PT3. Intentional design.** Steer what training teaches: CAFT for OOD generalization, and benchmarking interventions against reward hacking during RL.

### 2.10 Alignment Training
- **AT1. SFT for deep alignment.** Extend "Teaching Claude Why": invent an SFT method that makes models substantially more aligned out of distribution. Model Spec Midtraining provides open settings. The key metric is improvement far from the training domain, measured on more than one eval.
- **AT2. Better deep-alignment evals.** Find measures "beyond the blackmail demo", plus red-teaming of constitution adherence.

### 2.11 Science of Generalization
- **G1. General versus narrow solutions.** Why is the general "misaligned persona" easier to learn than a narrow one, and does this happen in real training runs? The broader question: when two solutions fit the training data equally well, what decides which one the model learns?

### 2.12 Applied Interpretability
- **AI1. Monitoring with probes.** Probes are "SOTA for cheap monitoring on frontier models for detecting misuse". How can they be improved? Two named weak spots: information spread across tokens, and long contexts "with lots of room for false positives" (start from Kramar et al., arXiv 2601.11516).
- **AI2. Prompt injection.** Use the "roles" theory to build interventions that make models robust to prompt injection, for example a constant vector that depends on the turn or context.
- **AI3. Other techniques:** conditional steering (steer only when a probe fires), training-data attribution (debugging, data filtering; he warns it is hard to pick up in 20 hours), and new uses of abliteration.

### 2.13 Basic Science (lower priority, but still listed)
- **BS1. Inside reasoning models.** Why are CoT edits immediately self-corrected, and can we stop it? Is token-forcing enough? How do RL-trained models differ from models distilled from them (QwQ vs an R1 distill)?
- **BS2. Steering fine-tuning (CAFT).** Find other places to apply it.
- **BS3. Filler tokens.** Why do filler tokens help? What algorithm runs, and does it actually use the parallelism? (DeepSeek v4 flash has J-Lens.)

### 2.14 Novelty
- New ideas or applications of interp that he did not expect to work. His example is steering fine-tuning without changing the data.

---

## 3. His "good project" criteria and anti-preferences

### What he rewards
1. **Teaches him something new.** "My ideal application is one that teaches me something new." The claim does not have to be big, but it must not be obvious without evidence.
2. **Useful against baselines, on models and problems that matter.** Fancy methods have to beat prompting, CoT reading, linear probes and random-vector controls.
3. **Simplicity first.** Try the obvious thing first, such as prompting or a probe. "Each piece of complexity in the project should be there for a reason."
4. **Skepticism and sanity checks.** "Most research results are false, especially the exciting ones." He likes it when he thinks of a confound and the authors have already checked it. Well-analyzed negative results count.
5. **Cheap controls.** For example: "fine-tune on random data, replace your vector with a random one, compare against 'just ask the model'". Check that the phenomenon replicates in your own setup before building on it.
6. **Prioritization.** Go deep on one or two insights. Avoid both rabbit holes and spreading too thin. Pivot when a direction looks doomed.
7. **Clarity.** Clear claims and evidence put an application in his top 20%. Show randomly chosen raw examples whenever the project depends on generated data or an LLM judge.
8. **Originality and fit with his interests** are explicit pluses. A project that many others also did is less exciting.
9. **Using agents is fine, but verify their work.** He penalizes unverified agent results and LLM-written prose.

### What he is NOT excited about
- Grokking, "circuit finding for its own sake", "SAE hill-climbing/basic science of SAEs", toy models on algorithmic tasks, very theoretical work, interp during training.
- Generic projects with no twist: "showing that a safety-related concept has a linear representation", patching to locate heads or layers, "showing that chain of thought causally impacts the final answer".
- **Old models only** (GPT-2, Pythia, Gemma 2). Models too weak for the phenomenon.
- No baselines; a few cherry-picked qualitative examples; hype; overcomplicated hypotheses when a simple one hasn't been checked.
- Niche "pet interest" problems that only people in that niche would care about. Problems that are too ambitious or conceptually messy.
- Basic science "super into the weeds".

### Signals from past accepted applications
- Accepted: R1D1, a "reasoning direction" between Llama-3-8B and its R1 distill. "Not super original" but well executed, and it taught him something.
- Borderline: projects that confirm a hypothesis he already expected ("I expected it to work…didn't learn too much"), even when well executed.
- Behavioral-only work is fine, but he expects more output from it.

---

## 4. Mapping: candidate directions A–J against the doc

Likely-excitement scale: High / Med-High / Medium / Low-Med.

| Dir | Matching doc questions | Likely excitement | Reasoning tied to his criteria |
|---|---|---|---|
| **A. RL-learned probe evasion: transfer to held-out monitors** | AI1 (probe monitoring is SOTA, how to improve it), IM1 (red-team J-Lens, NLAs, activation oracles), R1b (training against a monitor), PT3 (steering RL training) | **Med-High** | Probe monitoring is his flagship applied-interp use case, and RL training against it is realistic pressure. Testing transfer to J-Lens and activation oracles also red-teams the methods he is excited about. The doc never mentions adversarial robustness or obfuscation by name. To hold his interest the result must be decision-relevant (for example, "does a held-out monitor still catch it?") and use cheap controls (a random-probe penalty, a matched-KL RL run without the probe penalty). Use current models, not old ones. |
| **B. Escape cost vs probe-direction geometry and causal necessity** | AI1, P3 (concept representations) | **Low-Med** | Risks his "basic science super into the weeds" and "linear representation" anti-patterns. It gets more interesting only as a practical predictor, for example "which probes can we trust under optimization pressure?", validated against baselines. Better as an analysis section inside A than as a standalone project. |
| **C. Label-free detection and undoing of learned evasion (diffing/forensics)** | D1 (diffing agents), D3 (narrow-FT traces), F2 (cases where simple methods fail), F3, AI3 (abliteration) | **High** | Fits both model diffing and model forensics closely. The "is it just a bias term?" question from D3 maps directly onto "is evasion a constant offset?". Required baselines: black-box diffing agents, mean activation difference, and a plain re-trained probe. |
| **D. Baseline-inflation (false-positive) attacks on monitors** | F5b (false positives at a 1% base rate), AI1 (long contexts produce false positives) | **Medium** | He cares about monitor false positives, but as a measurement and deployability problem, not an attack model. Reframing D as "how do FP rates behave under natural or optimized distribution shift?" fits him better than an adversarial framing, which could read as a niche security interest. |
| **E. Implicit pathways to evasion (SDF about monitoring, distillation from an evasive teacher, eval-awareness training)** | **R1b, R1c** (SDF so the model believes it should have unfaithful CoT, "told it's being monitored"), **PT1** (distillation inherits hereditary traits; subliminal learning as steering-vector distillation), F4, P2 (what does SDF really do) | **High** | The closest match to text he wrote himself: "I would love to see someone use synthetic document fine-tuning to train a model to believe…" E extends that from CoT to activations and adds the distillation-inheritance angle he lists under post-training. Needs controls such as SDF on irrelevant documents and distillation from a non-evasive teacher. |
| **F. Why capability RL increases eval awareness (RLVR ablations)** | F5 (eval awareness in open models), P3 (how eval awareness is represented), PT2 (what each stage does; Olmo 3 Think recommended), BS1 (RL vs distilled) | **High** | Combines his named forensics worry (eval awareness) with science of post-training, on the models he recommends. His usual cautions apply: verify that verbalized eval awareness is real, report false-positive rates, and use a controlled ablation rather than a single run. |
| **G. Label-free tracking of a concept after training moves it off a probe** | D3, MC3 (what post-training does, via J-Lens and SAEs), AI1, IM2 | **Medium** | Useful for monitoring maintenance. To excite him it needs a concrete safety concept and a comparison with the obvious baseline of simply re-training the probe. Could be folded into C. |
| **H. Auditing benchmarks with behaviors implanted by on-policy RL** | F3 (auditing agents, Petri), M1/M2 (objective tests of understanding, taboo models), D1 | **Medium** | He values objective downstream tasks (the ELK-style taboo work). On-policy RL implantation answers his realism concern better than SFT organisms. Benchmark-building alone may not "teach him something", so it needs a headline finding, such as "auditors that work on SFT organisms fail on RL organisms". |
| **I. Procedural organisms; white-box vs black-box auditing controlled for verbalization** | M1 (black-box vs white-box elicitation), F2 (when does CoT reading fail?), C2 (baselines) | **Med-High** | "Does interp beat reading the CoT once the model does not verbalize?" is the pragmatic question he keeps raising (F2). Procedural generation could become hard to read, so keep it simple and show raw examples. |
| **J. J-space monitor vs CoT monitor for sabotage** | IM2 (what can J-Lens do in practice?), R1d (CoT monitors), AI1 | **Med-High** | He asks "What can you do with it?" about J-Lens explicitly and wants new methods tested on realistic use cases. Must include a linear-probe baseline and an honest check of how much J-Lens hallucinates. The single-token limitation is a known risk. |

**Best matches overall:** E, F and C (High), then A, I and J (Med-High). B is weakest on its own.

---

## 5. Doc questions not covered by A–J that fit our profile
Profile: undergrad with RL-environment, model-diffing and GRPO skills, about $10k compute, 4–14B models.

Ranked by fit. Doc IDs refer to Section 2.

1. **Benchmarking interventions against reward hacking during RL (PT3).** Build a GRPO environment with a hackable reward. Compare interventions: probe-penalty, CAFT-style ablation, conditional steering, data or reward fixes. This plays directly to our RL-environment skills. Models: Qwen3 4B–8B and Olmo 3. Baselines: a reward-model patch and a KL change.
2. **Clean model organism of SFT-filter failure / hereditary inheritance (PT1).** Distill a trait such as sycophancy or reward-hacking tendency from a teacher, filter the data naively, show the trait survives, then test fixes (activation-based filtering, steering-vector subtraction). This is distinct from E because it is not about evasion.
3. **Why does narrow finetuning leave readable traces? Bias term or something deeper (D3)?** Use our diffing skills on several 4–14B fine-tunes. Test whether the diff vector behaves like a constant topic bias (by ablating or adding it) or carries real structure. Cheap and squarely in his model-diffing interests.
4. **Diffing to debug alignment training (D2).** Use open Model Spec Midtraining or character-training settings. Plant a dataset bug and test whether diffing (crosscoders, diffing agents, activation differences) finds it better than black-box evals.
5. **What does each post-training stage do? RL vs distillation (PT2, BS1).** Use the Olmo 3 Think checkpoints (SFT, DPO, RLVR), or train RL vs distilled students from the same base with GRPO. Check which safety and reasoning behaviors come from which stage. This partly overlaps F, so frame it on safety behaviors in general, not eval awareness.

Further options:

6. **Steganographic or distorted CoT trained with RL, then decoded with interp (R3, R1b).** The task must require the CoT. GRPO is well suited. This is CoT-level rather than activation-level, so it is not E.
7. **Eval-awareness steering side effects and probe false positives at a realistic base rate (F5a, F5b).** Partly adjacent to D and F, but not covered. This is a measurement question: run the probe over a large eval suite with roughly 1% true eval awareness.
8. **Does emergent misalignment show up in real RL runs (G1, P2)?** Train with GRPO on narrow reward-hackable tasks and measure broad misalignment and the misalignment direction.
9. **SFT method for OOD deep alignment, plus multi-eval measurement (AT1, AT2).** Open MSM settings; SFT on 4–14B is affordable.
10. **Prompt-injection robustness through role/turn-conditioned vectors (AI2).** Cheap to try; he endorsed the theory in the doc.
11. **Black-box diffing agents and introspection adapters (D1).** Improve them and find a real use case.
12. **Red-teaming multi-token J-Lens (template or oracle lens) or NLA confabulation (IM2, IM3).** Open lenses cover small Qwen models. The NLA is 27B, which is over our size budget.

Lower fit for our skills: user models (P1), filler tokens (BS3, the recommended model is 300B), attribution graphs (C1), training-data attribution (AI3, which he flags as hard).
