🚀 AI Homelab Monitoring & Incident Response Agent (n8n + Gemini)

This project demonstrates an AI-powered monitoring agent ("shadow") built using n8n and Google Gemini that can monitor services, investigate failures, and perform automated or approval-based incident response in a homelab environment.

The system simulates a real-world IT/SOC assistant capable of detecting service failures, analyzing root causes, and taking corrective actions with human-in-the-loop control.

---

## ⚙️ Features

- 🧠 AI-powered monitoring using Google Gemini
- 🔍 Service health checks (HTTP monitoring)
- 🐳 Docker container monitoring and troubleshooting
- 📊 Root cause analysis using logs and system commands
- ⚡ Automated incident response (service restart, conflict resolution)
- 👨‍💻 Human-in-the-loop approval before critical actions
- 📩 Real-time alerts via Telegram

---

## 🔄 Workflow

1. Periodically checks if the monitored service is up
2. If the service is down:
   - Investigates using HTTP checks, Docker status, and CLI commands
3. AI agent analyzes logs and identifies root cause
4. Decision:
   - Request approval OR automatically fix issue
5. Executes corrective actions (e.g., restart container, resolve port conflict)
6. Verifies service recovery and sends confirmation alert

---

## 🧪 Failure Simulation (Port Conflict Test)

![Port Conflict](screenshots/port-conflict.png)

Simulated a real-world failure scenario by stopping the Docker container and running a Python HTTP server on the same port (8090), creating a port conflict.

This allowed the AI agent to investigate the issue, identify the root cause, and apply corrective actions.

---

## 📸 Screenshots

### ⚙️ n8n Workflow

![Workflow](screenshots/workflow.png)

AI-powered monitoring workflow built in n8n integrating Gemini AI, CLI tools, and Telegram alerts.

---

### 🧠 AI Analysis & Approval Request

![AI Analysis](screenshots/ai-analysis.png)

AI agent identifies root cause (container stopped + port conflict) and requests approval before executing corrective actions.

---

### ✅ Automated Recovery

![Recovery](screenshots/recovery.png)

AI agent successfully resolves the issue by terminating the conflicting process and restarting the Docker container, restoring service availability.

---

### 🐳 Infrastructure Verification

![Docker Status](screenshots/docker-status.png)

Verified that the AI-executed commands successfully restored the service. The Docker container is running after resolving the issue.

---

## 🛠️ Tech Stack

- Automation: n8n
- AI Model: Google Gemini
- Containerization: Docker
- Monitoring: HTTP checks + CLI tools
- Messaging: Telegram Bot
- Infrastructure: AWS / Linux

---


## 💡 Key Concepts Demonstrated

- AI-assisted troubleshooting
- Root cause analysis automation
- Human-in-the-loop security controls
- Infrastructure monitoring and recovery
- Workflow automation using n8n


