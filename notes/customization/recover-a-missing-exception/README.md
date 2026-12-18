# Recover a missing exception

[NCA-AMAD](../../../README.md) / [Model Customization and Fine-Tuning Concepts](../README.md) · Practice lesson · 10 min

**Why does the answer quote a rule but omit its exception?** Follow the evidence through extraction, chunking, indexing, retrieval and final context selection. Repair the first stage that loses it.

[Lab 4.8](#lab-48-preserve-an-exact-identifier)

## Core concepts

Store revision and access metadata with each chunk. Embeddings support semantic matches, lexical search helps preserve exact identifiers and a reranker can reorder candidates. A reranker cannot recover material absent from its candidate set.

Retrieval-augmented generation (RAG) has two paths. At ingestion, extract content, split it into meaningful units, embed them and publish a searchable index. At query time, find eligible candidates and assemble the context. Hybrid search combines exact and semantic signals. For a figure, keep its caption, location and image together so a text match can lead back to the correct visual evidence.

## Worked example

Rule R8 permits loans. Its footnote excludes glass. The parser captures the table but drops the footnote before embedding. More candidates will still omit the exception. Re-extract the footnote and link it to the row before reindexing.

## Practice

A page and its exception both exist in the index. Raw search ranks the exception fourth. Only three candidates reach reranking. The prompt gets two. Name the earliest observed loss and a controlled repair.

**Answer key**

The exception is cut before reranking. Test a wider candidate set or group linked clauses. Check that both reach the prompt, then score glass and ordinary loans separately. Increasing output length cannot restore missing input.

### Lab 4.8 Preserve an exact identifier

**Your turn.** A query mentions fault Q7, a function name and a diagram. Dense retrieval returns similar faults. Design the candidate set and a check.

**Lab answer 4.8**

Fuse lexical matches for Q7 and the symbol with semantic matches. Preserve code scope and link the diagram crop to its caption and revision. Rerank authorized candidates and verify that the returned image is the Q7 panel.

## References

- [NCA-AMAD: RAG Ingestion, Chunking, and Index Readiness](https://learningpathx.com/guide/NCA-AMAD/nca-amad-rag-ingestion-chunking-and-index-readiness.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__recover-a-missing-exception) *Guide*
- [NCA-AMAD: Semantic and Hybrid Retrieval with Optional Reranking](https://learningpathx.com/guide/NCA-AMAD/nca-amad-semantic-and-hybrid-retrieval-with-optional-reranking.html?utm_source=github&utm_medium=referral&utm_campaign=nca-amad_study_pack&utm_content=lesson_reference__recover-a-missing-exception) *Guide*
