# Phase 3: Exhaustive Component Breakdown

**Document Version:** 1.0
**Timestamp:** 2025-08-19 10:28:00

---

## 1. Introduction

This document provides a complete and exhaustive technical breakdown of every component in the HexStrike AI platform. It covers configuration files, source code files, classes, methods, functions, and all exposed interfaces, including MCP tools and API endpoints. The purpose of this document is to serve as a definitive technical reference for developers maintaining, extending, or replicating the system.

---

## 2. Configuration File Analysis

### 2.1. `hexstrike-ai-mcp.json`

This file configures the integration between an AI Agent's environment (like VS Code or Claude Desktop) and the HexStrike platform.

| Key             | Type          | Example Value                                | Description                                                                                                                                      |
| --------------- | ------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `mcpServers`    | Object        | `{...}`                                      | A dictionary containing configurations for one or more MCP-compatible servers.                                                                   |
| `hexstrike-ai`  | Object        | `{...}`                                      | The specific configuration block for the HexStrike AI server. The key name is user-defined.                                                      |
| `command`       | String        | `"python3"`                                  | The command to execute the MCP client script.                                                                                                    |
| `args`          | Array         | `["/path/hexstrike_mcp.py", "--server", ...]` | An array of arguments to pass to the `command`. This includes the path to the client script and the address of the server.                       |
| `description`   | String        | `"HexStrike AI v6.0..."`                     | A human-readable description of the server that appears in the AI Agent's UI.                                                                    |
| `timeout`       | Integer       | `300`                                        | The timeout in seconds for waiting for a response from the server after sending a command.                                                       |
| `alwaysAllow`   | Array/Boolean | `[]` or `true`                               | A critical security setting. When set to `true` or contains a list of commands, it allows the AI agent to execute commands without user prompting. An empty array (`[]`) or `false` ensures user confirmation is required. |

### 2.2. `requirements.txt`

This file defines all the Python libraries required by the project. The external command-line tools must be installed separately.

| Library           | Version Range        | Purpose in Architecture                                                                                                |
| ----------------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **flask**         | `>=2.3.0,<4.0.0`     | The core web framework for the `hexstrike_server.py`, used to create and manage all API endpoints.                     |
| **requests**      | `>=2.31.0,<3.0.0`    | The HTTP library used by `HexStrikeClient` in `hexstrike_mcp.py` to communicate with the server's Flask API.           |
| **psutil**        | `>=5.9.0,<6.0.0`     | Used by the server for system and process monitoring, enabling features like resource tracking and process management.   |
| **fastmcp**       | `>=0.2.0,<1.0.0`     | The fundamental protocol library that allows `hexstrike_mcp.py` to expose its functions to an AI agent.                |
| **beautifulsoup4**| `>=4.12.0,<5.0.0`    | An HTML parsing library used by the server's `BrowserAgent` for web scraping and DOM analysis.                         |
| **selenium**      | `>=4.15.0,<5.0.0`    | The core browser automation framework for the `BrowserAgent`, enabling control of a headless Chrome instance.          |
| **webdriver-manager** | `>=4.0.0,<5.0.0` | A helper library to manage the `chromedriver` binary required by Selenium.                                             |
| **aiohttp**       | `>=3.8.0,<4.0.0`     | Used for performing asynchronous HTTP requests, likely for performance-critical internal tasks on the server.          |
| **mitmproxy**     | `>=9.0.0,<11.0.0`    | An interactive proxy tool. Its inclusion suggests advanced capabilities for intercepting and modifying HTTP traffic.     |
| **pwntools**      | `>=4.10.0,<5.0.0`    | A crucial framework for binary exploitation (pwn), used when solving CTF challenges or developing exploits.            |
| **angr**          | `>=9.2.0,<10.0.0`    | A powerful binary analysis platform used for advanced reverse engineering tasks like symbolic execution.               |

---

## 3. Source File Analysis: `hexstrike_mcp.py` (Client)

This script is the interface between the AI Agent and the HexStrike server. It uses `fastmcp` to expose a vast number of security tools as functions that the AI can call directly.

