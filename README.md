# LLM Wiki

A personal knowledge base for AI and Cloud learning, maintained by Claude Code.  
Based on Andrej Karpathy's LLM Wiki pattern — you curate sources, Claude builds the pages.

---

## What's Inside

### Source Summaries
| Topic | Description |
|---|---|
| RAG Practical Guide | 5-chapter walkthrough of building RAG systems end-to-end |
| Karpathy LLM Wiki Blueprint | The pattern this wiki is built on |

### Core Concepts
| Topic | Description |
|---|---|
| Large Language Models | How LLMs work — transformers, training, prompting |
| Retrieval-Augmented Generation | What RAG is, why it matters, how it fits with LLMs |
| Vector Embeddings | How text gets encoded as numbers for semantic search |
| Vector Databases | Tools like Qdrant, Weaviate, Pinecone, Chroma and when to use each |

### Implementation
| Topic | Description |
|---|---|
| RAG Pipeline | Building a RAG system step by step: ingest → embed → retrieve → generate |
| Text Splitting | Chunking strategies and how chunk size affects retrieval quality |

### Advanced Topics
| Topic | Description |
|---|---|
| Advanced RAG | Hierarchical retrieval, caching, lost-in-the-middle problem |
| RAG Evaluation | How to measure faithfulness, relevancy, and retrieval accuracy |
| Hybrid Retrieval | Combining keyword search (BM25) with semantic search |
| Query Rewriting | Expanding and rephrasing queries to improve retrieval |
| RAG Observability | Tracing pipelines with W&B, Phoenix, HoneyHive |

---

## How to Use This Wiki

### Reading pages

Open any `.md` file inside `wiki/` directly, or open the vault in **Obsidian** for a linked graph view.  
Start at `wiki/index.md` for the full table of contents.

### Adding a new source

1. Drop a PDF, `.txt`, or `.md` file into the `raw/` folder.
2. Open Claude Code in this folder.
3. Tell Claude: **"Ingest `raw/your-file.pdf`"**
4. Claude will discuss key takeaways with you, then create or update wiki pages automatically.

### Asking a question

Just ask Claude Code a question in plain English:

> "What is the difference between dense and sparse retrieval?"  
> "How do I evaluate a RAG pipeline?"  
> "Summarize what we know about chunking strategies."

Claude reads the wiki and answers from it. If the answer is not in the wiki yet, it will say so and offer to add it.

### Auditing the wiki

Ask Claude to **lint** the wiki at any time:

> "Lint the wiki"

It will check for orphan pages, missing links, outdated claims, and pages that don't follow the standard format.

---

## Folder Structure

```
raw/          Source documents you add (never edited)
wiki/         Knowledge pages built and maintained by Claude
templates/    Page templates for consistent formatting
```

---

## Page Format

Every wiki page follows the same structure so pages are easy to scan:

```
# Title
Summary — one or two sentences
Sources — which raw files this draws from
Last updated — date

Main content with headings and short paragraphs.
Links to related pages using [[wiki-links]].

## Related pages
- [[concept-a]]
- [[concept-b]]
```
