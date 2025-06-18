# Secure Anthropic MCP Client - Complete Architectural Analysis
## OAuth-Protected Integration with Claude API

## 1. Overview

This client demonstrates secure integration between Anthropic's Claude API and an OAuth-protected MCP (Model Context Protocol) server. It implements OAuth 2.0 authentication, SSL/TLS verification, scope-based permissions, and Anthropic's specific tool-use conversation flow.

### Key Features
- OAuth 2.0 client credentials flow for authentication
- Automatic token refresh on expiration
- SSL/TLS certificate verification support (disabled for development)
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

```mermaid
sequenceDiagram
    participant Caller
    participant Constructor as __init__
    participant AsyncAnthropic
    participant httpx
    
    Caller->>Constructor: anthropic_api_key, oauth_config
    Constructor->>AsyncAnthropic: Create client with API key
    Constructor->>Constructor: Initialize token state
    Constructor->>Constructor: Check SSL environment vars
    alt SSL_CERT_FILE exists
        Constructor->>Constructor: Use custom CA path
        alt DEBUG_SSL enabled
            Constructor->>Constructor: Print SSL debug info
        end
    end
    Constructor->>httpx: Create AsyncClient with SSL config
    Constructor-->>Caller: Initialized client
```

**Step-by-Step**:
1. Creates AsyncAnthropic client with provided API key
2. Stores OAuth configuration for later use
3. Initializes token management variables (access_token, token_expires_at)
4. Sets up empty containers for sessions and tools
5. Configures SSL/TLS verification, checking for custom CA certificates
6. Creates httpx.AsyncClient with proper SSL verification using CA certificate path if provided, otherwise defaults to system certificates

**Security Note**: The HTTP client now properly configures SSL verification for secure connections.

## 5. Authentication Methods

### Get OAuth Token - `async def get_oauth_token(self) -> str`

```mermaid
sequenceDiagram
    participant Method as get_oauth_token
    participant Time
    participant HTTPClient as http_client
    participant OAuth as OAuth Server
    
    Method->>Time: Get current time
    alt Token exists and valid
        Method->>Method: Check expiration (current < expires - 60)
        Method-->>Method: Return existing token
    else Token expired or missing
        Method->>HTTPClient: POST to token_url
        HTTPClient->>OAuth: Client credentials grant request
        OAuth-->>HTTPClient: Token response
        alt Response is 200 OK
            HTTPClient-->>Method: Token data
            Method->>Method: Store access_token
            Method->>Method: Calculate token_expires_at
            Method-->>Method: Return new token
        else Response is error
            Method-->>Method: Raise exception
        end
    end
```

**Step-by-Step**:
1. Checks current time against token expiration
2. If token is valid (expires in more than 60 seconds), returns cached token
3. Otherwise, makes POST request to OAuth server with:
   - grant_type: 'client_credentials'
   - client_id and client_secret from config
   - requested scopes
4. On success, extracts access_token and expires_in
5. Calculates absolute expiration time and stores both values
6. Returns the new access token

### Get OAuth Public Key - `async def get_oauth_public_key(self) -> str` **(NEW METHOD)**

```mermaid
sequenceDiagram
    participant Method as get_oauth_public_key
    participant HTTPClient as http_client
    participant OAuth as OAuth Server
    
    Method->>Method: Build JWKS URL from token URL
    Method->>HTTPClient: GET /jwks
    HTTPClient->>OAuth: Request public keys
    alt Response is 200 OK
        OAuth-->>HTTPClient: JWKS response
        HTTPClient-->>Method: JSON with keys
        Method->>Method: Extract first RSA key
        Method-->>Method: Return JWK
    else Request failed
        OAuth-->>HTTPClient: Error response
        HTTPClient-->>Method: Error
        Method->>Method: Log warning
        Method-->>Method: Return None
    end
```

**Step-by-Step**:
1. Constructs JWKS endpoint URL by replacing '/token' with '/jwks' in OAuth URL
2. Makes GET request to fetch public keys from OAuth server
3. If successful, parses JSON response
4. Extracts the first RSA public key from the 'keys' array
5. Returns the JWK for JWT verification
6. On failure, logs warning and returns None for fallback mode

**Key Features**:
- **Dynamic Key Discovery**: Fetches public keys from OAuth server's JWKS endpoint
- **Graceful Fallback**: Returns None if key fetch fails, allowing fallback to unverified mode
- **Error Logging**: Provides clear feedback when key retrieval fails

## 6. MCP Server Connection

### Connect to Secure MCP Server - `async def connect_to_secure_mcp_server(self)`

