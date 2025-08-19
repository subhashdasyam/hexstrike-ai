# Phase 8: Complete Code Reference

**Document Version:** 1.0
**Timestamp:** 2025-08-19 10:32:37

---

## 1. Introduction

This document is a comprehensive technical reference guide for developers working with the HexStrike AI platform. It provides quick access to all API endpoints, MCP tool functions, core classes, error types, and architectural patterns used in the codebase.

---

## 2. API Endpoint Reference

The `hexstrike_server.py` exposes the following RESTful API endpoints. All endpoints expect and return JSON unless otherwise noted.

### 2.1. Core Endpoints

| Method | Endpoint Path        | Function Handler  | Expected Payload/Query Keys    | Description                                                                 |
| ------ | -------------------- | ----------------- | ------------------------------ | --------------------------------------------------------------------------- |
| `GET`  | `/health`            | `health_check`    | N/A                            | Checks server health and verifies the availability of all external tools.   |
| `POST` | `/api/command`       | `generic_command` | `command` (str), `use_cache` (bool) | Executes an arbitrary shell command on the server.                        |
| `GET`  | `/api/cache/stats`   | `cache_stats`     | N/A                            | Returns performance statistics for the command cache.                     |
| `POST` | `/api/cache/clear`   | `clear_cache`     | N/A                            | Clears all entries from the command cache.                                |
| `GET`  | `/api/telemetry`     | `get_telemetry`   | N/A                            | Returns system and application performance metrics.                       |

### 2.2. Tool Execution Endpoints

These endpoints are used to execute specific security tools. They all follow a similar pattern.

| Method | Endpoint Path           | Function Handler | Expected Payload Keys                                 | Description                                        |
| ------ | ----------------------- | ---------------- | ----------------------------------------------------- | -------------------------------------------------- |
| `POST` | `/api/tools/nmap`       | `nmap`           | `target`, `scan_type`, `ports`, `additional_args`     | Executes the Nmap port scanner.                    |
| `POST` | `/api/tools/gobuster`   | `gobuster`       | `url`, `mode`, `wordlist`, `additional_args`          | Executes the Gobuster content discovery tool.      |
| `POST` | `/api/tools/nuclei`     | `nuclei`         | `target`, `severity`, `tags`, `template`, `additional_args` | Executes the Nuclei vulnerability scanner.         |
| `POST` | `/api/tools/sqlmap`     | `sqlmap`         | `url`, `data`, `additional_args`                      | Executes the SQLMap SQL injection tool.            |
| `POST` | `/api/tools/prowler`    | `prowler`        | `provider`, `profile`, `region`, `checks`, `output_dir` | Executes the Prowler cloud security tool.          |
| `POST` | `/api/tools/ghidra`     | `ghidra`         | `binary`, `project_name`, `script_file`, `analysis_timeout` | Executes a headless Ghidra analysis.               |
| `...`  | `...`                   | `...`            | `...`                                                 | *(The server has an endpoint for each of the 150+ tools)* |

### 2.3. Process Management Endpoints

| Method | Endpoint Path                      | Function Handler       | Description                                              |
| ------ | ---------------------------------- | ---------------------- | -------------------------------------------------------- |
| `GET`  | `/api/processes/list`              | `list_processes`       | Returns a list of all currently active tool processes.   |
| `GET`  | `/api/processes/status/<int:pid>`  | `get_process_status`   | Gets the detailed status of a specific process by its PID. |
| `POST` | `/api/processes/terminate/<int:pid>`| `terminate_process`    | Terminates a running process.                            |
| `POST` | `/api/processes/pause/<int:pid>`    | `pause_process`        | Pauses a running process (sends SIGSTOP).                |
| `POST` | `/api/processes/resume/<int:pid>`   | `resume_process`       | Resumes a paused process (sends SIGCONT).                |
| `GET`  | `/api/processes/dashboard`         | `process_dashboard`    | Returns a visually formatted dashboard of active processes. |

### 2.4. Intelligence Endpoints

