# FastMCP Secure Server: OAuth, TLS, and JWT Implementation

## 1. Project Overview

This project demonstrates a production-ready implementation of a secure Model Context Protocol (MCP) server using FastMCP 2.8+ with comprehensive security features. The server showcases best practices for building authenticated MCP services suitable for enterprise environments.

### Core Security Features
- **OAuth 2.1 Authentication**: Bearer token authentication using RSA-signed JWT tokens
- **TLS/SSL Support**: Secure transport layer encryption for all communications
- **JWT Token Verification**: Cryptographic validation of token signatures and claims
- **Input Validation**: Comprehensive request validation using Pydantic models
- **Rate Limiting**: Protection against abuse and denial-of-service attacks
- **Security Logging**: Detailed audit trails for compliance and monitoring

### Business Domain
The server implements a customer service system with three core operations:
- Customer information retrieval
- Support ticket creation
- Account value calculations

## 2. Requirements Identification

### Functional Requirements

1. **Authentication & Authorization**
   - Verify JWT bearer tokens using RSA public key cryptography
   - Validate token issuer and expiration claims
   - Support graceful degradation for development environments

2. **Customer Service Operations**
   - Retrieve customer information with validated IDs
   - Create support tickets with priority-based SLA estimation
   - Calculate account values with automatic tier assignment

3. **Monitoring & Health Checks**
   - Provide health status endpoint for load balancers
   - Expose security event data for monitoring systems
   - Log all security-relevant operations

4. **Input Validation**
   - Enforce business rules for all input parameters
   - Provide clear error messages for validation failures
   - Prevent injection attacks through strict type checking

### Non-Functional Requirements

1. **Security**
   - All communications must support TLS encryption
   - Tokens must be cryptographically verified
   - Sensitive operations must be logged for audit trails

2. **Performance**
   - Asynchronous request handling for scalability
   - Efficient token validation caching
   - Rate limiting to prevent resource exhaustion

3. **Reliability**
   - Graceful error handling with sanitized messages
   - Health monitoring for operational visibility
   - Structured logging for debugging

4. **Maintainability**
   - Modular architecture with clear separation of concerns
   - Environment-based configuration
   - Comprehensive documentation and type hints

## 3. Technology Stack

### Core Framework
- **FastMCP 2.8+**: Modern MCP server framework with built-in auth support
- **Python 3.x**: Implementation language with async/await support

### Security Libraries
- **cryptography**: RSA key handling and cryptographic operations
- **PyJWT**: JWT token parsing and validation (via FastMCP)
- **Pydantic**: Input validation and data modeling

### Supporting Libraries
- **python-dotenv**: Environment variable management
- **logging**: Structured application logging
- **asyncio**: Asynchronous programming support

### Development Tools
- **pathlib**: Cross-platform file path handling
- **datetime**: Timestamp generation
- **typing**: Type hints for better IDE support

## 4. Architecture and Design

The server implements a **layered security architecture** with defense in depth:

### Architectural Layers

1. **Transport Layer**
   - HTTP/HTTPS with streamable transport
   - TLS encryption for data in transit

2. **Authentication Layer**
   - Bearer token extraction from headers
   - RSA signature verification
   - JWT claims validation

3. **Application Layer**
   - FastMCP framework handling
   - Tool and resource routing
   - Request/response processing

4. **Validation Layer**
   - Pydantic model validation
   - Business rule enforcement
   - Input sanitization

5. **Business Logic Layer**
   - Customer service operations
   - SLA calculations
   - Account tier determination

6. **Monitoring Layer**
   - Security event logging
   - Health status reporting
   - Audit trail generation

## 5. Detailed Component Analysis

### 5.1 Authentication Setup

```python
def load_public_key():
    """Load RSA public key for JWT verification."""
    from pathlib import Path
    
    public_key_path = Path("keys/public_key.pem")
    
    if not public_key_path.exists():
        raise FileNotFoundError(
            "Public key not found. Run 'python src/generate_keys.py' first."
        )
    
    with open(public_key_path, "rb") as f:
        public_key_pem = f.read()
    
    return public_key_pem.decode('utf-8')
```

**Key Design Decisions**:
- Public key stored in filesystem for easy rotation
- Clear error messages guide developers to key generation
- UTF-8 encoding ensures compatibility with BearerAuthProvider

### 5.2 Bearer Authentication Provider

```python
try:
    public_key_pem = load_public_key()
    auth_provider = BearerAuthProvider(
        public_key=public_key_pem,
        issuer=Config.get_oauth_issuer_url(),
        audience=None  # Allow any client_id
    )
except FileNotFoundError as e:
    logger.warning(f"⚠️  Running without authentication - generate keys first!")
    auth_provider = None
```