```mermaid
sequenceDiagram
    participant Method as connect_to_secure_mcp_server
    participant OAuth as get_oauth_token
    participant Factory as custom_httpx_client_factory
    participant Transport as streamablehttp_client
    participant Session as ClientSession
    participant MCP as MCP Server
    
    Method->>OAuth: Get access token
    OAuth-->>Method: Access token
    Method->>Method: Define custom_httpx_client_factory
    Method->>Transport: Create with Bearer token & factory
    Transport-->>Method: read, write, url_getter
    Method->>Session: Create ClientSession
    Method->>Session: Initialize session
    Session->>MCP: Establish connection
    MCP-->>Session: Connection confirmed
    Method->>Session: list_tools()
    Session->>MCP: Request tools
    MCP-->>Session: Available tools
    Method->>Method: Convert tools to Anthropic format
    Method->>Method: Map tools to sessions
```

**Step-by-Step**:
1. Obtains fresh OAuth access token
2. Creates custom httpx client factory with SSL configuration
3. Factory properly configures SSL verification using CA certificate path
4. Establishes streamable HTTP transport with:
   - MCP server URL
   - Authorization header with Bearer token
   - Custom httpx client factory for SSL
5. Creates MCP ClientSession using transport streams
6. Initializes session and adds to exit stack for cleanup
7. Discovers available tools from MCP server
8. Converts each tool to Anthropic's format:
   - name: tool name
   - description: tool description
   - input_schema: tool parameters
9. Stores tool-to-session mapping for later use

## 7. Permission Management

### Get Required Scopes - `def _get_required_scopes(self, tool_name: str) -> List[str]`

```mermaid
sequenceDiagram
    participant Caller
    participant Method as _get_required_scopes
    participant Mapping as scope_mapping
    
    Caller->>Method: tool_name
    Method->>Mapping: Look up tool_name
    alt Tool found in mapping
        Mapping-->>Method: Required scopes list
    else Tool not found
        Mapping-->>Method: Empty list
    end
    Method-->>Caller: List of required scopes
```

**Step-by-Step**:
1. Receives tool name as input
2. Looks up tool in predefined scope mapping
3. Returns list of required OAuth scopes for the tool
4. Returns empty list if tool not found in mapping

### Verify Token Scopes - `async def _verify_token_scopes(self, required_scopes: List[str]) -> bool` **(UPDATED)**

```mermaid
sequenceDiagram
    participant Caller
    participant Method as _verify_token_scopes
    participant JWKS as get_oauth_public_key
    participant JWT as jwt.decode
    participant RSA as RSAAlgorithm
    
    Caller->>Method: required_scopes
    alt No access token
        Method-->>Caller: Return False
    else Token exists
        Method->>JWKS: Fetch public key
        JWKS-->>Method: JWK or None
        alt Public key available
            Method->>RSA: Convert JWK to PEM
            RSA-->>Method: Public key
            Method->>JWT: Decode with signature verification
            alt Valid signature
                JWT-->>Method: Token payload
                Method->>Method: Print ✅ verification success
            else Invalid signature
                JWT-->>Method: InvalidTokenError
                Method->>Method: Print ❌ verification failed
                Method-->>Caller: Return False
            end
        else No public key
            Method->>Method: Print ⚠️ fallback warning
            Method->>JWT: Decode without verification
            JWT-->>Method: Token payload
        end
        Method->>Method: Extract & check scopes
        Method->>Method: Print scope validation result
        Method-->>Caller: Return scope check result
    end
```

**Step-by-Step**:
1. Checks if access token exists
2. Fetches OAuth server's public key via JWKS endpoint
3. If public key is available:
   - Converts JWK to PEM format using RSAAlgorithm
   - Performs full JWT signature verification
   - Validates audience matches client_id
   - Validates issuer matches OAuth server URL
   - Logs success or failure of signature verification
4. If public key unavailable:
   - Falls back to unverified decode (development only)
   - Logs warning about fallback mode
5. Extracts 'scope' claim from validated payload
6. Verifies all required scopes are present in token
7. Logs scope validation results
8. Returns True if authorized, False otherwise

**Security Features**:
- **Full JWT Signature Verification**: Validates token authenticity using RSA public keys
- **JWK to PEM Conversion**: Uses PyJWT's RSAAlgorithm for key format conversion
- **Audience Validation**: Ensures token is intended for this client
- **Issuer Validation**: Confirms token comes from expected OAuth server
- **Graceful Degradation**: Falls back to unverified mode only when keys unavailable
- **Comprehensive Logging**: Clear feedback on verification and authorization status

## 8. Tool Execution

