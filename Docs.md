# SafeOps

**AI-Powered DevSecOps Platform for CI/CD Pipeline Security**

![SafeOps Demo](https://github.com/user-attachments/assets/400a7bd3-a2b9-4ad4-9b5a-3f4510133992)

---

## Overview

SafeOps is a comprehensive security monitoring platform that integrates seamlessly into your CI/CD pipelines. It leverages **Machine Learning** to detect anomalies, identify vulnerabilities, and provide intelligent fix suggestions—all in real-time.

---

## Features

| Feature                     | Description                                          |
| --------------------------- | ---------------------------------------------------- |
| **Log Collection**          | Centralized log aggregation from CI/CD pipelines     |
| **Log Parsing**             | Intelligent parsing and structuring of pipeline logs |
| **Vulnerability Detection** | Automated security vulnerability scanning            |
| **Fix Suggestions**         | AI-powered remediation recommendations               |
| **Anomaly Detection**       | ML-based detection using Isolation Forest algorithm  |
| **Report Generation**       | Comprehensive security reports and analytics         |
| **Dashboard**               | Real-time visualization and monitoring interface     |

---

## Architecture

```
                         NGINX Gateway
                              |
        +---------------------+---------------------+
        |                     |                     |
        v                     v                     v
+---------------+    +---------------+    +---------------+
| Log Collector |    | Vuln Detector |    |   Dashboard   |
|   (Node.js)   |    |   (Python)    |    |    (React)    |
+---------------+    +---------------+    +---------------+
        |                     |                     |
        v                     v                     v
+---------------+    +---------------+    +---------------+
|  Log Parser   |    | Fix Suggester |    |Report Generator|
|   (Python)    |    |   (Python)    |    |   (Node.js)   |
+---------------+    +---------------+    +---------------+
        |                     |                     |
        +---------------------+---------------------+
                              v
                    +-------------------+
                    | Anomaly Detector  |
                    | (Python + ML)     |
                    +-------------------+
                              |
        +---------------------+---------------------+
        v                     v                     v
+-------------+      +-------------+       +-------------+
|   MongoDB   |      |  PostgreSQL |       | TimescaleDB |
+-------------+      +-------------+       +-------------+
```

---

## Quick Start

### Prerequisites

- Docker & Docker Compose
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/SafeOps.git
cd SafeOps

# Start all services
docker-compose up -d

# Access the dashboard
open http://localhost:3007
```

### Service Ports

| Service             | Port    |
| ------------------- | ------- |
| Dashboard           | `3007`  |
| Log Collector       | `3001`  |
| Log Parser          | `3002`  |
| Vuln Detector       | `3003`  |
| Fix Suggester       | `3004`  |
| Anomaly Detector    | `3005`  |
| Report Generator    | `3006`  |
| Jenkins             | `8080`  |
| SonarQube           | `9000`  |
| RabbitMQ Management | `15672` |

---

## Machine Learning

SafeOps uses **Isolation Forest** for anomaly detection in CI/CD pipelines:

- **Dataset**: 25,000+ samples
- **Accuracy**: 99.56%
- **F1-Score**: 0.97
- **ROC-AUC**: 0.9997


---

## Tech Stack

| Layer             | Technologies                     |
| ----------------- | -------------------------------- |
| **Frontend**      | React, Vite                      |
| **Backend**       | Python (Flask), Node.js          |
| **ML**            | scikit-learn, Isolation Forest   |
| **Databases**     | MongoDB, PostgreSQL, TimescaleDB |
| **Message Queue** | RabbitMQ                         |
| **CI/CD**         | Jenkins, SonarQube               |
| **Gateway**       | NGINX                            |
| **Container**     | Docker                           |

---

## Project Structure

```
SafeOps/
├── services/
│   ├── log-collector/      # Log ingestion service
│   ├── log-parser/         # Log parsing & structuring
│   ├── vuln-detector/      # Vulnerability scanning
│   ├── fix-suggester/      # AI fix recommendations
│   ├── anomaly-detector/   # ML-based anomaly detection
│   ├── report-generator/   # Report creation
│   ├── dashboard/          # Web UI
│   └── model_training/     # ML model training
├── gateway/                # NGINX configuration
├── jenkins/                # Jenkins setup
├── db/                     # Database init scripts
├── scenarios/              # Test scenarios
├── docker-compose.yml      # Container orchestration
└── Jenkinsfile            # CI/CD pipeline
```

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
