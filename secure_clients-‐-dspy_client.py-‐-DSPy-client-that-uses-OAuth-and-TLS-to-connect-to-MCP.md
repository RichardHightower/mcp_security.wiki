# Secure DSPy MCP Client: Project Analysis and Documentation

## 1. Project Overview

This project demonstrates secure integration between DSPy agents and Model Context Protocol (MCP) servers using OAuth 2.0 authentication. The system provides a secure client implementation that enables DSPy's ReAct agents to interact with protected MCP tools while maintaining robust security measures.

Key capabilities include:
- OAuth 2.0 authentication with automatic token management
- Secure HTTPS connections with custom TLS/SSL certificate support
- DSPy ReAct agent integration with MCP tools
- JWT token verification with signature validation
- Scope-based authorization for tool access
- Graceful error handling with automatic retry mechanisms

The solution addresses the challenge of securely connecting DSPy's declarative language model programming framework to MCP servers, ensuring that sensitive operations remain properly authenticated and encrypted throughout their lifecycle.

## 2. Requirements Identification

### Functional Requirements

1. **OAuth 2.0 Authentication**
   - Implement client credentials flow for token acquisition
   - Automatic token refresh before expiration
   - JWT signature verification using OAuth server's public keys

2. **MCP Server Integration**
   - Establish authenticated connections to MCP servers
   - Dynamic tool discovery from MCP endpoints
   - Secure tool execution with proper error handling

3. **DSPy Framework Integration**
   - Convert MCP tools to DSPy-compatible format
   - Create ReAct agents with secure tool access
   - Support both OpenAI and Anthropic language models

4. **Security Features**
   - Scope-based authorization before tool execution
   - Custom CA certificate support for enterprise environments
   - Comprehensive security validation at multiple layers

### Non-Functional Requirements

1. **Security**
   - End-to-end TLS/SSL encryption for all communications
   - JWT signature validation to prevent token tampering
   - Environment-based credential management

2. **Performance**
   - Asynchronous operations throughout the stack
   - Efficient token caching to minimize authentication overhead
   - Connection pooling for HTTP clients

3. **Reliability**
   - Automatic token refresh on expiration
   - Exponential backoff for rate-limited requests
   - Comprehensive exception handling with recovery strategies

4. **Maintainability**
   - Clear separation between authentication, tool management, and execution
   - Environment-based configuration
   - Detailed logging for debugging and monitoring

## 3. Technology Stack

### Programming Languages
- **Python 3.x**: Primary implementation language with async support

### Frameworks and Libraries
- **DSPy**: Declarative language model programming framework
- **MCP (Model Context Protocol)**: Tool integration protocol
- **httpx**: Modern async HTTP client with advanced features
- **PyJWT**: JWT token parsing and verification
- **python-dotenv**: Environment variable management

### AI/ML Components
- **OpenAI GPT**: Language model option via DSPy
- **Anthropic Claude**: Alternative language model option via DSPy

### Security Components
- **OAuth 2.0**: Industry-standard authorization protocol
- **TLS/SSL**: Transport layer security with custom CA support
- **JWT**: JSON Web Tokens for secure authentication

### Development Tools
- **asyncio**: Python's asynchronous programming framework
- **contextlib**: Resource management utilities
- **pathlib**: Cross-platform path handling

## 4. Architecture and Design

The system implements a **layered architecture** with clear boundaries:

### Key Components

1. **SecureDSPyMCPClient**: Central orchestrator managing all operations
   - OAuth token lifecycle management
   - Secure MCP server connections
   - DSPy tool wrapper creation
   - Security validation and enforcement

2. **Authentication Layer**
   - OAuth 2.0 client credentials flow implementation
   - JWT verification with public key fetching
   - Token caching and refresh logic

3. **MCP Integration Layer**
   - Secure HTTP transport creation
   - MCP session management
   - Tool discovery and registration

4. **DSPy Integration Layer**
   - Tool wrapper implementation (SecureMCPTool)
   - ReAct agent configuration
   - Multi-model support (OpenAI/Anthropic)

5. **Security Layer**
   - Scope-based authorization checks
   - TLS/SSL certificate verification
   - JWT signature validation

## 5. Mermaid Diagrams

### 🏗️ System Architecture