| Method | Endpoint Path                         | Function Handler           | Description                                                              |
| ------ | ------------------------------------- | -------------------------- | ------------------------------------------------------------------------ |
| `POST` | `/api/intelligence/analyze-target`    | `analyze_target`           | Analyzes a target and returns a detailed `TargetProfile`.                |
| `POST` | `/api/intelligence/select-tools`      | `select_optimal_tools`     | Selects the best tools for a given target and objective.                 |
| `POST` | `/api/intelligence/optimize-parameters`| `optimize_tool_parameters`| Optimizes the parameters for a specific tool against a target.           |
| `POST` | `/api/intelligence/create-attack-chain`| `create_attack_chain`      | Generates a multi-stage attack plan using the `IntelligentDecisionEngine`.|
| `POST` | `/api/intelligence/smart-scan`        | `intelligent_smart_scan`   | Executes a full, AI-driven vulnerability scan.                           |

---

## 3. MCP Tool Function Reference

The `hexstrike_mcp.py` script exposes its entire toolset to a connected AI Agent via functions decorated with `@mcp.tool()`. This provides a simple, Pythonic interface to the powerful backend.

### 3.1. Network Tools

| Function Signature                                                                                   | Description                                                                                             |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `nmap_scan(target: str, scan_type: str = "-sV", ports: str = "", additional_args: str = "")`           | Executes an Nmap scan. `scan_type` can be any valid Nmap flag (e.g., `-sC`, `-O`).                      |
| `rustscan_fast_scan(target: str, ports: str = "", ulimit: int = 5000, ...)`                           | Executes Rustscan for ultra-fast port scanning.                                                         |
| `masscan_high_speed(target: str, ports: str = "1-65535", rate: int = 1000, ...)`                      | Executes Masscan for high-speed, large-scale port scanning.                                             |
| `autorecon_comprehensive(target: str, output_dir: str = "/tmp/autorecon", ...)`                       | Executes AutoRecon for fully automated, comprehensive reconnaissance.                                   |
| `responder_credential_harvest(interface: str = "eth0", duration: int = 300, ...)`                    | Executes Responder to perform LLMNR, NBT-NS and MDNS poisoning for credential harvesting.               |

### 3.2. Web Application Tools

| Function Signature                                                                                   | Description                                                                                             |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `gobuster_scan(url: str, mode: str = "dir", wordlist: str = "...", additional_args: str = "")`         | Executes a Gobuster scan. `mode` can be `dir`, `dns`, `fuzz`, or `vhost`.                                 |
| `nuclei_scan(target: str, severity: str = "", tags: str = "", template: str = "", ...)`               | Executes the Nuclei vulnerability scanner. Can filter by `severity` (`critical`, `high`, etc.) and `tags`. |
| `sqlmap_scan(url: str, data: str = "", ...)`                                                          | Executes SQLMap for automated SQL injection testing.                                                    |
| `dalfox_xss_scan(url: str, blind: bool = False, mining_dom: bool = True, ...)`                         | Executes Dalfox for advanced XSS vulnerability scanning.                                                |
| `wpscan_analyze(url: str, ...)`                                                                       | Executes WPScan for WordPress vulnerability analysis.                                                   |

*(Note: The above tables are a representative sample. The full codebase contains over 150 such tool functions, each documented with a docstring explaining its parameters and purpose.)*

---

## 4. Core Class Quick Reference

### 4.1. Server-Side Classes (`hexstrike_server.py`)

| Class                         | Key Methods                                                                | Purpose                                                                                                                                                             |
| ----------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`IntelligentDecisionEngine`** | `analyze_target`, `select_optimal_tools`, `optimize_parameters`            | The AI brain of the server. Analyzes targets and makes strategic decisions about which tools to use and how to configure them for maximum effectiveness.              |
| **`EnhancedCommandExecutor`** | `execute`                                                                  | A sophisticated `subprocess` wrapper responsible for running external tools, capturing their output in real-time, and handling timeouts.                          |
| **`IntelligentErrorHandler`** | `handle_tool_failure`, `classify_error`                                    | The core of the resiliency system. It classifies errors from failed commands and selects the best recovery strategy, such as retrying or switching tools.           |
| **`ProcessManager`**          | `register_process`, `terminate_process`, `list_active_processes`, `pause_process` | A thread-safe manager for all active subprocesses. It allows for tracking, monitoring, and lifecycle management (terminating, pausing, resuming) of running tools. |
| **`AdvancedCache`**           | `get`, `set`, `clear`, `get_stats`                                         | An in-memory caching system with TTL and LRU eviction policies to store command results, significantly improving performance by avoiding redundant executions.     |
| **`BrowserAgent`**            | `setup_browser`, `navigate_and_inspect`, `close_browser`                   | An agent that controls a headless Chrome browser via Selenium. Used for inspecting JavaScript-heavy web applications, taking screenshots, and analyzing the DOM. |

