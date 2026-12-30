# Payment-App — Microservices CI/CD & Observability Stack

An end-to-end containerized microservices payment application deployed on AWS EC2 with an automated GitHub Actions CI/CD pipeline, dual-registry artifact storage (Docker Hub + private Sonatype Nexus), static code analysis (SonarQube), metrics/alerting (Prometheus + Grafana), and centralized logging (ELK Stack).

---

## Architecture Overview

All **16 containers** run orchestrated on an AWS EC2 instance (`Ubuntu`, 8 GiB RAM + 4 GiB swap):

* **Application Layer**
  * `payment-app-auth-service-1`: FastAPI authentication microservice (`uvicorn`)
  * `payment-app-payment-service-1`: FastAPI payment microservice (`uvicorn`)
  * `payment-app-frontend-1`: Web frontend served via Nginx (`4200:80`)
  * `payment-app-nginx-1`: Reverse proxy / API gateway (`80:80`)
* **Data Layer**
  * `mongodb`: Primary database (`27017:27017`)
  * `redis`: Caching / session store (`6379:6379`)
* **CI/CD & Artifact Tooling**
  * `sonarqube`: Static code analysis & quality gates (`9000:9000`)
  * `nexus`: Private Sonatype Nexus 3 Docker registry (UI: `8081`, Docker connector: `8082`)
* **Monitoring & Alerting**
  * `prometheus`: Metrics scraper (`9090:9090`)
  * `grafana`: Dashboards & visualization (`3000:3000`)
  * `node-exporter`: Host OS/hardware metrics (`9100:9100`)
  * `cadvisor`: Container CPU/memory/network metrics (`8080:8080`)
  * `alertmanager`: Alert routing (`9093:9093`)
* **Centralized Logging (ELK Stack)**
  * `elasticsearch`: Log storage & indexing (`9200:9200`)
  * `logstash`: Log ingestion & processing (`5044`, `9600`)
  * `payment-app-kibana-1`: Log search & visualization (`5601:5601`)

---

## CI/CD Pipeline (`payment-cicd.yml`)

Triggered automatically on every push to `master` (**~2m 49s** end-to-end):

1. **Parallel Static Analysis (`SonarQube`)**
   * `sonarqube-backend`: Scans backend services (`payment-app-backend`)
   * `sonarqube-frontend`: Scans frontend (`payment-app-frontend`)
2. **Matrix Build & Push (`docker/build-push-action@v6`)**
   * Builds `backend-auth`, `backend-payment`, and `frontend` in parallel
   * Tags each image with both `${{ github.sha }}` and `latest`
   * Pushes to **Docker Hub** (`akshaykrishna2810/*`) and **private Sonatype Nexus** (`<EC2_HOST>:8082/payment-app/*`)
3. **Deploy to EC2 (`deploy-ec2`)**
   * Connects via SSH, pulls latest code, runs `docker compose up -d --build`, and restarts Prometheus

---

## Repository Structure

.
├── .github/workflows/
│   └── payment-cicd.yml        # GitHub Actions CI/CD workflow
├── backend/
│   ├── auth_service/           # Auth FastAPI service + Dockerfile
│   ├── payment_service/        # Payment FastAPI service + Dockerfile
│   └── common/                 # Shared backend modules
├── frontend/                   # Frontend UI + Dockerfile
└── docker-compose.yml          # Multi-container orchestration
