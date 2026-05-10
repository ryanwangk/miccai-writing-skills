---
description: Write or critique the framing sections of a MICCAI paper — abstract, introduction, contribution bullets, and related work. Use when the user is working on any of these sections, asks if their opening is good, wants to check their contribution list, or needs to restructure their related work. Based on analysis of 16 MICCAI 2024–2025 award papers.
---

# MICCAI Framing Skill
*Covers: Abstract · Introduction · Contributions · Related Work*

---

## PART 1: ABSTRACT

### Template (7 sentences, 150–230 words)
```
[S1–2] Clinical/practical problem — what breaks in the real world, who is affected
[S3]   Specific limitation of existing approaches (technical or access gap)
[S4–5] Proposed method: NAME the method + core mechanism
[S6]   Best quantitative result with specific number
[S7]   Positioning claim / broader impact
```

### Invoke with
> "Draft/critique my MICCAI abstract. Use this structure: clinical problem → specific limitation → named method + mechanism → best number → positioning. 150–230 words. No 'deep learning has achieved remarkable success.' Active voice."

### 8-Check Audit
1. Does sentence 1 open with a clinical/practical problem (NOT a technical one)?
2. Is the method explicitly NAMED (acronym or title-case)?
3. Is there at least ONE specific number (%, ratio, metric value)?
4. Active voice: "we propose" not "a method is proposed"?
5. Keywords included (3–5, format: `Keywords: Term · Term · Term`)?
6. Code availability mentioned (GitHub URL or commitment)?
7. 150–230 words?
8. Last sentence positions the work (not just restates the method)?

### Strong Opening Sentences (from award papers)
- "Tumor segmentation in CT scans is key for diagnosis, surgery, and prognosis, yet segmentation masks are scarce because their creation requires time and expertise." [R-Super, 2025 BP]
- "Mandibular reconstruction is crucial after oral tumor resection, yet current methods rely on premorbid geometric approximations and struggle with achieving reliable donor-native bone union." [OsteoOpt, 2025 YS]
- "Pretrained segmentation models for cardiac MRI struggle to generalize across different imaging sequences due to significant variations in image contrast." [Reverse Imaging, 2025 YS]

### Banned Phrases (0/16 award papers use these)
- "Deep learning has achieved remarkable success..."
- "A method is proposed for..."
- "We believe our method..."
- "Various methods have been proposed..."

---

## PART 2: INTRODUCTION

### The 6-Paragraph Arc
```
Para 1: Clinical domain — why the task matters, who is affected, statistics if available
Para 2: What prior work has achieved (by APPROACH CATEGORY, not citation list)
Para 3: Specific failure modes of prior work (concrete, falsifiable, technical)
Para 4: The gap your work fills — ONE quotable sentence
Para 5: "In this work/paper, we propose [METHOD NAME], a [description] for [task]."
Para 6: Contributions list (2–5 items, each: action verb + specific claim)
```

### Invoke with
> "Review my introduction: (1) Does para 1 open with clinical stakes? (2) Is prior work organized by approach category — not a citation dump? (3) Does para 3 name specific failure modes? (4) Is there a single clear gap sentence? (5) Does the contributions list have 2–5 items each starting with an action verb and containing a specific claim? Identify the weakest paragraph and rewrite it."

### Gap Identification Formula
> "While [prior work] achieves [X], [it fails at] [Y] because [specific technical/clinical reason]."

Examples:
- "While these methods rely on multifrequency acquisitions, they are trained assuming single-frequency input and may not fully leverage multifrequency information." [MF-ElastoNet]
- "While surgical VLMs provide textual guidance, they remain confined to 2D frames, failing at the spatial level in 3D scenes." [SurgTPGS]

### Clinical Grounding Patterns (Para 1)
- **Disease prevalence:** "The American Cancer Society estimates 59,660 new cases of oral cancer will be diagnosed in 2025." [OsteoOpt]
- **Workflow bottleneck:** "Creating radiology reports is part of every radiologist's job, but creating voxel-wise segmentation masks is not." [R-Super]
- **Regulatory framing:** "The FDA principles emphasize 'explainability' and 'logic' as two aspects of trustworthy AI." [CRL]

---

## PART 3: CONTRIBUTIONS

