# 🚦 Smart Router LLM Workflow

## Overview

The **Smart Router** is an AI-powered intelligent routing workflow
designed to classify incoming text requests and dynamically route them
to specialized pipelines such as **frontend**, **backend**, or
**fullstack** processing.\
It uses an LLM-driven categorization strategy to analyze context and
forward messages to the correct prompt planner and model chain.

This system is ideal for building: - AI Dev Assistants - Multi-role
coding agents - Automated request triaging - Intelligent orchestration
pipelines

------------------------------------------------------------------------

## 🧠 Architecture Summary

The workflow follows a modular LLM orchestration pattern:

1.  **Text Input**
    -   Receives raw user query or instruction.
2.  **Analyzer LLM (Google Generative AI)**
    -   Processes the initial message.
    -   Generates structured understanding of intent.
3.  **Smart Router Component**
    -   Uses LLM-based classification.
    -   Matches text against defined routes:
        -   `frontend`
        -   `backend`
        -   `fullstack`
    -   Dynamically forwards the message to the relevant processing
        branch.
4.  **Prompt Templates (Role Planners)**
    -   Frontend Planner
    -   Backend Planner
    -   Fullstack Planner
    -   Each template structures prompts specific to its domain.
5.  **Language Model Components**
    -   Execute task-specific generation after routing.
6.  **Chat Outputs**
    -   Deliver categorized and processed responses.

------------------------------------------------------------------------

## ⚙️ Key Features

### 🔹 LLM-Based Intelligent Routing

Instead of rule-based logic, the Smart Router uses semantic
understanding to determine the best processing path.

### 🔹 Dynamic Output Channels

Outputs are created automatically based on defined route categories.

### 🔹 Custom Prompt Extension

Additional instructions can be injected into the classification logic
without modifying core code.

### 🔹 Override Messaging

Global override allows consistent messaging across all routes when
required.

------------------------------------------------------------------------

## 📂 Workflow Structure

    TextInput
       ↓
    Analyzer LLM
       ↓
    Smart Router
       ├── Frontend Planner → LLM → Output
       ├── Backend Planner → LLM → Output
       └── Fullstack Planner → LLM → Output

------------------------------------------------------------------------

## 🚀 How It Works

1.  The input text is analyzed by the LLM.
2.  The Smart Router builds a classification prompt using available
    route definitions.
3.  The LLM returns the best matching category name.
4.  Only the matched branch continues execution.
5.  The selected planner generates a specialized response.

If no category matches: - The workflow can optionally trigger an **Else
Output**.

------------------------------------------------------------------------

## 🧩 Configuration

### Routes Table

Each route includes:

  Field               Purpose
  ------------------- ---------------------------------
  Route Name          Category label used for routing
  Route Description   Helps LLM understand intent
  Output Value        Optional predefined response

Example: - frontend - backend - fullstack

------------------------------------------------------------------------

## 🔐 Requirements

-   Langflow / LFX Components
-   Google Generative AI API Key
-   Gemini Model (e.g., gemini-2.5-flash)

------------------------------------------------------------------------

## 🏗️ Use Cases

-   AI Coding Assistants
-   Multi-role AI Agents
-   Developer Workflow Automation
-   Intelligent Prompt Orchestration

------------------------------------------------------------------------

## 💡 Design Philosophy

This workflow reflects an **agentic orchestration** mindset:

> Instead of building one large model chain, create multiple specialized
> intelligence lanes and let AI decide the execution path.

------------------------------------------------------------------------

## 📜 License

MIT License -- Free to modify and extend.

------------------------------------------------------------------------

## 👨‍💻 Author Notes

This README describes a professional-grade LLM routing architecture
built for scalable AI workflows.
