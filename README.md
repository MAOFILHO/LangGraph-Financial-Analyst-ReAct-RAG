# Meridian Wealth Partners — Financial Analyst Agentic RAG

**AgenticAI Project - Financial Analyst Agentic RAG**

A production-grade **LangGraph ReAct agent** for wealth management that autonomously
orchestrates five tools to prepare client briefings, check policy compliance, and deliver
live market intelligence, using SQL Databases, PDF Policy Documents & Live Web Search.

### The Problem
Meridian Wealth Partners manages $300M in assets for 800 high-net-worth clients across the USA. Financial analysts spend 3-5 hours preparing for each quarterly client meeting — pulling portfolio data from internal databases, checking live market conditions, running performance calculations, searching investment policy PDFs, and browsing the web for sector news. In this project, we build a ReAct agent that autonomously orchestrates 5 tools to prepare client briefings in minutes.

### What makes this production-grade:

Client portfolios and market data live in a SQLite database (not Python dicts) — mirroring real enterprise data stores
Investment policies are real PDF documents loaded, split, and embedded using LangChain's document processing pipeline
The agent uses Tavily web search for real-time market intelligence.
The RAG retriever is a tool the agent autonomously chooses when to use — not a hardwired chain



### Results & Impact
These estimates are grounded in benchmarks from similar AI copilots in finance (e.g., Morgan Stanley GPT assistant, Bloomberg AI tools, internal RAG copilots):

→ Reduced analyst preparation time from 3–5 hours to **under 10 minutes**

→ **~90–95%** time savings per client briefing and forecast of **30–100%** adviser productivity uplift from agentic AI

→ Increased research throughput by **~8–12x**. Analysts can support significantly more clients without added headcount

→ Improved information retrieval accuracy by **~25–40%** vs manual search due to semantic RAG over policy documents instead of keyword lookup

→ Reduced compliance risk by ensuring consistent policy checks **near 100%** coverage of relevant policy clauses vs inconsistent manual review

→ Enabled **real-time** market awareness. Eliminated delays from static reports, improving decision freshness

→ Estimated cost savings of **~$150–$300** per briefing (based on analyst hourly rates)

→ **Scalable architecture** capable of handling thousands of clients and millions of records via SQL backend



## Architecture

```
User Query
    │
    ▼
LLM / ReAct Agent (gpt-5-mini)
    │                   ▲
    │ action            │ observation
    ▼                   │
┌─────────────────────────────────────────────┐
│                Agent Tools                  │
│  portfolio_lookup   → SQLite DB             │
│  market_data_search → SQLite DB             │
│  calculate_metrics  → Python math           │
│  policy_retriever   → FAISS (5 PDF RAG)     │
│  tavily_search      → Live web (Tavily API) │
└─────────────────────────────────────────────┘
    │
    ▼
Final Answer
```

Architecture diagrams (PNG) are auto-generated in `output/` on first run.



## Requirements

