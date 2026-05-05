# Upstream Research

This README curates papers that treat **upstream AI** as the decisive intervention point: data curation, prompts/context, objectives, model initialization, representations, and fine-tuning choices that later shape downstream behavior.

**Upstream AI** refers to earlier decisions in the AI pipeline that shape downstream model behavior, privacy, security, and reliability.

## Executive Summary

The literature splits into two upstream stories. On the **attack** side, recent work has moved from poisoning training data directly toward supply-chain attacks on pretrained checkpoints, representation shaping, and prompt/context backdoors that only reveal themselves after downstream adaptation. On the **defense** side, the strongest ideas also intervene upstream: deduplicating corpora, choosing privacy-aware objectives, favoring lower-memorization fine-tuning strategies, and using unlearning or certified removal methods that edit the model itself rather than merely auditing outputs.

A practical takeaway is that **trusted model provenance is part of the defense stack**, because several modern attacks assume the victim fine-tunes an untrusted upstream model from an open repository.

## Comparison Table

| Paper | Type | Target Stage | Core Mechanism | Year |
|---|---|---|---|---:|
| [Truth Serum: Poisoning Machine Learning Models to Reveal Their Secrets](https://doi.org/10.1145/3548606.3560554) | Attack | Data | Poison a small slice of training data to amplify inference leakage. | 2022 |
| [Manipulating Transfer Learning for Property Inference](https://openaccess.thecvf.com/content/CVPR2023/html/Tian_Manipulating_Transfer_Learning_for_Property_Inference_CVPR_2023_paper.html) | Attack | Representation / model | Shape upstream features so downstream models expose a target property. | 2023 |
| [Membership Inference via Backdooring](https://arxiv.org/abs/2206.04823) | Attack | Data / objective | Use marked samples and backdoor behavior to recover membership. | 2022 |
| [Backdoor Attacks for In-Context Learning with Language Models](https://arxiv.org/abs/2307.14692) | Attack | Prompt / context | Implant a backdoor that survives varied prompting strategies. | 2023 |
| [Privacy Backdoors: Stealing Data with Corrupted Pretrained Models](https://proceedings.mlr.press/v235/feng24h.html) | Attack | Model weights | Corrupt pretrained checkpoints to reconstruct downstream fine-tuning data. | 2024 |
| [PreCurious: How Innocent Pre-Trained Language Models Turn into Privacy Traps](https://doi.org/10.1145/3658644.3690279) | Attack | Model initialization / training choice | Manipulate memorization and adaptation dynamics to increase downstream leakage. | 2024 |
| [Privacy Backdoors: Enhancing Membership Inference through Poisoning Pre-trained Models](https://arxiv.org/abs/2404.01231) | Attack | Model initialization | Poison a pretrained model so later fine-tuning leaks membership more easily. | 2024 |
| [Forget to Flourish: Leveraging Machine-Unlearning on Pretrained Language Models for Privacy Leakage](https://arxiv.org/abs/2408.17354) | Attack | Model / objective | Use bounded unlearning as a stealthy poisoning step before victim fine-tuning. | 2025 |
| [Towards Making Systems Forget with Machine Unlearning](https://doi.org/10.1109/SP.2015.35) | Defense | Model update rule | Foundational unlearning framework for removing data influence efficiently. | 2015 |
| [Certified Data Removal from Machine Learning Models](https://proceedings.mlr.press/v119/guo20c.html) | Defense | Model | Provide certified guarantees that removed data no longer influences the model. | 2020 |
| [Deduplicating Training Data Makes Language Models Better](https://aclanthology.org/2022.acl-long.577/) | Defense | Data | Deduplicate corpora to reduce memorization and train-test overlap. | 2022 |
| [Deduplicating Training Data Mitigates Privacy Risks in Language Models](https://arxiv.org/abs/2202.06539) | Defense | Data | Show duplication is a major driver of practical extraction risk. | 2022 |
| [Large Language Models Can Be Strong Differentially Private Learners](https://openreview.net/forum?id=bVuP3ltATMz) | Defense | Objective / training | Use pretrained scale and aligned objectives to improve DP tradeoffs. | 2022 |
| [Memorization in NLP Fine-Tuning Methods](https://openreview.net/forum?id=TUJYLRf2caH) | Defense | Training choice | Show some adaptation strategies leak much less than others. | 2022 |
| [Knowledge Unlearning for Mitigating Privacy Risks in Language Models](https://aclanthology.org/2023.acl-long.805/) | Defense | Model editing | Use post-hoc gradient-ascent unlearning to forget targeted knowledge. | 2023 |
| [Second-Order Information Matters: Revisiting Machine Unlearning for Large Language Models](https://arxiv.org/abs/2403.10557) | Defense | Model update rule | Improve LLM unlearning with second-order information. | 2024 |

## Upstream Attacks

These papers are useful for understanding how **malicious upstream choices** in data, representations, checkpoints, or prompts can bias later downstream behavior.

### Truth Serum: Poisoning Machine Learning Models to Reveal Their Secrets

**Authors:** Florian Tramèr, Reza Shokri, Ayrton San Joaquin, Hoang Le, Matthew Jagielski, Sanghyun Hong, Nicholas Carlini  
**Venue:** ACM CCS, 2022  
**Link:** https://doi.org/10.1145/3548606.3560554

Shows that poisoning even a small upstream slice of training data can intentionally amplify downstream membership, attribute, and data-extraction leakage, making it a canonical **source-data-to-downstream-privacy** attack paper.

### Manipulating Transfer Learning for Property Inference

**Authors:** Yulong Tian, Fnu Suya, Anshuman Suri, Fengyuan Xu, David Evans  
**Venue:** CVPR, 2023  
**Link:** https://openaccess.thecvf.com/content/CVPR2023/html/Tian_Manipulating_Transfer_Learning_for_Property_Inference_CVPR_2023_paper.html

Demonstrates that a malicious upstream model can reshape intermediate representations so that downstream fine-tuning later reveals whether a sensitive property was present in the victim's training set.

### Membership Inference via Backdooring

**Authors:** Hongsheng Hu, Zoran Salcic, Gillian Dobbie, Jinjun Chen, Lichao Sun, Xuyun Zhang  
**Venue:** IJCAI, 2022  
**Link:** https://arxiv.org/abs/2206.04823

Uses deliberately marked samples and backdoor behavior to turn membership inference into an upstream marking problem, which is valuable for thinking about how **data preparation choices** can create later inference channels.

### Backdoor Attacks for In-Context Learning with Language Models

**Authors:** Nikhil Kandpal, Matthew Jagielski, Florian Tramèr, Nicholas Carlini  
**Venue:** AdvML Frontiers Workshop, 2023  
**Link:** https://arxiv.org/abs/2307.14692

Shows that upstream model tampering can survive varied prompting strategies and only activate under particular in-context patterns, making **prompt/context** itself part of the upstream attack surface.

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

### Forget to Flourish: Leveraging Machine-Unlearning on Pretrained Language Models for Privacy Leakage

**Authors:** Md Rafi Ur Rashid, Jing Liu, Toshiaki Koike-Akino, Ye Wang, Shagufta Mehnaz  
**Venue:** AAAI, 2025  
**Link:** https://arxiv.org/abs/2408.17354

Turns bounded unlearning into an upstream poisoning step, showing that even a "forgetting" objective can be crafted to increase downstream privacy leakage after victim fine-tuning.

## Upstream Defenses

These papers are useful for understanding how to act **upstream on purpose**: clean the data, pick safer objectives, choose lower-leakage adaptation methods, or edit the model so downstream systems inherit better properties.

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

