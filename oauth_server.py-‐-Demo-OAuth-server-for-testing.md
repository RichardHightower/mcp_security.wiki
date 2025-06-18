# OAuth 2.1 Authorization Server: Complete Implementation Documentation

## 1. Project Overview

This project implements a fully-featured OAuth 2.1 authorization server designed specifically for securing Model Context Protocol (MCP) services. The server demonstrates modern OAuth patterns including PKCE (Proof Key for Code Exchange) support, JWT token generation with RSA signatures, and multiple grant types suitable for different client scenarios.

*It is used for DEMO and Development purposes only*. In production, you would use a provider. 
Major cloud providers and identity platforms that support OAuth 2.1 with PKCE include:

- **AWS Cognito**: Full OAuth 2.1 support with a PKCE requirement for public clients.
- **Auth0**: Native implementation of OAuth 2.1 with enhanced security features.
- **Okta**: Complete OAuth 2.1 stack with PKCE enforcement.
- **Microsoft Azure AD**: OAuth 2.1 compliant, with PKCE support for all client types.
- **Google Cloud Identity Platform**: OAuth 2.1 implementation that mandates PKCE for mobile apps.
- **Facebook**: OAuth 2.1 support featuring an enhanced PKCE implementation for both web and mobile apps.
- **GitHub**: Full compliance with OAuth 2.1, requiring PKCE for public clients.
- **LinkedIn**: OAuth 2.1 integration with a PKCE requirement for all client types.

The key advantage of OAuth 2.1 with PKCE is its capability to secure both public clients (such as mobile apps and single-page applications) and confidential clients (like server-side applications) using the same robust security model. This uniformity simplifies the implementation process while ensuring strong security standards are maintained. In production, use anything but this example. This is just for development.

### Core Features
- **OAuth 2.1 Compliance**: Implements authorization code, client credentials, and refresh token grants
- **PKCE Support**: Enhanced security for public clients preventing authorization code interception
- **JWT Tokens**: RSA-signed JSON Web Tokens with standard claims
- **Multiple Client Support**: Pre-configured for MCP, Claude Desktop, and OpenAI clients
- **JWKS Endpoint**: Automated public key distribution for token verification
- **Development Tools**: Debug endpoints and health checks for monitoring

### Security Architecture
The server acts as the central authentication authority in the MCP ecosystem, issuing cryptographically signed tokens that MCP servers can verify independently. This enables:
- Centralized user authentication
- Distributed token verification
- Fine-grained scope-based authorization
- Token lifecycle management

## 2. Requirements Identification

### Functional Requirements

1. **OAuth 2.1 Grant Types**
   - Authorization Code with PKCE for interactive clients
   - Client Credentials for service-to-service authentication
   - Refresh Token for long-lived sessions

2. **Token Management**
   - RSA-signed JWT access tokens with standard claims
   - Secure refresh token generation
   - Token revocation capability
   - Configurable expiration times

3. **Client Management**
   - Multiple pre-configured OAuth clients
   - Client secret validation
   - Redirect URI whitelist enforcement
   - Scope restriction per client

4. **User Authentication**
   - Username/password authentication (demo implementation)
   - User-specific scope assignments
   - Login form UI for authorization flow

5. **Security Features**
   - PKCE validation (S256 and plain methods)
   - JWT signature verification
   - Token expiration enforcement
   - Scope validation

### Non-Functional Requirements

1. **Security**
   - Cryptographically secure token generation
   - RSA key pair for JWT signing
   - Time-based token validity
   - Protection against authorization code replay

2. **Interoperability**
   - Standard OAuth 2.1 endpoints
   - JWKS endpoint for public key distribution
   - Compatible with various MCP clients

3. **Development Support**
   - In-memory storage for rapid prototyping
   - Debug endpoints for token inspection
   - Clear console logging
   - Health check endpoints

4. **Performance**
   - Asynchronous request handling
   - Efficient in-memory token lookup
   - Minimal computational overhead

## 3. Technology Stack

