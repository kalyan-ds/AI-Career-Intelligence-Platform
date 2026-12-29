# 🚀 AI Career Intelligence Platform

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red)
![AI](https://img.shields.io/badge/AI-Powered-success)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![License](https://img.shields.io/badge/License-MIT-green)

An AI-powered career preparation platform that helps candidates:

✅ Analyze resumes

✅ Identify skill gaps

✅ Practice AI-generated interviews

✅ Get personalized feedback

✅ Track career readiness

✅ Generate interview reports & certificates

## Try a practice session

1. Use a sample résumé with personal details removed. Review the extracted skills and compare them with your target role.
2. Pick a role and difficulty. Answer one question by voice or text.
3. Review the feedback and use the progress dashboard to choose what to practice next.

Treat scores as practice feedback. They do not establish a candidate’s likelihood of being hired.

## 🌐 Live Demo

🚀 Try the application here:

https://ai-career-intelligence-platform-pilot.streamlit.app/

## 🏗️ System Architecture

```mermaid
flowchart TD

A[Resume Upload] --> B[Resume Parser]
B --> C[Skill Extraction]
C --> D[Resume Analysis]

D --> E[Interview Question Generator]
E --> F[AI Interview Simulator]

F --> G[Voice Interview Whisper]
F --> H[Answer Evaluation Engine]

H --> I[AI Feedback Generator]
I --> J[Performance Reports]

J --> K[Analytics Dashboard]
J --> L[Certificate Generator]

K --> M[Career Advisor]
M --> N[Roadmap Generator]
M --> O[Learning Resources]
```

Built with Python, Streamlit, NLP, Machine Learning, Whisper AI, and Sentence Transformers.
## 📸 Application Screenshots

### Dashboard

![Dashboard](screenshots/dashboard.png)

### Resume Analyzer

![Resume Analyzer](screenshots/resume_analyzer.png)

### Personalized Questions

![Resume Questions](screenshots/resume_questions.png)

### Interview Simulator

![Interview](screenshots/interview.png)

### Reports & AI Feedback

![Reports](screenshots/reports.png)

### Analytics Dashboard

![Analytics](screenshots/analytics.png)


# 🚀 AI Career Intelligence Platform

An AI-powered career preparation platform that helps candidates analyze resumes, identify skill gaps, practice interviews, receive AI-generated feedback, and track career readiness.

---

## 📌 Features

### 📄 Resume Analyzer

* Resume Upload (PDF, DOCX, TXT)
* Skill Extraction
* Resume Match Score
* Skill Gap Analysis
* AI Resume Summary
* Career Recommendations

### 🎤 AI Interview Simulator

* Dynamic Interview Questions
* Role-Based Questions
* Difficulty Levels
* Personalized Questions from Resume Skills
* Whisper Voice Interview Support

### 📊 AI Evaluation System

* Semantic Answer Scoring
* Communication Score
* Overall Performance Score
* Hiring Probability Prediction
* AI Follow-Up Questions
* AI Interview Summary

### 🧠 Career Advisor

* Career Readiness Assessment
* Skill Gap Detection
* Learning Roadmaps
* Learning Resources

### 📈 Analytics Dashboard

* Performance Metrics
* Progress Tracking
* Skill Radar Chart
* Interview History Analysis

### 🏆 Certificate Generator

* Downloadable PDF Interview Certificate

### 📊 Admin Dashboard

* Interview Statistics
* Performance Overview
* Candidate Analytics

---

## 🛠 Tech Stack

### Frontend

* Streamlit

### Backend

* Python

### Data Processing

* Pandas
* NumPy

### Machine Learning & AI

* Sentence Transformers
* Scikit-Learn
* Whisper
* PyTorch

### Visualization

* Matplotlib

### Database

* SQLite

### Document Processing

* PyPDF2
* python-docx
* ReportLab

---

## 📂 Project Structure

```text
AI-Career-Intelligence-Platform/

├── app/
│   ├── pages/
│   ├── utils/
│   └── app.py
│
├── assets/
├── data/
├── reports/
├── models/
├── notebooks/
│
├── interview_history.db
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/kalyan-ds/AI-Career-Intelligence-Platform.git
cd AI-Career-Intelligence-Platform
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Run the application:

```bash
python -m streamlit run app/app.py
```

---

## 🎯 Supported Roles

* Data Scientist
* AI Engineer
* Machine Learning Engineer
* Data Analyst

---

## 📈 Key Highlights

* Resume-Based Interview Questions
* AI Career Advisor
* Voice Interview with Whisper
* AI Feedback Engine
* Skill Gap Analysis
* Hiring Probability Prediction
* Interactive Analytics Dashboard
* Interview Completion Certificate

---

## 🚀 Future Enhancements

* LLM-Based Answer Evaluation
* Multi-Language Interviews
* Online Deployment
* User Authentication
* Recruiter Dashboard
* Cloud Database Integration

---

## 👨‍💻 Author

Developed as an AI-powered Career Intelligence and Interview Preparation Platform using Python, Streamlit, Machine Learning, and Generative AI concepts.
