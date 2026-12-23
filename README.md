<!-- HEADER: name, one-line role, contact links -->
<div align="center">

# Owais Shaikh

**AI/ML Engineer focused on LLM applications**

I build LLM-powered backends in Python: validated outputs, safe actions, tested code.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/mohammed-owais-shaikh-ai/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:owais.shaikh.ml.engineer@gmail.com)

</div>

<!-- ABOUT: current role, current focus, location -->
- **Now:** Junior AI/ML Engineer at Fidar Imex, Mumbai
- **Building:** [AI Manager](https://github.com/Owais-Ml-Dev/AI_Manager), a task manager you talk to in plain language
- **Learning next:** RAG, LLM evaluation and AI agents

<!-- FEATURED PROJECT: diagram renders natively on GitHub -->
## Featured: AI Manager

An assistant backend where the LLM only interprets the request. Python validates it, and nothing is written until the user confirms.

```mermaid
flowchart LR
    A[User message] --> B[Gemini<br/>intent to JSON]
    B --> C[Pydantic<br/>validation]
    C -->|details missing| D[Ask a follow-up]
    D --> A
    C -->|read-only| G[Answer]
    C -->|change| E[User confirms]
    E --> F[(PostgreSQL)]
    F --> G
    R[(Redis<br/>conversation state)] -.-> C
```

<!-- Collapsible sections: click to expand -->
<details>
<summary><b>How it works</b></summary>
<br/>

- **Reliability:** falls back across three Gemini models when one runs out of quota, with timeouts and retries
- **Conversation:** multi-turn state in Redis, with follow-up questions, task selection and confirmation
- **Backend:** async FastAPI, SQLAlchemy, Alembic migrations and JWT verification
- **Features:** recurring tasks, time-zone-aware reminders, push notifications and analytics
- **Status:** backend built and tested; Android app and deployment are next

</details>

<!-- OTHER PROJECTS -->
## More projects

| Project | What it does | Built with |
| :--- | :--- | :--- |
| [GPT-Style Transformer](https://github.com/Owais-Ml-Dev/GPT-built-from-Scratch) | GPT-2 architecture coded in PyTorch, loaded with pretrained 124M weights and instruction fine-tuned on 40,000 samples | PyTorch, tiktoken |
| [Speech Emotion Recognition](https://github.com/Owais-Ml-Dev/Speech-Emotion-Recognition-with-librosa) | Compares CNN and LSTM models across four public speech datasets | TensorFlow, Librosa |

<details>
<summary><b>Earlier work</b></summary>
<br/>

- [Drowsiness Detection](https://github.com/Owais-Ml-Dev/Drowsiness-Detection-System): webcam eye-state monitoring with audio alerts
- [Attendance System](https://github.com/Owais-Ml-Dev/Attendance_System): face recognition attendance synced to Firebase
- [Movie Recommender](https://github.com/Owais-Ml-Dev/Movie-Recomendation-System-): content-based recommendations using cosine similarity

</details>

<!-- STACK: only tools that appear in the repositories -->
## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

<!-- BACKGROUND: education, awards, certificates -->
<details>
<summary><b>Education and achievements</b></summary>
<br/>

- **BTech, Computer Science (AI & ML)**, M. H. Saboo Siddik College of Engineering, 2025, CGPI 8.44
- **Smart India Hackathon 2023, Grand Finalist:** led a team of six building sign-language-to-speech gloves ([certificate](https://drive.google.com/file/d/1aAw4brjEdgk7V-FAcAVVH7JtOih5kpQw/view))
- **CIIA National Competition, 2nd Runner-Up:** led a team of four building a legal document automation platform ([certificate](https://drive.google.com/file/d/1UBc7V9H57dBHvH4cNDfI0Xs84NKO-uLJ/view))
- **Supervised Machine Learning**, DeepLearning.AI ([certificate](https://coursera.org/share/6fc2caaafbe5025d0a9ce586ebe9ec89))

</details>

<!-- ACTIVITY: image made daily by .github/workflows/snake.yml; switches with light/dark theme -->
<div align="center">
<br/>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Owais-Ml-Dev/Owais-Ml-Dev/output/github-snake-dark.svg" />
  <img alt="Contribution graph animation" src="https://raw.githubusercontent.com/Owais-Ml-Dev/Owais-Ml-Dev/output/github-snake.svg" />
</picture>
</div>
