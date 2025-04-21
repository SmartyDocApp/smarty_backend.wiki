# Fallbacks in an API Gateway
## Definition
A fallback in the context of an API Gateway is a resilience mechanism that defines alternative behavior when a service call fails.
## How It Works
This system maintains operation in a degraded mode rather than causing a complete failure. When a microservice call cannot succeed, the fallback activates and executes predefined logic.

## Types of Alternative Responses

- Return of default data
- Use of cache
- Redirection to a secondary service
- Provision of a simplified response
- Display of a user-friendly error message

## Technical Implementation
Implementation typically occurs via specialized libraries such as Resilience4j or Spring Cloud Circuit Breaker, which allow these backup behaviors to be defined.

## Integration with Other Patterns
Fallbacks are part of an ecosystem of resilience patterns that also includes:

- Circuit breakers (to avoid calls to failing services)
- Timeouts (to limit waiting time)
- Retries (to retry failed calls)

## Benefits

- Improved user experience
- Increased system availability
- Graceful degradation of features
- Reduced impact of individual service failures

----------------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------------

# In My Project
## Why using it :
If the client tries to get things that user-service manage but the service doesn't work, the client can have a clear message and not a single blank page for example.

## Example in code:
<img width="812" alt="Capture d’écran 2025-04-21 à 09 40 38" src="https://github.com/user-attachments/assets/e8b81d6b-9340-4b3b-87b4-81c316d780f6" />
