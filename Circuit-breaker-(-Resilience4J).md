# Circuit Breaker Pattern with Resilience4j in API Gateway

## What is a Circuit Breaker?

The Circuit Breaker pattern is a design pattern used in software development to detect failures and prevent them from constantly recurring. It's named after electrical circuit breakers that automatically interrupt electrical flow when a fault is detected.

In a microservices architecture, the Circuit Breaker pattern helps prevent cascade failures by monitoring for failures when calling service dependencies. When the failures reach a certain threshold, the "circuit breaker trips" and all further calls to the failing service return with an error or a fallback response without actually making the call to the failing service.

## How Circuit Breakers Work

A circuit breaker typically operates in three states:

### 1. CLOSED State
- Normal operation
- All calls pass through to the service
- Failures are monitored and counted
- If failures exceed a threshold, the circuit transitions to OPEN state

### 2. OPEN State
- Circuit has tripped
- All requests to the service immediately fail without attempting calls
- After a configured timeout period, the circuit transitions to HALF-OPEN state

### 3. HALF-OPEN State
- Test mode to check if the service has recovered
- A limited number of test requests are allowed through
- If these test requests succeed, the circuit returns to CLOSED state
- If they fail, the circuit returns to OPEN state

## Resilience4j Overview

Resilience4j is a lightweight fault tolerance library designed for functional programming with Java 8 and above. It was inspired by Netflix Hystrix but redesigned for Java 8 with functional programming in mind.

Key features of Resilience4j include:
- Circuit Breaker pattern implementation
- Rate Limiting
- Bulkhead pattern (isolation)
- Automatic retries
- Timeout handling
- Cache support

## Implementation in our API Gateway

### Dependencies

Our API Gateway uses Resilience4j through Spring Cloud Circuit Breaker. The dependency is included in the `pom.xml`:

```xml
<!-- Circuit Breaker - Resilience4j -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-reactor-resilience4j</artifactId>
</dependency>
```

### Configuration

#### YAML Configuration

Our circuit breakers are configured in `application.yml`:

```yaml
resilience4j:
  circuitbreaker:
    instances:
      userServiceCircuitBreaker:
        registerHealthIndicator: true
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        permittedNumberOfCallsInHalfOpenState: 3
        automaticTransitionFromOpenToHalfOpenEnabled: true
        waitDurationInOpenState: 5s
        failureRateThreshold: 50
        eventConsumerBufferSize: 10
      # Similar configurations for other services
      documentServiceCircuitBreaker:
        # ...
      workspaceServiceCircuitBreaker:
        # ...
      chatServiceCircuitBreaker:
        # ...
      authServiceCircuitBreaker:
        # ...
  timelimiter:
    instances:
      userServiceCircuitBreaker:
        timeoutDuration: 5s
      # Other service time limiters...
```

#### Java Configuration

In addition to the YAML configuration, we have programmatic configuration in `GatewayConfig.java`:

```java
@Bean
public Customizer<ReactiveResilience4JCircuitBreakerFactory> defaultCustomizer() {
    CircuitBreakerConfig circuitBreakerConfig = CircuitBreakerConfig.custom()
            .failureRateThreshold(50)
            .waitDurationInOpenState(Duration.ofMillis(1000))
            .slidingWindowSize(10)
            .build();

    TimeLimiterConfig timeLimiterConfig = TimeLimiterConfig.custom()
            .timeoutDuration(Duration.ofSeconds(5))
            .build();

    return factory -> factory.configureDefault(id -> new Resilience4JConfigBuilder(id)
            .circuitBreakerConfig(circuitBreakerConfig)
            .timeLimiterConfig(timeLimiterConfig)
            .build());
}
```

### Route Configuration with Circuit Breakers

Circuit breakers are applied to routes in the Gateway configuration:

```java
@Bean
public RouteLocator customeRouteLocator(RouteLocatorBuilder builder) {
    return builder.routes()
            // User Service Routes
            .route("user-service", r -> r.path("/api/users/**")
                    .filters(f -> f
                            .circuitBreaker(config -> config
                                    .setName("userServiceCircuitBreaker")
                                    .setFallbackUri("forward:/fallback/user-service"))
                            .rewritePath("/api/users/(?<segment>.*)", "/api/users/${segment}"))
                    .uri("lb://user-service"))
            // Other service routes...
            .build();
}
```

### Fallback Handling

When a circuit breaker trips, requests are redirected to dedicated fallback endpoints. Our fallbacks are handled by `FallbackController.java`:

```java
@RestController
@RequestMapping("/fallback")
public class FallbackController {

    @GetMapping("/user-service")
    public Mono<ResponseEntity<Object>> userServiceFallback() {
        Map<String, Object> response = new HashMap<>();
        response.put("status", "error");
        response.put("message", "Le service utilisateur est indisponible. Veuillez réessayer plus tard.");

        return Mono.just(ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE).body(response));
    }

    // Other service fallbacks...
}
```

## Understanding Configuration Parameters

### Key Circuit Breaker Parameters

| Parameter | Description |
|-----------|-------------|
| `registerHealthIndicator` | Registers a health indicator for monitoring |
| `slidingWindowSize` | Number of calls considered for failure calculation |
| `minimumNumberOfCalls` | Minimum calls required before calculating failure rate |
| `permittedNumberOfCallsInHalfOpenState` | Number of calls allowed in half-open state |
| `automaticTransitionFromOpenToHalfOpenEnabled` | Auto transition from open to half-open |
| `waitDurationInOpenState` | Time circuit stays open before testing service |
| `failureRateThreshold` | Percentage of failures that trip circuit (e.g., 50 = 50%) |
| `eventConsumerBufferSize` | Buffer size for circuit breaker events |

### Time Limiter Parameters

| Parameter | Description |
|-----------|-------------|
| `timeoutDuration` | Maximum duration allowed for a call before timing out |

## Monitoring Circuit Breakers

Our circuit breakers expose health and metrics information through Spring Boot Actuator, enabled in the `application.yml`:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"
  endpoint:
    health:
      show-details: always
      probes:
        enabled: true
```

This configuration allows monitoring of circuit breakers through:
- `/actuator/health` - Health status of all circuit breakers
- `/actuator/circuitbreakerevents` - Circuit breaker events (if enabled)
- `/actuator/metrics` - Detailed metrics including circuit breaker statistics

## Best Practices and Recommendations

1. **Customize per Service**: Configure different thresholds for different services based on their specific characteristics and importance.

2. **Appropriate Thresholds**: Set failure rate thresholds that make sense for each service - critical services might need lower thresholds.

3. **Meaningful Fallbacks**: Always provide useful fallback responses that help users understand what's happening.

4. **Timeout Configuration**: Set appropriate timeouts that balance between user experience and allowing services enough time to respond.

5. **Monitor and Adjust**: Regularly review circuit breaker metrics and adjust configurations as needed.

6. **Test Failure Scenarios**: Actively test how your system behaves when circuits open by simulating service failures.

7. **Consider Rate Limiting**: Combine circuit breakers with rate limiters for comprehensive protection against overload.

## Conclusion

The Circuit Breaker pattern implemented with Resilience4j in our API Gateway provides crucial stability for our microservices architecture. By detecting service failures and providing fallback responses, we prevent cascading failures and ensure a more resilient system.

Our implementation uses a combination of YAML configuration and Java-based configuration to provide flexible, robust circuit breaking capabilities with appropriate fallbacks for each service.

This pattern is essential for building reliable distributed systems that gracefully handle the inevitable failures in a complex microservices landscape.
