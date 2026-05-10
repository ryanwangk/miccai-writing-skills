# Skill Test 10: Full Paper Consistency Audit
**Skill file:** `.claude/skills/miccai-consistency-audit.md`
**Paper:** MedSAM-Adapt (using all draft sections from tests 1–9)

---

## INPUT — Cross-Section Summary for Audit

Pulling the component names and claims from across all draft sections:

**Abstract (weak draft):**
- No method name given
- "uncertainty estimation to guide prompt tuning"
- No specific numbers

**Introduction contributions (weak draft):**
1. "novel uncertainty module"
2. "new prompt tuning strategy"
3. "state-of-the-art results"
4. "comprehensive ablation"

**Method section names (weak draft):**
- Section 2.1: "Uncertainty Estimation"
- Section 2.2: "Selective Prompt Tuning"
- Loss: L = L_CE + L_Dice (inline, unnumbered)

**Ablation rows (weak draft):**
- "w/o uncertainty"
- "w/o LoRA"

**Results (weak draft):**
- Table 1: Dice only, BTCV only
- Abstract-level claim: not stated

**Conclusion (weak draft):**
- "uses uncertainty to guide prompt tuning"
- No specific numbers

---

## PROMPT USED

From `miccai-consistency-audit.md`:
> "Perform a consistency audit across all 5 checks. List every inconsistency found with the location (section, paragraph) and the fix needed."

---

## AUDIT RESULTS — 5 CHECKS

### Check 1: Contribution ↔ Method Naming

| Contribution (Intro) | Method Section Name | Match? | Fix |
|---------------------|---------------------|--------|-----|
| "novel uncertainty module" | "Uncertainty Estimation" (Sec 2.1) | ❌ Partial | Rename to BUM in BOTH places |
| "new prompt tuning strategy" | "Selective Prompt Tuning" (Sec 2.2) | ❌ Partial | Rename to SLRA in BOTH places |
| "state-of-the-art results" | Not in Method | ❌ Result ≠ contribution | Remove from contribution list |
| "comprehensive ablation" | Not in Method | ❌ Ablation ≠ contribution | Reframe as validation contribution |

**Mismatches found: 4**
- The method uses no acronyms; the contribution list uses no acronyms; the ablation uses "w/o uncertainty" and "w/o LoRA" — three different naming conventions for the same two components across three sections.

**Fix:** Adopt BUM and SLRA as the canonical names. Apply consistently to: abstract, introduction contributions, method subsection titles (2.1 BUM, 2.2 SLRA), ablation rows ("w/o BUM", "w/o SLRA"), and conclusion.

---

### Check 2: Contributions ↔ Ablation Mapping

| Contribution | Ablation Row | Match? |
|-------------|-------------|--------|
| BUM (uncertainty estimation) | "w/o uncertainty" | ⚠️ Partial — "w/o uncertainty" doesn't isolate boundary-level vs. global scoring |
| SLRA (selective low-rank) | "w/o LoRA" | ❌ Wrong — "w/o LoRA" tests the presence of LoRA, not the selectivity. Missing: "Uniform LoRA" row |
| MedSAM-Adapt framework | None | ❌ No row showing the combined benefit vs. full fine-tuning (catastrophic forgetting baseline) |
| Multi-benchmark validation | N/A (evaluation ≠ ablatable) | ✅ Correct to not ablate |

**Mismatches found: 2**
- SLRA's selectivity claim has no ablation row
- Combined framework has no comparison to the naive full fine-tuning baseline

**Fix:** Add "Uniform LoRA (all tokens)" and "Full fine-tuning (backbone unfrozen)" rows to Table 2.

---

### Check 3: Abstract Number ↔ Results Table

**Claimed in abstract (weak draft):** No number stated.
**In Table 1:** 84.3% Dice for MedSAM-Adapt.

❌ The abstract makes no quantitative claim at all — so the number from the table is orphaned (not promoted to the abstract where reviewers first look).

