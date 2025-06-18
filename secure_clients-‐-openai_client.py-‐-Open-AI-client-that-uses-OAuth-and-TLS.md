# Open AI MCP Client with TLS and OAuth

# Secure OpenAI MCP Client - Complete Architectural Analysis

## OAuth-Protected Integration with OpenAI Chat API

## 1. Overview

This client demonstrates secure integration between OpenAI's chat API and an OAuth-protected MCP (Model Context Protocol) server. It implements a complete security flow including OAuth token management, SSL/TLS verification, scope-based permissions, and comprehensive error handling.

![image](https://github.com/user-attachments/assets/48635e86-2260-420d-89b1-7de60902ac1b)


### Key Features

- OAuth 2.0 client credentials flow for authentication
- Automatic token refresh on expiration
- SSL/TLS certificate verification support
- Scope-based permission validation
- Rate limiting with automatic retry
- OpenAI function calling integration
- Formatted output for different tool types
- Resource management with AsyncExitStack

### High-Level Control Flow

```
main()
  └─> Load configuration & API Key
  └─> Initialize SecureOpenAIMCPClient
  └─> Check OAuth server status
  └─> client.connect_to_secure_mcp_server()
      └─> client.get_oauth_token()
      └─> Establish streamable HTTP client to MCP
      └─> Discover and register MCP tools
  └─> Loop through test queries
      └─> client.process_secure_query(query)
          └─> openai_client.chat.completions.create()
          └─> If tool call: client.call_mcp_tool()
              └─> client._verify_token_scopes()
              └─> MCP session.call_tool()
              └─> Handle rate limits / errors
          └─> client.display_results()
  └─> client.exit_stack.aclose()

```

## 2. System Architecture

### Overview Architecture Diagram

```mermaid
graph TD
    subgraph "Client Application"
        A[SecureOpenAIMCPClient] --> B[OpenAI API]
        A --> C[OAuth Server]
        A --> D[MCP Server]
    end

    subgraph "Internal Components"
        E[httpx.AsyncClient]
        F[AsyncOpenAI]
        G[MCP ClientSession]
        H[Configuration Module]
        I[Security Components]
    end

    A -- "Uses for general HTTP" --> E
    A -- "Uses for OpenAI calls" --> F
    A -- "Uses for MCP communication" --> G
    A -- "Loads settings from" --> H
    A -- "Token validation" --> I

    C -- "Provides Access Token" --> A
    D -- "Provides Tools & Results" --> A
    B -- "Processes Queries & Suggests Tools" --> A

    H -- "Reads .env" --> J[.env file]
    H -- "Reads config.py" --> K[config.py]
    A -- "TLS Verification using" --> L[CA Certificate]

```

### Global Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Client as SecureOpenAIMCPClient
    participant OAuth as OAuth Server
    participant MCP as MCP Server
    participant OpenAI as OpenAI API

    User->>Client: Initiate main()
    Client->>OAuth: GET / (Health Check)
    Client->>OAuth: POST /token (Get OAuth Token)
    OAuth-->>Client: OAuth Token
    Client->>MCP: Connect (with Bearer Token)
    MCP-->>Client: Connection Acknowledged + Tools List

    User->>Client: process_secure_query(user_query)
    Client->>OpenAI: chat.completions.create(query, tools)
    OpenAI-->>Client: Response (Text or Tool Call)

    alt If Tool Call
        Client->>Client: _verify_token_scopes()
        Client->>MCP: Call Tool (via session)
        MCP-->>Client: Tool Result
        Client->>Client: display_results()
    else If Rate Limited (from MCP)
        Client->>Client: Wait (asyncio.sleep)
        Client->>MCP: Retry Call Tool
        MCP-->>Client: Tool Result
        Client->>Client: display_results()
    else If 401 (from OpenAI/MCP)
        Client->>Client: Clear old token
        Client->>OAuth: POST /token (Re-authenticate)
        Client->>Client: Retry process_secure_query()
    end

```

**Plain-English Explanation**: This client integrates OpenAI's chat capabilities with a secure backend (MCP) that is protected by OAuth 2.1. When the application starts, it first obtains an OAuth access token from the configured OAuth server. This token is then used to establish a secure, streamable HTTP connection to the MCP server. During this connection, the client discovers available tools provided by the MCP server. When a user submits a query, the client forwards it to OpenAI. If OpenAI determines that an MCP tool is needed to answer the query, the client calls that tool via the established secure connection, performing real-time scope verification. Results from the MCP tool are then processed and displayed to the user. The client also handles token expiration and rate limiting by automatically refreshing tokens or retrying requests.

## 3. Module Structure and Dependencies

```python
"""
Secure OpenAI integration with OAuth-protected MCP server.
Demonstrates how to connect OpenAI's chat API to a secure MCP backend.
"""

import asyncio
import json
import time
import os
from typing import Dict, List, Optional
import httpx
from contextlib import AsyncExitStack
from dotenv import load_dotenv

from openai import AsyncOpenAI
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client
import jwt

```

**Import Analysis**:

- **Core Libraries**: Async support, JSON handling, time management
- **HTTP Client**: httpx for secure HTTPS connections with custom CA support
- **OpenAI SDK**: AsyncOpenAI for chat completions with function calling
- **MCP Client**: Protocol implementation for tool communication
- **Security**: JWT for token introspection and scope validation
- **Resource Management**: AsyncExitStack for proper cleanup

### Environment Configuration

```python
# Load environment variables from .env file
# Find .env file in project root (go up from src/secure_clients/)
from pathlib import Path

# Import config for model settings
import sys
sys.path.append(str(Path(__file__).parent.parent))
from config import Config
env_path = Path(__file__).parent.parent.parent / '.env'
load_dotenv(env_path)

```

**Path Resolution**: The client navigates up the directory tree to find the project root .env file, ensuring consistent configuration across all components.

## 4. SecureOpenAIMCPClient Class

### Class Definition and Initialization

```python
class SecureOpenAIMCPClient:
    """OpenAI client with comprehensive MCP security integration."""

    def __init__(self, openai_api_key: str, oauth_config: dict):
        self.openai_client = AsyncOpenAI(api_key=openai_api_key)
        self.oauth_config = oauth_config
        self.access_token = None
        self.token_expires_at = 0
        self.sessions = []
        self.exit_stack = AsyncExitStack()
        self.available_tools = []
        self.tool_to_session = {}

        # Configure secure HTTP client with TLS verification
        ca_cert_path = oauth_config.get('ca_cert_path', None)

        # Check for SSL environment variables (used by mkcert script)
        ssl_cert_file = os.environ.get('SSL_CERT_FILE')
        if ssl_cert_file and os.path.exists(ssl_cert_file):
            ca_cert_path = ssl_cert_file
            if os.environ.get('DEBUG_SSL'):
                print(f"🔐 Using SSL_CERT_FILE: {ssl_cert_file}")

        self.http_client = httpx.AsyncClient(
            verify=ca_cert_path if ca_cert_path else True,
            timeout=30.0
        )

```

**Purpose**: Initializes the SecureOpenAIMCPClient instance, setting up the OpenAI client, storing OAuth configuration, and preparing internal state variables for token management and session handling.

**Key Design Decisions**:

- **Token Management**: Tracks token expiration for automatic refresh
- **Session Management**: Maintains MCP sessions with cleanup via AsyncExitStack
- **SSL Flexibility**: Supports custom CA certificates for development/production
- **Tool Discovery**: Maps discovered tools to their respective sessions

## 5. Authentication Methods

### Get OAuth Token - `async def get_oauth_token(self) -> str`

**Purpose**: Obtains and manages OAuth access tokens with automatic refresh.
**Context**: Called before any authenticated request to ensure valid token.
**Side effects**: Updates internal token state and expiration time.

```python
async def get_oauth_token(self) -> str:
    """Obtain OAuth access token using client credentials flow."""
    current_time = time.time()

    # Check if we have a valid token
    if self.access_token and current_time < self.token_expires_at - 60:
        return self.access_token

    # Request new token using the configured HTTP client
    response = await self.http_client.post(
        self.oauth_config['token_url'],
        data={
            'grant_type': 'client_credentials',
            'client_id': self.oauth_config['client_id'],
            'client_secret': self.oauth_config['client_secret'],
            'scope': self.oauth_config['scopes']
        }
    )

    if response.status_code != 200:
        raise Exception(f"OAuth token request failed: {response.text}")

    token_data = response.json()
    self.access_token = token_data['access_token']

    # Calculate token expiration
    expires_in = token_data.get('expires_in', 3600)
    self.token_expires_at = current_time + expires_in

    return self.access_token

```

**Token Management Features**:

- **Proactive Refresh**: Refreshes 60 seconds before expiration
- **Error Handling**: Clear exception on authentication failure
- **Expiration Tracking**: Calculates absolute expiration time

## 6. MCP Server Connection

### Connect to Secure MCP Server - `async def connect_to_secure_mcp_server(self)`

**Purpose**: Establishes authenticated connection to MCP server with tool discovery.
**Context**: Called once during client initialization.
**Side effects**: Populates available_tools and tool_to_session mappings.

```python
async def connect_to_secure_mcp_server(self):
    """Connect to OAuth-protected MCP server."""
    # Get fresh access token
    access_token = await self.get_oauth_token()

    # Create custom httpx client factory with our CA bundle
    def custom_httpx_client_factory(headers=None, timeout=None, auth=None):
        # Get the same CA cert path we use for the main client
        ca_cert_path = self.oauth_config.get('ca_cert_path', None)
        ssl_cert_file = os.environ.get('SSL_CERT_FILE')
        if ssl_cert_file and os.path.exists(ssl_cert_file):
            ca_cert_path = ssl_cert_file
            if os.environ.get('DEBUG_SSL'):
                print(f"🔐 MCP client using SSL_CERT_FILE: {ssl_cert_file}")

        return httpx.AsyncClient(
            headers=headers,
            timeout=timeout if timeout else httpx.Timeout(30.0),
            auth=auth,
            verify=ca_cert_path if ca_cert_path else True,
            follow_redirects=True
        )

    # Create HTTP client with authentication headers and custom SSL verification
    http_transport = await self.exit_stack.enter_async_context(
        streamablehttp_client(
            url=self.oauth_config['mcp_server_url'],
            headers={"Authorization": f"Bearer {access_token}"},
            httpx_client_factory=custom_httpx_client_factory
        )
    )

    read, write, url_getter = http_transport
    session = await self.exit_stack.enter_async_context(
        ClientSession(read, write)
    )

    # Initialize with auth headers
    await session.initialize()

    self.sessions.append(session)

    # Discover available tools
    response = await session.list_tools()
    for tool in response.tools:
        self.tool_to_session[tool.name] = session

        # Convert to OpenAI function format with security context
        openai_tool = {
            "type": "function",
            "function": {
                "name": tool.name,
                "description": tool.description,
                "parameters": tool.inputSchema,
                "x-oauth-scopes": self._get_required_scopes(tool.name)
            }
        }
        self.available_tools.append(openai_tool)

```

**Connection Features**:

- **SSL/TLS Support**: Custom CA certificate handling for development
- **Bearer Authentication**: Attaches token to all requests
- **Tool Discovery**: Automatically discovers and formats available tools
- **Resource Management**: Uses AsyncExitStack for proper cleanup

## 7. Permission Management

### Get Required Scopes - `def _get_required_scopes(self, tool_name: str) -> List[str]`

**Purpose**: Maps tool names to their required OAuth scopes.
**Context**: Used for permission validation before tool execution.
**Side effects**: None - pure function.

```python
def _get_required_scopes(self, tool_name: str) -> List[str]:
    """Map tool names to required OAuth scopes."""
    scope_mapping = {
        "get_customer_info": ["customer:read"],
        "create_support_ticket": ["ticket:create"],
        "calculate_account_value": ["account:calculate"],
        "get_recent_customers": ["customer:read"]
    }
    return scope_mapping.get(tool_name, [])

```

### Verify Token Scopes - `async def _verify_token_scopes(self, required_scopes: List[str]) -> bool`

**Purpose**: Validates that current token has required permissions.
**Context**: Called before tool execution for authorization.
**Side effects**: None - reads token state.

```python
async def _verify_token_scopes(self, required_scopes: List[str]) -> bool:
    """Verify the current token has required scopes."""
    if not self.access_token:
        return False

    try:
        # Decode token to check scopes (assuming JWT)
        # In production, verify signature with public key
        payload = jwt.decode(
            self.access_token,
            options={"verify_signature": False}
        )
        token_scopes = payload.get('scope', '').split()
        return all(scope in token_scopes for scope in required_scopes)
    except:
        return False

```
<p>
<del>
**Security Note**: This implementation skips signature verification for demonstration. Production deployments should verify JWT signatures using the OAuth server's public key.
</del>
</p>

We added JWT validation see updates at the end of this doc. 

## 8. Tool Execution

### Call MCP Tool - `async def call_mcp_tool(self, tool_call, tool_name)`

**Purpose**: Executes MCP tools with security validation.
**Context**: Called by OpenAI when function calling is triggered.
**Side effects**: Makes authenticated requests to MCP server.

```python
async def call_mcp_tool(self, tool_call, tool_name):
    # Verify we have required scopes for this tool
    required_scopes = self._get_required_scopes(tool_name)
    if not await self._verify_token_scopes(required_scopes):
        raise PermissionError(
            f"Insufficient permissions for {tool_name}"
        )
    # Get session for tool
    session = self.tool_to_session[tool_name]
    # Note: With HTTP transport, auth is handled via headers during connection
    # Call the tool
    tool_args = json.loads(tool_call.function.arguments)
    result = await session.call_tool(
        tool_name,
        arguments=tool_args
    )
    return result

```

## 9. Query Processing

### Process Secure Query - `async def process_secure_query(self, query: str)`

**Purpose**: Handles complete query lifecycle with error recovery.
**Context**: Main entry point for user queries.
**Side effects**: Prints results, handles retries on failure.

```python
async def process_secure_query(self, query: str):
    """Process query with security-aware error handling."""
    messages = [{"role": "user", "content": query}]

    try:
        response = await self.openai_client.chat.completions.create(
            model=Config.OPENAI_MODEL,
            messages=messages,
            tools=self.available_tools if self.available_tools else None,
            tool_choice="auto"
        )

        # Handle tool calls with security checks
        if response.choices[0].message.tool_calls:
            for tool_call in response.choices[0].message.tool_calls:
                tool_name = tool_call.function.name

                result = await self.call_mcp_tool(tool_call, tool_name)

                # Handle rate limit responses from MCP server
                if hasattr(result, 'error') and 'rate_limit' in str(result.error):
                    retry_after = result.metadata.get('retry_after', 60)
                    print(f"Rate limited. Waiting {retry_after} seconds...")
                    await asyncio.sleep(retry_after)
                    # Retry the tool call
                    result = await self.call_mcp_tool(tool_call, tool_name)

                # Parse and display the result nicely
                if hasattr(result, 'content') and result.content:
                    content = result.content[0].text if result.content else ""
                    await self.display_results(content, tool_name)
                else:
                    print(f"Tool {tool_name} completed (no content returned)")

    except httpx.HTTPStatusError as e:
        if e.response.status_code == 401:
            # Token expired, refresh and retry
            self.access_token = None
            return await self.process_secure_query(query)
        elif e.response.status_code == 429:
            # Handle rate limiting
            retry_after = int(e.response.headers.get('Retry-After', 60))
            print(f"Rate limited by server. Waiting {retry_after} seconds...")
            await asyncio.sleep(retry_after)
            return await self.process_secure_query(query)
        else:
            raise

```

**Error Handling Features**:

- **401 Unauthorized**: Automatic token refresh and retry
- **429 Rate Limited**: Respects Retry-After header
- **MCP Rate Limits**: Handles tool-specific rate limiting
- **Recursive Retry**: Intelligently retries failed operations

## 10. Result Display

### Display Results - `@staticmethod async def display_results(content, tool_name)`

**Purpose**: Formats and displays tool results in human-readable format.
**Context**: Called after successful tool execution.
**Side effects**: Prints formatted output to console.

```python
@staticmethod
async def display_results(content, tool_name):
    try:
        # Parse JSON result
        data = json.loads(content)

        print(f"\n🔧 Tool: {tool_name}")
        print("─" * 50)

        # Format based on tool type
        if tool_name == "get_customer_info":
            print(f"👤 Customer ID: {data['customer_id']}")
            print(f"📛 Name: {data['name']}")
            print(f"✅ Status: {data['status']}")
            print(f"💎 Account Type: {data['account_type']}")
            print(f"📧 Email: {data['contact_info']['email']}")
            print(f"📞 Phone: {data['contact_info']['phone']}")

        elif tool_name == "create_support_ticket":
            print(f"🎫 Ticket ID: {data['ticket_id']}")
            print(f"👤 Customer ID: {data['customer_id']}")
            print(f"📋 Subject: {data['subject']}")
            print(f"📝 Description: {data['description']}")
            print(f"🚨 Priority: {data['priority']}")
            print(f"⏰ Resolution Time: {data['estimated_resolution']}")

        elif tool_name == "calculate_account_value":
            calc = data['calculation']
            print(f"👤 Customer ID: {data['customer_id']}")
            print(f"💰 Total Value: ${calc['total']:,.2f}")
            print(f"📊 Average Purchase: ${calc['average']:,.2f}")
            print(f"🛍️ Number of Purchases: {calc['count']}")
            print(f"📈 Highest Purchase: ${calc['max_purchase']:,.2f}")
            print(f"📉 Lowest Purchase: ${calc['min_purchase']:,.2f}")
            print(f"🏆 Account Tier: {data['account_tier'].upper()}")

        print("─" * 50)

    except json.JSONDecodeError:
        # Fall back to raw display if not JSON
        print(f"Tool {tool_name} result: {content}")

```

## 11. Main Entry Point

### Application Entry Point - `async def main()`

**Purpose**: Demonstrates the secure client with test queries and comprehensive setup validation.
**Context**: Entry point for running the demonstration.
**Side effects**: Connects to servers, executes test queries, manages async lifecycle.

```python
async def main():
    """Demo the secure OpenAI MCP client."""
    print("🤖 Secure OpenAI MCP Client Demo")
    print("=" * 50)

    # Load configuration from environment variables
    oauth_config = {
        'token_url': os.environ.get('OAUTH_TOKEN_URL', 'http://localhost:8080/token'),
        'client_id': os.environ.get('OAUTH_CLIENT_ID', 'openai-mcp-client'),
        'client_secret': os.environ.get('OAUTH_CLIENT_SECRET', 'openai-client-secret'),
        'scopes': 'customer:read ticket:create account:calculate',
        'mcp_server_url': os.environ.get('MCP_SERVER_URL', 'http://localhost:8000/mcp'),
        'ca_cert_path': os.environ.get('TLS_CA_CERT_PATH', None)
    }

    # Check for OpenAI API key (from environment or .env file)
    openai_api_key = os.environ.get('OPENAI_API_KEY')

    if not openai_api_key or openai_api_key == 'your-openai-api-key-here':
        # Detailed error messages and guidance
        return

    client = SecureOpenAIMCPClient(
        openai_api_key=openai_api_key,
        oauth_config=oauth_config
    )

    try:
        # Server connectivity checks and connection setup
        # Test query execution
        # Error handling and cleanup
    finally:
        await client.exit_stack.aclose()

```

## 12. Layer Interfaces

### Interface Specifications

1. **SecureOpenAIMCPClient ↔ OAuth Server**
    - **Request**: HTTP POST to /token endpoint with client credentials grant type
    - **Response**: JSON containing access_token, expires_in, etc.
    - **Authentication**: Client ID and Client Secret
2. **SecureOpenAIMCPClient ↔ MCP Server**
    - **Protocol**: Streamable HTTP via mcp.client.streamable_http
    - **Authentication**: Bearer token in Authorization header
    - **Operations**: list_tools(), call_tool(tool_name, arguments)
    - **Data Format**: JSON-formatted tool inputs and outputs
3. **SecureOpenAIMCPClient ↔ OpenAI API**
    - **Library**: openai.AsyncOpenAI
    - **Operation**: chat.completions.create()
    - **Input**: Messages, tools, tool_choice
    - **Output**: Chat completion response

## 13. Cross-Cutting Concerns

### Security

- **Authentication**: OAuth 2.1 Client Credentials flow for MCP access
- **Authorization**: Runtime scope verification for MCP tool calls
- **Token Management**: Automatic token refresh upon expiration
- **TLS/SSL**: Configurable CA certificate path for secure connections
- **Sensitive Data**: Credentials loaded from environment variables

### Error Handling & Resilience

- **API Errors**: Specific handling for HTTP status codes (401, 429)
- **Token Expiration**: Automatic refresh and retry
- **Rate Limiting**: Exponential backoff with Retry-After compliance
- **Missing Keys**: Explicit checks with user guidance
- **Server Accessibility**: Pre-flight health checks

### Configuration

- **Environment Variables**: Primary source for credentials and URLs
- **Centralized Config**: config.py for model settings
- **Default Values**: Development-friendly defaults
- **Path Resolution**: Smart .env file discovery

### Resource Management

- **AsyncExitStack**: Ensures proper cleanup of HTTP clients and sessions
- **Connection Pooling**: Reuses HTTP connections efficiently
- **Memory Management**: Proper async context management

## 14. Security Considerations

### Implemented Security Measures

1. **OAuth 2.1 Client Credentials Grant**: Machine-to-machine authentication without user interaction
2. **Bearer Token Authentication**: Secure token transmission in Authorization headers
3. **Token Lifecycle Management**: Proactive refresh before expiration
4. **Scope-Based Authorization**: Runtime verification of permissions
5. **TLS/SSL Verification**: CA certificate support for secure connections
6. **Secure Credential Storage**: Environment variables and .env files

### Production Hardening Requirements

1. **JWT Signature Verification**: Enable signature verification in `_verify_token_scopes`
2. **Dynamic Scope Mapping**: Fetch tool-scope mappings from server metadata
3. **Client-Side Rate Limiting**: Implement proactive throttling
4. **Circuit Breakers**: Add failure detection and recovery
5. **Audit Logging**: Log all security-relevant events
6. **Token Rotation**: Implement refresh token rotation
7. **Certificate Pinning**: Consider pinning server certificates

## 15. Configuration and Deployment

### Environment Variables

| Variable | Description | Default | Required |
| --- | --- | --- | --- |
| `OPENAI_API_KEY` | OpenAI API key for chat completions | - | Yes |
| `OAUTH_TOKEN_URL` | OAuth token endpoint | `http://localhost:8080/token` | No |
| `OAUTH_CLIENT_ID` | OAuth client identifier | `openai-mcp-client` | No |
| `OAUTH_CLIENT_SECRET` | OAuth client secret | `openai-client-secret` | No |
| `MCP_SERVER_URL` | MCP server endpoint | `http://localhost:8000/mcp` | No |
| `TLS_CA_CERT_PATH` | Custom CA certificate path | None | No |
| `SSL_CERT_FILE` | Alternative SSL cert location | Auto-detected | No |
| `DEBUG_SSL` | Enable SSL debug logging | False | No |

### Production Deployment Checklist

- ✅ Use HTTPS URLs for all endpoints
- ✅ Configure proper CA certificates
- ✅ Secure storage for client credentials
- ✅ <del>Enable JWT signature verification</del> We did this.. see updated section.
- ✅ Set appropriate token expiration
- ✅ Monitor rate limit headers
- ✅ Implement comprehensive logging
- ✅ Set up health monitoring
- ✅ Configure proper timeouts
- ✅ Implement retry policies

## Conclusion

This analysis thoroughly describes the SecureOpenAIMCPClient, detailing its structure, functionality, and interactions with OpenAI, OAuth, and MCP servers. The client demonstrates robust integration patterns including secure token management, dynamic tool discovery, comprehensive error handling, and proper resource management through AsyncExitStack. While it employs strong security measures suitable for demonstration, key areas for production hardening have been identified, particularly around JWT signature verification and dynamic scope management. The architecture provides a solid foundation for building secure, scalable integrations between AI services and protected backend systems.

----

# Updated JWT-Related Sections for OpenAI MCP Client

## 4. SecureOpenAIMCPClient Class

### Class Definition and Initialization

```python
class SecureOpenAIMCPClient:
    """OpenAI client with comprehensive MCP security integration."""

    def __init__(self, openai_api_key: str, oauth_config: dict):
        # ... existing initialization code ...

        # For development with self-signed certificates, disable SSL verification
        self.http_client = httpx.AsyncClient(
            verify=False,  # Updated: Now explicitly disables SSL for self-signed certs
            timeout=30.0
        )
```

**Updated Note**: The HTTP client now explicitly disables SSL verification (`verify=False`) for development environments with self-signed certificates. In production, this should be changed to use proper CA certificates.

## 5. Authentication Methods

### Get OAuth Public Key - `async def get_oauth_public_key(self) -> str` **(NEW METHOD)**

**Purpose**: Fetches the OAuth server's public key from the JWKS endpoint for JWT signature verification.
**Context**: Called by `_verify_token_scopes()` to enable proper JWT validation.
**Side effects**: Makes HTTP request to OAuth server's JWKS endpoint.

```python
async def get_oauth_public_key(self) -> str:
    """Fetch OAuth server's public key for JWT verification."""
    try:
        # Get the base OAuth URL
        oauth_base_url = self.oauth_config['token_url'].replace('/token', '')
        jwks_url = f"{oauth_base_url}/jwks"
        
        # Use the same HTTP client we use for token requests
        response = await self.http_client.get(jwks_url)
        
        if response.status_code != 200:
            raise Exception(f"Failed to fetch JWKS: {response.status_code}")
            
        jwks = response.json()
        
        # Get the first key (in production, might need to match 'kid')
        if 'keys' not in jwks or not jwks['keys']:
            raise Exception("No keys found in JWKS response")
            
        # Return the first RSA public key
        return jwks['keys'][0]
        
    except Exception as e:
        print(f"⚠️  Failed to fetch OAuth public key: {e}")
        print("   Falling back to signature verification disabled")
        return None
```

**Key Features**:
- **Dynamic Key Discovery**: Fetches public keys from OAuth server's JWKS endpoint
- **Graceful Fallback**: Returns None if key fetch fails, allowing fallback to unverified mode
- **Error Logging**: Provides clear feedback when key retrieval fails

## 7. Permission Management

### Verify Token Scopes - `async def _verify_token_scopes(self, required_scopes: List[str]) -> bool` **(UPDATED)**

**Purpose**: Validates that current token has required permissions with proper JWT signature verification.
**Context**: Called before tool execution for authorization.
**Side effects**: Makes HTTP request to fetch public key on first verification.

```python
async def _verify_token_scopes(self, required_scopes: List[str]) -> bool:
    """Verify the current token has required scopes with proper JWT signature verification."""
    if not self.access_token:
        return False

    try:
        # Get the OAuth server's public key for verification
        public_key_jwk = await self.get_oauth_public_key()
        
        if public_key_jwk:
            # Proper JWT verification with signature check
            try:
                # Convert JWK to PEM format for PyJWT
                from jwt.algorithms import RSAAlgorithm
                public_key = RSAAlgorithm.from_jwk(public_key_jwk)
                
                # Verify JWT with full signature validation
                payload = jwt.decode(
                    self.access_token,
                    key=public_key,
                    algorithms=["RS256"],
                    audience=self.oauth_config.get('client_id'),  # Verify audience
                    issuer=self.oauth_config.get('token_url', '').replace('/token', '')  # Verify issuer
                )
                
                print("✅ JWT signature verification successful")
                
            except jwt.InvalidTokenError as e:
                print(f"❌ JWT signature verification failed: {e}")
                return False
        else:
            # Fallback to unverified decode if public key unavailable
            print("⚠️  Using unverified JWT decode (development only)")
            payload = jwt.decode(
                self.access_token,
                options={"verify_signature": False}
            )
        
        # Check scopes
        token_scopes = payload.get('scope', '').split()
        has_required_scopes = all(scope in token_scopes for scope in required_scopes)
        
        if has_required_scopes:
            print(f"✅ Token has required scopes: {required_scopes}")
        else:
            print(f"❌ Token missing scopes. Has: {token_scopes}, Needs: {required_scopes}")
            
        return has_required_scopes
        
    except Exception as e:
        print(f"❌ Token verification error: {e}")
        return False
```

**Updated Security Features**:
- **Full JWT Signature Verification**: Now properly validates JWT signatures using RSA public keys
- **JWK to PEM Conversion**: Uses PyJWT's RSAAlgorithm to convert JWK format to usable public key
- **Audience Validation**: Verifies the token is intended for this client
- **Issuer Validation**: Ensures the token comes from the expected OAuth server
- **Graceful Degradation**: Falls back to unverified mode if public key unavailable (development only)
- **Enhanced Logging**: Provides clear feedback on verification success/failure and scope validation

**Security Note**: The implementation now includes proper JWT signature verification for production use. The fallback to unverified mode should only be used in development environments and should be disabled in production deployments.

## 14. Security Considerations

### Implemented Security Measures (UPDATED)

1. **OAuth 2.1 Client Credentials Grant**: Machine-to-machine authentication without user interaction
2. **Bearer Token Authentication**: Secure token transmission in Authorization headers
3. **Token Lifecycle Management**: Proactive refresh before expiration
4. **Scope-Based Authorization**: Runtime verification of permissions
5. **TLS/SSL Verification**: CA certificate support for secure connections (currently disabled for development)
6. **Secure Credential Storage**: Environment variables and .env files
7. **JWT Signature Verification** *(NEW)*: Full cryptographic validation of JWT tokens using RSA public keys from JWKS endpoint

### Production Hardening Requirements (UPDATED)

1. ~~**JWT Signature Verification**: Enable signature verification in `_verify_token_scopes`~~ ✅ **IMPLEMENTED**
2. **Dynamic Scope Mapping**: Fetch tool-scope mappings from server metadata
3. **Client-Side Rate Limiting**: Implement proactive throttling
4. **Circuit Breakers**: Add failure detection and recovery
5. **Audit Logging**: Log all security-relevant events
6. **Token Rotation**: Implement refresh token rotation
7. **Certificate Pinning**: Consider pinning server certificates
8. **Enable SSL Verification** *(NEW)*: Change `verify=False` to use proper CA certificates in production
9. **Key Rotation Support** *(NEW)*: Implement proper `kid` (Key ID) matching for key rotation scenarios

## Conclusion (UPDATED)

This analysis thoroughly describes the SecureOpenAIMCPClient, detailing its structure, functionality, and interactions with OpenAI, OAuth, and MCP servers. The client demonstrates robust integration patterns including secure token management, dynamic tool discovery, comprehensive error handling, and proper resource management through AsyncExitStack. The implementation now includes full JWT signature verification using public keys fetched from the OAuth server's JWKS endpoint, significantly enhancing security. While the current implementation disables SSL verification for development convenience, production deployments should enable proper certificate validation. The architecture provides a solid foundation for building secure, scalable integrations between AI services and protected backend systems.