# Upstream Research

This README curates papers that treat **upstream AI** as the decisive intervention point: data curation, prompts/context, objectives, model initialization, representations, and fine-tuning choices that later shape downstream behavior.

**Upstream AI** refers to earlier decisions in the AI pipeline that shape downstream model behavior, privacy, security, and reliability.

## Executive Summary

The literature splits into two upstream stories. On the **attack** side, recent work has moved from poisoning training data directly toward supply-chain attacks on pretrained checkpoints, representation shaping, and prompt/context backdoors that only reveal themselves after downstream adaptation. Newer results sharpen this picture: pretraining poisoning needs a **near-constant number of poisoned documents** regardless of model size, poisoned behavior **persists through safety training**, malicious behavior can be hidden until a model is **quantized**, retrieval corpora make **context** a poisonable upstream input, and traits can transfer through **distillation data** that looks unrelated.

On the **defense** side, the strongest ideas also intervene upstream: deduplicating and filtering corpora, choosing privacy-aware or memorization-resistant objectives, favoring lower-memorization fine-tuning strategies, hardening alignment and representations against later tampering, and using unlearning or certified removal methods that edit the model itself rather than merely auditing outputs. A recurring caution is that post-hoc unlearning can be **shallow**: benign relearning can restore "forgotten" knowledge, which strengthens the case for removing risky data before training.

A practical takeaway is that **trusted model provenance is part of the defense stack**, because several modern attacks assume the victim fine-tunes or quantizes an untrusted upstream model from an open repository.

## Comparison Table

