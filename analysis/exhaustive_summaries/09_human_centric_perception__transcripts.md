# Human-Centric Perception: Motion, Avatars, Behavior, and Inclusion - transcripts

## Summary

This synthesis highlights a massive expansion in human-centric perception, transitioning from static 2D pose estimation to dynamic, physically grounded, and socially aware 3D/4D representations. A major trend is the evolution of 3D avatars and Codec Agents, leveraging Gaussian Splatting and joint multimodal generation for real-time, photorealistic, and emotionally expressive interactions. Concurrently, human motion synthesis is moving beyond purely kinematic, holistic approaches toward part-specific and biomechanically constrained models that ensure physical plausibility and prevent artifacts like foot-sliding. Egocentric vision and XR are driving innovations in intent recognition, skill assessment, and behavioral biometrics, supported by large-scale datasets like Ego-Exo4D. Crucially, the field is prioritizing inclusivity and ethics, evidenced by residual-limb aware mesh recovery for amputees, critical re-evaluations of sign language AI to align with deaf community needs, and sophisticated privacy-preserving techniques that balance rich behavioral analytics with identity protection.

## Narrative

The landscape of human-centric perception is rapidly evolving to capture the full complexity of human physical and social presence. In the realm of digital humans, the community is moving beyond static 3D Morphable Models (3DMMs) to embrace Gaussian Splatting and video diffusion priors. This transition enables the modeling of complex, motion-dependent physical phenomena, such as realistic clothing deformation and strand-based hair simulation. Furthermore, the development of 'Codec Agents' is pushing interactive avatars toward joint, multimodal synthesis of speech, facial expressions, and body gestures, reducing latency and enabling zero-learning human-computer interaction.

Simultaneously, human motion synthesis is becoming highly granular and physically grounded. Models like PARTY demonstrate that decomposing generation into specific anatomical parts yields superior semantic alignment with text prompts. To bridge the gap between visual perception and physical reality, researchers are enforcing biomechanical constraints on reconstructed motions. Frameworks like Half-Physics and InterPhys blend kinematic control with physical interaction, resolving penetration and non-causal motion artifacts to ensure that generated motions are viable for downstream robotics and embodied AI.

As human-centric AI integrates into wearable and XR devices, egocentric vision and biometrics have become critical frontiers. Systems can now infer human intent purely from camera trajectories (CamFormer) and forecast 3D scan paths for clinical assessments. However, the rich nature of XR motion data introduces significant privacy risks. In response, the community is developing sophisticated anonymization frameworks, such as 'Privatize', which resynthesizes eye images to hide identity while preserving gaze geometry. Finally, inclusivity is gaining necessary prominence. Frameworks like ResiHMR pioneer residual-limb aware mesh recovery, and critical reviews of sign language AI are pushing the field to align more closely with the actual linguistic and phonological needs of the deaf community, signaling a maturation of human-centric AI that prioritizes physical realism, social intelligence, and ethical deployment.

## Key Points

- 3D Avatars & Codec Agents: The field is shifting toward Gaussian Splatting and joint multimodal generation (speech, facial expressions, body gestures) to create real-time, relightable, and emotionally expressive avatars with complex cloth and hair dynamics.
- Physically Grounded Motion Synthesis: Generative motion models are integrating biomechanical constraints, IMU sensor fusion, and Lagrangian dynamics to resolve physical implausibilities (e.g., foot sliding, object interpenetration) inherent in purely kinematic approaches.
- Egocentric & XR Perception: Leveraging datasets like Ego-Exo4D and Project Aria, models are advancing in fine-grained action anticipation, procedural guidance, and intent recognition directly from camera trajectories and 3D gaze forecasting.
- Inclusive AI & Accessibility: Innovations include residual-limb aware 3D mesh recovery (ResiHMR) for amputees and diffusion-based sign language translation, though researchers emphasize the need to better align sign language AI with the deaf community's focus on phonological perception.
- Privacy-Preserving Biometrics: As XR devices capture multivalent behavioral data, new frameworks are emerging to protect identity (e.g., gaze-preserving eye anonymization, mmWave radar, differential privacy) while maintaining downstream utility for HCI tasks.
- Affective & Behavioral Analysis: Emotion recognition is transitioning to open-vocabulary, LLM-driven generative understanding, enabling nuanced analysis of complex social dynamics and clinical applications like autism screening.

## Tensions Or Contrasts

