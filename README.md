# Minimal AI Meeting Assistant

A minimal, educational, and production-oriented AI Meeting Assistant built step-by-step using AI-assisted development and vibe coding techniques.

This repository accompanies the development series published on **MeetingNotesAI.org**, where every feature, architectural decision, and implementation milestone is documented from the initial idea through production readiness.

The goal of this project is simple:

> Build a practical AI Meeting Assistant using modern AI technologies while keeping the architecture understandable, maintainable, and extensible.

---

# Features

## Meeting Processing

* Audio upload
* Meeting recording management
* Whisper-based transcription
* Transcript storage

## AI Meeting Intelligence

* GPT-powered meeting summaries
* Action item extraction
* Decision extraction
* Meeting insights generation

## Knowledge Management

* Full-text meeting search
* Cross-meeting discovery
* Retrieval-Augmented Generation (RAG)
* Meeting chat assistant

## Analytics

* Meeting analytics dashboards
* Action tracking metrics
* Decision tracking metrics
* Usage analytics

## Integrations

* Slack notifications
* Microsoft Teams integration
* Workflow automation

## Enterprise Features

* Authentication
* User management
* Role-based access control
* Multi-tenancy
* GDPR compliance
* Enterprise security controls

## Platform Operations

* Background job processing
* Monitoring and observability
* Cost tracking
* AI quality evaluation
* Scalability optimization
* Production hardening

---

# Technology Stack

## Backend

* FastAPI
* Python 3.12+
* SQLAlchemy
* Alembic

## Database

* PostgreSQL

## AI Services

* OpenAI GPT Models
* OpenAI Whisper

## Search

* PostgreSQL Full-Text Search

## RAG

* pgvector
* OpenAI Embeddings

## Background Processing

* Celery
* Redis

## Deployment

* Docker
* Docker Compose

## Frontend

* React
* TypeScript

---

# High-Level Architecture

```text
Users
   │
   ▼
Frontend (React)
   │
   ▼
FastAPI Backend
   │
   ├── Authentication
   ├── Meeting Uploads
   ├── Transcription
   ├── Summarization
   ├── Action Extraction
   ├── Decision Extraction
   ├── Search
   ├── RAG Assistant
   ├── Analytics
   └── Integrations
   │
   ▼
PostgreSQL + pgvector
   │
   ▼
OpenAI Services
```

---

# Project Structure

```text
backend/
│
├── app/
│   ├── api/
│   ├── services/
│   ├── models/
│   ├── schemas/
│   ├── database/
│   ├── auth/
│   └── core/
│
├── alembic/
│
├── tests/
│
├── requirements.txt
│
└── main.py

frontend/
│
├── src/
│
├── components/
│
├── pages/
│
├── services/
│
└── package.json

docker/
│
├── backend/
├── frontend/
└── postgres/
```

---

# Core Services

## meeting_service.py

Handles:

* Meeting creation
* File management
* Metadata storage

---

## transcription_service.py

Handles:

* Whisper transcription
* Transcript generation
* Transcript storage

---

## summary_service.py

Handles:

* GPT summarization
* Executive summaries
* Meeting insights

---

## action_service.py

Handles:

* Action extraction
* Ownership detection
* Due date extraction

---

## decision_service.py

Handles:

* Decision detection
* Agreement tracking
* Decision summaries

---

## search_service.py

Handles:

* Full-text search
* Meeting retrieval
* Search ranking

---

## rag_service.py

Handles:

* Context retrieval
* Embedding search
* AI-powered meeting chat

---

## analytics_service.py

Handles:

* Meeting analytics
* KPI generation
* Dashboard metrics

---

## auth_service.py

Handles:

* Authentication
* Authorization
* JWT management

---

## compliance_service.py

Handles:

* GDPR workflows
* Audit logging
* Data retention
* Data export
* Data deletion

---

## performance_service.py

Handles:

* Caching
* Query optimization
* Performance monitoring

---

# Local Development

## Clone Repository

```bash
git clone https://github.com/yourusername/minimal-ai-meeting-assistant.git

cd minimal-ai-meeting-assistant
```

---

## Create Python Environment

```bash
python -m venv .venv
```

Windows

```bash
.venv\Scripts\activate
```

Linux / macOS

```bash
source .venv/bin/activate
```

---

## Install Backend Dependencies

```bash
pip install -r requirements.txt
```

---

## Configure Environment Variables

Create:

```text
backend/.env
```

Example:

```env
OPENAI_API_KEY=your_api_key

DATABASE_URL=postgresql://postgres:postgres@localhost:5432/meetings

SECRET_KEY=replace_with_random_secret

REDIS_URL=redis://localhost:6379
```

---

## Start Backend

```bash
cd backend

uvicorn main:app --reload
```

Backend:

```text
http://localhost:8000
```

Swagger UI:

```text
http://localhost:8000/docs
```

---

## Start Frontend

```bash
cd frontend

npm install

npm run dev
```

Frontend:

```text
http://localhost:5173
```

---

# Docker Deployment

Build and run:

```bash
docker compose up -d
```

Stop:

```bash
docker compose down
```

---

# Development Roadmap

Completed milestones:

* Project Vision
* MVP Definition
* Technology Selection
* System Architecture
* Database Design
* FastAPI Foundation
* Audio Uploads
* Whisper Integration
* GPT Summaries
* Action Extraction
* Decision Extraction
* Full-Text Search
* RAG Assistant
* Analytics Dashboards
* Slack Integration
* Teams Integration
* Cloud Deployment
* Authentication
* Background Jobs
* Monitoring
* Multi-Tenancy
* Cost Tracking
* AI Quality Evaluation
* GDPR Compliance
* Scalability Optimization
* Production Hardening

---

# Learning Objectives

This repository is designed to help developers learn:

* FastAPI
* OpenAI APIs
* Whisper
* RAG systems
* Vector databases
* PostgreSQL
* SaaS architecture
* AI application development
* Enterprise security
* Production deployment

---

# Contributing

Contributions are welcome.

Possible contribution areas:

* Bug fixes
* UI improvements
* Additional integrations
* Performance optimizations
* Documentation enhancements
* Testing improvements

Please open an issue before submitting major architectural changes.

---

# Disclaimer

This project is intended for educational purposes and as a reference architecture for building AI-powered meeting applications.

Before using in production environments, perform:

* Security reviews
* Compliance reviews
* Infrastructure validation
* Load testing
* Cost analysis

---

# License

MIT License

Feel free to use, modify, and learn from this project.

---

# Related Resources

* MeetingNotesAI.org
* OpenAI API Documentation
* FastAPI Documentation
* PostgreSQL Documentation
* pgvector Documentation
* Docker Documentation

---

## Built with AI-Assisted Development

This project demonstrates how modern AI tools can accelerate software architecture, implementation, documentation, testing, and operational planning while maintaining engineering best practices.

From the first prompt to production readiness, every major milestone was explored using AI-assisted development workflows.

