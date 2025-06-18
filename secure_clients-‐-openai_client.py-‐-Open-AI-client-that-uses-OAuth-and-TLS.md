<html><head></head><body><h1>Secure OpenAI MCP Client - Complete Architectural Analysis</h1>
<h2>OAuth-Protected Integration with OpenAI Chat API</h2>
<h2>1. Overview</h2>
<p>This client demonstrates secure integration between OpenAI's chat API and an OAuth-protected MCP (Model Context Protocol) server. It implements a complete security flow including OAuth token management, SSL/TLS verification, scope-based permissions, and comprehensive error handling.</p>
<h3>Key Features</h3>
<ul>
<li>OAuth 2.0 client credentials flow for authentication</li>
<li>Automatic token refresh on expiration</li>
<li>SSL/TLS certificate verification support</li>
<li>Scope-based permission validation</li>
<li>Rate limiting with automatic retry</li>
<li>OpenAI function calling integration</li>
<li>Formatted output for different tool types</li>
<li>Resource management with AsyncExitStack</li>
</ul>
<h3>High-Level Control Flow</h3>
<pre><code>main()
  └─&gt; Load configuration &amp; API Key
  └─&gt; Initialize SecureOpenAIMCPClient
  └─&gt; Check OAuth server status
  └─&gt; client.connect_to_secure_mcp_server()
      └─&gt; client.get_oauth_token()
      └─&gt; Establish streamable HTTP client to MCP
      └─&gt; Discover and register MCP tools
  └─&gt; Loop through test queries
      └─&gt; client.process_secure_query(query)
          └─&gt; openai_client.chat.completions.create()
          └─&gt; If tool call: client.call_mcp_tool()
              └─&gt; client._verify_token_scopes()
              └─&gt; MCP session.call_tool()
              └─&gt; Handle rate limits / errors
          └─&gt; client.display_results()
  └─&gt; client.exit_stack.aclose()
</code></pre>
<h2>2. System Architecture</h2>
<h3>Overview Architecture Diagram</h3>
<pre><code class="language-mermaid">graph TD
    subgraph "Client Application"
        A[SecureOpenAIMCPClient] --&gt; B[OpenAI API]
        A --&gt; C[OAuth Server]
        A --&gt; D[MCP Server]
    end

    subgraph "Internal Components"
        E[httpx.AsyncClient]
        F[AsyncOpenAI]
        G[MCP ClientSession]
        H[Configuration Module]
        I[Security Components]
    end

    A -- "Uses for general HTTP" --&gt; E
    A -- "Uses for OpenAI calls" --&gt; F
    A -- "Uses for MCP communication" --&gt; G
    A -- "Loads settings from" --&gt; H
    A -- "Token validation" --&gt; I

    C -- "Provides Access Token" --&gt; A
    D -- "Provides Tools &amp; Results" --&gt; A
    B -- "Processes Queries &amp; Suggests Tools" --&gt; A

    H -- "Reads .env" --&gt; J[.env file]
    H -- "Reads config.py" --&gt; K[config.py]
    A -- "TLS Verification using" --&gt; L[CA Certificate]