- Structured vs. Unstructured Representations: The ongoing debate in avatar generation between using explicit parametric models (like SMPL) which offer strong priors and control, versus purely data-driven methods (like Gaussian Splatting) which offer higher photorealism but lack structural guarantees.
- Kinematic Generation vs. Physical Plausibility: While generative video models produce visually pleasing human motions, they often fail anatomical and physical plausibility tests (e.g., foot sliding, penetration), requiring explicit biomechanical regularization or physics-in-the-loop optimization.
- Privacy vs. Analytics: The tension between extracting rich behavioral analytics (like eye gaze, intent, and engagement) from XR/egocentric data and preserving user privacy, which often degrades the performance of downstream computer vision tasks.
- AI Research Goals vs. Community Needs: The push for sign language translation in AI research contrasts sharply with the deaf community's actual priorities, which emphasize linguistic study, equal language status, and phonological perception over mere translation.

## Open Questions

- How can physics-aware motion generation models scale to handle highly complex, multi-object, and multi-agent environments in real-time without relying on computationally heavy simulations?
- How can sign language AI models be trained to develop human-like phonological perception that is robust to distribution shifts and non-lexical signs?
- Can differential privacy and anonymization techniques be extended to 3D human mesh recovery and dynamic video generation while preserving high-fidelity temporal consistency?
- How can foundation models be effectively adapted to capture fine-grained, high-level affective constructs (e.g., sarcasm, engagement) where they currently underperform compared to specialized deep models?

## Analysis Feed

### What To Emphasize

- The integration of biomechanical physics and IMU sensor fusion into human motion reconstruction to ensure downstream utility for robotics and embodied AI.
- The rapid advancement of 3D Gaussian Splatting and joint multimodal generation for creating animatable, relightable, and emotionally expressive human avatars.
- Critical advancements in inclusive AI, specifically amputee-aware mesh recovery and the push for phonologically aware sign language models.
- The emergence of behavioral biometrics in XR and the critical need for privacy-preserving transformations (e.g., controlled resynthesis, differential privacy).

### Representative Examples

- Dina Avatar and Codec Agents for photorealistic, dynamic avatar generation.
- PARTY and Half-Physics for part-guided and physically grounded motion synthesis.
- ResiHMR for inclusive, residual-limb aware 3D human mesh recovery.
- Privatize and M4Human for privacy-preserving gaze estimation and radar-based perception.
- CamFormer for pixel-free, trajectory-based egocentric action recognition.

### Risks Or Caveats

- Generative models hallucinating physically impossible human motions or suffering from identity drift in extreme poses.
- Motion data in VR/XR is highly multivalent; users may unknowingly leak sensitive attributes (e.g., cognitive impairment, demographics) through simple interactions.
- Heavy reliance on synthetic or LLM-generated data may introduce unmeasured biases or fail to capture the true physical constraints of human motion.
- AI systems designed for disabled communities (like sign language translation) risk failure and rejection if they do not align with the community's actual linguistic and cultural priorities.

## Notable Evidence

- Dina Avatar achieves zero-shot 3D human avatar reconstruction with motion-dependent cloth dynamics from a single image using a dynamic transformer. (`event_media_caption:50e8RyGcxwc:segment:00000, event_media_caption:50e8RyGcxwc:segment:00001, event_media_caption:50e8RyGcxwc:segment:00004`)
- Treating eye image anonymization as controlled resynthesis via diffusion models successfully suppresses identity while preserving 3D gaze pose for downstream tasks. (`event_media_caption:r6-asr-fallback:haY_YweRLaI:segment:00000`)
- ResiHMR explicitly models residual limb geometry for individuals with limb loss, improving reconstruction quality and supporting inclusive human modeling. (`01382, 01383`)
- Sign language recognition models have limited alignment with human perception of hand shapes and fail to distinguish phonological minimal pairs reliably, highlighting a disconnect with deaf community needs. (`event_media_caption:yt-organizer-channels-20260917-caption:mVAHEQn5Iuc:segment:00048, event_media_caption:yt-organizer-channels-20260917-caption:mVAHEQn5Iuc:segment:00049`)
- Half-Physics enables kinematic 3D humans to interact physically with environments, solving penetration issues while avoiding internal force artifacts. (`event_media_caption:yt-organizer-channels-20260917-caption:ofRYg0VtNG4:segment:00097, event_media_caption:yt-organizer-channels-20260917-caption:ofRYg0VtNG4:segment:00098`)
- CamFormer infers human actions from ego-centric camera trajectories without using pixel data, demonstrating activity recognition in dynamic environments. (`event_media_caption:yt-organizer-channels-20260917-caption:ofRYg0VtNG4:segment:00068, event_media_caption:yt-organizer-channels-20260917-caption:ofRYg0VtNG4:segment:00069`)
- Boost SLT improves long-sequence sign language translation by using a diffusion-based semantic enhancer to fix autoregressive decoding errors and improve temporal coherence. (`event_media_caption:-yCfePOw44I:segment:00000, event_media_caption:-yCfePOw44I:segment:00002, event_media_caption:-yCfePOw44I:segment:00007`)
