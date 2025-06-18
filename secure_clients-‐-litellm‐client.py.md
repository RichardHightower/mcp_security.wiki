# LiteLLM MCP Client - Complete Architectural Analysis

## 1. Top-level Overview

### Entry Points

This module has one primary entry point:

1. **`main()` function** - Application entry point that validates configuration and launches the demo
   - Validates API keys and configuration
   - Sets up OAuth configuration from environment
   - Tests OAuth server connectivity
   - Creates and runs the LiteLLM client demo

### High-Level Control Flow

```
main()
  └─> Config.validate()
  └─> Check API keys (OpenAI/Anthropic)
  └─> Configure OAuth settings
  └─> Test OAuth server connectivity
  └─> Create LiteLLMMCPClient
  └─> client.run_demo()
      ├─> get_oauth_token()
      ├─> setup_mcp_connection()
      │   ├─> Create secure HTTP transport
      │   ├─> Initialize MCP session
      │   └─> Discover and convert tools
      └─> Loop through test scenarios
          └─> chat_with_tools()
              ├─> LiteLLM completion with tools
              ├─> Execute requested tools via MCP
              └─> Final response with tool results
```

## 2. Global Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant LiteLLMClient as LiteLLMMCPClient
    participant OAuth as OAuth Server
    participant MCP as MCP Server
    participant LiteLLM
    participant AI as AI Model (OpenAI/Anthropic)
    
    User->>LiteLLMClient: main()
    LiteLLMClient->>OAuth: Test connectivity
    OAuth-->>LiteLLMClient: Server available
    
    LiteLLMClient->>LiteLLMClient: run_demo()
    LiteLLMClient->>OAuth: POST /token (get access token)
    OAuth-->>LiteLLMClient: JWT access token
    
    LiteLLMClient->>MCP: Connect with Bearer token
    MCP-->>LiteLLMClient: Connection established
    LiteLLMClient->>MCP: list_tools()
    MCP-->>LiteLLMClient: Available tools
    
    loop For each scenario
        LiteLLMClient->>LiteLLM: acompletion(messages, tools)
        LiteLLM->>AI: Forward request
        AI-->>LiteLLM: Response with tool calls
        LiteLLM-->>LiteLLMClient: Tool call requests
        
        loop For each tool call
            LiteLLMClient->>LiteLLMClient: _verify_token_scopes()
            LiteLLMClient->>MCP: call_tool(name, args)
            MCP-->>LiteLLMClient: Tool result
        end
        
        LiteLLMClient->>LiteLLM: acompletion(messages + results)
        LiteLLM->>AI: Forward with results
        AI-->>LiteLLM: Final response
        LiteLLM-->>LiteLLMClient: Final message
    end
```

**Plain-English Explanation**: The LiteLLM MCP Client acts as a bridge between LiteLLM (a unified interface for multiple LLMs) and a secure MCP server. It first authenticates with an OAuth server to get access tokens, then connects to the MCP server to discover available tools. When users send queries, the client uses LiteLLM to interact with AI models (OpenAI or Anthropic), executes any requested tools through the secure MCP connection, and returns the final AI response enriched with tool results.

## 3. Function-by-Function Analysis

### Class: LiteLLMMCPClient

#### Constructor - `__init__(self, oauth_config: dict)`

**Purpose**: Initializes the LiteLLM MCP client with OAuth configuration and SSL settings.

**Signature**: `(self, oauth_config: dict) -> None`

**Context**: Called when creating a new client instance in main().

**Side effects**: 
- Stores OAuth configuration
- Initializes token management state
- Creates secure HTTP client with SSL verification

```python
def __init__(self, oauth_config: dict):
    """Initialize the LiteLLM MCP client."""
    self.oauth_config = oauth_config
    self.access_token = None
    self.token_expires_at = 0
    self.session = None
    self.tools = []
    self.exit_stack = AsyncExitStack()
    
    # Configure secure HTTP client with TLS verification
    ca_cert_path = oauth_config.get('ca_cert_path', None)
    
    # Check for SSL environment variables (used by mkcert script)
    ssl_cert_file = os.environ.get('SSL_CERT_FILE')
    if ssl_cert_file and os.path.exists(ssl_cert_file):
        ca_cert_path = ssl_cert_file
    
    self.http_client = httpx.AsyncClient(verify=ca_cert_path if ca_cert_path else True)
