 <p align="center">
  <img src="docs/images/wonderkids-banner.png" alt="WonderKids English - Child-Safe AI Learning Chatbot" width="100%" />
</p>

<h1 align="center">🌟 WonderKids English</h1>

<p align="center">
  <strong>A Child-Safe AI English Learning Companion</strong>
</p>

<p align="center">
  An interactive, intelligent, and child-friendly English learning platform designed to make learning fun, engaging, and safe for young children.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-9.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/Angular-22-DD0031?style=for-the-badge&logo=angular&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL_Server-2022-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-Enabled-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tests-40%2F40%20Passing-success?style=flat-square" />
  <img src="https://img.shields.io/badge/E2E-23%20Scenarios-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" />
</p>

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#1-prerequisites)
  - [Local Development Setup](#2-local-development-setup)
  - [Docker Deployment](#3-docker-deployment)
  - [Hybrid Setup](#4-hybrid-setup)
- [How to Use the Application](#-how-to-use-the-application)
- [API Reference](#-api-reference)
- [Environment Configuration](#-environment-configuration)
- [Testing and Performance](#-testing-and-performance)
- [Troubleshooting](#-troubleshooting)
- [Cloud Deployment](#-cloud-deployment)
- [Security and Child Safety](#-security-and-child-safety)
- [Future Improvements](#-future-improvements)
- [License](#-license)

---

## 🎯 Project Overview

**WonderKids English** is a child-safe AI-powered conversational English learning application specifically designed for children under seven years old.

The platform combines interactive learning experiences, age-adaptive conversations, positive reinforcement, and safety-focused response handling to create an enjoyable English learning environment.

The application provides three developmental learning levels:

| Level | Learning Stage | Main Focus |
|---|---|---|
| L1 | Toddler Explorer | Colors, sounds, basic words |
| L2 | Early Learner | Phonics, vocabulary, simple phrases |
| L3 | Kinder Explorer | Simple sentences, storytelling, rhymes |

The application supports four interactive learning modes:

- 🎓 Learning Mode
- 💬 Conversation Mode
- 🎈 Engagement Mode
- 🧸 Support Mode

### Project Objectives

- Make English learning enjoyable for young children.
- Provide age-appropriate conversational experiences.
- Encourage learning through positive reinforcement.
- Support interactive vocabulary and pronunciation practice.
- Protect children's personal information.
- Provide a responsive and accessible user interface.

---

## ✨ Key Features

### 1. Developmental Learning Levels

**Level 1 – Toddler Explorer (Ages 3–4)**

- Basic colors and shapes.
- Animal sounds and recognition.
- Simple one- or two-word responses.
- Interactive visual learning.

**Level 2 – Early Learner (Ages 4–5)**

- Basic phonics and vocabulary.
- Word recognition and blending.
- Simple questions and answers.
- Short conversational phrases.

**Level 3 – Kinder Explorer (Ages 5–6)**

- Simple sentence formation.
- Storytelling activities.
- Rhyming words.
- Opposites and vocabulary development.

### 2. Four Interactive Learning Modes

**🎓 Learning Mode**

- Interactive micro-lessons.
- Educational quizzes.
- Vocabulary practice.
- Star-based rewards.
- Gentle hints for incorrect answers.

**💬 Conversation Mode**

- Friendly conversational practice.
- Age-appropriate vocabulary.
- Context-aware dialogue.
- Natural language interaction.

**🎈 Engagement Mode**

- Interactive riddles.
- Nursery rhymes.
- Educational games.
- Fun learning activities.

**🧸 Support Mode**

- Supportive responses when children express frustration or fear.
- Positive and encouraging language.
- Gentle conversational redirection.

### 3. Child Safety and Protection

- Personal Information Protection (PII Shield).
- Detection of potentially harmful requests.
- Safe conversational redirection.
- Positive reinforcement.
- Child-friendly response handling.

### 4. Audio and Accessibility

- Native Web Speech API integration.
- Text-to-speech functionality.
- Procedural sound effects using Web Audio API.
- Large touch-friendly buttons.
- Responsive child-friendly interface.

### 5. Progress Tracking

- Learning progress tracking.
- Topic proficiency records.
- Star-based achievement system.
- Learning streak tracking.
- Conversation session management.

### 6. Performance Monitoring

- Real-time response latency measurement.
- Server-side engine latency tracking.
- API response monitoring.
- Automated integration and end-to-end testing.

---

## 🏛 System Architecture

The application follows a three-tier architecture consisting of the Angular frontend, ASP.NET Core backend, and Microsoft SQL Server database.

### Architecture Diagram

```mermaid
graph TD

    subgraph Frontend["Frontend - Angular 22 SPA"]
        UI["Child-Friendly UI"]
        Avatar["Avatar Selection"]
        Speech["Web Speech API"]
        Modes["Learning Modes"]
        UI --> Avatar
        UI --> Speech
        UI --> Modes
    end

    subgraph Gateway["Nginx Reverse Proxy"]
        Nginx["Nginx Alpine"]
    end

    subgraph Backend["Backend - ASP.NET Core 9"]
        API["Chatbot & Learning Controllers"]
        Safety["ChildSafetyService"]
        Engine["RuleBasedChatbotEngine"]
        Context["ChatbotContextService"]
        Progress["LevelProgressionService"]
        Exception["GlobalExceptionHandler"]
        
        API --> Safety
        Safety --> Engine
        Engine --> Context
        Engine --> Progress
        API --> Exception
    end

    subgraph Database["Microsoft SQL Server"]
        DB[("ChildLearningChatbotDb")]
        Profiles["ChildProfiles"]
        Learning["LearningProgress"]
        Sessions["ConversationSessions"]
        Messages["ConversationMessages"]
        
        DB --> Profiles
        DB --> Learning
        DB --> Sessions
        DB --> Messages
    end

    Frontend -->|"HTTP REST"| Nginx
    Nginx -->|"API Proxy"| API
    API --> DB
```

### Architecture Workflow

1. The child interacts with the Angular application.
2. The frontend sends requests to the backend API.
3. Nginx forwards API requests to ASP.NET Core.
4. The backend processes incoming requests.
5. Child safety validation is performed.
6. The chatbot engine generates an appropriate response.
7. Conversation context and learning progression are managed.
8. Relevant information is persisted in SQL Server.
9. The response is returned to the frontend.
10. The frontend displays the response and supports speech playback.

---

## 🛠 Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Frontend | Angular 22 | User interface |
| Language | TypeScript 5.8 | Frontend development |
| Reactive Programming | RxJS 7.8 | Reactive data handling |
| Backend | ASP.NET Core 9.0 | REST API |
| Language | C# | Backend development |
| ORM | Entity Framework Core 9.0 | Database operations |
| Validation | FluentValidation 11.3 | Input validation |
| Database | Microsoft SQL Server 2022 | Data persistence |
| Testing | xUnit | Unit testing |
| Integration Testing | WebApplicationFactory | API integration testing |
| Mocking | Moq | Dependency mocking |
| Reverse Proxy | Nginx Alpine | Request routing |
| Containerization | Docker | Application deployment |
| Orchestration | Docker Compose | Multi-container deployment |
| CI/CD | GitHub Actions | Automated build and testing |
| Audio | Web Speech API | Speech synthesis |
| Sound | Web Audio API | Procedural sound effects |

---

## 📁 Project Structure

```text
AI-Power-Chatbot/
│
├── backend/
│   ├── Chatbot.API/
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   ├── Extensions/
│   │   ├── Configuration/
│   │   ├── appsettings.json
│   │   └── Program.cs
│   │
│   ├── Chatbot.Application/
│   │   ├── Services/
│   │   ├── Interfaces/
│   │   ├── DTOs/
│   │   └── Validators/
│   │
│   ├── Chatbot.Domain/
│   │   ├── Entities/
│   │   └── Enums/
│   │
│   ├── Chatbot.Infrastructure/
│   │   ├── Persistence/
│   │   ├── Repositories/
│   │   └── Migrations/
│   │
│   └── Chatbot.Tests/
│
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   ├── assets/
│   │   ├── environments/
│   │   └── styles/
│   ├── angular.json
│   └── package.json
│
├── docs/
│   └── images/
│       └── wonderkids-banner.png
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── docker-compose.yml
├── Dockerfile
├── e2e_test_suite.ps1
├── ChildLearningChatbot.sln
├── .gitignore
└── README.md
```

*Note: This is a logical overview of the project structure. Individual folders and files may vary according to the actual repository.*

---

## 🚀 Getting Started

Follow the instructions below to set up and run WonderKids English locally or through Docker.

### 1. Prerequisites

Make sure the following tools are installed on your computer.

| Software | Minimum Version | Verification Command |
|---|---|---|
| .NET SDK | 9.0.x | `dotnet --version` |
| Node.js | 20.x or later | `node -v` |
| npm | 10.x or later | `npm -v` |
| SQL Server | 2019 / 2022 | Check SQL Server Service |
| Docker Desktop | Latest | `docker --version` |
| Git | Latest | `git --version` |

### 2. Local Development Setup

This method runs the backend and frontend locally.

#### Step 1: Clone the Repository

```powershell
git clone <YOUR_GITHUB_REPOSITORY_URL>

cd AI-Power-Chatbot
```

#### Step 2: Configure SQL Server

Open:

`backend/Chatbot.API/appsettings.json`

Configure your database connection string.

**SQL Server Express:**

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.\\SQLEXPRESS;Database=ChildLearningChatbotDb;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true"
  }
}
```

**SQL Server LocalDB:**

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=ChildLearningChatbotDb;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true"
  }
}
```

**SQL Server Docker:**

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost,1433;Database=ChildLearningChatbotDb;User Id=sa;Password=YOUR_SECURE_PASSWORD;TrustServerCertificate=True;MultipleActiveResultSets=true"
  }
}
```

Never commit real database passwords or production credentials to GitHub.

#### Step 3: Restore .NET Tools

From the repository root:

```powershell
dotnet tool restore
```

#### Step 4: Apply Database Migrations

```powershell
dotnet ef database update --project backend/Chatbot.API --startup-project backend/Chatbot.API
```

This applies the existing Entity Framework Core migrations.

#### Step 5: Run Backend API

```powershell
cd backend/Chatbot.API

dotnet run --launch-profile http
```

Backend API:

```text
http://localhost:5000
```

OpenAPI Schema:

```text
http://localhost:5000/openapi/v1.json
```

Test the API:

```powershell
curl http://localhost:5000/api/v1/learninglevels
```

#### Step 6: Run Angular Frontend

Open another terminal.

```powershell
cd frontend
```

Install dependencies:

```powershell
npm install
```

Start the frontend:

```powershell
npm start
```

If PowerShell blocks npm scripts:

```powershell
npm.cmd install
npm.cmd start
```

Frontend URL:

```text
http://localhost:4200
```

---

### 3. Docker Deployment

Docker Compose provides a convenient way to run the application services together.

#### Step 1: Start Docker Desktop

Make sure Docker Desktop is installed and running.

#### Step 2: Navigate to Project Root

```powershell
cd AI-Power-Chatbot
```

#### Step 3: Start All Services

```powershell
docker compose up --build -d
```

#### Step 4: Verify Running Containers

```powershell
docker compose ps
```

### Docker Services

| Service | URL / Port | Technology |
|---|---|---|
| Frontend | `http://localhost:80` | Angular 22 + Nginx |
| Backend | `http://localhost:5000` | ASP.NET Core 9 |
| Database | `localhost:1433` | SQL Server 2022 |

### Useful Docker Commands

View logs:

```powershell
docker compose logs -f
```

View running containers:

```powershell
docker compose