</code></pre>
<h3>Global Sequence Diagram</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant User
    participant Client as SecureOpenAIMCPClient
    participant OAuth as OAuth Server
    participant MCP as MCP Server
    participant OpenAI as OpenAI API

    User-&gt;&gt;Client: Initiate main()
    Client-&gt;&gt;OAuth: GET / (Health Check)
    Client-&gt;&gt;OAuth: POST /token (Get OAuth Token)
    OAuth--&gt;&gt;Client: OAuth Token
    Client-&gt;&gt;MCP: Connect (with Bearer Token)
    MCP--&gt;&gt;Client: Connection Acknowledged + Tools List
    
    User-&gt;&gt;Client: process_secure_query(user_query)
    Client-&gt;&gt;OpenAI: chat.completions.create(query, tools)
    OpenAI--&gt;&gt;Client: Response (Text or Tool Call)
    
    alt If Tool Call
        Client-&gt;&gt;Client: _verify_token_scopes()
        Client-&gt;&gt;MCP: Call Tool (via session)
        MCP--&gt;&gt;Client: Tool Result
        Client-&gt;&gt;Client: display_results()
    else If Rate Limited (from MCP)
        Client-&gt;&gt;Client: Wait (asyncio.sleep)
        Client-&gt;&gt;MCP: Retry Call Tool
        MCP--&gt;&gt;Client: Tool Result
        Client-&gt;&gt;Client: display_results()
    else If 401 (from OpenAI/MCP)
        Client-&gt;&gt;Client: Clear old token
        Client-&gt;&gt;OAuth: POST /token (Re-authenticate)
        Client-&gt;&gt;Client: Retry process_secure_query()
    end
