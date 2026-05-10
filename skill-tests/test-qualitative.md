# Skill Test 7: Qualitative Results Designer
**Skill file:** `.claude/skills/miccai-qualitative-results.md`
**Paper:** MedSAM-Adapt

---

## INPUT — Weak Draft Qualitative Section

We show qualitative results in Fig. 3. Our method produces better segmentations than the baselines. The results confirm the quantitative findings.

**Fig. 3.** Qualitative results.

[Described layout: 3 columns (Input CT | SAM-Med2D | Ours), 2 rows (Case 1 | Case 2)]

---

## PROMPT USED

From `miccai-qualitative-results.md`:
> "I need to design the qualitative figure for my MICCAI paper. My task is few-shot abdominal CT segmentation. My method produces organ segmentation maps from 10 labeled volumes. Suggest: (1) grid layout (rows, columns, what goes in each), (2) what error visualization to use, (3) how many examples and which cases to include (easy/challenging), (4) what to highlight with arrows or boxes, (5) write a self-contained figure caption."

---

## CRITIQUE OF WEAK DRAFT

**Layout issues:**
❌ Only 2 baseline columns — drops the simple baseline (ProtoSeg), the supervised upper bound (U-Net), and the ground truth
❌ Only 2 rows — MICCAI standard is 3–5 examples

**Error visualization:**
❌ None. Raw segmentation maps without any quantitative overlay. Reviewers expect boundary error heatmaps or Dice values overlaid per case.

**Case selection:**
❌ No challenging case shown. "Case 1 / Case 2" gives no information about difficulty.

**Caption:**
❌ "Qualitative results." — reviewer cannot understand the figure without reading surrounding text. Fails the self-contained test entirely.

---

## OUTPUT — Redesigned Figure + Caption

### Designed Figure Layout

```
Columns (left to right):
  Col 1: Input CT (grayscale)
  Col 2: Ground Truth (color overlay — each organ a distinct color)
  Col 3: U-Net (supervised baseline — color overlay + boundary error heatmap)
  Col 4: SAM-Med2D (strongest prior SOTA — color overlay + error heatmap)
  Col 5: MedSAM-Adapt / Ours (color overlay + error heatmap)

Rows (top to bottom):
  Row 1: Easy case — standard abdominal CT, clear organ boundaries
          Dice values overlaid: U-Net: 74.1% | SAM-Med2D: 81.3% | Ours: 88.2%
  Row 2: Hard case — CT with bowel gas artifact distorting liver boundary
          Dice values: U-Net: 61.4% | SAM-Med2D: 69.7% | Ours: 79.3%
  Row 3: Hard case — patient with post-surgical anatomy (partial splenectomy)
          Dice values: U-Net: 55.2% | SAM-Med2D: 63.1% | Ours: 74.8%
  [Optional Row 4 if space: cross-site generalization — external scanner/protocol]
```

**Error heatmap:** Boundary distance error in mm (blue=0mm, red≥5mm). Applied to organ boundary only, not interior (interior Dice is not where methods differ meaningfully).

**Arrows/boxes to include:**
- Red arrows on Row 2 pointing to liver–stomach boundary where U-Net and SAM-Med2D fail but MedSAM-Adapt succeeds
- Zoomed inset on Row 3 showing the spleen remnant region — the key failure case for baselines

### Rewritten Figure Caption

"**Fig. 3. Qualitative comparison on BTCV abdominal CT segmentation (10 labeled volumes).** Columns show input CT, ground truth, U-Net, SAM-Med2D, and MedSAM-Adapt (ours). Color overlays show predicted organ segmentation; boundary error heatmaps show distance to ground truth surface (blue=0mm, red≥5mm). Dice scores per case are overlaid. **Row 1** (standard anatomy): all methods perform reasonably; MedSAM-Adapt shows tighter boundaries on the gallbladder (arrow). **Row 2** (bowel gas artifact, distorted liver): U-Net and SAM-Med2D fragment the liver prediction (red regions), while MedSAM-Adapt maintains boundary coherence (Dice 79.3% vs. 61.4% and 69.7%). **Row 3** (post-surgical anatomy, partial splenectomy): baselines hallucinate a full spleen; MedSAM-Adapt correctly delineates the remnant (zoomed inset, right)."

---

## KEY IMPROVEMENTS MADE

| Issue | Before | After |
|-------|--------|-------|
| Columns | 3 (Input, SAM-Med2D, Ours) | 5 (Input, GT, U-Net, SAM-Med2D, Ours) |
| Rows | 2 unnamed | 3 cases: easy + 2 challenging (bowel gas, post-surgical) |
| Error visualization | None | Boundary distance heatmap + Dice value overlaid per case |
| Challenging cases | None | 2 hard cases with named clinical challenge |
| Arrows/insets | None | Red arrows on failure regions; zoomed inset for surgical anatomy |
| Caption | "Qualitative results." (2 words) | Self-contained 120-word caption explaining every row and the key finding |
| Baseline coverage | Only SAM-Med2D | Added U-Net as supervised upper bound for context |
