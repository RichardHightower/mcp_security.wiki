# OAuth 2.1 Authorization Server - Complete Architectural Analysis
# src/oauth_server.py

## 1. Top-level Overview

### Entry Points

The application has one primary entry point:

1. **`main()` function** - Starts the FastAPI/Uvicorn server
   - Initializes the OAuth 2.1 authorization server
   - Binds to host/port from configuration
   - Prints server information to console

### High-Level Control Flow

```
main()
  └─> uvicorn.run()
      └─> FastAPI application starts
          └─> Registers HTTP endpoints
              ├─> Authorization endpoints (/authorize)
              ├─> Token endpoints (/token)
              ├─> User info endpoint (/userinfo)
              ├─> Revocation endpoint (/revoke)
              └─> Utility endpoints (/, /health, /debug/tokens)
```

## 2. Global Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant Browser
    participant AuthServer
    participant TokenStore
    participant UserStore
    participant JWTLib

    Client->>AuthServer: GET /authorize
    AuthServer->>Browser: Return login form
    Browser->>AuthServer: POST /authorize (credentials)
    AuthServer->>UserStore: Verify credentials
    UserStore-->>AuthServer: User validated
    AuthServer->>TokenStore: Store auth code
    AuthServer->>Browser: Redirect with code
    Browser->>Client: Return auth code
    
    Client->>AuthServer: POST /token (auth code)
    AuthServer->>TokenStore: Validate auth code
    AuthServer->>JWTLib: Generate JWT
    JWTLib-->>AuthServer: JWT token
    AuthServer->>TokenStore: Store tokens
    AuthServer->>Client: Return access token
    
    Client->>AuthServer: GET /userinfo
    AuthServer->>TokenStore: Validate token
    AuthServer->>Client: Return user info
```

**Plain-English Explanation**: The OAuth server orchestrates a three-party authentication dance. First, a client application redirects users to the authorization server's login page. After users enter their credentials, the server validates them and issues a temporary authorization code. The client then exchanges this code for an access token, which it can use to make authenticated API requests. The server tracks all tokens in memory and validates them on each request.

## 3. Function-by-Function Analysis

### Global Variables and Configuration

```python
app = FastAPI(title="OAuth 2.1 Authorization Server", version="1.0.0")
security = HTTPBasic()

# In-memory storage (use proper database in production)
authorization_codes = {}
access_tokens = {}
refresh_tokens = {}
clients = {...}
users = {...}
```

**Purpose**: Initializes FastAPI application and defines in-memory storage for OAuth data.
**Context**: Module-level initialization executed at import time.
**Side effects**: Creates global state that persists across requests.

### Verify Client - `verify_client(client_id: str, client_secret: str = None) -> bool`

**Purpose**: Validates client application credentials against registered clients.
**Signature**: `(client_id: str, client_secret: Optional[str]) -> bool`
**Context**: Called by token endpoints to authenticate client applications.
**Side effects**: None - pure function.

```python
def verify_client(client_id: str, client_secret: str = None) -> bool:
    """Verify client credentials."""
    if client_id not in clients:
        return False
    
    if client_secret is not None:
        return clients[client_id]["client_secret"] == client_secret
    
    return True
```

**Internal sequence**:
```mermaid
sequenceDiagram
    participant Caller
    participant verify_client
    participant clients_dict
    
    Caller->>verify_client: client_id, client_secret
    verify_client->>clients_dict: Check if client exists
    alt Client exists
        alt Secret provided
            verify_client->>clients_dict: Compare secrets
            verify_client-->>Caller: Return match result
        else No secret
            verify_client-->>Caller: Return True
        end
    else Client not found
        verify_client-->>Caller: Return False
    end
```

### Verify PKCE - `verify_pkce(code_verifier: str, code_challenge: str, method: str = "S256") -> bool`

**Purpose**: Implements PKCE (Proof Key for Code Exchange) verification for enhanced security.
**Signature**: `(code_verifier: str, code_challenge: str, method: str = "S256") -> bool`
**Context**: Called during token exchange to prevent authorization code interception.
**Side effects**: None - pure function.

```python
def verify_pkce(code_verifier: str, code_challenge: str, method: str = "S256") -> bool:
    """Verify PKCE code challenge."""
    if method == "S256":
        # Generate code challenge from verifier
        digest = hashlib.sha256(code_verifier.encode('utf-8')).digest()
        challenge = base64.urlsafe_b64encode(digest).decode('utf-8').rstrip('=')
        return challenge == code_challenge
    elif method == "plain":
        return code_verifier == code_challenge
    else:
        return False
