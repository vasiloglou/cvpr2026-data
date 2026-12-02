# Frequency-domain Manipulation for Face Obfuscation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39266

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Face obfuscation aims to conceal human recognizable identity while leaving the traces useful for machine analysis. Existing methods often preserve structural cues exploited by reconstruction attacks, since they rely on spatial domain manipulation.
Thus we propose a frequency domain manipulation framework for face obfuscation that ensures human indiscernibility, machine discernibility, and robustness against reconstruction attacks. FREM first applies the discrete cosine transformation in a block wise manner and groups the frequency components into four sub bands.
Each sub band is manipulated using three distinct modules. In neutralization module the ll components are substituted by coefficients of average facial image. Then the learnable parameters are added yielding the neutralized coefficients.
In the perturbation module l h and h l components are multiplicatively scaled with the learnable parameters. In the suppression module the h h components are replaced with the learnable parameters to enhance the robustness against reconstruction attacks.
Finally, FREM iteratively refines the learnable parameters using back propagation refinement scheme by minimizing the objective function.
