# Phase 5: Detailed Setup Instructions

**Document Version:** 1.0
**Timestamp:** 2025-08-19 10:29:53

---

## 1. Introduction

This document provides complete, step-by-step instructions for setting up the HexStrike AI platform. Following this guide will ensure that the environment is correctly configured with all necessary dependencies and tools for the platform to function as intended.

---

## 2. Environment Requirements

### 2.1. Operating System
*   **Recommended:** A Debian-based Linux distribution such as **Kali Linux (2024.1 or newer)** is highly recommended, as it includes most of the required external security tools by default.
*   **Supported:** Ubuntu 22.04 LTS, or other recent Debian-based distributions.
*   **Windows/macOS:** Not officially supported for the server environment due to the reliance on Linux-based security tools. The client can be run on any OS.

### 2.2. Software
*   **Python:** Version **3.8** or newer.
*   **Git:** For cloning the repository.
*   **python3-venv:** For creating an isolated Python environment.
*   **pip:** For installing Python packages.
*   **Web Browser (for Browser Agent):** Google Chrome or Chromium.
*   **ChromeDriver (for Browser Agent):** Must be installed and match the version of Chrome/Chromium.

---

## 3. Step-by-Step Installation

### Step 1: Install System Prerequisites

First, update your system and install the essential packages.

```bash
# For Debian-based systems (Ubuntu, Kali Linux)
sudo apt update && sudo apt upgrade -y
sudo apt install -y python3-pip python3-venv git curl
```

### Step 2: Clone the Repository

Clone the official HexStrike AI repository from GitHub.

```bash
git clone https://github.com/0x4m4/hexstrike-ai.git
cd hexstrike-ai
```

### Step 3: Set Up Python Environment

Create and activate a Python virtual environment to isolate the project's dependencies.

```bash
# Create the virtual environment
python3 -m venv hexstrike-env

# Activate the environment
# On Linux/macOS:
source hexstrike-env/bin/activate

# On Windows (for client-side setup):
# hexstrike-env\Scripts\activate
```

### Step 4: Install Python Dependencies

Install all the required Python libraries using the `requirements.txt` file.

```bash
pip install -r requirements.txt
```

### Step 5: Install External Security Tools

This is the most critical and potentially time-consuming step. The HexStrike AI server orchestrates over 150 external command-line tools which must be installed on the host system.

**On Kali Linux:** Most of these tools are pre-installed. You can verify their existence with `which <tool_name>`.

**On Ubuntu/Debian:** The following commands will install many of the required tools. Some may require different installation methods (e.g., from source, using Go).

#### Network & Reconnaissance Tools
```bash
sudo apt install -y nmap masscan rustscan amass subfinder nuclei fierce dnsenum \
                    theharvester responder net-tools enum4linux
# Note: 'netexec' (formerly crackmapexec) might require installation via pipx or from source.
# pipx install netexec
```

#### Web Application Security Tools
```bash
sudo apt install -y gobuster feroxbuster dirsearch ffuf dirb httpx-toolkit nikto \
                    sqlmap wpscan whatweb wafw00f
# Install Go-based tools
go install github.com/projectdiscovery/katana/cmd/katana@latest
go install github.com/jaeles-project/jaeles@latest
go install github.com/hakluke/hakrawler@latest
go install github.com/tomnomnom/gau@latest
go install github.com/tomnomnom/waybackurls@latest
go install github.com/OJ/arjun@latest
go install github.com/devanshbatham/ParamSpider@latest
go install github.com/hahwul/dalfox@latest
# Note: Move Go binaries to /usr/local/bin if not already in PATH
```

#### Authentication & Password Tools
```bash
sudo apt install -y hydra john hashcat medusa patator evil-winrm
```

#### Binary Analysis & Reverse Engineering Tools
```bash
sudo apt install -y gdb radare2 binwalk checksec strings objdump foremost steghide exiftool
# Ghidra, Pwntools, and Angr are installed via other means (e.g., pip for pwntools/angr, manual for Ghidra)
pip install pwntools angr
# Download and extract Ghidra from the official website.
```

#### Cloud & Container Security Tools
```bash
sudo apt install -y trivy kube-bench
pip install prowler scout-suite
# Install other tools like kube-hunter from their official repositories.
```

### Step 6: Install Browser Agent Requirements

For the Browser Agent feature to work, you need Google Chrome/Chromium and the matching ChromeDriver.

