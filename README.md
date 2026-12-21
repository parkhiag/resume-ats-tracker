# End-to-End Resume ATS Tracker

Live Project link : https://resume-ats-tracker-4vxqhjco8sk3howxwt3nbj.streamlit.app/

**End-to-End Resume ATS Tracker** is an interactive web application that evaluates resumes for Applicant Tracking System (ATS) compatibility. It provides automated scoring and feedback on formatting, keywords, and technical skills, helping candidates optimize their resumes.

## Key Features

- Analyze resumes for ATS compatibility using AI (Groq LLM, via the OpenAI-compatible Groq API)
- Automated scoring of formatting, keyword usage, and technical skills
- User-friendly interface built with Streamlit
- Quick, actionable recommendations to improve resume quality

## Tech Stack

- **Python**
- **Streamlit** for the frontend
- **Groq LLM** for AI-based resume analysis
- **REST API** for backend AI communication

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/parkhiag/resume-ats-tracker.git
   ```
2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
3. **Add your API key in a .env file**
   ```bash
   GROQ_API_KEY=your_groq_api_key
   ```
4. **Run the app**
   ```bash
   streamlit run app.py
   ```
