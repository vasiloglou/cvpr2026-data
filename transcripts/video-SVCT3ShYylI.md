# DyaDiT: A Multi-Modal Diffusion Transformer for Socially Favorable Dyadic Gesture Generation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37180

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Generating realistic conversational gestures is key to making digital humans feel natural and socially engaging. In this work, we present DyaDiT, a multi-modal diffusion transformer that takes dyadic audio signals and, optionally, the partner's gesture as input to generate contextually appropriate and socially favorable gestures.

DyaDiT conditions on multiple input modalities, including audio, partner motion, relationship type, and personality scores. It incorporates an audio orthogonalization cross-attention, ORCA, module to derive cleaner and more disentangled audio features and leverages a learnable motion dictionary to guide style-aware gesture generation.

In particular, ORCA reduces ambiguity between the two audio streams, allowing DyaDiT to generate realistic motion even when one speaker interrupts or overlaps with the other.

DyaDiT controls gesture style through relationship and personality score tokens. Here, we show several examples of how these conditioning signals influence the generated gestures.

We also conducted an AB preference study with 16 participants to evaluate human motion in dyadic conversation settings. Participants preferred our generated gestures, citing their more natural and socially aware conversational behavior.

For more technical and evaluation details, please refer to our paper. Thank you for watching.
