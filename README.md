<div align="center">

# ⚙️ Pranav Bhandare

### `DevOps Engineer` · `Cloud Infrastructure` · `GPU/AI Platform Ops`

Hyderabad, Telangana, India 🇮🇳

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-4FD1E0?style=for-the-badge&logo=linkedin&logoColor=0A0E13)](https://linkedin.com/in/pranav-bhandare)
[![Portfolio](https://img.shields.io/badge/Portfolio-pranavbhandare007.github.io-F2A93B?style=for-the-badge&logo=vercel&logoColor=0A0E13)](https://pranavbhandare007.github.io)
[![Email](https://img.shields.io/badge/Email-pranavbhandare578%40gmail.com-9C8CFF?style=for-the-badge&logo=gmail&logoColor=0A0E13)](mailto:pranavbhandare578@gmail.com)

</div>

<div align="center">

![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=FF9900)
![Azure](https://img.shields.io/badge/-Azure-0078D4?style=flat-square&logo=microsoft-azure&logoColor=white)
![GCP](https://img.shields.io/badge/-GCP-4285F4?style=flat-square&logo=google-cloud&logoColor=white)
![Terraform](https://img.shields.io/badge/-Terraform-623CE4?style=flat-square&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/-Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Prometheus](https://img.shields.io/badge/-Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/-Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![NVIDIA](https://img.shields.io/badge/-NVIDIA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)

</div>

---

### `$ systemctl status pranav.service`

```bash
● pranav.service - DevOps Engineer @ Sutherland Global (Digital Engineering Service)
     Loaded: loaded (Associate Software Engineer – DevOps)
     Active: active (running) since Mar 2024; Hyderabad, IN
   Main PID: 2024 (career)
      Tasks: cloud-infra, gpu-ai-ops, cicd, k8s, observability

Mar 04 09:00:00 pranav systemd[1]: Managing AWS/Azure/GCP across Dev, QA, Prod.
Mar 04 09:00:01 pranav systemd[1]: Operating NVIDIA ACE / Tokkio digital-human platform
                                     on RTX 4090 on-prem nodes + Azure A100 VMs.
Mar 04 09:00:02 pranav systemd[1]: Provisioned EKS clusters, Terraform IaC, Jenkins pipelines.
Mar 04 09:00:03 pranav systemd[1]: Docker image size reduced: 900MB -> 25MB (-97%) via multi-stage builds.
Mar 04 09:00:04 pranav systemd[1]: Administering 17-18 servers: on-prem, AWS, Azure, GCP, GPU, media (TURN).
Mar 04 09:00:05 pranav systemd[1]: Status: open to new DevOps / Cloud / ML-Infra opportunities.
```

---

### 🖧 The Fleet

<div align="center">
<img src="./fleet-diagram-modern.png" alt="Infrastructure at a glance: on-prem, Jenkins, AWS, Azure GPU, and GCP status cards" width="700"/>
</div>

17–18 servers spanning on-prem, AWS, Azure, and GCP — application, monitoring, GPU/AI, and media (TURN) infrastructure, keeping a production digital-human platform online.

---

### 🧱 Infra Stack (by layer)

| Layer | Stack |
|---|---|
| **L4 · CI/CD & VCS** | Jenkins · Git · GitHub · GitLab · SonarQube · Shell/Bash pipelines |
| **L3 · Observability** | Prometheus · Grafana · systemd (auto-restart/HA) · Jira access & IAM governance |
| **L2 · GPU & AI Infra** 🟣 | NVIDIA CUDA · Morpheus · Tokkio · ACE · NV-Ingest · run:ai |
| **L1 · Systems & Languages** | Linux (Ubuntu) · Bash · Python · MySQL |
| **Cloud & IaC** | AWS (EC2, VPC, S3, EKS, IAM, ECR) · Azure (VMs, GPU-tier) · GCP (Compute Engine, VPC, IAM) · Terraform |
| **Containers & Orchestration** | Docker (multi-stage builds) · Kubernetes (Deployments, Services, StatefulSets, PV/PVC, RBAC) |
| Agentic AI / LLM 🩺 | LLM API integration (OpenRouter) · Python agent design · pandas/NumPy telemetry analysis · FastAPI webhook services |

---

### 🚀 Featured Build
## Agentic AI
**[🩺 Infra ER — Agentic AI Incident-Triage Platform](https://github.com/PranavBhandare007/Incident-Triage-Agent)**
An agentic AI system that watches infrastructure alerts fire, pulls live evidence from Prometheus, and reasons over it with an LLM to produce a root-cause hypothesis — instead of trusting the alert label at face value. In testing, it correctly flagged a case where a fired alert disagreed with the actual live metrics.

- Built a FastAPI webhook that cross-validates fired alerts against real Prometheus evidence (baseline, peak, trend) before triage — not just alert metadata
- Integrated an LLM (via OpenRouter) for automated root-cause analysis, confidence scoring, and remediation steps
- Containerized the full observability stack (Prometheus, Alertmanager, Grafana, node_exporter, NVIDIA DCGM) via Docker Compose on a GPU-enabled Linux host
- Built a real-time dashboard visualizing live system vitals and AI-generated triage results

`Python` `FastAPI` `Prometheus` `Alertmanager` `Docker` `LLM/OpenRouter` `pandas/NumPy`

## End-to-End Devops 
**[End-to-End DevOps Project](https://github.com/PranavBhandare007/End-to-end-Devops-Project)**
A full pipeline from Terraform-provisioned AWS infrastructure to a live, monitored microservices stack on Kubernetes.
- Provisioned VPCs, compute, storage, and networking on AWS with Terraform
- Deployed a React + FastAPI + PostgreSQL microservices stack on EKS
- Instrumented the cluster with Prometheus + Grafana for live monitoring
- Webhook-triggered Jenkins pipeline: Docker build → ECR push → zero-downtime rolling deploy on EKS

`Terraform` `AWS EKS` `Jenkins` `Docker/ECR` `Prometheus+Grafana` `React·FastAPI·PostgreSQL`

---

### 🎓 Certifications

| Badge | Certification | Issued |
|---|---|---|
| `GCP` | Associate Cloud Engineer | May 2026 |
| `OCI` | Foundations Associate | Jan 2026 |
| `OCI` | Agentic AI Foundations Associate | Jul 2026 |

---

### 📊 GitHub Streak

<div align="center">
<img src="https://streak-stats.demolab.com/?user=PranavBhandare007&theme=tokyonight&hide_border=true&ring=F2A93B&fire=F2A93B&currStreakLabel=4FD1E0&background=0A0E13" alt="GitHub Streak" height="165"/>
</div>

---

<div align="center">

`$ echo $STATUS` → **open to new DevOps / Cloud / ML-Infra opportunities**

📫 pranavbhandare578@gmail.com · 📞 +91 78877 46459 · 🌐 [pranavbhandare007.github.io](https://pranavbhandare007.github.io)

</div>