### Core Framework
- **FastAPI**: Modern Python web framework with automatic OpenAPI documentation
- **Uvicorn**: ASGI server for production-ready deployment

### Security Libraries
- **PyJWT**: JWT token creation and validation
- **cryptography**: RSA key management and cryptographic operations
- **secrets**: Cryptographically secure random token generation

### Supporting Libraries
- **Pydantic**: Request/response validation
- **python-multipart**: Form data parsing
- **datetime/time**: Token expiration management

### Development Tools
- **pathlib**: Cross-platform file operations
- **typing**: Type hints for better IDE support
- **asyncio**: Asynchronous programming support

## 4. Architecture and Design

The OAuth server implements a **modular architecture** with clear separation between HTTP handling, business logic, and security operations:

### Architectural Layers

1. **API Layer (FastAPI)**
   - HTTP endpoint routing
   - Request/response handling
   - Form and JSON parsing
   - HTML response generation

2. **Authentication Logic**
   - User credential verification
   - Client authentication
   - Scope validation
   - Authorization code generation

3. **Token Management**
   - JWT generation with RSA signing
   - Token storage and retrieval
   - Expiration tracking
   - Revocation handling

4. **Security Layer**
   - PKCE challenge verification
   - Cryptographic operations
   - Key management
   - Random token generation

5. **Storage Layer**
   - In-memory dictionaries (development)
   - Authorization code storage
   - Access/refresh token tracking
   - Client and user registries

## 5. Detailed Implementation Analysis

### 5.1 Server Initialization

```python
app = FastAPI(title="OAuth 2.1 Authorization Server", version="1.0.0")
security = HTTPBasic()

# In-memory storage
authorization_codes = {}
access_tokens = {}
refresh_tokens = {}
```

**Design Decisions**:
- FastAPI chosen for automatic validation and documentation
- In-memory storage explicitly marked as non-production
- Global dictionaries for simplicity in demo context

### 5.2 Client Registry

```python
clients = {
    "mcp-secure-client": {
        "client_secret": "secure-client-secret-change-in-production",
        "redirect_uris": ["http://localhost:8080/callback"],
        "scopes": ["customer:read", "ticket:create", "account:calculate", "security:read"]
    },
    "claude-desktop-client": {...},
    "openai-mcp-client": {...}
}
```

**Key Features**:
- Pre-configured clients for common MCP integrations
- Per-client scope restrictions
- Redirect URI whitelist for security
- Clear indication of demo secrets

### 5.3 PKCE Implementation

```python
def verify_pkce(code_verifier: str, code_challenge: str, method: str = "S256") -> bool:
    """Verify PKCE code challenge."""
    if method == "S256":
        digest = hashlib.sha256(code_verifier.encode('utf-8')).digest()
        challenge = base64.urlsafe_b64encode(digest).decode('utf-8').rstrip('=')
        return challenge == code_challenge
    elif method == "plain":
        return code_verifier == code_challenge
```

**Security Benefits**:
- Prevents authorization code interception
- Supports both S256 (recommended) and plain methods
- Essential for public clients without client secrets

### 5.4 JWT Token Generation

```python
def generate_access_token(user_id: str, client_id: str, scopes: List[str]) -> str:
    """Generate JWT access token with RS256 algorithm."""
    now = datetime.utcnow()
    payload = {
        "sub": user_id,          # Subject (user identifier)
        "aud": client_id,        # Audience (client application)
        "iss": Config.get_oauth_issuer_url(),  # Issuer
        "iat": int(now.timestamp()),           # Issued at
        "exp": int((now + timedelta(hours=1)).timestamp()),  # Expiration
        "scope": " ".join(scopes),              # Granted scopes
        "jti": str(uuid.uuid4())                # JWT ID
    }
    
    private_key = load_private_key()
    return jwt.encode(payload, private_key, algorithm="RS256")
```

**JWT Claims**:
- Standard claims for interoperability
- Unique JWT ID prevents replay attacks
- 1-hour expiration for security
- RSA signature for distributed verification

### 5.5 Authorization Flow

