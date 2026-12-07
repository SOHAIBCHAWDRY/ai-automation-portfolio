# RAG Knowledge Assistant

Independent demo template. Two workflows: ingestion and retrieval. Uses overlapping text chunks, OpenAI embeddings, Qdrant vector search, grounded generation and citation ID validation.

## Workflow files
- [rag-document-ingestion-and-indexing.json](rag-document-ingestion-and-indexing.json)
- [rag-knowledge-retrieval-and-answering.json](rag-knowledge-retrieval-and-answering.json)

## Architecture
Ingest: authenticated webhook → chunk text → batch embeddings → deterministic point IDs → Qdrant upsert.
Query: authenticated webhook → embed question → top-5 cosine similarity search → evidence-conditioned answer → citation validation → JSON response.

## Setup
1. Create a Qdrant collection `knowledge` with vector size 1536 and Cosine distance (`PUT /collections/knowledge` with `{"vectors":{"size":1536,"distance":"Cosine"}}`).
2. Import both JSON files into n8n. Replace the Qdrant host. Attach header credentials to webhooks, OpenAI HTTP nodes (Authorization: Bearer KEY), and Qdrant HTTP nodes (api-key: KEY).
3. POST sample-ingest.json, then sample-query.json to their respective test webhooks using your secret header.
4. Check that the result cites Demo policy. Ask an unrelated question and verify abstention.

## Limitations
Text input only; PDF extraction is not implemented. Single shared collection, not tenant-isolated. Re-ingestion overwrites matching chunk IDs but does not delete stale trailing chunks; delete old document points before replacing shorter content. Citation IDs are validated, not semantic entailment. Similarity threshold requires calibration. No live API or n8n execution performed. Add rate limits, access controls and monitoring before deployment.

References: https://api.qdrant.tech/api-reference/search/query-points/ and https://api.qdrant.tech/api-reference/points/upsert-points
