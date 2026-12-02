# Generalizable Video Quality Assessment via Weak-to-Strong Learning

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39780

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. Today, I will present our work, Generalizable Video Quality Assessment via Weak-to-Strong Learning.

Video quality assessment aims to predict how humans perceive video quality. However, the generalizable ability of current VQA models strongly depends on the diversity and scale of training data. In practice, collecting human quality annotations is expensive, time-consuming, and difficult to scale. This leads to our key question: Can we train stronger VQA models without relying on large-scale human-annotated datasets?

To answer this, we introduce weak-to-strong learning into VQA, hoping that a strong student model can learn from weaker supervision and generalize beyond its teacher. Weak-to-strong generalization means that a stronger student with higher learning capacity or powerful pre-trained knowledge can learn effectively from the supervision of a weaker model and further generalize to harder examples beyond the teacher's reach. This provides a promising direction for scalable VQA training.

Next, I will introduce our method. Our framework mainly investigates into two questions. First, whether weak-to-strong generalization really exists in video quality assessment. And second, how to further improve this process for practical VQA applications.

There shows the overall model structure.

Our first question is whether weak-to-strong generalization can effectively apply to video quality assessment. This is non-trivial because VQA is related to subjectively human perception rather than deterministic semantic recognition. Therefore, we first conduct empirical validation to see whether a strong student can benefit from weak teachers.

The results show a clear weak-to-strong effect. On in-domain benchmarks, the student achieves performance comparable to its weak teachers. More importantly, on out-of-distribution benchmarks, the student substantially outperforms the teachers, showing stronger generalizable ability.

After validating the weak-to-strong effect, the next question is how to further enhance the framework. For real-world VQA applications, the model needs to handle diverse distortions, unseen content, and complex quality degradations. Therefore, we propose two key improvements.

The first step is to unify diverse supervision signals. We use both homogeneous teachers, such as existing VQA models, and heterogeneous teachers, such as synthetic distortion simulators. Instead of learning absolute quality scores, we reformulate quality predictions as a ranking problem, which makes supervision more flexible and robust.

The second step is iterative weak-to-strong training. We introduce a difficult-sample selection strategy to focus more on challenging cases during iterative refinement. We also optimize the loss function so that the model can better learn from ranking supervision and progressively improve its quality prediction ability.

Once a student model is trained, it can be promoted as a new teacher for the next training cycle. This creates an iterative learning process where each round produces a stronger teacher and a stronger student. In this way, the framework gradually focuses on difficult samples and improves generalization.

Now, let us look at the results. Our approach consistently outperforms the teacher models across 10 benchmarks. The improvement is especially significant on challenging out-of-distribution benchmarks, which confirms the strong generalization ability of our method. These results suggest that weak-to-strong learning can serve as a scalable alternative to traditional annotation-dependent VQA training. Instead of requiring large-scale human labels, the model can learn from weak supervision signals and still achieve strong performance. This is particularly valuable for real-world VQA where new distortions and domains consistently appear.

To summarize, our work makes three main contributions.

Thank you for your attention.