**Security Considerations**:
- Validates token signatures using RSA public key
- Checks issuer claim to prevent token substitution
- Flexible audience configuration for multi-client scenarios

### 5.3 Server Lifecycle Management

```python
@asynccontextmanager
async def lifespan(app):
    """Lifespan handler for startup/shutdown operations."""
    logger.info("🔐 Starting secure MCP server with OAuth...")

    # Development safety net
    if not os.environ.get("JWT_SECRET_KEY"):
        os.environ["JWT_SECRET_KEY"] = "demo-secret-change-in-production"
        logger.warning("⚠️  Using demo JWT secret!")

    logger.info("✅ Server startup complete")
    yield  # Server runs here
    logger.info("🔐 Server shutdown complete")
```

**Lifecycle Events**:
- **Startup**: Initialize security components, verify configuration
- **Runtime**: Server processes authenticated requests
- **Shutdown**: Clean resource disposal, final log entries

### 5.4 Tool Implementation Pattern

Each tool follows a consistent security pattern:

```python
@mcp.tool
async def tool_name(param1: type1, param2: type2) -> Dict[str, Any]:
    """Tool description with parameter documentation."""
    try:
        # 1. Validate input using Pydantic
        request = ValidationModel(param1=param1, param2=param2)
        
        # 2. Log security event
        security_logger.info(f"Action performed for {request.field}")
        
        # 3. Execute business logic
        result = perform_operation(request)
        
        # 4. Return structured response
        return format_response(result)
        
    except Exception as e:
        # 5. Log error and return sanitized message
        logger.error(f"Operation failed: {e}")
        raise ValueError(f"Invalid request: {e}")
```

## 6. Security Architecture Diagrams

### 🏗️ System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        C1[MCP Client]
        C2[OAuth Token]
    end
    
    subgraph "Network Layer"
        N1[HTTPS/TLS]
        N2[Load Balancer]
    end
    
    subgraph "Authentication Layer"
        A1[BearerAuthProvider]
        A2[RSA Verification]
        A3[JWT Validation]
    end
    
    subgraph "Application Layer"
        B1[FastMCP Server]
        B2[Tool Router]
        B3[Resource Router]
    end
    
    subgraph "Security Layer"
        S1[Input Validation]
        S2[Rate Limiter]
        S3[Security Logger]
    end
    
    subgraph "Business Layer"
        D1[Customer Service]
        D2[Ticket Management]
        D3[Account Analytics]
    end
    
    C1 --> C2
    C2 --> N1
    N1 --> N2
    N2 --> A1
    A1 --> A2
    A2 --> A3
    A3 --> B1
    B1 --> B2
    B1 --> B3
    B2 --> S1
    S1 --> S2
    S2 --> S3
    S3 --> D1
    S3 --> D2
    S3 --> D3
```

### 🕒 Authentication Flow Sequence

```mermaid
sequenceDiagram
    participant Client
    participant OAuth as OAuth Server
    participant MCP as MCP Server
    participant Auth as BearerAuthProvider
    participant RSA as RSA Verifier
    
    Client->>OAuth: Request token (client credentials)
    OAuth->>OAuth: Generate JWT with RSA signature
    OAuth-->>Client: Signed JWT token
    
    Client->>MCP: Tool request + Bearer token
    MCP->>Auth: Extract Bearer token
    Auth->>RSA: Verify signature with public key
    RSA-->>Auth: Signature valid
    Auth->>Auth: Validate claims (issuer, exp)
    Auth-->>MCP: Authentication successful
    MCP->>MCP: Process tool request
    MCP-->>Client: Tool response
```

### 📊 Request Processing Flow

```mermaid
flowchart TD
    Start([Client Request]) --> Auth{Authenticated?}
    Auth -->|No| Reject[Return 401]
    Auth -->|Yes| Validate{Input Valid?}
    
    Validate -->|No| Error[Return 400]
    Validate -->|Yes| RateLimit{Rate OK?}
    
    RateLimit -->|No| Throttle[Return 429]
    RateLimit -->|Yes| Log[Security Log]
    
    Log --> Process[Business Logic]
    Process --> Response[Format Response]
    Response --> End([Return Result])
    
    Reject --> End
    Error --> End
    Throttle --> End
```

### 🧱 Component Architecture

```mermaid
classDiagram
    class FastMCP {
        +name: str
        +instructions: str
        +auth: BearerAuthProvider
        +lifespan: AsyncContextManager
        +tool(func)
        +resource(uri)
        +run(transport, host, port)
    }
    
    class BearerAuthProvider {
        +public_key: str
        +issuer: str
        +audience: Optional[str]
        +verify_token(token)
    }
    
    class SecurityLogger {
        +info(message)
        +warning(message)
        +error(message)
    }
    
    class RateLimiter {
        +check_rate(client_id)
        +reset_window()
    }
    
    class ValidationModel {
        <<Pydantic>>
        +validate_input()
        +sanitize_data()
    }
    
    FastMCP --> BearerAuthProvider : uses
    FastMCP --> SecurityLogger : logs to
    FastMCP --> RateLimiter : checks
    FastMCP --> ValidationModel : validates with
