# AI Deep Research Agent using LangGraph

An advanced multi-source AI research agent built using Python, LangGraph, OpenAI, and real-time web data pipelines. This project performs intelligent deep research by collecting live information from multiple sources such as Google, Bing, and Reddit, then synthesizes the results into a structured final response using LLM reasoning.

---

# Project Overview

This project demonstrates how modern production-style AI agents can:

* Perform parallel web research
* Collect real-time internet data
* Analyze social discussions
* Retrieve relevant Reddit comments
* Perform multi-step LLM reasoning
* Synthesize insights into a final answer
* Execute scalable agent workflows using LangGraph

Unlike basic chatbots, this system follows a structured orchestration pipeline where multiple nodes collaborate to produce higher-quality research responses.

---

# Features

## Multi-Source Research Pipeline

The agent simultaneously searches:

* Google
* Bing
* Reddit

using Bright Data APIs.

---

## LangGraph Agent Workflow

```mermaid
flowchart LR
    START([START]) --> A[Google Search]
    START --> B[Bing Search]
    START --> C[Reddit Search]

    A --> D[Analyze Reddit URLs]
    B --> D
    C --> D

    D --> E[Retrieve Reddit Comments]

    E --> F[Analyze Google Results]
    E --> G[Analyze Bing Results]
    E --> H[Analyze Reddit Results]

    F --> I[Synthesize Analysis]
    G --> I
    H --> I

    I --> END([END])
```

---

## Real-Time Web Intelligence

The system uses live internet data instead of relying only on LLM training knowledge.

Capabilities include:

* Search engine analysis
* Social media sentiment extraction
* Reddit discussion analysis
* Real-time information retrieval

---

## Structured LLM Reasoning

Uses:

* Pydantic structured outputs
* Multi-stage prompting
* Context synthesis
* Source-aware reasoning

---

## Parallel Execution

Google, Bing, and Reddit searches execute in parallel to improve scalability and response speed.

---

# Tech Stack

| Category               | Technology    |
| ---------------------- | ------------- |
| Language               | Python        |
| Agent Framework        | LangGraph     |
| LLM Framework          | LangChain     |
| Model Provider         | OpenAI GPT-4o |
| Web Data Platform      | Bright Data   |
| Validation             | Pydantic      |
| Environment Management | UV            |
| API Handling           | Requests      |

---

# System Architecture

```mermaid
flowchart TD
    A[User Question] --> B[LangGraph Agent / State Manager]

    B --> C[Google Search
SERP API]
    B --> D[Bing Search
SERP API]
    B --> E[Reddit Search
Scraper API]

    C --> F[Wait for Reddit Snapshot]
    D --> F
    E --> F

    F --> G[Analyze Reddit Posts
LLM selects useful URLs]

    G --> H[Retrieve Reddit Comments]

    H --> I[Analyze Google Results]
    H --> J[Analyze Bing Results]
    H --> K[Analyze Reddit Discussions]

    I --> L[Synthesize Insights]
    J --> L
    K --> L

    L --> M[Final AI Research Response]
```

---

# Project Structure

```text
ai-research-agent/
│
├── main.py
│
├── web_operations.py
│      ├── Google SERP search
│      ├── Bing SERP search
│      ├── Reddit post search
│      └── Reddit comment retrieval
│
├── snapshot_operations.py
│      ├── Snapshot polling
│      └── Snapshot download
│
├── prompts.py
│      ├── Reddit analysis prompts
│      ├── Google analysis prompts
│      ├── Bing analysis prompts
│      └── Synthesis prompts
│
├── .env
│      ├── OPENAI_API_KEY
│      └── BRIGHTDATA_API_KEY
│
└── requirements.txt
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/your-username/ai-research-agent.git
cd ai-research-agent
```

---

## Create Virtual Environment

Using UV:

```bash
uv venv
```

Activate environment:

### Windows

```bash
.venv\Scripts\activate
```

### Linux / Mac

```bash
source .venv/bin/activate
```

---

# Install Dependencies

```bash
uv add langchain
uv add langgraph
uv add langchain-openai
uv add python-dotenv
uv add requests
uv add pydantic
```

---

# Environment Variables

Create a `.env` file:

```env
OPENAI_API_KEY=your_openai_api_key
BRIGHTDATA_API_KEY=your_brightdata_api_key
```

---

# Running the Project

```bash
python main.py
```

---

# Example Query

```text
Should I buy Nvidia stock?
```

---

# Example Output

```text
Nvidia appears to be a strong investment candidate due to its dominance in the AI chip market and strong financial performance. However, some investors express concerns regarding high valuation levels. Long-term growth prospects remain positive due to increasing AI demand.
```

---

# Key AI Engineering Concepts Demonstrated

This project demonstrates several important modern AI engineering concepts:

## Agentic AI

* Multi-step reasoning
* Tool orchestration
* State-based workflows

---

## LangGraph State Management

Uses shared state objects across graph nodes.

```python
state = {
    "user_question": "",
    "google_results": "",
    "bing_results": "",
    "reddit_results": "",
    "final_answer": ""
}
```

---

## Structured Outputs

Uses Pydantic models for reliable LLM responses.

```python
class RedditURLAnalysis(BaseModel):
    selected_urls: List[str]
```

---

## Parallel Execution

Search tasks execute concurrently for improved efficiency.

---

## Real-Time Data Retrieval

Uses live search and social media scraping instead of static datasets.

---

# Future Improvements

Potential future upgrades:

* Add vector database support
* Add memory systems
* Add async execution
* Add streaming responses
* Add RAG pipelines
* Add multi-agent collaboration
* Add caching layers
* Add document retrieval
* Add web UI
* Add observability and tracing

---

# Learning Outcomes

This project helped strengthen understanding of:

* LangGraph architecture
* AI agent orchestration
* Multi-source retrieval systems
* LLM prompting strategies
* Structured output generation
* Real-time web scraping
* Production-style AI workflows
* State-driven pipelines

---

# Why This Project Matters

Modern AI systems are evolving beyond single-prompt chatbots into:

* AI research assistants
* Autonomous agents
* Multi-step reasoning systems
* Real-time information retrieval pipelines

This project demonstrates the core architecture behind modern AI research systems such as:

* Perplexity-style research agents
* Deep research workflows
* AI copilots
* Agentic retrieval systems

---

# Acknowledgements

* LangGraph
* LangChain
* OpenAI
* Bright Data

---

# Author

Sanjay Krishnan K

B.Tech Artificial Intelligence and Data Science Student

Focused on:

* AI Engineering
* LLM Applications
* Agentic AI Systems
* NLP
* Deep Learning
* Multimodal AI

---

# License

This project is for educational and research purposes.
