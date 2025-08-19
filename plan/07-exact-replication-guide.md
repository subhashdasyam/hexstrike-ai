# Phase 7: Exact Replication Guide

**Document Version:** 1.0
**Timestamp:** 2025-08-19 10:31:38

---

## 1. Introduction

This guide provides a comprehensive, step-by-step process for a developer to recreate the HexStrike AI platform from scratch. It builds upon the architectural and component analysis to provide a practical roadmap, highlighting potential pitfalls, best practices, and a full testing and troubleshooting strategy. The goal is to enable an exact replication of the project's functionality.

---

## 2. Phase 1: Environment and Dependency Foundation

The foundation of the project is a correctly configured environment. Errors in this phase will cascade and cause issues later.

### 2.1. Replication Process

1.  **Set Up the Host Environment:** Follow the instructions in `05-detailed-setup-instructions.md` to prepare your host system (preferably Kali Linux), create a Python virtual environment, and clone the source repository.
2.  **Install Python Dependencies:** Run `pip install -r requirements.txt` within your activated virtual environment.
3.  **Install External Tools:** This is the most common point of failure.
    *   **Systematic Installation:** Create a shell script (`install_tools.sh`) to automate the installation of the 150+ tools. Use the `apt-get` and `go install` commands provided in the setup guide.
    *   **Verification Loop:** After running your installation script, use the `/health` endpoint as your ground truth. Start the server (`python3 hexstrike_server.py`) and run `curl http://127.0.0.1:8888/health`. Check the `tools_status` section of the JSON output. For any tool marked as `false`, manually investigate its installation and ensure it is in the system's `$PATH`. Repeat until all essential tools are available.

### 2.2. Potential Pitfalls and Solutions

*   **Pitfall:** `pip install` fails on certain packages.
    *   **Solution:** This is often due to missing system-level development libraries (e.g., `python3-dev`, `build-essential`). Run `sudo apt-get install -y python3-dev build-essential` and try again.
*   **Pitfall:** Go-based tools are not found after installation.
    *   **Solution:** Ensure that your Go binary path (typically `~/go/bin`) is added to your shell's `$PATH` variable in your `.bashrc` or `.zshrc` file.
*   **Pitfall:** A tool is installed, but the `/health` endpoint still shows it as unavailable.
    *   **Solution:** The server uses `shutil.which("tool_name")` to find tools. This relies on the system's `$PATH`. Make sure the user running the server has the correct `$PATH` environment variable. Log out and log back in after modifying shell configuration files.

---

## 3. Phase 2: Replicating the Server (`hexstrike_server.py`)

Replicating the server should be done incrementally, with testing at each step.

### 3.1. Recreation Process

1.  **Basic Flask App:** Start with a minimal Flask application. Create the main `if __name__ == "__main__":` block and the `/health` endpoint. This gives you a working skeleton to build upon.
2.  **Implement the Core Executor:** Create the `EnhancedCommandExecutor` class. The key is to correctly implement the `subprocess.Popen` logic to run a command and capture its `stdout`, `stderr`, and `return_code`. Test this with a simple, safe command like `ls -l`.
3.  **Build the Generic Command Endpoint:** Create the `/api/command` endpoint. This endpoint should take a `command` from a JSON payload and pass it to your `EnhancedCommandExecutor`. At this point, you have the core execution loop of the server.
4.  **Implement the Process Manager:** Create the `ProcessManager` class with its `active_processes` dictionary. Modify the `EnhancedCommandExecutor` to call `ProcessManager.register_process()` before execution and `ProcessManager.cleanup_process()` after. Add the `/api/processes/list` and `/api/processes/status/<pid>` endpoints to verify that it's working.
5.  **Add the Caching Layer:** Implement the `AdvancedCache` class. In your API endpoint handlers, before calling the executor, add a check to the cache. If the result is found, return it. If not, execute the command and store the successful result in the cache.
6.  **Implement the Error Handling System:**
    *   Create the `IntelligentErrorHandler` class with its `error_patterns` and `recovery_strategies`.
    *   Create the `execute_command_with_recovery` wrapper function. This function will call your core `EnhancedCommandExecutor` inside a `try...except` block and delegate failures to the `IntelligentErrorHandler`.
    *   Update your API endpoints to call this new wrapper instead of the direct executor.
7.  **Add Tool-Specific Endpoints:** Begin adding the `/api/tools/*` endpoints one by one (e.g., `/api/tools/nmap`, `/api/tools/gobuster`). The logic inside each of these handlers is simple: parse the request parameters, construct the correct command-line string, and pass it to `execute_command_with_recovery`.
8.  **Implement the Intelligence Layer:** Finally, implement the `IntelligentDecisionEngine` and the specialized workflow managers (`CTFWorkflowManager`, etc.). Create the `/api/intelligence/*` endpoints that use these classes to perform high-level logic.

### 3.2. Best Practices

*   **Incremental Testing:** After implementing each major component (Executor, Process Manager, Cache), write a small Python script using the `requests` library to test the corresponding API endpoint. Do not wait until the end to test everything.
*   **Isolate Business Logic:** Follow the original design's pattern of keeping logic in dedicated classes (`IntelligentDecisionEngine`, `IntelligentErrorHandler`). The Flask route handlers should be lightweight, responsible only for parsing requests and calling the appropriate logic class.
*   **Configuration Management:** Use a separate configuration section or file to manage constants like `COMMAND_TIMEOUT` and `CACHE_TTL` rather than hardcoding them.

