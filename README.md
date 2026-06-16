# My AI Agent

A self-hosted autonomous software engineering agent designed to assist with coding, debugging, repository analysis, terminal automation, and development workflows.

## Overview

My AI Agent combines large language models with tool execution capabilities to perform software engineering tasks autonomously. The platform can analyze codebases, generate code, execute terminal commands, and assist with project development through an interactive web interface.

## Key Features

* Autonomous software engineering workflows
* Multi-LLM support
* Repository analysis and code generation
* Terminal command execution
* Browser-based user interface
* Docker deployment
* REST API integration
* Workspace management
* Real-time task monitoring

## Architecture

```text
User Interface
      │
      ▼
Frontend (React)
      │
      ▼
Backend API (FastAPI)
      │
      ├── Agent Runtime
      ├── Task Manager
      ├── LLM Providers
      └── Tool Execution Layer
              │
              ├── Terminal
              ├── File System
              └── Workspace Manager
```

## Technology Stack

### Backend

* Python
* FastAPI
* AsyncIO

### Frontend

* React
* TypeScript

### Infrastructure

* Docker
* Kubernetes Ready
* GitHub Actions

### AI Models

* OpenAI
* Anthropic Claude
* Google Gemini
* OpenRouter Compatible Models

## Installation

### Clone Repository

```bash
git clone https://github.com/var-13/my-ai-agent.git
cd my-ai-agent
```

### Build

```bash
docker compose up --build
```

### Access Application

```text
http://localhost:3000
```

## Project Structure

```text
frontend/          Frontend application
openhands/         Core agent runtime
server/            API services
containers/        Docker configuration
tests/             Automated tests
scripts/           Utility scripts
```

## Development Roadmap

* Enhanced autonomous planning
* Multi-agent collaboration
* Memory system improvements
* Advanced repository analysis
* Custom tool integrations
* Cloud deployment support

## License

This project includes modifications based on the OpenHands open-source project and follows the applicable license requirements.
git add README.md
git commit -m "Rewrite README"