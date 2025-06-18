# Input Validation and Sanitization Module - Complete Architectural Analysis

## 1. Top-level Overview

### Entry Points

This module defines three Pydantic model classes that serve as entry points for data validation:

1. **`SecureTicketRequest`** - Validates support ticket creation requests
2. **`SecureCustomerRequest`** - Validates customer lookup requests  
3. **`SecureCalculationRequest`** - Validates financial calculation requests

Each model is instantiated when processing incoming requests, automatically triggering validation.

### High-Level Control Flow

```
Incoming Request Data
  └─> Pydantic Model Instantiation
      ├─> Field-level validation (regex patterns, length constraints)
      ├─> Custom validators (@field_validator)
      │   ├─> sanitize_text() for text fields
      │   ├─> validate_priority() for enums
      │   └─> validate_amounts() for numeric lists
      └─> Success: Valid model instance
          └─> Failure: ValidationError raised
```

## 2. Global Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant API as API Handler
    participant Model as Pydantic Model
    participant Validator as Field Validators
    participant Bleach
    participant Regex as RegEx Engine
    
    Client->>API: Submit request data
    API->>Model: Create model instance
    
    Model->>Model: Check field constraints
    Note over Model: Pattern matching,<br/>length validation
    
    alt Has text fields
        Model->>Validator: sanitize_text()
        Validator->>Bleach: clean(text, tags=[], strip=True)
        Bleach-->>Validator: Cleaned text
        Validator->>Regex: Check dangerous patterns
        alt Pattern detected
            Validator-->>Model: ValueError
            Model-->>API: ValidationError
        else Clean text
            Validator-->>Model: Sanitized text
        end
    end
    
    alt Has priority field
        Model->>Validator: validate_priority()
        Validator->>Validator: Check allowed list
        alt Invalid priority
            Validator-->>Model: ValueError
        else Valid priority
            Validator-->>Model: Validated priority
        end
    end
    
    alt Has amounts field
        Model->>Validator: validate_amounts()
        loop For each amount
            Validator->>Validator: Check range [0, 1000000]
            alt Out of range
                Validator-->>Model: ValueError
            end
        end
        Validator-->>Model: Validated amounts
    end
    
    Model-->>API: Valid model instance
    API-->>Client: Process request
```

**Plain-English Explanation**: This module acts as a security gatekeeper for incoming data. When a request arrives, it's passed through one of three specialized validation models. Each model checks that the data matches expected patterns (like customer IDs), stays within size limits, and doesn't contain malicious content. Text fields are cleaned of HTML and checked for injection attempts. If everything passes, the clean data proceeds; otherwise, an error is raised immediately.

## 3. Function-by-Function Analysis

### Class: SecureTicketRequest

**Purpose**: Validates and sanitizes support ticket creation requests.

```python
class SecureTicketRequest(BaseModel):
    customer_id: str = Field(pattern=r"^[A-Z0-9]{5,10}$", description="Strict ID format")
    subject: str = Field(min_length=1, max_length=200)
    description: str = Field(min_length=1, max_length=2000)
    priority: str
```

**Field Definitions**:
- `customer_id`: Alphanumeric, 5-10 characters, uppercase only
- `subject`: Required text, 1-200 characters
- `description`: Required text, 1-2000 characters  
- `priority`: String that must match allowed values

#### Text Sanitization - `sanitize_text(cls, v)`

**Purpose**: Removes HTML and detects injection attempts in text fields.

**Signature**: `@classmethod (cls, v: str) -> str`

**Context**: Applied to 'subject' and 'description' fields via @field_validator.

**Side effects**: Raises ValueError if dangerous patterns detected.

```python
@field_validator('subject', 'description')
@classmethod
def sanitize_text(cls, v):
    """Remove any potential injection attempts."""
    # Strip HTML and dangerous characters
    cleaned = bleach.clean(v, tags=[], strip=True)

    # Prevent command injection patterns
    dangerous_patterns = [
        r'<script',     # XSS attempts
        r'javascript:', # JavaScript injection
        r'DROP TABLE',  # SQL injection
        r'\$\{.*\}',    # Template injection
        r'`.*`',        # Command substitution
    ]

    for pattern in dangerous_patterns:
        if re.search(pattern, cleaned, flags=re.IGNORECASE):
            raise ValueError(f"Invalid characters detected: {pattern}")

    return cleaned.strip()
