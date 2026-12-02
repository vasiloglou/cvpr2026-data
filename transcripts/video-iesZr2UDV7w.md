# Beyond the Static World: Continual Category Discovery under Visual Drift

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38897

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm Wei Feng from Monash University. Today I will present our CVPR 2026 work Beyond the Statistic-Award Continual Category Discovery under Visual Drifts, which studies realistic open -world setting where data arrives continuously. New categories emerge over time, and the visual domain also keeps drifting. First I will introduce the background.
Generalize the category discovery and storage cluster both known and unknown classes from unlabeled data, but it seems all data are available at once. Conditional category discovery relaxes this by allowing data to arrive in stages, but existing CCD methods still assume a single stable demand.
In reality, real application server data streams often come from different hospitals, cameras, weather conditions or image protocols once the main drift happens. Existing CCD methods decorate sharply. So our question is how can we discover new categories continuously under visual domain drift.
So here we define open continual career discovery. At each stage, the incoming unlabelled data may contain both the known and unknown categories, and may also come from unseen domains. This creates three challenges, preserving known classes recognition, discovering novel categories from a non -stationary stream, and avoiding negative transfer caused by blindly aligning mismatched label space.
So, OCCD is not simply a CCD plus domain adaptation, it requires a new framework. This is our framework. Our framework has three components. First, WSM separates known class and unknown samples without requiring the unknown class ratio.
Second, ZDIC aligns known class prototypes or cross-domains using adversarial learning. Third, ZTC preserves the topological relationships between known and novel categories under frequency domain style perturbations.
Together, these modules address the known and unknown separation, known class stability, and novel class discovery. First, we will introduce the WSM module.
WSM is designed for prior afraid known versus unknown separation. We first use a partial unbalanced optimal transport between incoming samples and known class prototypes that relax the marginal or lost samples from unknown class to remain unmatched. Then we perform response spectrum quantization by swiping the temperature across multiple scales and clustering the response patterns into
No unknown groups. This avoids using a manually defined confidence threshold or any prior unknown ratio.
After WSM module, the selected non-samples mainly still come from unseen domains. CDSA builds target domain pseudo prototypes using confidence-weighted averaging and aligns them with source domain prototypes through a small discriminator and a gradient reversal layer. Importantly, we align not only
non -class prototypes rather than the entire distribution which reduces negative transfer for non -class cases
Then for novel class, we introduce the city system module. City system focuses on novel class robustness. The key idea is that the relative similarity between known and novel categories should remain stable under style changes. We generate style shifted views using Fourier domain amplitude.
sweeping and enforce consistency between the original and shifted views in their distance patterns to known prototypes. This helps preserve category topology under visual shifts. For experimental results, we evaluate on SSBC benchmark and the DomainNet benchmark under three -stage continual protocol. We
Report the performance using clustering accuracy across all classes, old classes and new classes on both known and unknown domains. Across both benchmarks, our method consistently outperforms the existing GCD and CCD baselines.
These improvements are especially clear on novel categories and remaining stable across multiple continual stages. This shows that our method can handle not only the first discovery stage but also longer streams where categories and domains evolve together.
For the blazing studies, we found that the WSM is the most critical component for novel class recall. CDSA improves non-clustered robustness under domain shift, while CDCC mainly contributes to novel category discovery.
And we also visualize the response matrix. The value of the response matrix for unknown class samples are notably lower, allowing them to be easily distinguished.
In conclusion, we introduce OCCD, a new setting where stream data and novel categories and visual drift occur simultaneously. Our method combines prior free, unknown separation, prototype level of domain alignment, and topological preserving consistency. And the experiments of SFCPC and DomainNet show consistent improvements over existing GCD and CCD methods.
Thank you. I'm happy to take questions.
