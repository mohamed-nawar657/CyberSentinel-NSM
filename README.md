# 🛡️ CyberSentinel — Network Security Monitoring (NSM)

> **Automated Network Security Monitoring with Threat Intelligence Enrichment & Incident Response**

---

## 📋 Overview

CyberSentinel is a fully automated SOC lab that:
- Detects network threats in **real-time** via Suricata IDS
- Enriches alerts with **multi-source Threat Intelligence**
- Triggers **automated incident response** via n8n SOAR
- Creates **cases automatically** in TheHive
- Sends **instant notifications** via Telegram

---

## 🏗️ Architecture

\\\
Attacker Machine
      ↓
 Network Traffic
      ↓
 Suricata IDS ──────────────────────────────────┐
      ↓                                          │
 Elasticsearch / Kibana (SIEM)            Span Port Mirror
      ↓
 Kibana Detection Rules
      ↓
    n8n SOAR
       ↓
   IP Path
       ↓
AbuseIPDB + VirusTotal
       ↓
  IF Malicious
       ↓
   Block IP
       ↓
 TheHive Case
       ↓
Telegram Alert
       ↓
Wait 5 min → Unblock
\\\

---

## 🛠️ Tech Stack

| Tool | Version | Role |
|------|---------|------|
| **Suricata** | Latest | IDS — Real-time threat detection |
| **n8n** | Latest | SOAR — Workflow automation |
| **Elasticsearch** | 7.17.21 | Log storage and search |
| **Kibana** | 7.17.21 | SIEM — Visualization & detection rules |
| **Logstash** | 7.17.21 | Log pipeline |
| **Filebeat** | 7.17.21 | Log shipping |
| **TheHive** | 3.5.1 | Case management |
| **Redis** | Alpine | Cache |
| **Docker** | Latest | Containerization |

### Threat Intelligence Sources
| Source | Type |
|--------|------|
| VirusTotal | IP & File Hash analysis |
| AbuseIPDB | IP reputation |
| AlienVault OTX | Threat pulses |

---

## 🚀 Quick Start

### Prerequisites
- Ubuntu 22.04 Server
- Docker + Docker Compose
- Minimum 16GB RAM / 4 CPU cores
- 50GB disk space

### Installation

\\\ash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/CyberSentinel.git
cd CyberSentinel

# 2. Setup environment variables
cp .env.example .env
nano .env  # Fill in your API keys and passwords

# 3. Start all services
docker compose up -d

# 4. Verify all containers are running
docker compose ps
\\\

### Access Points
| Service | URL | Default Credentials |
|---------|-----|---------------------|
| Kibana | http://SERVER_IP:5601 | elastic / your_password |
| TheHive | http://SERVER_IP:9000 | admin@thehive.local / admin1234 |
| n8n | http://SERVER_IP:5678 | Set on first launch |

---

## ⚙️ Configuration

### 1. Suricata Rules
Custom detection rules are in:
\\\
suricata/rules/suricata_tuned_v2_FIXED.rules
\\\

Key SIDs:
| SID | Description | Severity |
|-----|-------------|----------|
| 9990202 | RDP Brute Force | Critical |
| 9990201 | SSH Brute Force | Critical |
| 9990101 | Malware File Detection | Critical |
| 9990112 | EICAR Test File Transfer | Critical |

### 2. n8n Workflow
Import the workflow from:
\\\
n8n_data/workflows/NSM_Workflow.json
\\\

Then configure credentials for:
- TheHive API
- Telegram Bot
- VirusTotal API
- AbuseIPDB API
- AlienVault OTX API
- Elasticsearch (HTTP Basic Auth)

### 3. Kibana Detection Rules
Two detection rules are included:
- **SOC-Lab: Brute Force Attack Detected** — Detects SSH/RDP/FTP brute force
- **SOC-Lab: Critical Malware Activity** — Detects malware file transfers

---

## 📁 Project Structure

\\\
CyberSentinel/
├── elk/
│   ├── elasticsearch/          # ES data volume (not committed)
│   ├── kibana/                 # Kibana data (not committed)
│   └── logstash/
│       └── pipeline/
│           └── logstash.conf   # Log processing pipeline
├── filebeat/
│   └── filebeat.yml            # Filebeat configuration
├── n8n_data/
│   └── workflows/              # Exported n8n workflows
├── suricata/
│   ├── config/
│   │   └── suricata.yaml       # Suricata configuration
│   ├── rules/
│   │   └── suricata_tuned_v2_FIXED.rules
│   └── logs/                   # Runtime logs (not committed)
├── thehive/
│   ├── elasticsearch_data/     # TheHive ES data (not committed)
│   └── application.conf        # TheHive configuration
├── .env.example                # Environment variables template
├── .gitignore
├── docker-compose.yml          # Main compose file
└── README.md
\\\

---

## 🔒 Security Notes

- Never commit your \.env\ file
- Rotate API keys regularly
- Change default passwords before production use
- TheHive and Kibana should not be exposed to public internet

---

## 🧪 Testing

### Test Brute Force Detection
\\\ash
# From attacker machine
hydra -l admin -P /usr/share/wordlists/rockyou.txt rdp://VICTIM_IP -t 4
\\\

### Test Malware Detection
\\\ash
# Create EICAR test file on victim machine
echo 'X5O!P%@AP[4\PZX54(P^)7CC)7}\-STANDARD-ANTIVIRUS-TEST-FILE!\+H*' > eicar.txt

# Serve it over HTTP from attacker
python3 -m http.server 8080

# Download it on victim
curl http://ATTACKER_IP:8080/eicar.txt
\\\

---

## 📊 Expected Workflow Output

When an attack is detected:
1. ✅ Suricata generates alert
2. ✅ Kibana detection rule fires
3. ✅ n8n pulls alert and runs Threat Intel
4. ✅ If malicious: IP blocked automatically
5. ✅ TheHive case created with full TI report
6. ✅ Telegram notification sent to SOC analyst
7. ✅ Auto-unblock after 5 minutes

---

## 👨‍💻 Author

**Mohamed** — SOC Analyst Intern | Cybersecurity Student

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](YOUR_LINKEDIN_URL)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black)](https://github.com/YOUR_USERNAME)

---

## 📄 License

MIT License — Feel free to use and modify for educational purposes.
