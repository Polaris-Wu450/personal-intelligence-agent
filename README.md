# Personal Intelligence Agent

An AI-powered daily briefing system that automatically aggregates job postings, stock news, and AI industry updates — delivering personalized summaries to your inbox every morning.

Built to solve a real problem: spending 45+ minutes each day manually checking LinkedIn, financial news, and AI blogs. This agent does it in under 2 minutes.

## What It Does

- **10am daily**: Pulls job postings from tracked GitHub repos, stock news for your watchlist, and AI industry RSS feeds → indexes into a vector store → validates outputs for factual accuracy → generates a personalized briefing via Claude API → sends to Gmail
- **4pm daily**: Re-runs job postings collection and sends a second email with new listings only
- **Persistent memory**: Remembers your preferences across sessions (e.g. "ignore gaming stocks", "prioritize ML roles")
- **Conversational interface**: Ask follow-up questions about any briefing; retains last 8 exchanges as context so you never lose the thread mid-conversation

## Core Design Principles

Three problems this system is explicitly built to solve:

**1. Hallucination control** — LLMs confidently fabricate facts. Every generated claim goes through three-layer validation: numeric fact-check against raw source data, LLM-as-Judge cross-verification, and per-claim source attribution. Output quality is tracked against a Golden Dataset to maintain 90%+ Precision on factual content.

**2. Context loss in conversation** — LLMs are stateless by default. The conversational interface retains the last 8 exchanges and sends them with every request, so follow-up questions like "tell me more about that OpenAI update" actually work. All outputs are enforced as structured JSON with Pydantic schema validation and auto-retry on parse failure.

**3. Reliability at scale** — Simple queries (single topic) route direct to generation. Complex queries (cross-topic, e.g. "how does today's Fed news affect AI hiring?") fan out to parallel sub-agents (jobs / markets / AI news) with conflict-resolution merge. Low-confidence outputs automatically re-route to fallback retrieval before delivery.

## Architecture

```
EventBridge Scheduler
    ├── 10am → Full Pipeline
    │         ├── [parallel] StockCollector + RSSCollector + JobCollector
    │         ├── RAGIndexer → Chroma vector store
    │         ├── HallucinationDetector
    │         │         ├── Layer 1: Numeric fact-check vs source data
    │         │         ├── Layer 2: LLM-as-Judge cross-verification
    │         │         └── Layer 3: Per-claim source attribution
    │         ├── ComplexityRouter
    │         │         ├── Simple query → direct generation
    │         │         └── Complex query → parallel sub-agents → merge
    │         ├── FallbackRetriever (low-confidence outputs)
    │         ├── MemoryRetriever (user preferences)
    │         ├── BriefingGenerator (Claude API streaming)
    │         └── GmailDelivery
    │
    └── 4pm → Job Pipeline
              ├── JobCollector
              ├── RAGIndexer
              └── GmailDelivery
```

## Tech Stack

| Layer | Technology |
|-------|------------|
| Agent orchestration | LangGraph |
| LLM | Claude API (Anthropic) |
| Vector store | Chroma |
| Embeddings | sentence-transformers |
| Output validation | Pydantic |
| Data sources | yfinance, feedparser, GitHub API |
| Deployment | AWS Lambda |
| Scheduling | AWS EventBridge |
| Email delivery | Gmail API |
| Language | Python + TypeScript |
| Cost tracking | DynamoDB |

## Data Sources

- **Job postings**: [SimplifyJobs/New-Grad-Positions](https://github.com/SimplifyJobs/New-Grad-Positions), [speedyapply/2026-SWE-College-Jobs](https://github.com/speedyapply/2026-SWE-College-Jobs), [vanshb03/New-Grad-2026](https://github.com/vanshb03/New-Grad-2026)
- **Stock news**: yfinance (configurable watchlist)
- **AI industry**: Anthropic Blog, OpenAI Blog, HuggingFace, MIT Technology Review

## Project Structure

```
personal-intelligence-agent/
├── src/
│   ├── collectors/
│   │   ├── stock_collector.py
│   │   ├── rss_collector.py
│   │   └── job_collector.py
│   ├── rag/
│   │   ├── indexer.py
│   │   └── retriever.py
│   ├── validation/
│   │   ├── hallucination_detector.py
│   │   ├── fact_checker.py
│   │   └── golden_dataset/
│   ├── agent/
│   │   ├── graph.py          # LangGraph definition
│   │   ├── router.py         # Complexity routing logic
│   │   └── memory.py
│   ├── delivery/
│   │   └── gmail.py
│   └── tracking/
│       └── cost.py
├── tests/
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Setup

### Prerequisites
- Python 3.11+
- AWS account
- Anthropic API key
- Google Cloud project with Gmail API enabled

### Installation

```bash
git clone https://github.com/yourusername/personal-intelligence-agent
cd personal-intelligence-agent
pip install -r requirements.txt
cp .env.example .env
# Fill in your values in .env
```

### Environment Variables

See `.env.example` for all required variables.

### Gmail API Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Enable Gmail API
3. Create OAuth 2.0 credentials → download as `credentials.json`
4. Place in project root (already in `.gitignore`)

### Running Locally

```bash
python src/agent/graph.py
```

## Cost

Average briefing cost: **under $0.03 per session** using Claude Haiku.

| Model | Input | Output |
|-------|-------|--------|
| claude-3-haiku | $0.25 / 1M tokens | $1.25 / 1M tokens |