---

## 4. Phase 3: Replicating the Client (`hexstrike_mcp.py`)

The client's main purpose is to serve as a user-friendly wrapper around the server's API.

### 4.1. Recreation Process

1.  **Setup `fastmcp`:** Start with the basic boilerplate for a `FastMCP` application.
2.  **Implement `HexStrikeClient`:** Create the `HexStrikeClient` class to handle all HTTP requests to the server. Implement and test the `check_health` method first to ensure a solid connection with the server you built in Phase 2.
3.  **Create a Single Tool Function:** Implement one tool function, for example, `nmap_scan`. This function should:
    *   Be decorated with `@mcp.tool()`.
    *   Accept the necessary parameters.
    *   Use the `HexStrikeClient` to make a POST request to the corresponding server endpoint (`/api/tools/nmap`).
    *   Log the result.
    *   Return the result.
4.  **Test End-to-End:** Thoroughly test this single tool function. Run the client and have your test AI agent call it. Verify that the request is sent, the server executes the command, and the result is returned correctly.
5.  **Add Remaining Tools:** Once the pattern is proven to work, replicate it for the other 150+ tools. This task is highly repetitive.
    *   **Best Practice:** To reduce code duplication, create a helper function like `_execute_tool(tool_name, api_endpoint, data_payload)` that handles the common logic of making the API call and logging the result. Each `@mcp.tool()` function would then just call this helper with the specific details for that tool.

---

## 5. Comprehensive Troubleshooting Guide

| Symptom                                                     | Potential Cause                                                                              | Troubleshooting Steps                                                                                                                                                                                                                         |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Client fails to start with "Connection refused" error.**    | 1. The server is not running. <br> 2. The server IP/port in `hexstrike-ai-mcp.json` is incorrect. | 1. On the server machine, run `ps aux \| grep hexstrike_server.py` to see if the process is active. <br> 2. Double-check the `args` in your JSON config file. <br> 3. From the client machine, run `curl http://<server_ip>:<port>/health` to test connectivity. |
| **A specific tool fails with "command not found".**         | The tool is not installed on the server host or is not in the system's `$PATH`.              | 1. SSH into the server machine. <br> 2. Run `which <tool_name>`. <br> 3. If it's missing, install it. <br> 4. If it's installed in a non-standard location, add that location to the `$PATH`.                                                               |
| **A tool fails with "permission denied".**                  | 1. The tool's file permissions are incorrect. <br> 2. The server is running as a user without the necessary privileges for the tool's operation (e.g., raw sockets). | 1. Run `ls -l $(which <tool_name>)` to check permissions. Ensure it has the execute (`x`) bit set. <br> 2. For tools like `nmap` (raw scans) or `responder`, you may need to run the server with `sudo`. **This is a security risk; do so only in a trusted, isolated environment.** |
| **Commands are slow, even when run multiple times.**        | The caching mechanism is not working correctly.                                              | 1. Call the `/api/cache/stats` endpoint. Check if `hits` are increasing on subsequent identical commands. <br> 2. Ensure the `use_cache` parameter is being sent as `true` in the API request.                                                               |
| **The server crashes with "Too many open files".**          | The `EnhancedCommandExecutor` is not closing file handles properly, or the system's ulimit is too low. | 1. Ensure the `subprocess.Popen` objects are properly cleaned up. <br> 2. On the server, run `ulimit -n` to check the file descriptor limit and increase it if necessary.                                                                            |
| **The `BrowserAgent` fails to start.**                      | ChromeDriver is not installed, not in the `$PATH`, or its version does not match the installed version of Google Chrome/Chromium. | 1. Run `chromedriver --version` and `google-chrome --version` to check for a version mismatch. <br> 2. Ensure the `chromedriver` executable is in a directory listed in your `$PATH`.                                                              |

---

## 6. Performance Optimization Details

*   **Caching Strategy:** The `AdvancedCache` is the most significant performance feature. For targets that are scanned frequently, the cache provides near-instantaneous results. The default TTL is 1 hour. For highly dynamic environments, consider reducing the TTL by passing a `cache_ttl` parameter in the execution context.
*   **Asynchronous Model:** The server uses Flask's default threaded model, which handles each incoming API request in a separate thread. This is suitable for a moderate number of concurrent AI agents. For very high-load scenarios, consider deploying with a Gunicorn setup using more worker processes (`gunicorn --workers 8 ...`).
*   **Resource Monitoring:** Regularly check the `/api/telemetry` and `/api/process/health-check` endpoints to monitor the server's load. If CPU or memory usage is consistently high, it is a sign that the host machine needs more resources or that the number of Gunicorn workers should be adjusted.
*   **Intelligent Engine Overhead:** Be aware that "intelligent" scans (`/api/intelligence/*`) incur more overhead than direct tool calls because they perform additional analysis and reconnaissance steps. They are more powerful but will take longer than a single tool execution. Use them when strategy is more important than raw speed.