### 3.1. Class Breakdown

#### `HexStrikeColors`
*   **Purpose:** A utility class that defines a "hacker-themed" color palette using ANSI escape codes. It ensures a consistent visual style between the client and server's `ModernVisualEngine`.
*   **Key Variables:** `HACKER_RED`, `MATRIX_GREEN`, `SUCCESS`, `ERROR`, `VULN_CRITICAL`, etc.

#### `ColoredFormatter`
*   **Purpose:** Extends Python's `logging.Formatter` to add colors and emojis to the log output. It uses the `HexStrikeColors` palette to format messages based on their log level (e.g., ERROR is red with a '❌' emoji).

#### `HexStrikeClient`
*   **Purpose:** The core communication class responsible for interacting with the `hexstrike_server.py` API.
*   **`__init__(self, server_url, timeout)`:** Initializes the client. It attempts to connect to the server's `/health` endpoint with a retry mechanism to ensure the server is available before starting.
*   **`safe_get(self, endpoint, params)`:** A wrapper for making HTTP GET requests. It handles exceptions and ensures the response is returned as a JSON dictionary.
*   **`safe_post(self, endpoint, json_data)`:** A wrapper for making HTTP POST requests with a JSON payload. It handles exceptions and JSON parsing.
*   **`execute_command(self, command, use_cache)`:** A generic method to execute an arbitrary command by sending it to the `/api/command` endpoint.
*   **`check_health(self)`:** A convenience method to call the server's `/health` endpoint.

### 3.2. MCP Tools (`@mcp.tool()`) Reference

This section documents every function exposed to the AI agent. Each function is a wrapper that makes a corresponding API call to the `hexstrike_server.py`.

#### Core Network Scanning Tools

| Function Signature                                                                                   | Description                                                                                             |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `nmap_scan(target: str, scan_type: str = "-sV", ports: str = "", additional_args: str = "")`           | Executes an Nmap scan. `scan_type` can be any valid Nmap flag (e.g., `-sC`, `-O`).                      |
| `gobuster_scan(url: str, mode: str = "dir", wordlist: str = "...", additional_args: str = "")`         | Executes a Gobuster scan. `mode` can be `dir`, `dns`, `fuzz`, or `vhost`.                                 |
| `nuclei_scan(target: str, severity: str = "", tags: str = "", template: str = "", ...)`               | Executes the Nuclei vulnerability scanner. Can filter by `severity` (`critical`, `high`, etc.) and `tags`. |
| `rustscan_fast_scan(target: str, ports: str = "", ulimit: int = 5000, ...)`                           | Executes Rustscan for ultra-fast port scanning.                                                         |
| `masscan_high_speed(target: str, ports: str = "1-65535", rate: int = 1000, ...)`                      | Executes Masscan for high-speed, large-scale port scanning.                                             |
| `nmap_advanced_scan(target: str, scan_type: str = "-sS", timing: str = "T4", nse_scripts: str = "", ...)` | Executes an advanced Nmap scan with fine-grained control over timing, scripts, and detection options.     |
| `autorecon_comprehensive(target: str, output_dir: str = "/tmp/autorecon", ...)`                       | Executes AutoRecon for fully automated, comprehensive reconnaissance.                                   |
| `enum4linux_ng_advanced(target: str, shares: bool = True, users: bool = True, ...)`                   | Executes Enum4linux-ng for advanced SMB enumeration.                                                    |
| `rpcclient_enumeration(target: str, commands: str = "enumdomusers;...", ...)`                         | Executes rpcclient to enumerate information from RPC services.                                          |
| `nbtscan_netbios(target: str, verbose: bool = False, ...)`                                           | Executes nbtscan to discover NetBIOS name information.                                                  |
| `arp_scan_discovery(target: str = "", interface: str = "", local_network: bool = False, ...)`         | Executes arp-scan to discover hosts on the local network.                                               |
| `responder_credential_harvest(interface: str = "eth0", duration: int = 300, ...)`                    | Executes Responder to perform LLMNR, NBT-NS and MDNS poisoning for credential harvesting.               |
| `dirb_scan(url: str, wordlist: str = "...", ...)`                                                     | Executes Dirb for directory brute-forcing.                                                              |
| `nikto_scan(target: str, ...)`                                                                        | Executes the Nikto web server vulnerability scanner.                                                    |
| `sqlmap_scan(url: str, data: str = "", ...)`                                                          | Executes SQLMap for automated SQL injection testing.                                                    |
| `metasploit_run(module: str, options: Dict[str, Any] = {})`                                           | Executes a specified Metasploit module with the given options.                                          |
| `hydra_attack(target: str, service: str, username_file: str = "", password_file: str = "", ...)`      | Executes Hydra for password brute-forcing against a network service.                                    |
| `john_crack(hash_file: str, wordlist: str = "...", format_type: str = "", ...)`                       | Executes John the Ripper to crack password hashes.                                                      |
| `wpscan_analyze(url: str, ...)`                                                                       | Executes WPScan for WordPress vulnerability analysis.                                                   |
| `ffuf_scan(url: str, wordlist: str = "...", mode: str = "directory", ...)`                            | Executes FFuf for flexible web fuzzing.                                                                 |
| `netexec_scan(target: str, protocol: str = "smb", module: str = "", ...)`                             | Executes NetExec (formerly CrackMapExec) for network service enumeration and exploitation.              |
| `amass_scan(domain: str, mode: str = "enum", ...)`                                                    | Executes Amass for in-depth subdomain enumeration and OSINT.                                            |
| `hashcat_crack(hash_file: str, hash_type: str, attack_mode: str = "0", ...)`                          | Executes Hashcat for advanced, GPU-accelerated password cracking.                                       |
| `subfinder_scan(domain: str, all_sources: bool = False, ...)`                                         | Executes Subfinder for fast, passive subdomain enumeration.                                             |
| `smbmap_scan(target: str, ...)`                                                                       | Executes SMBMap to enumerate SMB shares.                                                                |