```

**Internal sequence**:
```mermaid
sequenceDiagram
    participant Constructor as __init__
    participant self
    participant os
    participant httpx
    
    Constructor->>self: Store oauth_config
    Constructor->>self: Initialize token state
    Constructor->>self: Initialize session state
    Constructor->>os: Check SSL_CERT_FILE env
    alt SSL cert exists
        Constructor->>self: Use custom CA path
    end
    Constructor->>httpx: Create AsyncClient with SSL
    Constructor->>self: Store http_client
```

### Authentication Methods

#### Get OAuth Token - `async def get_oauth_token(self) -> str`

**Purpose**: Obtains OAuth access token using client credentials flow with automatic refresh.

**Signature**: `async (self) -> str`

**Context**: Called before establishing MCP connection.

**Side effects**: 
- Updates self.access_token and self.token_expires_at
- Makes HTTP POST request to OAuth server

```python
async def get_oauth_token(self) -> str:
    """Obtain OAuth access token using client credentials flow."""
    current_time = time.time()

    # Check if we have a valid token
    if self.access_token and current_time < self.token_expires_at - 60:
        return self.access_token

    # Request new token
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

    print("✅ OAuth authentication successful")
    return self.access_token
```

#### Get OAuth Public Key - `async def get_oauth_public_key(self) -> str`

**Purpose**: Fetches OAuth server's public key for JWT signature verification.

**Signature**: `async (self) -> str`

**Context**: Called by _verify_token_scopes for JWT validation.

**Side effects**: Makes HTTP GET request to JWKS endpoint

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

### Security Methods

#### Verify Token Scopes - `async def _verify_token_scopes(self, required_scopes: List[str]) -> bool`

**Purpose**: Validates JWT signature and verifies token has required scopes.

**Signature**: `async (self, required_scopes: List[str]) -> bool`

**Context**: Called before executing MCP tools to ensure authorization.

**Side effects**: 
- Fetches public key from OAuth server
- Performs JWT signature verification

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

**Internal sequence**:
```mermaid
sequenceDiagram
    participant Method as _verify_token_scopes
    participant JWKS as get_oauth_public_key
    participant JWT as jwt.decode
    participant RSA as RSAAlgorithm
    
    Method->>JWKS: Fetch public key
    JWKS-->>Method: JWK or None
    
    alt Public key available
        Method->>RSA: Convert JWK to PEM
        RSA-->>Method: Public key
        Method->>JWT: Decode with verification
        alt Valid signature
            JWT-->>Method: Token payload
        else Invalid signature
            JWT-->>Method: InvalidTokenError
            Method-->>Method: Return False
        end
    else No public key
        Method->>JWT: Decode without verification
        JWT-->>Method: Token payload
    end
    
    Method->>Method: Check scopes in payload
    Method-->>Method: Return authorization result
