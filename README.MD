# Week 2 Assignment: Docker Basics Lab — Containers, Volumes & Networking

This project demonstrates container-first development on a laptop using **Docker Desktop, VS Code, Python, and GitHub Copilot**.  
We build a **FastAPI microservice**, containerize it, connect it to a **Postgres database**, persist data with a **named volume**, and demonstrate **observability, persistence, and scaling**.

---

## 🚀 Objectives

- Author a minimal API with FastAPI and containerize it using a **slim, non-root Dockerfile**.
- Provision a **two-service stack** (API + Postgres) with Docker Compose on a private network.
- Persist DB state using a **named volume** and verify it survives restarts.
- Add a **/health endpoint** and structured JSON logs for observability.
- Scale API horizontally (`--scale api=3`) and discuss trade-offs.
- Reflect on GitHub Copilot usage and manual edits.

---

## 📂 Project Structure

├── app.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
└── README.md

---

## ⚙️ Tools & Versions

- **Python:** 3.11-slim
- **FastAPI:** 0.115.0
- **Uvicorn:** 0.30.6
- **Postgres:** 16
- **Docker Compose:** v2.x

---

## 🛠 Build & Run Steps

1. Clone the repo:

   ```bash
   git clone <your_repo_url>
   cd <repo_name>


Build and start services:

docker compose up -d

Verify API health:

curl -shttp://localhost:8000/health

Output:

{"status":"ok"}

📡 Observability

Logs are structured JSON:

{"event":"health","ok":true}

To view logs:

docker compose logs -f api

💾 Volume Persistence Demo

Create a table and insert a row:

docker exec -it $(docker ps -qf "name=_db_") psql -U app -d appdb -c "CREATE TABLE notes(id SERIAL PRIMARY KEY, msg TEXT);"
docker exec -it $(docker ps -qf "name=_db_") psql -U app -d appdb -c "INSERT INTO notes(msg) VALUES ('hello volume');"

Restart the DB:

docker compose restart db

Query data (should persist):

docker exec -it $(docker ps -qf "name=_db_") psql -U app -d appdb -c "SELECT * FROM notes;"

📈 Scaling Demo
docker compose up -d --scale api=3
docker compose ps

API is stateless, so scaling is safe.

Trade-off: more replicas mean more DB connections → must manage pooling in production.
