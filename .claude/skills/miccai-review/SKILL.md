---
description: Polish and audit a MICCAI paper after drafting — conclusion, cross-section consistency, and paper-type-specific patterns. Use when the user wants to tighten their conclusion, run a pre-submission check for inconsistencies across sections, or apply tailored strategies based on their paper type (efficiency, foundation model, physics-driven, etc.). Based on analysis of 16 MICCAI 2024–2025 award papers.
---

# MICCAI Review Skill
*Covers: Conclusion · Consistency Audit · Paper-Type Patterns*

---

## PART 1: CONCLUSION

### Template (80–160 words)
```
[S1]   Restate core contribution — in DIFFERENT words from abstract
[S2]   Best quantitative result (specific number)
[S3]   The mechanism / insight that makes it work (1 sentence)
[S4–5] Future work — 1–2 specific, concrete directions
[S6]   Clinical impact / broader applicability
```

### Invoke with
> "Here is my conclusion: [paste]. Check: (1) Is the core contribution restated in different words than the abstract? (2) Is a specific number cited? (3) Is future work concrete (not 'we will explore')? (4) Is there a clinical impact statement? (5) Does it introduce any new results not in the paper? (6) Is it 80–160 words? Rewrite to fix any issues."

### What to Cut
- "We believe" / "We hope" → replace with concrete statements
- New results not in the paper → remove
- Direct repetition of abstract → rewrite with different framing
- More than 2 sentences of future work
- Vague future work ("we will explore various directions") → name the specific direction

### Strong Conclusion Examples
**R-Super:** "R-Super transforms radiology reports into supervision for segmentation, allowing us to scale segmentation AI by leveraging the vast amount of CT–Report pairs in hospitals... the exceptional R-Super results (e.g., +16% F1-Score) are an initial sample—and an unveiling—of the transformative potential of report-driven segmentation AI."

**Reverse Imaging:** "We introduced Reverse Imaging, a novel physics-grounded approach for cross-sequence generalization in cardiac MRI segmentation. [...] This approach offers a new paradigm for improving cardiac MRI segmentation generalizability, with potential applications to broader medical imaging tasks where domain shifts pose a significant challenge."

**SurgTPGS:** "SurgTPGS can revolutionize robot-assisted surgery by enabling robots to better understand and interact with the surgical environment, leading to more precise and safer robot-assisted surgery procedures."

### Limitation Acknowledgment (12/16 award papers include this)
1–2 sentences on a specific limitation builds credibility:
- "our approach inherits the inherent drawback of deep unrolled networks, particularly in terms of prolonged training time" [UnWaveNet]
- "larger datasets are needed for broader confirmation. To date, the approach has been tested in a single patient" [OsteoOpt]

### Clinical Impact Close (universal)
Last sentence should connect to clinical benefit — every award paper does this.

---

## PART 2: CONSISTENCY AUDIT

### Invoke with
> "Here is my full paper draft: [paste]. Perform a consistency audit across all 5 checks. List every inconsistency with location (section, paragraph) and the fix needed."

### Check 1: Contribution ↔ Method Naming
```
For each contribution bullet:
  → Find the exact named component in Method (same name, same acronym)
  → Flag any drift: "BUM" in intro vs. "Uncertainty Estimator" in method = broken
```

### Check 2: Contributions ↔ Ablation Mapping
```
For each contribution bullet → find corresponding ablation row ("w/o [component]")
For each ablation row → find corresponding contribution bullet
Flag: contribution with no ablation row
Flag: ablation row with no contribution bullet
```

### Check 3: Abstract Number ↔ Results Table
```
Every quantitative claim in the abstract must appear in a table or figure.
"F1 Score increased by up to 16%" → find the exact row and condition in Table 2 ✓
"reduces geometric errors by 16%" → HD95: 2.435 vs 2.024 → 16.9% ✓
```

### Check 4: Introduction Gap ↔ Method Solution
```
Every specific limitation named in para 3 of intro → direct Method component.
Gap: "single-frequency training" → Method 2.3: "Multifrequency Modeling" ✓
Gap: "concept leakage" → Method 2.1: "binary concepts" + 2.2: "logical layers" ✓
If gap is named but no method component addresses it → the story is broken.
```

