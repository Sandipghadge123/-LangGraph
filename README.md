# 🕸️ LangGraph — Stateful AI Agents & Workflow Orchestration

### Agentic AI | Conditional RAG | Human-in-the-Loop | State Management

A collection of hands-on **LangGraph practicals** exploring graph-based AI workflows, state management, conditional execution, human-in-the-loop interactions, and tool orchestration using Python.

This repository documents practical learning and experimentation with stateful AI applications and agentic workflows.

## 📌 Overview

LangGraph is a framework for building stateful workflows and AI agents using graphs composed of nodes and edges.

This repository explores:

- Graph-based workflow design
- State management
- Sequential execution
- Conditional RAG
- Human-in-the-loop workflows
- Iterative tool execution
- Parallel processing and reducers

## 📂 Repository Structure

```text
LangGraph/
│
├── app.py
├── conditional_RAG.py
├── humanintheloop.py
├── iterative_tools.py
├── parallel_reducers.py
├── sequential_base.py
├── states.py
│
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

*The structure reflects the practicals shown in the project folder. Exact file extensions and names should match the uploaded files.*

## 🚀 Practicals

### 1. Sequential Graph Workflow

**File:** `sequential_base.py`

Explores sequential execution, where graph nodes perform operations in a defined order.

### 2. State Management

**File:** `states.py`

Focuses on representing and managing shared state across graph nodes.

### 3. Conditional RAG

**File:** `conditional_RAG.py`

Explores conditional execution in a Retrieval-Augmented Generation workflow.

### 4. Human-in-the-Loop

**File:** `humanintheloop.py`

Introduces workflows that involve human participation during execution.

### 5. Iterative Tool Execution

**File:** `iterative_tools.py`

Explores repeated tool execution within graph-based workflows.

### 6. Parallel Reducers

**File:** `parallel_reducers.py`

Explores parallel state updates and reducer-based aggregation.

### 7. Application Entry Point

**File:** `app.py`

Contains the main application module for the project.

## 🛠️ Technologies & Concepts

| Category | Technologies / Concepts |
|---|---|
| Programming | Python |
| Framework | LangGraph |
| AI Workflows | Agentic AI, Graph-Based Execution |
| Retrieval | Conditional RAG |
| Orchestration | Sequential and Conditional Routing |
| State | Shared State, Reducers |
| Interaction | Human-in-the-Loop |
| Tools | Iterative Tool Execution |

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Sandipghadge123/LangGraph.git
cd LangGraph
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate on Windows:

```powershell
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

If required, copy the example configuration:

```powershell
Copy-Item .env.example .env
```

Update `.env` with your own credentials.

**Never commit `.env` or actual API keys to GitHub.**

### 5. Run a Practical

For example:

```bash
python sequential_base.py
```

Some practicals may require additional setup, model credentials, or sample documents.

## 🎯 Learning Outcomes

- Understanding graph-based AI workflows
- Building sequential and conditional execution flows
- Managing shared application state
- Exploring human-in-the-loop patterns
- Understanding iterative tool execution
- Working with parallel reducers
- Exploring conditional RAG architecture

## 🌍 Potential Applications

- AI research assistants
- Document question-answering systems
- Workflow automation
- Stateful conversational agents
- Human-supervised AI systems
- Multi-step AI applications

## 🔮 Future Improvements

- Add architecture diagrams for each workflow.
- Include example inputs and outputs.
- Add automated tests.
- Improve logging and error handling.
- Explore persistent checkpoints.
- Add deployment instructions.
- Extend workflows into multi-agent systems.

## 👨‍💻 Author

**Sandip Narsing Ghadge**

B.Tech — Artificial Intelligence & Data Science

Vishwakarma Institute of Information Technology (VIIT), Pune

**GitHub:** https://github.com/Sandipghadge123

---

⭐ If you find this repository useful, consider giving it a star!
