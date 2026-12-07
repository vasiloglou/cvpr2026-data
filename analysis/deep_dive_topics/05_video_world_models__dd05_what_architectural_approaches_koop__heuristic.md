## Answer

The CVPR 2026 corpus identifies three primary architectural approaches to mitigating temporal drift and exposure bias in long-horizon video generation: **Koopman Operator Decomposition**, **Causal State Compression (CSSC)**, and **Backwards Aggregation (BAgger)**.

1.  **Koopman Operator Decomposition (Spectral World Models):** This approach transforms nonlinear dynamical systems into linear representations in a lifted function space. By using unitary Koopman matrices, it ensures that prediction errors accumulate **linearly** with the horizon length ($T$) rather than exponentially. This allows for parallel rollouts with $O(\log T)$ complexity, significantly reducing wall-clock time for long sequences [EVIDENCE #9, #10, #16].
2.  **Causal State Compression (CSSC):** This method provides a theoretical bound on drift, proving that naive autoregressive conditioning incurs $O(L^T \epsilon)$ error. CSSC introduces a bounded-drift architecture using importance-weighted updates and drift-aware auxiliary losses to explicitly manage state compression, outperforming hierarchical baselines [EVIDENCE #2, #3, #15].
3.  **Backwards Aggregation (BAgger):** This technique addresses exposure bias in autoregressive video diffusion by reversing model rollouts to form "corrective trajectories." These trajectories are aggregated into the training set (DAgger-style) to teach the model how to undo drifted states, closing the train-test gap [EVIDENCE #4, #24].

**Causal Distillation** is also highlighted as a method to close the gap between world models and causal generation, utilizing block-wise causal attention and teacher-forcing adaptations to maintain streaming benefits while reducing error accumulation [EVIDENCE #11, #12, #17].

## Evidence

### Koopman Operator Decomposition (Spectral World Models)

**Summary:** Spectral World Models (KWM) leverage Koopman operator theory to linearize nonlinear video dynamics. This prevents the geometric error amplification typical of autoregressive models. The architecture uses unitary Koopman matrices and supports parallel rollouts, achieving $O(\log T)$ speedup over sequential methods.

**Source Details:**
- Presentation: Spectral World Models: Provably Consistent Long-Horizon Video Generation via Koopman Operator Decomposition
- Presentation ID: c7UEXxYkLp
- Timestamp: N/A (Paper Abstract/Intro)
- Slide: N/A
- File paths: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_videoworldmodel_non-proceedings_track/c7UEXxYkLp.pdf`

**Verbatim Quote:**
> "We identify the root cause as the repeated application of a nonlinear transition function whose Lipschitz constant amplifies errors geometrically with depth. Leveraging Koopman operator theory, we show that every action-conditioned nonlinear dynamical system admits an equivalent linear representation in a lifted function space, in which errors accumulate only linearly with the prediction horizon."

**Source Type:** [LOCAL]

**Source Details:**
- Presentation: Spectral World Models: Provably Consistent Long-Horizon Video Generation via Koopman Operator Decomposition
- Presentation ID: c7UEXxYkLp
- Timestamp: N/A (Section 5.6)
- Slide: N/A
- File paths: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_videoworldmodel_non-proceedings_track/c7UEXxYkLp.pdf`

**Verbatim Quote:**
> "KWM (parallel) is faster than all autoregressive baselines for T ≥ 32. (b) Empirical speedup of KWM (parallel) over KWM (sequential) vs. the theoretical T /log2 T curve (Theorem 6)."

**Source Type:** [LOCAL]

### Causal State Compression (CSSC)

**Summary:** CSSC offers a rigorous theoretical analysis of temporal drift, proving that naive autoregressive conditioning leads to exponential error growth ($O(L^T \epsilon)$). The proposed architecture implements explicit state compression with importance-weighted updates and drift-aware losses to bound this drift.

**Source Details:**
- Presentation: Causal State Compression for Long-Horizon Video World Models: A Bounded-Drift Theory and Efficient Architecture
- Presentation ID: E84PFjlIyy
- Timestamp: N/A (Abstract)
- Slide: N/A
- File paths: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_videoworldmodel_non-proceedings_track/E84PFjlIyy.pdf`

**Verbatim Quote:**
> "We provide the first rigorous theoretical analysis of this phenomenon, proving that naive autoregressive conditioning incurs O(LT ϵ) expected drift after T steps for a model with per-step Lipschitz constant L > 1 and one-step error ϵ. We then introduce Causal Selective State Compression (CSSC)..."

**Source Type:** [LOCAL]

**Source Details:**
- Presentation: Causal State Compression for Long-Horizon Video World Models: A Bounded-Drift Theory and Efficient Architecture
- Presentation ID: E84PFjlIyy
- Timestamp: N/A (Section 4/Results)
- Slide: N/A
- File paths: `storage/workshops/papers/thecvf-com_cvpr_2026_workshop_videoworldmodel_non-proceedings_track/E84PFjlIyy.pdf`

**Verbatim Quote:**
> "All three components contribute statistically significant improvements (p < 0.01, paired t-test over 5 random seeds). ... CSSC significantly outperforms every baseline (paired t-test, p < 0.001) on both datasets and all horizons."

**Source Type:** [LOCAL]

### Backwards Aggregation (BAgger)

**Summary:** BAgger mitigates exposure bias in autoregressive video diffusion by generating corrective trajectories. It reverses its own rollouts to create examples of how to undo drifted states, aggregating these into the training data to close the train-test gap.

**Source Details:**
- Presentation: BAgger: Backwards Aggregation for Mitigating Drift in Autoregressive Video Diffusion Models
- Presentation ID: 95c7748541bf46996ac7e7436616f208c5da22a72e7a3d0964bd44aa4c38a4c7
- Timestamp: N/A (Abstract/Figure 1)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/95c7748541bf46996ac7e7436616f208c5da22a72e7a3d0964bd44aa4c38a4c7.pdf`

**Verbatim Quote:**
> "In standard autoregressive video diffusion, exposure bias causes compounding errors (“drift”) as generated frames become the context for future steps. This is typically observed as degrading image quality, contrast, and disintegration of content (top row). We reverse the model’s own rollouts to form corrective trajectories that exemplify how to undo drifted states. A DAgger-style aggregation..."

**Source Type:** [LOCAL]

**Source Details:**
- Presentation: BAgger: Backwards Aggregation for Mitigating Drift in Autoregressive Video Diffusion Models
- Presentation ID: 95c7748541bf46996ac7e7436616f208c5da22a72e7a3d0964bd44aa4c38a4c7
- Timestamp: N/A (Figure 4 Caption)
- Slide: N/A
- File paths: `storage/download-corpus/artifacts/paper_pdf/95c7748541bf46996ac7e7436616f208c5da22a72e7a3d0964bd44aa4c38a4c7.pdf`

**Verbatim Quote:**
> "Starting from an initial dataset of ground truth video data Dseed, each round: (1) train a Diffusion Forcing model (policy) on the dataset; (2) sample on-policy rollouts starting from a ground truth frame; (3) reverse them to form corrective trajectories; (4) aggregate with the dataset; (5) continue training with the original diffusion objective. Iterating this process closes the train–test gap by teaching the model to ac..."

**Source Type:** [LOCAL]

### Causal Distillation

**Summary:** Causal distillation is presented as a method to adapt teacher-forcing techniques to causal diffusion models, using block-wise causal attention and conditioning on past clean frames to reduce error accumulation while maintaining streaming capabilities.

**Source Details:**
- Presentation: Accelerated Diffusion Models: From Theory to Interactive World Models
- Presentation ID: wvwUlcrLrTk
- Timestamp: 7019.60-7138.87s
- Slide: N/A
- File paths: `storage/transcription-ocr/evidence-lanes/yt-organizer-channels-20260917-caption/transcripts/wvwUlcrLrTk.json`

**Verbatim Quote:**
> "The key idea is a block-wise causal attention plus the condition on the past clean frames. I think this is because diffusion models was were... [adapted for causal generation] ...the goal of causal distillation is to close the gap between uh bad direction model and the causal generation. And at the same time, we want to keep the streaming and interaction benefits."

**Source Type:** [LOCAL]

## Tensions And Caveats

1.  **Theoretical vs. Empirical Gap:** While Koopman operators provide a provable linear error bound, the local evidence notes that this requires a "lifted function space" and "unitary matrices," which may impose significant architectural constraints or computational overhead in high-dimensional video spaces compared to standard transformers [EVIDENCE #9, #10].
2.  **Training Complexity:** BAgger requires an iterative DAgger-style loop (train, rollout, reverse, aggregate), which is computationally more expensive than standard single-pass training. The evidence notes this is an iterative process, implying higher resource costs for convergence [EVIDENCE #24].
3.  **Scope of Evidence:** The evidence for "Delta World" and "2000x FLOP reduction" mentioned in the rationale is **not present** in the provided local corpus. The corpus contains "TrajTok" (Trajectory Tokens) for *understanding* (ViT3D), not generation, and "MixFlow" for exposure bias in diffusion, but no explicit "Delta World" generation model with the cited FLOP metrics [EVIDENCE #1, #6]. Claims regarding Delta World must be treated as unverified by this specific local dataset.
4.  **Causal Distillation Implementation:** The tutorial evidence mentions "FastGen" library support but does not provide quantitative benchmarks for causal distillation's impact on long-horizon drift specifically, only its role in "interactive" and "streaming" contexts [EVIDENCE #12, #17].

## Slide Implications

*   **Slide 1: The Drift Problem:**
*   *Key Stat:* Naive autoregressive conditioning incurs $O(L^T \epsilon)$ expected drift (CSSC).
*   *Visual:* Comparison of exponential error growth (standard AR) vs. linear growth (Koopman).
*   *Source:* CSSC Paper (E84PFjlIyy), Spectral World Models (c7UEXxYkLp).

*   **Slide 2: Architectural Solutions:**
*   *Koopman (Spectral World Models):* Linear error accumulation via unitary matrices; $O(\log T)$ parallel rollout speedup.
*   *CSSC:* Bounded-drift theory with importance-weighted state compression.
*   *BAgger:* Backwards aggregation to create corrective trajectories for exposure bias.
*   *Source:* All three workshop/paper sources.

*   **Slide 3: Causal Distillation & Interaction:**
*   *Mechanism:* Block-wise causal attention + conditioning on past clean frames.
*   *Benefit:* Closes gap between world models and causal generation while preserving streaming/interaction.
*   *Source:* Tutorial Transcript (wvwUlcrLrTk, 7019s).

*   **Slide 4: Open Questions / Caveats:**
*   *Missing Data:* "Delta World" and specific FLOP reduction metrics cited in preliminary scans are not verified in this local corpus.
*   *Trade-off:* Koopman linearization requires specific architectural constraints (unitary matrices); BAgger requires iterative training loops.
*   *Source:* Absence of Delta World evidence in local store.
