# MCP Module

The MCP (Model Context Protocol) module provides structured interaction between our remote‑service infrastructure and automation or AI agents. It serves as the interface through which clients (such as LLMs or orchestration systems) can invoke operations (tools) with defined parameters and receive standardized results.

## Overview

- The MCP module acts as a tool‑server: clients connect, specify a tool name + parameters, and receive a result.  
- A *session identifier* is used to bind calls to a particular device/context.  
- Each tool is well‑defined with:  
  - A tool name  
  - Input parameter schema  
  - A descriptive behavior  
  - (Optionally) result schema & error behavior  
- The MCP server handles session validation, tool invocation, logging, auditing, and security.

## Tools

### 1. `execute_command`  
**Description:** Executes a CLI command on the target device (as specified by the session) and returns the output (stdout, stderr) or error info.  
**Parameters:**
```text
ExecuteCommandParameters {
    command: string,
    arguments: string[] | null,
    session: string
}
```

- `command` – the base name or path of the command to execute (e.g., "ls", "ipconfig").
- `arguments` – an array of strings representing command‑line arguments; may be empty or omitted if none required.
- `session` – a session identifier (string) representing the target device/context in which the command should run.

### 2. `obtain_device_info`
**Description:** Retrieves the stored device info for the device/context represented by the session identifier. This tool does not perform live queries on the device, but returns the info that our database currently holds.
**Parameters**:
```text
ObtainDeviceParameters {
    session: string
}
```
- `session` – a session identifier (string) representing the target device/context whose info is being retrieved.