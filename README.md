# MindCare

MindCare is a full-stack mental wellness web application built with **Python, Flask, MongoDB Atlas, and the Gemini API**. It provides users with session-based authentication, guided journaling, stress assessments, wellness tools, and a persistent AI-assisted chatbot.

**Live Demo:** https://mindcare-pcq7.onrender.com/

---

## Features

- **User Authentication:** Session-based registration and login backed by MongoDB.
- **Guided Journaling:** Create and track personal journal entries stored persistently.
- **Stress Assessments:** Submit and review stress assessment records over time.
- **AI Wellness Chatbot:** Server-side Gemini API integration using request headers (keeping API keys hidden from the client), with prompt guardrails, a 500-character input limit, and a request timeout with automatic rule-based fallback when the API is unavailable.
- **Dashboard:** Displays the latest 5 records per section using sorted MongoDB `.limit(5)` queries.
- **Wellness Tools:** Dedicated meditation and relaxation pages alongside chat and journaling flows.

---

## Tech Stack

- **Backend:** Python, Flask, Gunicorn
- **Database:** MongoDB Atlas (`users`, `journal_entries`, `stress_assessments`, `chat_history`)
- **Frontend:** HTML, CSS, Jinja2 templates
- **AI Integration:** Google Gemini API (`gemini-3.1-flash-lite-preview`)
- **Deployment:** Render

---

## Project Structure

```text
├── app.py
├── wsgi.py
├── requirements.txt
├── templates/
├── static/
└── .gitignore
```
Environment Variables

Create a .env file locally:

MONGODB_URI=your_mongodb_atlas_connection_string
SECRET_KEY=your_secret_key
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.1-flash-lite-preview

Run Locally
1.Clone the repository:
git clone https://github.com/tanvie029-cpu/MindCare.git
cd MindCare
2.Create and activate a virtual environment:
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate
3.Install dependencies:
pip install -r requirements.txt
4.Start the app:
python app.py

Production start command (Render):
gunicorn app:app

Disclaimer

MindCare is an academic full-stack project created for wellness tracking and learning purposes. It is not a medical tool or a substitute for professional mental health care.
