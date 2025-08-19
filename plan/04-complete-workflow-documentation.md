# Phase 4: Complete Workflow Documentation

**Document Version:** 1.0
**Timestamp:** 2025-08-19 10:28:56

---

## 1. Introduction

This document provides a comprehensive mapping of all major user and system workflows within the HexStrike AI platform. It details the journey of a user request from the AI Agent through the client and server components, including standard execution paths, advanced AI-driven logic, error handling procedures, and state management.

---

## 2. Core Workflow: Standard Tool Execution

This is the most fundamental workflow, where the AI Agent requests the execution of a single, specific security tool.

### 2.1. User Journey & Process Flow

**User Journey:** An AI Agent needs to perform a specific task, such as scanning a target's ports. It decides to use Nmap for this purpose.

**Process Flow:**

1.  **AI Agent -> Client:** The AI Agent invokes the `nmap_scan` function exposed by the `hexstrike_mcp.py` client, passing arguments like `target`, `scan_type`, and `ports`.
2.  **Client-Side Execution:**
    *   The `@mcp.tool()` decorator in `hexstrike_mcp.py` intercepts the call.
    *   The `nmap_scan` function body executes. It packages the arguments into a JSON payload.
    *   The `HexStrikeClient` instance uses its `safe_post` method to send an HTTP POST request to the `/api/tools/nmap` endpoint on the `hexstrike_server.py`.
3.  **Server-Side Execution:**
    *   The Flask routing mechanism directs the request to the `nmap()` function handler.
    *   The handler parses the JSON payload to extract the Nmap parameters.
    *   It constructs the final shell command string (e.g., `nmap -sV -p 1-1000 example.com -T4 -Pn`).
    *   The handler calls the `execute_command_with_recovery()` function, passing the command and context.
4.  **Command Execution & Process Management:**
    *   The `EnhancedCommandExecutor` class is instantiated to run the command.
    *   A new subprocess is spawned using `subprocess.Popen`.
    *   The `ProcessManager` registers the new process, tracking its PID and start time.
    *   The executor's `_read_stdout` and `_read_stderr` threads capture the tool's output in real-time.
    *   The `_show_progress` thread displays a live progress bar in the server's console.
5.  **Response & Data Return:**
    *   Once the Nmap process completes, the `EnhancedCommandExecutor` collects the final return code, stdout, and stderr.
    *   This result dictionary is passed up to the API handler, which serializes it into a JSON response and sends it back to the client with an HTTP 200 OK status.
    *   The `HexStrikeClient` on the client-side receives the response.
    *   The `nmap_scan` function logs a summary of the result using the `ColoredFormatter` and returns the complete JSON result to the AI Agent.

### 2.2. Workflow Diagram

```mermaid
sequenceDiagram
    participant A as AI Agent
    participant C as hexstrike_mcp.py
    participant S as hexstrike_server.py
    participant E as EnhancedCommandExecutor
    participant P as ProcessManager
    participant T as Nmap Tool

    A->>C: nmap_scan(target="example.com", scan_type="-sV")
    Note over C: Constructs JSON payload
    C->>S: POST /api/tools/nmap
    S->>E: execute_command("nmap -sV -T4 -Pn example.com")
    E->>P: register_process(pid, command, process_obj)
    E->>T: Spawns subprocess
    T-->>E: Streams stdout/stderr
    T-->>E: Process finishes (exit code 0)
    E->>P: cleanup_process(pid)
    E-->>S: Returns result dict {success: true, ...}
    S-->>C: HTTP 200 OK with JSON body
    Note over C: Logs formatted result to console
    C-->>A: Returns JSON result
```

### 2.3. Error Handling Procedure

**Scenario:** The Nmap scan fails because the target host is down, causing Nmap to exit with a non-zero code.