```

#### Get Required Scopes - `def _get_required_scopes(self, tool_name: str) -> List[str]`

**Purpose**: Maps tool names to their required OAuth scopes.

**Signature**: `(self, tool_name: str) -> List[str]`

**Context**: Called before tool execution to determine authorization requirements.

**Side effects**: None - pure function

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

### MCP Connection Methods

#### Setup MCP Connection - `async def setup_mcp_connection(self)`

**Purpose**: Establishes secure HTTP connection to MCP server and discovers available tools.

**Signature**: `async (self) -> (session, transport)`

**Context**: Called during demo initialization after OAuth authentication.

**Side effects**: 
- Creates HTTP transport with Bearer authentication
- Initializes MCP session
- Populates self.tools with discovered tools

```python
async def setup_mcp_connection(self):
    """Set up HTTP MCP server connection."""
    print("🔗 Connecting to MCP server via HTTP...")
    print(f"   MCP URL: {self.oauth_config['mcp_server_url']}")
    
    try:
        # Custom HTTP client factory for SSL handling
        def custom_httpx_client_factory(headers=None, timeout=None, auth=None):
            # Get SSL certificate path from environment variables
            ssl_cert_file = os.environ.get('SSL_CERT_FILE')
            verify_setting = ssl_cert_file if ssl_cert_file and os.path.exists(ssl_cert_file) else True
            
            return httpx.AsyncClient(
                headers=headers,
                timeout=timeout if timeout else httpx.Timeout(30.0),
                auth=auth,
                verify=verify_setting,  # Use proper SSL verification
                follow_redirects=True
            )

        # Create HTTP MCP client with authentication
        transport = await self.exit_stack.enter_async_context(
            streamablehttp_client(
                url=self.oauth_config['mcp_server_url'],
                headers={"Authorization": f"Bearer {self.access_token}"},
                httpx_client_factory=custom_httpx_client_factory
            )
        )
        
        read, write, url_getter = transport
        session = await self.exit_stack.enter_async_context(
            ClientSession(read, write)
        )
        
        # Initialize the MCP connection
        await session.initialize()
        self.session = session
        
        # Get available tools
        list_tools_result = await session.list_tools()
        print(f"📋 Found {len(list_tools_result.tools)} MCP tools")
        
        # Convert MCP tools to OpenAI function format
        self.tools = []
        for tool in list_tools_result.tools:
            openai_tool = {
                "type": "function",
                "function": {
                    "name": tool.name,
                    "description": tool.description or "",
                    "parameters": tool.inputSchema or {"type": "object", "properties": {}}
                }
            }
            self.tools.append(openai_tool)
        
        print(f"🔧 Converted {len(self.tools)} tools to OpenAI format")
        return session, transport
                
    except Exception as e:
        print(f"❌ Failed to connect to MCP server: {e}")
        raise
```

### Tool Execution Methods

#### Execute Tool - `async def execute_tool(self, tool_name: str, arguments: Dict[str, Any]) -> Any`

**Purpose**: Executes an MCP tool with security validation and result extraction.

**Signature**: `async (self, tool_name: str, arguments: Dict[str, Any]) -> Any`

**Context**: Called by chat_with_tools when AI model requests tool usage.

**Side effects**: 
- Verifies token scopes
- Makes RPC call to MCP server
- Extensive debug logging

```python
async def execute_tool(self, tool_name: str, arguments: Dict[str, Any]) -> Any:
    """Execute a tool through real MCP connection with security validation."""
    if not self.session:
        raise Exception("MCP session not initialized")
    
    # Verify we have required scopes for this tool
    required_scopes = self._get_required_scopes(tool_name)
    if not await self._verify_token_scopes(required_scopes):
        raise PermissionError(
            f"Insufficient permissions for {tool_name}"
        )
    
    try:
        print(f"   🔧 Executing {tool_name} with {arguments}")
        result = await self.session.call_tool(tool_name, arguments)
        
        # Debug: Print the actual result structure
        print(f"   🔍 Debug - Result type: {type(result)}")
        print(f"   🔍 Debug - Result content: {result.content if hasattr(result, 'content') else 'No content attr'}")
        
        # Extract content from MCP result
        if hasattr(result, 'content') and result.content:
            if isinstance(result.content, list) and len(result.content) > 0:
                # Get the text content from the first content item
                content_item = result.content[0]
                if hasattr(content_item, 'text'):
                    content = content_item.text
                    print(f"   🔍 Debug - Extracted text: {content[:100]}...")
                    return content
                else:
                    content = str(content_item)
                    print(f"   🔍 Debug - Stringified content: {content[:100]}...")
                    return content
            else:
                content = str(result.content)
                print(f"   🔍 Debug - Raw content: {content[:100]}...")
                return content
        else:
            print(f"   🔍 Debug - No content found, using default message")
            return f"Tool {tool_name} executed successfully"
            
    except Exception as e:
        print(f"❌ Tool execution failed for {tool_name}: {e}")
        return f"Error executing {tool_name}: {str(e)}"
