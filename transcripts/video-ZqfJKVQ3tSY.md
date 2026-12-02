# Tokenization Allows Multimodal Large Language Models to Understand, Generate and Edit Architectural Floor Plans

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37878

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

In this video, we introduce our work. Tokenization allows multimodal large language models to understand, generate, and edit architectural floor plans.

Floor plan design is a key step in architectural design. Yet, existing generative methods are still limited. Most support only one-shot generation, imitate floor plans at the image level, and are often costly to deploy. They lack fine-grained room-level reasoning and interactive editing ability. Therefore, we need a model that can understand, generate, and edit floor plans through natural language interaction.

HouseMind addresses this problem by representing floor plans as spatial tokens rather than images. We tokenize the key elements, the building outline and individual room instances. Each room, such as a kitchen or bedroom, is encoded as a sequence of room tokens, while the external boundary is encoded as outline tokens. In this way, a continuous geometric layout is converted into a discrete token sequence. Then, floor plan understanding, generation, and editing can all be formulated as next token prediction, allowing multimodal large language models to reason over architectural layouts in a structured way.

The method consists of two major components. First, we use a VQ-VAE based tokenizer to discretize spatial layouts. The outline tokenizer captures the external boundary of the building, while the room tokenizer captures the geometry and location of each room.

Second, these spatial tokens are integrated into a multimodal large language model. The model is trained in three stages. In the first stage, we initialize the embeddings of the newly introduced spatial tokens. In the second stage, we conduct full parameter pre-training to align spatial tokens with language and structured layout information.

In the third stage, we perform instruction tuning so that the model can follow different types of user instructions. Through this training process, HouseMind learns to connect text descriptions, JSON style structured information, outline tokens, and room tokens within one unified framework.

After the three-stage training process, HouseMind learns to connect spatial tokens, text instructions, and floor plan layouts within one model. We then evaluated on three tasks: understanding, generation, and editing. For understanding, HouseMind can recognize room locations and adjacency relationships with high accuracy. For generation, it produces complete layouts from outlines and text descriptions. For editing, it follows natural language instructions while preserving the original layout structure. These results show that spatial tokenization enables one multimodal large language model to reason over floor plans at the room level, while supporting local deployment and real-time inference.

This slide shows a qualitative comparison with existing methods. Existing methods often generate visually plausible results, but they still make errors in room boundaries, shapes, and spatial relationships. HouseMind, instead, reasons over each room through spatial tokens. Therefore, it better preserves the input outline and produces layouts that are closer to the ground truth.

We also built an interactive HouseMind platform. First, users draw the building outline, change room types and properties, add connections to define topology relationships.

Click send to generate the floor plan, and then download the generated result.

Then, users change rooms and connections.

Enables global editing in generation mode.

Users upload the original floor plan image, switch to edit mode, input local editing requirements, enable local editing,

and synchronize the updated results back to the relationship bubble diagram.

To conclude, HouseMind enables multimodal large language models to reason over architectural layouts. Through spatial tokenization, it bridges continuous geometry with symbolic reasoning by representing building outlines and room instances as discrete tokens. Built on this representation, HouseMind provides a unified multimodal framework for floor plan understanding, generation, and editing. It also supports an interactive workflow with local deployment and real-time inference, making floor plan design more controllable and practical. Please visit our website, try the demo, or contact us through the QR codes. Thank you for watching.
