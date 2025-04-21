# Circuit Breaker Pattern with Resilience4j in API Gateway

## What is a Circuit Breaker?

The Circuit Breaker pattern is a design pattern used in modern software development to prevent cascading failures in distributed systems like microservices architectures. It's named after electrical circuit breakers which protect electrical circuits from damage by automatically interrupting the flow of electricity when a fault is detected.

In software terms, a circuit breaker monitors calls to external systems and services. If a service becomes slow or unresponsive, the circuit breaker "trips" and prevents further calls to that failing service for a specified period, allowing it time to recover.

## Why Use Circuit Breakers?

In a microservices architecture, services communicate with each other over the network. These communications can fail for various reasons:
- Network issues
- Service unavailability 
- Resource exhaustion
- Long response times

Without circuit breakers, these issues can lead to:
1. **Cascading Failures**: When one service fails, it can bring down dependent services
2. **Resource Wastage**: Continuously trying to reach unavailable services wastes system resources
3. **Degraded User Experience**: Users experience timeouts and errors
4. **System Overload**: Failed services get overwhelmed with retry attempts, making recovery harder

## Circuit Breaker States

A circuit breaker typically operates in three states:

1. **CLOSED**: The normal state where requests pass through to the service. Failures are monitored and counted.

2. **OPEN**: When failure thresholds are exceeded, the circuit breaker transitions to this state. Requests to the failing service are rejected immediately without attempting to call the service. This gives the failing service time to recover.

3. **HALF-OPEN**: After a specified waiting time in the OPEN state, the circuit breaker allows a limited number of test requests to pass through. If these requests succeed, the circuit breaker returns to the CLOSED state. If they fail, it returns to the OPEN state for another waiting period.

## Resilience4j in API Gateway

