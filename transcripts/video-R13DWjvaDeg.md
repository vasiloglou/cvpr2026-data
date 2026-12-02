# IFCSR: Inference-Free Fidelity-Realism Control for One-Step Diffusion-based Real-World Image Super-Resolution

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37702

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, my name is Jongy Baek from Bluedot. We are going to introduce our new paper on diffusion-based ISR with fidelity-realism control.

Real-world ISR aims to restore high-resolution images from low-resolution inputs with unknown complex degradations. In recent years, diffusion-based approaches have attracted significant attention for achieving realistic ISR.

In general, the quality of super-resolved images is evaluated using fidelity, which measures similarity to the HR image, and realism, which reflects perceptual naturalness. Recently, control of diffusion-based methods, which enable users to adjust fidelity and realism according to user's preferences, have been introduced.

While they show effective controllability, they typically adjust fidelity and realism in the latent space, which requires iterative network inferences during control. Given that users conduct numerous adjustments to match their preferences, this inference-require control hampers their practicality.

Based on this motivation, we propose a new ISR method that does not require multiple inferences during control. Rather than the latent space, our key idea is to design an image-space controllable model so that it enables inference-free control once an initial inference is completed. We will discuss this in more detail on the next slide.

First of all, we define fidelity and realism-specific networks as F theta and F pi, which produce fidelity and realism-specific images from a low-quality image. Regarding the networks, we follow previous one-step diffusion-based architectures.

Then, we define our controllable model as an image-space linear combination of the two specialized images using a scalar parameter gamma. Intuitively, as the gamma is close to zero, our controllable model produces a high-fidelity image, and it generates a high-realism image as the gamma is close to one. It is worth noting that the image-space linear combination enables fidelity-realism control without any network inference if the two images exist.

Then, the next question is how to produce these specialized images. Let us show our training processes to produce the fidelity and realism-specific images. First, we introduce a two-stage training scheme, which trains the fidelity-specific network and then optimizes the realism-specific one. This scheme decouples the optimization objectives of fidelity and realism, allowing each network to focus exclusively on its respective goal.

Furthermore, by extending LPIPS loss, we propose a new feature-space loss specialized for either fidelity or realism. During each stage, the proposed loss guides the networks toward fidelity or realism, leading to a wider controllable spectrum. Due to time constraints, we'll skip some details and refer you to the paper for more information.

These images are our results, including the fidelity and realism-specific images. As the gamma increases, CLIP-IQA, which indicates realism, gradually increases. On the other hand, it is shown that PSNR, which indicates fidelity, gradually increases as the gamma decreases.

Let us show some comparisons with recent controllable diffusion-based methods. While offering a practical advantage of inference-free control, our method produces comparable quality to recent methods, including fidelity-realism spectrum and visual quality. Please refer to our paper for more comparisons.

This is a demo video demonstrating our fidelity-realism control. As you can see, the image changes instantly as the gamma is adjusted, thanks to our inference-free control.

Let us conclude our presentation. We propose a new diffusion-based ISR method enabling inference-free fidelity-realism control. We believe that our approach has a significant practical advantage in scenarios where users need repeated control to match their preferences. Thank you for listening. If you have some questions, please feel free to ask us in the poster session.
