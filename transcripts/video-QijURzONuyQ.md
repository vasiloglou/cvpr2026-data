# HG-Lane: High-Fidelity Generation of Lane Scenes under Adverse Weather and Lighting Conditions without Re-annotation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37626

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone. I'm Zhao Da Chao from Shanghai Jiao Tong University. Today, I'm very excited to present our recent work, Healthy Lane, a framework for high fidelity generation of lane scenes under adverse weather and lighting conditions without re-annotation. This is joint work with my collaborators, Chen Qiu Pu, He Feng, Ning Xing, and Li Qian Kun. I will first introduce the motivation, then the method and experimental result, and finally discuss future work.

Let's begin with why we need this. As we all know, existing lane detection datasets like CULane and TuSimple are heavily dominated by daytime and clean weather scenes. Because of this long-tail distribution, current lane detection models suffer severe performance degradation when deployed in challenging conditions like snow, rain, fog, night, or dusk.

So, why not just collect more bad weather data? The reality is, collecting and re-annotating lane datasets under adverse weather is extremely expensive and difficult to scale. You might think about using generative models to synthesize this data. However, existing generative methods often failed to preserve the strict geometry of the lane, or they require additional retraining and annotation, which defeats the purpose.

We made four main contributions. First, we propose HG-Lane, a framework for generating adverse condition lane scenes without re-annotation while preserving lane semantic. Second, we introduce a dual-stage generation pipeline, combining ControlNet and InstructPix2Pix for structure-preserving weather translation. Third, we build a benchmark containing 30,000 images across six weather and lighting conditions. Finally, extensive experiments show our method significantly improves detection accuracy, taking the state-of-the-art CLRNet as an example, our method increasing the overall mF1 by 20.87%, with massive gains in all sub-categories.

Moving on to the method, the core of the Healthy Lane is a semantic-aware pre-processing and dual-stage generation. First, our pre-processing pipeline carefully extracts the lane geometry from clean weather images. We then feed the structural information into the first generation stage. Here, we use ControlNet conditional on Canny edge. This ensures that the fundamental layout and the precise geometry of the lane are strictly preserved, regardless of the weather we are about to inject.

In the second stage, we apply InstructPix2Pix guidance. This allows us to realistically alter the scene's weather and lighting based on the text prompts, like changing it to night. This two-steps approach decrops structure for style, ensuring high fidelity without needing new labels.

Now, let's look at our result. Here is a comparison of the CLRNet result using our Healthy Lane generative data. It can be seen that after the enhancement, there has been a significant improvement under all conditions. The green lines are the predicted value and the blue lines are the ground truths. As you can see, the prediction aligns almost perfectly with the ground truths.

Importantly, the improvement isn't limited to the just one model. We test Healthy Lane across various baseline, and it's constantly boost performance across the board.

Our ablation study further validates our design, showing that both the dual-stage generation and the semantic-aware pre-processing are essentials for achieving the best results.

We also conduct a rigorous quality analyze of the generative image, conforming that our method produce highly realistic scenes with minimal artifacts.

Furthermore, we evaluate our method on real-world datasets and compare it against the traditional suppression module, like dehazing or deraining network. The experiments show that our offline framework does not require additional real-time inference time and can achieve better performance.

Finally, future work, we recognize that while Healthy Lane is designed to preserve lane annotations during generation, this approach might inevitably introduce some local bias. In the future, we will explore strategies to mitigate the effect while maintaining label consistency.

Thank you for your attention. If you are interesting in our work, the code and the datasets are available at this link.