[Resilience4j](https://resilience4j.readme.io/) is a lightweight fault tolerance library designed for Java 8 and functional programming. It's inspired by Netflix Hystrix but designed to be more lightweight and modular.

### Implementation in API Gateway

For our SGDI project's API Gateway, Resilience4j is used to protect downstream services and ensure the overall system remains operational even when some services fail.

### Basic Configuration

Here's how Resilience4j Circuit Breaker is configured in our API Gateway:

```yaml
resilience4j:
  circuitbreaker:
    instances:
      defaultCircuitBreaker:
        registerHealthIndicator: true
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 10000
        permittedNumberOfCallsInHalfOpenState: 3
        automaticTransitionFromOpenToHalfOpenEnabled: true
      documentServiceCircuitBreaker:
        registerHealthIndicator: true
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 5000
        permittedNumberOfCallsInHalfOpenState: 3
        automaticTransitionFromOpenToHalfOpenEnabled: true
```

### Understanding The Configuration Parameters

- **registerHealthIndicator**: Registers a health indicator for the circuit breaker
- **slidingWindowType**: Type of sliding window (COUNT_BASED or TIME_BASED)
- **slidingWindowSize**: Size of the sliding window used to record the outcome of calls
- **failureRateThreshold**: Percentage of failed calls that will trip the circuit (e.g., 50 = 50%)
- **waitDurationInOpenState**: Time (in ms) the circuit stays open before attempting to test the service
- **permittedNumberOfCallsInHalfOpenState**: Number of calls allowed when in half-open state
- **automaticTransitionFromOpenToHalfOpenEnabled**: Enables automatic transition from open to half-open

### Java Configuration Example

Here's how we implement circuit breakers in our API Gateway:

```java
@Configuration
public class CircuitBreakerConfig {

    @Bean
    public Customizer<Resilience4JCircuitBreakerFactory> defaultCustomizer() {
        return factory -> factory.configureDefault(id -> new Resilience4JConfigBuilder(id)
                .circuitBreakerConfig(io.github.resilience4j.circuitbreaker.CircuitBreakerConfig.custom()
                        .slidingWindowSize(10)
                        .failureRateThreshold(50)
                        .waitDurationInOpenState(Duration.ofSeconds(10))
                        .permittedNumberOfCallsInHalfOpenState(3)
                        .build())
                .timeLimiterConfig(TimeLimiterConfig.custom()
                        .timeoutDuration(Duration.ofSeconds(3))
                        .build())
                .build());
    }
    
    @Bean
    public Customizer<Resilience4JCircuitBreakerFactory> specificCustomizer() {
        return factory -> factory.configure(builder -> builder
                .circuitBreakerConfig(io.github.resilience4j.circuitbreaker.CircuitBreakerConfig.custom()
                        .slidingWindowSize(10)
                        .failureRateThreshold(40)
                        .waitDurationInOpenState(Duration.ofSeconds(5))
                        .permittedNumberOfCallsInHalfOpenState(2)
                        .build())
                .timeLimiterConfig(TimeLimiterConfig.custom()
                        .timeoutDuration(Duration.ofSeconds(2))
                        .build()),
                "documentServiceCircuitBreaker", "workspaceServiceCircuitBreaker");
    }
}
```

### Using Circuit Breakers in Route Configuration

In our Spring Cloud Gateway implementation, circuit breakers are applied to routes:

```java
@Configuration
public class GatewayRouteConfig {

    @Bean
    public RouteLocator routeLocator(RouteLocatorBuilder builder, CircuitBreakerFactory circuitBreakerFactory) {
        return builder.routes()
                .route("document-service", r -> r.path("/api/documents/**")
                        .filters(f -> f.circuitBreaker(config -> config
                                .setName("documentServiceCircuitBreaker")
                                .setFallbackUri("forward:/fallback/documents")))
                        .uri("lb://sgdi-document-service"))
                .route("workspace-service", r -> r.path("/api/workspaces/**")
                        .filters(f -> f.circuitBreaker(config -> config
                                .setName("workspaceServiceCircuitBreaker") 
                                .setFallbackUri("forward:/fallback/workspaces")))
                        .uri("lb://sgdi-workspace-service"))
                .build();
    }
    
    @RestController
    @RequestMapping("/fallback")
    public class FallbackController {
    
        @GetMapping("/documents")
        public ResponseEntity<Map<String, String>> documentServiceFallback() {
            Map<String, String> response = new HashMap<>();
            response.put("status", "error");
            response.put("message", "Document service is currently unavailable. Please try again later.");
            return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE).body(response);
        }
        
        @GetMapping("/workspaces")
        public ResponseEntity<Map<String, String>> workspaceServiceFallback() {
            Map<String, String> response = new HashMap<>();
            response.put("status", "error");
            response.put("message", "Workspace service is currently unavailable. Please try again later.");
            return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE).body(response);
        }
    }
}
```

## Monitoring Circuit Breakers

Resilience4j provides integration with Spring Boot Actuator for monitoring:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,circuitbreakers,circuitbreakerevents
  endpoint:
    health:
      show-details: always
  health:
    circuitbreakers:
      enabled: true
```

This configuration exposes endpoints to check circuit breaker status:
- `/actuator/circuitbreakers`: Lists all circuit breakers and their states
- `/actuator/circuitbreakerevents`: Shows circuit breaker events (state transitions, failures, etc.)

## Best Practices

1. **Customize per Service**: Configure different circuit breaker settings for different services based on their characteristics
2. **Set Appropriate Thresholds**: Choose failure thresholds and window sizes based on service reliability and importance
3. **Implement Fallbacks**: Always provide meaningful fallbacks for degraded functionality
4. **Monitor and Adjust**: Regularly review circuit breaker metrics and adjust configurations as needed
5. **Test Failure Scenarios**: Actively test how your system behaves when circuits open

## Conclusion

By implementing circuit breakers with Resilience4j in our API Gateway, we achieve greater system resilience. The API Gateway acts as a protective layer, intelligently routing requests and preventing cascading failures. Circuit breakers help our microservices architecture maintain stability and responsiveness even when individual services experience issues.

This pattern is essential for building robust distributed systems that can gracefully handle the inherent challenges of microservices communication.
