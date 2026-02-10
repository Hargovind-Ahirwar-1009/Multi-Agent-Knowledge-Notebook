# MultiAgentKnowledgeNotebook

A production-ready, multi-agent AI system for researching, synthesizing, and generating structured knowledge notebooks from heterogeneous information sources.

---

## Overview

**MultiAgentKnowledgeNotebook** is an agentic AI system built using **CrewAI** that automates the end-to-end process of transforming unstructured learning resources into a structured, beginner-oriented knowledge notebook.

The system follows a modular, multi-agent architecture inspired by real-world research and documentation workflows. Each stage of the pipeline is handled by a dedicated group of agents with clearly defined responsibilities, coordinated through a stateful execution flow.

---

## Problem Statement

Learning a new framework, tool, or technology typically requires navigating:
- fragmented documentation
- videos, blogs, and tutorials of varying quality
- research papers and internal notes
- inconsistent learning paths

This project addresses the problem by:
- aggregating knowledge from multiple sources
- synthesizing it into a single, coherent research artifact
- transforming it into a structured, beginner-friendly notebook

---

## System Architecture

```
Input Sources
   |
   v
Flow Orchestrator (CrewAI Flow)
   |
   v
Research Crew (Hierarchical Agents)
   |
   v
Writing Crew (Sequential Agents)
   |
   v
Knowledge Notebook (Markdown)
```

---

## Agent Design

### Research Crew (Hierarchical Execution)

The Research Crew operates using a hierarchical process managed by a coordinator agent. The manager dynamically delegates tasks based on available input sources.

**Agents**
- Research Manager
- YouTube Content Analyst
- Web Content Analyst
- Academic Paper Analyst (arXiv)
- Document Analyst (PDF, TXT, Markdown)

**Output**
- A detailed, citation-backed research report

---

### Writing Crew (Sequential Execution)

The Writing Crew processes the research output sequentially to ensure quality and consistency.

**Agents**
- Technical Writer
- Content Editor

**Output**
- A polished, publication-ready knowledge notebook in Markdown format

---

## Flow Orchestration

The system uses **CrewAI Flow** with a typed, shared state to manage execution.

Key characteristics:
- Input validation before agent execution
- Conditional execution to avoid unnecessary processing
- Explicit data handoff between crews
- Graceful failure handling
- Deterministic execution order

---

## Supported Input Sources

- YouTube videos or channels
- Web pages, blogs, and documentation
- Research papers (arXiv)
- Local documents (PDF, TXT, Markdown, MDX)

All inputs are optional.

---

## Outputs

- Comprehensive research report (internal)
- Beginner-friendly knowledge notebook
- Markdown file suitable for documentation or publishing

---

## Technology Stack

- Python
- CrewAI
- CrewAI Flow
- Pydantic
- Tool-augmented LLM agents

---

## Repository Structure

```
multi-agent-knowledge-notebook/
├── guide_generator_flow/
│   ├── flow.py
│   └── crews/
│       ├── research_crew/
│       └── writing_crew/
├── config/
│   ├── agents.yaml
│   └── tasks.yaml
├── outputs/
│   └── getting_started_guide.md
├── .env
├── README.md
└── requirements.txt
```

---

## Installation

### Prerequisites
- Python 3.10+
- Valid LLM API key

### Setup

```bash
git clone https://github.com/Hargovind-Ahirwar-1009/Multi-Agent-Knowledge-Notebook.git
cd MultiAgentKnowledgeNotebook
pip install -r requirements.txt
```

Create a `.env` file:

```env
OPENAI_API_KEY=your_api_key_here
```

---

## Usage

```bash
python flow.py
```

Follow the interactive prompts to provide input sources.

---

## Use Cases

- Technical onboarding documentation
- Self-learning notebooks
- Educational content pipelines
- Research-to-documentation workflows

---

## License

MIT License

---

## Author

**Hargovind Ahirwar**  
B.Tech CSE  
Focus Areas: AI Systems, Multi-Agent Architectures, Applied LLM Engineering