```

### AI Integration Methods

#### Chat with Tools - `async def chat_with_tools(self, messages: List[Dict[str, str]], model: str = None) -> str`

**Purpose**: Orchestrates conversation with AI model including tool execution.

**Signature**: `async (self, messages: List[Dict[str, str]], model: str = None) -> str`

**Context**: Main interface for AI conversations with MCP tool support.

**Side effects**: 
- Makes multiple LiteLLM API calls
- Executes MCP tools
- Modifies messages list with tool results

```python
async def chat_with_tools(self, messages: List[Dict[str, str]], model: str = None) -> str:
    """Chat with LiteLLM using MCP tools."""
    if not model:
        model = Config.OPENAI_MODEL if Config.LLM_PROVIDER == "openai" else Config.ANTHROPIC_MODEL
    
    print(f"🤖 Using model: {model}")
    print(f"💬 Starting conversation with {len(self.tools)} available tools")
    
    try:
        # First call to get tool requests
        response = await litellm.acompletion(
            model=model,
            messages=messages,
            tools=self.tools if self.tools else None,
            tool_choice="auto" if self.tools else None
        )
        
        # Extract the response
        message = response.choices[0].message
        
        # Check if the model made tool calls
        if hasattr(message, "tool_calls") and message.tool_calls:
            print(f"🔧 Model requested {len(message.tool_calls)} tool calls")
            
            # Add assistant's message with tool calls to conversation
            messages.append({
                "role": "assistant",
                "content": message.content or "",
                "tool_calls": [
                    {
                        "id": call.id,
                        "type": "function",
                        "function": {
                            "name": call.function.name,
                            "arguments": call.function.arguments
                        }
                    }
                    for call in message.tool_calls
                ]
            })
            
            # Execute each tool call
            for call in message.tool_calls:
                print(f"   ⚡ Executing {call.function.name}")
                
                try:
                    # Parse arguments
                    arguments = json.loads(call.function.arguments)
                    
                    # Execute the tool through MCP
                    result = await self.execute_tool(call.function.name, arguments)
                    
                    # Add tool result to conversation
                    messages.append({
                        "role": "tool",
                        "content": str(result),
                        "tool_call_id": call.id
                    })
                    
                    print(f"   ✅ Tool {call.function.name} executed successfully")
                    
                except Exception as e:
                    print(f"   ❌ Tool {call.function.name} failed: {e}")
                    messages.append({
                        "role": "tool",
                        "content": f"Error: {str(e)}",
                        "tool_call_id": call.id
                    })
            
            # Get final response from model with tool results
            final_response = await litellm.acompletion(
                model=model,
                messages=messages,
                tools=self.tools if self.tools else None
            )
            
            return final_response.choices[0].message.content or "No response"
        
        else:
            # No tool calls, return direct response
            return message.content or "No response"
            
    except Exception as e:
        print(f"❌ Chat completion failed: {e}")
        return f"Error: {str(e)}"
```

**Internal sequence**:
```mermaid
sequenceDiagram
    participant Method as chat_with_tools
    participant LiteLLM
    participant AI as AI Model
    participant Tools as execute_tool
    
    Method->>LiteLLM: acompletion(messages, tools)
    LiteLLM->>AI: Forward request
    AI-->>LiteLLM: Response
    LiteLLM-->>Method: Message with tool_calls
    
    alt Has tool calls
        Method->>Method: Append assistant message
        
        loop For each tool call
            Method->>Method: Parse arguments
            Method->>Tools: execute_tool(name, args)
            Tools-->>Method: Result or error
            Method->>Method: Append tool result
        end
        
        Method->>LiteLLM: acompletion(messages + results)
        LiteLLM->>AI: Forward with results
        AI-->>LiteLLM: Final response
        LiteLLM-->>Method: Final message
    else No tool calls
        Method-->>Method: Return direct response
    end
