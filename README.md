# 🎙️ AI Interviewer

**Practise a job interview built around your resume and target role, then get a scorecard showing what to improve.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open_App-2563eb?style=for-the-badge)](https://prem-ai-interviewer.streamlit.app/)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Groq-F55036)
![Beyond Presence](https://img.shields.io/badge/Video_Avatar-Beyond_Presence-0f172a)

🔗 **Live app:** https://prem-ai-interviewer.streamlit.app/
⚡ **Try it without an account:** [open the guest demo](https://prem-ai-interviewer.streamlit.app/?view=interview&demo=1)

---

## 📖 About the project

Candidates often don't know which questions to expect, how interviewers will ask about their projects, or where their answers fall short.

**AI Interviewer** is a web app for students, fresh graduates and job seekers. You enter your name and target role and upload your resume. An AI writes three questions for you, you answer them by typing, and you receive a detailed scorecard. A short video interview with a talking AI avatar is also available as a demo.

## ✨ Features

- **Resume-based questions:** one about the role, two about your projects, experience or skills.
- **Text mode:** type your answers to the three personalised questions.
- **Video mode (demo):** speak with an AI avatar interviewer for up to 3 minutes. It currently asks two fixed questions.
- **AI scorecard:**
  - Interview score out of 100
  - Resume fit for the role, as a percentage
  - A score out of 10, a summary and missing points for each question
  - Skills missing from your resume
  - One project idea to strengthen your resume
- **Accounts or guest access:** sign up and log in, or use the guest demo.
- **Helpful error handling:** clear messages for unreadable PDFs, AI failures and used-up avatar minutes.

## 🔄 How it works

```mermaid
flowchart TD
    A[Landing page] --> B[Sign up, log in or guest demo]
    B --> C[Enter name and job role]
    C --> D[Upload resume PDF]
    D --> E[Groq writes 3 questions]
    E --> F{Choose a mode}
    F -->|Text| G[Type your answers]
    F -->|Video| H[Talk to the AI avatar]
    G --> I[Groq scores the interview]
    H --> I
    I --> J[Scorecard]
```

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| Language | Python |
| Web interface | Streamlit, with custom HTML and CSS |
| LLM | Groq API (`openai/gpt-oss-120b`), structured JSON output |
| Video avatar | Beyond Presence API |
| PDF text extraction | pypdf |
| Accounts | SQLite, with salted PBKDF2-SHA256 password hashing |
| Hosting | Streamlit Community Cloud |

## 📂 Project structure

```text
Ai_Interviewer/
├── app.py              # Interview screens and app flow
├── landing.py          # Landing page
├── auth.py             # Sign up, log in and guest demo
├── ai_helpers.py       # Question generation and scoring (Groq)
├── avatar.py           # Video interviewer and transcripts (Beyond Presence)
├── utils.py            # API keys, PDF reading, text cleaning
├── requirements.txt    # Dependencies
├── .env.example        # Sample environment variables
├── .streamlit/         # Theme and upload settings
└── PRD.md              # Product requirements document
```

## 🚀 Run it locally

**You need:** Python 3.10+, a [Groq API key](https://console.groq.com/keys) and, for video mode, a [Beyond Presence API key](https://bey.dev).

```bash
# 1. Clone the repository
git clone https://github.com/Premkumar3406/Ai_Interviewer.git
cd Ai_Interviewer

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Create your .env file
cp .env.example .env             # Windows: copy .env.example .env

# 5. Start the app
streamlit run app.py
```

Add your keys to `.env`:

```env
GROQ_API_KEY="your_groq_key"
BEY_API_KEY="your_beyond_presence_key"
```

When deploying on Streamlit Community Cloud, add the same two keys under **App settings → Secrets**.

## 🔐 Privacy and security

- API keys are read from environment variables or Streamlit secrets and are excluded from Git.
- Your resume text (up to 6,000 characters) is sent to Groq to create questions and score answers. The app does not save it to its database.
- In video mode, your name, role and spoken answers are processed by Beyond Presence.
- Passwords are stored only as salted hashes.
- Resume and answer text are treated as data, to reduce the risk of prompt injection.

## ⚠️ Current limitations

- Video mode asks fixed demo questions, but scoring is based on the three personalised ones. **Use text mode for an accurate score.**
- Video mode depends on the free Beyond Presence minutes available each month.
- Scanned (image-only) PDFs are not supported. The maximum upload size is 5 MB.
- Accounts are kept in a local SQLite file, so they may be lost when the hosted app restarts or redeploys.
- AI scores are for practice only and do not predict hiring results.

## 🗺️ Roadmap

- [ ] Ask the personalised questions in video mode
- [ ] Persistent database for accounts and interview history
- [ ] Downloadable PDF scorecard
- [ ] Difficulty levels and a choice of question count
- [ ] OCR support for scanned resumes

## 👨‍💻 Author

**Premkumar** · [GitHub @Premkumar3406](https://github.com/Premkumar3406)

---

⭐ If you find this project useful, please give it a star!
