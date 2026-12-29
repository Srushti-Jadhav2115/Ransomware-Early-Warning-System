# Ransomware Early Warning and Detection System

An intelligent, multi-layered cybersecurity system designed to monitor endpoint activity, identify suspicious file behavior, detect potential ransomware attacks, and provide real-time security alerts through a centralized dashboard.

## Overview

The **Ransomware Early Warning and Detection System** is a machine learning-based security solution that combines endpoint monitoring, behavioral analysis, deterministic detection mechanisms, and centralized risk assessment.

The system continuously observes endpoint activity and collects behavioral telemetry, including file-system changes and system-related events. This information is analyzed by a machine learning service to identify patterns associated with potentially malicious activity.

A backend service coordinates device authentication, event processing, risk assessment, alert management, and incident reporting. The frontend dashboard presents monitoring information, risk levels, alerts, and security events in an organized interface.

The project follows a modular architecture that separates monitoring, security mechanisms, machine learning, backend processing, and dashboard functionality.

## Key Features

### 1. Endpoint Monitoring
- Monitors file-system activities such as file creation, modification, deletion, and renaming.
- Collects endpoint telemetry and behavioral information.
- Tracks file activity patterns and changes over time.
- Transfers monitoring information to the backend and machine learning components.

### 2. Multi-Layered Ransomware Detection
- Uses deterministic detection mechanisms for identifying suspicious security events.
- Includes canary-file monitoring and heartbeat-based monitoring mechanisms.
- Detects abnormal file activity patterns.
- Combines rule-based detection with machine learning-based behavioral analysis.

### 3. Machine Learning-Based Analysis
- Uses an XGBoost-based classification model for ransomware-related behavioral analysis.
- Performs feature extraction and processing on collected telemetry.
- Generates risk assessments based on analyzed activity.
- Uses SHAP-based explainability to help interpret model predictions.

### 4. Centralized Backend
- Provides REST API endpoints using FastAPI.
- Handles device authentication and event processing.
- Coordinates monitoring and machine learning information.
- Maintains security alerts, incidents, and related records.
- Supports risk assessment and report generation.

### 5. Security Dashboard
- Provides a centralized interface for monitoring security information.
- Displays system status and risk assessments.
- Presents alerts and incident-related information.
- Supports reviewing security events and monitoring results.
- Includes simulation and testing functionality.

### 6. Automated Response and Reporting
- Supports security-event escalation based on risk assessment.
- Includes an isolation-response workflow for affected endpoints.
- Provides incident information for investigation.
- Supports structured security incident report generation.

*Response and isolation capabilities depend on the configured environment and the integration of the relevant monitoring and security modules.*

## System Architecture

The application is organized into five major components:

| Component | Responsibility |
|---|---|
| Security Module | Canary monitoring, heartbeat mechanisms, security-event detection, and response-related functionality. |
| Monitoring Module | Endpoint activity monitoring and telemetry collection. |
| Machine Learning Module | Behavioral feature processing, ransomware classification, risk scoring, and explainability. |
| Backend Module | API services, authentication, event processing, risk management, and incident handling. |
| Frontend Module | Dashboard interface, alerts, system status, and security-event visualization. |

### Detection and Processing Workflow

1. **Endpoint Monitoring:** The monitoring agent observes endpoint activity and collects relevant telemetry.
2. **Security Monitoring:** Security mechanisms monitor canary activity, heartbeat status, and suspicious system behavior.
3. **Feature Processing:** Collected telemetry is converted into behavioral features for analysis.
4. **Machine Learning Analysis:** The ML service evaluates behavioral patterns using the trained classification model.
5. **Risk Assessment:** The backend processes detection results and combines relevant security information.
6. **Alert Generation:** Suspicious activity is reflected through the backend and dashboard.
7. **Incident Response:** Available response and reporting mechanisms support further investigation and security actions.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite, JavaScript, HTML, CSS |
| Backend | Python, FastAPI |
| Machine Learning | Python, XGBoost, Scikit-learn |
| Explainable AI | SHAP |
| Data Processing | Pandas, NumPy |
| Endpoint Monitoring | Python, Watchdog |
| Database | SQLite |
| Authentication | JWT, API-key-based device authentication |
| Data Exchange | REST APIs, JSON |
| Development Tools | Git, GitHub, Node.js, npm |

