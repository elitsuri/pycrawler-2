# PyCrawler 2

> Python async web crawler with link graph, content extraction, and export

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Python, Django, MySQL, Celery

## 🏗️ Architecture
Backend service with Python, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/pycrawler-2
cd pycrawler-2

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
