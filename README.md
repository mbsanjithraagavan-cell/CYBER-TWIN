# **CyberTwin**

## **AI-Powered Cybersecurity Digital Twin Platform using Agentic AI and Model Context Protocol (MCP)**

---

#  Catchy Summary

CyberTwin is an intelligent cybersecurity platform that combines **Agentic AI**, **Model Context Protocol (MCP)**, **Google Gemini**, and **Digital Twin technology** to simulate enterprise cyber environments, analyze security incidents, and recommend mitigation strategies. The platform uses multiple AI agents with memory, reasoning, and orchestration capabilities to provide context-aware cyber threat analysis and autonomous decision support for security operations.

---

#  Tech Stack

## Frontend

* React.js
* Vite
* HTML5
* CSS3
* JavaScript

## Backend

* Python
* FastAPI
* Uvicorn

## Artificial Intelligence

* Google Gemini API
* Agentic AI
* Model Context Protocol (MCP)
* Prompt Engineering
* Multi-Agent System

## Cybersecurity

* Digital Twin
* Threat Intelligence
* Incident Simulation
* AI Reasoning Engine

## Development Tools

* Visual Studio Code
* Git
* GitHub
* Postman

---

#  Prerequisites

Install the following software before running the project.

| Software              | Version        |
| --------------------- | -------------- |
| Python                | 3.11 or Above  |
| Node.js               | 20 or Above    |
| npm                   | Latest Version |
| Git                   | Latest Version |
| VS Code               | Recommended    |
| Google Gemini API Key | Required       |

---

#  Installation Steps

## Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CyberTwin.git
```

Move into the project folder.

```bash
cd CyberTwin
```

---

## Step 2: Backend Setup

Navigate to backend

```bash
cd backend
```

Create Virtual Environment

```bash
python -m venv venv
```

Activate Virtual Environment

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

Install Dependencies

```bash
pip install -r requirements.txt
```

Create an environment file named

```
.env
```

Example

```env
GEMINI_API_KEY=your_api_key

SECRET_KEY=your_secret_key
```

---

## Step 3: Frontend Setup

Open another terminal.

```bash
cd frontend
```

Install Packages

```bash
npm install
```

---

# Run Commands

## Run Backend

```bash
python main.py
```

or

```bash
uvicorn main:app --reload
```

---

## Run Frontend

```bash
npm run dev
```

---

# Access the Application

Frontend

```
http://localhost:5173
```

Backend

```
http://localhost:8000
```

Swagger Documentation

```
http://localhost:8000/docs
```

---

#  Project Structure

```
CyberTwin
│
├── backend
│   ├── agents
│   ├── digital_twin
│   ├── execution
│   ├── knowledge
│   ├── llm
│   ├── memory
│   ├── models
│   ├── orchestrator
│   ├── reasoning
│   ├── routes
│   ├── simulation
│   ├── app.py
│   ├── main.py
│   ├── requirements.txt
│   └── templates
│
├── frontend
│   ├── public
│   ├── src
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   └── index.html
│
├── docs
├── shared
├── simulation
├── README.md
└── .gitignore
```

---

# System Architecture

```
                       User
                        │
                        ▼
              React + Vite Frontend
                        │
                        ▼
                 FastAPI Backend
                        │
        ┌───────────────┼────────────────┐
        │               │                │
        ▼               ▼                ▼
   Agent Manager    Memory Module   Knowledge Base
        │               │                │
        └───────────────┼────────────────┘
                        ▼
                Reasoning Engine
                        │
                        ▼
            Model Context Protocol (MCP)
                        │
                        ▼
                Google Gemini LLM
                        │
                        ▼
          Digital Twin Simulation Engine
                        │
                        ▼
            Threat Analysis & Response
```

---

#  Key Features

* Agentic AI based cyber assistant
* Multi-Agent collaboration
* Digital Twin simulation environment
* Google Gemini integration
* Model Context Protocol (MCP)
* Long-term memory management
* Intelligent reasoning engine
* Cyber threat intelligence
* Incident simulation
* Threat mitigation recommendations
* Modular architecture
* REST API support
* Interactive React dashboard
* Scalable backend architecture

---

# Environment Variables

Create a file named

```
backend/.env
```

Example

```env
GEMINI_API_KEY=your_gemini_api_key

SECRET_KEY=your_secret_key

DATABASE_URL=your_database_url
```

> **Note:** Never commit the actual `.env` file to GitHub. Instead, include a `.env.example` file with placeholder values.

---

#  API Endpoints

| Method | Endpoint  | Description           |
| ------ | --------- | --------------------- |
| GET    | /         | Home API              |
| POST   | /simulate | Run Cyber Simulation  |
| POST   | /analyze  | Analyze Threat        |
| POST   | /chat     | AI Chat               |
| GET    | /docs     | Swagger Documentation |

---

# Workflow

```
User Request
      │
      ▼
Frontend Interface
      │
      ▼
FastAPI Backend
      │
      ▼
Orchestrator
      │
      ├── Memory
      ├── Knowledge
      ├── Reasoning
      ├── AI Agents
      │
      ▼
Google Gemini
      │
      ▼
Digital Twin
      │
      ▼
Threat Analysis
      │
      ▼
Recommendation
      │
      ▼
User Response
```

---

# Future Enhancements

* Real-time network monitoring
* SIEM integration
* Docker deployment
* Kubernetes deployment
* Multi-LLM support
* Retrieval-Augmented Generation (RAG)
* Voice-enabled AI assistant
* Autonomous incident response
* Cloud-native deployment
* Threat prediction using machine learning

---

#  Contributing

Contributions are welcome.

### Step 1

Fork the repository.

### Step 2

Create a feature branch.

```bash
git checkout -b feature-name
```

### Step 3

Commit your changes.

```bash
git commit -m "Added new feature"
```

### Step 4

Push the branch.

```bash
git push origin feature-name
```

### Step 5

Create a Pull Request.

---

# License

This project is licensed under the **MIT License**.

---

#  Author

**Raagavan**

**AI | Agentic AI | MCP | Cybersecurity | Digital Twin | Full Stack Developer**

---

#  Support

If you found this project useful, please consider giving it a ⭐ on GitHub.

---

## Recommendation

For a repository that will be **public** and viewed by recruiters or judges, add these sections above the summary to make it stand out:

* **Project Banner** (an image at the top)
* **Architecture Diagram**
* **Screenshots** (Home, Simulation, AI Chat, Threat Analysis)
* **Demo Video/GIF**
* **Badges** (Python, FastAPI, React, License, GitHub Stars, Last Commit)

This structure matches the style commonly seen in high-quality open-source and portfolio repositories.