The authorization endpoint implements a complete OAuth 2.1 flow:

1. **GET /authorize**: Displays login form
2. **POST /authorize**: Processes credentials and issues code
3. **POST /token**: Exchanges code for tokens

Each step includes comprehensive validation and security checks.

### 5.6 Grant Type Handlers

The server implements three grant types:

**Authorization Code Grant**:
- Interactive user authentication
- PKCE validation
- Redirect URI verification
- One-time code usage enforcement

**Client Credentials Grant**:
- Machine-to-machine authentication
- No user interaction required
- Scope limited to client permissions

**Refresh Token Grant**:
- Token renewal without re-authentication
- Old token revocation
- Maintains original scopes

## 6. Architecture Diagrams

### 🏗️ System Architecture

```mermaid
graph TB
    subgraph "OAuth Clients"
        C1[MCP Secure Client]
        C2[Claude Desktop]
        C3[OpenAI MCP Client]
    end
    
    subgraph "OAuth 2.1 Server"
        subgraph "API Endpoints"
            E1[GET /authorize]
            E2[POST /authorize]
            E3[POST /token]
            E4[GET /userinfo]
            E5[POST /revoke]
            E6[GET /jwks]
        end
        
        subgraph "Business Logic"
            B1[User Authentication]
            B2[Client Verification]
            B3[PKCE Validation]
            B4[Token Generation]
            B5[Grant Handlers]
        end
        
        subgraph "Security Layer"
            S1[RSA Key Management]
            S2[JWT Signing]
            S3[Random Token Gen]
            S4[Hash Functions]
        end
        
        subgraph "Storage"
            D1[Authorization Codes]
            D2[Access Tokens]
            D3[Refresh Tokens]
            D4[Client Registry]
            D5[User Database]
        end
    end
    
    subgraph "External"
        X1[RSA Key Files]
        X2[Configuration]
    end
    
    C1 --> E1
    C2 --> E1
    C3 --> E1
    
    E1 --> B1
    E2 --> B1
    E3 --> B2
    E3 --> B5
    E4 --> D2
    E5 --> D2
    E6 --> S1
    
    B1 --> D5
    B2 --> D4
    B3 --> S4
    B4 --> S2
    B5 --> B3
    B5 --> B4
    
    S2 --> X1
    B2 --> X2
```

### 🕒 Authorization Code Flow Sequence

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant Client as MCP Client
    participant OAuth as OAuth Server
    participant Storage
    
    Client->>Browser: Redirect to /authorize
    Browser->>OAuth: GET /authorize?params
    OAuth->>Browser: Return login form
    Browser->>User: Display login
    User->>Browser: Enter credentials
    Browser->>OAuth: POST /authorize
    OAuth->>Storage: Verify user
    OAuth->>Storage: Store auth code
    OAuth->>Browser: Redirect with code
    Browser->>Client: Return code
    
    Client->>OAuth: POST /token with code
    OAuth->>Storage: Validate code
    OAuth->>Storage: Mark code used
    OAuth->>OAuth: Generate JWT
    OAuth->>Storage: Store tokens
    OAuth->>Client: Return tokens
    
    Client->>OAuth: API request with token
    OAuth->>Storage: Validate token
    OAuth->>Client: Return protected data
```

### 📊 Token Lifecycle Flow

```mermaid
flowchart TD
    Start([Client Request]) --> Auth{Authenticated?}
    Auth -->|No| Login[Show Login Form]
    Auth -->|Yes| GenCode[Generate Auth Code]
    
    Login --> Creds[User Enters Credentials]
    Creds --> Verify{Valid?}
    Verify -->|No| Error1[Authentication Error]
    Verify -->|Yes| GenCode
    
    GenCode --> Store1[Store Code + Metadata]
    Store1 --> Redirect[Redirect with Code]
    
    Redirect --> Exchange[Client Exchanges Code]
    Exchange --> ValidateCode{Code Valid?}
    
    ValidateCode -->|No| Error2[Invalid Code]
    ValidateCode -->|Yes| PKCE{PKCE Valid?}
    
    PKCE -->|No| Error3[PKCE Failed]
    PKCE -->|Yes| GenTokens[Generate Tokens]
    
    GenTokens --> JWT[Create JWT]
    JWT --> Store2[Store Tokens]
    Store2 --> Return[Return Tokens]
    
    Return --> Use[Client Uses Token]
    Use --> Expire{Expired?}
    
    Expire -->|Yes| Refresh[Use Refresh Token]
    Expire -->|No| Success[API Success]
    
    Refresh --> NewToken[Generate New Token]
    NewToken --> Use