### The 3-Question Test
For each contribution bullet, answer all three:
1. **Named component?** (A named thing = a memorable, citable contribution)
2. **Specific claim?** (A number, comparison, or falsifiable property)
3. **Ablatable?** (If you can't test it by removing it, it may not be a real contribution)

If any answer is NO → rewrite the bullet.

### Invoke with
> "Here are my draft contributions: [paste]. For each one: (1) Does it have a named component? (2) Does it contain a specific claim? (3) Does it start with an action verb? (4) Can it be ablated? Rewrite each weak item: 'We [verb] [named thing], which [specific claim] by [mechanism or comparison].'"

### Weak → Strong Transformations
| Weak | Strong |
|------|--------|
| "We improve performance on multiple benchmarks." | "We achieve a 329% relative improvement in predicted bone union likelihood compared to standard surgical practice across three mandibular defect types." [OsteoOpt] |
| "We propose a novel architecture." | "We introduce MF-ElastoNet, the first fully multifrequency neural network-based inversion for MRE, which integrates multiple acquisition frequencies as direct inputs." [MF-ElastoNet] |
| "We use a large dataset." | "We create a dataset of 6,718 CT-Report pairs from UCSF Hospital — more tumor CTs than any public abdominal CT dataset — enabling report-supervised segmentation at scale." [R-Super] |
| "We demonstrate effectiveness." | "We demonstrate that fitting an INR to image pixels alone predicts segmentation maps, achieving comparable Dice to U-Net with 90% fewer parameters." [MetaSeg] |

### Contribution Verb Taxonomy
| Type | Preferred verbs |
|------|----------------|
| New method/framework | propose, introduce, present |
| New component/module | introduce, develop, design |
| New dataset | curate, collect, construct, create |
| New insight/discovery | demonstrate, show, reveal |
| Validation/evaluation | validate, evaluate, assess |

### Coverage for a 3-contribution paper
- **#1:** Novel technical approach (named method/component)
- **#2:** Enabling technique or new dataset (named, specific)
- **#3:** Evaluation/validation (with specific result)

Never list more than 5. Papers with 6+ contributions appear unfocused.

---

## PART 4: RELATED WORK

### Placement Decision
**Integrate into Introduction** (10/16 award papers): when work addresses one primary research thread or page count is tight.
**Separate section** (6/16 award papers): when work sits at the intersection of 3+ research areas.
**Combined "Introduction and Related Works"** (UnWaveNet): acceptable for highly technical papers.

### Category-Based Organization Template
```
[Category A: e.g., Classical methods]
[2–3 sentences: what they do + what they achieve]
[1 sentence: "However, [specific limitation] because [technical reason]."]

[Category B: e.g., Deep learning approaches]
[Same pattern]

[Category C: e.g., Foundation model methods]
[Same pattern — leads directly into your contribution]
```

### Invoke with
> "Review my related work: [paste]. Check each paragraph: (1) Is it organized around an approach category? (2) Does each category end with a distinguishing sentence explaining why those methods don't solve MY problem? (3) Are specific failure modes named? Rewrite any paragraph that fails."

### Distinguishing Sentence Formula
> "While [prior work/category] achieves [X], [it fails at / does not address] [Y] due to [specific technical or clinical reason]."

Examples:
- "While NeRF-based methods reconstruct 3D structure, they struggle to accurately capture geometric shapes from ultrasound due to elevation distortion." [RoCoSDF]
- "While medical foundation models offer robust knowledge bases, their lack of specialized domain knowledge hinders PCa detection even with extensive fine-tuning." [ProstNFound]
- "Although general-domain 3D-language models achieve high accuracy in semantic queries for rigid objects, they fail in surgical scenes due to bleeding, occlusion, and soft-tissue motion." [SurgTPGS]

### Citation Density
- 3–6 citations per category = optimal
- >8 in a single sentence = citation dump (penalized by reviewers)

### Banned Phrases
| Banned | Replace with |
|--------|-------------|
| "to the best of our knowledge" | Just state the claim directly |
| "recently" (without year) | "Chen et al. (2023)" |
| "various methods have been proposed" | Name the actual approach types |
| "existing methods have limitations" | Name the specific limitation |