```mermaid
graph TB
    subgraph "DSPy Application"
        DA[DSPy ReAct Agent]
        SDMC[SecureDSPyMCPClient]
        DTW[DSPy Tool Wrappers]
    end
    
    subgraph "Security Components"
        OC[OAuth Client]
        JV[JWT Verifier]
        TLS[TLS Handler]
    end
    
    subgraph "External Services"
        OAS[OAuth Auth Server]
        MCP[MCP Server]
        LLM[LLM API]
    end
    
    DA --> SDMC
    SDMC --> DTW
    SDMC --> OC
    SDMC --> JV
    SDMC --> TLS
    
    OC --> OAS
    TLS --> MCP
    DA --> LLM
    
    OAS -.->|Access Token| OC
    OAS -.->|Public Keys| JV
    MCP -.->|Tool Definitions| DTW
```

### 🕒 Main Flow Sequence

```mermaid
sequenceDiagram
    participant Main
    participant Client as SecureDSPyMCPClient
    participant OAuth as OAuth Server
    participant MCP as MCP Server
    participant DSPy as DSPy Agent
    participant LLM as Language Model
    
    Main->>Client: Initialize(provider, api_key, config)
    Main->>Client: connect_to_secure_mcp_server()
    
    Client->>OAuth: POST /token
    OAuth-->>Client: Access token + expiry
    
    Client->>OAuth: GET /jwks
    OAuth-->>Client: Public keys for verification
    
    Client->>MCP: Connect with Bearer token
    MCP-->>Client: Connection established
    
    Client->>MCP: list_tools()
    MCP-->>Client: Tool definitions
    
    Main->>Client: setup_dspy_agent()
    Client->>DSPy: Configure LM and tools
    
    Main->>Client: process_scenarios()
    
    loop For each scenario
        Client->>DSPy: acall(request)
        DSPy->>LLM: Generate reasoning
        DSPy->>Client: Execute tool
        Client->>Client: Verify scopes
        Client->>MCP: call_tool()
        MCP-->>Client: Tool result
        Client-->>DSPy: Tool output
        DSPy-->>Client: Final response
    end
```

### 🧱 Class Structure

```mermaid
classDiagram
    class SecureDSPyMCPClient {
        -llm_provider: str
        -api_key: str
        -oauth_config: dict
        -access_token: str
        -token_expires_at: float
        -sessions: List
        -available_tools: List
        -dspy_tools: List
        -react_agent: ReAct
        -http_client: AsyncClient
        
        +__init__(llm_provider, api_key, oauth_config)
        +get_oauth_token() str
        +get_oauth_public_key() dict
        +connect_to_secure_mcp_server()
        +setup_dspy_agent()
        +process_request(request) str
        +process_scenarios(scenarios) List
        -_get_required_scopes(tool_name) List
        -_verify_token_scopes(scopes) bool
    }
    
    class SecureMCPTool {
        +name: str
        +description: str
        +input_schema: dict
        -tool: MCPTool
        -session: ClientSession
        -client: SecureDSPyMCPClient
        
        +__call__(**kwargs) str
    }
    
    class CustomerServiceSignature {
        <<DSPy Signature>>
        +request: InputField
        +response: OutputField
    }
    
    SecureDSPyMCPClient --> SecureMCPTool : creates
    SecureDSPyMCPClient --> CustomerServiceSignature : uses
    SecureMCPTool --> SecureDSPyMCPClient : references
```

### 📊 Authentication Flow

```mermaid
flowchart TD
    Start([Tool Execution Request]) --> CheckToken{Token Valid?}
    CheckToken -->|Yes| CheckScopes{Has Required Scopes?}
    CheckToken -->|No| RefreshToken[Get New Token]
    
    RefreshToken --> FetchKeys[Fetch Public Keys]
    FetchKeys --> VerifyJWT[Verify JWT Signature]
    VerifyJWT --> CheckScopes
    
    CheckScopes -->|Yes| Execute[Execute Tool]
    CheckScopes -->|No| Deny[Raise PermissionError]
    
    Execute --> Success([Return Result])
    Deny --> Error([Access Denied])
```

### 🕒 Tool Execution Sequence