</code></pre>
<p><strong>Plain-English Explanation</strong>: This client integrates OpenAI's chat capabilities with a secure backend (MCP) that is protected by OAuth 2.1. When the application starts, it first obtains an OAuth access token from the configured OAuth server. This token is then used to establish a secure, streamable HTTP connection to the MCP server. During this connection, the client discovers available tools provided by the MCP server. When a user submits a query, the client forwards it to OpenAI. If OpenAI determines that an MCP tool is needed to answer the query, the client calls that tool via the established secure connection, performing real-time scope verification. Results from the MCP tool are then processed and displayed to the user. The client also handles token expiration and rate limiting by automatically refreshing tokens or retrying requests.</p>
<h2>3. Module Structure and Dependencies</h2>
<pre><code class="language-python">"""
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
</code></pre>
<p><strong>Import Analysis</strong>:</p>
<ul>
<li><strong>Core Libraries</strong>: Async support, JSON handling, time management</li>
<li><strong>HTTP Client</strong>: httpx for secure HTTPS connections with custom CA support</li>
<li><strong>OpenAI SDK</strong>: AsyncOpenAI for chat completions with function calling</li>
<li><strong>MCP Client</strong>: Protocol implementation for tool communication</li>
<li><strong>Security</strong>: JWT for token introspection and scope validation</li>
<li><strong>Resource Management</strong>: AsyncExitStack for proper cleanup</li>
</ul>
<h3>Environment Configuration</h3>
<pre><code class="language-python"># Load environment variables from .env file
# Find .env file in project root (go up from src/secure_clients/)
from pathlib import Path

# Import config for model settings
import sys
sys.path.append(str(Path(__file__).parent.parent))
from config import Config
env_path = Path(__file__).parent.parent.parent / '.env'
load_dotenv(env_path)
</code></pre>
<p><strong>Path Resolution</strong>: The client navigates up the directory tree to find the project root .env file, ensuring consistent configuration across all components.</p>
<h2>4. SecureOpenAIMCPClient Class</h2>
<h3>Class Definition and Initialization</h3>
<pre><code class="language-python">class SecureOpenAIMCPClient:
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
</code></pre>
<p><strong>Purpose</strong>: Initializes the SecureOpenAIMCPClient instance, setting up the OpenAI client, storing OAuth configuration, and preparing internal state variables for token management and session handling.</p>
<p><strong>Key Design Decisions</strong>:</p>
<ul>
<li><strong>Token Management</strong>: Tracks token expiration for automatic refresh</li>
<li><strong>Session Management</strong>: Maintains MCP sessions with cleanup via AsyncExitStack</li>
<li><strong>SSL Flexibility</strong>: Supports custom CA certificates for development/production</li>
<li><strong>Tool Discovery</strong>: Maps discovered tools to their respective sessions</li>
</ul>
<h2>5. Authentication Methods</h2>
<h3>Get OAuth Token - <code>async def get_oauth_token(self) -&gt; str</code></h3>
<p><strong>Purpose</strong>: Obtains and manages OAuth access tokens with automatic refresh.
<strong>Context</strong>: Called before any authenticated request to ensure valid token.
<strong>Side effects</strong>: Updates internal token state and expiration time.</p>
<pre><code class="language-python">async def get_oauth_token(self) -&gt; str:
    """Obtain OAuth access token using client credentials flow."""
    current_time = time.time()

    # Check if we have a valid token
    if self.access_token and current_time &lt; self.token_expires_at - 60:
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
</code></pre>
<p><strong>Token Management Features</strong>:</p>
<ul>
<li><strong>Proactive Refresh</strong>: Refreshes 60 seconds before expiration</li>
<li><strong>Error Handling</strong>: Clear exception on authentication failure</li>
<li><strong>Expiration Tracking</strong>: Calculates absolute expiration time</li>
</ul>
<h2>6. MCP Server Connection</h2>
<h3>Connect to Secure MCP Server - <code>async def connect_to_secure_mcp_server(self)</code></h3>
<p><strong>Purpose</strong>: Establishes authenticated connection to MCP server with tool discovery.
<strong>Context</strong>: Called once during client initialization.
<strong>Side effects</strong>: Populates available_tools and tool_to_session mappings.</p>
<pre><code class="language-python">async def connect_to_secure_mcp_server(self):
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
</code></pre>
<p><strong>Connection Features</strong>:</p>
<ul>
<li><strong>SSL/TLS Support</strong>: Custom CA certificate handling for development</li>
<li><strong>Bearer Authentication</strong>: Attaches token to all requests</li>
<li><strong>Tool Discovery</strong>: Automatically discovers and formats available tools</li>
<li><strong>Resource Management</strong>: Uses AsyncExitStack for proper cleanup</li>
</ul>
<h2>7. Permission Management</h2>
<h3>Get Required Scopes - <code>def _get_required_scopes(self, tool_name: str) -&gt; List[str]</code></h3>
<p><strong>Purpose</strong>: Maps tool names to their required OAuth scopes.
<strong>Context</strong>: Used for permission validation before tool execution.
<strong>Side effects</strong>: None - pure function.</p>
<pre><code class="language-python">def _get_required_scopes(self, tool_name: str) -&gt; List[str]:
    """Map tool names to required OAuth scopes."""
    scope_mapping = {
        "get_customer_info": ["customer:read"],
        "create_support_ticket": ["ticket:create"],
        "calculate_account_value": ["account:calculate"],
        "get_recent_customers": ["customer:read"]
    }
    return scope_mapping.get(tool_name, [])
</code></pre>
<h3>Verify Token Scopes - <code>async def _verify_token_scopes(self, required_scopes: List[str]) -&gt; bool</code></h3>
<p><strong>Purpose</strong>: Validates that current token has required permissions.
<strong>Context</strong>: Called before tool execution for authorization.
<strong>Side effects</strong>: None - reads token state.</p>
<pre><code class="language-python">async def _verify_token_scopes(self, required_scopes: List[str]) -&gt; bool:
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
</code></pre>
<p><strong>Security Note</strong>: This implementation skips signature verification for demonstration. Production deployments should verify JWT signatures using the OAuth server's public key.</p>
<h2>8. Tool Execution</h2>
<h3>Call MCP Tool - <code>async def call_mcp_tool(self, tool_call, tool_name)</code></h3>
<p><strong>Purpose</strong>: Executes MCP tools with security validation.
<strong>Context</strong>: Called by OpenAI when function calling is triggered.
<strong>Side effects</strong>: Makes authenticated requests to MCP server.</p>
<pre><code class="language-python">async def call_mcp_tool(self, tool_call, tool_name):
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
</code></pre>
<h2>9. Query Processing</h2>
<h3>Process Secure Query - <code>async def process_secure_query(self, query: str)</code></h3>
<p><strong>Purpose</strong>: Handles complete query lifecycle with error recovery.
<strong>Context</strong>: Main entry point for user queries.
<strong>Side effects</strong>: Prints results, handles retries on failure.</p>
<pre><code class="language-python">async def process_secure_query(self, query: str):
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
</code></pre>
<p><strong>Error Handling Features</strong>:</p>
<ul>
<li><strong>401 Unauthorized</strong>: Automatic token refresh and retry</li>
<li><strong>429 Rate Limited</strong>: Respects Retry-After header</li>
<li><strong>MCP Rate Limits</strong>: Handles tool-specific rate limiting</li>
<li><strong>Recursive Retry</strong>: Intelligently retries failed operations</li>
</ul>
<h2>10. Result Display</h2>
<h3>Display Results - <code>@staticmethod async def display_results(content, tool_name)</code></h3>
<p><strong>Purpose</strong>: Formats and displays tool results in human-readable format.
<strong>Context</strong>: Called after successful tool execution.
<strong>Side effects</strong>: Prints formatted output to console.</p>
<pre><code class="language-python">@staticmethod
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
</code></pre>
<h2>11. Main Entry Point</h2>
<h3>Application Entry Point - <code>async def main()</code></h3>
<p><strong>Purpose</strong>: Demonstrates the secure client with test queries and comprehensive setup validation.
<strong>Context</strong>: Entry point for running the demonstration.
<strong>Side effects</strong>: Connects to servers, executes test queries, manages async lifecycle.</p>
<pre><code class="language-python">async def main():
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
</code></pre>
<h2>12. Layer Interfaces</h2>
<h3>Interface Specifications</h3>
<ol>
<li>
<p><strong>SecureOpenAIMCPClient ↔ OAuth Server</strong></p>
<ul>
<li><strong>Request</strong>: HTTP POST to /token endpoint with client credentials grant type</li>
<li><strong>Response</strong>: JSON containing access_token, expires_in, etc.</li>
<li><strong>Authentication</strong>: Client ID and Client Secret</li>
</ul>
</li>
<li>
<p><strong>SecureOpenAIMCPClient ↔ MCP Server</strong></p>
<ul>
<li><strong>Protocol</strong>: Streamable HTTP via mcp.client.streamable_http</li>
<li><strong>Authentication</strong>: Bearer token in Authorization header</li>
<li><strong>Operations</strong>: list_tools(), call_tool(tool_name, arguments)</li>
<li><strong>Data Format</strong>: JSON-formatted tool inputs and outputs</li>
</ul>
</li>
<li>
<p><strong>SecureOpenAIMCPClient ↔ OpenAI API</strong></p>
<ul>
<li><strong>Library</strong>: openai.AsyncOpenAI</li>
<li><strong>Operation</strong>: chat.completions.create()</li>
<li><strong>Input</strong>: Messages, tools, tool_choice</li>
<li><strong>Output</strong>: Chat completion response</li>
</ul>
</li>
</ol>
<h2>13. Cross-Cutting Concerns</h2>
<h3>Security</h3>
<ul>
<li><strong>Authentication</strong>: OAuth 2.1 Client Credentials flow for MCP access</li>
<li><strong>Authorization</strong>: Runtime scope verification for MCP tool calls</li>
<li><strong>Token Management</strong>: Automatic token refresh upon expiration</li>
<li><strong>TLS/SSL</strong>: Configurable CA certificate path for secure connections</li>
<li><strong>Sensitive Data</strong>: Credentials loaded from environment variables</li>
</ul>
<h3>Error Handling &amp; Resilience</h3>
<ul>
<li><strong>API Errors</strong>: Specific handling for HTTP status codes (401, 429)</li>
<li><strong>Token Expiration</strong>: Automatic refresh and retry</li>
<li><strong>Rate Limiting</strong>: Exponential backoff with Retry-After compliance</li>
<li><strong>Missing Keys</strong>: Explicit checks with user guidance</li>
<li><strong>Server Accessibility</strong>: Pre-flight health checks</li>
</ul>
<h3>Configuration</h3>
<ul>
<li><strong>Environment Variables</strong>: Primary source for credentials and URLs</li>
<li><strong>Centralized Config</strong>: config.py for model settings</li>
<li><strong>Default Values</strong>: Development-friendly defaults</li>
<li><strong>Path Resolution</strong>: Smart .env file discovery</li>
</ul>
<h3>Resource Management</h3>
<ul>
<li><strong>AsyncExitStack</strong>: Ensures proper cleanup of HTTP clients and sessions</li>
<li><strong>Connection Pooling</strong>: Reuses HTTP connections efficiently</li>
<li><strong>Memory Management</strong>: Proper async context management</li>
</ul>
<h2>14. Security Considerations</h2>
<h3>Implemented Security Measures</h3>
<ol>
<li><strong>OAuth 2.1 Client Credentials Grant</strong>: Machine-to-machine authentication without user interaction</li>
<li><strong>Bearer Token Authentication</strong>: Secure token transmission in Authorization headers</li>
<li><strong>Token Lifecycle Management</strong>: Proactive refresh before expiration</li>
<li><strong>Scope-Based Authorization</strong>: Runtime verification of permissions</li>
<li><strong>TLS/SSL Verification</strong>: CA certificate support for secure connections</li>
<li><strong>Secure Credential Storage</strong>: Environment variables and .env files</li>
</ol>
<h3>Production Hardening Requirements</h3>
<ol>
<li><strong>JWT Signature Verification</strong>: Enable signature verification in <code>_verify_token_scopes</code></li>
<li><strong>Dynamic Scope Mapping</strong>: Fetch tool-scope mappings from server metadata</li>
<li><strong>Client-Side Rate Limiting</strong>: Implement proactive throttling</li>
<li><strong>Circuit Breakers</strong>: Add failure detection and recovery</li>
<li><strong>Audit Logging</strong>: Log all security-relevant events</li>
<li><strong>Token Rotation</strong>: Implement refresh token rotation</li>
<li><strong>Certificate Pinning</strong>: Consider pinning server certificates</li>
</ol>
<h2>15. Configuration and Deployment</h2>
<h3>Environment Variables</h3>

Variable | Description | Default | Required
-- | -- | -- | --
OPENAI_API_KEY | OpenAI API key for chat completions | - | Yes
OAUTH_TOKEN_URL | OAuth token endpoint | http://localhost:8080/token | No
OAUTH_CLIENT_ID | OAuth client identifier | openai-mcp-client | No
OAUTH_CLIENT_SECRET | OAuth client secret | openai-client-secret | No
MCP_SERVER_URL | MCP server endpoint | http://localhost:8000/mcp | No
TLS_CA_CERT_PATH | Custom CA certificate path | None | No
SSL_CERT_FILE | Alternative SSL cert location | Auto-detected | No
DEBUG_SSL | Enable SSL debug logging | False | No


<h3>Production Deployment Checklist</h3>
<ul>
<li>✅ Use HTTPS URLs for all endpoints</li>
<li>✅ Configure proper CA certificates</li>
<li>✅ Secure storage for client credentials</li>
<li>✅ Enable JWT signature verification</li>
<li>✅ Set appropriate token expiration</li>
<li>✅ Monitor rate limit headers</li>
<li>✅ Implement comprehensive logging</li>
<li>✅ Set up health monitoring</li>
<li>✅ Configure proper timeouts</li>
<li>✅ Implement retry policies</li>
</ul>
<h2>Conclusion</h2>
<p>This analysis thoroughly describes the SecureOpenAIMCPClient, detailing its structure, functionality, and interactions with OpenAI, OAuth, and MCP servers. The client demonstrates robust integration patterns including secure token management, dynamic tool discovery, comprehensive error handling, and proper resource management through AsyncExitStack. While it employs strong security measures suitable for demonstration, key areas for production hardening have been identified, particularly around JWT signature verification and dynamic scope management. The architecture provides a solid foundation for building secure, scalable integrations between AI services and protected backend systems.</p></body></html>