```

### Load Private Key - `load_private_key()`

**Purpose**: Loads RSA private key from filesystem for JWT signing.
**Signature**: `() -> RSAPrivateKey`
**Context**: Called by `generate_access_token()` to sign JWTs.
**Side effects**: File I/O - reads from `keys/private_key.pem`.

```python
def load_private_key():
    """Load RSA private key for JWT signing."""
    private_key_path = Path("keys/private_key.pem")
    
    if not private_key_path.exists():
        raise FileNotFoundError(
            "Private key not found. Run 'python src/generate_keys.py' or 'task generate-keys' first."
        )
    
    with open(private_key_path, "rb") as f:
        private_key = serialization.load_pem_private_key(
            f.read(),
            password=None
        )
    
    return private_key
```

### Generate Access Token - `generate_access_token(user_id: str, client_id: str, scopes: List[str]) -> str`

**Purpose**: Creates a signed JWT access token with user claims and scopes.
**Signature**: `(user_id: str, client_id: str, scopes: List[str]) -> str`
**Context**: Called during token issuance in authorization code and refresh flows.
**Side effects**: File I/O (loads private key), generates unique JWT ID.

```python
def generate_access_token(user_id: str, client_id: str, scopes: List[str]) -> str:
    """Generate JWT access token with RS256 algorithm."""
    now = datetime.utcnow()
    payload = {
        "sub": user_id,
        "aud": client_id,
        "iss": Config.get_oauth_issuer_url(),
        "iat": int(now.timestamp()),
        "exp": int((now + timedelta(hours=1)).timestamp()),
        "scope": " ".join(scopes),
        "jti": str(uuid.uuid4())
    }
    
    private_key = load_private_key()
    return jwt.encode(payload, private_key, algorithm="RS256")
```

### Generate Refresh Token - `generate_refresh_token() -> str`

**Purpose**: Creates a cryptographically secure refresh token.
**Signature**: `() -> str`
**Context**: Called during initial token issuance.
**Side effects**: Uses system random number generator.

```python
def generate_refresh_token() -> str:
    """Generate secure refresh token."""
    return secrets.token_urlsafe(32)
```

### Root Endpoint - `@app.get("/")`

**Purpose**: Provides OAuth server metadata and capabilities.
**Signature**: `() -> dict`
**Context**: Discovery endpoint for OAuth clients.
**Side effects**: None.

```python
@app.get("/")
async def root():
    """OAuth server info endpoint."""
    return {
        "issuer": "mcp-oauth-server",
        "authorization_endpoint": "/authorize",
        "token_endpoint": "/token",
        "supported_grant_types": ["authorization_code", "client_credentials", "refresh_token"],
        "supported_response_types": ["code"],
        "code_challenge_methods_supported": ["S256", "plain"],
        "scopes_supported": ["customer:read", "ticket:create", "account:calculate", "security:read"]
    }
```

### Authorization Endpoint (GET) - `@app.get("/authorize")`

**Purpose**: Displays login form to users for authentication.
**Signature**: Complex with query parameters - see code.
**Context**: First step in OAuth authorization code flow.
**Side effects**: None - returns HTML.

**Internal sequence**:
```mermaid
sequenceDiagram
    participant Browser
    participant authorize_GET
    participant clients_store
    
    Browser->>authorize_GET: GET with params
    authorize_GET->>clients_store: Validate client_id
    authorize_GET->>clients_store: Validate redirect_uri
    alt Valid client
        authorize_GET->>Browser: Return HTML login form
    else Invalid client
        authorize_GET->>Browser: HTTP 400 error
    end
```

### Authorization Endpoint (POST) - `@app.post("/authorize")`

**Purpose**: Processes login form submission and issues authorization codes.
**Signature**: Accepts form data - see code.
**Context**: Handles user authentication in OAuth flow.
**Side effects**: Modifies `authorization_codes` global state.

```python
@app.post("/authorize")
async def authorize_post(
    response_type: str = Form(...),
    client_id: str = Form(...),
    redirect_uri: str = Form(...),
    scope: str = Form(...),
    state: str = Form(None),
    code_challenge: str = Form(None),
    code_challenge_method: str = Form("S256"),
    username: str = Form(...),
    password: str = Form(...),
    action: str = Form(...)
):
```

**Internal sequence**:
```mermaid
sequenceDiagram
    participant Browser
    participant authorize_POST
    participant users_store
    participant auth_codes
    
    Browser->>authorize_POST: POST credentials
    alt User denies
        authorize_POST->>Browser: Redirect with error
    else User approves
        authorize_POST->>users_store: Verify credentials
        alt Valid credentials
            authorize_POST->>users_store: Check scopes
            authorize_POST->>auth_codes: Store auth code
            authorize_POST->>Browser: Redirect with code
        else Invalid
            authorize_POST->>Browser: HTTP 401 error
        end
    end
