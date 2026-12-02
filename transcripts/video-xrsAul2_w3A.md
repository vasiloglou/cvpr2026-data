# See, Think, Act: Teaching Multimodal Agents to Effectively Interact with GUI by Identifying Toggles

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38643

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, I am Song from Shanghai Jiao Tong University, and it is my honor to present our work in CTPR this year. The title of our work is See, Think, Act: Teaching Multimodal Agents to Effectively Interact with GUI by Identifying Toggles.

GUI interaction isn't just about executing commands. It's fundamentally about state management. While we humans naturally check the toggle state before we act, existing multimodal agents often act on mechanical memory. They see a keyword like alarm and immediately click, completely ignoring the current visual state. This creates a critical GUI interaction bottleneck. We found two typical toggling errors for GUI agents. First, omitted toggling or false negative toggling, where the agent fails to act when it should. And second, excessive toggling or false positive toggling, where the agent toggles a switch that is already in the correct state.

To investigate toggling reliability, we build a state control benchmark through an autonomous three-step pipeline, where to parsing, toggle identification, and state functionality annotation. We create a high-quality benchmark of over 81,000 toggling samples.

Then, we evaluate existing multimodal agents on the state control benchmark. The results show severe shortcomings. Even GPT-4 achieves under 50% in toggling accuracy. Notably, all agents act with a strong toggling bias towards false positive, that is, a tendency to click regardless of the current state. Also, we examine prompt engineering to focus on toggle state during reasoning, but the results show that this offer no fundamental help.

To enhance interaction reliability, we propose state-aware reasoning or STaR. STaR mimics the human cognitive process by breaking down the see, think, act loop into three steps. First, perceive the current state from a screenshot. Second, analyze the desired state from the instruction. Third, decide to act based on the comparison of the current and desired states. This reasoning is integrated into agents while preserving the general GUI agentic reasoning capabilities.

We conduct extensive experiments to evaluate STaR. The performance improvements are substantial. On our state control benchmark, STaR improves toggling accuracy by over 30% and significantly reduces false positives. Furthermore, evaluations on general GUI agentic benchmarks demonstrate that STaR improves or preserves general agentic performance.

In conclusion, reliable GUI interaction requires agents to see the current state and think about the goal before they act. In this paper, our contributions are threefold. We construct a normal state control benchmark, revealing the unreliability of existing agents. And to address this, we propose STaR, a state-aware reasoning method. Finally, we demonstrate that STaR significantly improves toggling accuracy by over 30% while preserving general performance. Thank you for your time and attention. Please feel free to scan the QR codes on the screen to access our paper, code, and benchmark.

Thank you for your listening.
