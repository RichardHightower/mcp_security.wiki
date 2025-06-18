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

### 🧱 Class Diagram

```mermaid
classDiagram
    class SecureLangChainMCPClient {
        -openai_api_key: str
        -oauth_config: dict
        -access_token: str
        -token_expires_at: float
        -sessions: List[ClientSession]
        -available_tools: List[dict]
        -agent: Agent
        -http_client: AsyncClient
        
        +__init__(openai_api_key, oauth_config)
        +get_oauth_token() str
        +get_oauth_public_key() str
        +connect_to_secure_mcp_server()
        +setup_langchain_agent() Agent
        +call_mcp_tool(tool_name, tool_input) Any
        +process_scenarios(scenarios) List[dict]
        -_get_required_scopes(tool_name) List[str]
        -_verify_token_scopes(required_scopes) bool
    }
    
    class SecureMCPTool {
        +name: str
        +description: str
        -mcp_tool: dict
        -client: SecureLangChainMCPClient
        
        +_arun(**kwargs) str
        +_run(**kwargs) str
    }
    
    class ClientSession {
        <<MCP>>
        +initialize()
        +list_tools()
        +call_tool(name, arguments)
    }
    
    class Agent {
        <<LangChain>>
        +ainvoke(messages)
    }
    
    SecureLangChainMCPClient --> SecureMCPTool : creates
    SecureLangChainMCPClient --> ClientSession : manages
    SecureLangChainMCPClient --> Agent : creates
    SecureMCPTool --> SecureLangChainMCPClient : uses
```

### 📊 OAuth Token Flow

```mermaid
flowchart TD
    Start([Client Needs Token]) --> Check{Token Valid?}
    Check -->|Yes| Return[Return Cached Token]
    Check -->|No| Request[Request New Token]
    
    Request --> Post[POST /token with credentials]
    Post --> Validate{Response OK?}
    
    Validate -->|Yes| Store[Store Token & Expiry]
    Validate -->|No| Error[Raise Exception]
    
    Store --> Return
    Return --> End([Token Ready])
    Error --> End2([Authentication Failed])
```

### 🕒 Tool Execution Sequence

```mermaid
sequenceDiagram
    participant Agent as LangChain Agent
    participant Tool as SecureMCPTool
    participant Client as SecureLangChainMCPClient
    participant MCP as MCP Session
    
    Agent->>Tool: _arun(tool_input)
    Tool->>Client: call_mcp_tool(name, input)
    
    Client->>Client: _get_required_scopes(tool_name)
    Client->>Client: _verify_token_scopes(scopes)
    
    alt Token has required scopes
        Client->>MCP: call_tool(name, arguments)
        MCP-->>Client: Tool result
        Client-->>Tool: Extracted content
        Tool-->>Agent: Success message
    else Insufficient permissions
        Client-->>Tool: PermissionError
        Tool-->>Agent: Error message
    end
```

### 🧠 System Components Mind Map

```mermaid
mindmap
  root((Secure MCP Integration))
    Authentication
      OAuth 2.0
        Client Credentials
        Token Management
        Scope Validation
      JWT Verification
        Signature Check
        Public Key Fetch
        Claims Validation
    
    Security
      TLS/SSL
        Custom CA Support
        Certificate Verification
      Authorization
        Scope-based Access
        Tool Permissions
    
    Integration
      LangChain
        ReAct Agent
        Tool Wrapper
        Async Execution
      MCP Protocol
        Tool Discovery
        Session Management
        HTTP Transport
    
    Error Handling
      Token Expiry
        Auto Refresh
      Rate Limiting
        Retry Logic
      Connection Failures
        Graceful Degradation
```

### 👤 User Journey Diagram

```mermaid
journey
    title Using Secure MCP Client
    
    section Setup
      Load Environment: 5: User
      Initialize Client: 5: System
      Check OAuth Server: 3: System
    
    section Authentication
      Request Token: 5: System
      Verify Credentials: 5: OAuth
      Receive Token: 5: System
    
    section Connection
      Connect to MCP: 4: System
      Discover Tools: 5: MCP
      Setup Agent: 5: System
    
    section Usage
      Submit Scenario: 5: User
      Process with Agent: 4: Agent
      Execute Tools: 3: MCP
      Return Results: 5: System
```

### 🎭 Use Case Diagram

