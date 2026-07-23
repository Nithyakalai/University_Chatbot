# University Chatbot

A multi-agent AI chatbot for answering university-related queries. Built with LangGraph and a locally running LLM (Qwen 2.5 via Ollama), it routes student questions to specialized agents based on the topic — admissions, hostel, placements, academics, or memory recall.

---

## Architecture Overview

```
User Input
    │
    ▼
[extract_profile]       ← Extracts name, register no, department from message
    │
    ▼
[classify_query]        ← Keyword-based routing to determine query category
    │
    ▼ (conditional routing)
┌───────────┬──────────┬───────────┬──────────┬────────┐
│ admission │  hostel  │ placement │ academic │ memory │
└───────────┴──────────┴───────────┴──────────┴────────┘
    │
    ▼
  Response → User
```

Each agent answers using its own domain-specific knowledge base. Conversation state (including student profile) is persisted per session using SQLite.

---

## Features

- **Multi-agent routing** — 5 specialized agents, each with a focused knowledge base
- **Student profile extraction** — automatically extracts name, register number, and department from natural language
- **Session memory** — remembers student details across the conversation using SQLite checkpointing
- **Local LLM** — runs fully offline using Ollama (no API keys required)
- **Keyword-based classifier** — fast, deterministic query routing without LLM overhead

---

## Use Cases

| Query Type | Example Questions |
|---|---|
| **Admissions** | "What are the B.Tech fees?", "What is the eligibility criteria?", "When is VITEEE conducted?" |
| **Hostel** | "What are the hostel room types?", "What is the curfew time?", "Are there WiFi facilities?" |
| **Placements** | "What companies visit campus?", "What is the average package?", "How many internships are available?" |
| **Academics** | "What is the minimum attendance?", "How is GPA calculated?", "Are supplementary exams available?" |
| **Memory** | "What was my previous query about?", "Previous query was about admission fees " |

---

## Project Structure

```
UNIVERSITY_CHATBOT/
├── agents/
│   ├── academic_agent.py       # Handles academic queries
│   ├── admission_agent.py      # Handles admission queries
│   ├── hostel_agent.py         # Handles hostel queries
│   ├── placement_agent.py      # Handles placement queries
│   └── memory_agent.py         # Recalls student profile info
├── graph/
│   ├── university_state.py     # Shared state schema (TypedDict)
│   ├── router.py               # Conditional edge router
│   └── workflow.py             # LangGraph StateGraph definition
├── knowledge_base/
│   ├── academic_kb.py          # Academic facts
│   ├── admission_kb.py         # Admission facts
│   ├── hostel_kb.py            # Hostel facts
│   └── placement_kb.py         # Placement facts
├── memory/
│   └── checkpoint.py           # SQLite-based conversation persistence
├── nodes/
│   ├── classifier.py           # Query category classifier
│   └── extractor_profile.py    # Student profile extractor
├── utils/
│   └── llm.py                  # LLM initialization (Ollama)
├── app.py                      # CLI entry point
└── university_chatbot.db       # SQLite memory store (auto-created)
```

---

## Prerequisites

- Python 3.9+
- [Ollama](https://ollama.com) installed and running locally

---

## Setup & Installation

**1. Clone the repository**
```bash
git clone <your-repo-url>
cd UNIVERSITY_CHATBOT
```

**2. Create and activate a virtual environment**
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

**3. Install dependencies**
```bash
pip install langgraph langchain-core langchain-ollama
```

**4. Pull the LLM model via Ollama**
```bash
ollama pull qwen2.5:3b
```

**5. Ensure Ollama is running**
```bash
ollama serve
```

---

## Running the Chatbot

```bash
python app.py
```

You will be prompted for a Session ID. Press Enter to use the default (`student_001`), or enter a custom ID to start a new session.

```
Session ID: student_001

You: My name is Nithya
Assistant: Nice to meet you, Nithya! How can I help you today?

You: What are the B.Tech fees?
Assistant: B.Tech fees are Rs 1,50,000 per year. Hostel charges are Rs 60,000 per year.

You: What is my name?
Assistant: Your name is Nithya.

You: quit
```

Type `quit` to exit the chatbot.

---

## Tech Stack

| Component | Technology |
|---|---|
| Language | Python 3.9+ |
| Agent Framework | LangGraph |
| LLM | Qwen 2.5 3B (via Ollama) |
| LLM Interface | LangChain Ollama |
| Memory / Persistence | SQLite (LangGraph SqliteSaver) |
| Knowledge Base | Static Python dictionaries |
| Interface | CLI (terminal) |

---

## Extending the Chatbot

- **Add a new domain** — create a new knowledge base in `knowledge_base/`, a new agent in `agents/`, register it as a node in `graph/workflow.py`, and add keywords to `nodes/classifier.py`
- **Swap the LLM** — update `utils/llm.py` to use any LangChain-compatible model (OpenAI, Anthropic, Gemini, etc.)
- **Add a web UI** — wrap `app.py` logic with FastAPI or Streamlit for a browser-based interface
- **Replace static KB** — swap the dictionaries with a vector store (e.g. FAISS, ChromaDB) for semantic search over larger documents