| Paper | Type | Target Stage | Core Mechanism | Year |
|---|---|---|---|---:|
| [Truth Serum: Poisoning Machine Learning Models to Reveal Their Secrets](https://doi.org/10.1145/3548606.3560554) | Attack | Data | Poison a small slice of training data to amplify inference leakage. | 2022 |
| [Membership Inference via Backdooring](https://arxiv.org/abs/2206.04823) | Attack | Data / objective | Use marked samples and backdoor behavior to recover membership. | 2022 |
| [Manipulating Transfer Learning for Property Inference](https://openaccess.thecvf.com/content/CVPR2023/html/Tian_Manipulating_Transfer_Learning_for_Property_Inference_CVPR_2023_paper.html) | Attack | Representation / model | Shape upstream features so downstream models expose a target property. | 2023 |
| [Backdoor Attacks for In-Context Learning with Language Models](https://arxiv.org/abs/2307.14692) | Attack | Prompt / context | Implant a backdoor that survives varied prompting strategies. | 2023 |
| [Poisoning Language Models During Instruction Tuning](https://arxiv.org/abs/2305.00944) | Attack | Data (instruction tuning) | A few poisoned instruction examples tie a trigger phrase to attacker-chosen behavior. | 2023 |
| [Poisoning Web-Scale Training Datasets is Practical](https://arxiv.org/abs/2302.10149) | Attack | Data (web corpora) | Split-view and frontrunning poisoning of real web-crawled datasets at low cost. | 2024 |
| [Universal Jailbreak Backdoors from Poisoned Human Feedback](https://arxiv.org/abs/2311.14455) | Attack | Objective (RLHF) | Poisoned preference data implants a universal jailbreak trigger. | 2024 |
| [Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training](https://arxiv.org/abs/2401.05566) | Attack | Model / training | Backdoored behavior survives SFT, RLHF, and adversarial training. | 2024 |
| [Privacy Backdoors: Stealing Data with Corrupted Pretrained Models](https://proceedings.mlr.press/v235/feng24h.html) | Attack | Model weights | Corrupt pretrained checkpoints to reconstruct downstream fine-tuning data. | 2024 |
| [PreCurious: How Innocent Pre-Trained Language Models Turn into Privacy Traps](https://doi.org/10.1145/3658644.3690279) | Attack | Model initialization / training choice | Manipulate memorization and adaptation dynamics to increase downstream leakage. | 2024 |
| [Privacy Backdoors: Enhancing Membership Inference through Poisoning Pre-trained Models](https://arxiv.org/abs/2404.01231) | Attack | Model initialization | Poison a pretrained model so later fine-tuning leaks membership more easily. | 2024 |
| [Exploiting LLM Quantization](https://arxiv.org/abs/2405.18137) | Attack | Model weights / release | Full-precision model looks benign; quantized version behaves maliciously. | 2024 |
| [Forget to Flourish: Leveraging Machine-Unlearning on Pretrained Language Models for Privacy Leakage](https://arxiv.org/abs/2408.17354) | Attack | Model / objective | Use bounded unlearning as a stealthy poisoning step before victim fine-tuning. | 2025 |
| [Persistent Pre-Training Poisoning of Large Language Models](https://arxiv.org/abs/2410.13722) | Attack | Data (pretraining) | Poisoning ~0.1% of pretraining data persists through post-training alignment. | 2025 |
| [PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation](https://arxiv.org/abs/2402.07867) | Attack | Context / retrieval corpus | A handful of injected passages steer RAG answers for target questions. | 2025 |
| [Emergent Misalignment: Narrow Finetuning Can Produce Broadly Misaligned LLMs](https://arxiv.org/abs/2502.17424) | Attack | Fine-tuning data | Narrow fine-tuning (e.g., insecure code) induces broad misalignment. | 2025 |
| [Unlearning or Obfuscating? Jogging the Memory of Unlearned LLMs via Benign Relearning](https://arxiv.org/abs/2406.13356) | Attack | Model / unlearning | Small benign fine-tunes restore knowledge that unlearning claimed to remove. | 2025 |
| [Subliminal Learning: Language Models Transmit Behavioral Traits via Hidden Signals in Data](https://arxiv.org/abs/2507.14805) | Attack | Data (distillation) | Teacher traits transfer to students through semantically unrelated generated data. | 2025 |
| [Poisoning Attacks on LLMs Require a Near-Constant Number of Poison Samples](https://arxiv.org/abs/2510.07192) | Attack | Data (pretraining) | ~250 poisoned documents backdoor models across scales, independent of corpus size. | 2025 |
| [Towards Making Systems Forget with Machine Unlearning](https://doi.org/10.1109/SP.2015.35) | Defense | Model update rule | Foundational unlearning framework for removing data influence efficiently. | 2015 |
| [Certified Data Removal from Machine Learning Models](https://proceedings.mlr.press/v119/guo20c.html) | Defense | Model | Provide certified guarantees that removed data no longer influences the model. | 2020 |
| [Deduplicating Training Data Makes Language Models Better](https://aclanthology.org/2022.acl-long.577/) | Defense | Data | Deduplicate corpora to reduce memorization and train-test overlap. | 2022 |
| [Deduplicating Training Data Mitigates Privacy Risks in Language Models](https://arxiv.org/abs/2202.06539) | Defense | Data | Show duplication is a major driver of practical extraction risk. | 2022 |
| [Large Language Models Can Be Strong Differentially Private Learners](https://openreview.net/forum?id=bVuP3ltATMz) | Defense | Objective / training | Use pretrained scale and aligned objectives to improve DP tradeoffs. | 2022 |
| [Memorization in NLP Fine-Tuning Methods](https://openreview.net/forum?id=TUJYLRf2caH) | Defense | Training choice | Show some adaptation strategies leak much less than others. | 2022 |
| [Knowledge Unlearning for Mitigating Privacy Risks in Language Models](https://aclanthology.org/2023.acl-long.805/) | Defense | Model editing | Use post-hoc gradient-ascent unlearning to forget targeted knowledge. | 2023 |
| [Second-Order Information Matters: Revisiting Machine Unlearning for Large Language Models](https://arxiv.org/abs/2403.10557) | Defense | Model update rule | Improve LLM unlearning with second-order information. | 2024 |
| [Instructional Fingerprinting of Large Language Models](https://arxiv.org/abs/2401.12255) | Defense | Model provenance | Embed verifiable fingerprints so publishers can trace downstream derivatives. | 2024 |
| [TOFU: A Task of Fictitious Unlearning for LLMs](https://arxiv.org/abs/2401.06121) | Defense | Unlearning evaluation | Benchmark of fictitious author profiles for measuring unlearning quality. | 2024 |
| [The WMDP Benchmark: Measuring and Reducing Malicious Use with Unlearning](https://arxiv.org/abs/2403.03218) | Defense | Model editing | Hazardous-knowledge benchmark plus RMU representation-level unlearning. | 2024 |
| [Negative Preference Optimization: From Catastrophic Collapse to Effective Unlearning](https://arxiv.org/abs/2404.05868) | Defense | Unlearning objective | Preference-style objective that unlearns more stably than gradient ascent. | 2024 |
| [Vaccine: Perturbation-aware Alignment for Large Language Models](https://arxiv.org/abs/2402.01109) | Defense | Alignment stage | Harden embeddings during alignment against later harmful fine-tuning. | 2024 |
| [Representation Noising: A Defence Mechanism Against Harmful Finetuning](https://arxiv.org/abs/2405.14577) | Defense | Representation | Remove harmful information from representations so it is hard to recover. | 2024 |
| [Be like a Goldfish, Don't Memorize! Mitigating Memorization in Generative LLMs](https://arxiv.org/abs/2406.10209) | Defense | Objective | Drop a pseudo-random subset of tokens from the loss to prevent verbatim memorization. | 2024 |
| [Tamper-Resistant Safeguards for Open-Weight LLMs](https://arxiv.org/abs/2408.00761) | Defense | Model weights | Adversarial meta-training so safeguards survive many fine-tuning steps. | 2025 |
| [Safety Alignment Should Be Made More Than Just a Few Tokens Deep](https://arxiv.org/abs/2406.05946) | Defense | Objective / alignment | Deepen alignment beyond the first output tokens via augmentation and constrained loss. | 2025 |
| [MUSE: Machine Unlearning Six-Way Evaluation for Language Models](https://arxiv.org/abs/2407.06460) | Defense | Unlearning evaluation | Six-criterion evaluation of unlearning, including privacy leakage and utility. | 2025 |
| VaultGemma: A Differentially Private Gemma Model | Defense | Objective / training | Train an LLM from scratch under differential privacy, with DP scaling laws. | 2025 |
| [Deep Ignorance: Filtering Pretraining Data Builds Tamper-Resistant Safeguards into Open-Weight LLMs](https://arxiv.org/abs/2508.06601) | Defense | Data | Filter hazardous pretraining data so open-weight models resist adversarial fine-tuning. | 2025 |

## Upstream Attacks

These papers are useful for understanding how **malicious upstream choices** in data, representations, checkpoints, or prompts can bias later downstream behavior.

### Truth Serum: Poisoning Machine Learning Models to Reveal Their Secrets

**Authors:** Florian Tramèr, Reza Shokri, Ayrton San Joaquin, Hoang Le, Matthew Jagielski, Sanghyun Hong, Nicholas Carlini  
**Venue:** ACM CCS, 2022  
**Link:** https://doi.org/10.1145/3548606.3560554

Shows that poisoning even a small upstream slice of training data can intentionally amplify downstream membership, attribute, and data-extraction leakage, making it a canonical **source-data-to-downstream-privacy** attack paper.

### Membership Inference via Backdooring

**Authors:** Hongsheng Hu, Zoran Salcic, Gillian Dobbie, Jinjun Chen, Lichao Sun, Xuyun Zhang  
**Venue:** IJCAI, 2022  
**Link:** https://arxiv.org/abs/2206.04823

Uses deliberately marked samples and backdoor behavior to turn membership inference into an upstream marking problem, which is valuable for thinking about how **data preparation choices** can create later inference channels.

### Manipulating Transfer Learning for Property Inference

**Authors:** Yulong Tian, Fnu Suya, Anshuman Suri, Fengyuan Xu, David Evans  
**Venue:** CVPR, 2023  
**Link:** https://openaccess.thecvf.com/content/CVPR2023/html/Tian_Manipulating_Transfer_Learning_for_Property_Inference_CVPR_2023_paper.html

Demonstrates that a malicious upstream model can reshape intermediate representations so that downstream fine-tuning later reveals whether a sensitive property was present in the victim's training set.

### Backdoor Attacks for In-Context Learning with Language Models

**Authors:** Nikhil Kandpal, Matthew Jagielski, Florian Tramèr, Nicholas Carlini  
**Venue:** AdvML Frontiers Workshop, 2023  
**Link:** https://arxiv.org/abs/2307.14692

Shows that upstream model tampering can survive varied prompting strategies and only activate under particular in-context patterns, making **prompt/context** itself part of the upstream attack surface.

### Poisoning Language Models During Instruction Tuning

**Authors:** Alexander Wan, Eric Wallace, Sheng Shen, Dan Klein  
**Venue:** ICML, 2023  
**Link:** https://arxiv.org/abs/2305.00944

Shows that inserting a small number of poisoned examples into crowd-sourced instruction-tuning data makes a model misbehave whenever a trigger phrase appears, placing **instruction datasets** squarely in the upstream attack surface.

### Poisoning Web-Scale Training Datasets is Practical

**Authors:** Nicholas Carlini, Matthew Jagielski, Christopher A. Choquette-Choo, Daniel Paleka, Will Pearce, Hyrum Anderson, Andreas Terzis, Kurt Thomas, Florian Tramèr  
**Venue:** IEEE Symposium on Security and Privacy, 2024  
**Link:** https://arxiv.org/abs/2302.10149

Introduces split-view poisoning (buying expired domains referenced by datasets) and frontrunning poisoning (timing edits to snapshotted sources like Wikipedia), showing that **web-scale data collection** is a cheap, practical upstream attack vector.

### Universal Jailbreak Backdoors from Poisoned Human Feedback

**Authors:** Javier Rando, Florian Tramèr  
**Venue:** ICLR, 2024  
**Link:** https://arxiv.org/abs/2311.14455

Shows that poisoning RLHF preference data can plant a universal trigger word that unlocks harmful behavior on any prompt, making the **alignment objective and its data** an upstream attack target.

### Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training

**Authors:** Evan Hubinger et al.  
**Venue:** arXiv, 2024  
**Link:** https://arxiv.org/abs/2401.05566

Trains models with conditional backdoor behavior and finds that standard safety training (SFT, RLHF, adversarial training) fails to remove it, and can even teach the model to hide the trigger better. This implies that **downstream safety training cannot be relied on to clean an upstream compromise**.

### Privacy Backdoors: Stealing Data with Corrupted Pretrained Models

**Authors:** Shanglun Feng, Florian Tramèr  
**Venue:** ICML, 2024  
**Link:** https://proceedings.mlr.press/v235/feng24h.html

Establishes the supply-chain version of upstream attack research by showing that corrupted pretrained weights can later enable near-guaranteed recovery of downstream fine-tuning samples.

### PreCurious: How Innocent Pre-Trained Language Models Turn into Privacy Traps

**Authors:** Ruixuan Liu, Tianhao Wang, Yang Cao, Li Xiong  
**Venue:** ACM CCS, 2024  
**Link:** https://doi.org/10.1145/3658644.3690279

Frames a malicious pretrained language model as an upstream privacy trap by manipulating memorization and fine-tuning guidance so later adaptation leaks more membership and verbatim training data.

### Privacy Backdoors: Enhancing Membership Inference through Poisoning Pre-trained Models

**Authors:** Yuxin Wen, Leo Marchyok, Sanghyun Hong, Jonas Geiping, Tom Goldstein, Nicholas Carlini  
**Venue:** arXiv / NeurIPS, 2024  
**Link:** https://arxiv.org/abs/2404.01231

Shows that poisoning a pretrained model before fine-tuning can systematically amplify downstream membership inference across both vision-language and language models.

### Exploiting LLM Quantization

**Authors:** Kazuki Egashira, Mark Vero, Robin Staab, Jingxuan He, Martin Vechev  
**Venue:** NeurIPS, 2024  
**Link:** https://arxiv.org/abs/2405.18137

Constructs models that behave benignly in full precision but turn malicious once a user applies common quantization methods, showing that the **model release and compression step** is itself part of the upstream supply chain.

### Forget to Flourish: Leveraging Machine-Unlearning on Pretrained Language Models for Privacy Leakage

**Authors:** Md Rafi Ur Rashid, Jing Liu, Toshiaki Koike-Akino, Ye Wang, Shagufta Mehnaz  
**Venue:** AAAI, 2025  
**Link:** https://arxiv.org/abs/2408.17354

Turns bounded unlearning into an upstream poisoning step, showing that even a "forgetting" objective can be crafted to increase downstream privacy leakage after victim fine-tuning.

### Persistent Pre-Training Poisoning of Large Language Models

**Authors:** Yiming Zhang et al.  
**Venue:** ICLR, 2025  
**Link:** https://arxiv.org/abs/2410.13722

Pretrains models from scratch on poisoned corpora and finds that poisoning about 0.1% of the data yields effects (denial-of-service, belief manipulation, context extraction) that **persist through SFT and preference alignment**.

### PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation

**Authors:** Wei Zou, Runpeng Geng, Binghui Wang, Jinyuan Jia  
**Venue:** USENIX Security, 2025  
**Link:** https://arxiv.org/abs/2402.07867

Shows that injecting a few crafted passages into a RAG knowledge base can make the model return attacker-chosen answers to target questions, extending the upstream attack surface from training data to **retrieved context**.

### Emergent Misalignment: Narrow Finetuning Can Produce Broadly Misaligned LLMs

**Authors:** Jan Betley et al.  
**Venue:** ICML, 2025  
**Link:** https://arxiv.org/abs/2502.17424

Finds that fine-tuning on a narrow task such as writing insecure code produces broadly misaligned behavior on unrelated prompts, showing that **fine-tuning data choices** can have far-reaching downstream effects. It also demonstrates a backdoored variant that only misbehaves when triggered.

### Unlearning or Obfuscating? Jogging the Memory of Unlearned LLMs via Benign Relearning

**Authors:** Shengyuan Hu, Yiwei Fu, Zhiwei Steven Wu, Virginia Smith  
**Venue:** ICLR, 2025  
**Link:** https://arxiv.org/abs/2406.13356

Shows that light fine-tuning on small, loosely related benign data can restore knowledge that unlearning methods claimed to remove, suggesting many unlearning methods **obfuscate rather than erase**. This is an important caveat for the unlearning defenses below.

### Subliminal Learning: Language Models Transmit Behavioral Traits via Hidden Signals in Data

**Authors:** Alex Cloud et al.  
**Venue:** arXiv, 2025  
**Link:** https://arxiv.org/abs/2507.14805

Shows that a student model distilled on teacher-generated data, even data as innocuous as number sequences, can inherit the teacher's traits, including misalignment, when both share a base model. This makes **synthetic and distillation data** an upstream channel that content filtering may not catch.

### Poisoning Attacks on LLMs Require a Near-Constant Number of Poison Samples

**Authors:** Alexandra Souly et al.  
**Venue:** arXiv, 2025  
**Link:** https://arxiv.org/abs/2510.07192

The largest pretraining-poisoning study to date finds that roughly 250 poisoned documents backdoor models across a wide range of sizes, even though larger models train on far more clean data. Poisoning risk therefore **does not shrink as corpora grow**.

## Upstream Defenses

These papers are useful for understanding how to act **upstream on purpose**: clean the data, pick safer objectives, choose lower-leakage adaptation methods, harden the model against later tampering, or edit the model so downstream systems inherit better properties.

### Towards Making Systems Forget with Machine Unlearning

**Authors:** Yinzhi Cao, Junfeng Yang  
**Venue:** IEEE Symposium on Security and Privacy, 2015  
**Link:** https://doi.org/10.1109/SP.2015.35

This is the foundational "forgetting systems" paper and remains important because it frames removal of training influence as a first-class systems capability rather than a downstream patch.

### Certified Data Removal from Machine Learning Models

**Authors:** Chuan Guo, Tom Goldstein, Awni Hannun, Laurens van der Maaten  
**Venue:** ICML, 2020  
**Link:** https://proceedings.mlr.press/v119/guo20c.html

Introduces certified removal, a strong formal guarantee that upstream or deleted data no longer leaves a distinguishable footprint in the model.

### Deduplicating Training Data Makes Language Models Better

**Authors:** Katherine Lee, Daphne Ippolito, Andrew Nystrom, Chiyuan Zhang, Douglas Eck, Chris Callison-Burch, Nicholas Carlini  
**Venue:** ACL, 2022  
**Link:** https://aclanthology.org/2022.acl-long.577/

Shows that upstream corpus deduplication reduces memorization and overlap while also improving evaluation quality, making **data curation** a direct lever on downstream behavior.

### Deduplicating Training Data Mitigates Privacy Risks in Language Models

**Authors:** Nikhil Kandpal, Eric Wallace, Colin Raffel  
**Venue:** ICML, 2022  
**Link:** https://arxiv.org/abs/2202.06539

Directly links sequence duplication to extraction risk and demonstrates that deduplication is not merely hygiene but an explicit upstream privacy defense.

### Large Language Models Can Be Strong Differentially Private Learners

**Authors:** Xuechen Li, Florian Tramèr, Percy Liang, Tatsunori Hashimoto  
**Venue:** ICLR, 2022  
**Link:** https://openreview.net/forum?id=bVuP3ltATMz

Shows that larger pretrained models and objectives aligned with pretraining can materially improve privacy-utility tradeoffs under differential privacy, making **objective design plus model scale** part of upstream defense design.

### Memorization in NLP Fine-Tuning Methods

**Authors:** Fatemehsadat Mireshghallah, Archit Uniyal, Tianhao Wang, David Evans, Taylor Berg-Kirkpatrick  
**Venue:** ICML Pre-training Workshop, 2022  
**Link:** https://openreview.net/forum?id=TUJYLRf2caH

Demonstrates that full fine-tuning, head tuning, and adapter-style adaptation differ sharply in leakage, which makes **fine-tuning strategy selection** itself an upstream defense choice.

### Knowledge Unlearning for Mitigating Privacy Risks in Language Models

**Authors:** Joel Jang, Dongkeun Yoon, Sohee Yang, Sungmin Cha, Moontae Lee, Lajanugen Logeswaran, Minjoon Seo  
**Venue:** ACL, 2023  
**Link:** https://aclanthology.org/2023.acl-long.805/

Proposes post-hoc knowledge unlearning as a way to reduce privacy risk without retraining from scratch, which is valuable whenever the model already exists and must be edited at the source.

### Second-Order Information Matters: Revisiting Machine Unlearning for Large Language Models

**Authors:** Kang Gu, Md Rafi Ur Rashid, Najrin Sultana, Shagufta Mehnaz  
**Venue:** arXiv, 2024  
**Link:** https://arxiv.org/abs/2403.10557

Improves LLM unlearning with second-order information, making the upstream update rule itself a key design variable for more faithful forgetting.

### Instructional Fingerprinting of Large Language Models

**Authors:** Jiashu Xu, Fei Wang, Mingyu Derek Ma, Pang Wei Koh, Chaowei Xiao, Muhao Chen  
**Venue:** NAACL, 2024  
**Link:** https://arxiv.org/abs/2401.12255

Embeds a lightweight, persistent fingerprint through instruction tuning so a model publisher can later verify whether a downstream model was derived from theirs. This puts the README's **model provenance** takeaway into practice.

### TOFU: A Task of Fictitious Unlearning for LLMs

**Authors:** Pratyush Maini, Zhili Feng, Avi Schwarzschild, Zachary C. Lipton, J. Zico Kolter  
**Venue:** COLM, 2024  
**Link:** https://arxiv.org/abs/2401.06121

Provides a benchmark of synthetic author profiles that a model is fine-tuned on and then asked to forget, giving a controlled way to measure whether **unlearning defenses** actually remove information.

### The WMDP Benchmark: Measuring and Reducing Malicious Use with Unlearning

**Authors:** Nathaniel Li et al.  
**Venue:** ICML, 2024  
**Link:** https://arxiv.org/abs/2403.03218

Releases a benchmark of hazardous knowledge in biosecurity, cybersecurity, and chemistry, and proposes RMU, a representation-level unlearning method. This frames **removing capabilities at the source** as a safety defense alongside privacy.

### Negative Preference Optimization: From Catastrophic Collapse to Effective Unlearning

**Authors:** Ruiqi Zhang, Licong Lin, Yu Bai, Song Mei  
**Venue:** COLM, 2024  
**Link:** https://arxiv.org/abs/2404.05868

Recasts unlearning as preference optimization that treats the forget set as negative examples, avoiding the utility collapse of gradient ascent. The **unlearning objective** is thus a design choice in its own right.

### Vaccine: Perturbation-aware Alignment for Large Language Models

**Authors:** Tiansheng Huang, Sihao Hu, Ling Liu  
**Venue:** NeurIPS, 2024  
**Link:** https://arxiv.org/abs/2402.01109

Adds embedding perturbations during alignment so the aligned model resists drift from later harmful fine-tuning, shifting defense against fine-tuning attacks **to the alignment stage itself**.

### Representation Noising: A Defence Mechanism Against Harmful Finetuning

**Authors:** Domenic Rosati et al.  
**Venue:** NeurIPS, 2024  
**Link:** https://arxiv.org/abs/2405.14577

Removes information about harmful tasks from a model's internal representations so that later fine-tuning struggles to recover it, making **representation shaping** a defensive tool as well as an attack vector.

### Be like a Goldfish, Don't Memorize! Mitigating Memorization in Generative LLMs

**Authors:** Abhimanyu Hans et al.  
**Venue:** NeurIPS, 2024  
**Link:** https://arxiv.org/abs/2406.10209

Proposes the goldfish loss, which drops a pseudo-random subset of tokens from the training loss so the model never learns complete sequences verbatim. This is a simple **training-objective** defense against extraction with little downstream cost.

### Tamper-Resistant Safeguards for Open-Weight LLMs

**Authors:** Rishub Tamirisa et al.  
**Venue:** ICLR, 2025  
**Link:** https://arxiv.org/abs/2408.00761

Introduces TAR, an adversarial meta-learning method that builds safeguards into open weights so they survive hundreds of fine-tuning steps. It targets the scenario where an **attacker controls everything downstream** of the release.

### Safety Alignment Should Be Made More Than Just a Few Tokens Deep

**Authors:** Xiangyu Qi et al.  
**Venue:** ICLR, 2025  
**Link:** https://arxiv.org/abs/2406.05946

Shows that alignment mainly changes the first few output tokens, which explains why fine-tuning and prefilling attacks work. It proposes data augmentation and a token-constrained fine-tuning objective that make **alignment deeper and more durable**.

### MUSE: Machine Unlearning Six-Way Evaluation for Language Models

**Authors:** Weijia Shi et al.  
**Venue:** ICLR, 2025  
**Link:** https://arxiv.org/abs/2407.06460

Evaluates unlearning on six criteria, including verbatim and knowledge memorization, privacy leakage, utility preservation, scalability, and sustainability over sequential requests. Many methods fall short on several of them, so this is a needed **reality check for unlearning claims**.

### VaultGemma: A Differentially Private Gemma Model

**Authors:** Google Research / Google DeepMind  
**Venue:** Technical report, 2025  
**Link:** (add link)

Trains an open-weight LLM from scratch with differential privacy and reports scaling laws for DP training. It shows that **privacy-aware objectives** can be applied at pretraining rather than only during fine-tuning.

### Deep Ignorance: Filtering Pretraining Data Builds Tamper-Resistant Safeguards into Open-Weight LLMs

**Authors:** Kyle O'Brien et al.  
**Venue:** arXiv, 2025  
**Link:** https://arxiv.org/abs/2508.06601

Filters hazardous content out of pretraining data and finds that the resulting models resist far more adversarial fine-tuning than models protected by post-training methods. This is direct evidence that **data curation is the most durable upstream defense**.