```mermaid
sequenceDiagram
    participant Agent as DSPy ReAct
    participant Tool as SecureMCPTool
    participant Client as SecureDSPyMCPClient
    participant MCP as MCP Session
    
    Agent->>Tool: __call__(arguments)
    Tool->>Client: _get_required_scopes()
    Tool->>Client: _verify_token_scopes()
    
    alt Authorized
        Tool->>MCP: call_tool(name, arguments)
        
        alt Success
            MCP-->>Tool: Tool result
            Tool-->>Agent: Extracted content
        else Rate Limited
            MCP-->>Tool: 429 Error
            Tool->>Tool: Wait retry_after
            Tool->>MCP: Retry call_tool()
            MCP-->>Tool: Tool result
            Tool-->>Agent: Extracted content
        else Token Expired
            MCP-->>Tool: 401 Error
            Tool->>Client: Clear token
            Tool->>Client: get_oauth_token()
            Tool->>Tool: Retry execution
        end
    else Unauthorized
        Tool-->>Agent: PermissionError
    end
```

### 🧠 Component Mind Map

```mermaid
mindmap
  root((Secure DSPy MCP))
    Authentication
      OAuth 2.0
        Client Credentials
        Token Caching
        Auto Refresh
      JWT Handling
        Signature Verification
        Public Key Fetch
        Scope Validation
    
    Security
      TLS/SSL
        Custom CA Certs
        Secure Transport
      Authorization
        Scope Checking
        Permission Control
    
    Integration
      DSPy Framework
        ReAct Agent
        Tool Wrapping
        Multi-LLM Support
      MCP Protocol
        Tool Discovery
        Session Management
        Async Execution
    
    Error Handling
      Token Expiry
        Auto Refresh
      Rate Limiting
        Backoff Strategy
      Network Errors
        Retry Logic
```

### 👤 User Journey

```mermaid
journey
    title Developer Using Secure DSPy Client
    
    section Configuration
      Set Environment Variables: 5: Developer
      Initialize Client: 5: System
      Verify OAuth Server: 3: System
    
    section Authentication
      Request Access Token: 5: System
      Verify JWT Signature: 5: System
      Cache Token: 5: System
    
    section Tool Setup
      Connect to MCP: 4: System
      Discover Tools: 5: MCP
      Create DSPy Wrappers: 5: System
      Initialize Agent: 5: System
    
    section Execution
      Submit Request: 5: Developer
      Agent Reasoning: 4: LLM
      Execute Tools: 3: MCP
      Return Response: 5: System
```

### 🎭 Use Case Diagram

```mermaid
graph TD
    subgraph Actors
        Dev[Developer]
        DSPy[DSPy Agent]
        OAuth[OAuth Server]
        MCP[MCP Server]
        LLM[Language Model]
    end
    
    subgraph "Use Cases"
        UC1[Configure Client]
        UC2[Authenticate]
        UC3[Connect to MCP]
        UC4[Discover Tools]
        UC5[Setup Agent]
        UC6[Process Request]
        UC7[Verify Permissions]
        UC8[Execute Tool]
    end
    
    Dev --> UC1
    Dev --> UC6
    
    UC1 --> UC2
    UC2 --> OAuth
    
    UC1 --> UC3
    UC3 --> MCP
    UC3 --> UC4
    UC4 --> UC5
    
    UC6 --> DSPy
    DSPy --> LLM
    DSPy --> UC8
    UC8 --> UC7
    UC7 --> OAuth
    UC8 --> MCP
```

### 🗃️ Data Model

```mermaid
erDiagram
    OAuth_Config {
        string token_url
        string client_id
        string client_secret
        string scopes
        string mcp_server_url
        string ca_cert_path
    }
    
    JWT_Token {
        string access_token
        float expires_at
        array scopes
        string issuer
        string audience
    }
    
    MCP_Tool {
        string name
        string description
        object input_schema
        session reference
    }
    
    DSPy_Tool {
        string name
        string description
        object input_schema
        callable handler
    }
    
    Request_Result {
        string scenario
        string response
        string status
        string error
    }
    
    OAuth_Config ||--|| JWT_Token : generates
    JWT_Token ||--o{ MCP_Tool : authorizes
    MCP_Tool ||--|| DSPy_Tool : wraps
    DSPy_Tool ||--o{ Request_Result : produces
```

## 6. Directory Structure

