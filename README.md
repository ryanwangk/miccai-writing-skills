# MICCAI Award Paper Writing Skills

A set of Claude Code skills and writing guidelines extracted from analyzing all 16 MICCAI 2024–2025 Best Paper, Honorable Mention, and Young Scientist Award papers in full.

## What's here

### Analysis Report
`MICCAI_Award_Paper_Analysis_Report.txt` — Fine-grained, section-by-section analysis of writing patterns across all 16 papers. Covers abstract, introduction, contributions, related work, method, quantitative results, qualitative results, ablation, conclusion, and 8 cross-cutting patterns with exact quotes from award papers.

### Claude Code Skills
`.claude/skills/` — 3 skills in the correct Claude Code format (`/skill-name/SKILL.md` with YAML frontmatter). Drop this into any project to get context-aware writing guidance when working on a MICCAI paper.

| Skill | Covers |
|-------|--------|
| `miccai-framing` | Abstract · Introduction · Contributions · Related Work |
| `miccai-evidence` | Method · Quantitative Results · Qualitative Results · Ablation |
| `miccai-review` | Conclusion · Consistency Audit · Paper-Type Patterns |

### Skill Tests
`skill-tests/` — Each skill tested on a fictional paper ("MedSAM-Adapt"), showing weak draft input → critique → improved output for all 11 original skill areas.

## Papers analyzed

**2025 Best Paper & Runners-up**
- Fit Pixels, Get Labels / MetaSeg (Rice University)
- Multifrequency NN Wave Inversion / MF-ElastoNet (Charité Berlin)
- Learning Segmentation from Radiology Reports / R-Super (Johns Hopkins)

**2025 Young Scientist Award**
- Reverse Imaging for Cardiac MRI Segmentation (TU Delft)
- OsteoOpt: Bayesian Optimization for Mandibular Reconstruction (UBC)
- CardiacFlow: 3D+t Four-Chamber Shape Generation (Imperial College)
- SurgTPGS: Semantic 3D Surgical Scene Understanding (CUHK)
- CRL: Concept-Driven Logical Rules for Medical Image Classification (Fudan)

**2024 Best Paper & Honorable Mentions**
- RoCoSDF: Neural SDF for Freehand 3D Ultrasound (ShanghaiTech)
- LighTDiff: Low-Light Enhancement for Surgical Endoscopy (U Sydney)
- ORacle: Large VLMs for OR Domain Modeling (TU Munich)

**2024 Young Scientist Award**
- ProstNFound: Foundation Models for Prostate Cancer Detection (Queen's)
- MetaAD: Metabolism-Aware Anomaly Detection in PET (ShanghaiTech)
- UnWave-Net: Unrolled Wavelet Network for Compton Tomography (CY Cergy)
- WsiCaption: Pathology Report Generation from WSIs (Westlake)
- OA-BreaCR: Ordinal Learning for Breast Cancer Prediction (NKI)

## How to use the skills

Copy `.claude/skills/` into your project root (or `~/.claude/skills/` for global use). Claude Code will auto-suggest the relevant skill based on context — e.g., `miccai-framing` activates when you're working on your abstract or introduction.

You can also invoke explicitly:
```
/miccai-framing     # working on abstract, intro, contributions, related work
/miccai-evidence    # working on method, results tables, figures, ablation
/miccai-review      # pre-submission: conclusion, consistency check, paper-type tuning
```

## Key findings (3 rules that separate award papers from the rest)

1. **Every contribution must be named, numbered, and ablatable.** "We improve performance" fails all three tests. "We introduce BUM, which reduces HD95 by 2.1mm vs. SAM-Med2D (p<0.01)" passes all three.

2. **The gap sentence must be a single, quotable claim.** Every award paper has exactly one sentence at the end of their "prior work limitations" paragraph that a reviewer could lift out and cite as the core motivation. If you can't write that sentence, your story isn't ready.

3. **Contribution bullets → method subsections → ablation rows must form a 1:1:1 chain.** Mismatch anywhere in this chain is the most common structural weakness found across rejected papers.
