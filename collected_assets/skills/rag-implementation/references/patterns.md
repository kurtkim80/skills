# RAG Implementation Patterns

> **Note:** Verify the exact package versions installed in your target project (`langchain`, `langchain-community`, `langchain-text-splitters`, `pinecone`, `weaviate-client`, etc.) before running these snippets.

## 1. Modular Ingestion & LCEL Chain (LangChain v0.3+)

```python
from langchain_community.document_loaders import DirectoryLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_chroma import Chroma
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnablePassthrough
from langchain_core.output_parsers import StrOutputParser

# 1. Load documents
loader = DirectoryLoader("./docs", glob="**/*.md")
documents = loader.load()

# 2. Split into chunks with overlap
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=150,
    separators=["\n\n", "\n", " ", ""],
)
chunks = text_splitter.split_documents(documents)

# 3. Embed and index (verify current embedding model ID for your provider)
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
vectorstore = Chroma.from_documents(chunks, embeddings, persist_directory="./chroma_db")
retriever = vectorstore.as_retriever(search_kwargs={"k": 5})

# 4. Grounded LCEL pipeline
prompt = ChatPromptTemplate.from_template(
    """Answer the question using only the context below.
If the context is insufficient, state that you do not have enough information.
Cite sources using [source].

Context:
{context}

Question: {question}"""
)

def format_docs(docs):
    return "\n\n".join(
        f"[{d.metadata.get('source', 'unknown')}] {d.page_content}" for d in docs
    )

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)
chain = (
    {"context": retriever | format_docs, "question": RunnablePassthrough()}
    | prompt
    | llm
    | StrOutputParser()
)
```

## 2. Advanced Retrieval Patterns

### Hybrid Search (BM25 + Dense Vector)

```python
from langchain_community.retrievers import BM25Retriever
from langchain.retrievers import EnsembleRetriever

bm25_retriever = BM25Retriever.from_documents(chunks)
bm25_retriever.k = 5

embedding_retriever = vectorstore.as_retriever(search_kwargs={"k": 5})

ensemble_retriever = EnsembleRetriever(
    retrievers=[bm25_retriever, embedding_retriever],
    weights=[0.3, 0.7],
)
```

### Multi-Query & Parent-Document Retrieval

```python
from langchain.retrievers.multi_query import MultiQueryRetriever
from langchain.retrievers import ParentDocumentRetriever
from langchain.storage import InMemoryStore

# Multi-query expansion
multi_query = MultiQueryRetriever.from_llm(
    retriever=vectorstore.as_retriever(search_kwargs={"k": 4}),
    llm=llm,
)
docs = multi_query.invoke("What are the deployment requirements?")

# Parent-document retrieval: small child chunks for search, larger parent chunks for context
store = InMemoryStore()
parent_retriever = ParentDocumentRetriever(
    vectorstore=vectorstore,
    docstore=store,
    child_splitter=RecursiveCharacterTextSplitter(chunk_size=400),
    parent_splitter=RecursiveCharacterTextSplitter(chunk_size=2000),
)
```

## 3. Chunking Strategies

```python
from langchain_text_splitters import MarkdownHeaderTextSplitter, TokenTextSplitter

# Structure-aware Markdown splitting
md_splitter = MarkdownHeaderTextSplitter(
    headers_to_split_on=[("#", "h1"), ("##", "h2"), ("###", "h3")]
)

# Token-budgeted splitting
token_splitter = TokenTextSplitter(chunk_size=512, chunk_overlap=50)
```

## 4. Vector Store Client Patterns

### Pinecone (v3+ SDK)

```python
from pinecone import Pinecone
from langchain_pinecone import PineconeVectorStore

pc = Pinecone(api_key="your-api-key")
index = pc.Index("your-index-name")
vectorstore = PineconeVectorStore(index=index, embedding=embeddings)
```

### Weaviate (v4+ Client)

```python
import weaviate
from langchain_weaviate.vectorstores import WeaviateVectorStore

with weaviate.connect_to_local() as client:
    vectorstore = WeaviateVectorStore(
        client=client,
        index_name="Document",
        text_key="content",
        embedding=embeddings,
    )
```

## 5. Filtering, MMR & Cross-Encoder Reranking

```python
from sentence_transformers import CrossEncoder

# Metadata-filtered search (enforce tenant/ACL filters here)
filtered_docs = vectorstore.similarity_search(
    "query",
    k=5,
    filter={"category": "technical", "tenant_id": "acme"},
)

# Diversity-aware MMR search
diverse_docs = vectorstore.max_marginal_relevance_search(
    "query",
    k=5,
    fetch_k=20,
    lambda_mult=0.5,
)

# Cross-encoder reranking
reranker = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")
candidates = vectorstore.similarity_search("query", k=20)
pairs = [["query", doc.page_content] for doc in candidates]
scores = reranker.predict(pairs)
reranked = [
    doc for doc, _ in sorted(zip(candidates, scores), key=lambda x: x[1], reverse=True)[:5]
]
```

## 6. Evaluation Harness Skeleton

```python
def evaluate_rag(retriever, generator, test_cases):
    results = []
    for case in test_cases:
        retrieved_docs = retriever.invoke(case["question"])
        retrieved_ids = {d.metadata.get("doc_id") for d in retrieved_docs}
        expected_ids = set(case["expected_doc_ids"])

        recall_at_k = (
            len(retrieved_ids & expected_ids) / len(expected_ids)
            if expected_ids
            else 1.0
        )
        answer = generator.invoke(case["question"])
        results.append(
            {
                "question": case["question"],
                "recall_at_k": recall_at_k,
                "answer": answer,
                "sources": list(retrieved_ids),
            }
        )
    return results
```