```

### Token Endpoint - `@app.post("/token")`

**Purpose**: Main token issuance endpoint supporting multiple grant types.
**Signature**: Accepts form data for various grant types.
**Context**: Central endpoint for obtaining access tokens.
**Side effects**: Delegates to specific grant handlers.

```python
@app.post("/token")
async def token_endpoint(
    grant_type: str = Form(...),
    client_id: str = Form(...),
    client_secret: str = Form(None),
    code: str = Form(None),
    redirect_uri: str = Form(None),
    code_verifier: str = Form(None),
    refresh_token: str = Form(None),
    scope: str = Form(None)
):
```

### Handle Authorization Code Grant - `handle_authorization_code_grant(...)`

**Purpose**: Exchanges authorization codes for access tokens.
**Signature**: Multiple parameters for code validation.
**Context**: Called by token endpoint for authorization_code grant.
**Side effects**: Modifies `access_tokens` and `refresh_tokens` stores.

**Key operations**:
1. Verify client credentials
2. Validate authorization code
3. Check code expiration and usage
4. Verify PKCE if present
5. Generate and store tokens

### Handle Client Credentials Grant - `handle_client_credentials_grant(...)`

**Purpose**: Issues tokens for machine-to-machine authentication.
**Signature**: `(client_id, client_secret, scope) -> dict`
**Context**: Called for service accounts without user interaction.
**Side effects**: Modifies `access_tokens` store.

### Handle Refresh Token Grant - `handle_refresh_token_grant(...)`

**Purpose**: Issues new access tokens using refresh tokens.
**Signature**: `(client_id, client_secret, refresh_token) -> dict`
**Context**: Called when access tokens expire.
**Side effects**: Revokes old tokens, creates new ones.

### User Information Endpoint - `@app.get("/userinfo")`

**Purpose**: Returns authenticated user information.
**Signature**: `(request: Request) -> dict`
**Context**: Protected endpoint requiring valid access token.
**Side effects**: Reads from `access_tokens` store.

```python
@app.get("/userinfo")
async def userinfo(request: Request):
    """OAuth 2.1 userinfo endpoint."""
    auth_header = request.headers.get("Authorization")
    
    if not auth_header or not auth_header.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Missing or invalid token")
    
    token = auth_header[7:]
    
    if token not in access_tokens:
        raise HTTPException(status_code=401, detail="Invalid token")
```

### Token Revocation Endpoint - `@app.post("/revoke")`

**Purpose**: Allows clients to revoke tokens.
**Signature**: Accepts token and client credentials.
**Context**: Security feature for token lifecycle management.
**Side effects**: Removes tokens from stores.

### Health Check Endpoint - `@app.get("/health")`

**Purpose**: Container/orchestration health monitoring.
**Signature**: `() -> dict`
**Context**: Used by Docker/Kubernetes.
**Side effects**: None.

### Debug Tokens Endpoint - `@app.get("/debug/tokens")`

**Purpose**: Development tool to inspect active tokens.
**Signature**: `() -> dict`
**Context**: Should be disabled in production.
**Side effects**: None - read-only.

### Application Entry Point - `main()`

**Purpose**: Bootstraps and starts the OAuth server.
**Signature**: `() -> None`
**Context**: Called when script runs directly.
**Side effects**: Starts HTTP server, prints to console.

```python
def main():
    """Run the OAuth 2.1 authorization server."""
    print("🔐 Starting OAuth 2.1 Authorization Server")
    print("=" * 50)
    print("🌐 Authorization URL: http://localhost:8080/authorize")
    print("🔑 Token URL: http://localhost:8080/token")
    print("ℹ️  Server Info: http://localhost:8080/")
    print("🐛 Debug Tokens: http://localhost:8080/debug/tokens")
    print("\n📋 Demo Clients:")
    for client_id in clients:
        print(f"   - {client_id}")
    print("\n👥 Demo Users:")
    for username in users:
        print(f"   - {username} / {users[username]['password']}")
    print("\n✅ OAuth server ready!")
    
    uvicorn.run(
        "oauth_server:app",
        host=Config.OAUTH_SERVER_HOST,
        port=Config.OAUTH_SERVER_PORT,
        log_level="info"
    )
