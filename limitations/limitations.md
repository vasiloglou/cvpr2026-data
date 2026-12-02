# Limitations

Release `cvpr2026-v1.0.0`. Each item comes from the conference's close record.

- **accepted_gap** (cvpr2026-caption-audio-gap): Some CVPR 2026 talks published no captions, and their audio could not be fetched from a public source. They were accepted as explicit coverage gaps: those talks have no transcript in this release, and they are counted in the talk statistics.
- **refused_support_label** (cvpr2026-refused-acquisition-label): The acquisition stages (discover, download, transcribe) ran under earlier run ids and were admitted by Stage 6, so the production run does not certify them; that support label was refused at close.
- **accepted_finding** (cvpr2026-vision-judge-findings): 17 slide-level findings from the vision judge were accepted without a fix, on decks 01 (1 slide), 02 (2), 03 (1), 04 (3), 06 (1), 07 (2), 08 (1), 09 (2), 10 (2) and 11 (2).
- **residual** (cvpr2026-artifact-metadata): Paper titles and authors pass their floors (main papers 99.76% titles, 99.58% authors), but the non-paper artifacts family has authors for only 8.97% of its records; that family is measured, not gated.
- **residual** (cvpr2026-post-close-stale-analysis): After close (2026-11-15), 66 recovered workshop papers were admitted to the corpus inventory by rerunning Stage 6 alone. The analysis, decks, narratives and podcasts were not rerun, so they do not use those papers; the paper catalog and statistics do include them.
