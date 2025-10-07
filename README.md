# AI HealthBot Project

## Overview
The AI HealthBot is a prototype designed to provide personalized, on-demand health information to patients. Built using LangChain, LangGraph, and Tavily, this chatbot aims to improve patient understanding of medical conditions and treatments through interactive workflows. It can answer health-related queries, summarize medical information, and assess patient understanding with quizzes.

## Features
- **Health Topic Search**: Patients can input a health topic, and the bot retrieves relevant medical information using Tavily.
- **Medical Summarization**: Summarizes search results into patient-friendly language.
- **Interactive Quizzes**: Generates quizzes to test patient understanding of the summarized information.
- **Answer Grading**: Evaluates quiz answers and provides feedback.
- **Session Continuation**: Allows users to explore multiple topics in a single session.

## Technologies Used
- **LangChain**: For building conversational AI workflows.
- **LangGraph**: To structure and manage the workflow.
- **Tavily**: For retrieving medical search results.
- **OpenAI**: For generating summaries, quizzes, and grading answers.
- **Python**: The primary programming language.

## How It Works
1. **Input**: The user provides a health topic.
2. **Search**: The bot retrieves relevant medical information using Tavily.
3. **Summarization**: The retrieved information is summarized into an easy-to-understand format.
4. **Quiz**: A quiz is generated based on the summary.
5. **Evaluation**: The user's quiz answer is graded, and feedback is provided.
6. **Repeat or Exit**: The user can choose to explore another topic or end the session.

## Setup Instructions
1. Clone the repository:
   ```bash
   git clone git@github.com:albertoivo/ai-health-bot.git
   ```
2. Navigate to the project directory:
   ```bash
   cd ai-health-bot
   ```
3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Create a `config.env` file in the project root and add your API keys:
   ```env
   OPENAI_API_KEY="your_openai_key"
   TAVILY_API_KEY="your_tavily_key"
   ```
5. Run the `ai-health-bot.ipynb` notebook to interact with the HealthBot.