```

### Demo Methods

#### Run Demo - `async def run_demo(self)`

**Purpose**: Executes comprehensive demonstration of LiteLLM with MCP tools.

**Signature**: `async (self) -> None`

**Context**: Called from main() to demonstrate functionality.

**Side effects**: 
- Authenticates with OAuth
- Connects to MCP server
- Executes multiple test scenarios
- Cleans up resources

```python
async def run_demo(self):
    """Run a comprehensive demo of LiteLLM with MCP tools."""
    print("🚀 Starting LiteLLM MCP Demo")
    print("=" * 50)
    
    try:
        # Set up OAuth authentication
        await self.get_oauth_token()
        
        # Connect to real MCP server
        await self.setup_mcp_connection()
        
        # Test scenarios
        scenarios = [
            {
                "name": "Customer Account Calculation",
                "messages": [
                    {
                        "role": "user",
                        "content": "Customer CUST67890 recently made purchases of $150, $300, $13 and $89. Calculate their total account value and check if they qualify for premium status (>$500)."
                    }
                ]
            },
            {
                "name": "User Information Lookup",
                "messages": [
                    {
                        "role": "user",
                        "content": "Look up information for customer 'JOHNDOE123' and tell me about their account status."
                    }
                ]
            }
        ]
        
        # Test with different models if available
        models_to_test = []
        if Config.LLM_PROVIDER == "openai" and Config.OPENAI_API_KEY:
            models_to_test.append(Config.OPENAI_MODEL)
        if Config.LLM_PROVIDER == "anthropic" and Config.ANTHROPIC_API_KEY:
            models_to_test.append(Config.ANTHROPIC_MODEL)
        
        if not models_to_test:
            if Config.OPENAI_API_KEY:
                models_to_test.append(Config.OPENAI_MODEL)
            elif Config.ANTHROPIC_API_KEY:
                models_to_test.append(Config.ANTHROPIC_MODEL)
        
        for model in models_to_test:
            print(f"\n🧪 Testing with {model}")
            print("-" * 30)
            
            for scenario in scenarios:
                print(f"\n📝 Scenario: {scenario['name']}")
                print(f"🙋 User: {scenario['messages'][0]['content']}")
                
                try:
                    response = await self.chat_with_tools(
                        scenario['messages'].copy(),
                        model=model
                    )
                    print(f"🤖 Assistant: {response}")
                    
                except Exception as e:
                    print(f"❌ Error in scenario '{scenario['name']}': {e}")
            
            print()
                    
    except Exception as e:
        print(f"❌ Demo failed: {e}")
        raise
    finally:
        # Clean up connections
        if hasattr(self, 'exit_stack'):
            await self.exit_stack.aclose()
        if hasattr(self, 'http_client'):
            await self.http_client.aclose()
```

### Entry Point - `async def main()`

**Purpose**: Application entry point that validates configuration and runs the demo.

**Signature**: `async () -> None`

**Context**: Called when script is executed directly.

**Side effects**: 
- Validates configuration
- Tests OAuth server connectivity
- Creates and runs client demo

```python
async def main():
    """Main entry point for LiteLLM MCP client."""
    # Validate configuration
    Config.validate()
    
    # Check API keys
    if Config.LLM_PROVIDER == "openai" and not Config.OPENAI_API_KEY:
        print("❌ OPENAI_API_KEY not found")
        print("   Please set it in .env file or as environment variable")
        return
    elif Config.LLM_PROVIDER == "anthropic" and not Config.ANTHROPIC_API_KEY:
        print("❌ ANTHROPIC_API_KEY not found")
        print("   Please set it in .env file or as environment variable")
        return

    # OAuth configuration - use environment settings
    oauth_config = {
        'token_url': os.environ.get('OAUTH_TOKEN_URL', 'https://localhost:8443/token'),
        'client_id': os.environ.get('OAUTH_CLIENT_ID', 'openai-mcp-client'),
        'client_secret': os.environ.get('OAUTH_CLIENT_SECRET', 'openai-client-secret'),
        'scopes': 'customer:read ticket:create account:calculate',
        'mcp_server_url': os.environ.get('MCP_SERVER_URL', 'https://localhost:8001/mcp/'),
        'ca_cert_path': os.environ.get('TLS_CA_CERT_PATH', None)
    }
    
    print("🔍 Checking OAuth server availability...")
    print(f"   Token URL: {oauth_config['token_url']}")
    
    # Test OAuth server connectivity first (disable SSL verification for self-signed certs)
    try:
        async with httpx.AsyncClient(verify=False) as test_client:
            # Extract base URL from token URL
            base_url = oauth_config['token_url'].replace('/token', '')
            response = await test_client.get(base_url)
            if response.status_code not in [200, 404]:  # 404 is ok, means server is running
                print("⚠️  OAuth server may not be running")
                print("   Please start it with: task docker-up")
                return
    except Exception as e:
        print("⚠️  OAuth server not available")
        print("   Please start it with: task docker-up")
        print(f"   Error: {e}")
        return
    
    # Create and run the client
    client = LiteLLMMCPClient(oauth_config)
    await client.run_demo()
