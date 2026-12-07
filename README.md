# cvpr2026-data

Public data release for `cvpr2026-v1.1.0`.

## Release Facts

- Bundle ID: `cvpr2026-v1.1.0`
- Source SHA: `8a7e2b3e9d7e`
- Licenses by family: CC-BY-4.0 (analysis_reports, reader_catalog); CC-BY-NC-ND-4.0 (transcripts); MIT (podcasts, presentation_control, presentation_manifest, presentation_markdown, presentation_payloads, presentation_pdfs, reader_text); as stated at the source (per item in each folder's index.jsonl) (redistributed_papers).
- Repository policy: read-only public data mirror.
- Live publication: operator-gated after dry-run receipts and staged public-tree safety checks pass.

## Public Identifiers

- Public repository: https://github.com/vasiloglou/cvpr2026-data
- Static site: https://cvpr2026-data.pages.dev
- CDN base URL: https://pub-0c8355dc0a634ac6985680523ed7f40f.r2.dev/conferences/cvpr2026
- Zenodo DOI: not published
- Zenodo record: not published
- Hugging Face dataset: https://huggingface.co/datasets/vasiloglou/cvpr2026-data

## Contents

- `RELEASE.json` and `CHECKSUMS.json` describe the exported bundle.
- The search index, chunk texts and embeddings are in the Hugging Face dataset, and the reading site is the static site, both above.
- `public_repo_manifest.json` lists staged files and checksums.
- `.github/workflows/public-url-liveness.yml` runs public URL checks in CI.
