# Tutora AI – AI-Based Personalized Learning Assistant

Tutora AI is an intelligent learning platform designed to provide personalized academic assistance using Artificial Intelligence. The application helps students learn more effectively by adapting to their learning pace, answering questions, organizing study materials, and recommending relevant learning resources.

The project aims to make education more interactive, accessible, and personalized through AI-driven assistance.

---

## Features

- AI-powered academic assistant
- Personalized learning recommendations
- Subject-wise learning modules
- Intelligent doubt resolution
- Learning progress tracking
- Quiz and assessment generation
- Study material organization
- User-friendly interface
- Secure authentication system
- Responsive design

---

## Technologies Used

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- Python
- FastAPI

### Database
- MongoDB

### AI & Machine Learning
- Python
- Large Language Models (LLMs)
- Prompt Engineering

### Development Tools
- Visual Studio Code
- Git
- GitHub

---

## System Architecture

```
Student
   │
   ▼
Frontend (HTML/CSS/JavaScript)
   │
   ▼
FastAPI Backend
   │
   ├── AI Module
   │       │
   │       ├── Personalized Recommendations
   │       ├── Doubt Resolution
   │       ├── Quiz Generation
   │       └── Learning Analysis
   │
   ▼
MongoDB Database
```

---

## Modules

### User Authentication
- Student registration
- Login
- Secure authentication

### Dashboard
- Personalized homepage
- Learning statistics
- Recent activities

### AI Tutor
- Ask academic questions
- Receive AI-generated explanations
- Subject-specific assistance

### Learning Recommendation
- Personalized study suggestions
- Adaptive content recommendations

### Quiz Generator
- AI-generated quizzes
- Instant evaluation
- Performance analysis

### Progress Tracker
- Learning history
- Completion percentage
- Performance insights

---

## Project Structure

```
Tutora-AI/
│
├── frontend/
│   ├── index.html
│   ├── dashboard.html
│   ├── login.html
│   ├── css/
│   ├── js/
│   └── assets/
│
├── backend/
│   ├── main.py
│   ├── routes/
│   ├── models/
│   ├── services/
│   └── database.py
│
├── ai/
│   ├── recommendation.py
│   ├── chatbot.py
│   ├── quiz_generator.py
│   └── learning_analysis.py
│
├── database/
│   └── mongodb_config.py
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

## Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/Tutora-AI.git
```

### Navigate to the project

```bash
cd Tutora-AI
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Start the FastAPI server

```bash
uvicorn main:app --reload
```

### Open the application

```
http://127.0.0.1:8000
```

---

## Future Enhancements

- Voice-based AI tutor
- Multi-language support
- OCR for handwritten notes
- PDF summarization
- AI-generated study plans
- Video lecture recommendations
- Gamification
- Mobile application
- Real-time collaboration
- Cloud deployment

---

## Skills Demonstrated

- Artificial Intelligence
- Prompt Engineering
- Python Development
- FastAPI
- MongoDB
- Frontend Development
- REST APIs
- Database Management
- Software Engineering
- Problem Solving

---

## Project Objectives

- Deliver personalized learning experiences
- Improve student engagement
- Provide instant academic assistance
- Enhance learning efficiency
- Support self-paced education
- Utilize AI to simplify complex concepts

---

## Contributors

**Chirantana K M**

Computer Science and Engineering

New Horizon College of Engineering

---

## License

This project is intended for educational and academic purposes.
