# Gastric-X: A Multimodal Multi-Phase Benchmark Dataset for Advancing Vision-Language Models in Gastric Cancer Analysis

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38379

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

This is Gastri-X. Our CVPR work by Sheng Lu and Yuanzheng Li from Ruijin Hospital, Hao Chen from University of Cambridge, Ruinian from Nanjing First Hospital, Juyan Ba from Shenzhen University, and Yu Zhang from Shanghai Jiao Tong University. The full title, Gastri-X: A Multimodal Multi-Phase Benchmark Dataset for Advancing Vision-Language Models in Gastric Cancer Analysis.

Gastric cancer causes over 769,000 deaths each year in real clinics. Diagnosis isn't based on a single test. Doctors integrate CT, endoscopy, lab results, and reports. But existing VLM benchmarks focus mainly onto the image-text tasks. Clinically aligned multimodal reasoning remains underexplored. That's why we built Gastri-X. We wanted a dataset that truly reflects how clinicians think and work.

We provide over 1,700 patient-level gastric cancer cases that includes 7,100 multi-phase CT scans, over 83,000 slices, plus endoscopy, EHR, lab data, and reports. We also deliver 21,000 expert annotations and nearly 27,000 VQA pairs. It's a rich, clinically grounded resource. Every annotation follows real-world radiology protocols.

Our dataset covers four CT phases: non-contrast, arterial, venous, and equilibrium. We also include high-res endoscopic images, 11 biochemical indicators, five tumor markers, and full structured and unstructured clinical records. This diversity mirrors real-world diagnostic workflows. No other benchmark offers this combination.

How does Gastri-X compare to others? PathVQA and SLAKE lack 3D and multi-phase data. MIMIC-CXR has no labs or endoscopies. MedVLCt69K omits endoscopic and biochemical evidence. Gastri-X unifies imaging, reports, tables, and VQA. The first benchmark of its kind for gastric cancer, it fills a critical gap in medical VLM research.

We adapted both general and medical VLMs to our data for 2D models like LLaVA and BLIP-2. We replace the vision encoder with a 3D Swin Transformer to handle CT volumes for medical models. We add bounding box priors and convert abnormal lab values into short text cues. Our adapted X-to-VLM-Med becomes the strongest baseline. These adaptations are lightweight but effective.

We define five core tasks: visual question answering, report generation, cross-modal retrieval, disease stage classification, and lesion detection. These tasks simulate the full clinical workflow, from understanding images and answering questions to localizing tumors and generating diagnostic summaries. They test true multimodal reasoning.

To be clear, VQA, report generation, retrieval, staging, and localization, that's what we benchmark. Each task challenges the model's ability to reason across imaging, text, and structured data. Exactly what clinicians do every day. This is not just classification. It's real clinical cognition.

Multimodal fusion consistently improves performance. The best results come from the full setup: image plus table plus bounding box. X-squared-Volm achieves the strongest overall metrics. VQAAUC improves from 85.3% to 91.5%. Report generation reaches a BERT score of 82.0. These gains show that structured lab data and spatial priors matter. There's still room to improve, but the trend is clear.

Thank you for watching. Gastri-X is publicly available on Hugging Face. We hope it helps drive the next generation of clinically aware vision-language models. We look forward to your feedback. Feel free to explore the dataset and build on our work.