```
project-root/
├── src/
│   ├── secure_clients/
│   │   └── dspy_client.py       # Main DSPy client implementation
│   └── config.py                # Shared configuration module
├── .env                         # Environment configuration
└── README.md                    # Project documentation
```

### Directory Descriptions:
- **src/**: Primary source code directory
- **src/secure_clients/**: Secure client implementations
  - `dspy_client.py`: DSPy integration with OAuth-protected MCP servers
- **src/config.py**: Centralized configuration for model settings
- **.env**: Environment variables including:
  - OAuth credentials and endpoints
  - API keys (OpenAI/Anthropic)
  - MCP server configuration
  - TLS certificate paths

## 7. Code Analysis

### Top-level Overview

The entry point is the `main()` async function, which orchestrates:
1. Environment configuration loading
2. LLM provider selection and API key validation
3. OAuth server connectivity verification
4. Secure MCP server connection establishment
5. DSPy agent initialization with discovered tools
6. Scenario processing through the configured agent
7. Resource cleanup on completion

### Global Sequence Diagram

```mermaid
sequenceDiagram
    participant M as main()
    participant C as SecureDSPyMCPClient
    participant OA as OAuth Server
    participant MCP as MCP Server
    participant DS as DSPy
    participant LLM as LLM API
    
    M->>M: Load environment config
    M->>M: Validate LLM provider & API key
    M->>C: Create client instance
    M->>OA: Verify OAuth server availability
    M->>C: connect_to_secure_mcp_server()
    C->>OA: get_oauth_token()
    OA-->>C: Access token
    C->>MCP: Create secure transport
    C->>MCP: Initialize session
    C->>MCP: list_tools()
    MCP-->>C: Tool definitions
    M->>C: setup_dspy_agent()
    C->>DS: Configure LM
    C->>DS: Create ReAct agent
    M->>C: process_scenarios()
    loop For each scenario
        C->>DS: acall(request)
        DS->>LLM: Generate reasoning
        DS->>C: Tool execution
        C->>MCP: Secure tool call
        MCP-->>C: Result
        C-->>DS: Tool output
        DS-->>C: Final response
    end
    M->>C: Cleanup resources
```

This diagram illustrates the complete flow from initialization through secure tool execution, demonstrating how authentication, tool discovery, and agent reasoning integrate seamlessly.

### Function-by-Function Analysis

#### 1. `__init__(self, llm_provider: str, api_key: str, oauth_config: dict)`

**Purpose**: Initialize the secure DSPy MCP client with provider configuration.

**Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| llm_provider | str | LLM provider name ('openai' or 'anthropic') |
| api_key | str | API key for the chosen LLM provider |
| oauth_config | dict | OAuth configuration including URLs and credentials |

**Context**: Called once during application startup to establish the client foundation.

**Side Effects**: 
- Creates an httpx AsyncClient with SSL configuration
- Initializes state variables for token and session management

**Code with Explanations**:
```python
def __init__(self, llm_provider: str, api_key: str, oauth_config: dict):
    # Store LLM configuration
    self.llm_provider = llm_provider
    self.api_key = api_key
    self.oauth_config = oauth_config
    
    # OAuth token management
    self.access_token = None
    self.token_expires_at = 0
    
    # MCP session tracking
    self.sessions = []
    self.exit_stack = AsyncExitStack()
    self.available_tools = []
    self.dspy_tools = []
    self.tool_to_session = {}
    self.react_agent = None

    # Configure SSL/TLS with optional custom CA
    ca_cert_path = oauth_config.get('ca_cert_path', None)
    ssl_cert_file = os.environ.get('SSL_CERT_FILE')
    if ssl_cert_file and os.path.exists(ssl_cert_file):
        ca_cert_path = ssl_cert_file
    
    # Create secure HTTP client
    self.http_client = httpx.AsyncClient(
        verify=ca_cert_path if ca_cert_path else True,
        timeout=30.0
    )
```

**Mini Sequence Diagram**:
```mermaid
sequenceDiagram
    participant Init as __init__
    participant Env as Environment
    participant HTTP as httpx.AsyncClient
    
    Init->>Init: Store provider config
    Init->>Init: Initialize token state
    Init->>Env: Check SSL_CERT_FILE
    Env-->>Init: Certificate path
    Init->>HTTP: Create with SSL config
    HTTP-->>Init: Configured client
```

The initialization establishes the secure foundation for all subsequent operations, ensuring proper SSL/TLS configuration from the start.

#### 2. `async def get_oauth_token(self) -> str`

**Purpose**: Obtain or refresh OAuth access token using client credentials.

**Parameters**: None

**Returns**: 
| Type | Description |
|------|-------------|
| str | Valid OAuth access token |

**Context**: Called before authenticated operations to ensure token validity.

**Side Effects**:
- Makes HTTP POST request to OAuth server
- Updates instance token and expiration time
- May raise exception on authentication failure

**Code with Explanations**:
```python
async def get_oauth_token(self) -> str:
    current_time = time.time()

    # Use cached token if still valid (60s buffer)
    if self.access_token and current_time < self.token_expires_at - 60:
        return self.access_token

    # Request fresh token from OAuth server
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

    # Parse response and cache token
    token_data = response.json()
    self.access_token = token_data['access_token']
    expires_in = token_data.get('expires_in', 3600)
    self.token_expires_at = current_time + expires_in

    return self.access_token
```

**Mini Sequence Diagram**:
```mermaid
sequenceDiagram
    participant Method as get_oauth_token
    participant Cache as Token Cache
    participant OAuth as OAuth Server
    
    Method->>Cache: Check token validity
    alt Token valid
        Cache-->>Method: Return cached
    else Token expired
        Method->>OAuth: POST /token
        OAuth-->>Method: New token
        Method->>Cache: Update cache
        Method-->>Method: Return token
    end
```

This method implements intelligent caching to minimize authentication overhead while maintaining security through timely token refresh.

#### 3. `async def connect_to_secure_mcp_server(self)`

**Purpose**: Establish authenticated connection to MCP server and discover tools.

**Parameters**: None

**Context**: Called after client initialization to establish MCP communication.

**Side Effects**:
- Obtains OAuth token
- Creates MCP client session
- Populates available tools list
- Registers sessions for cleanup

**Code with Explanations**:
```python
async def connect_to_secure_mcp_server(self):
    # Get fresh authentication token
    access_token = await self.get_oauth_token()

    # Custom factory for SSL-aware HTTP clients
    def custom_httpx_client_factory(headers=None, timeout=None, auth=None):
        ca_cert_path = self.oauth_config.get('ca_cert_path', None)
        ssl_cert_file = os.environ.get('SSL_CERT_FILE')
        if ssl_cert_file and os.path.exists(ssl_cert_file):
            ca_cert_path = ssl_cert_file
        
        return httpx.AsyncClient(
            headers=headers,
            timeout=timeout if timeout else httpx.Timeout(30.0),
            auth=auth,
            verify=ca_cert_path if ca_cert_path else True,
            follow_redirects=True
        )

    # Create authenticated MCP transport
    http_transport = await self.exit_stack.enter_async_context(
        streamablehttp_client(
            url=self.oauth_config['mcp_server_url'],
            headers={"Authorization": f"Bearer {access_token}"},
            httpx_client_factory=custom_httpx_client_factory
        )
    )

    # Establish MCP session
    read, write, url_getter = http_transport
    session = await self.exit_stack.enter_async_context(
        ClientSession(read, write)
    )

    await session.initialize()
    self.sessions.append(session)

    # Discover and register tools
    response = await session.list_tools()
    for tool in response.tools:
        self.tool_to_session[tool.name] = session
        self.available_tools.append(tool)
```

**Mini Sequence Diagram**:
```mermaid
sequenceDiagram
    participant Method as connect_to_secure_mcp_server
    participant Auth as get_oauth_token
    participant Transport as HTTP Transport
    participant Session as MCP Session
    
    Method->>Auth: Get token
    Auth-->>Method: Bearer token
    Method->>Method: Create client factory
    Method->>Transport: Create with auth
    Transport-->>Method: Transport handles
    Method->>Session: Create session
    Method->>Session: initialize()
    Method->>Session: list_tools()
    Session-->>Method: Tool list
    Method->>Method: Register tools
```

This method establishes the secure communication channel and discovers available MCP tools for subsequent use.

#### 4. `async def setup_dspy_agent(self)`

**Purpose**: Configure DSPy with discovered MCP tools and create ReAct agent.

**Parameters**: None

**Context**: Called after MCP connection to prepare for request processing.

**Side Effects**:
- Configures DSPy with appropriate LLM
- Creates tool wrappers
- Initializes ReAct agent

**Code with Explanations**:
```python
async def setup_dspy_agent(self):
    # Configure LLM based on provider
    if self.llm_provider == "openai":
        llm = dspy.LM(
            f"openai/{Config.OPENAI_MODEL}", 
            api_key=self.api_key
        )
    elif self.llm_provider == "anthropic":
        llm = dspy.LM(
            f"anthropic/{Config.ANTHROPIC_MODEL}", 
            api_key=self.api_key
        )
    else:
        raise ValueError(f"Unsupported LLM provider: {self.llm_provider}")

    dspy.configure(lm=llm)

    # Inner class for secure MCP tool wrapping
    class SecureMCPTool:
        def __init__(self, tool, session, client):
            self.tool = tool
            self.session = session
            self.client = client
            self.name = tool.name
            self.description = tool.description
            self.input_schema = tool.inputSchema

        async def __call__(self, **kwargs):
            # Security validation
            required_scopes = self.client._get_required_scopes(self.name)
            if not await self.client._verify_token_scopes(required_scopes):
                raise PermissionError(f"Insufficient permissions for {self.name}")
            
            try:
                # Execute tool with retry logic
                result = await self.session.call_tool(self.name, arguments=kwargs)
                
                # Handle rate limiting in response
                if hasattr(result, 'error') and 'rate_limit' in str(result.error):
                    retry_after = result.metadata.get('retry_after', 60)
                    await asyncio.sleep(retry_after)
                    result = await self.session.call_tool(self.name, arguments=kwargs)
                
                # Extract content
                if hasattr(result, 'content') and result.content:
                    return result.content[0].text if result.content else ""
                else:
                    return f"Tool {self.name} completed successfully"
                    
            except httpx.HTTPStatusError as e:
                # Handle common HTTP errors
                if e.response.status_code == 401:
                    self.client.access_token = None
                    await self.client.get_oauth_token()
                    return await self.__call__(**kwargs)
                elif e.response.status_code == 429:
                    retry_after = int(e.response.headers.get('Retry-After', 60))
                    await asyncio.sleep(retry_after)
                    return await self.__call__(**kwargs)
                else:
                    raise

    # Create DSPy-compatible tools
    self.dspy_tools = []
    for tool in self.available_tools:
        session = self.tool_to_session[tool.name]
        dspy_tool = SecureMCPTool(tool, session, self)
        self.dspy_tools.append(dspy_tool)

    # Initialize ReAct agent
    self.react_agent = dspy.ReAct(
        CustomerServiceSignature, 
        tools=self.dspy_tools,
        max_iters=5
    )
```

**Mini Sequence Diagram**:
```mermaid
sequenceDiagram
    participant Method as setup_dspy_agent
    participant DSPy as dspy
    participant Tool as SecureMCPTool
    participant Agent as ReAct
    
    Method->>DSPy: Configure LM
    
    loop For each MCP tool
        Method->>Tool: Create wrapper
        Tool->>Tool: Store references
    end
    
    Method->>Agent: Create with tools
    Agent-->>Method: Configured agent
    Method->>Method: Store agent
```

This method bridges DSPy and MCP, creating secure wrappers that maintain authentication while providing tool functionality.

#### 5. `async def _verify_token_scopes(self, required_scopes: List[str]) -> bool`

**Purpose**: Verify JWT token contains required OAuth scopes with signature validation.

**Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| required_scopes | List[str] | List of required OAuth scopes |

**Returns**:
| Type | Description |
|------|-------------|
| bool | True if token has all required scopes |

**Context**: Called before tool execution for authorization.

**Side Effects**:
- May fetch OAuth server public keys
- Logs verification results

**Code with Explanations**:
```python
async def _verify_token_scopes(self, required_scopes: List[str]) -> bool:
    if not self.access_token:
        return False

    try:
        # Fetch public key for signature verification
        public_key_jwk = await self.get_oauth_public_key()
        
        if public_key_jwk:
            # Production mode: full signature verification
            try:
                from jwt.algorithms import RSAAlgorithm
                public_key = RSAAlgorithm.from_jwk(public_key_jwk)
                
                # Verify with all security checks
                payload = jwt.decode(
                    self.access_token,
                    key=public_key,
                    algorithms=["RS256"],
                    audience=self.oauth_config.get('client_id'),
                    issuer=self.oauth_config.get('token_url', '').replace('/token', '')
                )
                
                print("✅ JWT signature verification successful")
                
            except jwt.InvalidTokenError as e:
                print(f"❌ JWT signature verification failed: {e}")
                return False
        else:
            # Development fallback
            print("⚠️  Using unverified JWT decode (development only)")
            payload = jwt.decode(
                self.access_token,
                options={"verify_signature": False}
            )
        
        # Validate scopes
        token_scopes = payload.get('scope', '').split()
        has_required_scopes = all(scope in token_scopes for scope in required_scopes)
        
        return has_required_scopes
        
    except Exception as e:
        print(f"❌ Token verification error: {e}")
        return False
```

**Mini Sequence Diagram**:
```mermaid
sequenceDiagram
    participant Method as _verify_token_scopes
    participant OAuth as get_oauth_public_key
    participant JWT as jwt.decode
    
    Method->>OAuth: Fetch public key
    OAuth-->>Method: JWK key
    
    alt Production
        Method->>JWT: Verify with signature
        JWT-->>Method: Verified payload
    else Development
        Method->>JWT: Decode only
        JWT-->>Method: Unverified payload
    end
    
    Method->>Method: Check scopes
    Method-->>Method: Return result
```

This method implements comprehensive JWT verification to ensure token integrity and proper authorization.

#### 6. `async def process_scenarios(self, scenarios: List[str])`

**Purpose**: Process multiple customer service scenarios through the DSPy agent.

**Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| scenarios | List[str] | List of scenario descriptions |

**Returns**: List of results with responses or errors

**Context**: Main interface for processing requests through the configured agent.

**Side Effects**:
- Invokes DSPy agent
- Executes MCP tools
- Handles errors gracefully

**Code with Explanations**:
```python
async def process_scenarios(self, scenarios: List[str]):
    results = []
    
    for i, scenario in enumerate(scenarios, 1):
        print(f"\n📝 Scenario {i}: {scenario}")
        try:
            # Process through DSPy agent
            response = await self.process_request(scenario)
            print(f"🤖 DSPy Agent Response: {response}")
            results.append({
                "scenario": scenario, 
                "response": response, 
                "status": "success"
            })
        except Exception as e:
            print(f"❌ Error: {e}")
            results.append({
                "scenario": scenario, 
                "error": str(e), 
                "status": "error"
            })
        print("─" * 60)

    return results
```

**Mini Sequence Diagram**:
```mermaid
sequenceDiagram
    participant Method as process_scenarios
    participant Agent as process_request
    participant DSPy as ReAct Agent
    participant Tools as MCP Tools
    
    loop For each scenario
        Method->>Agent: Process request
        Agent->>DSPy: acall()
        DSPy->>Tools: Execute as needed
        Tools-->>DSPy: Results
        DSPy-->>Agent: Response
        Agent-->>Method: Final output
        Method->>Method: Store result
    end
```

This method provides a clean interface for batch processing while maintaining detailed logging and error handling.

### Architectural Mapping

The codebase demonstrates clear architectural separation:

1. **Presentation Layer**: The `main()` function handles user interaction
2. **Application Layer**: `SecureDSPyMCPClient` orchestrates business logic
3. **Integration Layer**: OAuth client, MCP sessions, DSPy tool wrappers
4. **Infrastructure Layer**: HTTP clients, SSL/TLS, token management

Cross-cutting concerns are well-addressed:
- **Security**: Multi-layered validation (JWT, scopes, TLS)
- **Logging**: Informative status messages throughout
- **Error Handling**: Comprehensive with automatic recovery
- **Resource Management**: AsyncExitStack ensures proper cleanup

## 8. Code Review and Improvements

### Strengths

1. **Robust Security**: Implements OAuth 2.0, JWT verification, and TLS/SSL comprehensively
2. **Framework Integration**: Clean integration between DSPy and MCP protocols
3. **Error Recovery**: Excellent handling of token expiry and rate limiting
4. **Async Design**: Proper use of async/await throughout

### Areas for Improvement

#### 1. **Configuration Management**
**Issue**: Configuration is scattered between environment variables and hardcoded defaults.

**Suggestion**:
```python
from pydantic import BaseSettings, Field
from typing import Optional

class SecuritySettings(BaseSettings):
    oauth_token_url: str = Field(default="http://localhost:8080/token")
    oauth_client_id: str = Field(default="mcp-secure-client")
    oauth_client_secret: str = Field(default="secure-client-secret")
    oauth_scopes: str = Field(default="customer:read ticket:create account:calculate")
    mcp_server_url: str = Field(default="http://localhost:8000/mcp")
    tls_ca_cert_path: Optional[str] = None
    llm_provider: str = Field(default="openai")
    
    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"
```

#### 2. **Dependency Injection**
**Issue**: Tool wrapper class is defined inside method, making it hard to test.

**Suggestion**:
```python
class SecureMCPToolWrapper:
    """Standalone class for MCP tool wrapping."""
    
    def __init__(self, tool, session, client):
        self.tool = tool
        self.session = session
        self.client = client
        self.name = tool.name
        self.description = tool.description
        self.input_schema = tool.inputSchema
    
    async def __call__(self, **kwargs):
        # Implementation remains the same
        pass
```

#### 3. **Retry Logic Enhancement**
**Issue**: Retry logic is duplicated across methods.

**Suggestion**:
```python
from tenacity import retry, stop_after_attempt, wait_exponential

class RetryableHTTPError(Exception):
    """Custom exception for retryable HTTP errors."""
    def __init__(self, status_code: int, retry_after: Optional[int] = None):
        self.status_code = status_code
        self.retry_after = retry_after

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=4, max=60),
    retry=retry_if_exception_type(RetryableHTTPError)
)
async def execute_with_retry(self, func, *args, **kwargs):
    """Execute function with automatic retry on specific HTTP errors."""
    try:
        return await func(*args, **kwargs)
    except httpx.HTTPStatusError as e:
        if e.response.status_code in [401, 429]:
            retry_after = int(e.response.headers.get('Retry-After', 60))
            raise RetryableHTTPError(e.response.status_code, retry_after)
        raise
```

#### 4. **Structured Logging**
**Issue**: Uses print statements instead of proper logging.

**Suggestion**:
```python
import structlog

logger = structlog.get_logger()

# Replace prints with:
logger.info("connecting_to_mcp", server_url=self.oauth_config['mcp_server_url'])
logger.error("token_verification_failed", error=str(e))
logger.debug("jwt_payload", scopes=token_scopes)
```

#### 5. **Type Safety**
**Issue**: Some methods lack comprehensive type hints.

**Suggestion**:
```python
from typing import TypedDict, Protocol

class OAuthConfig(TypedDict):
    token_url: str
    client_id: str
    client_secret: str
    scopes: str
    mcp_server_url: str
    ca_cert_path: Optional[str]

class MCPTool(Protocol):
    name: str
    description: str
    inputSchema: dict
    
async def connect_to_secure_mcp_server(self) -> None:
    """Type hints throughout."""
    pass
```

#### 6. **Context Manager Support**
**Issue**: Manual resource cleanup could be more elegant.

**Suggestion**:
```python
async def __aenter__(self) -> 'SecureDSPyMCPClient':
    """Async context manager entry."""
    await self.connect_to_secure_mcp_server()
    await self.setup_dspy_agent()
    return self

async def __aexit__(self, exc_type, exc_val, exc_tb) -> None:
    """Async context manager exit."""
    await self.exit_stack.aclose()
    await self.http_client.aclose()

# Usage:
async with SecureDSPyMCPClient(...) as client:
    results = await client.process_scenarios(scenarios)
```

### Summary of Key Improvements

1. **Configuration**: Use Pydantic for type-safe settings management
2. **Architecture**: Extract nested classes for better testability
3. **Reliability**: Centralize retry logic with a proper retry library
4. **Observability**: Implement structured logging for production use
5. **Type Safety**: Add comprehensive type hints and protocols
6. **Resource Management**: Implement async context manager protocol

These improvements would enhance maintainability, testability, and production readiness while preserving the existing functionality and security features.