# Specify the visual output

[NCA-AMAD](../../../README.md) / [Models and Model Types](../README.md) · Practice lesson · 10 min

**What must a reviewer see to verify a prediction?** Choose the output unit first. A category, a box, a pixel mask and a transcription support different checks.

[Lab 5.4](#lab-54-compose-a-search-pipeline)

## Core concepts

Classification gives a label. Detection locates instances. Segmentation marks regions and optical character recognition (OCR) extracts text. A vision-language model can relate an image to a question, but a description can omit a tiny digit.

Embeddings turn comparable inputs into vectors for candidate search. A reranker scores a smaller set against the specific request. A discriminative model can choose among alternatives, while a generative model can produce a description. A multimodal or omni model may handle several media types. Check the exact input and output formats it supports before relying on that label.

## Worked example

A conservator wants the area of peeling paint and the inventory code. Segment the damaged region and read the tag separately. A bounding box around a crescent shape includes intact paint and inflates area.

## Practice

A photo has three crates. A reviewer needs the position of each crate, each printed ID and the outline of each dent. Assign outputs and describe a pairing check.

**Answer key**

Detect crates, read IDs within their regions and segment dents per instance. Overlay each mask and its ID on the source image. An accurate list of codes in the wrong order would still misassign damage.

### Lab 5.4 Compose a search pipeline

**Your turn.** A reader asks which manual illustrates a photographed hinge. Assign candidate discovery, ordering and answer writing. Which output needs an evidence check?

**Lab answer 5.4**

Use a compatible multimodal embedding space for image and manual search, a reranker for relevance and a vision-language generator for the explanation. Check the cited figure and revision. A discriminative score ranks candidates without establishing every generated statement.

## References

- [NCA-AMAD: Vision, Retrieval, and Multimodal Model Roles](https://learningpathx.com/guide/NCA-AMAD/nca-amad-vision-retrieval-and-multimodal-model-roles.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__specify-the-visual-output) *Guide*
