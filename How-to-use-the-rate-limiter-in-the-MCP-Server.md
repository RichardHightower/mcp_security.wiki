The rate limiter is initialized but never used. Here's how to integrate rate limiting with user context from the JWT token:

## Adding Rate Limiting to Your Secure MCP Server

### 1. Update the Rate Limiting Check Function

First, let's create a function to check rate limits using the user ID from the JWT token:

```python
async def _check_rate_limit(tool_name: str, estimated_tokens: int = 100) -> None:
    """Check rate limits for the current user and tool."""
    try:
        # Get the access token to extract user ID
        access_token: AccessToken = await get_access_token()
        
        # Extract user ID from token - this could be 'sub', 'user_id', or 'client_id'
        # depending on your JWT structure
        user_id = getattr(access_token, 'sub', None) or \
                 getattr(access_token, 'user_id', None) or \
                 getattr(access_token, 'client_id', 'anonymous')
        
        # Check rate limits
        rate_limit_result = await rate_limiter.check_rate_limit(
            user_id=str(user_id),
            estimated_tokens=estimated_tokens
        )
        
        if rate_limit_result:
            security_logger.warning(
                f"Rate limit exceeded for user {user_id} on tool {tool_name}"
            )
            raise ToolError(
                f"Rate limit exceeded: {rate_limit_result['error']}. "
                f"Retry after {rate_limit_result['retry_after']} seconds.",
                retry_after=rate_limit_result['retry_after']
            )
        
        security_logger.info(f"Rate limit check passed for user {user_id} on {tool_name}")
        
    except ToolError:
        raise  # Re-raise rate limit errors
    except Exception as e:
        # Log but don't fail if rate limiting check fails
        logger.error(f"Rate limit check failed: {e}")
        # Optionally, you could fail closed (deny) or open (allow)
        # For this example, we'll fail open but log the issue
        security_logger.error(f"Rate limit check error for {tool_name}: {e}")
```

### 2. Update Each Tool to Include Rate Limiting

Here's how to update your tools to include both permission and rate limit checks:

```python
@mcp.tool
async def get_customer_info(customer_id: str) -> Dict[str, Any]:
    """Get customer information with validation.

    Args:
        customer_id: Customer ID (5-10 alphanumeric characters, e.g., 'ABC123')

    Returns:
        Customer information including name, status, and last activity
    """
    # Check permissions first (server-side scope validation)
    await _check_tool_permissions("get_customer_info")
    
    # Check rate limits (estimate ~200 tokens for this operation)
    await _check_rate_limit("get_customer_info", estimated_tokens=200)
    
    try:
        request = SecureCustomerRequest(customer_id=customer_id)
        security_logger.info(f"Retrieved customer info for {request.customer_id}")

        return {
            "customer_id": request.customer_id,
            "name": f"Customer {request.customer_id}",
            "status": "active",
            "account_type": "premium",
            "last_activity": datetime.now().isoformat(),
            "contact_info": {
                "email": f"customer{request.customer_id.lower()}@example.com",
                "phone": "+1-555-0123"
            }
        }
    except Exception as e:
        logger.error(f"Customer lookup failed: {e}")
        raise ValueError(f"Invalid customer request: {e}")

@mcp.tool
async def create_support_ticket(
    customer_id: str,
    subject: str,
    description: str,
    priority: str
) -> Dict[str, Any]:
    """Create support ticket with validation.

    Args:
        customer_id: Customer ID (5-10 alphanumeric characters)
        subject: Ticket subject (1-200 characters)
        description: Ticket description (1-2000 characters)
        priority: Priority level ('low', 'normal', 'high', 'urgent')

    Returns:
        Created ticket information with ticket ID and details
    """
    # Check permissions first (server-side scope validation)
    await _check_tool_permissions("create_support_ticket")
    
    # Check rate limits (estimate more tokens for ticket creation due to description)
    estimated_tokens = 100 + len(subject.split()) + len(description.split()) * 2
    await _check_rate_limit("create_support_ticket", estimated_tokens=estimated_tokens)
    
    try:
        request = SecureTicketRequest(
            customer_id=customer_id,
            subject=subject,
            description=description,
            priority=priority
        )

        ticket_id = f"TKT-{int(time.time())}-{customer_id[:3]}"
        security_logger.info(f"Created ticket {ticket_id} for customer {request.customer_id}")

        return {
            "ticket_id": ticket_id,
            "customer_id": request.customer_id,
            "subject": request.subject,
            "description": request.description,
            "priority": request.priority,
            "status": "open",
            "created": datetime.now().isoformat(),
            "estimated_resolution": "24-48 hours" if request.priority in ["high", "urgent"] else "2-5 business days"
        }
    except Exception as e:
        logger.error(f"Ticket creation failed: {e}")
        raise ValueError(f"Invalid ticket request: {e}")

@mcp.tool
async def calculate_account_value(
    customer_id: str,
    amounts: list[float]
) -> Dict[str, Any]:
    """Calculate account value with validation.

    Args:
        customer_id: Customer ID (5-10 alphanumeric characters)
        amounts: List of purchase amounts (1-100 amounts, each 0-1,000,000)

    Returns:
        Account value calculation including total, average, and statistics
    """
    # Check permissions first (server-side scope validation)
    await _check_tool_permissions("calculate_account_value")
    
    # Check rate limits (more tokens for complex calculations)
    estimated_tokens = 300 + len(amounts) * 10
    await _check_rate_limit("calculate_account_value", estimated_tokens=estimated_tokens)
    
    try:
        request = SecureCalculationRequest(
            customer_id=customer_id,
            amounts=amounts
        )

        total = sum(request.amounts)
        average = total / len(request.amounts) if request.amounts else 0
        max_amount = max(request.amounts) if request.amounts else 0
        min_amount = min(request.amounts) if request.amounts else 0

        security_logger.info(f"Calculated account value for customer {request.customer_id}")

        return {
            "customer_id": request.customer_id,
            "calculation": {
                "total": round(total, 2),
                "average": round(average, 2),
                "count": len(request.amounts),
                "max_purchase": round(max_amount, 2),
                "min_purchase": round(min_amount, 2),
                "amounts": request.amounts
            },
            "account_tier": "gold" if total > 50000 else "silver" if total > 10000 else "bronze",
            "calculated_at": datetime.now().isoformat()
        }
    except Exception as e:
        logger.error(f"Calculation failed: {e}")
        raise ValueError(f"Invalid calculation request: {e}")
```