**Fix:** Add to rewritten abstract: "achieving 84.3% mean Dice on BTCV with 10 labeled volumes, surpassing the strongest baseline by 4.9%."

Additional number check:
- Introduction mentions "few-shot (5–20 volumes)" — Table 1 only tests 10 volumes. ❌ Claim of 5-volume and 20-volume performance is made in introduction but not shown in any table.
- **Fix:** Add a labeled-data scaling experiment (Table 3) showing Dice at 5, 10, 20 volumes — or remove the "5–20" claim from the introduction.

---

### Check 4: Introduction Gap ↔ Method Solution

| Gap named in Introduction | Method component that addresses it | Match? |
|--------------------------|-----------------------------------|--------|
| "catastrophic forgetting" from full fine-tuning | SLRA keeps backbone frozen | ✅ |
| "prompt collapse" on few labeled cases | BUM selects uncertain tokens for update | ✅ |
| "indiscriminate adaptation wastes capacity on reliable regions" | BUM + SLRA selectivity | ✅ |
| "domain shift across scanners" | Not addressed in Method | ❌ Named in gap but no method component handles it |

**Mismatch found: 1**
- "Domain shift across scanners" is mentioned as a failure mode of few-shot methods in Para 2, but no component of MedSAM-Adapt specifically addresses inter-scanner variation. Either: (a) remove the domain shift framing from the introduction, or (b) add a domain normalization component and test it.

---

### Check 5: Contributions ↔ Conclusion

| Contribution | Referenced in Conclusion? | Specific result cited? |
|-------------|--------------------------|----------------------|
| BUM (boundary uncertainty) | ⚠️  "concentrating prompt adaptation on high-uncertainty boundary regions" — implicit | ✅ "84.3% Dice, +4.9%" cited |
| SLRA (selective low-rank) | ⚠️  "73% fewer trainable parameters" — mentioned | ✅ quantified |
| MedSAM-Adapt framework | ✅ Named explicitly | ✅ |
| Multi-benchmark validation | ❌ Not mentioned in conclusion | ❌ |

**Mismatch found: 1**
- Multi-benchmark (MSD, LiTS) results are not mentioned in the conclusion. If this is a claimed contribution, it should appear: "MedSAM-Adapt consistently generalizes across BTCV, MSD, and LiTS with 10 labeled volumes."

---

## SUMMARY OF ALL INCONSISTENCIES FOUND

| # | Check | Location | Issue | Fix |
|---|-------|----------|-------|-----|
| 1 | Naming | Intro → Method → Ablation | "uncertainty module" / "Uncertainty Estimation" / "w/o uncertainty" | Unify as "BUM" everywhere |
| 2 | Naming | Intro → Method → Ablation | "prompt tuning" / "Selective Prompt Tuning" / "w/o LoRA" | Unify as "SLRA" everywhere |
| 3 | Ablation | Table 2 | No row testing selectivity (Uniform LoRA baseline missing) | Add "Uniform LoRA" row |
| 4 | Ablation | Table 2 | No row showing catastrophic forgetting (full FT baseline missing) | Add "Full fine-tuning" row |
| 5 | Abstract ↔ Table | Abstract, Table 1 | Abstract states no number | Add 84.3% + 4.9% to abstract |
| 6 | Intro claim ↔ Table | Intro para 5, Table 1 | "5–20 volumes" claimed; only 10 tested | Add Table 3 or narrow claim to "10 volumes" |
| 7 | Gap ↔ Method | Intro para 2, Method | Domain shift named as gap; no method component addresses it | Remove or address in method |
| 8 | Contributions ↔ Conclusion | Conclusion | Multi-benchmark validation not mentioned | Add sentence referencing MSD/LiTS results |

**Total inconsistencies: 8** — any of these would draw a reviewer comment. All are fixable in 1–2 revision passes.
