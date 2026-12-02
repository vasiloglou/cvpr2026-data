# Poster Session 5 & Exhibit Hall [11:45-1:45]

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36613

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

The goal is to recover 3D trajectories of white matter pathways in the brain. The input is diffusion MRI. Per voxel, an estimated fibre orientation function, or fODF, is a function on the sphere encoding which directions fibres are pointing. The output is a tractogram, which is 10 to the power of 5 to 10 to the power of 6 streamlines, each a 3D curve tracing one estimated fibre pathway.

The architecture overview shows that A and E sub c encode dMRI to a single conditioning tensor z. B, the transformer samples streamlines from noise, guided by z. C is inference.

The training setup uses 1,042 HCP subjects with a 75, 10, 15 split. The targets are streamlines filtered by PyAFQ, then filtered again at 24-bundle atlas. Augmentation includes rotations of plus or minus 15, 30, and 45 degrees. The best configuration is 8 layers, 256 dimension, and diffusion objective with 10 DDIM steps. A caveat is that the model learns the PyAFQ-filtered distribution, not biological truth.

Things we flag: No biological ground truth. Training labels are themselves the output of an imperfect tractography pipeline, PyAFQ. High precision is partly constructed. Training on a filtered 24-bundle subset caps recall against the 51-bundle BundleSeg atlas. Synthetic degradation. Noise and downsampling are simulated; real low-field clinical scans have different artefact structure. Uncertainty unexploited. The probabilistic formulation supports multiple samples per streamline, but it is not yet used.