1.  **Detection:** The `EnhancedCommandExecutor` on the server detects that the `nmap` subprocess returned a non-zero exit code.
2.  **Classification:** The `execute_command_with_recovery` function captures the `stderr` from the failed command (e.g., "Host seems down"). It passes this context to the `IntelligentErrorHandler`. The handler uses its regex patterns to classify the error as `TARGET_UNREACHABLE`.
3.  **Strategy Selection:** The error handler retrieves the list of `RecoveryStrategy` options for `TARGET_UNREACHABLE`. It selects the first viable strategy, which is `RETRY_WITH_BACKOFF`.
4.  **Recovery Execution:** The `execute_command_with_recovery` function executes the recovery action. It waits for the specified backoff period (e.g., 15 seconds) and then re-executes the original Nmap command.
5.  **Escalation:** If the retry also fails, the error handler selects the next strategy. If all retry attempts are exhausted, it will choose `ESCALATE_TO_HUMAN`.
6.  **Final Response:** The final API response to the client will have `success: false`, an `error` message detailing the failure, and a `recovery_info` object documenting the attempts made and the final outcome (e.g., "all_attempts_exhausted").

---

## 3. Advanced Workflow: AI-Driven Vulnerability Assessment

This workflow demonstrates the platform's intelligence, where the AI offloads the entire assessment strategy to the server's `IntelligentDecisionEngine`.

### 3.1. User Journey & Process Flow

**User Journey:** An AI Agent is given a high-level task: "Find all critical web vulnerabilities on example.com". Instead of manually choosing tools, it uses the platform's intelligence.

**Process Flow:**

1.  **AI Agent -> Client:** The AI agent calls the `intelligent_smart_scan(target="example.com", objective="comprehensive")` function.
2.  **Client -> Server:** The client makes a POST request to the `/api/intelligence/smart-scan` endpoint.
3.  **Server-Side Intelligence:**
    *   The `intelligent_smart_scan` handler on the server is invoked.
    *   It calls the `IntelligentDecisionEngine`'s `analyze_target` method. The engine runs a few initial recon tools (like `httpx` and a basic `nmap`) to build a `TargetProfile` for "example.com", identifying it as a `WEB_APPLICATION` running on `Apache` with `PHP`.
    *   The handler then calls the engine's `select_optimal_tools` method. Based on the `TargetProfile` and the "comprehensive" objective, the engine returns a prioritized list of tools, e.g., `['nuclei', 'sqlmap', 'dalfox', 'gobuster']`.
    *   The handler then loops through this list. For each tool, it calls the engine's `optimize_parameters` method. The engine returns the best parameters for that specific tool against the known target technology (e.g., for `gobuster`, it adds `-x php,txt`).
4.  **Execution Loop:** The handler executes each tool with its optimized parameters via the `EnhancedCommandExecutor`. The results of each execution are collected.
5.  **Aggregation and Response:** After the loop completes, the handler aggregates all the findings into a single, structured JSON object. This object, containing the results from all executed tools, is returned to the client.
6.  **Final Output:** The client receives the large JSON object and presents a summary to the AI agent, which can then parse the full results.

### 3.2. Workflow Diagram

```mermaid
sequenceDiagram
    participant A as AI Agent
    participant C as hexstrike_mcp.py
    participant S as hexstrike_server.py
    participant IDE as IntelligentDecisionEngine
    participant E as EnhancedCommandExecutor

    A->>C: intelligent_smart_scan(target="example.com")
    C->>S: POST /api/intelligence/smart-scan
    S->>IDE: analyze_target("example.com")
    IDE-->>S: Returns TargetProfile (Apache, PHP)
    S->>IDE: select_optimal_tools(Profile, "comprehensive")
    IDE-->>S: Returns Tool List ['nuclei', 'sqlmap', ...]
    loop For each tool in list
        S->>IDE: optimize_parameters(tool, Profile)
        IDE-->>S: Returns Optimized Params
        S->>E: execute_command(tool, optimized_params)
        E-->>S: Returns tool result
    end
    Note over S: Aggregates all results
    S-->>C: HTTP 200 OK with Aggregated JSON
    C-->>A: Returns comprehensive results
```