## Project Structure

```text
Ransomware-Early-Warning-System/
│
├── backend/
│   ├── app/
│   │   ├── routers/
│   │   ├── config.py
│   │   ├── deps.py
│   │   ├── models.py
│   │   └── schemas.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── services/
│   ├── package.json
│   └── ...
│
├── ml/
│   ├── ml_service.py
│   └── ...
│
├── monitoring/
│   ├── backend_bridge.py
│   └── ...
│
├── security_module/
│   ├── backend_reporter.py
│   ├── main.py
│   ├── shared_drive/
│   └── ...
│
├── .gitignore
└── README.md
```

*The structure above highlights the main application components. Supporting scripts, model files, configuration templates, datasets, and other resources are maintained within their respective modules.*

## Installation and Setup

### Prerequisites

Install the following tools before running the application:

- Python 3.10 or later
- Node.js and npm
- Git
- A code editor such as Visual Studio Code

### 1. Clone the Repository

```bash
git clone https://github.com/Srushti-Jadhav2115/Ransomware-Early-Warning-System.git
```

```bash
cd Ransomware-Early-Warning-System
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a Python virtual environment:

```powershell
python -m venv venv
```

```powershell
.\venv\Scripts\Activate.ps1
```

Install the backend dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables using the provided example configuration, if available.

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install the required dependencies:

```bash
npm install
```

Configure the frontend's backend API URL according to your local environment.

### 4. Machine Learning Setup

Navigate to the ML module:

```bash
cd ml
```

Install the dependencies specified for the machine learning component.

Ensure that the trained model and its required supporting files are available before starting the ML service.

### 5. Monitoring Module Setup

Navigate to the monitoring module and install its required Python dependencies.

Configure the backend and machine learning service connection details according to the local environment.

### 6. Security Module Setup

Navigate to the security module and install its required dependencies.

Configure the backend connection and device authentication settings before starting the monitoring and security processes.

### 7. Running the Application

The application consists of multiple independent components. Start the backend, frontend, machine learning service, monitoring module, and security module using their respective entry-point scripts and configuration.

Run the frontend development server using:

```bash
npm run dev
```

Start the Python services using the entry points configured in their respective modules.

Ensure that the backend API, ML service, monitoring agent, and frontend are configured to communicate with the correct local addresses and ports.

*Refer to the actual entry-point files and configuration templates in each module when starting the services. The exact commands and ports depend on the project configuration.*

## Security Considerations

- Do not commit API keys, JWT secrets, passwords, or private configuration values.
- Store sensitive backend credentials in environment variables.
- Use separate credentials for development and deployment.
- Do not expose private device authentication keys in public frontend code.
- Review logs, telemetry files, and sample documents before publishing the repository.
- Run the system in a controlled test environment when evaluating detection and response behavior.

## Intended Use

This project is intended for cybersecurity research, development, and controlled testing of ransomware detection and early-warning mechanisms.

It demonstrates how endpoint monitoring, behavioral machine learning, explainable AI, and centralized security management can be integrated into a single application.

It is not a replacement for enterprise endpoint protection, antivirus software, or a complete incident-response platform.

## Future Enhancements

- Improve detection accuracy through additional behavioral datasets and model evaluation.
- Extend monitoring support across different operating systems.
- Strengthen alert prioritization and incident investigation workflows.
- Improve dashboard analytics and historical event visualization.
- Enhance deployment and configuration management for multiple endpoints.

## Project Information

**Project Name:** Ransomware Early Warning and Detection System

**Domain:** Cybersecurity, Machine Learning, Threat Detection

**Architecture:** Modular Client-Server Architecture

**Repository:** [Ransomware Early Warning and Detection System](https://github.com/Srushti-Jadhav2115/Ransomware-Early-Warning-System)

---

**Note:** This repository contains a modular implementation of ransomware monitoring and detection mechanisms. Detection results and response behavior depend on the model, configuration, operating environment, and enabled modules.
