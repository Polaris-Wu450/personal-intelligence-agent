# Personal Intelligence Agent

An AI-powered daily briefing system that automatically aggregates job postings, stock news, and AI industry updates — delivering personalized summaries to your inbox every morning.

Built to solve a real problem: spending 45+ minutes each day manually checking LinkedIn, financial news, and AI blogs. This agent does it in under 2 minutes.

## What It Does

- **10am daily**: Pulls job postings from tracked GitHub repos, stock news for your watchlist, and AI industry RSS feeds → indexes into a vector store → generates a personalized briefing via Claude API → sends to Gmail
- **4pm daily**: Re-runs job postings collection and sends a second email with new listings only
- **Persistent memory**: Remembers your preferences across sessions (e.g. "ignore gaming stocks", "prioritize ML roles")

## Architecture

```
EventBridge Scheduler
    ├── 10am → Full Pipeline
    │         ├── [parallel] StockCollector + RSSCollector + JobCollector
    │         ├── RAGIndexer → Chroma vector store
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
│   ├── agent/
│   │   ├── graph.py          # LangGraph definition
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
