# GPT Researcher - Synthetic Biology Optimization Handoff

## What was done

### Benchmarked the pipeline
We ran the default GPT Researcher pipeline with the query "What are the latest developments in quantum computing in 2026?" and profiled the execution timeline:

| Phase | Duration | % of total |
|-------|----------|------------|
| Agent selection | ~1s | 2% |
| Query planning (STRATEGIC_LLM / o4-mini) | ~7s | 16% |
| Tavily web search (4 queries parallel) | ~1s | 2% |
| Web scraping (18 URLs, 4 batches parallel) | ~4s | 9% |
| Context compression (4 parallel LLM calls) | ~3s | 7% |
| **Report writing (SMART_LLM)** | **~29s** | **64%** |
| **Total** | **~45s** | |

### Optimized report writing latency
Tested multiple models for the report writing phase (SMART_LLM):

| Model | Report writing time | Total time | Quality |
|-------|-------------------|------------|---------|
| gpt-4.1 (default) | 29s | 45s | Best |
| gpt-4o-mini | 65s (worse!) | 79s | Good but verbose/slow |
| gpt-4.1-mini | 28s | 47s | Good |
| **gpt-4.1-nano** | **16s** | **32s** | Acceptable |

**Result: gpt-4.1-nano cut total time from 45s to 32s (29% improvement).**

### Current .env configuration
```
OPENAI_API_KEY=<set>
TAVILY_API_KEY=<set>
SMART_LLM=openai:gpt-4.1-nano
TOTAL_WORDS=600
SMART_TOKEN_LIMIT=2000
```

## What to do next: Local vector DB for synthetic biology papers

### Goal
Replace the web search + scrape pipeline (~16s) with a local vector DB lookup (<1s), bringing total query time down to ~17s or less. The domain is constrained to synthetic biology, and the user has a remote server with research papers.

### Step 1: Pull the papers from the remote server
- The user will sign in to their remote server and copy/download the synthetic biology papers into this project (e.g. into a `docs/` or `papers/` directory)
- Supported formats: PDF, markdown, text files

### Step 2: Pre-index the papers into a vector store
- Chunk each paper (~500-1000 tokens per chunk, with ~100 token overlap)
- Embed using a fast model like `text-embedding-3-small`
- Store in a local vector DB (FAISS or Chroma are good lightweight options)
- Include metadata per chunk: paper title, authors, section name, DOI/filename

### Step 3: Integrate with GPT Researcher
GPT Researcher has built-in support for local document sources. Two options:

**Option A: Use `report_source="local"`**
- Place documents in the expected local docs directory
- GPT Researcher will read and process them directly
- Look at `gpt_researcher/retrievers/` and `gpt_researcher/document/` for implementation details

**Option B: Use `report_source="langchain_vectorstore"`**
- Set up a LangChain-compatible vector store (FAISS or Chroma)
- Point GPT Researcher at it via config
- This is the faster option since embeddings are pre-computed

**Option C: Custom retriever (most control)**
- Write a custom retriever that queries your vector DB
- Return the top-K chunks as context
- Feed directly into the report writing phase, skipping search/scrape/compress entirely

### Step 4: Tune retrieval parameters
- `MAX_SEARCH_RESULTS_PER_QUERY` — controls how many chunks/results per sub-query
- `SIMILARITY_THRESHOLD` — controls relevance cutoff (default 0.42)
- `MAX_ITERATIONS` — number of sub-queries (can reduce to 1-2 since domain is narrow)

### Expected performance after optimization
```
Current (web):    Query → Plan (7s) → Search (1s) → Scrape (4s) → Compress (3s) → Write (16s) = ~32s
With vector DB:   Query → Vector lookup (<1s) → Write (16s) = ~17s
```

If query planning is also skipped (single direct query for narrow domain), total could be ~16-17s.

### Key files to look at
- `gpt_researcher/config/variables/default.py` — all config defaults
- `gpt_researcher/agent.py` — main orchestrator (conduct_research, write_report)
- `gpt_researcher/skills/researcher.py` — research conductor, sub-query processing
- `gpt_researcher/retrievers/` — retriever implementations (tavily, local, etc.)
- `gpt_researcher/document/` — document loading and processing
- `gpt_researcher/context/compression.py` — context compression via embeddings
- `cli.py` — CLI entry point (supports --report_source flag)
