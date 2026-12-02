# MEMO: Human-like Crisp Edge Detection Using Masked Edge Prediction

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39065

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Cross-entropy edge detectors often predict thick bands. The proposed MEMO approach can produce human-like crisp edges natively without any post-processing. Predict the edge map as a masked completion process. Therefore, MEMO treats edge detection as a sequence of prediction tasks: starting from a fully masked edge, finalize high confidence pixels first and low confidence later. The thick-edge problem contains useful confidence structure. During inference, high-confidence pixels appear earlier inside a thick prediction band. LocMax is the strategy that preserves both accuracy and crispness. MEMO is visibly cleaner where dense structures matter. The qualitative examples show why the metrics improve. MEMO is strongest where dense scenes make thick predictions and post-processing especially fragile.
