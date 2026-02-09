# ☀️ AI-Powered Morning Briefing Agent

A self-hosted, autonomous agentic workflow built with **n8n** that delivers personalized daily briefings. The system integrates real-time weather data with **Google Gemini (LLM)** to provide a context-aware start to the day.

## 🚀 Overview
This project automates the morning routine for a student researcher. Every day at **07:00 AM (GMT+8)**, the agent wakes up, analyzes the environment in Shah Alam, and drafts a motivational briefing focusing on current Physics and Web Development goals.

## 🏗️ System Architecture
The workflow follows a linear data pipeline:
1.  **Schedule Trigger**: Configured for daily execution at 7:00 AM.
2.  **OpenWeatherMap API**: Fetches live meteorological data (Temperature, Humidity, Description) for Shah Alam, MY.
3.  **Google Gemini (1.5 Flash)**: Acts as the "Brain." It processes the raw JSON weather data and generates a human-like email based on a custom system prompt.
4.  **Gmail API (OAuth2)**: Securely authenticates and delivers the final briefing to the user's inbox.

## 🛠️ Technical Stack
* **Orchestrator**: [n8n](https://n8n.io/) (Self-hosted via npm on macOS)
* **LLM**: Google Gemini 1.5 Flash
* **APIs**: OpenWeatherMap API, Google Gmail API
* **Auth**: OAuth2 (Google Cloud Console)
* **Language**: JSON (Workflow Export)

## 📂 Project Structure
* `workflow.json`: The complete n8n workflow blueprint.
* `README.md`: Project documentation and technical overview.

## 🔧 How to Use
1.  **Import**: Download the `workflow.json` file and import it into your n8n instance.
2.  **Credentials**: 
    * Set up your **OpenWeatherMap** API key.
    * Configure **Google OAuth2** in the Google Cloud Console with `Gmail` scopes enabled.
    * Get a **Google Gemini** API key from AI Studio.
3.  **Deploy**: Set the workflow to **Active**.

## 💡 Key Learnings
* Implementing **OAuth2** flows for secure Google service integration.
* Handling **JSON data structures** between different API nodes.
* Prompt engineering for **LLM-driven automation** to ensure concise and helpful outputs.