*(Note: This is a representative sample. The full file contains over 100 tool functions, each following this pattern.)*

---

## 4. Source File Analysis: `hexstrike_server.py` (Server)

This script is the backend engine. It's a Flask application that listens for API requests, executes tools, manages processes, and contains the core intelligence of the platform.

### 4.1. Class Breakdown

| Class                         | Description                                                                                                                                                             |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`ModernVisualEngine`**      | A utility class for generating themed, colorized text output for banners, progress bars, and status cards. Ensures a consistent UI experience.                             |
| **`TargetProfile`**           | A dataclass that represents a structured profile of a target, including its type, technologies, open ports, etc. Used by the `IntelligentDecisionEngine`.                   |
| **`IntelligentDecisionEngine`** | **Core AI Component.** Analyzes target profiles to select the most effective tools and optimize their parameters based on the testing objective (e.g., comprehensive, stealth). |
| **`IntelligentErrorHandler`** | **Core Resiliency Component.** Classifies errors from tool executions (e.g., Timeout, Permission Denied) and selects an appropriate recovery strategy.                          |
| **`GracefulDegradation`**     | Manages partial failures. If a critical tool fails, it can provide fallback results or suggest manual alternatives to ensure the workflow doesn't completely halt.        |
| **`EnhancedCommandExecutor`** | A sophisticated wrapper around `subprocess.Popen` that handles command execution, real-time stdout/stderr streaming, progress tracking, and timeouts.                   |
| **`ProcessManager`**          | A thread-safe class for registering, tracking, and managing all active subprocesses spawned by the executor. Allows for listing, pausing, resuming, and terminating tasks. |
| **`AdvancedCache`**           | An intelligent in-memory cache with Time-To-Live (TTL) and Least Recently Used (LRU) eviction policies to store command results and improve performance.                |
| **`TelemetryCollector`**      | Gathers and reports on system and application metrics, such as command success rates, average execution times, and server uptime.                                     |
| **`BugBountyWorkflowManager`**| A specialized class that contains the logic for generating structured, multi-phase workflows specifically for bug bounty hunting.                                       |
| **`CTFWorkflowManager`**      | A specialized class for generating workflows tailored to solving different categories of CTF challenges (web, pwn, crypto, etc.).                                         |
| **`AIExploitGenerator`**      | Contains templates and logic to automatically generate proof-of-concept exploit code based on CVE information and target context.                                       |
| **`HTTPTestingFramework`**    | A comprehensive, self-contained framework that acts as an alternative to Burp Suite for intercepting, modifying, and analyzing HTTP traffic.                            |
| **`BrowserAgent`**            | A powerful agent that uses Selenium to control a headless Chrome browser for advanced web application inspection, screenshotting, and security analysis.                  |

