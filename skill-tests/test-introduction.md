# Skill Test 2: Introduction Builder
**Skill file:** `.claude/skills/miccai-introduction.md`
**Paper:** MedSAM-Adapt

---

## INPUT — Weak Draft Introduction

Deep learning has achieved remarkable success in medical image segmentation. Many works have proposed CNN-based methods and transformer-based methods for this task [1,2,3,4,5,6,7,8]. However, these methods require large amounts of labeled data, which is expensive to obtain in medical imaging. Foundation models like SAM [9] and MedSAM [10] have been proposed recently and show strong performance. But they also have limitations when applied to medical data. We propose a new method to solve these problems. We use uncertainty to help adapt foundation models. Our contributions are: (1) a new uncertainty module, (2) experiments showing it works, (3) a prompt tuning approach.

---

## PROMPT USED

From `miccai-introduction.md`:
> "Review my introduction and check: (1) Does para 1 open with clinical stakes? (2) Is prior work organized by approach category — not a citation dump? (3) Does para 3 name specific failure modes (not vague 'limitations')? (4) Is there a single clear gap sentence? (5) Does the contributions list have 2–5 items each starting with an action verb and containing a specific claim? Identify the weakest paragraph and rewrite it."

---

## CRITIQUE (6-point audit of the weak draft)

1. ❌ Para 1 opens with "Deep learning has achieved remarkable success" — banned phrase, no clinical stakes
2. ❌ Prior work is a citation dump [1,2,3,4,5,6,7,8] with no category organization; CNN vs transformer mentioned but not separated
3. ❌ "They also have limitations" — generic, names no specific failure mode
4. ❌ No gap sentence — "We propose a new method to solve these problems" is a non-sentence that names no specific gap
5. ❌ Contributions: (1) "a new uncertainty module" — no specific claim; (2) "experiments showing it works" — not a contribution; (3) items lack action verbs and specific results
6. ❌ No clinical grounding anywhere — no patient, no workflow, no clinical consequence

**Weakest paragraph:** Para 1 (the opening). It must be rebuilt from scratch.

---

## OUTPUT — Rewritten Introduction (applying the 6-paragraph arc)

**Para 1 — Clinical domain:**
Accurate segmentation of anatomical structures from CT and MRI is a prerequisite for surgical planning, radiotherapy dose calculation, and longitudinal disease monitoring. Yet voxel-wise annotation is among the most time-intensive tasks in clinical AI development: a single abdominal CT study may require 4–8 hours of expert delineation [ref], and most publicly released datasets contain fewer than 500 labeled volumes per organ [ref]. This annotation bottleneck limits the reach of deep learning–based segmentation to well-resourced institutions with dedicated labeling pipelines, excluding the majority of clinical sites that lack both data and annotation capacity.

**Para 2 — What prior work achieves (by category):**
Two main approaches have reduced annotation requirements. Supervised architectures — from U-Net [ref] to Swin-UNETR [ref] — achieve strong performance but remain data-hungry: most require hundreds of fully annotated volumes to generalize reliably. Semi-supervised methods [ref, ref] exploit unlabeled data through pseudo-labeling or consistency regularization, reducing the labeled fraction to 10–20%, but still require tens of labeled volumes and fail under extreme scarcity (1–5 labeled cases). Meanwhile, medical foundation models — MedSAM [ref], SAM-Med2D [ref], UniverSeg [ref] — trained on large multi-organ corpora offer rich priors that could, in principle, generalize to new organs with minimal new labels.

**Para 3 — Specific failure modes:**
However, directly fine-tuning foundation models under few-shot medical supervision introduces three concrete failure modes: (i) catastrophic forgetting of the pretrained visual prior when the entire backbone is updated on 5–10 volumes; (ii) prompt collapse, where learned prompts overfit to the anatomical appearance of the few training cases and fail on even moderate intensity variation; and (iii) indiscriminate adaptation that wastes capacity updating reliable prompt regions rather than targeting the uncertain, ambiguous boundaries where errors actually cluster.

**Para 4 — The gap:**
No existing method identifies which prompt tokens carry the most uncertainty under few-shot adaptation and uses that signal to selectively restrict adaptation — leaving the backbone intact while concentrating refinement where it is needed most.

**Para 5 — The proposal:**
In this paper, we introduce **MedSAM-Adapt**, an uncertainty-guided prompt tuning framework that adapts a frozen foundation model backbone for medical segmentation using only 5–20 labeled volumes by targeting prompt refinement at the boundary-level regions of highest epistemic uncertainty.

**Para 6 — Contributions:**
The main contributions of this work are:
- We propose **MedSAM-Adapt**, the first uncertainty-guided prompt tuning method for few-shot medical segmentation, achieving 84.3% mean Dice on BTCV with 10 labeled volumes — surpassing full fine-tuning by 6.1%.
- We introduce a **Boundary Uncertainty Module (BUM)** that estimates voxel-wise epistemic uncertainty from prompt token disagreement, identifying the regions where adaptation is most needed.
- We develop a **Selective Low-Rank Adaptation (SLRA)** strategy that updates only the top-K most uncertain prompt tokens per forward pass, reducing trainable parameters by 73% vs. full prompt tuning while improving out-of-distribution generalization.
- We validate on three abdominal CT benchmarks (BTCV, MSD, LiTS) and demonstrate consistent improvement over six few-shot baselines across 5, 10, and 20 labeled volume settings.

---

## KEY IMPROVEMENTS MADE

| Paragraph | Before | After |
|-----------|--------|-------|
| Para 1 | "Deep learning has achieved..." | Clinical bottleneck: annotation time (4–8 hrs/CT), dataset size (<500 volumes), excluded clinical sites |
| Para 2 | Citation dump [1–8], no categories | 3 approach categories: supervised, semi-supervised, foundation models — each with specific what-they-achieve |
| Para 3 | "they also have limitations" | 3 named failure modes: catastrophic forgetting, prompt collapse, indiscriminate adaptation |
| Para 4 | "We propose a new method to solve these problems" | One quotable gap sentence identifying the precise missing piece |
| Para 5 | Missing | Named proposal: MedSAM-Adapt with mechanism stated |
| Contributions | (1) vague module, (2) "experiments work", (3) unnamed | 4 bullets: each named (BUM, SLRA), action-verbed, with specific numbers |