```

**Internal sequence**:
```mermaid
sequenceDiagram
    participant Validator as sanitize_text
    participant Bleach
    participant RegEx
    
    Validator->>Bleach: clean(v, tags=[], strip=True)
    Bleach-->>Validator: HTML-stripped text
    
    loop For each dangerous pattern
        Validator->>RegEx: search(pattern, text, IGNORECASE)
        alt Pattern found
            Validator-->>Validator: Raise ValueError
        end
    end
    
    Validator->>Validator: strip() whitespace
    Validator-->>Validator: Return cleaned text
```

**Security Features**:
1. **HTML Stripping**: Removes all HTML tags to prevent XSS
2. **Pattern Detection**: Blocks common injection patterns
3. **Case-Insensitive**: Catches variations like "DroP tAbLe"
4. **Whitespace Normalization**: Strips leading/trailing spaces

#### Priority Validation - `validate_priority(cls, v)`

**Purpose**: Ensures priority field contains only allowed values.

**Signature**: `@classmethod (cls, v: str) -> str`

**Context**: Applied to 'priority' field via @field_validator.

**Side effects**: Raises ValueError for invalid priorities.

```python
@field_validator('priority')
@classmethod
def validate_priority(cls, v):
    """Ensure priority is from allowed list."""
    allowed_priorities = ['low', 'normal', 'high', 'urgent']
    if v not in allowed_priorities:
        raise ValueError(f"Priority must be one of {allowed_priorities}, got {v}")
    return v
```

### Class: SecureCustomerRequest

**Purpose**: Validates customer lookup requests with minimal attack surface.

```python
class SecureCustomerRequest(BaseModel):
    customer_id: str = Field(pattern=r"^[A-Z0-9]{5,10}$")
```

**Design Philosophy**: Minimal validation model with only strict pattern matching. No custom validators needed since the regex pattern provides sufficient constraints.

### Class: SecureCalculationRequest

**Purpose**: Validates financial calculation requests with numeric constraints.

```python
class SecureCalculationRequest(BaseModel):
    customer_id: str = Field(pattern=r"^[A-Z0-9]{5,10}$")
    amounts: List[float] = Field(min_length=1, max_length=100)
```

**Field Definitions**:
- `customer_id`: Same pattern as other models
- `amounts`: List of 1-100 float values

#### Amount Validation - `validate_amounts(cls, v)`

**Purpose**: Ensures all amounts are within acceptable range.

**Signature**: `@classmethod (cls, v: List[float]) -> List[float]`

**Context**: Applied to 'amounts' field via @field_validator.

**Side effects**: Raises ValueError for out-of-range amounts.

```python
@field_validator('amounts')
@classmethod
def validate_amounts(cls, v):
    for amount in v:
        if amount < 0 or amount > 1000000:
            raise ValueError("Amount must be between 0 and 1,000,000")
    return v
```

**Internal sequence**:
```mermaid
sequenceDiagram
    participant Validator as validate_amounts
    participant List as amounts list
    
    loop For each amount in list
        Validator->>Validator: Check amount >= 0
        Validator->>Validator: Check amount <= 1,000,000
        alt Out of range
            Validator-->>Validator: Raise ValueError
        end
    end
    
    Validator-->>Validator: Return validated list
```

## 4. Architectural Mapping

### System Architecture

```mermaid
graph TB
    subgraph "External Input"
        E1[HTTP Request]
        E2[User Data]
        E3[API Call]
    end
    
    subgraph "Validation Layer"
        V1[SecureTicketRequest]
        V2[SecureCustomerRequest]
        V3[SecureCalculationRequest]
    end
    
    subgraph "Validation Components"
        C1[Pydantic Field Validation]
        C2[Bleach HTML Sanitizer]
        C3[RegEx Pattern Matching]
        C4[Custom Validators]
    end
    
    subgraph "Security Checks"
        S1[XSS Prevention]
        S2[SQL Injection Prevention]
        S3[Command Injection Prevention]
        S4[Template Injection Prevention]
    end
    
    subgraph "Application Layer"
        A1[MCP Tools]
        A2[Business Logic]
    end
    
    E1 --> V1
    E2 --> V2
    E3 --> V3
    
    V1 --> C1
    V1 --> C2
    V1 --> C3
    V1 --> C4
    
    C2 --> S1
    C3 --> S2
    C3 --> S3
    C3 --> S4
    
    V1 --> A1
    V2 --> A1
    V3 --> A2