```bash
# Install Chromium (recommended)
sudo apt install -y chromium-browser chromium-chromedriver

# OR Install Google Chrome
wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" | sudo tee /etc/apt/sources.list.d/google-chrome.list
sudo apt update && sudo apt install -y google-chrome-stable
# Note: You may need to manually download and install the correct version of ChromeDriver.
```

---

## 4. Configuration Details

### 4.1. Server Configuration

Start the server using the `hexstrike_server.py` script.

```bash
# Start the server on the default port (8888)
python3 hexstrike_server.py

# Start the server on a custom port
python3 hexstrike_server.py --port 9999

# Start in debug mode for verbose logging
python3 hexstrike_server.py --debug
```

### 4.2. Environment Variables

The server can also be configured using environment variables:
*   `HEXSTRIKE_PORT`: Sets the listening port (e.g., `export HEXSTRIKE_PORT=9999`).
*   `HEXSTRIKE_HOST`: Sets the listening host address (e.g., `export HEXSTRIKE_HOST=0.0.0.0` to listen on all interfaces).

### 4.3. Client Configuration

The client configuration tells the AI Agent's environment how to connect to the HexStrike server. You must edit the `hexstrike-ai-mcp.json` file.

```json
{
  "mcpServers": {
    "hexstrike-ai": {
      "command": "python3",
      "args": [
        "/home/user/hexstrike-ai/hexstrike_mcp.py",
        "--server",
        "http://127.0.0.1:8888"
      ],
      "description": "HexStrike AI v6.0 - Advanced Cybersecurity Automation Platform.",
      "timeout": 300,
      "alwaysAllow": []
    }
  }
}
```
**Mandatory Changes:**
1.  **`args[0]`**: Replace `/home/user/hexstrike-ai/hexstrike_mcp.py` with the **absolute path** to the `hexstrike_mcp.py` script on your system.
2.  **`args[2]`**: Replace `http://127.0.0.1:8888` with the actual IP address and port of your running `hexstrike_server.py`.

**Security-Critical Option:**
*   **`alwaysAllow`**: For maximum security, leave this as an empty array `[]`. This ensures that the AI Agent will require user confirmation before executing commands. Setting this to `true` allows for fully autonomous execution, which can be dangerous.

---

## 5. Testing and Verification Procedures

### 5.1. Server Health Check

From a terminal, run the following `curl` command to check if the server is running and if it can detect the installed tools.

```bash
curl http://127.0.0.1:8888/health
```
A successful response will be a JSON object with `status: "healthy"` and a list of all detected tools.

### 5.2. API Logic Test

Test the `IntelligentDecisionEngine` by sending a request to the `analyze-target` endpoint.

```bash
curl -X POST http://127.0.0.1:8888/api/intelligence/analyze-target \
  -H "Content-Type: application/json" \
  -d '{"target": "example.com"}'
```
A successful response will be a JSON object containing a `target_profile`.

### 5.3. Client Connection Test

Run the client script directly with the `--debug` flag to verify it can connect to the server.

```bash
# Make sure your virtual environment is active
source hexstrike-env/bin/activate

# Run the client
python3 hexstrike_mcp.py --server http://127.0.0.1:8888 --debug
```
Look for log messages indicating a successful connection and health check.

---

## 6. Complete Deployment Instructions

### 6.1. Development
For development and local testing, running the Flask development server is sufficient:
```bash
python3 hexstrike_server.py --port 8888
```

### 6.2. Production
The built-in Flask server is **not suitable for production**. Use a production-grade WSGI server like Gunicorn or uWSGI, preferably behind a reverse proxy like Nginx.

**Example with Gunicorn:**

1.  **Install Gunicorn:**
    ```bash
    pip install gunicorn
    ```

2.  **Run the server:**
    ```bash
    # Binds to port 8888 on all interfaces with 4 worker processes
    gunicorn --workers 4 --bind 0.0.0.0:8888 hexstrike_server:app
    ```

### 6.3. Security Best Practices
*   **Isolation:** Run the `hexstrike_server.py` in a dedicated, isolated environment, such as a Docker container or a separate Virtual Machine (VM). This is **critical** to contain the impact of the powerful security tools it executes.
*   **Network Access:** Do not expose the server's API port to the public internet. It should only be accessible on a private network reachable by the client.
*   **User Privileges:** Run the server process as a non-root user with the minimum necessary permissions.
