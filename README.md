# Multi-Agent Decision System

A multi-agent AI application that analyzes real-life conflict scenarios using multiple reasoning frameworks, then synthesizes them into one balanced and actionable recommendation.

The system is built with **Groq API**, **LLaMA 3.3 70B**, and **Gradio**. It demonstrates how multiple specialized AI agents can collaborate to provide deeper, less biased, and more practical decision support than a single-agent response.



## Overview

This project implements a **Multi-Agent AI Decision Support System** where several AI agents analyze the same human conflict scenario from different perspectives.

Each agent is inspired by a well-known book and represents a distinct reasoning style:

1. **The Art of Thinking Clearly** — detects cognitive biases and logical fallacies.
2. **Crucial Conversations** — provides communication strategies for high-stakes conversations.
3. **Man's Search for Meaning** — explores values, responsibility, and personal meaning.

After the agents complete their independent analyses, a **Synthesizer Agent** combines their outputs into a unified final recommendation.

---


## Demo


https://github.com/user-attachments/assets/23585eb3-4665-4f87-8b48-9ee7def5e59e

---

## System Architecture

```text
User Scenario
      |
      |---> Agent 1: Logical Fallacy Detective
      |---> Agent 2: High-Stakes Dialogue Coach
      |---> Agent 3: Existential Perspective Guide
                     |
                     v
              Synthesizer Agent
                     |
                     v
          Final Recommendation
```

The architecture follows an **independent processing + synthesis** pattern:

1. The same scenario is sent to all agents.
2. Each agent responds using its own reasoning framework.
3. The synthesizer reads all responses.
4. The synthesizer produces a practical final recommendation.

---

## Agent Design

| Agent | Inspired By | Persona | Main Purpose |
|---|---|---|---|
| Agent 1 | *The Art of Thinking Clearly* by Rolf Dobelli | Logical Fallacy Detective | Identifies thinking errors, cognitive biases, and distorted assumptions. |
| Agent 2 | *Crucial Conversations* by Patterson, Grenny, McMillan, and Switzler | High-Stakes Dialogue Coach | Helps the user communicate effectively in emotionally sensitive situations. |
| Agent 3 | *Man's Search for Meaning* by Viktor Frankl | Existential Perspective Guide | Connects the decision to values, responsibility, and personal growth. |
| Synthesizer | Neutral reasoning layer | Wise Advisor | Combines all agent outputs into one clear recommendation. |

---

## Project Structure

Main notebook sections:

```text
Step 1  - Install Dependencies
Step 2  - API Key Setup
Task 1  - Real-Life Scenarios
Task 2  - Book-Based Agent Definitions
Task 3  - Multi-Agent Pipeline
Task 4  - Experiment and Compare
Task 4  - Interactive Gradio App
```

---

## Setup Instructions

### 1. Open the Notebook in Google Colab

Upload or open `Multi_Agent.ipynb` in Google Colab.

### 2. Add Your Groq API Key

In Google Colab:

1. Open the left sidebar.
2. Click the key icon.
3. Click **Add new secret**.
4. Set the secret name as:

```text
GROQ_API_KEY
```

5. Paste your Groq API key as the value.
6. Enable notebook access.

### 3. Install Dependencies

Run the dependency cell:

```python
!pip install groq gradio -q
```

### 4. Initialize the Groq Client

The notebook reads the API key using:

```python
from google.colab import userdata
from groq import Groq

api_key = userdata.get("GROQ_API_KEY")
client = Groq(api_key=api_key)
MODEL = "llama-3.3-70b-versatile"
```

---

## Example Scenarios

The notebook includes three built-in scenarios:

1. **Fight with a Friend**  
   A conflict caused by poor communication, defensiveness, and emotional misunderstanding.

2. **Disagreement with a Professor**  
   A student wants to challenge unclear grading feedback without damaging the relationship.

3. **Misunderstanding with a Partner**  
   A couple struggles with household chores, fairness, appreciation, and repeated blame cycles.

Users can also enter their own custom scenario.

---


## Single-Agent vs Multi-Agent Comparison

The notebook compares a single-agent baseline against the full multi-agent system.

The comparison focuses on:

| Criteria | Description |
|---|---|
| Depth | Whether the answer explores the problem from multiple layers. |
| Bias | Whether the answer avoids over-relying on one perspective. |
| Practicality | Whether the answer gives actions the user can apply. |
| Blind Spots | What the single-agent or multi-agent system may miss. |
| Verdict | Which approach gives the stronger decision-support output. |

The purpose of this comparison is to show that multi-agent systems can produce richer and more balanced answers than a single generalized response.

---

## Customization

You can customize the project by adding more agents, scenarios, or output formats.

### Add a New Agent

Add a new entry to the `AGENTS` dictionary:

```python
AGENTS["New Agent Name"] = {
    "persona": "Agent Persona",
    "reasoning_style": "Description of how this agent thinks.",
    "system_prompt": "Detailed instructions for the agent."
}
```

### Add a New Scenario

Add a new entry to the `SCENARIOS` dictionary:

```python
SCENARIOS["Scenario 4: New Scenario"] = """
Write the scenario here.
"""
```

