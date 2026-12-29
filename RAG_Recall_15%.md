# RECALL is 85%, but Users Still Report Incorrect Answers

## Question

Your production RAG system uses:
- **Embedding:** OpenAI `text-embedding-3-large` (3072 dimensions)
- **Vector DB:** Pinecone
- **LLM:** GPT-4.1
- **Retrieval Recall:** 85%

Users still report incorrect answers. How would you improve the system without changing the LLM?

## 1. Problem Analysis

**Recall = 85% means:**
- **15%:** Relevant information is missed or irrelevant chunks are retrieved.
- **85%:** Relevant chunks are retrieved, but answers may still be incorrect due to incomplete context, poor ranking, or hallucinations.

<mark>**Key Point:** Recall measures retrieval coverage, not answer correctness.</mark>

We need to improve:
- **Retrieval Quality:** Reduce irrelevant chunks and improve relevant information retrieval.
- **Answer Accuracy:** Ensure retrieved context is correctly used by the LLM.

## 2. Improve Retrieval

1. **Structure-aware chunking:** Split documents using headings, paragraphs and semantic boundaries.
2. **Metadata filtering:** Filter by date, category, document type and permissions.
3. **Hybrid search:** Combine Dense Search (semantic) + BM25 (keyword-based).
4. **Re-ranking:** Retrieve Top 50–100 → Cross-Encoder Reranking → Select Top 5–8.
5. **MMR:** Remove duplicate chunks and improve context diversity.
6. **Query Rewriting:** Rewrite or expand user queries to improve retrieval, especially for ambiguous queries.

<mark>**Most Important:** Hybrid Search + Re-ranking.</mark>

## 3. Improve Answer Accuracy

1. **Grounding prompts:** Answer strictly using retrieved context.
2. **Citation enforcement:** Provide sources for factual claims.
3. **Abstention:** Respond "Insufficient information" instead of guessing.
4. **Claim verification:** Validate generated claims against retrieved chunks.

<mark>**Most Important:** Prevent hallucinations through grounding and claim verification.</mark>

## 4. Evaluation Metrics

**Retrieval Metrics:**
- Recall@K, Precision@K, MRR, NDCG@K

**Context Metrics:**
- Context Precision, Context Recall

**Generation Metrics:**
- Faithfulness, Answer Relevancy, Answer Correctness

**Evaluation Tools:** RAGAS, DeepEval, TruLens.
