# 🛡️ StegoShield
### Steganographic Malware Carrier Detection & Static Analysis Suite

A defensive cybersecurity research prototype designed for digital forensics, malware triage, and academic demonstration.

## 📸 Interface Preview

### 🏠 Executive Dashboard
StegoShield Dashboard

### 🔍 Threat Scorecard & Static Analysis
StegoShield Analysis

## 🚀 Installation & Setup

### 🐧 Linux (Kali, Parrot OS, Ubuntu, Debian, Mint)

**Option A: Automated Installation**
```bash
git clone https://github.com/Darshan-builds/stegoshield.git
cd stegoshield
chmod +x install.sh && ./install.sh
```

**Option B: Manual Installation**
```bash
sudo apt update
sudo apt install -y python3-venv python3-full libgl1 libegl1 libxkbcommon-x11-0 libxcb-cursor0

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

### 🪟 Windows
```bash
git clone https://github.com/Darshan-builds/stegoshield.git
cd stegoshield
pip install -r requirements.txt
python app.py
```
Or double-click `run.bat`.

### 🍎 macOS
```bash
git clone https://github.com/Darshan-builds/stegoshield.git
cd stegoshield
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

## ✨ Features & Detection Engine

| Module | Detection Capability |
|---|---|
| 🔐 Cryptographic Fingerprinting | MD5, SHA-1, SHA-256, SHA-384, SHA-512 |
| 📋 Magic Byte Validator | Detects file extension and header mismatches |
| 📊 Shannon Entropy | Detects unusual randomness in files |
| 📎 Trailing Data Detection | Identifies hidden data after image markers |
| 🔬 LSB Analysis | Statistical analysis of image data |
| 🧩 PNG Parser | Inspects PNG chunks and abnormalities |
| 🖼️ JPEG Parser | Scans JPEG markers and suspicious payloads |
| 🔤 String & URL Heuristics | Extracts URLs, IPs and suspicious keywords |
| 🗂️ Nested Signature Scanner | Detects embedded executables and archives |
| 🛡️ Weighted Risk Engine | Generates an explainable 0–100 threat score |
| 📄 Forensic Reporting | Generates JSON and HTML reports |

## 🏗️ Project Architecture

```text
stegoshield/
├── core/
├── gui/
├── config/
├── demo/
├── fonts/
├── tests/
├── assets/
├── install.sh
├── run.sh
├── run.bat
├── app.py
├── requirements.txt
└── README.md
```

## 🧪 Automated Unit Testing

Run the test suite:

```bash
python -m pytest tests/ -v
```

**Reported test result:** 28 passed.

## ⚖️ Ethical & Defensive Scope

- Performs non-destructive offline static analysis.
- Does not execute embedded binaries, shellcode, or scripts.
- Designed for malware analysis, digital forensics, and cybersecurity education.

## 📄 License

This project is licensed under the MIT License.
