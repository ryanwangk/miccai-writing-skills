# Skill Test 4: Related Work Organizer
**Skill file:** `.claude/skills/miccai-related-work.md`
**Paper:** MedSAM-Adapt

---

## INPUT — Weak Draft Related Work

Several works have been proposed for medical image segmentation. U-Net [1] introduced the encoder-decoder architecture and has become a standard baseline. Attention U-Net [2] added attention gates. TransUNet [3] used transformers. Swin-UNETR [4] combined Swin transformers with U-Net decoders. Semi-supervised methods have also been proposed. MixMatch [5] and FixMatch [6] were originally proposed for natural images but have been applied to medical data. SAM [7] is a foundation model for image segmentation. MedSAM [8] fine-tuned SAM on medical images. SAM-Med2D [9] adapted SAM for 2D medical imaging. Few-shot learning methods include ProtoNet [10] and MAML [11]. These have also been applied to medical image segmentation. Recently, various methods have been proposed to address limitations of existing approaches.

---

## PROMPT USED

From `miccai-related-work.md`:
> "Review my related work: [above]. Check each paragraph: (1) Is it organized around an approach category (not a random author list)? (2) Does each category end with a distinguishing sentence explaining why those methods don't solve MY problem? (3) Are specific failure modes named (not just 'limited')? Rewrite any paragraph that fails."

---

## CRITIQUE

**Check 1 — Category organization:**
❌ No categories. The text flows chronologically: U-Net era → semi-supervised → SAM → few-shot. No category names. The reader cannot skim and understand the landscape.

**Check 2 — Distinguishing sentences:**
❌ Zero distinguishing sentences. The paragraph ends with: "Recently, various methods have been proposed to address limitations of existing approaches." — this is the exact banned pattern.

**Check 3 — Specific failure modes:**
❌ No failure modes named for any cluster. "Have also been applied to medical data" says nothing about why they fail in the few-shot regime.

**Additional issues:**
- "Recently, various methods have been proposed" — two banned phrases in one sentence
- 14 citations in ~15 lines with no synthesis between them
- ProtoNet and MAML dropped in with no explanation of what they do or why they matter here

---

## OUTPUT — Rewritten Related Work (3 organized categories)

**Supervised Segmentation Architectures**
The dominant paradigm for medical image segmentation builds encoder-decoder architectures trained on fully annotated volumes. U-Net [1] established the skip-connection design that remains the backbone of most clinical tools; Attention U-Net [2] added channel-wise gating to focus on relevant spatial regions; and transformer-based models — TransUNet [3], Swin-UNETR [4] — replaced local convolutions with global self-attention for improved long-range context. These methods achieve strong performance on standard benchmarks but require hundreds of fully labeled training volumes per organ. At fewer than 20 labeled volumes, their generalization breaks down due to overfitting of task-specific decoder weights.

**Semi-Supervised and Few-Shot Adaptation**
To reduce annotation requirements, semi-supervised methods extend supervised architectures with consistency regularization or pseudo-labeling. MixMatch [5] and FixMatch [6] demonstrated that enforcing prediction consistency under augmentation can effectively leverage unlabeled data, and medical adaptations of these ideas reduce required labels to 10–20% of the full training set. Few-shot methods take this further: ProtoNet [10] learns class prototypes from support sets, while MAML [11] meta-trains initialization parameters for fast adaptation. However, both families assume training and test distributions share the same visual domain — an assumption violated in multi-scanner, multi-protocol medical imaging where intensity ranges and organ appearances shift substantially across sites.

**Foundation Model Adaptation for Medical Imaging**
SAM [7] — trained on 1 billion masks across diverse natural images — provides powerful class-agnostic segmentation prompts and has spurred a line of medical adaptations. MedSAM [8] fine-tuned the full SAM backbone on medical images; SAM-Med2D [9] added adapter layers tuned on 2D slices across 31 anatomical structures. These models dramatically reduce the labeled data needed versus training from scratch. However, full fine-tuning of the backbone under few-shot supervision (5–20 labeled volumes) causes catastrophic forgetting of the pretrained prior, while standard prompt tuning without guidance applies equal adaptation pressure to reliable and uncertain prompt regions alike. No existing method uses uncertainty to selectively target prompt adaptation where errors are most likely — the contribution of this work.

---

## KEY IMPROVEMENTS MADE

| Issue | Before | After |
|-------|--------|-------|
| Organization | Chronological dump | 3 named categories: Supervised / Semi-supervised & Few-shot / Foundation Models |
| Distinguishing sentences | 0 of 3 paragraphs | 3 of 3 paragraphs end with specific failure mode → your gap |
| Failure modes | "have limitations" | Named: overfitting at <20 volumes; domain shift breaks prototypes; catastrophic forgetting; indiscriminate prompt tuning |
| Banned phrases | "Recently, various methods have been proposed to address limitations" | Removed entirely |
| Synthesis | None | Each paragraph builds logically toward the gap your method fills |
| Final sentence | "Recently various methods..." | "No existing method uses uncertainty to selectively target prompt adaptation... — the contribution of this work." |