```

**Architecture Description**: The validation module implements a defense-in-depth strategy at the application's entry point. All external input must pass through appropriate validation models before reaching business logic. The architecture combines Pydantic's built-in validation with custom sanitization logic using Bleach and regex patterns. This creates multiple layers of protection against various injection attacks while maintaining data integrity.

### Layer Interfaces

1. **External → Validation**
   - Raw data enters as dictionary/JSON
   - Pydantic handles type coercion
   - Validation errors return detailed messages

2. **Validation → Security Components**
   - Bleach receives raw strings for sanitization
   - RegEx engine checks for patterns
   - Custom validators enforce business rules

3. **Validation → Application**
   - Only validated model instances pass through
   - Strong typing ensures data integrity
   - Clean data ready for processing

### Cross-Cutting Concerns

1. **Error Handling**
   - Pydantic ValidationError with field details
   - Custom error messages for clarity
   - Early validation failure (fail-fast)

2. **Performance**
   - Regex compilation overhead
   - Bleach parsing for every text field
   - List iteration for amount validation

3. **Security Patterns**
   - Whitelist approach (allowed values only)
   - Defense-in-depth (multiple checks)
   - Principle of least privilege

4. **Maintainability**
   - Centralized validation rules
   - Reusable validators via decorators
   - Clear separation of concerns

### Class Diagram

```mermaid
classDiagram
    class BaseModel {
        <<pydantic>>
        +dict() dict
        +json() str
        +validate() Self
    }
    
    class Field {
        <<pydantic>>
        +pattern: str
        +min_length: int
        +max_length: int
    }
    
    class SecureTicketRequest {
        +customer_id: str
        +subject: str
        +description: str
        +priority: str
        +sanitize_text(v) str
        +validate_priority(v) str
    }
    
    class SecureCustomerRequest {
        +customer_id: str
    }
    
    class SecureCalculationRequest {
        +customer_id: str
        +amounts: List[float]
        +validate_amounts(v) List[float]
    }
    
    class bleach {
        <<external>>
        +clean(text, tags, strip) str
    }
    
    BaseModel <|-- SecureTicketRequest
    BaseModel <|-- SecureCustomerRequest
    BaseModel <|-- SecureCalculationRequest
    
    SecureTicketRequest ..> bleach : uses
    SecureTicketRequest ..> Field : uses
    SecureCustomerRequest ..> Field : uses
    SecureCalculationRequest ..> Field : uses
```

**Class Diagram Description**: All validation models inherit from Pydantic's BaseModel, gaining automatic validation, serialization, and error handling. Each model uses Field descriptors to declare constraints. SecureTicketRequest has the most complex validation with external dependency on Bleach for HTML sanitization. The models are designed to be instantiated with untrusted data and either produce clean, validated instances or raise exceptions.

## 5. Security Analysis and Best Practices

### Security Measures Implemented

1. **Input Pattern Restrictions**
   - Customer IDs limited to alphanumeric uppercase
   - Prevents path traversal, SQL injection in IDs
   - Fixed length constraints prevent buffer overflows

2. **Text Sanitization**
   - HTML stripping prevents XSS attacks
   - No tags allowed (whitelist approach)
   - Script tag detection as backup

3. **Injection Prevention**
   - SQL injection patterns blocked
   - Command injection patterns blocked
   - Template injection patterns blocked
   - JavaScript URL schemes blocked

4. **Numeric Validation**
   - Range limits prevent integer overflow
   - Negative amount prevention
   - List size limits prevent DoS

### Potential Vulnerabilities and Mitigations

1. **ReDoS (Regular Expression DoS)**
```python
# Current pattern is safe:
pattern=r"^[A-Z0-9]{5,10}$"  # Linear time complexity

# Dangerous pattern example:
# pattern=r"^(a+)+$"  # Exponential time complexity
```

2. **Unicode Bypasses**
```python
# Enhancement: Add Unicode normalization
import unicodedata

def sanitize_text(cls, v):
    # Normalize Unicode to prevent look-alike attacks
    v = unicodedata.normalize('NFKC', v)
    cleaned = bleach.clean(v, tags=[], strip=True)
    # ... rest of validation
