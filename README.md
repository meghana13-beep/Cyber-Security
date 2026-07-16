# 🛡️ PhishGuard SOAR – Automated Phishing Response Playbook

PhishGuard SOAR is a Security Orchestration, Automation, and Response (SOAR) platform designed to automate phishing incident handling. It analyzes suspicious emails, extracts Indicators of Compromise (IoCs), enriches them using threat intelligence, calculates risk scores, executes automated response actions, and generates structured incident reports through an interactive FastAPI dashboard.

The project demonstrates modern SOC workflows by integrating threat intelligence, phishing detection, automated playbooks, incident reporting, and security automation into a single platform.

---

## 🚀 Features

- Email (.eml) ingestion and analysis
- Automatic IoC extraction
- URL, domain, sender, attachment, and hash analysis
- SHA-256 attachment hashing
- Threat intelligence enrichment
- Risk scoring and severity classification
- Automated SOAR playbook execution
- Mock quarantine and proxy blocking
- Slack notification integration
- Jira incident ticket creation
- SQLite incident history
- FastAPI dashboard
- MITRE ATT&CK mapping
- Structured incident reports

---

# 🏗️ System Workflow

```
Suspicious Email
        │
        ▼
Email Parser
        │
        ▼
IoC Extraction
(URLs • Domains • Attachments • Hashes)
        │
        ▼
Threat Intelligence
(VirusTotal • URLScan • Mock TI)
        │
        ▼
Risk Assessment
        │
        ▼
SOAR Playbook
        │
        ▼
Response Actions
        │
        ▼
Incident Report
        │
        ▼
Dashboard & Database
```

---

# ✨ Core Features

### 📧 Email Analysis
- Parse uploaded `.eml` files
- Extract sender information
- Analyze subjects
- Detect malicious URLs
- Extract attachments
- Generate SHA-256 hashes

### 🔍 Threat Intelligence
- VirusTotal integration
- URLScan integration
- Mock threat intelligence mode
- Reputation lookup
- IoC enrichment

### ⚠️ Risk Analysis
- Automated risk scoring
- Severity classification
- IOC correlation
- MITRE ATT&CK mapping
- Triage recommendations

### 🤖 SOAR Automation
- Quarantine suspicious emails
- Block malicious URLs
- Simulated proxy blocking
- Incident ticket creation
- Slack notifications
- Automated response workflow

### 📊 Incident Management
- JSON reports
- Markdown reports
- SQLite incident history
- Recent incident dashboard

---

# 🛠 Tech Stack

## Backend

- Python
- FastAPI
- SQLite

## Security

- VirusTotal API
- URLScan API
- MITRE ATT&CK Framework

## Integrations

- Jira Cloud
- Slack Webhooks

## Libraries

- Requests
- Uvicorn
- Email Parser
- hashlib

---

# 📂 Project Structure

```
PhishGuard-SOAR/

├── app/
│   ├── main.py
│   ├── email_parser.py
│   ├── threat_intel.py
│   ├── risk.py
│   ├── playbook.py
│   ├── response_actions.py
│   ├── jira_client.py
│   ├── ticketing.py
│   ├── database.py
│   └── config.py
│
├── data/
│   ├── blocked_iocs.json
│   ├── notifications.json
│   ├── quarantined_messages.json
│   └── mock_threat_intel.json
│
├── reports/
├── requirements.txt
├── README.md
└── SETUP.md
```

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/PhishGuard-SOAR.git

cd PhishGuard-SOAR
```

Create a virtual environment

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```

### Linux/macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

Configure environment variables

```bash
cp .env.example .env
```

---

# ▶️ Run the Project

```bash
uvicorn app.main:app --reload
```

Open:

```
http://127.0.0.1:8000
```

---

# 📡 Integrations

The platform supports:

- VirusTotal
- URLScan.io
- Jira Cloud
- Slack Webhooks
- SQLite Database

When external APIs are unavailable, the system automatically falls back to **Mock Mode** for demonstrations.

---

# 📊 Dashboard

The FastAPI dashboard displays:

- Uploaded email details
- Extracted IoCs
- Threat intelligence results
- Risk score
- Severity level
- Response actions
- Incident history
- Generated reports

---

# 🔒 Security Features

- IoC extraction
- SHA-256 attachment hashing
- Threat intelligence enrichment
- Risk-based incident classification
- Automated response workflows
- Secure incident persistence

---

# 📄 Generated Reports

For every analyzed email, the system generates:

- JSON incident report
- Markdown incident report
- Incident ID
- Risk score
- Severity
- Extracted IoCs
- Recommended actions
- MITRE ATT&CK techniques

---

# 🎯 MITRE ATT&CK Mapping

The project maps phishing incidents to:

- **T1566 – Phishing**
- **T1598 – Phishing for Information**

---

# 🔮 Future Enhancements

- Live email integration (Microsoft 365/Gmail)
- SIEM integration (Splunk, Elastic)
- Real endpoint isolation
- Virus sandbox integration
- YARA rule support
- IOC sharing with MISP
- Machine Learning–based phishing detection
- Multi-user SOC dashboard
- RBAC and authentication
- Docker & Kubernetes deployment

---

# 📚 Learning Outcomes

This project demonstrates practical implementation of:

- SOAR Automation
- Incident Response
- Threat Intelligence
- Email Security
- Cybersecurity Automation
- FastAPI Development
- Security Integrations
- Risk Assessment
- MITRE ATT&CK Framework
- SOC Playbook Design

---

# 👨‍💻 Author

**Sai Meghana**

---

⭐ If you found this project useful, consider giving it a star!
