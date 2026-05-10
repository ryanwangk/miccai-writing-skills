---
description: Write or critique the evidence sections of a MICCAI paper — method, quantitative results, qualitative results, and ablation. Use when the user is working on their method section, results tables, comparison figures, or ablation study. Based on analysis of 16 MICCAI 2024–2025 award papers.
---

# MICCAI Evidence Skill
*Covers: Method · Quantitative Results · Qualitative Results · Ablation*

---

## PART 1: METHOD SECTION

### Architecture Figure Requirements
Every MICCAI award paper has an architecture overview diagram as **Figure 1 or Figure 2**. It must:
- Show input → processing modules → output
- Use named boxes matching subsection headings EXACTLY
- Be referenced in the FIRST PARAGRAPH of the method section

### Motivate Before Describe (Universal Rule)
**RIGHT:** State the problem the component solves → describe how it solves it
**WRONG:** Describe the component → explain what problem it solves

```
✅ "Direct CSG operation on SDFs leads to rough local surfaces. To address this,
    we introduce a refinement network f_opt..." [RoCoSDF]
✅ "Instead of learning high-dimensional distributions, FM can be performed
    efficiently in a latent space. We train an autoencoder..." [CardiacFlow]
❌ "We introduce a refinement network f_opt for surface smoothing..."
```

### Mathematical Notation Standards
- Number every equation: (1), (2), (3)...
- Define every variable on first appearance in surrounding text
- Bold for vectors/matrices: **x**, **y**, **A**
- Loss notation: $\mathcal{L}$ with subscript ($\mathcal{L}_{seg}$, $\mathcal{L}_{vol}$)
- Explain every λ (loss weight) value or how it was chosen
- Physics/domain papers: show established equations first, then your learned variant

### Subsection Patterns by Paper Type
**Computational/physics papers** (MF-ElastoNet, UnWaveNet, Reverse Imaging):
```
2.1 Background / Related Theories
2.2 Proposed Method / Architecture
2.3 Training Procedure / Inference
```
**Clinical/surgical papers** (OsteoOpt):
```
2.1 Workflow  2.2 [Component A]  2.3 [Component B]  2.4 Validation
```
**Deep learning papers** (CardiacFlow, SurgTPGS, CRL):
```
2.1 Preliminaries  2.2 Proposed Methodology (2.2.1 / 2.2.2 / 2.2.3 Loss)
```

### Implementation Details
Always separated from method description — place in a dedicated paragraph or Experiments Section 3.1. Must include: hardware, optimizer, learning rate, batch size, epochs/iterations.

### Invoke with
> "Review my method section: [paste]. Check: (1) Is there an architecture figure referenced in the first paragraph? (2) Is each component motivated before described? (3) Is every equation numbered and every variable defined? (4) Are training details separated? (5) Do component names match ablation table rows? List any mismatches."

---

## PART 2: QUANTITATIVE RESULTS

### Table Structure
```
Columns: Dataset | Method | Metric1↑ | Metric2↓ | ... | MetricN
Best per column: BOLD
Second best: Underlined
Statistical significance: * or † markers
```

### Required Metric Types (always ≥2)
**Quality:** Dice/DSC, HD95, NSD, PSNR, SSIM, AUC, F1, FID
**Efficiency** (if claimed): FPS, inference time, parameters M, training time, memory GB
**Clinical** (if applicable): sensitivity at fixed specificity, C-index, bone union likelihood %
**Downstream:** report mIoU after enhancement [LighTDiff], subtyping F1 from generated reports [WsiCaption]

### Baseline Requirements
1. Simple/classical baseline (TV, hard-CBM, segmentation without reports)
2. Prior SOTA on your specific task
3. For FM papers: fine-tuned FM baseline — you must beat the FM directly
4. For efficiency papers: method with comparable quality but higher cost

### How to State Improvements
```
✅ "16.2% reduction in HD95 compared to LC-U-Net without augmentation" [CardiacFlow]
✅ "329% relative improvement in predicted bone union vs. standard surgical practice" [OsteoOpt]
✅ "1.36× speedup over LEARN, 1.31× over RegFormer" [UnWaveNet]
❌ "our method outperforms all baselines"
❌ "significant improvement over prior methods"
```