### Check 5: Contributions ↔ Conclusion
```
Every contribution in the Introduction list → referenced in Conclusion with specific result.
Common failure: 3 contributions in intro, only 1 mentioned in conclusion.
```

### Full Pre-Submission Checklist
```
□ Every named component in contributions appears in Method (same name)
□ Every contribution has an ablation row (and vice versa)
□ The number in the abstract appears in a results table
□ The gap in para 3 of intro is addressed by a Method component
□ Every contribution is referenced in the Conclusion
□ Loss function names in Method match training details
□ Figure numbers referenced in text actually exist
□ Acronyms defined once and used consistently throughout
□ Architecture figure is Figure 1 or Figure 2
□ Code availability stated (abstract, footnote, or acknowledgment)
□ Limitations acknowledged (Discussion or Conclusion)
□ Multi-dataset or multi-condition validation present
□ Baseline includes a simple/classical method
□ Mean ± std reported for all metrics
□ Disclosure of Interests statement included
□ Funding acknowledgment included
```

---

## PART 3: PAPER-TYPE PATTERNS

Apply after identifying your paper's category. Multiple categories can apply.

### EFFICIENCY papers (LighTDiff, MetaSeg, UnWaveNet, SurgTPGS)
- Lead with efficiency in every section: abstract, contributions, results, conclusion
- FPS / parameters / training time as **primary** metrics in Table 1 (not supplementary)
- Add a performance-efficiency scatter plot or dedicated efficiency table
- State as: "X% fewer parameters / Y× faster / Z minutes training"
- Show efficiency curves over design choices (PSNR vs. iterations, Dice vs. #params)

### FOUNDATION MODEL papers (ProstNFound, ORacle, R-Super)
- Include a fine-tuned FM baseline — you must beat the FM directly
- Frame as "empowering FM with domain knowledge," not replacing it
- Report parameter efficiency (how much you add to the FM backbone)
- Multi-center validation is critical
- Contributions must address the FM's specific weakness (e.g., "lack of specialized domain knowledge hinders success even with extensive fine-tuning")

### PHYSICS-DRIVEN papers (MF-ElastoNet, Reverse Imaging, UnWaveNet, OsteoOpt)
- Include numbered physics equations in Method; separate established math from novel contributions
- Add "Related Theories" or "Background" subsection before proposed method
- Physics assumptions can be contributions: "we assume a viscoelastic material model"
- Validate on simulation data FIRST, then in vivo SECOND
- Include sensitivity analysis: "varying parameters by ±10% resulted in <4% change in objective"

### DATASET papers (WsiCaption, R-Super, OsteoOpt)
- Dataset gets its own Method subsection with collection pipeline figure
- Report statistics: samples, split, annotation process, quality control
- Compare with public datasets to show yours is larger or more diverse
- Include inter-annotator agreement or extraction accuracy

### DOMAIN ADAPTATION / CROSS-MODAL papers (MetaAD, ProstNFound, Reverse Imaging, R-Super)
- Frame gap as an access problem (clinical sites can't afford modality X, or labels are scarce)
- Validate with clinical operating points: sensitivity at fixed specificity, C-index
- Multi-institution validation required
- Acknowledge imprecision explicitly as a known trade-off

### INTERPRETABILITY / XAI papers (CRL)
- Interpretability must be a primary contribution, not an afterthought
- Split results: utility analysis + generalizability analysis + interpretability analysis
- Show clinical validation of learned rules (align with clinical knowledge)
- Include OOD evaluation as a separate table
- State performance trade-off honestly

### SURGICAL SCENE UNDERSTANDING papers (SurgTPGS, ORacle, LighTDiff)
- Use real surgical footage in qualitative figures — not phantom data
- Include multi-task evaluation: reconstruction + semantic query + real-time FPS
- Use two real-world surgical datasets minimum
- Test VLMs with CLIP, SurgVLP, and domain-specific variants
- Efficiency (FPS, training time) is as important as accuracy for surgical = real-time

### GENERATIVE MODELING papers (CardiacFlow, MetaAD, Reverse Imaging)
- Include both generation quality (FID, vFID) AND downstream task improvement (DSC)
- Ablation must show what happens without each generative design choice
- Show visual quality of generated samples at multiple time steps or conditions
- Report periodic consistency / temporal coherence metrics for dynamic data
- Demonstrate data augmentation benefit: "75% synthetic data → best completion accuracy"
