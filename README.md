# HealthBot – AI-Powered Patient Education System

## Project Overview
HealthBot is an AI-powered patient education system that provides reliable, patient-friendly health information and evaluates patient understanding through interactive quizzes.

## Features
- Medical information retrieval using Tavily Search.
- AI-generated health summaries with source citations.
- Interactive quiz question generation.
- Automated letter grading and constructive feedback.
- LangGraph-based workflow orchestration.
- Conditional routing and state management.
- Multiple health topic sessions with automatic state reset.

## Technologies Used
- Python 3.11.13
- LangChain
- LangGraph
- Vocareum OpenAI API
- GPT-4o-mini
- Tavily Search API
- Jupyter Notebook
- uv Package Manager

## Installation

1. Install uv.
2. Create a Python 3.11.13 virtual environment.
3. Install dependencies using `uv sync`.
4. Configure API credentials in `config.env`.
5. Open `HealthBot.ipynb` and select the virtual environment kernel.
6. Execute the notebook cells sequentially.

## Workflow
Health Topic → Tavily Search → Summarization → Patient Confirmation → Quiz Generation → Answer Evaluation → Feedback → Restart or Exit.

## Disclaimer
HealthBot is designed for educational purposes only and is not a substitute for professional medical advice, diagnosis or treatment.