### 3. Alternative: Create a Security Decorator

For cleaner code, you could create a decorator that handles both permission and rate limit checks:

```python
from functools import wraps

def secure_tool(required_scope: str, estimated_tokens: int = 100):
    """Decorator to add security checks to MCP tools."""
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            # Get tool name from function
            tool_name = func.__name__
            
            # Check permissions
            await _check_tool_permissions(tool_name)
            
            # Check rate limits
            await _check_rate_limit(tool_name, estimated_tokens)
            
            # Execute the actual tool
            return await func(*args, **kwargs)
        return wrapper
    return decorator

# Then use it like this:
@mcp.tool
@secure_tool("customer:read", estimated_tokens=200)
async def get_customer_info(customer_id: str) -> Dict[str, Any]:
    """Get customer information with validation."""
    try:
        request = SecureCustomerRequest(customer_id=customer_id)
        security_logger.info(f"Retrieved customer info for {request.customer_id}")
        # ... rest of implementation
```

### 4. Handling Rate Limit Responses

When rate limits are exceeded, the client should receive proper error information:

```python
class RateLimitError(ToolError):
    """Custom error for rate limit violations."""
    def __init__(self, message: str, retry_after: int):
        super().__init__(message)
        self.retry_after = retry_after
        self.error_code = "RATE_LIMIT_EXCEEDED"
```

### 5. Add Rate Limit Status Resource

Add a resource to check current rate limit status:

```python
@mcp.resource("security://rate-limits")
async def get_rate_limit_status() -> Dict[str, Any]:
    """Get current rate limit status for authenticated user."""
    try:
        access_token = await get_access_token()
        user_id = getattr(access_token, 'sub', 'anonymous')
        
        # Get current usage from rate limiter
        usage = await rate_limiter.get_usage_stats(str(user_id))
        
        return {
            "user_id": str(user_id),
            "limits": {
                "requests_per_minute": rate_limiter.requests_per_minute,
                "tokens_per_hour": rate_limiter.token_limit_per_hour
            },
            "current_usage": usage,
            "reset_times": {
                "requests": usage.get('request_reset_time'),
                "tokens": usage.get('token_reset_time')
            }
        }
    except Exception as e:
        return {
            "error": f"Failed to get rate limit status: {e}",
            "status": "unavailable"
        }
```

## Summary of Changes

1. **User Identification**: Extract user ID from JWT token (could be `sub`, `user_id`, or `client_id` claim)
2. **Rate Limit Checks**: Add rate limiting before each tool execution
3. **Token Estimation**: Each tool estimates its token usage based on input complexity
4. **Error Handling**: Proper rate limit errors with retry-after information
5. **Monitoring**: All rate limit events are logged for security monitoring

This implementation ensures that:
- Each user has their own rate limit bucket
- Both request frequency and token usage are tracked
- Clients receive proper retry-after headers when rate limited
- All rate limit events are logged for monitoring
- The system fails gracefully if rate limiting is unavailable