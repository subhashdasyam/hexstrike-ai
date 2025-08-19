# Phase 6: Complete Business Logic Analysis

**Document Version:** 1.0
**Timestamp:** 2025-08-19 10:30:44

---

## 1. Introduction

This document provides an exhaustive analysis of the core business logic, algorithms, and decision-making processes that govern the HexStrike AI platform. It deconstructs the "intelligence" of the system, detailing how it analyzes targets, selects tools, handles errors, and generates workflows.

---

## 2. The Intelligent Decision Engine

The `IntelligentDecisionEngine` class is the central nervous system of the platform, responsible for transforming high-level objectives into concrete, optimized execution plans.

### 2.1. Algorithm: Target Profiling (`analyze_target`)

This algorithm creates a detailed, structured profile of a given target, which is fundamental for all subsequent decisions.

*   **Input:** A target string (e.g., "example.com", "http://192.168.1.1", "app.example.com/api/").
*   **Processing Logic Steps:**
    1.  **Target Type Classification:** The input string is classified into a `TargetType` enum (`WEB_APPLICATION`, `NETWORK_HOST`, `API_ENDPOINT`, etc.) using a series of regular expressions and string matching rules.
        *   `http://` or `https://` -> `WEB_APPLICATION`
        *   `/api/` in path -> `API_ENDPOINT`
        *   IP address format -> `NETWORK_HOST`
    2.  **Initial Reconnaissance:** The engine performs a lightweight, non-intrusive reconnaissance to gather essential data. This typically involves:
        *   DNS resolution to get IP addresses.
        *   A fast port scan (e.g., using `rustscan` or a quick `nmap`) on common ports to identify open services.
        *   HTTP requests (e.g., using `httpx`) to grab headers from web services.
    3.  **Technology Detection:** The gathered data (headers, response content) is matched against a predefined dictionary of signatures (`technology_signatures`) to identify the underlying technology stack (e.g., Apache, Nginx, PHP, WordPress).
    4.  **Attack Surface Calculation:** An `attack_surface_score` (0.0-10.0) is calculated using a weighted formula.
        *   **Base Score:** Determined by `TargetType` (e.g., `NETWORK_HOST` starts higher than `BINARY_FILE`).
        *   **Additive Factors:** Points are added for each open port, each discovered subdomain, and each identified technology. A known CMS (like WordPress) adds a significant value.
    5.  **Risk Level Determination:** The calculated `attack_surface_score` is mapped to a qualitative `risk_level` ("critical", "high", "medium", "low").
*   **Output:** A fully populated `TargetProfile` dataclass object containing all the discovered information.

### 2.2. Algorithm: Optimal Tool Selection (`select_optimal_tools`)

This algorithm selects the most appropriate security tools for a given task based on the target's profile and the user's stated objective.

*   **Input:** A `TargetProfile` object and an `objective` string ("comprehensive", "quick", or "stealth").
*   **Decision Matrix:** The core of this algorithm is a decision matrix that filters a master list of tools based on the objective.

| Objective         | Selection Logic                                                                                             | Example Output (for a WordPress Web Application)              |
| ----------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| **`quick`**       | Selects the top 3-4 tools with the highest effectiveness score for the given `TargetType`.                    | `['wpscan', 'nuclei', 'sqlmap']`                                |
| **`comprehensive`** | Selects all tools with an effectiveness score greater than 0.7 for the `TargetType`.                        | `['nmap', 'wpscan', 'gobuster', 'nuclei', 'sqlmap', 'dalfox', ...]` |
| **`stealth`**     | Selects only tools that are considered passive or have low interaction rates to avoid detection.              | `['amass', 'subfinder', 'waybackurls', 'httpx']`                  |

*   **Processing Logic Steps:**
    1.  The algorithm first retrieves a base list of tools from its `tool_effectiveness` knowledge base that are relevant to the `TargetProfile.target_type`.
    2.  It applies the filter logic from the decision matrix based on the `objective`.
    3.  It then enhances the list by adding technology-specific tools. For example, if the `TargetProfile.technologies` list contains `TechnologyStack.WORDPRESS`, the tool `wpscan` is guaranteed to be added to the list.
*   **Output:** A list of tool names (strings) to be executed.

### 2.3. Algorithm: Parameter Optimization (`optimize_parameters`)

This algorithm fine-tunes the command-line arguments for a given tool to maximize its effectiveness against a specific target.

*   **Input:** A tool name (string), a `TargetProfile` object, and a `context` dictionary (which can contain flags like `stealth: True`).
*   **Business Rules & Constraints:** The logic is implemented as a large set of tool-specific rules.

| Tool     | Condition                                        | Action (Parameter Change)                                |
| -------- | ------------------------------------------------ | -------------------------------------------------------- |
| `nmap`   | `context` contains `stealth: True`               | Set timing to `-T2`.                                     |
| `nmap`   | `TargetType` is `WEB_APPLICATION`                | Add common web ports (`80,443,8080`) to the scan.          |
| `gobuster` | `TargetProfile` technology is `PHP`              | Add `-x php,html,txt` to scan for PHP files.             |
| `gobuster` | `context` contains `aggressive: True`            | Increase thread count `-t 50`.                           |
| `sqlmap` | `TargetProfile` technology is `DOTNET`           | Add `--dbms=mssql` to focus on Microsoft SQL Server.     |
| `nuclei` | `TargetProfile` technology is `WORDPRESS`        | Add `-tags wordpress` to use WordPress-specific templates. |

