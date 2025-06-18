# Secure MCP Integration with LangChain: Project Analysis and Documentation

## 1. Project Overview

This project demonstrates secure integration between LangChain agents and Model Context Protocol (MCP) servers using OAuth 2.0 authentication. The system provides a secure client implementation that:

- Authenticates with an OAuth 2.0 authorization server to obtain access tokens
- Connects to MCP servers over secure HTTPS connections with proper TLS/SSL verification
- Integrates MCP tools as LangChain tools for use with ReAct agents
- Implements JWT token verification with signature validation
- Provides scope-based authorization for different MCP tools
- Handles token refresh and rate limiting gracefully

The core problem this solves is enabling secure, authenticated access to MCP servers from LangChain applications, ensuring that sensitive operations (such as customer data access) receive proper authorization and encryption in transit.

## 2. Requirements Identification

### Functional Requirements
1. **OAuth 2.0 Authentication**
   - Support client credentials flow for obtaining access tokens
   - Automatically refresh expired tokens
   - Verify JWT signatures using OAuth server's public keys

2. **MCP Server Integration**
   - Connect to MCP servers over HTTP/HTTPS with authentication headers
   - Discover available tools from MCP servers
   - Execute MCP tool calls with proper authorization

3. **LangChain Integration**
   - Convert MCP tools to LangChain-compatible tools
   - Create ReAct agents with secure MCP tools
   - Process multiple scenarios asynchronously

4. **Security Features**
   - Validate required OAuth scopes before tool execution
   - Support custom CA certificates for TLS verification
   - Implement proper error handling for authentication failures

### Non-Functional Requirements
1. **Security**
   - All communications must use TLS/SSL encryption
   - JWT tokens must undergo signature validation
   - Sensitive credentials must load from environment variables

2. **Performance**
   - Asynchronous operations for non-blocking I/O
   - Connection pooling for HTTP clients
   - Token caching to minimize authentication overhead

3. **Reliability**
   - Graceful handling of token expiration
   - Automatic retry with backoff for rate limiting
   - Comprehensive error handling and logging

4. **Maintainability**
   - Clear separation of concerns
   - Configurable through environment variables
   - Well-documented code with usage examples

## 3. Technology Stack

### Programming Languages
- **Python 3.x**: Primary implementation language

### Frameworks and Libraries
- **LangChain**: Agent framework for LLM applications
- **LangGraph**: For creating ReAct agents
- **MCP (Model Context Protocol)**: Protocol for tool integration
- **httpx**: Async HTTP client with TLS support
- **PyJWT**: JWT token parsing and verification
- **python-dotenv**: Environment variable management

### AI/ML Components
- **OpenAI GPT**: Language model for agent reasoning (via LangChain)

### Security Components
- **OAuth 2.0**: Authorization framework
- **TLS/SSL**: Transport layer security
- **JWT**: JSON Web Tokens for authentication

### Development Tools
- **asyncio**: Asynchronous programming support
- **pathlib**: Cross-platform path handling
- **contextlib**: Context manager utilities

## 4. Architecture and Design

The system follows a **layered architecture** with clear separation of concerns:

### Key Components

1. **SecureLangChainMCPClient**: Main client class that orchestrates all operations
   - Manages OAuth authentication and token lifecycle
   - Establishes secure connections to MCP servers
   - Converts between MCP and LangChain tool formats
   - Handles security validation and error recovery

2. **OAuth Integration Layer**
   - Obtains access tokens using client credentials flow
   - Fetches public keys for JWT verification
   - Validates token scopes against required permissions

3. **MCP Communication Layer**
   - Creates secure HTTP transports with custom TLS verification
   - Manages MCP client sessions
   - Discovers and invokes MCP tools

4. **LangChain Integration Layer**
   - Wraps MCP tools as LangChain BaseTool instances
   - Creates ReAct agents with secure tool access
   - Processes scenarios through the agent

5. **Security Layer**
   - JWT signature verification
   - Scope-based authorization
   - TLS/SSL certificate validation

## 5. Mermaid Diagrams

### 🏗️ Architecture Diagram

```mermaid
graph TB
    subgraph "Client Application"
        LC[LangChain Agent]
        SLMC[SecureLangChainMCPClient]
        ST[Secure MCP Tools]
    end
    
    subgraph "Security Layer"
        OA[OAuth Client]
        JWT[JWT Verifier]
        TLS[TLS/SSL Handler]
    end
    
    subgraph "External Services"
        AS[OAuth Authorization Server]
        MCP[MCP Server]
        LLM[OpenAI API]
    end
    
    LC --> SLMC
    SLMC --> ST
    SLMC --> OA
    SLMC --> JWT
    SLMC --> TLS
    
    OA --> AS
    TLS --> MCP
    LC --> LLM
    
    AS -.->|Access Token| OA
    AS -.->|Public Keys| JWT
    MCP -.->|Tools| ST
```

### 🕒 Main Execution Sequence Diagram

```mermaid
sequenceDiagram
    participant Main
    participant Client as SecureLangChainMCPClient
    participant OAuth as OAuth Server
    participant MCP as MCP Server
    participant Agent as LangChain Agent
    
    Main->>Client: Initialize with config
    Main->>Client: connect_to_secure_mcp_server()
    
    Client->>OAuth: POST /token (client credentials)
    OAuth-->>Client: Access token + expiry
    
    Client->>OAuth: GET /jwks (public keys)
    OAuth-->>Client: JWT verification keys
    
    Client->>MCP: Connect with Bearer token
    MCP-->>Client: Connection established
    
    Client->>MCP: list_tools()
    MCP-->>Client: Available tools list
    
    Main->>Client: setup_langchain_agent()
    Client->>Agent: Create with secure tools
    
    Main->>Client: process_scenarios()
    
    loop For each scenario
        Client->>Agent: ainvoke(scenario)
        Agent->>Client: call_mcp_tool()
        Client->>Client: verify_token_scopes()
        Client->>MCP: Execute tool
        MCP-->>Client: Tool result
        Client-->>Agent: Formatted result
        Agent-->>Client: Final response
    end
```
