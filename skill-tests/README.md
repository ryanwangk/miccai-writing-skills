# Skill Tests — MedSAM-Adapt

All 11 MICCAI writing skills tested on a single fictional paper:
**"MedSAM-Adapt: Uncertainty-Guided Prompt Tuning of Foundation Models for Few-Shot Medical Image Segmentation"**

Each test file shows: weak draft input → skill prompt used → critique → improved output → table of changes.

| File | Skill | Key finding from test |
|------|-------|----------------------|
| `test-abstract.md` | Abstract Writer | Opened with banned phrase, no method name, no number, 127 words → rebuilt to 202 words with BUM+SLRA named and 84.3% Dice |
| `test-introduction.md` | Introduction Builder | "Deep learning achieved remarkable success" + citation dump [1–8] + 3 weak bullets → 6-paragraph arc with clinical bottleneck, 3 approach categories, 3 named failure modes, 4 specific contribution bullets |
| `test-contributions.md` | Contribution Sharpener | "novel uncertainty module that improves performance" × 4 → named components (BUM, SLRA), specific numbers, 0 results disguised as contributions |
| `test-related-work.md` | Related Work Organizer | Chronological dump ending with "recently various methods..." → 3 categories (supervised / semi-supervised & few-shot / FM) each ending with distinguishing sentence |
| `test-method.md` | Method Section Checker | No figure reference, no equation numbers, component names inconsistent with intro → figure reference added, Eqs (1–3) numbered, BUM+SLRA unified |
| `test-quantitative.md` | Quantitative Auditor | Dice only, BTCV only, no std, 4 baselines → Dice+HD95+NSD+Params, BTCV+MSD+LiTS, mean±std, p<0.01, 7 baselines |
| `test-qualitative.md` | Qualitative Designer | 3-column grid, vague caption "Qualitative results." → 5-column grid, 3 cases (easy + 2 hard), boundary error heatmaps, 120-word self-contained caption |
| `test-ablation.md` | Ablation Designer | 3 rows, Dice only, "removing degrades performance" → 11 rows (selectivity + design sweeps), Dice+HD95, specific numbers in narrative |
| `test-conclusion.md` | Conclusion Polisher | 250 words, 5× "we believe/hope", vague future work → 130 words, 0× believe/hope, 2 concrete future directions, clinical impact close |
| `test-consistency-audit.md` | Consistency Audit | 8 cross-section inconsistencies found: naming drift (BUM/SLRA), missing ablation rows, abstract has no number, "5–20 vols" claim untested, domain shift gap without method |
| `test-paper-type.md` | Paper Type Patterns | FM pattern: "MedSAM" baseline not labelled as "full FT", framing adversarial not empowering, no scatter plot. Efficiency: no params in abstract or table. Both fixed. |

## How to use these tests

When working on your own MICCAI paper, use any test file as:
1. **Template:** Copy the "PROMPT USED" section and substitute your draft text
2. **Reference:** See the before/after table to understand what the skill catches
3. **Checklist:** Run the critique points against your own section before applying the full rewrite