```

## 4. Architectural Mapping

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        C1[MCP Secure Client]
        C2[Claude Desktop Client]
        C3[OpenAI MCP Client]
    end
    
    subgraph "OAuth Server"
        subgraph "API Layer"
            A1[Authorization Endpoints]
            A2[Token Endpoints]
            A3[User Info Endpoint]
            A4[Admin Endpoints]
        end
        
        subgraph "Business Logic"
            B1[Client Verification]
            B2[User Authentication]
            B3[Token Generation]
            B4[PKCE Validation]
            B5[Grant Handlers]
        end
        
        subgraph "Storage Layer"
            S1[Authorization Codes]
            S2[Access Tokens]
            S3[Refresh Tokens]
            S4[Client Registry]
            S5[User Store]
        end
        
        subgraph "Security Layer"
            SEC1[JWT Signing]
            SEC2[Cryptographic Functions]
            SEC3[Password Verification]
        end
    end
    
    subgraph "External Dependencies"
        E1[RSA Keys]
        E2[Configuration]
    end
    
    C1 --> A1
    C2 --> A1
    C3 --> A1
    
    A1 --> B1
    A1 --> B2
    A2 --> B5
    A3 --> S2
    
    B1 --> S4
    B2 --> S5
    B3 --> SEC1
    B4 --> SEC2
    B5 --> B3
    B5 --> S1
    B5 --> S2
    B5 --> S3
    
    SEC1 --> E1
    B1 --> E2
```

**Architecture Description**: The OAuth server follows a three-tier architecture. The API layer handles HTTP requests through FastAPI endpoints. The business logic layer implements OAuth 2.1 flows including PKCE validation and various grant types. The storage layer uses in-memory dictionaries (noted as not production-ready). A security layer handles cryptographic operations including JWT signing with RSA keys. External dependencies include configuration files and RSA key pairs.

### Layer Interfaces

1. **API → Business Logic**
   - HTTP request data transforms into function parameters
   - Business exceptions map to HTTP status codes
   - Async/await pattern throughout

2. **Business Logic → Storage**
   - Direct dictionary access (not abstracted)
   - No transaction support
   - Time-based expiration handled manually

3. **Business Logic → Security**
   - JWT library for token generation
   - Python secrets module for random tokens
   - Cryptography library for key management

### Cross-Cutting Concerns

1. **Security**
   - PKCE implementation for authorization code flow
   - JWT with RS256 algorithm
   - Time-based token expiration
   - Client authentication

2. **Error Handling**
   - FastAPI HTTPException for API errors
   - Validation through FastAPI/Pydantic
   - FileNotFoundError for missing keys

3. **Configuration**
   - External Config module imported
   - Hardcoded demo credentials (noted as development only)
   - Environment-based server configuration

4. **Monitoring/Debugging**
   - Health check endpoint for container orchestration
   - Debug endpoint showing active tokens
   - Console logging on startup

### Class Relationships

```mermaid
classDiagram
    class FastAPI {
        +app instance
        +route decorators
    }
    
    class TokenRequest {
        +grant_type: str
        +client_id: str
        +client_secret: Optional[str]
        +code: Optional[str]
        +redirect_uri: Optional[str]
        +code_verifier: Optional[str]
        +refresh_token: Optional[str]
        +scope: Optional[str]
    }
    
    class AuthorizeRequest {
        +response_type: str
        +client_id: str
        +redirect_uri: str
        +scope: str
        +state: Optional[str]
        +code_challenge: Optional[str]
        +code_challenge_method: Optional[str]
    }
    
    class Config {
        +get_oauth_issuer_url()
        +OAUTH_SERVER_HOST
        +OAUTH_SERVER_PORT
    }
    
    class InMemoryStores {
        +authorization_codes: dict
        +access_tokens: dict
        +refresh_tokens: dict
        +clients: dict
        +users: dict
    }
    
    FastAPI ..> TokenRequest : uses
    FastAPI ..> AuthorizeRequest : uses
    FastAPI ..> InMemoryStores : accesses
    FastAPI ..> Config : imports
```

**Class Diagram Description**: The application uses Pydantic models (TokenRequest, AuthorizeRequest) for request validation. The FastAPI instance serves as the main application container. Configuration is handled by an external Config class. Data persistence uses simple dictionary objects rather than formal classes, indicating this is a demonstration implementation. The relationships are primarily usage-based rather than inheritance, following a functional programming style with object-oriented elements only for data validation.

## 5. Security Considerations

The code includes several security measures appropriate for a demo:

1. **PKCE Support**: Protects against authorization code interception
2. **JWT Tokens**: Uses RS256 algorithm with proper claims
3. **Token Expiration**: Implements time-based validity
4. **Scope Validation**: Ensures users can only grant permitted scopes

However, it explicitly acknowledges production limitations:

1. **Plaintext Passwords**: Stored directly in code
2. **In-Memory Storage**: No persistence across restarts
3. **Hardcoded Secrets**: Client secrets in source code
4. **No Rate Limiting**: Vulnerable to brute force attacks
5. **No HTTPS Enforcement**: Tokens transmitted insecurely

## Completion Summary

This analysis covers every function, endpoint, and architectural component of the OAuth 2.1 authorization server. The implementation provides a functional demonstration of OAuth 2.1 flows including PKCE support, multiple grant types, and JWT token generation. While suitable for development and testing, the code clearly indicates areas requiring enhancement for production use, particularly around secret management, data persistence, and security hardening.