```mermaid
graph TD
    subgraph Actors
        Dev[Developer]
        Agent[LangChain Agent]
        OAuth[OAuth Server]
        MCP[MCP Server]
    end
    
    subgraph Use Cases
        UC1[Initialize Client]
        UC2[Authenticate]
        UC3[Connect to MCP]
        UC4[Discover Tools]
        UC5[Execute Scenario]
        UC6[Verify Permissions]
        UC7[Call Tool]
    end
    
    Dev --> UC1
    Dev --> UC5
    
    UC1 --> UC2
    UC2 --> OAuth
    
    UC1 --> UC3
    UC3 --> MCP
    UC3 --> UC4
    
    UC5 --> Agent
    Agent --> UC7
    UC7 --> UC6
    UC6 --> OAuth
    UC7 --> MCP
```

### 🗃️ Data Schema Diagram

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
    
    Access_Token {
        string token_value
        float expires_at
        string[] scopes
    }
    
    MCP_Tool {
        string name
        string description
        object input_schema
        object session_ref
    }
    
    Tool_Result {
        string tool_name
        object content
        string status
    }
    
    Scenario {
        string description
        string response
        string status
    }
    
    OAuth_Config ||--|| Access_Token : generates
    Access_Token ||--o{ MCP_Tool : authorizes
    MCP_Tool ||--o{ Tool_Result : produces
    Scenario ||--o{ Tool_Result : uses
```

## 6. Directory Structure

```
project-root/
├── src/
│   ├── secure_clients/
│   │   └── langchain_client.py    # Main implementation file
│   └── config.py                   # Configuration module (imported)
├── .env                            # Environment variables
└── README.md                       # Project documentation
```

### Directory Descriptions:
- **src/**: Source code directory containing all Python implementation
- **src/secure_clients/**: Contains secure client implementations for MCP integration
  - `langchain_client.py`: The main secure client that handles OAuth authentication, MCP connection, and LangChain integration
- **src/config.py**: Configuration module that defines model settings and other constants
- **.env**: Environment configuration file containing:
  - OAuth server credentials and URLs
  - OpenAI API key
  - MCP server URL
  - TLS certificate paths

## 7. Code Review and Improvements

### Strengths
1. **Comprehensive Security**: Implements OAuth 2.0, JWT verification, and TLS/SSL properly
2. **Error Handling**: Strong coverage of error cases including token expiry and rate limiting
3. **Async Design**: Proper use of async/await for non-blocking operations
4. **Documentation**: Well-commented code with clear usage examples

### Areas for Improvement

#### 1. **Configuration Management**
**Issue**: Configuration is partially hardcoded in the main() function.

**Suggestion**:
```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class SecurityConfig:
    token_url: str
    client_id: str
    client_secret: str
    scopes: str
    mcp_server_url: str
    ca_cert_path: Optional[str] = None
    
    @classmethod
    def from_env(cls) -> 'SecurityConfig':
        return cls(
            token_url=os.environ.get('OAUTH_TOKEN_URL', 'http://localhost:8080/token'),
            client_id=os.environ.get('OAUTH_CLIENT_ID', 'mcp-secure-client'),
            client_secret=os.environ.get('OAUTH_CLIENT_SECRET', 'secure-client-secret'),
            scopes=os.environ.get('OAUTH_SCOPES', 'customer:read ticket:create account:calculate'),
            mcp_server_url=os.environ.get('MCP_SERVER_URL', 'http://localhost:8000/mcp'),
            ca_cert_path=os.environ.get('TLS_CA_CERT_PATH')
        )
```

#### 2. **Token Management**
**Issue**: Token refresh logic could be more robust.

**Suggestion**:
```python
import threading

class TokenManager:
    def __init__(self, oauth_config: SecurityConfig, http_client: httpx.AsyncClient):
        self.oauth_config = oauth_config
        self.http_client = http_client
        self._token = None
        self._expires_at = 0
        self._lock = threading.Lock()
    
    async def get_token(self) -> str:
        with self._lock:
            if self._is_token_valid():
                return self._token
        
        # Refresh token outside lock to avoid blocking
        new_token = await self._fetch_new_token()
        
        with self._lock:
            # Check again in case another thread refreshed
            if not self._is_token_valid():
                self._token = new_token['access_token']
                self._expires_at = time.time() + new_token.get('expires_in', 3600) - 60
        
        return self._token
    
    def _is_token_valid(self) -> bool:
        return self._token and time.time() < self._expires_at
```

#### 3. **Resource Cleanup**
**Issue**: Resources might not undergo proper cleanup on exceptions.

**Suggestion**:
```python
async def __aenter__(self):
    """Support async context manager."""
    await self.connect_to_secure_mcp_server()
    await self.setup_langchain_agent()
    return self

async def __aexit__(self, exc_type, exc_val, exc_tb):
    """Clean up resources."""
    await self.exit_stack.aclose()
    await self.http_client.aclose()
```

#### 4. **Logging**
**Issue**: Uses print statements instead of proper logging.

**Suggestion**:
```python
import logging

logger = logging.getLogger(__name__)

# Replace prints with:
logger.info("🔌 Connecting to secure MCP server...")
logger.error(f"❌ Connection failed: {e}")
logger.debug(f"JWT payload: {payload}")
```

#### 5. **Type Hints**
**Issue**: Some methods lack complete type hints.

**Suggestion**:
```python
from typing import Dict, List, Optional, Any

async def call_mcp_tool(
    self, 
    tool_name: str, 
    tool_input: Dict[str, Any]
) -> Any:
    """Call MCP tool with security validation."""
    # ... implementation
```

#### 6. **Error Recovery**
**Issue**: Recursive retry could lead to stack overflow.

**Suggestion**:
```python
async def process_scenarios_with_retry(
    self, 
    scenarios: List[str], 
    max_retries: int = 3
) -> List[Dict[str, Any]]:
    """Process scenarios with exponential backoff retry."""
    for attempt in range(max_retries):
        try:
            return await self.process_scenarios(scenarios)
        except httpx.HTTPStatusError as e:
            if e.response.status_code == 401 and attempt < max_retries - 1:
                self.access_token = None
                await asyncio.sleep(2 ** attempt)  # Exponential backoff
            else:
                raise
```

### Summary of Key Improvements
1. **Enhanced Configuration**: Use dataclasses for type-safe configuration
2. **Thread-Safe Token Management**: Implement proper locking for token refresh
3. **Resource Management**: Add context manager support for cleanup
4. **Proper Logging**: Replace prints with structured logging
5. **Complete Type Hints**: Add type annotations throughout
6. **Robust Retry Logic**: Implement exponential backoff instead of recursion

## 8. Code Analysis

### Top-level Overview

The main entry point is the `main()` async function, which:
1. Loads configuration from environment variables
2. Creates a `SecureLangChainMCPClient` instance
3. Connects to the MCP server with OAuth authentication
4. Sets up a LangChain agent with discovered MCP tools
5. Processes example scenarios through the agent
6. Handles cleanup on exit

### Global Sequence Diagram

```mermaid
sequenceDiagram
    participant M as main()
    participant C as SecureLangChainMCPClient
    participant OA as OAuth Server
    participant MCP as MCP Server
    participant LA as LangChain Agent
    participant OAI as OpenAI API
    
    M->>M: Load environment config
    M->>C: Create client instance
    M->>OA: Check if OAuth server running
    M->>C: connect_to_secure_mcp_server()
    C->>OA: get_oauth_token()
    OA-->>C: Access token
    C->>MCP: Create HTTP transport
    C->>MCP: ClientSession.initialize()
    C->>MCP: list_tools()
    MCP-->>C: Tool definitions
    M->>C: setup_langchain_agent()
    C->>LA: Create ReAct agent
    M->>C: process_scenarios()
    loop For each scenario
        C->>LA: agent.ainvoke()
        LA->>OAI: LLM reasoning
        LA->>C: Tool execution request
        C->>MCP: call_tool()
        MCP-->>C: Tool result
        C-->>LA: Formatted result
        LA-->>C: Final response
    end
    M->>C: Cleanup resources
```

This diagram illustrates the complete flow from initialization through scenario processing. The client orchestrates communication between the OAuth server for authentication, the MCP server for tool access, and the LangChain agent for intelligent processing.

### Function-by-Function Analysis

#### 1. `__init__(self, openai_api_key: str, oauth_config: dict)`

**Purpose**: Initialize the secure MCP client with authentication configuration.

**Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| openai_api_key | str | API key for OpenAI service |
| oauth_config | dict | OAuth configuration including URLs and credentials |

**Context**: Called once at application startup to create the client instance.

**Side Effects**: 
- Creates an httpx AsyncClient with SSL configuration
- Initializes instance variables for token management

**Code with Explanations**:
```python
def __init__(self, openai_api_key: str, oauth_config: dict):
    # Store API keys and configuration
    self.openai_api_key = openai_api_key
    self.oauth_config = oauth_config
    
    # Token management state
    self.access_token = None
    self.token_expires_at = 0
    
    # MCP session management
    self.sessions = []
    self.exit_stack = AsyncExitStack()
    self.available_tools = []
    self.tool_to_session = {}
    self.agent = None

    # Configure SSL certificate handling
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
    participant HTTPX as httpx.AsyncClient
    
    Init->>Init: Store config parameters
    Init->>Env: Check SSL_CERT_FILE
    Env-->>Init: Certificate path
    Init->>HTTPX: Create with SSL config
    HTTPX-->>Init: Client instance
```

The initialization establishes the foundation for secure communication by configuring SSL certificates and creating an HTTP client for all network operations.

#### 2. `async def get_oauth_token(self) -> str`

**Purpose**: Obtain or refresh OAuth access token using client credentials flow.

**Parameters**: None

**Returns**: 
| Type | Description |
|------|-------------|
| str | Valid OAuth access token |

**Context**: Called before any authenticated operation to ensure valid token.

**Side Effects**:
- Makes HTTP POST to OAuth server
- Updates instance token and expiry time
- May raise exception on authentication failure

**Code with Explanations**:
```python
async def get_oauth_token(self) -> str:
    current_time = time.time()

    # Check if cached token remains valid (with 60s buffer)
    if self.access_token and current_time < self.token_expires_at - 60:
        return self.access_token

    # Request new token from OAuth server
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

    # Parse and cache token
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
        Cache-->>Method: Return cached token
    else Token expired/missing
        Method->>OAuth: POST /token
        OAuth-->>Method: New token + expiry
        Method->>Cache: Update cache
        Method-->>Method: Return new token
    end
```

This method implements intelligent token caching to minimize authentication overhead while ensuring tokens undergo refresh before expiry.

#### 3. `async def connect_to_secure_mcp_server(self)`

**Purpose**: Establish authenticated connection to MCP server and discover available tools.

**Parameters**: None

**Context**: Called after client initialization to set up MCP communication.

**Side Effects**:
- Obtains fresh OAuth token
- Creates MCP client session
- Populates available_tools list
- Adds resources to exit stack for cleanup

**Code with Explanations**:
```python
async def connect_to_secure_mcp_server(self):
    # Get authentication token
    access_token = await self.get_oauth_token()

    # Factory function for creating HTTP clients with SSL config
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

    # Create HTTP transport for MCP with auth headers
    http_transport = await self.exit_stack.enter_async_context(
        streamablehttp_client(
            url=self.oauth_config['mcp_server_url'],
            headers={"Authorization": f"Bearer {access_token}"},
            httpx_client_factory=custom_httpx_client_factory
        )
    )

    # Create MCP client session
    read, write, url_getter = http_transport
    session = await self.exit_stack.enter_async_context(
        ClientSession(read, write)
    )

    await session.initialize()
    self.sessions.append(session)

    # Discover and register available tools
    response = await session.list_tools()
    for tool in response.tools:
        self.tool_to_session[tool.name] = session
        langchain_tool = {
            "name": tool.name,
            "description": tool.description,
            "input_schema": tool.inputSchema,
            "session": session
        }
        self.available_tools.append(langchain_tool)
```

**Mini Sequence Diagram**:
```mermaid
sequenceDiagram
    participant Method as connect_to_secure_mcp_server
    participant Auth as get_oauth_token
    participant MCP as MCP Transport
    participant Session as ClientSession
    
    Method->>Auth: Get access token
    Auth-->>Method: Bearer token
    Method->>Method: Create HTTP factory
    Method->>MCP: Create transport
    MCP-->>Method: Transport handles
    Method->>Session: Create session
    Method->>Session: initialize()
    Method->>Session: list_tools()
    Session-->>Method: Tool definitions
    Method->>Method: Register tools
```

This method establishes the secure pipeline from authentication through tool discovery, setting up everything necessary for MCP operations.

#### 4. `async def setup_langchain_agent(self)`

**Purpose**: Create a LangChain ReAct agent with secure MCP tools.

**Parameters**: None

**Returns**: The configured agent instance

**Context**: Called after MCP connection to prepare for scenario processing.

**Side Effects**:
- Creates LangChain tool wrappers
- Initializes ChatOpenAI model
- Stores agent in instance variable

**Code with Explanations**:
```python
async def setup_langchain_agent(self):
    # Initialize OpenAI language model
    llm = ChatOpenAI(
        model=Config.OPENAI_MODEL,
        temperature=0.1,
        api_key=self.openai_api_key
    )

    # Define secure wrapper for MCP tools
    class SecureMCPTool(BaseTool):
        name: str
        description: str
        mcp_tool: Dict = Field(default_factory=dict, exclude=True)
        client: Any = Field(default=None, exclude=True)
        
        def __init__(self, mcp_tool: dict, client: 'SecureLangChainMCPClient', **kwargs):
            super().__init__(
                name=mcp_tool["name"],
                description=mcp_tool["description"],
                **kwargs
            )
            self.mcp_tool = mcp_tool
            self.client = client

        async def _arun(self, **kwargs) -> str:
            try:
                # Execute through secure client
                result = await self.client.call_mcp_tool(
                    self.mcp_tool["name"], 
                    kwargs
                )
                
                # Extract text content from result
                if hasattr(result, 'content') and result.content:
                    content = result.content[0].text if result.content else ""
                    return content
                else:
                    return f"Tool {self.mcp_tool['name']} completed successfully"
                    
            except Exception as e:
                return f"Error executing {self.mcp_tool['name']}: {str(e)}"

        def _run(self, **kwargs) -> str:
            raise NotImplementedError("Use async version")

    # Create LangChain tools from MCP tools
    langchain_tools = []
    for mcp_tool in self.available_tools:
        tool = SecureMCPTool(mcp_tool, self)
        langchain_tools.append(tool)

    # Create ReAct agent
    self.agent = create_react_agent(llm, langchain_tools)
    return self.agent
```

**Mini Sequence Diagram**:
```mermaid
sequenceDiagram
    participant Method as setup_langchain_agent
    participant LLM as ChatOpenAI
    participant Tool as SecureMCPTool
    participant Agent as create_react_agent
    
    Method->>LLM: Initialize with API key
    
    loop For each MCP tool
        Method->>Tool: Create wrapper
        Tool->>Tool: Store client reference
    end
    
    Method->>Agent: Create with LLM + tools
    Agent-->>Method: Configured agent
    Method->>Method: Store agent instance
```

This method bridges the gap between MCP tools and LangChain, creating secure wrappers that maintain authentication and authorization.

#### 5. `async def call_mcp_tool(self, tool_name: str, tool_input: dict)`

**Purpose**: Execute an MCP tool with security validation.

**Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| tool_name | str | Name of the MCP tool to execute |
| tool_input | dict | Arguments for the tool |

**Returns**: Tool execution result

**Context**: Called by SecureMCPTool wrapper during agent execution.

**Side Effects**:
- Verifies OAuth token scopes
- Makes network call to MCP server
- May raise PermissionError

**Code with Explanations**:
```python
async def call_mcp_tool(self, tool_name: str, tool_input: dict):
    # Check authorization
    required_scopes = self._get_required_scopes(tool_name)
    if not await self._verify_token_scopes(required_scopes):
        raise PermissionError(
            f"Insufficient permissions for {tool_name}"
        )
    
    # Execute tool through MCP session
    session = self.tool_to_session[tool_name]
    result = await session.call_tool(
        tool_name,
        arguments=tool_input
    )
    return result
```

**Mini Sequence Diagram**:
```mermaid
sequenceDiagram
    participant Method as call_mcp_tool
    participant Auth as _verify_token_scopes
    participant Session as MCP Session
    
    Method->>Method: Get required scopes
    Method->>Auth: Verify token has scopes
    
    alt Authorized
        Auth-->>Method: True
        Method->>Session: call_tool()
        Session-->>Method: Tool result
    else Unauthorized
        Auth-->>Method: False
        Method->>Method: Raise PermissionError
    end
```

This method enforces security at the tool execution level, ensuring only authorized operations proceed.

#### 6. `async def _verify_token_scopes(self, required_scopes: List[str]) -> bool`

**Purpose**: Verify JWT token contains required OAuth scopes with signature validation.

**Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| required_scopes | List[str] | List of OAuth scopes needed |

**Returns**:
| Type | Description |
|------|-------------|
| bool | True if token has all required scopes |

**Context**: Called before tool execution for authorization.

**Side Effects**:
- May fetch OAuth server public keys
- Logs verification status

**Code with Explanations**:
```python
async def _verify_token_scopes(self, required_scopes: List[str]) -> bool:
    if not self.access_token:
        return False

    try:
        # Get OAuth server's public key
        public_key_jwk = await self.get_oauth_public_key()
        
        if public_key_jwk:
            # Full JWT verification with signature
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
            # Development fallback without signature verification
            print("⚠️  Using unverified JWT decode (development only)")
            payload = jwt.decode(
                self.access_token,
                options={"verify_signature": False}
            )
        
        # Check if token has required scopes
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
    
    alt Production mode
        Method->>JWT: Decode with signature verify
        JWT-->>Method: Verified payload
    else Development mode
        Method->>JWT: Decode without verify
        JWT-->>Method: Unverified payload
    end
    
    Method->>Method: Check scopes in payload
    Method-->>Method: Return authorization result
```

This method implements proper JWT verification, including signature validation, making the system resistant to token tampering.

#### 7. `async def process_scenarios(self, scenarios: List[str])`

**Purpose**: Process multiple scenarios through the LangChain agent.

**Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| scenarios | List[str] | List of scenario descriptions to process |

**Returns**: List of results with responses or errors

**Context**: Main method for using the configured agent with scenarios.

**Side Effects**:
- Makes LLM API calls
- Executes MCP tools
- Handles token refresh and rate limiting

**Code with Explanations**:
```python
async def process_scenarios(self, scenarios: List[str]):
    if not self.agent:
        raise RuntimeError("Agent not initialized. Call setup_langchain_agent() first.")

    results = []
    
    for i, scenario in enumerate(scenarios, 1):
        print(f"\n📞 Scenario {i}: {scenario}")
        try:
            # Process through agent
            response = await self.agent.ainvoke(
                {"messages": [{"role": "user", "content": scenario}]}
            )

            # Extract final response
            final_message = response["messages"][-1]
            if hasattr(final_message, "content"):
                content = final_message.content
            else:
                content = str(final_message)
            
            print(f"🤖 LangChain Agent Response: {content}")
            results.append({
                "scenario": scenario, 
                "response": content, 
                "status": "success"
            })

        except httpx.HTTPStatusError as e:
            if e.response.status_code == 401:
                # Token expired - refresh and retry
                self.access_token = None
                print("🔄 Token expired, refreshing and retrying...")
                return await self.process_scenarios([scenario])
                
            elif e.response.status_code == 429:
                # Rate limited - wait and retry
                retry_after = int(e.response.headers.get('Retry-After', 60))
                print(f"⏳ Rate limited. Waiting {retry_after} seconds...")
                await asyncio.sleep(retry_after)
                return await self.process_scenarios([scenario])
                
            else:
                print(f"❌ HTTP Error: {e}")
                results.append({
                    "scenario": scenario, 
                    "error": str(e), 
                    "status": "error"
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
    participant Agent as LangChain Agent
    participant LLM as OpenAI
    participant MCP as MCP Tools
    
    loop For each scenario
        Method->>Agent: ainvoke(scenario)
        Agent->>LLM: Generate response
        LLM-->>Agent: Reasoning + tool calls
        
        opt Tool execution needed
            Agent->>Method: Execute tool
            Method->>MCP: Tool call
            MCP-->>Method: Result
            Method-->>Agent: Tool output
        end
        
        Agent-->>Method: Final response
        Method->>Method: Store result
    end
    
    alt Token expired
        Method->>Method: Clear token
        Method->>Method: Retry scenario
    else Rate limited
        Method->>Method: Wait retry_after
        Method->>Method: Retry scenario
    end
```

This method orchestrates the complete scenario processing pipeline with comprehensive error handling and automatic recovery.

### Architectural Mapping

The codebase follows a clear architectural pattern:

1. **Presentation Layer**: The `main()` function handles user interaction and output
2. **Application Layer**: `SecureLangChainMCPClient` orchestrates business logic
3. **Integration Layer**: OAuth client, MCP session, and LangChain agent adapters
4. **Infrastructure Layer**: HTTP clients, SSL/TLS handling, token management

Cross-cutting concerns receive proper attention:
- **Security**: JWT verification and scope checking at every level
- **Logging**: Consistent status messages (though proper logging would improve this)
- **Error Handling**: Comprehensive try-catch blocks with recovery strategies
- **Resource Management**: AsyncExitStack for proper cleanup

The system demonstrates strong separation of concerns with clear boundaries between authentication, tool discovery, and execution phases.