### Call MCP Tool - `async def call_mcp_tool(self, tool_name: str, tool_input: dict)`

```mermaid
sequenceDiagram
    participant Caller
    participant Method as call_mcp_tool
    participant Scopes as _get_required_scopes
    participant Verify as _verify_token_scopes
    participant Session as MCP Session
    participant MCP as MCP Server
    
    Caller->>Method: tool_name, tool_input
    Method->>Scopes: Get required scopes
    Scopes-->>Method: Required scopes list
    Method->>Verify: Verify token has scopes
    Verify-->>Method: Verification result
    alt Insufficient permissions
        Method-->>Caller: Raise PermissionError
    else Permissions valid
        Method->>Method: Get session for tool
        Method->>Session: call_tool(name, arguments)
        Session->>MCP: Execute tool
        MCP-->>Session: Tool result
        Session-->>Method: Result
        Method-->>Caller: Return result
    end
```

**Step-by-Step**:
1. Receives tool name and input parameters
2. Retrieves required OAuth scopes for the tool
3. Verifies current token has necessary scopes
4. If unauthorized, raises PermissionError
5. Retrieves the MCP session associated with the tool
6. Calls tool through MCP session with provided arguments
7. Returns the tool execution result

## 9. Query Processing

### Process Secure Query - `async def process_secure_query(self, query: str)`

```mermaid
sequenceDiagram
    participant User
    participant Method as process_secure_query
    participant Claude as Anthropic API
    participant Tool as call_mcp_tool
    participant Display as display_results
    
    User->>Method: query
    Method->>Claude: messages.create(query, tools)
    Claude-->>Method: Response with content blocks
    
    loop For each content block
        alt Text block
            Method->>User: Print Claude's text
        else Tool use block
            Method->>Tool: Call tool with name & input
            alt Rate limited
                Tool-->>Method: Rate limit error
                Method->>Method: Wait retry_after seconds
                Method->>Tool: Retry call
            end
            Tool-->>Method: Tool result
            Method->>Display: Show tool results
            Method->>Claude: Send tool results back
            Claude-->>Method: Final analysis
            Method->>User: Print final analysis
        end
    end
    
    alt HTTP 401 Error
        Method->>Method: Clear token
        Method->>Method: Retry entire query
    else HTTP 429 Error
        Method->>Method: Wait Retry-After
        Method->>Method: Retry entire query
    end
```

**Step-by-Step**:
1. Creates initial message request to Claude with query and available tools
2. Processes Claude's response content blocks:
   - **Text blocks**: Prints Claude's direct responses
   - **Tool use blocks**: Executes the requested tool
3. For each tool use:
   - Calls MCP tool with provided parameters
   - Handles rate limiting with automatic retry
   - Displays tool results in formatted output
   - Sends tool results back to Claude for analysis
4. Displays Claude's final analysis after tool results
5. Handles HTTP errors:
   - 401: Clears token and retries with fresh authentication
   - 429: Waits for Retry-After period and retries

## 10. Result Display

### Display Results - `@staticmethod async def display_results(content, tool_name)`

```mermaid
sequenceDiagram
    participant Caller
    participant Method as display_results
    participant JSON
    participant Console
    
    Caller->>Method: content, tool_name
    Method->>JSON: Parse content
    alt Parse successful
        JSON-->>Method: Parsed data
        Method->>Console: Print tool header
        alt get_customer_info
            Method->>Console: Format customer details
        else create_support_ticket
            Method->>Console: Format ticket details
        else calculate_account_value
            Method->>Console: Format calculation details
        end
        Method->>Console: Print separator
    else Parse failed
        Method->>Console: Print raw content
    end
```

**Step-by-Step**:
1. Attempts to parse content as JSON
2. If successful, prints formatted output based on tool type:
   - **get_customer_info**: Customer ID, name, status, account type, contact info
   - **create_support_ticket**: Ticket ID, customer, subject, description, priority, resolution time
   - **calculate_account_value**: Customer ID, financial calculations, account tier
3. Uses emojis and formatting for visual clarity
4. Falls back to raw output if JSON parsing fails

## 11. Main Entry Point

### Application Entry Point - `async def main()`

```mermaid
sequenceDiagram
    participant User
    participant Main as main()
    participant Config as Environment/Config
    participant OAuth as OAuth Server
    participant Client as SecureAnthropicMCPClient
    participant MCP as MCP Server
    
    User->>Main: Run application
    Main->>Config: Load oauth_config from env
    Main->>Config: Get ANTHROPIC_API_KEY
    alt Missing API key
        Main->>User: Show setup instructions
        Main-->>User: Exit
    end
    
    Main->>Client: Initialize client
    Main->>OAuth: Check server health (verify=False)
    alt OAuth unavailable
        Main->>User: Show troubleshooting
        Main-->>User: Exit
    end
    
    Main->>Client: connect_to_secure_mcp_server()
    Client->>MCP: Establish connection
    Main->>User: Show available tools
    
    loop For each test query
        Main->>Client: process_secure_query()
        Client->>User: Display results
    end
    
    Main->>Client: exit_stack.aclose()
    Main-->>User: Complete
```

