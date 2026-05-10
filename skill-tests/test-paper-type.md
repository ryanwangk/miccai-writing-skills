# Skill Test 11: Paper-Type Specific Patterns
**Skill file:** `.claude/skills/miccai-paper-type-patterns.md`
**Paper:** MedSAM-Adapt

---

## INPUT — Identifying the Paper Type

MedSAM-Adapt adapts a foundation model (SAM) for few-shot medical segmentation. It:
- Uses a pretrained foundation model backbone (frozen)
- Adds uncertainty-guided prompt tuning on top
- Claims parameter efficiency (73% fewer params)
- Claims few-shot generalization (5–20 labeled volumes)

This paper falls into TWO categories from the skill:
1. **Foundation Models** (primary)
2. **Efficiency** (secondary, because parameter reduction is a stated claim)

---

## PROMPT USED

From `miccai-paper-type-patterns.md`, applying the "Foundation Models" pattern:
> Apply the foundation models checklist: (1) Is there a fine-tuned FM baseline? (2) Is framing "empowering FM" not "replacing FM"? (3) Is parameter efficiency reported? (4) Is multi-center validation included? (5) Do contributions address the FM's specific weakness?

Then apply the "Efficiency" pattern checklist as a secondary check.

---

## FOUNDATION MODELS PATTERN — AUDIT

**Rule 1: Include a fine-tuned FM baseline (you must beat the FM directly)**

Current Table 1 (weak draft): Includes MedSAM [3] and SAM-Med2D [4].
✅ Foundation model baselines present.
⚠️  BUT: "MedSAM (full FT)" is the correct comparison — not just "MedSAM" with its original weights. The table must clarify that MedSAM is fine-tuned on the same 10 labeled volumes to make the comparison fair.

**Fix:** Rename table row to "MedSAM (full FT, 10 vols)" to make clear it's the fair few-shot comparison — not the large-scale pretrained version.

**Rule 2: Frame as "empowering FM with domain knowledge," not "replacing FM"**

Current framing (weak draft Introduction):
"Foundation models like SAM have limitations when applied to medical data. We propose a new method to solve these problems."

❌ This frames the paper as solving SAM's failures — which positions it adversarially against SAM rather than building on its strengths.

**Correct framing (from ProstNFound pattern):**
"While SAM's pretrained visual prior offers rich representations that reduce labeling burden, few-shot medical supervision collapses standard prompt tuning because it cannot identify where the foundation model's knowledge is already reliable. MedSAM-Adapt empowers SAM with uncertainty guidance — preserving the pretrained prior where it is trustworthy and selectively refining it where it is not."

✅ This positions MedSAM-Adapt as an enhancement, not a replacement. SAM is still the hero; MedSAM-Adapt is the clinical adapter.

**Rule 3: Report parameter efficiency**

Current Table 1 (weak draft): No parameter column.
❌ The 73% parameter reduction claim is made in the introduction but has no table to support it.

**Fix:** Add "Params (M)" column to Table 1 (already done in the quantitative test, Test 6).

**Rule 4: Multi-center validation**

Current validation (weak draft): BTCV only (single institution).
❌ BTCV is a single-institution dataset. To claim generalization, must add:
- An externally collected dataset (e.g., MSD — multi-institution)
- Or test on images from a different scanner/protocol than training

**Fix:** The cross-dataset Table 2 added in Test 6 (BTCV + MSD + LiTS) partially addresses this. For a stronger claim, explicitly note that MSD and LiTS images come from different scanners than BTCV training data.

**Rule 5: Contributions address FM's specific weakness**

FM's specific weakness for few-shot medical segmentation:
- Catastrophic forgetting ✅ — addressed by SLRA (frozen backbone + selective LoRA)
- Lack of anatomical boundary precision ✅ — addressed by BUM (boundary uncertainty)
- Prompt initialization sensitivity ⚠️ — not explicitly addressed in current draft

**New contribution to consider adding:** How are the initial prompt tokens initialized? If random initialization is used, the model is sensitive to prompt init under few-shot conditions. Adding a "anatomy-anchored prompt initialization" component (initialized from BUM's uncertainty map rather than random) would complete the FM-adaptation story.

---

## EFFICIENCY PATTERN — SECONDARY AUDIT

**Rule: Lead with efficiency in every section**

Abstract (weak draft): Efficiency not mentioned.
❌ The 73% parameter reduction is a strong claim that should appear in the abstract.

**Fix:** Add to abstract: "requiring only 25.4M trainable parameters — 73% fewer than SAM-Med2D — while surpassing it by 4.9% Dice."

**Rule: Include efficiency metrics as primary metrics in Table 1**

Current Table 1: Dice only. ❌

**Fix:** Already addressed in Test 6 — Parameters (M) column added.

**Rule: Add a performance-efficiency scatter plot or table**

This is a high-impact addition for efficiency-claiming papers (LighTDiff, MetaSeg, UnWaveNet all do this):

Suggested: **Fig. 4 — Dice vs. Parameters scatter plot**
X-axis: Trainable parameters (M), log scale
Y-axis: Mean Dice (%)
Points: U-Net, ProtoSeg, UniverSeg, TransUNet, MedSAM (full FT), SAM-Med2D, MedSAM-Adapt
Expected result: MedSAM-Adapt appears in upper-left quadrant (high Dice, low parameters) — the ideal position.

---

## OUTPUT — Summary of Paper-Type Specific Fixes

| Rule | Issue Found | Specific Fix |
|------|------------|-------------|
| FM: Fine-tuned baseline | "MedSAM" not clarified as "full FT on 10 vols" | Rename row: "MedSAM (full FT, 10 vols)" |
| FM: "Empower not replace" framing | Introduction frames SAM adversarially | Rewrite para 3: "MedSAM-Adapt empowers SAM with uncertainty guidance — preserving where trustworthy, refining where not" |
| FM: Parameter efficiency in table | No params column | Add "Params (M)" to Table 1 |
| FM: Multi-center validation | BTCV only | Explicitly note multi-scanner nature of MSD/LiTS in cross-dataset table |
| FM: Address FM-specific weakness | Prompt initialization sensitivity untested | Consider adding anatomy-anchored initialization OR test sensitivity in ablation |
| Efficiency: Lead with efficiency | Abstract has no efficiency claim | Add "73% fewer parameters" to abstract |
| Efficiency: Scatter plot | Not present | Add Fig. 4: Dice vs. Parameters scatter (upper-left = ideal) |

---

## CROSS-PATTERN INSIGHT

Applying two pattern checklists simultaneously reveals a productive tension: the **FM pattern** says "multi-center validation matters most," while the **efficiency pattern** says "lead with parameters and FPS everywhere." For MedSAM-Adapt, the right synthesis is:

> Make parameter efficiency the **efficiency hook** (quantified in abstract + Table 1), and make **cross-dataset Dice** (not just BTCV) the **FM generalization hook** (quantified in Table 2). Both claims reinforce the core message: *foundation models can be made clinically deployable — small, fast, and generalizable — with the right selective adaptation strategy.*