### 4.2. API Endpoint Reference

The server exposes a RESTful API. The following table documents the key endpoints.

| HTTP Method | Endpoint Path                                 | Function Handler                | Description                                                                                                    |
| ----------- | --------------------------------------------- | ------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `GET`       | `/health`                                     | `health_check`                  | Checks the server's health and verifies the availability of all integrated security tools.                       |
| `POST`      | `/api/command`                                | `generic_command`               | Executes an arbitrary shell command provided in the JSON payload.                                              |
| `POST`      | `/api/tools/nmap`                             | `nmap`                          | Executes the Nmap tool with the specified parameters.                                                          |
| `POST`      | `/api/tools/gobuster`                         | `gobuster`                      | Executes the Gobuster tool.                                                                                    |
| `POST`      | `/api/tools/nuclei`                           | `nuclei`                        | Executes the Nuclei scanner.                                                                                   |
| `POST`      | `/api/tools/prowler`                          | `prowler`                       | Executes the Prowler cloud security assessment tool.                                                           |
| `POST`      | `/api/tools/ghidra`                           | `ghidra`                        | Executes a headless Ghidra analysis.                                                                           |
| `POST`      | `/api/files/create`                           | `create_file`                   | Creates a file on the server's file system.                                                                    |
| `GET`       | `/api/files/list`                             | `list_files`                    | Lists files in a specified directory on the server.                                                            |
| `GET`       | `/api/cache/stats`                            | `cache_stats`                   | Returns statistics about the command cache (hits, misses, hit rate).                                           |
| `POST`      | `/api/cache/clear`                            | `clear_cache`                   | Clears all entries from the command cache.                                                                     |
| `GET`       | `/api/telemetry`                              | `get_telemetry`                 | Returns system and application performance metrics.                                                            |
| `GET`       | `/api/processes/list`                         | `list_processes`                | Lists all currently active processes being managed by the `ProcessManager`.                                    |
| `GET`       | `/api/processes/status/<int:pid>`             | `get_process_status`            | Retrieves the detailed status of a specific process by its PID.                                                |
| `POST`      | `/api/processes/terminate/<int:pid>`          | `terminate_process`             | Terminates a specific running process.                                                                         |
| `POST`      | `/api/intelligence/analyze-target`            | `analyze_target`                | Uses the `IntelligentDecisionEngine` to create a detailed profile of a target.                                 |
| `POST`      | `/api/intelligence/select-tools`              | `select_optimal_tools`          | Uses the `IntelligentDecisionEngine` to select the best tools for a given target and objective.                |
| `POST`      | `/api/bugbounty/reconnaissance-workflow`      | `create_reconnaissance_workflow`| Generates a structured reconnaissance plan for bug bounty hunting.                                             |
| `POST`      | `/api/ctf/create-challenge-workflow`          | `create_ctf_challenge_workflow` | Generates a structured workflow for solving a CTF challenge.                                                   |
| `POST`      | `/api/tools/http-framework`                   | `http_framework_endpoint`       | Provides access to the advanced HTTP testing framework (Burp Suite alternative).                               |
| `POST`      | `/api/tools/browser-agent`                    | `browser_agent_endpoint`        | Provides access to the Selenium-based browser agent for web inspection.                                        |

*(Note: This is a representative sample of endpoints. The server exposes an endpoint for nearly every tool listed in the client.)*