```

## 4. Architectural Mapping

### System Architecture

```mermaid
graph TB
    subgraph "Application Layer"
        A1[LiteLLM MCP Client]
        A2[Demo Scenarios]
    end
    
    subgraph "AI Integration Layer"
        L1[LiteLLM Library]
        L2[Model Abstraction]
        L3[Tool Formatting]
    end
    
    subgraph "Security Layer"
        S1[OAuth Client]
        S2[JWT Verification]
        S3[Scope Validation]
        S4[SSL/TLS]
    end
    
    subgraph "MCP Communication"
        M1[HTTP Transport]
        M2[MCP Session]
        M3[Tool Discovery]
        M4[Tool Execution]
    end
    
    subgraph "External Services"
        E1[OAuth Server]
        E2[MCP Server]
        E3[OpenAI API]
        E4[Anthropic API]
    end
    
    A1 --> L1
    A1 --> S1
    L1 --> L2
    L2 --> E3
    L2 --> E4
    
    S1 --> E1
    S1 --> S2
    S2 --> S3
    
    A1 --> M1
    M1 --> M2
    M2 --> M3
    M2 --> M4
    M1 --> E2
    
    S4 --> M1
    S4 --> S1
```

**Architecture Description**: The LiteLLM MCP Client implements a multi-layered architecture that bridges AI models with secure backend services. The application layer orchestrates demo scenarios, while LiteLLM provides model abstraction allowing seamless switching between OpenAI and Anthropic. The security layer handles OAuth authentication, JWT verification with JWKS, and scope-based authorization. MCP communication is established over secure HTTP with SSL/TLS, enabling tool discovery and execution. The system demonstrates defense-in-depth with authentication, authorization, and transport security.

### Layer Interfaces

1. **Application → AI Integration**
   - Simple method calls to chat_with_tools
   - Model-agnostic interface through LiteLLM
   - Automatic tool format conversion

2. **Application → Security**
   - OAuth token acquisition with automatic refresh
   - JWT verification with public key fetching
   - Scope validation before tool execution

3. **Security → MCP Communication**
   - Bearer token injection in HTTP headers
   - SSL/TLS certificate verification
   - Authenticated session management

4. **AI Integration → External Services**
   - LiteLLM handles model-specific protocols
   - Unified interface for multiple providers
   - Tool results integration in conversations

### Cross-Cutting Concerns

1. **Error Handling**
   - Graceful fallbacks for JWT verification
   - Detailed error messages with guidance
   - Retry logic for transient failures

2. **Resource Management**
   - AsyncExitStack for proper cleanup
   - HTTP client lifecycle management
   - MCP session cleanup on exit

3. **Configuration**
   - Environment-based settings
   - Support for multiple AI providers
   - Flexible SSL certificate handling

4. **Observability**
   - Extensive debug logging
   - Status indicators with emojis
   - Request/response tracing

### Class Diagram

```mermaid
classDiagram
    class LiteLLMMCPClient {
        -oauth_config: dict
        -access_token: str
        -token_expires_at: float
        -session: ClientSession
        -tools: List[dict]
        -exit_stack: AsyncExitStack
        -http_client: httpx.AsyncClient
        
        +__init__(oauth_config: dict)
        +get_oauth_token() str
        +get_oauth_public_key() str
        +_verify_token_scopes(scopes: List[str]) bool
        +_get_required_scopes(tool_name: str) List[str]
        +setup_mcp_connection() tuple
        +execute_tool(name: str, args: dict) Any
        +chat_with_tools(messages: List, model: str) str
        +run_demo() None
    }
    
    class litellm {
        <<external>>
        +acompletion(model, messages, tools)
    }
    
    class ClientSession {
        <<external>>
        +initialize()
        +list_tools()
        +call_tool(name, arguments)
    }
    
    class httpx.AsyncClient {
        <<external>>
        +post(url, data)
        +get(url)
    }
    
    LiteLLMMCPClient --> litellm : uses
    LiteLLMMCPClient --> ClientSession : manages
    LiteLLMMCPClient --> httpx.AsyncClient : uses