---

## 4. State Management Workflows

The platform is largely stateless on a per-request basis, but it manages two key types of state: process state and cache state.

### 4.1. Process State

*   **Managed by:** `ProcessManager` class on the server.
*   **State Data:** A dictionary `active_processes` stores information about every running subprocess, including its PID, command, start time, and status (`running`, `paused`, `terminated`).
*   **Workflow:**
    1.  When `EnhancedCommandExecutor` starts a tool, it calls `ProcessManager.register_process()`, adding the process to the dictionary.
    2.  An external API call to `/api/processes/list` or `/api/processes/status/<pid>` reads from this dictionary to report status.
    3.  A call to `/api/processes/terminate/<pid>` uses the PID to find the process object in the dictionary and terminate it.
    4.  Once a process finishes execution (either successfully or by termination), `EnhancedCommandExecutor` calls `ProcessManager.cleanup_process()` to remove it from the active registry.

### 4.2. Cache State

*   **Managed by:** `AdvancedCache` class on the server.
*   **State Data:** An `OrderedDict` stores cached command results, and separate dictionaries track access times and TTLs.
*   **Workflow:**
    1.  The `execute_command_async` function is called.
    2.  It first generates a cache key from the command string and parameters.
    3.  It calls `cache.get(key)`. The cache checks if the key exists and if its TTL has expired.
    4.  **Cache Hit:** If a valid entry is found, it is returned immediately, and the command is not executed. The access time is updated for the LRU policy.
    5.  **Cache Miss:** If no valid entry is found, the command proceeds to execution.
    6.  After a successful execution, the function calls `cache.set(key, result, ttl)`, storing the new result in the cache with a timestamp.
    7.  If the cache is full, the `_evict_lru()` method is called to remove the least recently used item before the new item is added.
    8.  A background thread, `_cleanup_expired`, runs periodically to purge all expired items.

---

## 5. API Interaction Flows

This section details the JSON structure for a typical API interaction.

### Example: `/api/tools/dirsearch`

1.  **Client Request (POST):** The `hexstrike_mcp.py` client sends the following JSON payload to the server:
    ```json
    {
      "url": "http://example.com",
      "extensions": "php,html,js,txt",
      "wordlist": "/usr/share/wordlists/dirsearch/common.txt",
      "threads": 30,
      "recursive": false,
      "additional_args": "--random-agents"
    }
    ```

2.  **Server Response (200 OK):** After execution, the server returns a JSON response like this:
    ```json
    {
      "success": true,
      "stdout": "[10:30:00] Starting...\n[10:30:01] 200 -  27B  - /index.html\n[10:30:02] 403 -  12B  - /admin/\n[10:30:05] 200 -  45B  - /robots.txt\n",
      "stderr": "",
      "return_code": 0,
      "timed_out": false,
      "partial_results": false,
      "execution_time": 5.123,
      "timestamp": "2025-08-19T10:30:05.123456",
      "recovery_info": {
        "attempts_made": 1,
        "recovery_applied": false,
        "recovery_history": []
      }
    }
    ```

3.  **Server Response (Error):** If the tool failed and recovery was attempted, the response might look like this:
    ```json
    {
      "success": false,
      "stdout": "",
      "stderr": "Error: Target not responding.",
      "return_code": 1,
      "timed_out": false,
      "partial_results": false,
      "execution_time": 35.456,
      "timestamp": "2025-08-19T10:35:40.456789",
      "recovery_info": {
        "attempts_made": 2,
        "recovery_applied": true,
        "recovery_history": [
          {
            "attempt": 1,
            "error": "Error: Target not responding.",
            "recovery_action": "RETRY_WITH_BACKOFF",
            "timestamp": "2025-08-19T10:35:05.000000"
          }
        ],
        "final_action": "all_attempts_exhausted"
      }
    }
    ```