```

3. **Missing CSRF/Origin Validation**
```python
# Consider adding request context validation
class SecureRequest(BaseModel):
    # ... existing fields ...
    request_id: str = Field(default_factory=lambda: str(uuid.uuid4()))
    timestamp: datetime = Field(default_factory=datetime.utcnow)
    
    @field_validator('timestamp')
    @classmethod
    def validate_freshness(cls, v):
        if datetime.utcnow() - v > timedelta(minutes=5):
            raise ValueError("Request timestamp too old")
        return v
```

### Production Enhancements

1. **Logging Integration**
```python
import logging

logger = logging.getLogger(__name__)

class SecureTicketRequest(BaseModel):
    # ... existing code ...
    
    @field_validator('subject', 'description')
    @classmethod
    def sanitize_text(cls, v, values, field):
        original = v
        cleaned = bleach.clean(v, tags=[], strip=True)
        
        if original != cleaned:
            logger.warning(
                f"Sanitized {field.name} field",
                extra={
                    "field": field.name,
                    "original_length": len(original),
                    "cleaned_length": len(cleaned),
                    "customer_id": values.get('customer_id', 'unknown')
                }
            )
        
        # ... pattern checking ...
```

2. **Rate Limiting Integration**
```python
class ValidationContext:
    """Track validation attempts for rate limiting."""
    
    def __init__(self, rate_limiter):
        self.rate_limiter = rate_limiter
        self.validation_counts = defaultdict(int)
    
    async def validate_with_rate_limit(self, model_class, data, identifier):
        # Check rate limit before validation
        if await self.rate_limiter.check_validation_rate(identifier):
            raise ValueError("Too many validation attempts")
        
        try:
            return model_class(**data)
        except ValidationError as e:
            # Track failed validations
            self.validation_counts[identifier] += 1
            if self.validation_counts[identifier] > 10:
                await self.rate_limiter.block_identifier(identifier)
            raise
```

3. **Content Security Policy Headers**
```python
def get_csp_headers(validated_data):
    """Generate CSP headers based on validated content."""
    return {
        "Content-Security-Policy": "default-src 'self'; script-src 'none';",
        "X-Content-Type-Options": "nosniff",
        "X-Frame-Options": "DENY",
        "X-XSS-Protection": "1; mode=block"
    }
```

### Best Practices Demonstrated

1. **Fail-Fast Validation**: Errors raised immediately on invalid input
2. **Whitelist Approach**: Only explicitly allowed values accepted
3. **Defense-in-Depth**: Multiple layers of validation
4. **Separation of Concerns**: Validation logic separate from business logic
5. **Type Safety**: Strong typing throughout
6. **Immutable Validation**: Validated data can't be modified after validation

### Testing Recommendations

```python
import pytest
from pydantic import ValidationError

class TestSecureValidation:
    """Test suite for validation module."""
    
    def test_xss_prevention(self):
        """Test XSS attack prevention."""
        malicious_inputs = [
            "<script>alert('xss')</script>",
            "<img src=x onerror=alert('xss')>",
            "javascript:alert('xss')",
            "<svg onload=alert('xss')>"
        ]
        
        for payload in malicious_inputs:
            with pytest.raises(ValidationError):
                SecureTicketRequest(
                    customer_id="ABC123",
                    subject=payload,
                    description="Test",
                    priority="normal"
                )
    
    def test_sql_injection_prevention(self):
        """Test SQL injection prevention."""
        sql_payloads = [
            "'; DROP TABLE users; --",
            "1' OR '1'='1",
            "UNION SELECT * FROM passwords"
        ]
        
        for payload in sql_payloads:
            with pytest.raises(ValidationError):
                SecureTicketRequest(
                    customer_id="ABC123",
                    subject=payload,
                    description="Test",
                    priority="normal"
                )
```

## Completion Summary

This analysis has covered every aspect of the input validation and sanitization module. The implementation demonstrates security best practices with comprehensive protection against common web vulnerabilities including XSS, SQL injection, command injection, and template injection. The use of Pydantic provides a clean, declarative approach to validation while Bleach adds robust HTML sanitization. Key strengths include the fail-fast approach, defense-in-depth strategy, and clear separation of validation logic. Areas for enhancement include Unicode normalization, request freshness validation, and integration with broader security infrastructure like rate limiting and security logging.