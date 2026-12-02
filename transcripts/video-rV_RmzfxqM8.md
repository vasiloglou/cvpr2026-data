# PLACID: Identity-Preserving Multi-Object Compositing via Video Diffusion with Synthetic Trajectories

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39480

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

We introduce Placid, a method that achieves multi-object compositing with identity preservation by combining a video diffusion model with training data including synthetic trajectories. The model can receive reference images of different objects, a background image or color, and a textual description of the desired output, and returns.
a composite image including all objects with preserved identities and any necessary reposing or transformation. Therefore, we require our model to preserve the fine-grained identity of all objects and the precise background and colors while offering control over the layout and design elements of the final image.
Moreover, we expect the model to produce complete and appealing displays that showcase all objects. Current state-of-the-art models, like Nanoganana, offer for this task with a slight color changes or identity mismatches.
What we propose is a model based on an image-to-video architecture with text control trained with object synthetic trajectories. By enforcing the objects to move from an initial random position in the first frame to their desired layout in the final frame in a temporal and spatially coherent way, our model offers more consistent identity preservation.
with any necessary reposing or additional effect. The backbone of Placid is an image-to-video model conditioned on visual and textual inputs via two separate cross attentions. The use of special tokens relating to objects and background facilitates merging the information from both modalities.
The data used to train our model is obtained by generating videos with synthetic object trajectories. We obtain training data from four complementary sources. For more information, please consult the complete paper. Quantitative comparison the state of the art models shows our model obtains less omitted objects.
and improved photorealistic background preservation and fine -grained color alignment while maintaining comparable texture image alignment. These findings are backed up by visual comparison and also by user studies on identity preservation and overall preference.
between our model and state-of-the-art models. Although PLASET is designed and optimized for multi-object compositing, we observe several emerging capabilities such as subject-guided image generation, virtual try-on, editing, or video generation.
For more details please visit our project page or the complete paper on archive. Thank you.
