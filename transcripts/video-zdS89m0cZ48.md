# BridgeEQA: Virtual Embodied Agents for Real Bridge Inspections

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37239

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

SALE presents Bridge EQA. Inspired by the challenges of infrastructure inspections, we propose Inspection Embodied Question Answering, or Inspection EQA, as a compelling problem class for advancing episodic memory EQA. It demands multi-scale reasoning and long-range spatial understanding. Questions like, what is the condition of the arch?
And which abutment has the lowest condition rating? And also, what is the overall condition of the bridge? Inspection EQA offers professional inspection reports as grounding, standardized evaluation, and egocentric imagery. To address this problem class, we introduce Bridge EQA.
A benchmark of 2,200 open vocabulary question-answer pairs grounded in professional inspection reports across 200 real-world bridge scenes. We propose embodied memory visual reasoning, or EMVR, as an effective method for bridge EQA. The agent will explore the environment and collect visual evidence across the scene into the dynamic memory stack. We initialize the dynamic memory stack with the system prompt and scene graph.
The agent will decide to either move to an image node and collect evidence, or compare between two or more images, or perform self-questioning to extract specific details. And finally, it may generate an answer with cited image references and a condition rating. EMVR shows strong performance over baselines.
We further propose a new EqA metric, image citation relevance, a novel metric that evaluates the ability of a model to cite relevant images. For example, given a question and answer that addresses the condition of the asphalt, image citations that include asphalt will have a higher image citation relevance than image citations with less asphalt.