### Multi-Dataset Validation (Required)
All 16 award papers validate on ≥2 datasets or conditions. If you only have one dataset, create multiple conditions (noise levels, data sizes, sequence variations).

### Statistical Significance
Minimum: mean ± std across folds or seeds.
Preferred: p-values — "p < 0.01 against UNSR across all metrics" [RoCoSDF]

### Efficiency Table (if efficiency is a contribution)
Dedicate a separate table: Method | #Params (M) | Memory (GB) | Inference (ms) | Quality metric

### Invoke with
> "Here are my results tables: [paste]. Check: (1) ≥2 metric types? (2) Appropriate baselines (simple + SOTA)? (3) Mean ± std reported? (4) Statistical significance? (5) Improvements as percentages vs. strongest baseline? (6) ≥2 datasets? Identify the single biggest weakness."

---

## PART 3: QUALITATIVE RESULTS

### Universal Figure Structure
```
Rows = methods (simpler baselines first, yours last)
Columns = example cases

Row 1:  Input image / raw data
Row 2+: Competing methods (weakest → strongest)
Last:   Your method
Optional: Ground truth
```

### Error Visualization (11/16 award papers include this)
| Task | Overlay |
|------|---------|
| Segmentation | Contour on image |
| Reconstruction/shape | Distance heatmap (blue=0, red=max error) |
| Image enhancement | PSNR/SSIM value overlaid |
| Planning | Prediction vs. CT overlay with color coding |

**Color convention:** Blue = small error, Red = large error.

### Number of Examples
- Minimum: 2–3 · Standard: 3–5 · Maximum: 7
- Always include ≥1 easy case + ≥1 challenging/failure case

### Failure Case Requirement (12/16 award papers)
Showing where baselines fail builds reviewer trust. Avoid showing only your best results — reviewers assume cherry-picking.

### Self-Contained Caption Formula
Caption must be understood WITHOUT reading surrounding text. Include:
1. What is shown (task, dataset)
2. What to look at (arrows, colors, cropped insets)
3. Take-home message
4. Challenging case description if present

```
✅ "Fig. 3. Visual comparison with noisy data and K=100. The cropped region
    highlights the superior artifact suppression of our UnWave-Net compared
    to RegFormer." [UnWaveNet]
❌ "Fig. 3. Qualitative results on the test dataset."
```

### Invoke with
> "Design the qualitative figure for my MICCAI paper. Task: [task]. Output type: [output]. Suggest: (1) grid layout, (2) error visualization, (3) how many examples and which cases, (4) what to highlight with arrows/boxes, (5) write a self-contained caption."

---

## PART 4: ABLATION STUDY

### Standard Table Structure
```
Full model (all components)    |  best  |  best  |  best
w/o Component A                |   ↓    |   ↓    |   ↓
w/o Component B                |  ↓↓    |  ↓↓    |   ↓
w/o A + B (baseline)           | worst  | worst  | worst
[Alternative design of A]      |  mid   |  mid   |  mid
```

### The 1:1 Mapping Rule (critical)
**Every contribution bullet → one ablation row.**
**Every ablation row → one contribution bullet.**
Mismatch = reviewer flag.

### Invoke with
> "Here are my contribution bullets: [paste]. Here are my ablation rows: [paste]. For each contribution, confirm there is a corresponding ablation row. For each ablation row, confirm there is a corresponding contribution. List every mismatch."

### Design Choice Testing (beyond binary ablation)
- Sweep hyperparameter values: CardiacFlow Fig. 3 (synthetic data ratio 0–100%), UnWaveNet Fig. 4 (iterations T=4–30)
- Test alternative designs: MetaSeg Table 2 (4 initialization strategies), CRL (λ values)

### Ablation Visualization (6/16 award papers)
- Metric curves over conditions (CardiacFlow Fig. 6: volume curves for all ablation variants)
- Training convergence plots (UnWaveNet Fig. 4: PSNR vs. iterations)
- Side-by-side rendered output with metric overlaid (SurgTPGS Fig. 4: PSNR per condition)

### Ablation Narrative Pattern
```
"We conduct ablation studies on three components of [METHOD]:
(i)  [Component A] removed → [metric] drops from X to Y
(ii) [Component B] removed → [specific failure mode described]
(iii) [Design choice] changed → diminishing return above [value]"
```
Always cite specific numbers. Never write: "removing each component degrades performance."
