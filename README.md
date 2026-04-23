<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Next.js-14-000000?style=for-the-badge&logo=next.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
</p>

<h1 align="center">🛡️ Sentinel IDS/IPS</h1>
<p align="center"><b>AI-Powered Intrusion Detection & Prevention System with Real-Time Network Monitoring</b></p>

<p align="center">
Sentinel is an intelligent network security platform that uses Machine Learning to detect and mitigate cyber attacks in real time. It combines live packet sniffing, ML-based classification, an automated IPS (Intrusion Prevention System) with auto-blocking, and a sleek dark-themed monitoring dashboard — all built from scratch.
</p>

---

## 📑 Table of Contents

- [Features](#-features)
- [Architecture Overview](#-architecture-overview)
- [Project File Structure](#-project-file-structure)
- [Dataset Information](#-dataset-information)
- [Machine Learning Pipeline](#-machine-learning-pipeline)
- [ML Model Performance](#-ml-model-performance)
- [Backend API (FastAPI)](#-backend-api-fastapi)
- [Frontend Dashboards](#-frontend-dashboards)
- [Attack Simulator](#-attack-simulator)
- [IPS (Intrusion Prevention System)](#-ips-intrusion-prevention-system)
- [Prerequisites](#-prerequisites)
- [Installation & Setup](#-installation--setup)
- [Running the Project](#-running-the-project)
- [API Endpoints Reference](#-api-endpoints-reference)
- [Tech Stack](#-tech-stack)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

- **Real-Time Packet Sniffing** — Captures live network traffic using Scapy and classifies each packet instantly.
- **Multi-Model ML Classification** — Trained with 4 ML models: Random Forest, XGBoost, SVM, and Logistic Regression.
- **Automated IPS Engine** — Auto-blocks malicious IPs when repeated attacks are detected within a 5-second window.
- **WebSocket Live Feed** — Streams classified traffic data to the dashboard in real time via WebSocket.
- **Attack Simulator** — Inject simulated attacks (DDoS, DoS Hulk, SSH-Patator) to test the system without real threats.
- **Threat Logging & CSV Export** — All detected threats are logged to `threat_logs.csv` and downloadable from the dashboard.
- **3 Dashboard Options** — Next.js (primary), Streamlit, and a standalone HTML dashboard.
- **Audio Alert System** — Plays an audible alert when an attack is detected (Next.js dashboard).
- **Dark-Themed UI** — Premium glassmorphism design with real-time metric cards, live traffic tables, and incident panels.

---

## 🏗️ Architecture Overview

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────────┐
│  Network Traffic │────▶│  Scapy Sniffer   │────▶│  ML Classification  │
│  (Live Packets)  │     │ (realtime_capture)│     │  (best_model.pkl)   │
└─────────────────┘     └──────────────────┘     └────────┬────────────┘
                                                          │
                                                          ▼
                                                 ┌────────────────┐
                                                 │  IPS Engine    │
                                                 │ (Auto-Blocker) │
                                                 └───────┬────────┘
                                                         │
                              ┌───────────────────────────┼───────────────────────┐
                              ▼                           ▼                       ▼
                    ┌──────────────────┐       ┌────────────────┐      ┌──────────────────┐
                    │  FastAPI Backend  │──────▶│  WebSocket     │─────▶│  Next.js / HTML   │
                    │   (api.py)        │       │  Live Stream   │      │  Dashboard (UI)   │
                    └──────────────────┘       └────────────────┘      └──────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │  threat_logs.csv  │
                    │  (CSV Export)     │
                    └──────────────────┘
```

---

## 📂 Project File Structure

```
Sentinel-IDS-IPS/
│
├── .streamlit/
│   └── config.toml                  # Streamlit dark theme configuration
│
├── Data/
│   ├── balanced_final_dataset.csv   # Balanced dataset used for training (main)
│   ├── selected_features_dataset.csv# Dataset with top 20 selected features
│   ├── train_processed.csv          # Preprocessed training split (80%)
│   └── test_processed.csv           # Preprocessed testing split (20%)
│
├── models/
│   ├── best_model.pkl               # Best performing model (Random Forest)
│   ├── features.pkl                 # Saved feature column names for inference
│   ├── random_forest_model.pkl      # Trained Random Forest model
│   ├── xgboost_model.pkl            # Trained XGBoost model
│   ├── svm_model.pkl                # Trained SVM model
│   ├── logistic_regression_model.pkl# Trained Logistic Regression model
│   ├── model_training.ipynb         # Jupyter notebook — model training pipeline
│   └── model_comparison.ipynb       # Jupyter notebook — model comparison & evaluation
│
├── scripts/
│   ├── data_preprocessing.py        # Data cleaning, normalization & train/test split
│   ├── data_preprocessing.ipynb     # Notebook version of preprocessing
│   ├── feature_selection.py         # Feature selection using Random Forest importance
│   ├── feature_selection.ipynb      # Notebook version of feature selection
│   └── api_server.py               # Alternative FastAPI server for multi-model prediction
│
├── frontend/                        # Next.js 14 Real-Time Dashboard (Primary UI)
│   ├── src/
│   │   ├── app/
│   │   │   ├── page.tsx             # Main dashboard page with live traffic & metrics
│   │   │   ├── layout.tsx           # Root layout with GlobalStateProvider
│   │   │   └── globals.css          # Global styles & Tailwind config
│   │   └── components/
│   │       ├── GlobalStateProvider.tsx # WebSocket connection & state management
│   │       └── Sidebar.tsx          # Navigation sidebar component
│   ├── package.json                 # Dependencies (Next.js, React, Recharts, Lucide)
│   ├── tailwind.config.js           # Tailwind CSS custom theme configuration
│   ├── tsconfig.json                # TypeScript configuration
│   └── next.config.js               # Next.js configuration
│
├── dashboard/                       # Standalone HTML Dashboard (Alternative)
│   ├── index.html                   # HTML dashboard with live prediction table
│   └── main.js                      # JS logic — fetches dataset, calls /predict API
│
├── dashboard_assets/                # Streamlit dashboard template assets
│   ├── layout.html                  # HTML template with Jinja-style placeholders
│   ├── style.css                    # Glassmorphism dark theme CSS
│   └── script.js                    # Auto-scroll and utility scripts
│
├── results/
│   └── model_comparison.csv         # Accuracy, Precision, Recall, F1 for all 4 models
│
├── api.py                           # ⭐ Main FastAPI backend (WebSocket + IPS + sniffer)
├── app.py                           # Launcher script — starts backend + opens dashboard
├── app_streamlit.py                 # Streamlit-based dashboard with simulation & live mode
├── realtime_capture.py              # Scapy packet sniffer & feature extractor
├── simulate_attack.py               # CLI attack injector for testing the IPS
├── threat_logs.csv                  # Auto-generated CSV log of detected threats
└── README.md                        # This file
```

---

## 📊 Dataset Information

### Source

The project uses the **CICIDS2017** (Canadian Institute for Cybersecurity Intrusion Detection System 2017) dataset — one of the most widely used benchmark datasets for network intrusion detection research.

### Dataset Details

| Property | Details |
|---|---|
| **Original Dataset** | CICIDS2017 |
| **File Used** | `Data/balanced_final_dataset.csv` |
| **Total Features** | 78 network flow features (before selection) |
| **Selected Features** | 20 (after Random Forest-based feature importance) |
| **Train/Test Split** | 80% / 20% (stratified) |
| **Normalization** | StandardScaler (zero mean, unit variance) |

### Attack Types Covered

| Label | Attack Category | Description |
|---|---|---|
| `BENIGN` | Normal Traffic | Legitimate network activity |
| `DDoS` | Distributed Denial of Service | Overwhelming a target with flood traffic |
| `DoS Hulk` | Denial of Service | HTTP GET flood attack |
| `DoS GoldenEye` | Denial of Service | HTTP Keep-Alive exploitation |
| `DoS slowloris` | Denial of Service | Slow HTTP headers attack |
| `FTP-Patator` | Brute Force | FTP credential stuffing |
| `SSH-Patator` | Brute Force | SSH password brute-forcing |

### Top 20 Selected Features

The feature selection script (`scripts/feature_selection.py`) uses a Random Forest classifier to rank features by importance. The top 20 features include:

- `Destination Port`, `Fwd Packet Length Max`, `Fwd IAT Std`, `Bwd Packet Length Max`
- `Init_Win_bytes_forward`, `Fwd IAT Mean`, `min_seg_size_forward`, `Flow IAT Mean`
- `Bwd Packets/s`, `Total Fwd Packets`, `Flow Packets/s`, `act_data_pkt_fwd`
- `Total Length of Fwd Packets`, `Init_Win_bytes_backward`, `Fwd Packet Length Mean`
- And 5 additional flow-level features

---

## 🤖 Machine Learning Pipeline

### 1. Data Preprocessing (`scripts/data_preprocessing.py`)
- Loads the balanced dataset
- Drops null values, infinities, and duplicates
- Splits features (`X`) and labels (`y`)
- Normalizes features using `StandardScaler`
- Creates stratified 80/20 train/test split
- Saves to `train_processed.csv` and `test_processed.csv`

### 2. Feature Selection (`scripts/feature_selection.py`)
- Trains a Random Forest on all features
- Ranks features by `feature_importances_`
- Selects the top 20 most important features
- Saves the reduced dataset to `selected_features_dataset.csv`

### 3. Model Training (`models/model_training.ipynb`)
- Trains 4 classifiers on the selected features:
  - **Random Forest** (100 estimators)
  - **XGBoost**
  - **SVM** (Support Vector Machine)
  - **Logistic Regression**
- Saves each model as a `.pkl` file using `joblib`
- The best-performing model is saved as `best_model.pkl`

### 4. Model Comparison (`models/model_comparison.ipynb`)
- Evaluates all models on the test set
- Calculates Accuracy, Precision, Recall, and F1-Score
- Results saved to `results/model_comparison.csv`

---

## 📈 ML Model Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| **Random Forest** | **99.89%** | **99.89%** | **99.89%** | **99.89%** |
| XGBoost | 99.86% | 99.86% | 99.86% | 99.86% |
| SVM | 97.33% | 97.39% | 97.33% | 97.33% |
| Logistic Regression | 91.69% | 92.14% | 91.69% | 91.75% |

> **Best Model:** Random Forest — saved as `best_model.pkl` and used for real-time inference.

---

## ⚡ Backend API (FastAPI)

The main backend (`api.py`) powers the entire system:

- **Loads the ML model** on startup
- **Starts a background packet sniffer** thread using Scapy
- **Classifies each packet** through the Random Forest model
- **Broadcasts results** to all connected WebSocket clients
- **IPS auto-blocking** — tracks IPs with >2 attacks in 5 seconds and auto-blocks them
- **Threat logging** — writes attack events to `threat_logs.csv`
- **Attack injection API** — allows injecting simulated attacks for demos

---

## 🖥️ Frontend Dashboards

### 1. Next.js Dashboard (Primary) — `frontend/`

The primary real-time dashboard built with Next.js 14, TypeScript, and Tailwind CSS.

**Features:**
- WebSocket-based live traffic stream with 5-second batch updates
- Metric cards: Total Packets, Safe Traffic %, Attacks Detected, Auto-Mitigated
- ML Engine health status bar (latency, uptime, active blocks)
- Live traffic table with per-packet details
- Simulator control panel — inject DoS Hulk, SSH-Patator, DDoS attacks
- Mitigated/Blocked threats panel
- Active incidents alert panel
- Manual IP blocking from the traffic table
- CSV export/download
- Audio alert on attack detection

### 2. Streamlit Dashboard — `app_streamlit.py`

An alternative dashboard using Streamlit with Plotly charts.

**Features:**
- Simulation mode — runs predictions on dataset samples
- Live monitoring mode — captures real packets via Scapy
- Plotly pie chart for threat distribution (with efficacy %)
- Plotly bar chart for traffic volume over time
- Live traffic table and active incident alerts
- Glassmorphism dark theme with custom CSS injection

### 3. Standalone HTML Dashboard — `dashboard/`

A lightweight HTML/JS dashboard that connects to the alternative API server (`scripts/api_server.py`).

**Features:**
- Model performance summary table
- Live packet prediction table using simulated/random data
- Multi-model comparison (shows predictions from all 4 models side by side)

---

## 💣 Attack Simulator

The CLI tool (`simulate_attack.py`) injects simulated attack packets via the API:

```
$ python simulate_attack.py

Welcome to the Sentinel Demo Attacker!
1. DDoS Attack Burst
2. SSH-Patator (Brute Force)
3. DoS Hulk
Select an attack payload to inject (1-3):
```

Each injection sends a POST request to `/api/inject_attack`, which triggers the IPS logic and broadcasts the threat to all connected dashboards.

---

## 🛡️ IPS (Intrusion Prevention System)

The IPS engine runs automatically as part of the FastAPI backend:

1. **Attack Detection** — ML model classifies a packet as an attack.
2. **History Tracking** — Source IP is logged with a timestamp in `IP_ATTACK_HISTORY`.
3. **Auto-Block Rule** — If an IP triggers **more than 2 attacks within 5 seconds**, it is added to `BLOCKED_IPS`.
4. **Mitigation** — All subsequent packets from blocked IPs are marked as `🛡️ IPS Mitigated` and the status changes to `Blocked`.
5. **Manual Block** — Operators can also manually block IPs from the Next.js dashboard or via `/api/block_ip`.

---

## 📋 Prerequisites

| Requirement | Version |
|---|---|
| Python | 3.10 or higher |
| Node.js | 18.x or higher |
| npm | 9.x or higher |
| pip | Latest |
| Npcap (Windows) / libpcap (Linux/macOS) | Required for Scapy packet sniffing |

> **Note:** Scapy requires **Npcap** on Windows (download from [npcap.com](https://npcap.com/)) or **libpcap** on Linux/macOS for live packet capture. Admin/root privileges may be required.

---

## 🚀 Installation & Setup

### Step 1 — Clone the Repository

```bash
git clone https://github.com/<your-username>/Sentinel-IDS-IPS.git
cd Sentinel-IDS-IPS
```

### Step 2 — Create & Activate a Python Virtual Environment

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 3 — Install Python Dependencies

```bash
pip install fastapi uvicorn pandas scikit-learn xgboost joblib scapy streamlit plotly websockets requests
```

### Step 4 — Install Npcap (Windows Only)

1. Download Npcap from [https://npcap.com/](https://npcap.com/)
2. Run the installer and check **"Install Npcap in WinPcap API-compatible Mode"**
3. Restart your terminal

**Linux (libpcap):**
```bash
sudo apt-get install libpcap-dev   # Debian/Ubuntu
sudo yum install libpcap-devel     # CentOS/RHEL
brew install libpcap               # macOS (Homebrew)
```

### Step 5 — Install Next.js Frontend Dependencies

```bash
cd frontend
npm install
cd ..
```

### Step 6 — Update Path Configuration

Open `api.py` and update `PROJECT_ROOT` to point to your project directory:

```python
PROJECT_ROOT = r"C:\path\to\your\Sentinel-IDS-IPS"   # Windows
# PROJECT_ROOT = "/path/to/your/Sentinel-IDS-IPS"    # macOS/Linux
```

Also update `MODEL_DIR`, and ensure `Data/` and `models/` folders contain the required files.

> Do the same for `app.py`, `app_streamlit.py`, and `scripts/api_server.py` if you plan to use them.

---

## ▶️ Running the Project

### Option A — Full Stack (FastAPI Backend + Next.js Dashboard)

**Terminal 1 — Start the FastAPI backend (with live sniffer):**

```bash
# Run as Administrator (Windows) or with sudo (Linux/macOS) for packet capture
python api.py
```

The API server starts on `http://localhost:8000`. The background sniffer begins capturing packets automatically.

**Terminal 2 — Start the Next.js frontend:**

```bash
cd frontend
npm run dev
```

Open your browser at **`http://localhost:3000`** to see the live dashboard.

---

### Option B — Streamlit Dashboard (Standalone)

```bash
streamlit run app_streamlit.py
```

Opens automatically in your browser. Use the sidebar buttons:
- **▶ START SIMULATION** — Runs ML predictions on dataset samples
- **📡 LIVE MONITORING** — Captures and classifies real network packets

---

### Option C — HTML Dashboard + Alternative API

**Terminal 1 — Start the alternative API server:**

```bash
cd scripts
uvicorn api_server:app --host 127.0.0.1 --port 8000 --reload
```

**Terminal 2 — Open the dashboard:**

Open `dashboard/index.html` directly in your browser, or use a local server:

```bash
# Using Python's built-in server
cd dashboard
python -m http.server 5500
```

Then open `http://localhost:5500` in your browser.

---

### Option D — Quick Launch Script

```bash
python app.py
```

This script automatically:
1. Starts the FastAPI backend via Uvicorn
2. Opens the HTML dashboard in your default browser

---

### Testing with the Attack Simulator

With the FastAPI backend running (Option A or D), open a **new terminal**:

```bash
python simulate_attack.py
```

Select an attack type to inject simulated threats. Watch them appear in real time on the dashboard, and observe the IPS auto-blocking behavior after repeated attacks.

---

## 📡 API Endpoints Reference

| Method | Endpoint | Description |
|---|---|---|
| `WS` | `/ws/live-traffic` | WebSocket — streams classified packets in real time |
| `GET` | `/api/health` | System health, uptime, latency, active blocks, sniffer status |
| `GET` | `/api/logs` | Returns threat logs with protocol/status summaries |
| `GET` | `/api/logs/download` | Downloads `threat_logs.csv` as a file |
| `POST` | `/api/block_ip` | Manually block an IP `{ "ip": "x.x.x.x" }` |
| `POST` | `/api/inject_attack` | Inject a simulated attack `{ "type": "DDoS" }` |
| `POST` | `/api/start` | Start the background packet sniffer |
| `POST` | `/api/stop` | Stop the background packet sniffer |

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| **ML / Data Science** | Scikit-learn, XGBoost, Pandas, Joblib |
| **Packet Capture** | Scapy |
| **Backend API** | FastAPI, Uvicorn, WebSockets |
| **Frontend (Primary)** | Next.js 14, React 18, TypeScript, Tailwind CSS |
| **Frontend (Alt.)** | Streamlit, Plotly, HTML/CSS/JS |
| **Icons** | Lucide React, Material Symbols |
| **Charts** | Recharts (Next.js), Plotly (Streamlit) |

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m 'Add my feature'`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Built with ❤️ by <b>Darshan , Soham and Akshay</b> — IDS/IPS
</p>