**Step-by-Step**:
1. Loads OAuth configuration from environment variables with defaults
2. Checks for Anthropic API key presence and validity
3. If API key is missing or placeholder, shows detailed setup instructions
4. Initializes SecureAnthropicMCPClient with credentials
5. Performs health check on OAuth server (with SSL verification disabled)
6. If OAuth server unavailable, provides troubleshooting steps
7. Connects to MCP server and discovers tools
8. Executes predefined test queries demonstrating each tool
9. Handles all exceptions with helpful error messages
10. Ensures proper cleanup with exit_stack.aclose()

## 12. Key Differences from OpenAI Client

### Tool Format Differences
- **Anthropic**: Uses flat structure with `name`, `description`, `input_schema`
- **OpenAI**: Uses nested structure with `type: "function"` and `function` object

### Conversation Flow
- **Anthropic**: Requires sending tool results back in a follow-up message
- **OpenAI**: Processes tool results in a single interaction

### Message Structure
- **Anthropic**: Uses `content` blocks with types (`text`, `tool_use`, `tool_result`)
- **OpenAI**: Uses `tool_calls` array in message response

### JWT Verification
- **Anthropic**: Implements full JWT signature verification with JWKS endpoint ✅
- **OpenAI**: Implements full JWT signature verification with JWKS endpoint ✅

Both clients now feature complete JWT cryptographic validation using public keys fetched from the OAuth server's JWKS endpoint, with graceful fallback for development environments.

## 13. Security Considerations

### Implemented Security Measures
1. **OAuth 2.0 client credentials flow** - Machine-to-machine authentication
2. **Bearer token authentication** - Secure token transmission in headers
3. **Automatic token refresh** - Proactive token lifecycle management
4. **Scope-based authorization** - Runtime permission verification
5. **SSL/TLS verification** - CA certificate support with custom cert options
6. **Secure credential storage** - Environment variables and .env files
7. **JWT signature verification** ✅ - Full cryptographic validation using JWKS
8. **Audience and issuer validation** - Ensures tokens are properly scoped

### Production Hardening Requirements
1. **Implement key rotation support** - Handle multiple keys with 'kid' matching
2. **Add certificate pinning** - Pin server certificates for additional security
3. **Implement request signing** - Sign API requests for integrity
4. **Enhance error logging** - Add security context to logs
5. **Set retry limits** - Prevent abuse through excessive retries
6. **Add metric collection** - Monitor security events and performance
7. **Consider HSM integration** - Hardware security modules for key storage
8. **Implement token revocation** - Check revocation lists before accepting tokens

## 14. Configuration and Error Handling

### Environment Variables
| Variable | Description | Default |
|----------|-------------|---------|
| `ANTHROPIC_API_KEY` | Claude API key | Required |
| `OAUTH_TOKEN_URL` | OAuth token endpoint | `http://localhost:8080/token` |
| `OAUTH_CLIENT_ID` | OAuth client ID | `claude-desktop-client` |
| `OAUTH_CLIENT_SECRET` | OAuth client secret | `claude-desktop-secret` |
| `MCP_SERVER_URL` | MCP server endpoint | `http://localhost:8000/mcp` |
| `TLS_CA_CERT_PATH` | Custom CA certificate | None |

### Error Handling Patterns
- **API Key Validation**: Clear instructions for setup
- **Server Health Checks**: Pre-flight validation
- **HTTP Status Codes**: Specific handling for 401, 429
- **Tool Execution**: Graceful failure with error reporting
- **Resource Cleanup**: Guaranteed with AsyncExitStack

## Conclusion

The Secure Anthropic MCP Client demonstrates a production-ready integration pattern for connecting Claude with OAuth-protected backend services. It implements comprehensive security measures including proper SSL/TLS verification and full JWT signature validation using public keys from the JWKS endpoint. The client handles Anthropic's specific conversation flow with tool results, provides excellent error handling and user feedback, and includes graceful degradation for development environments. With both SSL verification and JWT validation properly implemented, the architecture provides a secure foundation for building AI-powered applications with external tool access. The client ensures secure communication, proper resource management, and a smooth developer experience across development and production environments.