*   **Output:** A dictionary containing the optimized parameters for the tool.

---

## 3. The Intelligent Error Handling System

This system provides resilience and automation by intelligently responding to tool failures.

### 3.1. Algorithm: Error Classification (`classify_error`)

*   **Input:** The `stderr` string from a failed process and the exception object.
*   **Processing Logic Steps:**
    1.  It first checks the type of the Python `Exception` for direct matches (e.g., `TimeoutError` maps to `ErrorType.TIMEOUT`).
    2.  If no direct match, it converts the `stderr` string to lowercase.
    3.  It iterates through a dictionary of predefined regular expression patterns (`error_patterns`). Each pattern is associated with an `ErrorType` enum.
    4.  The first pattern that matches the error string determines the classification.
*   **Output:** An `ErrorType` enum value (e.g., `ErrorType.RATE_LIMITED`).

### 3.2. Algorithm: Recovery Strategy Selection (`handle_tool_failure`)

*   **Input:** A classified `ErrorType`, the `tool_name`, and the execution `context` (including attempt count).
*   **Decision Logic:**
    1.  It retrieves a list of possible `RecoveryStrategy` objects from its `recovery_strategies` dictionary, which maps each `ErrorType` to a prioritized list of actions.
    2.  It filters this list to include only strategies that have not exceeded their `max_attempts` for the current context.
    3.  If multiple viable strategies remain, it "scores" them based on their `success_probability` and `estimated_time`. Strategies with higher probability and lower time are preferred.
    4.  The highest-scoring strategy is selected.
*   **Example Decision Path:**
    *   **Error:** `TIMEOUT` on `nmap`, attempt 1.
    *   **Viable Strategies:** `RETRY_WITH_BACKOFF`, `RETRY_WITH_REDUCED_SCOPE`, `SWITCH_TO_ALTERNATIVE_TOOL`.
    *   **Selection:** `RETRY_WITH_BACKOFF` is chosen as the first, least disruptive option.
    *   **Next Error:** `TIMEOUT` on `nmap`, attempt 2.
    *   **Selection:** `RETRY_WITH_REDUCED_SCOPE` might be chosen next, as a simple retry failed. The system would then adjust parameters (e.g., increase timeout value) and try again.
*   **Output:** The selected `RecoveryStrategy` object to be executed.

---

## 4. Specialized Workflow Managers

These classes contain business logic for generating high-level, multi-step plans for complex tasks.

### 4.1. `CTFWorkflowManager`

*   **Algorithm:** Generates a structured plan for solving a CTF challenge.
*   **Processing Logic:**
    1.  **Input:** A `CTFChallenge` object containing the `category`, `difficulty`, and `description`.
    2.  **Tool Selection:** It consults the `category_tools` dictionary to get a list of relevant tools for the specified category. It further refines this list by searching for keywords from the `description` (e.g., if "RSA" is in the description, it adds `rsatool`).
    3.  **Strategy Selection:** It retrieves a list of high-level solving strategies from its `solving_strategies` knowledge base (e.g., for "pwn", strategies include "buffer_overflow", "rop_chains").
    4.  **Time & Probability Calculation:** It uses a formula to estimate solve time and success probability, considering the challenge's base difficulty, the category's complexity multiplier, and a calculated "complexity score" from the description's length and keyword density.
*   **Output:** A structured workflow object containing the recommended tools, strategies, and metrics. The AI Agent is then responsible for executing this workflow.

### 4.2. `BugBountyWorkflowManager`

*   **Algorithm:** Generates a structured plan for bug bounty hunting.
*   **Processing Logic:**
    1.  **Input:** A `BugBountyTarget` object with the `domain`, `scope`, and `priority_vulns`.
    2.  **Reconnaissance Workflow:** It constructs a fixed, multi-phase reconnaissance plan by chaining predefined phases: Subdomain Discovery, HTTP Service Discovery, Content Discovery, and Parameter Discovery.
    3.  **Vulnerability Hunting Workflow:** It sorts the user-provided `priority_vulns` based on an internal `high_impact_vulns` dictionary which assigns a numerical `priority` to each vulnerability class (e.g., RCE=10, SQLi=9). It then creates a test plan that prioritizes the highest-impact vulnerabilities first.
*   **Output:** A structured assessment plan containing sub-workflows for each phase of the hunt.

---

## 5. Data Validation and Sanitization

*   **Input Validation:** The platform's primary validation occurs at the API endpoints in `hexstrike_server.py`. The Flask handlers check for the presence of required JSON keys (e.g., `target`, `command`, `url`). If a required key is missing, the server immediately returns an HTTP 400 Bad Request error.
*   **Data Sanitization:** **There is no significant data sanitization performed.** The system operates on the principle of implicit trust. It assumes that the input provided by the AI agent (and by extension, the user) is well-formed and non-malicious. Command-line arguments are directly concatenated into shell strings.
*   **Business Constraint:** This lack of sanitization is a core design choice. The platform is a power tool intended for security professionals in controlled environments. The business rule is that the user is fully responsible for the commands they instruct the AI to run. This design choice prioritizes flexibility and power over enforcing security constraints on the input, which is a common trade-off in professional security tooling.