```

### 🧱 Component Architecture

```mermaid
classDiagram
    class FastAPIApp {
        +title: str
        +version: str
        +routes: List[Route]
        +get(path)
        +post(path)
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
    
    class TokenGenerator {
        +generate_access_token(user_id, client_id, scopes)
        +generate_refresh_token()
        +load_private_key()
    }
    
    class PKCEValidator {
        +verify_pkce(verifier, challenge, method)
        +hash_sha256(data)
    }
    
    class ClientVerifier {
        +verify_client(client_id, secret)
        +check_redirect_uri(client_id, uri)
        +validate_scopes(client_id, scopes)
    }
    
    class TokenStorage {
        +authorization_codes: dict
        +access_tokens: dict
        +refresh_tokens: dict
        +store_code(code, metadata)
        +validate_token(token)
    }
    
    FastAPIApp --> TokenRequest : uses
    FastAPIApp --> AuthorizeRequest : uses
    FastAPIApp --> TokenGenerator : calls
    FastAPIApp --> PKCEValidator : calls
    FastAPIApp --> ClientVerifier : calls
    FastAPIApp --> TokenStorage : accesses
```

### 🗃️ Data Model Schema

```mermaid
erDiagram
    Client {
        string client_id PK
        string client_secret
        string[] redirect_uris
        string[] scopes
    }
    
    User {
        string username PK
        string password
        string[] scopes
    }
    
    AuthorizationCode {
        string code PK
        string client_id FK
        string user_id FK
        string redirect_uri
        string scope
        string code_challenge
        string code_challenge_method
        float expires_at
        boolean used
    }
    
    AccessToken {
        string token PK
        string user_id FK
        string client_id FK
        string[] scopes
        float expires_at
    }
    
    RefreshToken {
        string token PK
        string user_id FK
        string client_id FK
        string[] scopes
        string access_token FK
    }
    
    JWTClaims {
        string sub "user_id"
        string aud "client_id"
        string iss "issuer"
        int iat "issued_at"
        int exp "expiration"
        string scope
        string jti "jwt_id"
    }
    
    Client ||--o{ AuthorizationCode : requests
    User ||--o{ AuthorizationCode : authorizes
    AuthorizationCode ||--|| AccessToken : generates
    AuthorizationCode ||--|| RefreshToken : generates
    RefreshToken ||--|| AccessToken : refreshes
    AccessToken ||--|| JWTClaims : contains
```

### 🧠 Security Features Mind Map

```mermaid
mindmap
  root((OAuth 2.1 Server))
    Authentication
      User Login
        Form-based UI
        Credential Validation
        Scope Checking
      Client Auth
        Secret Validation
        Redirect URI Check
        Grant Type Support
    
    Token Security
      JWT Tokens
        RSA Signatures
        Standard Claims
        Unique IDs
      PKCE
        S256 Method
        Plain Method
        Challenge Verification
      Expiration
        1-hour Access
        Configurable Times
        Automatic Cleanup
    
    Grant Types
      Authorization Code
        Interactive Flow
        PKCE Required
        One-time Use
      Client Credentials
        Service Auth
        No User Context
        Limited Scopes
      Refresh Token
        Token Renewal
        Maintains Scopes
        Revokes Old
    
    Endpoints
      Core OAuth
        /authorize
        /token
        /userinfo
        /revoke
      Discovery
        / (metadata)
        /jwks
      Development
        /health
        /debug/tokens
```

## 7. Security Deep Dive

### 7.1 PKCE Implementation

PKCE adds an extra layer of security to the authorization code flow:

1. **Code Challenge Generation** (Client-side):
   ```
   code_verifier = random_string(43-128 chars)
   code_challenge = base64url(sha256(code_verifier))
   ```

2. **Challenge Storage**: Server stores challenge with authorization code

3. **Verification**: During token exchange, server verifies:
   ```
   sha256(provided_verifier) == stored_challenge
   ```

This prevents authorization code interception attacks, especially important for mobile and single-page applications.

### 7.2 JWT Security

The server implements several JWT security best practices:

- **RSA Signatures**: Uses RS256 algorithm with 2048-bit keys
- **Short Expiration**: 1-hour token lifetime limits exposure
- **Unique IDs**: JWT ID (jti) claim prevents replay attacks
- **Audience Validation**: Tokens tied to specific clients
- **Issuer Claim**: Enables multi-server deployments

### 7.3 Token Storage Security

While using in-memory storage for demo purposes, the implementation shows proper patterns:

- **One-time Authorization Codes**: Marked as used immediately
- **Expiration Tracking**: All tokens have explicit expiration times
- **Association Tracking**: Refresh tokens linked to access tokens
- **Client Binding**: Tokens bound to issuing client

### 7.4 JWKS Endpoint

The `/jwks` endpoint enables distributed token verification:

```python
def get_jwks():
    """Generate JWKS (JSON Web Key Set) for public key distribution."""
    public_key = load_public_key()
    public_numbers = public_key.public_numbers()
    
    jwk = {
        "kty": "RSA",
        "use": "sig",
        "alg": "RS256",
        "kid": "oauth-server-key-1",
        "n": int_to_base64url(public_numbers.n),
        "e": int_to_base64url(public_numbers.e)
    }
    
    return {"keys": [jwk]}
```

This allows MCP servers to fetch the public key dynamically and verify tokens independently.

## 8. Client Integration Examples

### 8.1 Authorization Code Flow (Web Application)

```python
# Step 1: Redirect user to authorization
auth_url = (
    "http://localhost:8080/authorize?"
    "response_type=code&"
    "client_id=mcp-secure-client&"
    "redirect_uri=http://localhost:8080/callback&"
    "scope=customer:read ticket:create&"
    "state=random_state&"
    "code_challenge=challenge&"
    "code_challenge_method=S256"
)

# Step 2: Handle callback with code
code = request.args.get('code')

# Step 3: Exchange code for tokens
token_response = requests.post(
    "http://localhost:8080/token",
    data={
        'grant_type': 'authorization_code',
        'client_id': 'mcp-secure-client',
        'client_secret': 'secure-client-secret',
        'code': code,
        'redirect_uri': 'http://localhost:8080/callback',
        'code_verifier': 'verifier'
    }
)
```

### 8.2 Client Credentials Flow (Service-to-Service)

```python
# Direct token request for service accounts
response = requests.post(
    "http://localhost:8080/token",
    data={
        'grant_type': 'client_credentials',
        'client_id': 'mcp-secure-client',
        'client_secret': 'secure-client-secret',
        'scope': 'customer:read'
    }
)

access_token = response.json()['access_token']
```

### 8.3 Using Access Tokens

```python
# Make authenticated API request
headers = {'Authorization': f'Bearer {access_token}'}
response = requests.get(
    "http://localhost:8080/userinfo",
    headers=headers
)
```

## 9. Docker Deployment

The multi-stage Dockerfile provides containerized deployment:

```dockerfile
# OAuth server stage
FROM base as oauth
USER appuser
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1
CMD ["python", "src/oauth_server.py"]
```

**Container Features**:
- Non-root user execution
- Health check endpoints
- Minimal attack surface
- Easy orchestration integration

## 10. Development and Testing

### 10.1 Demo Users and Clients

The server includes pre-configured test data:

**Users**:
- `demo_user` / `demo_password`: Standard user scopes
- `admin_user` / `admin_password`: Extended admin scopes

**Clients**:
- `mcp-secure-client`: General MCP integration
- `claude-desktop-client`: Claude Desktop specific
- `openai-mcp-client`: OpenAI integration

### 10.2 Debug Endpoints

Development endpoints for troubleshooting:

- `GET /`: Server metadata and capabilities
- `GET /health`: Container health check
- `GET /debug/tokens`: Active token inspection
- `GET /jwks`: Public key distribution

### 10.3 Testing Scenarios

1. **Happy Path**: Complete authorization flow with valid credentials
2. **PKCE Validation**: Incorrect verifier rejection
3. **Token Expiration**: Expired token handling
4. **Scope Restrictions**: Unauthorized scope requests
5. **Client Validation**: Invalid client rejection

## 11. Production Considerations

### 11.1 Security Hardening

For production deployment:

1. **Secure Storage**: Replace in-memory with persistent database
2. **Password Hashing**: Use bcrypt/scrypt for user passwords
3. **Rate Limiting**: Prevent brute force attacks
4. **HTTPS Only**: Enforce TLS for all endpoints
5. **Key Rotation**: Implement periodic RSA key rotation

### 11.2 Scalability

Production scaling considerations:

1. **Distributed Storage**: Redis/Database for token storage
2. **Load Balancing**: Stateless design enables horizontal scaling
3. **Token Caching**: Reduce cryptographic operations
4. **Database Indexes**: Optimize token lookups

### 11.3 Monitoring

Essential monitoring points:

1. **Authentication Failures**: Track failed login attempts
2. **Token Metrics**: Generation rate, expiration tracking
3. **Client Usage**: Per-client token statistics
4. **Performance**: Response times, throughput

## 12. Potential Improvements

While this implementation provides a solid foundation for OAuth 2.1 authentication in the MCP ecosystem, consider these enhancements for production deployment:

### 12.1 Enhanced Security
- **Password Hashing**: Replace plaintext passwords with bcrypt/scrypt hashing
- **Two-Factor Authentication**: Add TOTP/SMS second factor support
- **Token Binding**: Implement RFC 8471 OAuth 2.0 Token Binding
- **Introspection Endpoint**: Add RFC 7662 token introspection
- **Dynamic Client Registration**: Support RFC 7591 for automatic client onboarding

### 12.2 Storage and Persistence
- **Database Backend**: PostgreSQL/MySQL for persistent storage
- **Redis Integration**: High-performance token caching
- **Token Cleanup**: Automated expired token removal
- **Audit Logging**: Persistent security event tracking
- **Backup/Recovery**: Token state backup strategies

### 12.3 Advanced OAuth Features
- **Device Flow**: Support for CLI and IoT devices (RFC 8628)
- **Authorization Server Metadata**: RFC 8414 discovery endpoint
- **Pushed Authorization Requests**: RFC 9126 PAR support
- **DPoP Support**: Demonstrating Proof-of-Possession (RFC 9449)
- **Rich Authorization Requests**: RFC 9396 for fine-grained permissions

### 12.4 User Experience
- **Consent Management**: Granular permission approval UI
- **Session Management**: Remember me functionality
- **Social Login**: OAuth federation with Google/GitHub
- **Password Reset**: Self-service password recovery
- **Account Management**: User profile and security settings

### 12.5 Operational Features
- **Metrics Export**: Prometheus/OpenTelemetry integration
- **Admin Dashboard**: Token management interface
- **Key Rotation**: Zero-downtime RSA key rotation
- **Rate Limiting**: Per-client and per-user limits
- **IP Allowlisting**: Geographic and network restrictions

### 12.6 Developer Experience
- **SDK Generation**: Client libraries for multiple languages
- **Interactive Documentation**: OAuth playground for testing
- **Webhook Events**: Real-time authentication notifications
- **Testing Utilities**: Mock server for integration tests
- **Migration Tools**: Database schema versioning

These improvements would transform the demonstration server into a production-ready OAuth 2.1 authorization service suitable for enterprise MCP deployments while maintaining the security principles and patterns demonstrated in this implementation.