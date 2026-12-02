# Obstruction Reasoning for Robotic Grasping

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39115

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Slide one: To day we present Unograph, a novel approach to obstruction reasoning for robotic grasping in cluttered environments. The first step in manipulation is the accurate identification of targets, either through free form language or set of mark. Modern VLM are become good at spatial reasoning and identification. Unfortunately, real world tend to be cluttered, and even easy cases can be problematic for VLM.
Additionally, in medium scenarios multiple objects need to be moved to access the object. In hard cases multiple objects should be removed to reach the target object. Based on this categories we created various method to train and evaluate this capability. We introduce Unobench. This is a large scale dataset featuring over one hundred thousand human annotated obstruction paths.
We use a target centric obstruction graph to map relationships between objects. Each scene is paired with natural language instructions and v q a style reasoning steps, providing a solid foundation for teaching vlms how to navigate clutter.
Our training follows a two stage process. The first stage is supervised fine tuning (SFT). Here, we warm up the VLM's reasoning capabilities by exposing it to three scenarios: no obstruction, single path obstructions, and complex multi path obstructions where multiple items must be cleared to reach the target.
In the second stage we employ reinforcement fine tuning (rft), in particular we reward the model when it correctly identifies the full set of obstructors leveraging intersection over union (iou) metric, creating a nearly continuous rewarding metric. We now present some quantitative results of OnographS.
In both synthetic and real world benchmarks, Unograst significantly outperforms state of the art baselines like Gemini Robotics and Quen two point five v l. On the hard split of UnoBench, Unograst maintains a much higher success rate, S_r f one, proving its superior ability to reason through deep layers of obstruction. Let's look now at a real world example. We validated Unograst on a u r five e platform using thirty scenarios and twenty five different objects.
In this case we ask the three different models to grasp the pliers on the bottom of the bin.
Unigrafts significantly outperformed these generalist models in difficult scenes, proving that it generalizes perfectly to the real world despite being trained only on synthetic data. In conclusion, we present UNOBench.
A data set with over a hundred k annotated paths and UNOGraphe, a model trained with a novel visually grounded reward system. This ensures precise and reliable robotic execution in complex cluttered environments.
