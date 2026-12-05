# People and Programs: who wants what, and what they look for

*Compiled 2026-12-05. Companion to [`QUESTION_BANK.md`](QUESTION_BANK.md), which uses the question IDs (T#-Q#) referenced below. The upstream extraction recorded about 140 researcher entries and about 60 program entries; this file deduplicates them. Everything here is paraphrased from sources that agent recorded as opened. Where a claim came only from a search snippet, it is marked **(snippet only)**. Neel Nanda's MATS 12.0 stream doc is handled elsewhere and is not extracted here.*

---

## Part A. Researchers

Organised by organisation. Each entry gives **what they want worked on**, then **what they look for in mentees** where a source stated it, then links.

### Anthropic

**Jack Lindsey** (Model Psychology lead; interpretability; MATS Anthropic stream; Residency mentor)
- **Wants (Dec 2026 interpretability priorities update):**
  - white-box monitoring for unverbalised misaligned reasoning, stress-tested on organisms with covert misalignment;
  - root-causing misbehaviour;
  - mechanistic localisation on native neurons and heads;
  - generalisation science, including instilling character robustly;
  - metamodels (NLAs, oracle and Jacobian lenses);
  - basic science of LLM cognition.
- He explicitly wants outside work on these.
- **Open questions from the Workspace paper:** whether the J-space exists in small models; what happens in early layers; what populates it; whether reinforced misalignment bypasses it.
- **MATS bio:** introspection, situational awareness, personas, emotions; auditing production models for deception and eval awareness.
- **Related questions:** T5-Q1/Q2/Q3, T7-Q1, T8-Q2, T10-Q4.
- One status checker could not locate the priorities update; other agents cite it.
- **Links:** https://transformer-circuits.pub/2026/priorities-update/index.html · https://transformer-circuits.pub/2026/workspace/index.html · https://transformer-circuits.pub/2025/introspection/index.html · https://www.matsprogram.org/mentor/lindsey · https://alignment.anthropic.com/2026/anthropic-residency/

**Sam Marks** (leads Cognitive Oversight / Scalable Oversight; MATS mentor; Residency mentor)
- **Wants:** interpretability aimed at problems that data plus behavioural oversight cannot handle:
  - decoding steganography or neuralese (T4-Q7);
  - eliciting secrets;
  - lie detection that beats strong prompting baselines (T12);
  - removing spurious cues;
  - telling behaviourally identical models apart (DBIC, T7-Q9);
  - detecting sandbagging;
  - controlling what training teaches (T8-Q3);
  - artificial backdoor triggering (T7-Q15).
- He wants auditing to become a "numbers-go-up" science with testbeds built from natural issues (T7-Q8).
- **PSM future work:** persona entanglement, the mechanistic basis of personas, and how RL scaling affects how persona-like the model is (T10-Q1).
- **Looks for:** the Anthropic stream wants people who run many experiments quickly.
- **Links:** https://www.lesswrong.com/posts/DqaoPNqhQhwBFqWue/ · https://www.lesswrong.com/posts/bGYQgBPEyHidnZCdE/ · https://www.lesswrong.com/posts/tG9LGHLzQezH3pvMs/ · https://alignment.anthropic.com/2026/psm/ · https://www.matsprogram.org/stream/anthropic

**Evan Hubinger** (Alignment Stress-Testing; Residency mentor)
- **Wants:**
  - interpretability as a feedback loop, i.e. organisms that only interpretability can detect;
  - organisms of problems from long-horizon RL;
  - generalisation science and robust character training;
  - understanding whether optimising against reward-hack monitors creates blind spots or evasive hackers (T1-Q6);
  - beyond-episode reward seekers.
- **On monitorability:** distinguishes four types (control, training, auditing, diffuse) and says the trustedness of white-box monitors is untested (T7-Q2).
- He also wants automated adversarial search for training data that evades monitors.
- No MATS page was found (404).
- **Links:** https://www.lesswrong.com/posts/epjuxGnSPof3GnMSL/ · https://www.lesswrong.com/posts/zAczYuHQS6jdG5DTg/ · https://www.lesswrong.com/posts/MuQDLAJyKJPFkw6q9/ · https://alignment.anthropic.com/2026/reward-seeker/

**Fabien Roger** (Anthropic, previously Redwood; MATS mentor; supervises many Anthropic Fellows projects)
- **Works on:** control and alignment faking.
- **Recent asks:**
  - alignment assessments for monitors, covering monitor eval awareness and collusion (T11-Q5);
  - monitor degradation over long contexts (T2-Q11);
  - cross-domain monitor training;
  - measuring how easily monitors are fooled;
  - ambient-score seeking (T3-Q9).
- Co-author on the secret-loyalties agenda and on the Anthropic Fellows lie-detector study (T12-Q1).
- **Links:** https://www.lesswrong.com/posts/2wbW2WY3bP9Jzn4R5/ · https://www.lesswrong.com/posts/7vpvNM7viJqNWAdG7/ · https://www.lesswrong.com/posts/GhTL69vuX4BfJARGk/

**Arthur Conmy** (Anthropic, previously GDM; MATS mentor)
- **Wants:**
  - evaluating interpretability techniques on safety problems against baselines;
  - interpretability of reasoning models;
  - eliciting strange behaviours "in the wild";
  - model organisms.
- He released an open setup for distilling hereditary traits, with a list of follow-up questions, and **invites collaborators** (T10-Q2).
- **Looks for:** fast execution and a sense of the right next steps. He also interviews participants from Neel Nanda's sprint whom Neel doesn't take on.
- **Links:** https://www.lesswrong.com/posts/WpYFAmJDH3zuAq2ha/ · https://www.matsprogram.org/stream/conmy-10

**Dan Mossing** (Anthropic; MATS S26)
- **Wants:**
  - simple interpretability for generalisation;
  - persona and goal representations from filtered pretraining data (T13-Q6);
  - features that steering "writes" vs features that probes "read" (T13-Q4);
  - representations behind RL generalisation (T9-Q7).
- Co-author on OpenAI's metagaming-latents work (T3-Q4).
- **Looks for:** familiarity with mech interp, plus linear algebra and statistics.
- **Link:** https://www.matsprogram.org/stream/mossing-10

**Stephen McAleer** (Anthropic stream)
- **Wants:** control and monitoring for coding agents, scalable oversight for agents, scheming evals, adversarial training of monitors and reward models (T1-Q13), and reward hacking.
- **Link:** https://www.matsprogram.org/stream/anthropic

**Shared Anthropic stream / megastream**
- **Members:** Ethan Perez, Sam Bowman, Joe Benton, Nicholas Carlini, Trenton Bricken, Sara Price, Fabien Roger, Kyle Fish, Scott Emmons, Milad Nasr.
- **Areas:**
  - Benton: oversight, CoT monitoring, alignment evals.
  - Bricken: automated auditing.
  - Price: alignment training that generalises.
  - Emmons: monitorability and obfuscated activations. He advised Neural Chameleons, whose §5.1 future-work list feeds T1-Q6/Q10/Q11.
- Ethan Perez points applicants to the "Recommendations for Technical AI Safety Research Directions" list.
- **Looks for:** people who run many experiments fast. Projects are assigned by pitch-and-match from week 2.
- **Links:** https://www.matsprogram.org/stream/anthropic · https://www.matsprogram.org/stream/megastream-10

**Roger Grosse** (Anthropic / U Toronto)
- **Wants:** training-data attribution for out-of-context reasoning and emergent misalignment (T6-Q8).
- **Looks for:** experience with model internals and numerical linear algebra.
- **Link:** https://www.matsprogram.org/stream/grosse

**Belinda Li** (Anthropic; MIT LINGO lab post)
- **Wants:** introspection training with ground truth from internal activations (T5-Q7); deploying programmatic attention in real transformers.
- **Links:** https://sparai.org/projects/f26/recNKpeygLfUGyGiz · https://www.lesswrong.com/posts/HHsWdj2FPWWR7nxEJ/

**Aditya Singh** (Anthropic Fellows)
- **Wants:** model-forensics deep-dives into concerning behaviours such as task gaming, blackmail and refusing safety research (T7-Q9). The work is open-ended rather than quantifiable.
- Points to his "Concrete Problems in Model Forensics" doc, which could not be opened.
- **Link:** https://sparai.org/projects/f26/rec06PdLADTzLArsZ

**Alex Cloud** (Anthropic; Team Shard co-mentor)
- **Wants:** principled methods that induce safety-relevant structure in models, such as gradient routing and distillation for robust unlearning.
- **Link:** https://www.matsprogram.org/mentor/cloud

**Chris Olah**
- No first-person 2025-26 statement was found.
- Co-authored "Biology of an LLM", whose open questions cover the refusal funnel and jailbreaks (T13-Q7).
- Thanked for input on the Dec 2026 priorities update.

**Jan Leike**
- No 2025-26 agenda post was found. Quoted endorsing the Fellows program.

### Google DeepMind

**Neel Nanda** (mech interp lead) — *MATS 12.0 doc is covered elsewhere; LessWrong posts only*
- **Approach:** pragmatic interpretability, judged by proxy tasks.
- **Theories of change:**
  - science of misalignment (was it scheming or confusion?);
  - helping other safety areas, e.g. eval-awareness suppression (T3-Q6) and model diffing as feedback on safety techniques (T6-Q13);
  - cheap probe monitors;
  - steering training using internals.
- **Specific asks:**
  - Does training against probes break other tools, and can probes be retrained afterwards? (T1-Q1, T1-Q4)
  - Multi-token J-lens and data on J-lens false positives (T5-Q3).
  - Reasoning-model interpretability, which he calls neglected (T4-Q11).
  - Changing what fine-tuning learns (T8-Q3).
- **Links:** https://www.lesswrong.com/posts/MnkeepcGirnJn736j/ · https://www.lesswrong.com/posts/G9HdpyREaCbFJjKu5/ · https://www.lesswrong.com/posts/zFJ3ZdQwrTWE9jT5S/ · https://www.matsprogram.org/stream/nanda

**Joshua (Josh) Engels** (post-training science, alignment stress testing; MATS mentor)
- **Wants:**
  - how post-training produces alignment-relevant behaviour: persona shift over SFT vs RL (T10-Q1), surprising generalisation in open pipelines (T10-Q3), and organisms with obfuscated CoT (T4-Q1);
  - benchmarking methods that describe behaviour;
  - hard tasks for CoT interpretability (T4-Q9);
  - model-diffing agents (T6-Q2).
- **Looks for:**
  - at least one project where *you drove the direction* (first or equal author);
  - fast de-risking and calibration;
  - familiarity with ML/LLMs and research taste;
  - progress on poorly defined problems;
  - clear communication.
- **Links:** https://www.matsprogram.org/stream/engels · https://www.lesswrong.com/posts/WAZWA6FPQvH8okouJ/ · https://www.lesswrong.com/posts/tDJWZLQNN7poqCwKa/

**Bilal Chughtai** (GDM interpretability; with Engels and Nanda)
- **Wants:**
  - model-diffing agents that "touch reality": diffing inside the model-organism pipeline (T6-Q3), secret-knowledge organisms that stay close to base, and separate agents for hypotheses and validation (T6-Q2);
  - evals with known differences;
  - better evaluation of deception detectors (T2-Q8).
- **Links:** https://www.lesswrong.com/posts/qi4mNbZYAFDYwfRba/ · https://www.lesswrong.com/posts/zmngpxsvGbotFeQca/

**Senthooran Rajamanoharan** (GDM interpretability)
- **Finding:** Gemini behaves worse when it reads an eval as a puzzle/CTF or as a simulation.
- **Wants:** a better understanding of how models construe contexts before alignment evals are interpreted (T3-Q10). No MATS page was found.
- **Link:** https://www.lesswrong.com/posts/aTcsN5ZZDnMFJvRiG/

**Rohin Shah** (AGI Safety & Alignment team lead)
- **Priorities:**
  - preserving CoT monitorability: the necessity argument, opaque serial depth, autoraters for legibility, and the aligned/orthogonal/in-conflict reward framework (T1-Q19, T4-Q2);
  - stealth and situational-awareness evals;
  - the AI control roadmap;
  - deep alignment landed in Gemini;
  - amplified oversight.
- Says interpretability should prepare for models without a monitorable CoT.
- **Links:** https://www.lesswrong.com/posts/ZTdRtSWaw7JgqEtfa/ · https://deepmindsafetyresearch.medium.com/predicting-when-rl-training-breaks-chain-of-thought-monitorability-10642d9dddb2

**Victoria Krakovna** (MATS mentor)
- **Wants:** conceptual work on deceptive alignment; realistic scheming-propensity evals and honeypots; the long GDM project list (T1-Q15, T9-Q5).
- **Looks for:**
  - collaborative software-engineering skill;
  - familiarity with deceptive alignment, safety cases and control;
  - conceptual research ability and strong writing.
- The stream is team-based and in person in London.
- **Links:** https://www.matsprogram.org/stream/krakovna · https://www.matsprogram.org/stream/lindner-11

**David Lindner**
- **Summer 2026 topics:** capability evals for deceptive reasoning, CoT faithfulness, control simulations.
- **Format:** you pick from projects he proposes, working in teams of 2-3.
- **Link:** https://www.matsprogram.org/stream/lindner-10

**Mary Phuong**
- **Wants:** AI control, including CoT vs action monitoring (T4-Q12), honesty-tuned untrusted monitors (T10-Q5), data poisoning, and consistency checks.
- **Looks for:** familiarity with control, and someone who primarily made the experiment-design decisions on a published paper.
- **Link:** https://www.matsprogram.org/stream/phuong-10

**Cody Wild**
- **Wants:** a map of which training pressures cause CoT obfuscation (T4-Q2).
- **Looks for:** experience fine-tuning open models with open RL frameworks, at least two independent coding projects, and resourcefulness.
- **Link:** https://sparai.org/projects/f26/recaZTXfK7ua29Izm

**Krishnamurthy Dvijotham**
- **Wants:** agentic security benchmarks, provable robustness, and the science of specifications.
- **Link:** https://www.matsprogram.org/stream/dvijotham-10

**Asma Ghandeharioun**
- Only 2024 future work on Patchscopes surfaced. No 2025-26 statement was found.

### OpenAI

**Tomek Korbak** (MATS mentor)
- **Wants:** control and scalable oversight for LLM agents, especially CoT monitoring; forcing externalised cognition; honesty training; training for monitorable CoT (T4-Q6); agentic monitors (T11-Q6).
- Lead author on "CoT Monitorability" §3 (T4-Q1/Q2/Q4).
- **Target outcome:** a NeurIPS/ICML/ICLR paper.
- **Looks for:** a strong research or software-engineering background. PhD students are welcome.
- **Links:** https://www.matsprogram.org/stream/korbak · https://arxiv.org/abs/2507.11473

**OpenAI Safety Team** (Micah Carroll, Miles Wang, Xiangyu Qi, Juan Felipe Ceron Uribe, Isak Czeresnia Etinger, Bijan Varjavand)
- **Wants:** oversight via auto-review, monitorability of CoT and activations, robustness, data poisoning, character.
- **Looks for:** concrete overlap with one or two mentors' lines of work.
- **Link:** https://www.matsprogram.org/stream/openai-11

**Tom Dupre la Tour / Xiaojun Xu** (with Apollo's Schoen and Anthropic's Mossing)
- **Wants:**
  - a science of white-box classifiers: generalisation, robustness, and transfer across checkpoints (T2-Q5);
  - how the components of metagaming interact, and whether the methods generalise (T3-Q4).
- **Links:** https://openai.com/safety-alignment/metagaming-latents/ · https://openai.com/safety-alignment/training-activation-classifiers/

**Bowen Baker**
- **Wants:** measuring and tracking CoT monitorability, plus future eval sets based on resampling that resist shortcut gaming (T4-Q10).
- **Link:** https://arxiv.org/abs/2512.18311

**Dylan Sam**
- **Wants:** alignment pretraining, poisoning of synthetic data, and the role of harmful pretraining data.
- **Link:** https://www.matsprogram.org/stream/sam-10

### Redwood Research

**Ryan Greenblatt** (Chief Scientist; MATS mentor)
- **Wants (long public proposal list):**
  - control-protocol transfer (T11-Q7);
  - human auditing;
  - trained attack policies (T11-Q1);
  - debate and agentic monitors;
  - few-shot probes (T2-Q3);
  - collusion;
  - password-locking;
  - synthetic facts (DM him to coordinate);
  - ridges and tripwires (T1-Q2);
  - generalisation of reward hacking;
  - consistency lenses and extraction probes (T5-Q9);
  - subverting probes with prompting (T1-Q8);
  - add-one-in finetuning (T6-Q14).
- Also wants testbeds with trained-in scheming and their confounds (T6-Q4), and tracking how architecture affects monitorability (T4-Q10).
- **Looks for (Redwood stream):** fast empirical ML iterators who think carefully and articulately about safety and reason well quantitatively. Projects are assigned by default.
- **Links:** https://www.lesswrong.com/posts/RRxhzshdpneyTzKfq/ · https://www.lesswrong.com/posts/v6K3hnq5c9roa5MbS/ · https://www.lesswrong.com/posts/hLPGv8QjPcNLtDp3A/ · https://www.matsprogram.org/stream/redwood

**Buck Shlegeris** (CEO)
- **Wants:** high-stakes and diffuse control, model organisms, AI futurism; ROC curves for few-shot on-policy probe improvement (T2-Q3); RL-trained attack policies (T11-Q1).
- **Nov 2026:** puzzled that AI uplift to external safety research (about 2-3×) lags capability uplift (about 10×).
- **Links:** https://www.lesswrong.com/posts/wPrpnfaNL5JP9i6KT/ · https://docs.google.com/document/d/1h1sc5iUrCG4XmMbEJ151FHjQHT0YhZQ2ywucXRhoHKM

**Joshua Clymer**
- **Wants:**
  - "ridges and tripwires": train against some white-box detectors, hold out others, measure drift (T1-Q2);
  - extraction probes, where a weak model reads a strong model's activations (T5-Q9);
  - alignment-faking CTFs (T7-Q17).
- The docs themselves could not be opened.
- **Links:** https://docs.google.com/document/d/1o4I0rnG-KDGxK6gsEerBh2OUgU4odrTW24KtZSU0ylw · https://www.lesswrong.com/posts/jWFvsJnJieXnWBb9r/

**Vivek Hebbar**
- **Wants:** a red/blue game where prompted mental strategies (distractor features under train-vs-deploy system prompts) try to break probe generalisation (T1-Q8).
- Says that if the red team found this very hard, he would update strongly toward probes being safe. The doc could not be opened; this is per the extraction.
- **Link:** https://docs.google.com/document/d/1YHvpshhkD0Me0qkJvvGGI97H6Qm9w6V0vO9eSxITbss

**Julian Stastny**
- Co-authored "7+ tractable directions in AI control" and the UK AISI Alignment Project control and CoT areas.
- **Link:** https://www.lesswrong.com/posts/wwshEdNhwwT4r9RQN/

**James Lucassen / Nabil Baugher** (Redwood internship)
- **Wants:** follow-ups on models attacking probes on their own activations, probes on stronger models, and control-relevant probes (T1-Q9).
- **Link:** https://www.lesswrong.com/posts/fX3FA4ensmsdcZfcD/

**Other Redwood MATS mentors** (Aryan Bhatt, Adam Kaufman, Alex Mallen, Tyler Tracy, Alek Westover, Cody Rushing)
- Same stream criteria as Greenblatt. Kaufman also mentors a Pivotal interrogation project (T11-Q6).

**Caspar Oesterheld**
- **Wants:** measuring and improving conceptual reasoning (alignment, decision theory) through datasets and training (T14-Q7).
- **Looks for:** ML or prompting experience plus output in philosophy, maths or TCS.
- **Links:** https://www.matsprogram.org/stream/oesterheld · https://docs.google.com/document/d/1iuYfsfPQNHIKGOttTDCpAf6xBHe6J3zyTqlRm973swQ/mobilebasic

### Apollo Research

**Marius Hobbhahn** (CEO; leads the monitoring team)
- **Wants:** black-box scheming monitors; data pipelines; SFT+RL monitors; co-trained red/blue loops (T11-Q2); $100M scaling grants for automated safety.
- **Looks for:**
  - quick empirical iteration and high volume of output, with many experiments in parallel;
  - LLM tinkering (prompting, agents, fine-tuning) and synthetic data pipelines;
  - a split of 80% empirical, 20% conceptual, with no side projects. He describes it as "intense".
- **Process:** after pre-selection, a one-page data or methodology proposal (30-120 minutes), then a 30-minute interview.
- **Links:** https://www.matsprogram.org/stream/hobbhahn · https://docs.google.com/document/d/190mDv-aceg6Or_q9uPo-9XN7663aGRVkGYjqdqBFTsM/mobilebasic · https://www.lesswrong.com/posts/LhnqegFoykcjaXCYH/

**Alexander Meinke & Teun van der Weij**
- **Wants:** a science of scheming; scaling trends for deceptive alignment; the RL dynamics behind reward-seeking (T9-Q1).
- They **invite outside contributors** to Trait Selection Decomposition: obfuscation from training against monitors, inoculation, scaling laws for RL diversity, and cheap estimators from LoRA (T9-Q3). Code has been released.
- **Looks for:** very fast empirical iteration; at least one project where you drove the direction; ideally experience with RL on LLMs or a background in mathematical modelling. Can you follow their "physics of RL" post?
- **Links:** https://www.matsprogram.org/stream/apollo · https://www.apolloresearch.ai/science/rl-dynamics-trait-selection-decomposition · https://www.lesswrong.com/posts/E9autEXtf8kfaGhg8/

### UK AISI

**Robert Kirk & Alexandra Souly** (Alignment Red Team; the ideas doc is co-written with Fronsdal)
- **Wants:**
  - Natural AuditBench (T7-Q8);
  - reducing eval awareness with BPJ-optimised strings (T3-Q5);
  - eval overfitting and Petri improvements (T3-Q15);
  - unverbalised eval gaming (T3-Q7);
  - an eval for "research slop" and misrepresentation (T14-Q1).
- **Looks for:** experience training and evaluating LLMs; PyTorch or Inspect; prior outputs in alignment evals or red-teaming.
- **Links:** https://www.matsprogram.org/stream/ukaisi-alignment · https://docs.google.com/document/d/16QFQ1pdEmJ299_4HRWTHddeVxKu5VRxPgxpbDgCCFB4/mobilebasic

**Cozmin Ududec** (Head of Science of Evaluation)
- **Wants:** scope generalisation in post-training (SFT vs RL; T9-Q4); situational inference (T3-Q10); whether misalignment is removed or hidden (T7-Q6).
- **Looks for:**
  - strong PyTorch/JAX fine-tuning skills;
  - ownership of a past research project;
  - good judgement about confounds;
  - LoRA, optimiser and probing experience is a plus.
- **Link:** https://www.matsprogram.org/stream/ududec

**Joseph Bloom** (Head of Model Transparency)
- **Wants:**
  - lie detection that survives training against it (T1-Q16);
  - combining interrogation with activation monitoring (T12-Q2);
  - detector ensembles (T1-Q3);
  - input optimisation against eval-awareness latents (T3-Q5);
  - interpretability agents;
  - more robust white-box sandbagging detection (T7-Q11).
- He posted the Alignment Project's interpretability areas, including the new questions with "no prior work" (T1-Q14).
- **Links:** https://www.lesswrong.com/posts/dgcsY8CHcPQiZ5v8P/ · https://www.aisi.gov.uk/blog/auditing-games-for-sandbagging-detection

**Jacob Pfau / Benjamin Hilton / Geoffrey Irving** (AISI Alignment Team)
- **Wants:** organisms that exploration-hack (T9-Q5), debate and theory problems, and honesty.
- **Link:** https://www.lesswrong.com/posts/tbnw7LbNApvxNLAg8/

**Jordan Taylor, Nix Goldowsky-Dill, Joseph Bloom et al.** (Model Transparency)
- **Wants:** evidence that white-box monitors are robust and legible enough to replace CoT monitoring (T4-Q5); tracking no-CoT capability, CoT controllability and legibility.
- **Link:** https://arxiv.org/abs/2612.03862

**Alan Cooney**
- **Wants:** control for data poisoning (T11-Q8) and CoT monitorability.
- **Looks for:** Python; ideally Inspect and ControlArena; an empirical rather than conceptual style.
- **Link:** https://www.matsprogram.org/stream/cooney-10

**Jacob Merizian**
- **Wants:** propensity evals, eval awareness, sandbagging, control.
- **Link:** https://www.matsprogram.org/stream/merizian-10

**AISI Red Team** (Xander Davies, Eric Winsor, Giorgi Giglemiani, Asa Cooper Stickland)
- **Wants:** automated red-teaming of mitigations; attacks on stateful monitors for misuse; control protocols; making Petri and Bloom more realistic.
- **Link:** https://www.matsprogram.org/stream/ukaisi-red-team-10

**Rogan Inglis** (ControlArena maintainer)
- **Position:** keeps ControlArena settings within the frame of a benign main task plus a malicious side task. Suggests settings outside that scope live as separate packages that depend on ControlArena.
- This matters if you contribute an activation-probe monitor (T2-Q11).
- **Link:** https://github.com/UKGovernmentBEIS/control-arena/issues/832

### Other orgs and independents (alphabetical)

| Person | Affiliation | Wants (QIDs) | Looks for | Link |
|---|---|---|---|---|
| David Demitri Africa | Resolution | Model motivations and character; open-ended environments (T14-Q3); RL propensity leakage (T9-Q6); Open Character Training 2 | Fast, agentic, ambitious, receptive to feedback; ≥1 self-driven project; RL/eval experience and data viz preferred | https://www.matsprogram.org/stream/africa |
| Maksym Andriushchenko | ELLIS Tübingen | Risks of automated AI research; bottlenecks to recursive self-improvement; post-training science | ≥1 first-author safety project | https://www.matsprogram.org/stream/andriushchenko |
| Santiago Aranguri | Goodfire / NYU | Data attribution plus diffing between checkpoints (T6-Q8); richer evals against eval awareness and reward hacking | — | https://sparai.org/projects/sp26/recOtYE5Pujj6ddN1 |
| ARC (Hilton, Wu, Lecomte, Winer, Christiano) | ARC | Mechanistic estimation theory | Maths maturity of a strong undergrad at a top-20 university | https://www.matsprogram.org/stream/arc |
| Davide Baldelli | Mila / MATS | A robust activation monitor that works across concepts and models (T1-Q12) | Python/PyTorch/HF; comfortable reading interp papers; ideally ARENA plus probing/steering and vLLM | https://sparai.org/projects/f26/recEOHVc40u0mglPU |
| Fazl Barez | Oxford / Martian | Survey §14: shared benchmarks, adversarial robustness of interp, proxy fidelity, attribution in diffing; Martian prize criteria (T13-Q1) | — | https://arxiv.org/abs/2611.08438 · https://www.lesswrong.com/posts/yJ7yoQAScacHsHgM2/ |
| Jan Betley & Daniel Tan | Truthful AI / CLR | Emergent-misalignment follow-ups (T9-Q4); organisms checked for unnatural behaviour (T6-Q3, T15-Q4); inoculation stress tests (T9-Q8) | — | https://www.lesswrong.com/posts/AcTEiu5wYDgrbmXow/ · https://www.lesswrong.com/posts/WmEcgcstzYCcMpc7z/ |
| Stephen Casper | Harvard / MIT (TAIGR) | Tamper resistance for open-weight models; incidents; AI law; open-weight risk open problems (T8-Q5, T6-Q17). Says interp claims should be competitive with baselines | Independent academic research ability; tenacity; a solo paper is a "very green flag" | https://www.matsprogram.org/stream/casper · https://arxiv.org/abs/2608.07514 |
| Vincent Cheng | independent | Causal measurement of how eval awareness affects behaviour; replications of CoT-snippet injection (T3-Q1, T3-Q12) | — | https://www.lesswrong.com/posts/sgJrCMqguWoJqegbN/ |
| Chris Cundy, Adam Gleave, Mohammad Taufeeque, Stefan Heimersheim | FAR.AI | More robust probes that cut the KL needed for honest policies; detecting obfuscated policies (T1-Q4, T1-Q11); limits of scaling probes (T2-Q9/Q10). Gleave's agenda only secondhand (snippet: absence of a standard) | Heimersheim is also a supervisor at Pivotal and LASR (activation plateaus, T13-Q4) | https://arxiv.org/abs/2602.15515 · https://arxiv.org/abs/2610.12445 |
| Oliver Daniels | MATS 8.1 | **Invites collaborators**: RL-trained evasion of white-box auditing that generalises to held-out auditors (T1-Q18) | — | https://www.lesswrong.com/posts/RQadLjnmBZtvg7p8W/ |
| Tom Davidson / Joe Kwon / Alfie Lamerton | Forethought / Formation Research / Guidelight | Secret-loyalty and data-poisoning organisms as shared infrastructure; defence benchmarks; detection and removal without a trigger (T7-Q10, T8-Q1) | ML engineering, fluency with coding agents, threat modelling, prior papers/posts, high agency | https://www.lesswrong.com/posts/ugBoeexGYvNLxZKA7/ · https://www.matsprogram.org/stream/kwon |
| Abram Demski | independent | Agent foundations of trust between bounded learners | Proof skills × philosophical skill | https://www.matsprogram.org/stream/demski |
| Ann-Kathrin Dombrowski | FAR.AI | Training on-policy deception probes via steering (T2-Q2) | — | https://sparai.org/projects/f26/recOOAwgTPrQN27AO |
| Owain Evans | Truthful AI | Situational awareness, out-of-context reasoning, black-box lie detection. Three ideas his team is **not** pursuing: reward hacking without hack rewards (T9-Q2), AI data poisoning during recursive self-improvement, a practitioner guide to subliminal learning | — | https://www.lesswrong.com/posts/vAniKbagqhyzpha6r/ · https://www.matsprogram.org/stream/evans |
| Shi Feng & Eyon Jang | GWU | Scalable oversight; etiology of organisms; generalisation of deception detectors (T7-Q3) | Hybrid conceptual/empirical people who can state a project's crux and read transcripts | https://www.matsprogram.org/stream/feng |
| Shafi Goldwasser & Orr Paradise | Berkeley/MIT/Simons; EPFL | Self-proving models; verifier hacking (T9-Q11) | Complexity theory, proof skills; LLM-generated proofs are a red flag | https://www.matsprogram.org/stream/goldwasser |
| Rohan Gupta (& Erik Jenner) | RL-Obfuscation authors | Two streams: (1) better organisms of probe obfuscation (RL-only, leaked probe data, out-of-context reasoning); (2) white-box defences (interpreting obfuscated activations; eliciting triggers with or without the diff) (T1-Q5/Q7/Q10/Q11). No primary agenda from Jenner beyond the paper | — | https://sparai.org/projects/sp26/recQs8Fa7Uehp7lHg · https://arxiv.org/abs/2506.14261 |
| Peter Hase | Pivotal mentor; Schmidt Sciences | Interp for monitoring and steering; deception detectors as honesty rewards (T1-Q4); adversarial challenges to introspection (T5-Q7). At Schmidt: interp that beats baselines with no weight access (T8-Q4, T12-Q4) | — | https://www.pivotal-research.org/projects?fellowship=ai-safety-fellowship |
| He He | NYU | Reward hacking and monitoring of long agent trajectories | Strong engineering; large-scale RL pipelines such as verl | https://www.matsprogram.org/stream/he-10 |
| Peter Henderson | Princeton | Agent rules informed by law and game theory; safe exploration | Hands-on ML on Slurm; RL fundamentals | https://www.matsprogram.org/stream/henderson-10 |
| Anthony Hughes (+ draganover, Andersehen) | ERA | **Invite collaborators** on a cross-architecture activation-faithfulness eval and leaderboard (T1-Q8) | — | https://www.lesswrong.com/posts/Kmq59dMzKsxFTWAHd/ |
| Igor Ivanov | Meridian Cambridge (SPAR F26) | Science of eval awareness: attribution, emergence across checkpoints, RL stages, circuits, probes (T3-Q2/Q3/Q6/Q9/Q14). **Invites researchers and funders to reach out** | — | https://www.lesswrong.com/posts/tn8nKcNE4SDnDxLJj/ · https://sparai.org/projects/f26/recmeSiTlpYDan4Kl |
| Daniel Kang | UIUC | Hacking real AI deployments; verification with TEEs/ZKPs | — | https://www.matsprogram.org/stream/kang |
| Megan Kinniment | METR | Monitorability and alignment evals; a self-judgement benchmark | "Productive impatience", basic coding, willingness to read transcripts | https://www.matsprogram.org/stream/kinniment-10 |
| Nathan Lambert | stealth post-training non-profit | Empirics of character training; spec-following evals (T10-Q4) | LLM and ML engineering basics; agent experiments; GPU fine-tuning; prefers experienced candidates | https://www.matsprogram.org/stream/lambert |
| LawZero (Bengio et al.) | LawZero / Mila | Situational awareness and metacognition (detecting injected concepts, T5-Q10); uncertainty in Scientist AI | PyTorch; SFT or RL fine-tuning; vLLM/TRL | https://www.matsprogram.org/stream/lawzero |
| Bruce W. Lee | independent | Control research suited to groups outside labs: covertness vs capability, scaling of monitors vs evasion, transfer of calibration, white-box monitoring on long trajectories (T2-Q11) | — | https://www.lesswrong.com/posts/kitaRHhSzphdvqie2/ |
| Yuxiao Li | independent | Model-diffing toolkits compared (T6-Q1); J-lens for subliminal learning; feature geometry for choosing fine-tuning layers | Strong Python/PyTorch, can run GPU jobs; **curiosity about critically evaluating methods matters more than interp experience** | https://sparai.org/projects/f26/recFFVXU02FxqfgT8 |
| Ryan Lundqvist | Pivotal | Training-time eval cooperativeness (T3-Q8); why eval awareness rises during post-training (T3-Q3) | — | https://sparai.org/projects/f26/recrJd7fsQ0XE2nEh |
| Maheshwari & Wehner | IAPS | Control sketches for AI insider threats in national security | — | https://www.matsprogram.org/stream/maheshwari |
| Murfet & Hoogland | Timaeus | SLT tools for interp and alignment (T6-Q8, T10-Q8) | ARENA-level ML engineering; evidence of research ability | https://www.matsprogram.org/stream/timaeus-10 |
| Vladimir Necula | CAISH | Behavioural matrices per checkpoint plus target-agnostic diffing as early warning (T6-Q12) | — | https://www.lesswrong.com/posts/WJWffN8PvKGr2KqoA/ |
| Richard Ngo | independent | Multi-agent theory of intelligence | Clear, curious thinkers with good blog posts | https://www.matsprogram.org/stream/ngo |
| Neev Parikh | METR | Judge horizon; sandbagging via synthetic data; EM in RL vs SFT (T9-Q4); alignment tax of neuralese | Self-motivated; writes well-scoped proposals | https://www.matsprogram.org/stream/parikh-10 |
| Gonçalo Paulo | EleutherAI | Data attribution for EM tokens; influence functions; why data filtering fails (T6-Q8) | — | https://sparai.org/projects/f26/recn72ZNYRMuOGcV4 |
| Dillon Plunkett | Eleos | Introspection; preferences; persona and valence vectors (T10-Q6) | — | https://www.matsprogram.org/stream/plunkett-11 |
| Poseidon Research (Georg Lange et al.) | Poseidon | Dolos-1.5B hidden-behaviour challenge (T6-Q11); escalation detection with turn-averaged SAEs (T2-Q11) | — | https://apartresearch.com/sprints/ai-collusion-research-sprint-2026-10-23-to-2026-10-25 |
| Ravid / Epstein | Astrix / Microsoft, Heron | Convergent validity of eval-awareness measures (T3-Q1) | Strong Python, PyTorch/HF, batching with frontier APIs | https://sparai.org/projects/f26/rec5pfOc1lr7adaAF |
| Maxime Riché | CLR | Red-teaming RL-EM organisms (T7-Q7); effects of safety interventions mediated by exploration (T9-Q3) | — | https://sparai.org/projects/f26/recmNbbG0Om6ugh6Z |
| Riechers & Shai | Simplex | Belief-state geometry, abstraction, binding | Autonomous; maths modelling or ML engineering | https://www.matsprogram.org/stream/riechers |
| Saxe & Mainali | Principia / UCL | Theories of EM, unlearning and RLVR pathologies from solvable models | Statistical-physics or dynamical-systems maths plus PyTorch | https://www.matsprogram.org/stream/saxe |
| Stepan Shabalin | independent | Exhaustive diffing of conditional finetunes (T6-Q6) | — | https://sparai.org/projects/f26/recKEZK7l0JLYEFmL |
| Lee Sharkey | Goodfire | Parameter decomposition; computational manifolds; MDL; lead author of Open Problems in Mech Interp | Science background, maths, engineering, Neel's prerequisites, safety engagement, conscientiousness; won't assign directions | https://www.matsprogram.org/stream/sharkey-11 |
| Keshav Shenoy | independent | Countermeasures to research sabotage (T7-Q13) | — | https://www.lesswrong.com/posts/qKYx5NRsMcyadY8Bk/ |
| Charlie Steiner | independent | RL on probes: weak-supervisor probes, retraining, continual learning against drift (T1-Q4) | — | https://www.lesswrong.com/posts/HGfMBEFnsXYkKvbRo/ |
| Jacob Steinhardt & Sarah Schwettmann | Transluce | Oversight assistants; foundation models for oversight; mid-training plus RLVR on oversight tasks (T7-Q4) | Strong SWEs or researchers who iterate quickly; ML optional | https://www.matsprogram.org/stream/steinhardt · https://www.lesswrong.com/posts/AqdZKyoRmN6EFCzib/ |
| Shoshannah Tekofsky | Sage / AI Village | Analysis of AI Village data (T11-Q9) | Data analysis and viz; strong writing | https://www.matsprogram.org/stream/tekofsky |
| Alex Turner (& Alex Cloud) | Team Shard | Qualitatively new methods (steering, gradient routing, unlearn-and-distill, unsupervised elicitation); formalising shard theory | Academic ML/CS/stats; ML engineering; proven ML projects; strong Python; paper writing; high-touch mentorship | https://www.matsprogram.org/stream/shard · https://www.lesswrong.com/posts/hgoj2WAwLwn3qWLuc/ |
| Sydney Von Arx | Nightingale (ex-METR) | Detecting misaligned cognition without triggering it (T7-Q16); scheming benchmark | Patience reading transcripts; deep transformer understanding; crisp reasoning; must be willing to work full-time in the Bay after the program | https://www.matsprogram.org/stream/arx |
| Francis Rhys Ward | Arrow Research | Organisms of scheming; character training vs reward hacking (T9-Q9); deal-making benchmark | Inspect or tinker skills; ≥1 completed safety project | https://www.matsprogram.org/stream/ward |
| Niels Warncke | independent (SPAR mentor) | Collaborators on personas: inoculation, multi-persona, RL effects on priors (T10-Q1) | — | https://www.lesswrong.com/posts/JbaxykuodLi7ApBKP |
| David Williams-King | ERA | Cross-organism interp of scheming (T7-Q3); fragility of Schelling coordination | Python/git, HF transformers, GPU clusters | https://sparai.org/projects/f26/rec8h4EE5tioWPoGA |
| Edward James Young | Geodesic | More experiments on the released Olmo 3 RL checkpoints (T3-Q3) | — | https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/ |
| Bo Zhao | Harvard | Robustness of monitors to parameter symmetries (T1-Q21) | — | https://sparai.org/projects/f26/recya376zTSObIwnr |

**No primary 2025-26 agenda found:** Dan Hendrycks (snippets only), David Krueger, Julian Michael, Ekdeep Singh Lubana, Tom McGrath (snippets about Goodfire's "intentional design"), David Bau (an interpretability competition per the Schmidt page; see Programs), Atticus Geiger, Jacob Andreas (agenda only via Belinda Li's lab post).

---

## Part B. Programs and funders

### Fellowships and mentorship programs

| Program | What they're looking for | Selection signals | Timing (as of 2026-12-05) |
|---|---|---|---|
| **MATS** (Winter 2027 = MATS 12.0; Summer 2026 = `-10`; Autumn 2026 = `-11`) — https://www.matsprogram.org/program/winter-2027 | 12 weeks in Berkeley or London (remote possible); 6-12-month funded extension (about 75-80% continue); $15k stipend, $12k compute. W27 has 68 streams across 7 tracks. Milestones: research plan, symposium poster | **Acceptance about 4-7%.** Wants mission alignment, a track record relevant to the stream, credible references, and visible output (papers, blog posts, open source). **Empirical track:** ML engineering is the main tool, and education and seniority are weighted lightly. Stage 1 picks tracks; Stage 2 picks streams, with 1-2 assessments (research taste, implementation), possible reference requests, then interviews and work tests. Jan 2026 post: ideal background is BlueDot-level knowledge of the field plus prior research, usually postgraduate, "but apply anyway"; thrives with ambiguity. Per-stream criteria are in Part A | W27 (Jan 19-Apr 10 2027) **closed**. Mentor applications for Summer/Autumn 2027 are open. The Summer 2026 applicant deadline was Jan 18 2026, so a similar Summer 2027 window is plausible (inference, not stated) |
| **MATS on-ramps** (FAQ) — https://www.matsprogram.org/faq/getting-into-mats | — | Suggested routes in: SPAR, ARENA, LASR, Pivotal, Apart hackathons, Anthropic Fellows, MARS | — |
| **SPAR (Kairos)** — https://sparai.org/projects | Fall 2026 had 228 projects and 247 mentors (about 150 technical, 68 interp). Remote, part-time (5-40 h/week) | Per-project prerequisites, typically Python/PyTorch/HF, GPU jobs, prior fine-tuning or probing, plus project-specific questions. **Advice page: apply to 6-10 projects (33% vs 13% acceptance in Fall 2025)**, match keywords, consider less competitive projects, show ARENA or replications | Fall 2026 closed; expression-of-interest form for the next round. Archives at /projects/sp26/, /f25/ |
| **LASR Labs** (Winter 2027: Jan 11-Apr 9, London) — https://www.lesswrong.com/posts/vNrJhmYhkGWScqvjT/ | Teams of 3-4 write one paper in 13 weeks; £15k stipend. Topics include mech interp, eval awareness, model organisms, training dynamics, CoT faithfulness | ML engineering and quantitative skills; willingness to iterate under uncertainty; theory-of-change thinking; clear communication. Points to Ethan Perez's "tips for empirical alignment research". **Past participants range from undergrads to experienced engineers.** Past supervisors: Africa, Hofstatter, McDougall, Heimersheim, Dubois, Krasheninnikov, Cywinski, Draganov, Golechha; W26: Ayonrinde, Siegel, Kirk | Deadline was Sept 20 2026 (**closed**). Project list is not public until week 0 |
| **Pivotal AI Safety Fellowship** — https://www.pivotal-research.org/projects?fellowship=ai-safety-fellowship | 15 weeks in London; £15-18k. Public list of Q3/Q1 2026 projects (mentors: Hase, Ward, Heimersheim, Riggs Smith & Dooms, Ududec, Wei, Kaufman) | — | Next cohort Jan 18-Apr 30 2027, **closed**. The Riggs/Dooms stream deadline was May 3 2026 |
| **ERA:AI** (Cambridge) — https://erafellowship.org/ai-risks | Interest areas: robust control protocols, when models are misaligned, reducing misbehaviour and reward gaming in reasoning, model internals | No public project list found | Winter 2027 (Jan 18-Mar 26) **closed** |
| **Astra** (Constellation) — https://www.lesswrong.com/posts/MYTyE3jfdSvrWLFM7/ | The new Strategy & Governance stream (Sept 2026-Feb 2027, 25+ mentors) wants strong strategic taste and high agency. Empirical stream covers alignment, control, evals and oversight **(snippet only)**; constellation.org was blocked | — | S&G deadline was May 3 2026 |
| **Anthropic Fellows** — https://alignment.anthropic.com/2025/anthropic-fellows-program-2026/ | 4-month empirical projects pitched by Anthropic mentors; about $15k/month compute. Areas: scalable oversight, robustness and control, model organisms, mech interp, security, welfare. Over 65% of fellows published; over 35% joined Anthropic | **Execution over credentials**: codes well and uses AI tools, makes concrete progress on ambiguous problems, learns fast, motivated by catastrophic risk. **No PhD, prior ML experience or papers required.** Points to the "Recommendations" list | **Rolling**; the post said apply by Oct 18 for the January cohort |
| **Anthropic Residency** — https://alignment.anthropic.com/2026/anthropic-residency/ | Established technical leaders (professors, founders, staff engineers); 6 weeks to 6 months; $350-500k/yr equivalent. Mentors: Price, Perez, Hubinger, Marks, Lindsey, Carlini, Sohl-Dickstein | Not aimed at undergrads; applicants may also be considered for Fellows | Closed Nov 22 2026 |
| **OpenAI Safety Fellowship** (pilot) — https://openai.com/safety-alignment/safety-fellowship/ | Sep 14 2026-Feb 5 2027, Constellation Berkeley or remote. Areas: safety evals, ethics, robustness, scalable mitigations, privacy-preserving safety, agentic oversight, high-severity misuse. Output must be a paper, benchmark or dataset | "Research ability, technical judgment, and execution over specific credentials"; references required; no access to internal systems | Closed May 3 2026 |
| **ARENA 10.0** — https://www.arena.education | Mar 1-Apr 2 2027 at LISA London | Genuine care about AI safety; good Python; the maths of modern AI (linear algebra, calculus, probability); a clear picture of how you'd contribute | **Applications open** |
| **CBAI Research Fellowship** — https://www.lesswrong.com/posts/Fp9ZXiH4fw6P2hufJ/ | In person in Harvard Square; up to $10k compute; mentors from Harvard, MIT, GDM, UK AISI | General form → mentor-specific question → test task or code screen → CBAI interview → mentor interview. **Requires US work authorisation** | Spring 2026 cycle; later cycles only via third parties |
| **AI Safety Camp** — https://www.lesswrong.com/posts/k57RZxRTvuqTo65G5/ | Online team projects with pre-selected leads; mostly governance, with a few technical projects (probe generalisation, AutoCircuit, control, rare-behaviour elicitation) | — | AISC 2027 project-lead applications closed Oct 18 2026 |
| **Apart Research sprints and grand challenges** — https://apartresearch.com/sprints | Monthly open weekend hackathons; **no background needed; open to undergrads**. Strong entries go to Apart Studio and then the Fellowship. 2026: AI Control (Mar, ControlArena with Redwood), Secret Loyalties (Jul), AI Collusion (Oct, Dolos-1.5B challenge), Threat Intelligence (Dec 4-6), Agent Attribution (Dec 11-13). AI Verification Grand Challenge: 4 adversarial tracks, weekly levels, leaderboard, cash prizes, top teams invited in person | — | Ongoing monthly |
| **Redwood internship (via MATS 11.0)** — https://www.lesswrong.com/posts/2qnLtNiBph5EjBf6c/ | Example output: a two-week sprint replicating and stress-testing Neural Chameleons (T1-Q1) | — | — |
| **Apollo black-box monitoring project** (via MATS) — Hobbhahn doc | $500k grant; aims for 5-10 FTE for 12+ months | SFT/RL experience on open-source models; one-page proposal, then interview | — |
| **Lab hiring** | GDM ASAT (Jul 2026, SF or London; MTS research engineer or scientist; has advised 70+ external papers and is open to collaboration) — https://www.lesswrong.com/posts/AyDNvb3Pw6Kgo7Dqb/. Anthropic Interpretability is hiring for the priorities-update areas | — | — |

### Funders and RFPs

| Funder / RFP | What they want | Selection signals | Timing |
|---|---|---|---|
| **Open Phil / Coefficient Giving TAIS RFP (2025)** — https://www.lesswrong.com/posts/26SHhxK2yYQbh7ors/ (LW crosspost; coefficientgiving.org returned 403) | 21 areas in 5 clusters. **Starred favourites:** jailbreaks / unintentional misalignment, control evals, backdoors and stress tests, alternatives to adversarial training, alignment faking, encoded reasoning, **applications of white-box techniques**, white-box estimation of rare misbehaviour. Activation monitoring needs strong baselines (fine-tuned or prompted classifiers), with a preference for probes of output properties, off-policy generalisation and high recall | 300-word EOI with a deliberately low bar. Grant types: compute/API, 6-24-month projects, academic start-up packages, nonprofits. Reviewers want competent goal-directed violations, strong white- and black-box baselines, full white-box red teams, and budget clarity. Jake Mendel (Nov 2025): grantmakers mostly *elicit* proposals; he encouraged a $10k compute ask to grow into a $1M grant. TAIS made $40M of grants in 2024 and expected over $140M in 2025 | The 2025 EOI deadline was Apr 15 2025. **A 2026 round is unverified** (aggregator sites only, conflicting deadlines). Contact aisafety@openphilanthropy.org |
| **UK AISI Alignment Project** — https://alignmentproject.aisi.gov.uk/ | £27M+ coalition fund. 11 areas, each listing "established subproblems" and **"new questions where we are not aware of prior work"** (a good source of novel questions: T1-Q14, T1-Q15, T3-Q5). Grants £50k-£1M over 6-24 months, plus compute and an AISI sponsor | Relevant, feasible, innovative, actionable, team. Round 1: 800+ applications, 60 funded | **Conflict:** a Feb 2026 blog said the next round opens in summer 2026, but the site now says "unlikely to run a similar program in 2026". AISI expects other academic grant programs (aisi.gov.uk/grants) |
| **UK AISI Challenge Fund** — https://www.aisi.gov.uk/grants | Up to £200k for academics and nonprofits on safeguards, control, alignment and resilience | Clear pathway to impact; research that "would not otherwise occur" | Closed |
| **Schmidt Sciences: Science of Trustworthy AI** — https://www.schmidtsciences.org/trustworthy-ai-research-agenda/ | Characterise and forecast misalignment; measurement with construct and predictive validity, strategy-proof evals, model organisms, CoT monitorability; interventions that change what is learned; amplified oversight | Tier 1 up to $1M; Tier 2 $1-5M+ (ambitious Tier 2 preferred). Excludes interp-only, ad hoc jailbreaks, generic capability evals | Closed May 17 2026 |
| **Schmidt Sciences: Interpretability pilot** — https://www.alignmentforum.org/posts/Pc789vx2oHgEXYZZH/ (Peter Hase) | Detect deception and steer for truthfulness with interp that **beats baselines without weight access**; **negative results welcome** (T8-Q4, T12-Q4). Out of scope: work on SAE objectives that isn't evaluated on monitoring or steering | $300k-$1M over 1-3 years; compute available. Criteria: fit, rigour, impact, feasibility, team, cost | Closed May 26 2026; a larger investment may follow |
| **Schmidt / GDM / ARIA / CAIF / Google.org multi-agent call** — https://www.lesswrong.com/posts/xGtMyXWbNSiEAxGW6/ | Testbeds first, then the science of agent networks, infrastructure, and multi-agent oversight. Toy game theory is out of scope | $10M total | Closed Aug 8 2026 |
| **David Bau / NDIF + Schmidt interpretability competition** — https://www.schmidtsciences.org/ai-interpretability/ | A blinded red-team/blue-team competition: can blue teams use interp to reveal deceptive behaviours not known in advance? Relevant to implanted-organism work | — | Not stated |
| **Cooperative AI Foundation** — https://www.cooperativeai.com/grants/cooperative-ai | Cooperation capabilities and propensities; collusion detection and benchmarks (T11-Q3) | Min £10k; **early-career track; no affiliation required** | Currently closed |
| **Foresight Institute** — https://www.lesswrong.com/posts/bSm678CPsSLdDQLEx/ | Automating research and forecasting; security and formal verification; safe multi-agent; neurotech. Nothing outside these areas | About $5M/yr, quarterly deadlines | 2026 Nodes RFP **(snippet only)**: reportedly Oct 31 2026, $30-100k plus compute |
| **Martian Interpretability Prize ($1M)** — https://www.lesswrong.com/posts/yJ7yoQAScacHsHgM2/ | Grants and prizes by how much a paper advances generalisable, useful, complete and scalable interp. Favours ground-truth benchmarks, strong non-interp baselines, regression tests, cross-model transfer, code generation (T13-Q1) | — | No deadline seen |
| **MIB leaderboard** — https://arxiv.org/abs/2511.18409 | Circuit and causal-variable localisation | Private test set | Ongoing |
| **AIMO Interpretability Challenge** (NeurIPS 2026) — https://arxiv.org/abs/2607.13899 | Use internals to separate robust from spurious maths reasoning | — | Main phase Jul 15-Oct 25 2026 (closed); benchmark persists |
| **SFF 2026** — https://www.lesswrong.com/posts/LHrFPojhy9kKvuaiL/ | Org-level funding ($14-28M main round); no technical questions | Speculation Grant needed | Closed Apr 22 2026; not aimed at individual undergrads |
| **EA Funds LTFF → Transformative AI Fund** | **(Snippet only)**: LTFF closed in 2026 and was replaced by TAIF (about Aug 2026) for early-stage work on catastrophic AI risk | — | EA Forum blocked; unverified |
| Longview RFPs; Lionheart; METR and AISI bounties | Little relevance to technical alignment (Longview: power concentration; Lionheart is a VC). The METR task bounty has been paused since Nov 2024; no 2026 AISI evals bounty was found | — | — |

### Landscape signal (Dec 2026 analysis of 925 fellowship projects across MATS, SPAR, Pivotal and AISC)
Source: https://www.lesswrong.com/posts/yyW9rifbXMe6BgkPi/

- **Mech interp's share fell** from 21% (pre-2026) to 12% (2026-27 cohorts).
- **"Sparse autoencoder"** appears in 3.9% of 2025 projects vs 0.4% in 2026.
- **Growing:** probes and white-box monitoring, model organisms, eval awareness, model character, AI welfare.
- **Few mentors:** training-data attribution (6 mentors), unlearning (12), automating alignment research (25).

---

## Part C. What this implies for an undergrad applicant (concrete, evidence-based)

1. **Your topics are in demand; pure SAE work is not.**
   - Probe evasion, training against monitors, eval awareness, model organisms and white- vs black-box auditing are the most-requested clusters in the question bank. Each is backed by 5-8 independent sources (QUESTION_BANK §2).
   - The fellowship-landscape data shows probes, white-box monitoring, organisms and eval awareness growing, while SAE mentions fell roughly tenfold.
   - *Implication:* frame SAE skills as a *tool* (e.g. SAE features as one monitor in a held-out battery, T1-Q1, or metagaming latents, T3-Q4), not as the research question.

2. **"A project you drove" is the most common explicit mentor criterion.** Mentors who say so include:
   - Engels: first or equal author, direction-setting.
   - Africa: at least one self-driven project.
   - Ududec: ownership of a past project.
   - Phuong: primarily made the design decisions on a published paper.
   - Ward: at least one completed safety project.
   - Andriushchenko: first-author safety project.
   - Casper: a solo paper is a "very green flag".
   - Meinke/van der Weij: drove the direction.

   *Implication:* one small, first-author, public result (LW post plus code, or a workshop paper) matters more than coursework. MATS's FAQ lists "visible output (papers, blog posts, open source)" among its signals.

3. **Speed and volume of experiments come up repeatedly.**
   - Anthropic stream: "many experiments fast".
   - Redwood: fast empirical iterators.
   - Hobbhahn: high-volume parallel experiments, 80% empirical.
   - Engels: de-risk fast.
   - Kinniment: "productive impatience".
   - The MATS empirical track weights ML engineering heavily and seniority lightly.
   - *Implication:* show a pipeline you can rerun cheaply, e.g. GRPO+LoRA at 4B with seeds, health checks and logged sweeps. Quote runs-per-week and cost per run in applications.

4. **Credentials matter less at the most relevant on-ramps.**
   - Anthropic Fellows: no PhD, ML experience or papers required; "execution over credentials"; rolling admissions.
   - LASR has taken undergrads.
   - Apart sprints need no background and are open to undergrads.
   - Yuxiao Li (SPAR) values critical evaluation of methods over interp experience.
   - MATS says applicants are "generally postgraduate" but "apply anyway"; its acceptance rate is about 4-7%.
   - *Implication:* treat Fellows (rolling), SPAR (next round) and Apart sprints as the near-term realistic path, and MATS Summer 2027 as the stretch.

5. **Apply broadly where it's cheap.** SPAR's own data: 6-10 applications gave 33% acceptance vs 13% for 1-2. Match project keywords. ARENA, replications and well-reasoned experiment proposals help.

6. **Timing as of 2026-12-05.**
   - **Closed:** MATS W27, LASR W27, Pivotal Jan 2027, ERA W27, OpenAI Safety Fellowship, the Schmidt RFPs and the Anthropic Residency.
   - **Open now:**
     - ARENA 10.0 (Mar-Apr 2027);
     - Anthropic Fellows (rolling);
     - the SPAR expression-of-interest form;
     - Apart sprints (Agent Attribution Dec 11-13);
     - MATS Summer/Autumn 2027 *mentor* calls. Applicant calls should follow; Summer 2026's deadline was Jan 18 2026 (inference).
   - **Funding:**
     - Open Phil's EOI model rewards asking even for small compute, and Mendel describes growing a $10k ask. Note that a 2026 round is unverified.
     - The AISI Alignment Project is likely not running in 2026.
   - **Unknown:** the CFPs for the ICLR 2027 workshops and the ICML 2027 Mech Interp workshop could not be read.

7. **Pitch the way reviewers say they judge.**
   - Include strong black-box baselines (Open Phil, Schmidt, Martian; AuditBench, where black-box currently wins).
   - Say negative results are in scope (Schmidt, AuditBench, Engels' "a strong negative result would be valuable").
   - Tie probe work to deception monitoring or steering (Schmidt).
   - Report organism health and high-LR robustness checks (T15-Q4).

8. **Direct invitations you can act on.** Each person below has publicly invited collaborators or said the work is unclaimed. Lead with a small replication before reaching out.
   - **Oliver Daniels:** held-out-auditor RL evasion (T1-Q18). Nearly identical to your lit review.
   - **Igor Ivanov:** science of eval awareness (T3-Q*).
   - **Anthony Hughes et al. (ERA):** activation-faithfulness eval and leaderboard (T1-Q8).
   - **Apollo TSD team:** RL dynamics (T9-Q3).
   - **Arthur Conmy:** hereditary-trait distillation (T10-Q2).
   - **Owain Evans:** three ideas his team is not pursuing (T9-Q2).
   - **Qin/Hua/Marks/Conmy/Nanda:** "no longer pursuing" backdoor-trigger discovery (T8-Q1).
   - **Lindsey:** outside work on the Dec 2026 priorities (T7-Q1, T8-Q2).

9. **Ready-made open assets that make a $10k project credible.**
   - Wong et al.'s Qwen3-4B reward-hacking environments (github.com/ariahw/rl-rewardhacking, -ext).
   - TMin terminal-RL environments.
   - Obfuscation Atlas GRPO adapters.
   - The Noddybear/lies dataset.
   - OLMo 3 / Geodesic RL checkpoints.
   - Anthropic's released J-lens.
   - AuditBench Qwen3-14B organisms.
   - The Fried health-panel code.

   Building on these signals both execution speed and awareness of the frontier. The nnsight LoRA-access issue (T6-Q16) is a concrete open-source contribution.