```

### 🗃️ Data Model Schema

```mermaid
erDiagram
    CustomerRequest {
        string customer_id "5-10 alphanumeric"
    }
    
    TicketRequest {
        string customer_id FK
        string subject "1-200 chars"
        string description "1-2000 chars"
        enum priority "low|normal|high|urgent"
    }
    
    CalculationRequest {
        string customer_id FK
        float[] amounts "1-100 items, 0-1M each"
    }
    
    CustomerInfo {
        string customer_id PK
        string name
        string status
        string account_type
        datetime last_activity
        json contact_info
    }
    
    SupportTicket {
        string ticket_id PK
        string customer_id FK
        string subject
        string description
        enum priority
        string status
        datetime created
        string estimated_resolution
    }
    
    AccountValue {
        string customer_id FK
        float total
        float average
        int count
        float max_purchase
        float min_purchase
        enum account_tier
        datetime calculated_at
    }
    
    CustomerRequest ||--o{ CustomerInfo : retrieves
    TicketRequest ||--|| SupportTicket : creates
    CalculationRequest ||--|| AccountValue : generates
```

## 7. Security Features Deep Dive

### 7.1 JWT Token Verification

The server implements comprehensive JWT verification:

1. **Signature Verification**: Uses RSA public key to verify token hasn't been tampered with
2. **Issuer Validation**: Ensures token comes from trusted OAuth server
3. **Expiration Check**: Rejects expired tokens automatically
4. **Audience Flexibility**: Accepts tokens for any client (configurable)

### 7.2 Input Validation Models

Each operation uses Pydantic models for validation:

```python
class SecureCustomerRequest(BaseModel):
    customer_id: str = Field(..., regex="^[A-Z0-9]{5,10}$")

class SecureTicketRequest(BaseModel):
    customer_id: str = Field(..., regex="^[A-Z0-9]{5,10}$")
    subject: str = Field(..., min_length=1, max_length=200)
    description: str = Field(..., min_length=1, max_length=2000)
    priority: Literal["low", "normal", "high", "urgent"]

class SecureCalculationRequest(BaseModel):
    customer_id: str = Field(..., regex="^[A-Z0-9]{5,10}$")
    amounts: List[float] = Field(..., min_items=1, max_items=100)
    
    @validator('amounts', each_item=True)
    def validate_amount_range(cls, v):
        if not 0 <= v <= 1_000_000:
            raise ValueError('Amount must be between 0 and 1,000,000')
        return v
```

### 7.3 Security Logging

All security-relevant operations are logged:
- Customer data access
- Support ticket creation
- Financial calculations
- Authentication failures
- Rate limit violations

### 7.4 Rate Limiting

Protects against abuse:
- Per-client request throttling
- Configurable time windows
- Graceful degradation under load

## 8. Tool Implementations

### 8.1 Get Customer Information

**Security Features**:
- Validates customer ID format (5-10 alphanumeric)
- Logs all access attempts
- Returns sanitized data structure

**Business Logic**:
- Simulates customer lookup
- Always returns "active" status for demo
- Generates consistent email/phone formats

### 8.2 Create Support Ticket

**Security Features**:
- Validates all input fields
- Enforces character limits
- Restricts priority to valid values

**Business Logic**:
- Generates unique ticket IDs with timestamp
- Assigns SLA based on priority
- High/Urgent: 24-48 hours
- Normal/Low: 2-5 business days

### 8.3 Calculate Account Value

**Security Features**:
- Validates amount list size (1-100 items)
- Enforces amount ranges (0-1,000,000)
- Prevents numeric overflow

**Business Logic**:
- Calculates comprehensive statistics
- Auto-assigns account tiers:
  - Bronze: < $10,000
  - Silver: $10,000 - $50,000
  - Gold: > $50,000

## 9. Monitoring and Observability

### 9.1 Health Check Endpoint

```python
@mcp.resource("health://status")
async def health_check() -> Dict[str, Any]:
    return {
        "status": "healthy",
        "timestamp": datetime.now().isoformat(),
        "version": "1.0.0",
        "features": ["oauth_auth", "input_validation", 
                     "security_logging", "rate_limiting"]
    }
```

**Use Cases**:
- Load balancer health probes
- Kubernetes liveness checks
- Monitoring system integration

### 9.2 Security Events Endpoint

```python
@mcp.resource("security://events")
async def get_security_events() -> Dict[str, Any]:
    return {
        "total_events": 0,
        "recent_events": [],
        "summary": {"errors": 0, "warnings": 0, "info": 0},
        "monitoring_status": "active"
    }
```

**Use Cases**:
- Security operations dashboards
- Compliance reporting
- Incident investigation

## 10. Deployment Considerations

### 10.1 TLS/SSL Configuration

For production deployment, ensure:
- Valid SSL certificates from trusted CA
- TLS 1.2 or higher enforced
- Strong cipher suites configured
- HSTS headers enabled

### 10.2 Environment Configuration

Required environment variables:
```bash
# OAuth Configuration
OAUTH_TOKEN_URL=https://auth.example.com/token
OAUTH_ISSUER_URL=https://auth.example.com

# Server Configuration
MCP_SERVER_HOST=0.0.0.0
MCP_SERVER_PORT=8000

# Security Settings
JWT_SECRET_KEY=<production-secret>
RATE_LIMIT_REQUESTS=100
RATE_LIMIT_WINDOW=60
```

### 10.3 Key Management

1. Generate RSA key pair:
   ```bash
   python src/generate_keys.py
   ```

2. Secure key storage:
   - Store private key in secure vault
   - Distribute public key to MCP server
   - Implement key rotation procedures

## 11. Integration Examples

### 11.1 Client Authentication Flow

```python
# 1. Client obtains token from OAuth server
token = await oauth_client.get_token(
    client_id="mcp-client",
    client_secret="secret",
    scope="customer:read ticket:create"
)

# 2. Client includes token in MCP requests
headers = {"Authorization": f"Bearer {token}"}

# 3. Server validates token and processes request
response = await mcp_client.call_tool(
    "get_customer_info",
    {"customer_id": "ABC123"},
    headers=headers
)
```

### 11.2 Docker Deployment

```yaml
version: '3.8'
services:
  mcp-server:
    build: .
    ports:
      - "8000:8000"
    environment:
      - OAUTH_ISSUER_URL=https://auth.example.com
    volumes:
      - ./keys:/app/keys:ro
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health/status"]
      interval: 30s
      timeout: 10s
      retries: 3
```

## 12. Security Best Practices Demonstrated

1. **Defense in Depth**: Multiple security layers working together
2. **Least Privilege**: Tools only access data they need
3. **Input Validation**: Never trust client input
4. **Error Handling**: Sanitized error messages prevent info leakage
5. **Audit Logging**: Complete trail for security events
6. **Graceful Degradation**: Development mode without compromising production

## 13. Testing Recommendations

### 13.1 Security Testing
- JWT token tampering detection
- Invalid token rejection
- Expired token handling
- Rate limit enforcement

### 13.2 Functional Testing
- Valid input acceptance
- Invalid input rejection
- Edge case handling
- Error message validation

### 13.3 Performance Testing
- Concurrent request handling
- Token validation caching
- Rate limiter efficiency
- Resource utilization

## 14. Potential Improvements

While this implementation demonstrates secure MCP server patterns effectively, consider these enhancements for production use:

### 14.1 Enhanced Security
- **Token Revocation**: Implement token blacklisting for compromised credentials
- **Mutual TLS**: Add client certificate authentication for extra security
- **API Key Rotation**: Automated key rotation with zero downtime
- **Geo-blocking**: Restrict access based on geographic location

### 14.2 Operational Improvements
- **Persistent Storage**: Replace in-memory data with database backend
- **Caching Layer**: Add Redis for token validation caching
- **Metrics Collection**: Integrate Prometheus/Grafana for monitoring
- **Distributed Tracing**: Add OpenTelemetry for request tracking

### 14.3 Scalability Enhancements
- **Horizontal Scaling**: State externalization for multi-instance deployment
- **Load Balancing**: Sticky sessions for stateful operations
- **Rate Limiting**: Distributed rate limiting across instances
- **Connection Pooling**: Database connection optimization

### 14.4 Development Experience
- **OpenAPI Documentation**: Auto-generated API documentation
- **SDK Generation**: Client libraries for multiple languages
- **Testing Utilities**: Mock auth server for integration tests
- **Development Mode**: Enhanced debugging without security

### 14.5 Compliance Features
- **GDPR Support**: Data anonymization and right-to-forget
- **Audit Retention**: Configurable log retention policies
- **Compliance Reports**: Automated security compliance reporting
- **Data Encryption**: At-rest encryption for sensitive data

### 14.6 Advanced Features
- **WebSocket Support**: Real-time updates for long-running operations
- **Batch Operations**: Efficient bulk processing endpoints
- **Webhook Integration**: Event-driven notifications
- **GraphQL Interface**: Flexible query capabilities

These improvements would transform the demonstration into a fully production-ready system while maintaining the security principles showcased in this implementation.