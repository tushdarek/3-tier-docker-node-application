# 🚀 3-Tier React Application with Docker

A production-ready 3-tier web application built with:

- ⚛ React (Frontend)
- 🟢 Node.js + Express (Backend API)
- 🐘 PostgreSQL (Database)
- 🐳 Docker & Docker Compose

---

## 🏗 Architecture

![Architecture](images/architecture.png)

### Application Flow

Browser → Frontend → Backend API → PostgreSQL Database

---

## 📸 Application Preview

### 🖥 Frontend UI
![App Home](images/Home.png)

### 🔗 API Response
![API Response](images/api-response.png)

### 🐳 Running Containers
![Docker Containers](images/docker-containers.png)

---

## 🛠 Tech Stack

- React
- Node.js
- Express
- PostgreSQL
- Docker
- Docker Compose
- Nginx

---

## ⚙️ How It Works

- React app is built using multi-stage Docker build.
- Nginx serves optimized static files.
- Backend connects to PostgreSQL using Docker network.
- Database data is stored in Docker volume for persistence.

---

## 🚀 Run Locally

### 1️⃣ Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/3tier-react-docker.git
cd 3tier-react-docker
```

### 2️⃣ Start Application

```bash
docker compose up --build
```

Or in background:

```bash
docker compose up -d --build
```

---

## 🌍 Access Application

Open in browser:

```
http://localhost
```

If deployed on AWS EC2:

```
http://YOUR_PUBLIC_IP
```

---

## 🐳 Docker Services

| Service  | Port | Description |
|----------|------|------------|
| Frontend | 80   | React + Nginx |
| Backend  | 5000 | Node API |
| Database | 5432 | PostgreSQL |

---

## 🔐 Environment Variables

Backend uses:

```
DB_HOST=db
DB_USER=postgres
DB_PASS=postgres
DB_NAME=mydatabase
DB_PORT=5432
```

---

## 📦 Docker Commands

Stop containers:

```bash
docker compose down
```

Remove volumes:

```bash
docker compose down -v
```

Check logs:

```bash
docker compose logs
```

---

## 📌 Future Improvements

- Add HTTPS with SSL
- Add CI/CD pipeline
- Add Nginx reverse proxy
- Use .env file for secrets
- Deploy with Docker Swarm or Kubernetes

---

## 👨‍💻 Author
Tushar Darekar

---

Github Repo : 