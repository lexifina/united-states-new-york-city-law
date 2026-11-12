# Reproduction and verification

This append-only history records source-native text and source dates. The input digest is 310e0d087477fb58cf4424229c62e930107afd6a4807567f5680df66a4fd5dde. Each version records its source URL and source-byte SHA-256 in data/versions.json. Law text normalization changes whitespace only; no wording or OCR is corrected by a model.

Two source parses were compared for deterministic bytes, and the resulting words were compared against fresh extraction from the unchanged source. These source checks establish text fidelity; comparisons between corpus data and git establish storage fidelity, not independent source fidelity. The per-file dates, hashes and writing commits are listed in data/provisions.tsv.

The canonical shared reader and schema tools are included unchanged except removal of their marked private passages. The own-builder appends each checked batch instead of invoking the older full builder's target-replacement operation. No published history is rewritten. Full-build --compare was not used because the job permits one scratch clone and the older builder replaces its target.

GPT-6 wrote extraction and build code, selected metadata and checked sources. It supplied no legal wording, amendment credit guesses or corrected OCR.
