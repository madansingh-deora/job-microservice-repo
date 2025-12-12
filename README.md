# Job Microservices — Overview

**Purpose**  
This repository is an _overview_ for the distributed **Job Microservices** system. It does **not** contain the service source code itself. Instead, it documents the architecture, run & deployment guidance, and links to each service repository .

---

## Repositories (source code)
All source repositories are under **`madansingh-deora`** on GitHub:

- **Gateway / API gateway** — https://github.com/madansingh-deora/gatewayms  
- **Service Registry (Eureka)** — https://github.com/madansingh-deora/service-reg  
- **Company Service** — https://github.com/madansingh-deora/companyms  
- **Review Service** — https://github.com/madansingh-deora/reviewms  
- **Job Service** — https://github.com/madansingh-deora/jobms

> Note: Each service repo includes its own `README`, `Dockerfile`, and deployment/run instructions.

---

## What this repo contains
- High-level architecture (Mermaid diagram) — `docs/architecture.mmd`  
- Quickrun instructions & orchestration guidance — `docs/RUN_INSTRUCTIONS.md`  
- Docker Compose sample for local integration testing — `docker-compose.yml` (optional; use only if you want a single command local demo)  
- Postman/collection guidance — `docs/POSTMAN_README.md`  
- Kubernetes / production guidance (WIP) — `k8s/`  



## Quickstart —
> Two approaches: (A) use each service's provided Docker artifacts (recommended) or (B) build locally and run with Docker Compose.

### Option A — Run using published images (if available)
If images are available in a registry, you can edit `docker-compose.yml` to use the image tags and run:
```bash
docker-compose up -d
```

### Option B — Run locally from source (recommended for development)
1. Clone this repo and then clone all service repos as sibling folders:
```
parent-folder/
  job-microservices-overview/   <- this repo
  gatewayms/
  service-reg/
  companyms/
  reviewms/
  jobms/
```

2. From the overview repo root:
```bash
docker-compose up --build
```

3. Wait for services to register in Eureka:
- Eureka dashboard: http://localhost:8761  
- Gateway: http://localhost:8080  
- Job Service: http://localhost:8081  
- Company Service: http://localhost:8082  
- Review Service: http://localhost:8083  
- RabbitMQ Management: http://localhost:15672 (guest/guest)


---

## Contact
For access or questions, contact **Madansingh Deora** — `madansinghdeora10@gmail.com`.


