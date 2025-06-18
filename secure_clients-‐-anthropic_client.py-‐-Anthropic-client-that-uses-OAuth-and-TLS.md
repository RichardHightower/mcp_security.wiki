# Secure Anthropic MCP Client - Complete Architectural Analysis
## OAuth-Protected Integration with Claude API

## 1. Overview

This client demonstrates secure integration between Anthropic's Claude API and an OAuth-protected MCP (Model Context Protocol) server. It implements OAuth 2.0 authentication, SSL/TLS verification, scope-based permissions, and Anthropic's specific tool-use conversation flow.

### Key Features
- OAuth 2.0 client credentials flow for authentication
- Automatic token refresh on expiration
- SSL/TLS certificate verification support
- Scope-based permission validation
- Rate limiting with automatic retry
- Claude tool-use integration with result feedback
- Multi-turn conversations with tool results
- Formatted output for different tool types

### High-Level Control Flow

```
main()
  └─> Load configuration & API Key
  └─> Initialize SecureAnthropicMCPClient
  └─> Check OAuth server status
  └─> client.connect_to_secure_mcp_server()
      └─> client.get_oauth_token()
      └─> Establish streamable HTTP client to MCP
      └─> Discover and register MCP tools
  └─> Loop through test queries
      └─> client.process_secure_query(query)
          └─> anthropic_client.messages.create()
          └─> If tool_use: client.call_mcp_tool()
              └─> client._verify_token_scopes()
              └─> MCP session.call_tool()
              └─> Handle rate limits / errors
          └─> client.display_results()
          └─> Send tool results back to Claude
          └─> Display Claude's final analysis
  └─> client.exit_stack.aclose()
```

## 2. System Architecture

### Overview Architecture Diagram

```mermaid
graph TD
    subgraph "Client Application"
        A[SecureAnthropicMCPClient] --> B[Claude API]
        A --> C[OAuth Server]
        A --> D[MCP Server]
    end

    subgraph "Internal Components"
        E[httpx.AsyncClient]
        F[AsyncAnthropic]
        G[MCP ClientSession]
        H[Configuration Module]
        I[Security Components]
    end

    A -- "Uses for general HTTP" --> E
    A -- "Uses for Claude calls" --> F
    A -- "Uses for MCP communication" --> G
    A -- "Loads settings from" --> H
    A -- "Token validation" --> I

    C -- "Provides Access Token" --> A
    D -- "Provides Tools & Results" --> A
    B -- "Processes Messages & Tool Use" --> A

    H -- "Reads .env" --> J[.env file]
    H -- "Reads config.py" --> K[config.py]
    A -- "TLS Verification using" --> L[CA Certificate]
```

### Global Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Client as SecureAnthropicMCPClient
    participant OAuth as OAuth Server
    participant MCP as MCP Server
    participant Claude as Claude API

    User->>Client: Initiate main()
    Client->>OAuth: GET / (Health Check)
    Client->>OAuth: POST /token (Get OAuth Token)
    OAuth-->>Client: OAuth Token
    Client->>MCP: Connect (with Bearer Token)
    MCP-->>Client: Connection Acknowledged + Tools List
    
    User->>Client: process_secure_query(user_query)
    Client->>Claude: messages.create(query, tools)
    Claude-->>Client: Response with tool_use blocks
    
    loop For each tool_use block
        Client->>Client: _verify_token_scopes()
        Client->>MCP: Call Tool (via session)
        MCP-->>Client: Tool Result
        Client->>Client: display_results()
        Client->>Claude: Send tool results
        Claude-->>Client: Final analysis
    end
```

## 3. Module Structure and Dependencies

```python
"""
Secure Anthropic integration with OAuth-protected MCP server.
Demonstrates how to connect Anthropic's Claude API to a secure MCP backend.
"""

import asyncio
import json
import time
import os
from typing import Dict, List, Optional
import httpx
from contextlib import AsyncExitStack
from dotenv import load_dotenv

from anthropic import AsyncAnthropic
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client
import jwt
```

**Import Analysis**:
- **Core Libraries**: Async support, JSON handling, time management
- **HTTP Client**: httpx for secure HTTPS connections
- **Anthropic SDK**: AsyncAnthropic for Claude API interactions
- **MCP Client**: Protocol implementation for tool communication
- **Security**: JWT for token introspection
- **Resource Management**: AsyncExitStack for cleanup

## 4. Class Definition: SecureAnthropicMCPClient

### Constructor - `__init__(self, anthropic_api_key: str, oauth_config: dict)`