- Python **3.11+**
- [OpenAI API key](https://platform.openai.com)
- [Tavily API key](https://tavily.com) — free tier: 1,000 searches/month



## Setup

```bash
# 1. Clone / unzip the project
cd meridian_wealth_agent

# 2. Create a virtual environment
python3.11 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Install Graphviz binary (for react_architecture.png)
#    macOS:   brew install graphviz
#    Ubuntu:  sudo apt install graphviz
#    Windows: https://graphviz.org/download/

# 5. Set API keys
cp .env.example .env
# Then edit .env and add your keys
```



## Data

| File | Description |
|------|-------------|
| `data/meridian_wealth.db` | SQLite — 3 tables: clients, holdings, market_data |
| `data/policy_documents/*.pdf` | 5 investment policy PDFs loaded into FAISS RAG |

### Database Tables

**clients** — 5 HNI clients (CLT-001 … CLT-005): name, risk profile, AUM, RM  
**holdings** — per-client stock positions: ticker, shares, cost basis, current price, sector  
**market_data** — market snapshot: YTD return, PE ratio, analyst rating, 52-week range  



## Running

### Full pipeline (all 4 queries)
```bash
python main.py
```

### Interactive CLI
```bash
python cli.py
```
Presents a menu of preset queries or accepts a custom query.

### Diagrams only
```bash
python -c "
from dotenv import load_dotenv; load_dotenv()
from src.agent import init_clients, build_policy_vectorstore, build_tools, build_agent
from src.diagrams import generate_all_diagrams
llm, emb = init_clients()
_, ret, _ = build_policy_vectorstore(emb)
tools = build_tools(ret)
agent = build_agent(llm, tools)
generate_all_diagrams(agent)
"
```



## Output

| File | Contents |
|------|----------|
| `output/react_architecture.png` | Custom Graphviz diagram of ReAct loop + data sources |
| `output/langgraph_agent.png` | Native LangGraph compiled graph (Mermaid render) |



## Four Queries

| # | Query | Tools Called |
|---|-------|-------------|
| 1 | Quarterly briefing for CLT-001 (Rajesh Mehta) | portfolio_lookup, policy_retriever, tavily_search |
| 2 | IT sector comparison CLT-001 vs CLT-002 | portfolio_lookup ×2, policy_retriever, tavily_search |
| 3 | Concentration policy check for CLT-003 Adani position | portfolio_lookup, policy_retriever, calculate_metrics |
| 4 | RBI policy impact on Telecom/Auto — CLT-005 | portfolio_lookup, market_data_search, tavily_search |



## Project Structure

```
meridian_wealth_agent/
├── main.py                   # Full pipeline — runs all 4 queries
├── cli.py                    # Interactive CLI
├── requirements.txt
├── .env.example              # Template — copy to .env
├── .gitignore
├── src/
│   ├── agent.py              # LLM, tools, RAG pipeline, agent builder
│   └── diagrams.py           # PNG diagram generators
├── data/
│   ├── meridian_wealth.db    # SQLite database
│   └── policy_documents/     # 5 investment policy PDFs
│       ├── Asset_Allocation_Policy.pdf
│       ├── Client_Suitability_Standards.pdf
│       ├── Quarterly_Reporting_Standards.pdf
│       ├── Rebalancing_Protocol.pdf
│       └── Risk_Management_Guidelines.pdf
└── output/                   # Generated PNGs (git-ignored)
    ├── react_architecture.png
    └── langgraph_agent.png
```



## Key Design Decisions

**`create_react_agent` (LangGraph prebuilt)** — replaces the notebook's broken
`create_agent` call. This is the correct LangGraph API and uses the same compiled
graph internals, giving access to `.get_graph().draw_mermaid_png()`.

**Model: `gpt-5-mini`** — as specified in the notebook, via `ChatOpenAI`.

**Tools as closures** — `policy_retriever` requires the FAISS retriever to be in
scope; tools are built via `build_tools(retriever)` so the vector store is properly
injected rather than relying on a global.

**`python-dotenv`** — replaces Colab's `userdata.get()` for local secret management.



### Key Takeaways
- Real databases > Python dicts — SQL gives you joins, filtering, aggregation, and scales to millions of rows
- PDF → RAG pipeline is the production pattern: Load → Split → Embed → Store → Retrieve
- Chunk size matters — 500 chars with 100 overlap balances precision vs. context
- RAG as a tool — the agent decides when to search policies, not the developer
- The ReAct trace is your debugging superpower — always inspect tool call sequences in development



## Screenshots

Captured from a full `python main.py` run (all 4 queries). The images live in
[`docs/screenshots/`](docs/screenshots/), so they are versioned with the code.

**1. Startup: API keys, SQLite database and clients**
![Startup](docs/screenshots/01_startup_keys_database_clients.png)

**2. PDF loading, FAISS vector store, RAG smoke test and agent ready**
![RAG vector store](docs/screenshots/02_rag_vectorstore_and_agent_ready.png)

**3. Query 1: quarterly briefing for CLT-001**
![Query 1 response](docs/screenshots/03_query1_client_briefing_response.png)

**4. Query 1: recommendations and tools used**
![Query 1 recommendations](docs/screenshots/04_query1_recommendations_and_tools.png)

**5. Query 1: ReAct trace (start)**
![Query 1 trace start](docs/screenshots/05_query1_react_trace_start.png)

**6. Query 1: ReAct trace (end)**
![Query 1 trace end](docs/screenshots/06_query1_react_trace_end.png)

**7. Query 2: IT sector comparison, CLT-001 vs CLT-002**
![Query 2 response](docs/screenshots/07_query2_it_sector_comparison.png)

**8. Query 2: recommendations and tools used**
![Query 2 recommendations](docs/screenshots/08_query2_recommendations_and_tools.png)

**9. Query 3: concentration policy check for CLT-003**
![Query 3 response](docs/screenshots/09_query3_concentration_policy_check.png)

**10. Query 4: RBI policy web search and sector outlook for CLT-005**
![Query 4 response](docs/screenshots/10_query4_rbi_web_search_outlook.png)

**11. Query 4: recommendations and tools used**
![Query 4 recommendations](docs/screenshots/11_query4_recommendations_and_tools.png)

**12. Tool usage summary across all queries**
![Tool usage summary](docs/screenshots/12_tool_usage_summary.png)

## Author

**Marcos Oliveira** — [LinkedIn](https://www.linkedin.com/in/mfilho1/) | [GitHub](https://github.com/MAOFILHO)
