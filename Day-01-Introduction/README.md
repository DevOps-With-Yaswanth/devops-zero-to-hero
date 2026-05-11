# 🚀 Day 1 — Introduction to DevOps

---

# 📌 Agenda

- Introduction to DevOps
- Why DevOps?
- Traditional SDLC
- Problems in Traditional Model
- What is Agile?
- DevOps Lifecycle
- CI/CD Introduction
- Common DevOps Tools
- DevOps Roadmap
- Course Structure

---

# 🌍 What is DevOps?

DevOps is a combination of:

```text
Dev  +  Ops
```

- **Dev** → Development Team
- **Ops** → Operations Team

DevOps is a culture and set of practices that improves collaboration between development and operations teams.

---

# 🎯 Main Goal of DevOps

✅ Faster software delivery  
✅ Automation  
✅ Better collaboration  
✅ Continuous deployment  
✅ Reduced failures  
✅ Faster recovery  
✅ High availability

---

# 🏢 Traditional Software Development Model

Before DevOps:

```text
Developer Team  --->  Testing Team  --->  Operations Team
```

Each team worked separately.

---

# 🔻 Traditional Workflow Diagram

```mermaid
flowchart LR

A[Development Team] --> B[Testing Team]
B --> C[Operations Team]
```

---

# ❌ Problems in Traditional Model

## Common Problems

- Slow deployments
- Manual work
- Human errors
- Communication gaps
- Late bug detection
- Long release cycles
- Environment mismatch

---

# 🔥 Real-Time Problem Example

Developer says:

```text
"It works on my machine."
```

Operations team says:

```text
"It is not working in production."
```

Why?

Because:
- different environments
- manual configuration
- dependency issues

---

# ⚡ What is Agile?

Agile is a software development methodology focused on:

- Faster delivery
- Continuous feedback
- Small releases
- Customer collaboration

---

# 🔄 Traditional vs Agile vs DevOps

| Traditional | Agile | DevOps |
|---|---|---|
| Slow Releases | Faster Development | Faster Development + Deployment |
| Manual Testing | Iterative Testing | Continuous Automation |
| Separate Teams | Better Collaboration | Unified Workflow |
| Long Release Cycle | Short Sprint Cycle | Continuous Delivery |

---

# 🚀 DevOps Lifecycle

```mermaid
flowchart LR

A[Plan] --> B[Develop]
B --> C[Build]
C --> D[Test]
D --> E[Release]
E --> F[Deploy]
F --> G[Operate]
G --> H[Monitor]
H --> A
```

---

# 📖 Explanation of DevOps Lifecycle

## 1️⃣ Plan
Requirement gathering and planning.

Tools:
- Jira
- Confluence

---

## 2️⃣ Develop
Developers write code.

Tools:
- VS Code
- IntelliJ
- Git

---

## 3️⃣ Build
Application build process.

Tools:
- Maven
- Gradle
- npm

---

## 4️⃣ Test
Automated testing.

Tools:
- Selenium
- JUnit

---

## 5️⃣ Release
Preparing application for deployment.

---

## 6️⃣ Deploy
Deploying applications to servers/cloud.

Tools:
- Docker
- Kubernetes
- Jenkins

---

## 7️⃣ Operate
Application runs in production.

---

## 8️⃣ Monitor
Monitor application health and logs.

Tools:
- Prometheus
- Grafana

---

# 🔁 What is CI/CD?

# CI → Continuous Integration

Developers continuously merge code into a shared repository.

Benefits:
- Early bug detection
- Faster integration
- Better code quality

---

# CD → Continuous Delivery / Deployment

Automatically deploy applications using pipelines.

Benefits:
- Faster releases
- Reduced manual work
- Reliable deployments

---

# 🔄 CI/CD Pipeline Diagram

```mermaid
flowchart LR

A[Developer Code] --> B[GitHub]
B --> C[CI Pipeline]
C --> D[Build]
D --> E[Test]
E --> F[Docker Image]
F --> G[Kubernetes Deployment]
```

---

# 🧰 Common DevOps Tools

| Category | Tools |
|---|---|
| Version Control | Git, GitHub |
| CI/CD | Jenkins, GitHub Actions |
| Containers | Docker |
| Orchestration | Kubernetes |
| Cloud | AWS |
| IaC | Terraform |
| Monitoring | Prometheus, Grafana |

---

# ☁️ Why Cloud is Important in DevOps?

Cloud platforms provide:

- Scalability
- High availability
- Automation
- Faster infrastructure provisioning

Popular Cloud Providers:
- AWS
- Azure
- GCP

---

# 🐳 Why Docker?

Docker helps package applications with dependencies.

Benefits:
- Same environment everywhere
- Lightweight
- Fast deployments

---

# ☸️ Why Kubernetes?

Kubernetes helps manage containers at scale.

Features:
- Auto scaling
- Self healing
- Load balancing
- High availability

---

# 📚 Updated 12-Week Course Structure

| Week | Topics |
|---|---|
| Week 1 | DevOps + Linux Fundamentals |
| Week 2 | Shell Scripting |
| Week 3 | Git & GitHub |
| Week 4 | Docker |
| Week 5 | CI/CD (Jenkins + GitHub Actions) |
| Week 6 | Kubernetes Basics |
| Week 7 | Advanced Kubernetes |
| Week 8 | AWS Cloud |
| Week 9 | Terraform |
| Week 10 | Monitoring & Logging |
| Week 11 | GitOps + ArgoCD + Helm |
| Week 12 | Final Real-Time Project |

---

# 🎯 Final Outcome of This Course

By the end of this course, students will be able to:

✅ Work confidently in Linux servers  
✅ Build CI/CD pipelines  
✅ Create Docker containers  
✅ Deploy applications using Kubernetes  
✅ Work with AWS cloud  
✅ Automate infrastructure using Terraform  
✅ Implement GitOps workflows  
✅ Monitor applications using Prometheus & Grafana

---

# 🧠 DevOps Engineer Responsibilities

A DevOps Engineer works on:

- CI/CD Pipelines
- Cloud Infrastructure
- Docker & Kubernetes
- Monitoring
- Automation
- Infrastructure as Code
- Production Support

---

# 📈 Career Opportunities

Roles:
- DevOps Engineer
- Cloud Engineer
- Platform Engineer
- Site Reliability Engineer (SRE)
- Kubernetes Administrator

---

# 🏁 Summary

Today we learned:

✅ What is DevOps  
✅ Problems in Traditional Model  
✅ Agile Basics  
✅ DevOps Lifecycle  
✅ CI/CD Concepts  
✅ DevOps Tools  
✅ Course Roadmap

---

# 👨‍🏫 Instructor

Yaswanth Sai

---

# ⭐ Next Class

Linux Fundamentals