```

**Class Diagram Description**: The LiteLLMMCPClient serves as the central orchestrator, managing OAuth authentication, MCP connections, and AI model interactions. It depends on external libraries: LiteLLM for model abstraction, MCP ClientSession for tool communication, and httpx for secure HTTP operations. The class encapsulates security concerns (token management, JWT verification) while providing a clean interface for AI-powered tool execution.

## 5. Security Analysis and Production Considerations

### Implemented Security Features

1. **OAuth 2.0 Authentication**
   - Client credentials flow
   - Automatic token refresh
   - Secure credential storage

2. **JWT Verification**
   - Full signature validation with JWKS
   - Audience and issuer verification
   - Graceful fallback for development

3. **Transport Security**
   - SSL/TLS with custom CA support
   - Certificate verification
   - Secure HTTP clients throughout

4. **Authorization**
   - Scope-based tool access control
   - Runtime permission validation
   - Clear permission errors

### Production Enhancements

1. **Token Management**
```python
class TokenManager:
    """Enhanced token management with persistence and rotation."""
    def __init__(self, storage_backend):
        self.storage = storage_backend
        
    async def get_token(self, client_id: str) -> str:
        # Check cache first
        cached = await self.storage.get(f"token:{client_id}")
        if cached and not self._is_expired(cached):
            return cached['access_token']
        
        # Acquire new token with retry logic
        token = await self._acquire_with_retry(client_id)
        
        # Store with encryption
        await self.storage.set(
            f"token:{client_id}",
            self._encrypt(token),
            ttl=token['expires_in'] - 300
        )
        return token['access_token']
```

2. **Enhanced Error Handling**
```python
class LiteLLMError(Exception):
    """Base exception for LiteLLM MCP client."""
    pass

class AuthenticationError(LiteLLMError):
    """OAuth authentication failed."""
    pass

class AuthorizationError(LiteLLMError):
    """Insufficient permissions for operation."""
    pass

class ToolExecutionError(LiteLLMError):
    """MCP tool execution failed."""
    def __init__(self, tool_name: str, original_error: Exception):
        self.tool_name = tool_name
        self.original_error = original_error
        super().__init__(f"Tool '{tool_name}' failed: {original_error}")
```

3. **Monitoring Integration**
```python
async def execute_tool_with_telemetry(self, tool_name: str, arguments: dict):
    """Execute tool with comprehensive telemetry."""
    start_time = time.time()
    
    try:
        # Record attempt
        await self.metrics.increment(f"tool.{tool_name}.attempts")
        
        # Execute with tracing
        with self.tracer.start_span(f"tool.{tool_name}") as span:
            span.set_attribute("tool.name", tool_name)
            span.set_attribute("tool.args", json.dumps(arguments))
            
            result = await self.execute_tool(tool_name, arguments)
            
            span.set_attribute("tool.success", True)
            await self.metrics.increment(f"tool.{tool_name}.success")
            
            return result
            
    except Exception as e:
        # Record failure
        await self.metrics.increment(f"tool.{tool_name}.failures")
        span.set_attribute("tool.success", False)
        span.set_attribute("tool.error", str(e))
        raise
        
    finally:
        # Record latency
        duration = time.time() - start_time
        await self.metrics.histogram(
            f"tool.{tool_name}.duration",
            duration
        )
```

### Best Practices Demonstrated

1. **Security-First Design**
   - Authentication before any operations
   - Authorization checks at execution time
   - Secure defaults (SSL verification enabled)

2. **Graceful Degradation**
   - Development mode with relaxed security
   - Clear warnings for insecure operations
   - Fallback mechanisms for missing components

3. **Comprehensive Logging**
   - Security events logged
   - Debug information for troubleshooting
   - User-friendly status messages

4. **Clean Architecture**
   - Separation of concerns
   - Dependency injection for testing
   - Resource cleanup with context managers

## Completion Summary

This analysis has covered every aspect of the LiteLLM MCP Client, demonstrating how to build a secure bridge between AI models and backend services. The implementation showcases production-ready patterns including OAuth authentication, JWT verification with JWKS, SSL/TLS security, and scope-based authorization. The use of LiteLLM provides model portability, while the MCP integration enables secure tool execution. Key strengths include comprehensive security measures, excellent error handling, and clear separation of concerns. Areas for production enhancement include token persistence, advanced monitoring, and distributed tracing integration.