### 4.2. Client-Side Classes (`hexstrike_mcp.py`)

| Class                 | Key Methods                                      | Purpose                                                                                                                                   |
| --------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **`HexStrikeClient`** | `safe_get`, `safe_post`, `execute_command`       | The communication hub for the client. It handles all HTTP requests to the server's API, including connection retries and error handling.      |
| **`ColoredFormatter`**| `format`                                         | A custom Python logging formatter that adds a consistent, color-coded, and emoji-prefix'd theme to all console output, enhancing readability. |

---

## 5. Error Codes and Messages

The platform uses a defined set of `ErrorType` enums for classifying failures, rather than numerical codes.

| ErrorType Enum            | Typical `stderr` Message Patterns                                | Description                                                                                                 |
| ------------------------- | ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `TIMEOUT`                 | `timeout`, `timed out`, `operation timed out`                    | The command took longer than the configured `COMMAND_TIMEOUT` to complete.                                  |
| `PERMISSION_DENIED`       | `permission denied`, `access denied`, `sudo required`            | The user running the server lacks the necessary file system or system-level permissions to execute the tool. |
| `NETWORK_UNREACHABLE`     | `network unreachable`, `connection refused`, `no route to host`  | The server could not establish a network connection to the target.                                          |
| `RATE_LIMITED`            | `rate limit`, `too many requests`, `429`, `throttled`            | The target has detected a high volume of requests and is temporarily blocking the server.                   |
| `TOOL_NOT_FOUND`          | `command not found`, `no such file or directory`                 | The specified security tool is not installed on the server or is not in the system's `$PATH`.               |
| `INVALID_PARAMETERS`      | `invalid argument`, `unknown option`, `syntax error`             | The command was constructed with flags or parameters that the tool does not recognize.                      |
| `AUTHENTICATION_FAILED`   | `authentication failed`, `login failed`, `invalid credentials`   | An operation requiring authentication failed due to incorrect credentials.                                  |
| `TARGET_UNREACHABLE`      | `target unreachable`, `host not found`, `dns resolution failed`  | The target host could not be reached or resolved.                                                           |
| `PARSING_ERROR`           | `parse error`, `invalid format`, `malformed`, `json decode error`| The tool failed while trying to parse an input file or response.                                            |

---

## 6. Database Interactions

The HexStrike AI platform **does not use a persistent database**. All state, including the process list (`ProcessManager`) and command results (`AdvancedCache`), is managed in-memory.

**Architectural Implication:** This makes the server ephemeral and easy to deploy, but it also means that all cache and process history is lost when the server is restarted.

---

## 7. Code Style and Design Patterns

*   **Code Style:** The Python code adheres to the **PEP 8** style guide. It is well-commented, uses type hints for clarity, and is organized into logical sections.
*   **Key Design Patterns:**
    *   **Facade:** The `hexstrike_mcp.py` script and its collection of `@mcp.tool` functions serve as a classic Facade pattern. It provides a simple, high-level interface to the complex and powerful backend system.
    *   **Strategy:** The `IntelligentErrorHandler` uses the Strategy pattern. It encapsulates different recovery algorithms (e.g., `RETRY_WITH_BACKOFF`, `SWITCH_TO_ALTERNATIVE_TOOL`) in `RecoveryStrategy` objects and selects one at runtime based on the error context.
    *   **Singleton-like Instances:** The server script creates global, singleton-like instances of its core manager classes (`decision_engine`, `error_handler`, `cache`, etc.). This provides a single point of access to these services throughout the application's lifecycle.
    *   **Observer (Implicit):** The `EnhancedCommandExecutor` implicitly acts as a subject, with the `ProcessManager` and `TelemetryCollector` acting as observers that are notified of process creation and completion.
    *   **Rule Engine:** The `IntelligentDecisionEngine` and `IntelligentErrorHandler` use dictionaries as simple, heuristic-based rule engines to make decisions (e.g., matching error strings to `ErrorType`s, matching target technologies to tool parameters).
