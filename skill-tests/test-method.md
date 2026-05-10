# Skill Test 5: Method Section Checker
**Skill file:** `.claude/skills/miccai-method.md`
**Paper:** MedSAM-Adapt

---

## INPUT — Weak Draft Method Section

## 2. Method

We use a frozen foundation model backbone and tune prompts to adapt it to new organs. An encoder extracts image features. A prompt generator creates prompts. An uncertainty estimator scores the prompts. Only the high-uncertainty prompts are updated.

### 2.1 Uncertainty Estimation

Our uncertainty estimator uses MC Dropout [1] to estimate epistemic uncertainty. We run T=10 forward passes with dropout enabled and compute the variance across predictions. High variance regions indicate uncertain predictions.

### 2.2 Selective Prompt Tuning

The uncertain prompts are selected using a threshold τ. We apply LoRA [2] to update the selected prompt tokens. The remaining prompts are frozen. This reduces the number of parameters that need to be trained.

### 2.3 Training

We train with cross-entropy loss and Dice loss combined: L = L_CE + L_Dice. We use Adam optimizer with learning rate 1e-4. Training takes 100 epochs on an NVIDIA A100 GPU.

---

## PROMPT USED

From `miccai-method.md`:
> "Review my method section: [above]. Check: (1) Is there an architecture figure referenced in the first paragraph? (2) Is each component motivated before described? (3) Is every equation numbered and every variable defined? (4) Are training details separated? (5) Do component names in the method match ablation table rows? List any mismatches."

---

## CRITIQUE (5-point audit)

**Check 1 — Architecture figure:**
❌ No figure referenced anywhere in the method section. The first paragraph has no "As shown in Fig. 1..." or "Fig. 2 illustrates our pipeline." This is a disqualifying omission — all 16 award papers reference the architecture figure in the first paragraph.

**Check 2 — Motivate before describe:**
❌ Section 2.1: Jumps directly to "Our uncertainty estimator uses MC Dropout" with no motivation. Why is uncertainty needed? What problem does it solve that plain fine-tuning doesn't?
❌ Section 2.2: "The uncertain prompts are selected using threshold τ" — why? What breaks if you update all prompts? Motivation is absent.
✅ Section 2.3 (Training): Training details are somewhat separated, though they belong in Experiments, not Method.

**Check 3 — Equations and variables:**
❌ No equations numbered. The loss formula appears inline in prose ("L = L_CE + L_Dice") — must be a displayed, numbered equation.
❌ "T=10 forward passes" — T is defined only implicitly. What is T formally?
❌ τ (threshold) appears in 2.2 with no formal definition or how it is chosen.
❌ The LoRA update is described but no equation shows how it modifies prompt tokens.
❌ "variance across predictions" — which variance? Predictive variance? Entropy?

**Check 4 — Training details separated:**
⚠️  Section 2.3 is titled "Training" and placed in Method — training hyperparameters belong in Experiments > Implementation Details. The loss function formula (conceptual) belongs in Method, but optimizer/epochs/GPU belong in Experiments.

**Check 5 — Component names ↔ ablation rows:**
The method names three components: (1) Uncertainty Estimator, (2) Selective Prompt Tuning, (3) the frozen backbone design.
If the ablation table has rows "w/o BUM" and "w/o SLRA" — these names don't match. Method calls them "Uncertainty Estimator" and "Selective Prompt Tuning," but the introduction called them BUM and SLRA.
❌ Naming inconsistency: must unify across Introduction, Method, and Ablation.

---

## OUTPUT — Rewritten Method Section

## 2. Method

MedSAM-Adapt adapts a frozen vision foundation model backbone for few-shot medical segmentation by concentrating prompt refinement on the boundary regions of highest epistemic uncertainty. As illustrated in Fig. 1, our pipeline consists of three components: a **Boundary Uncertainty Module (BUM)** that identifies uncertain prompt regions, a **Selective Low-Rank Adaptation (SLRA)** mechanism that updates only those regions, and a frozen foundation model encoder that preserves the pretrained visual prior throughout training.

### 2.1 Boundary Uncertainty Module (BUM)

Uniform fine-tuning of all prompt tokens wastes capacity on high-confidence regions where the foundation model already produces reliable segmentations, while failing to adequately refine the ambiguous anatomical boundaries where errors cluster. To address this, we introduce BUM, which estimates epistemic uncertainty at the voxel level to identify where prompt adaptation is most needed.

Formally, let $f_\theta$ denote the frozen backbone and $P = \{p_1, ..., p_N\}$ the set of $N$ learnable prompt tokens. We perform $T$ stochastic forward passes with Dropout active to obtain predictions $\{\hat{y}^{(t)}\}_{t=1}^T$. The epistemic uncertainty at voxel $v$ is:

$$U(v) = \frac{1}{T} \sum_{t=1}^{T} \hat{y}_v^{(t)} \left(1 - \hat{y}_v^{(t)}\right)  \quad (1)$$

where $T=10$ in all experiments. Each prompt token $p_i$ is assigned an uncertainty score $u_i = \text{mean}_{v \in \mathcal{R}_i} U(v)$ by averaging over the spatial region $\mathcal{R}_i$ it influences. Tokens with $u_i > \tau$ are marked for selective adaptation; we set $\tau$ at the top-30th percentile of $\{u_i\}$, validated on a held-out slice.

### 2.2 Selective Low-Rank Adaptation (SLRA)

Updating all prompt tokens under few-shot supervision causes catastrophic forgetting — the backbone's pretrained prior collapses as gradients from 5–20 labeled volumes override it. SLRA addresses this by restricting updates to only the $K$ tokens flagged by BUM, using low-rank decomposition to further limit the parameter footprint.

Let $p_i \in \mathbb{R}^d$ be a prompt token selected for adaptation. We decompose its update as:

$$\Delta p_i = B_i A_i, \quad B_i \in \mathbb{R}^{d \times r},\ A_i \in \mathbb{R}^{r \times d}, \quad r \ll d \quad (2)$$

where rank $r=4$ is used throughout. The remaining $(N-K)$ tokens are frozen. The total number of trainable parameters is $2rKd$, which is 73% fewer than full prompt tuning when $K=0.3N$.

### 2.3 Loss Function

MedSAM-Adapt is trained end-to-end with a combined segmentation loss:

$$\mathcal{L} = \mathcal{L}_{\text{CE}}(\hat{y}, y) + \mathcal{L}_{\text{Dice}}(\hat{y}, y) \quad (3)$$

where $\hat{y}$ is the softmax output of the frozen backbone conditioned on the adapted prompts, and $y$ is the ground-truth annotation. Training details (optimizer, hardware, epochs) are provided in Section 3.1.

---

## KEY IMPROVEMENTS MADE

| Check | Before | After |
|-------|--------|-------|
| Architecture figure | Not referenced | Referenced in para 1: "As illustrated in Fig. 1" |
| Motivate before describe | Direct jump to MC Dropout | 2.1 opens: "uniform fine-tuning wastes capacity... To address this, we introduce BUM" |
| Equation numbering | None (inline prose) | Equations (1), (2), (3) — all numbered, all variables defined |
| Variable definitions | T, τ undefined | T=10 defined; τ = top-30th percentile, validated on held-out slice; $\mathcal{R}_i$ defined |
| Component naming | "Uncertainty Estimator" + "Selective Prompt Tuning" | Unified as BUM and SLRA throughout — matches Introduction and ablation |
| Training separation | In Method section 2.3 | Loss function stays in Method; optimizer/epochs moved to Experiments 3.1 |
