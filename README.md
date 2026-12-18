# Self Coding Agent 🤖

### An Autonomous AI-Powered Coding Assistant

## 1. Project Overview

Self Coding Agent is an AI-powered autonomous coding assistant designed to automate key stages of software development. It uses Large Language Models (LLMs), LangChain, and LangGraph to understand user requirements, generate development plans, create code files, and manage coding workflows through a structured process.

The agent incorporates Human-in-the-Loop (HITL) approval, prompt inspection, and conversational memory to maintain human supervision and control over tool execution.

## 2. Problem Statement

Traditional software development involves repetitive activities such as understanding requirements, planning projects, creating files, writing code, and executing commands.

The objective of this project is to develop an autonomous AI agent that can automate these activities through an intelligent workflow, reducing manual effort while maintaining security checks and human approval for critical operations.

## 3. Key Features

- **Autonomous Project Planning:** Converts user requirements into a structured development plan (`plan.md`).
- **Automated Code Generation:** Generates code based on the project requirements.
- **Project & File Management:** Automatically creates project directories and writes code into designated files.
- **Command Execution:** Provides a tool to execute terminal commands within the project directory.
- **Prompt Inspection:** Uses an LLM-based inspection step to identify potentially malicious user prompts.
- **Human-in-the-Loop (HITL):** Requests user approval before executing tool calls.
- **Conversational Memory:** Uses LangGraph's MemorySaver to maintain workflow state across interactions.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | LLM integration and tool development |
| LangGraph | Agent workflow orchestration |
| Groq | LLM inference provider |
| GPT-OSS-120B | Language model |
| Subprocess | Terminal command execution |
| TypedDict | Agent state management |
| MemorySaver | Conversational state persistence |
| Jupyter Notebook | Development and experimentation |

## 5. System Architecture

The agent follows a graph-based architecture using LangGraph.

### Main Components

**1. AgentState**

Maintains the agent's state, including:
- Conversation messages
- Project name
- Last action performed

**2. LLM Invocation**

Receives user requirements and determines the next action using the configured language model and available tools.

**3. Prompt Inspection**

Inspects incoming user prompts using a separate LLM-based guard model before passing them to the main agent.

**4. Tool Node**

Executes registered tools when the requested operation has been approved.

**5. Human Approval Node**

Pauses the workflow and asks the user to approve or reject requested tool calls.

**6. Memory Management**

Uses MemorySaver to maintain graph state through conversation threads.

## 6. Available Tools

| Tool | Functionality |
|---|---|
| `create_project_dir` | Creates the project directory |
| `create_plan` | Generates and saves the project plan |
| `read_plan` | Reads the generated plan |
| `write_code` | Writes generated code into project files |
| `run_commands` | Executes terminal commands in the project directory |

## 7. Workflow

The agent follows this general execution sequence:

1. User submits a coding requirement.
2. The prompt inspection component evaluates the input.
3. The main LLM understands the requirement.
4. The agent creates a project directory.
5. A structured development plan is generated and saved.
6. The agent reads the plan and generates the required code.
7. The agent requests human approval before executing tool calls.
8. Approved tool calls are passed to the Tool Node.
9. The workflow continues until the agent completes its current task.

### Workflow Diagram

```text
        User Requirement
               |
               v
        Prompt Inspection
               |
               v
          LLM Invocation
               |
               v
       Select Required Tool
               |
               v
        Human Approval
               |
          +----+----+
          |         |
        Approve   Reject
          |         |
          v         v
       Tool Node   LLM
          |
          v
     Update Agent State
          |
          v
       Router Node
          |
          v
    Continue Workflow
```

## 8. Project Structure

The agent creates project directories dynamically based on the requested project name.

A typical generated project may look like:

```text
Self_Coding_Agent/
│
├── 3_coding_agent.ipynb
│
└── Generated_Project/
    │
    ├── plan.md
    ├── main.py
    ├── requirements.txt
    └── other_generated_files
```

*Note: The generated files depend on the user's coding requirements.*

## 9. Installation & Setup

### Prerequisites

- Python 3.10 or later recommended.
- Jupyter Notebook or JupyterLab.
- Groq API key.
- Internet connection for LLM access.

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd self_coding_cretic_agent
```

### Step 2: Install Dependencies

```bash
pip install langgraph langchain langchain-core langchain-groq python-dotenv
```

### Step 3: Configure Environment Variables

Create a `.env` file in the project directory:

```env
GROQ_API_KEY=your_groq_api_key
```

Configure the API key in the notebook using:

```python
from dotenv import load_dotenv
import os

load_dotenv()

api_key = os.getenv("GROQ_API_KEY")
```

Use this environment variable when initializing the Groq models. Never commit API keys or secrets to GitHub.

### Step 4: Run the Notebook

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Open `3 coding agent (1).ipynb` and execute the cells after configuring the required environment settings and helper functions.

## 10. Human-in-the-Loop (HITL)

Human-in-the-Loop is an important part of this project.

Instead of allowing the agent to execute every requested tool automatically, the workflow pauses and asks the user for approval.

The user can choose:

- **Approve:** Allows the requested tool call to proceed.
- **Reject:** Rejects the requested tool call.

This approach introduces human supervision into an otherwise autonomous coding workflow.

## 11. Security Considerations

The project incorporates an LLM-based prompt inspection mechanism and human approval before tool execution.

However, these mechanisms should not be considered a complete security solution.

Additional safeguards are required before production deployment, including:
- Command allowlisting and execution restrictions.
- Strong validation of generated code.
- Secure handling of API keys.
- Restricted filesystem access.
- Sandboxed code execution.
- Proper logging and error handling.

## 12. Current Scope & Future Enhancements

The current implementation establishes the foundation for an autonomous coding agent.

Potential future enhancements include:

- Automated debugging and error correction.
- Code testing and validation.
- Support for multiple programming languages.
- Git integration and version control.
- Automated dependency management.
- Code quality analysis.
- Improved prompt injection detection.
- Sandboxed execution environments.
- Web-based user interface.

## 13. Conclusion

Self Coding Agent demonstrates how Large Language Models and agentic workflows can be combined to automate software development activities.

By integrating LangGraph orchestration, LangChain tools, Groq-powered LLM inference, prompt inspection, and Human-in-the-Loop approval, the project provides a foundation for building more intelligent, controlled, and autonomous coding systems.

---

**Project Name:** Self Coding Agent  
**Category:** Agentic AI | Autonomous Coding | Generative AI  
**Primary Framework:** LangGraph & LangChain  
**LLM Provider:** Groq
