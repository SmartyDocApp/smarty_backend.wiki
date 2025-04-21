# Ap-Gateway configuration

## What's inside:
- 1. Server Configuration
  - Basic settings for the Spring Boot server

- 2. Spring Configuration 
  - General settings for the Spring application

- 3. Spring Cloud Gateway Configuration - Gateway-specific settings, including:

- Service Discovery Configuration
- Default filters applied to all routes
- Rate limiting to prevent abuse

- 4. Eureka Configuration 
 - Settings for registering with service discovery

- 5. Circuit Breaker Configuration 
  - Detailed Resilience4j settings for each service

- 6 . Time Limiter Configuration - Timeouts for calls to each service

- 7. JWT Configuration - Secret key for token validation

- 8. Actuator Configuration - Settings for monitoring and observability

## The application.yml file with (AI Generated) comments: 

[application.yml file](https://github.com/SmartyDocApp/smarty_backend/blob/dev/api-gateway/src/main/resources/application.yml)

