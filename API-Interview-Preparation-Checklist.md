# API Interview Preparation Checklist (Java Backend)

## 1. API Basics
- [ ] Understand what an API is
- [ ] Difference between API, Web Service, and Microservice
- [ ] Learn types of APIs: REST, SOAP, GraphQL, gRPC
- [ ] Learn HTTP methods: GET, POST, PUT, PATCH, DELETE, OPTIONS
- [ ] Learn HTTP status codes: 1xx, 2xx, 3xx, 4xx, 5xx
- [ ] Understand HTTP headers: Content-Type, Accept, Authorization, Cache-Control
- [ ] Query parameters vs Path parameters
- [ ] Understand request and response structure (JSON, XML, form-data, multipart)

## 2. REST API Design Principles
- [ ] Resource naming conventions
- [ ] Versioning (`/v1/`, `/v2/`)
- [ ] Statelessness
- [ ] HATEOAS (optional, advanced)
- [ ] Pagination, filtering, sorting
- [ ] Proper status code usage
- [ ] Idempotency and safe methods
- [ ] API documentation: Swagger/OpenAPI, API Blueprint

## 3. API Security
- [ ] Authentication: Basic Auth, OAuth2, JWT, API Keys, OpenID Connect
- [ ] Authorization and role-based access
- [ ] Secure transport: HTTPS, TLS
- [ ] Rate limiting and throttling
- [ ] CORS (Cross-Origin Resource Sharing)
- [ ] Input validation and sanitization (prevent SQL Injection, XSS, etc.)

## 4. Advanced API Concepts
- [ ] Idempotency tokens
- [ ] Caching strategies:
  - [ ] Client-side caching (ETag, Last-Modified)
  - [ ] Server-side caching (Redis, Memcached)
  - [ ] Reverse proxy caching (NGINX, Varnish)
- [ ] Versioning strategies: URI, header, query param
- [ ] Error handling: consistent error response structures, retry strategies
- [ ] Asynchronous APIs: Webhooks, Event-driven design, Message queues
- [ ] API testing: Unit tests, Integration tests, Postman/RestAssured

## 5. API Development in Java
- [ ] Frameworks: Spring Boot, JAX-RS (Jersey, RESTEasy)
- [ ] Controllers, Services, Repositories
- [ ] Exception handling: `@ControllerAdvice`, custom exceptions
- [ ] Data binding and serialization: Jackson, Gson, XML parsers
- [ ] Validation: `@Valid`, Hibernate Validator, custom validators
- [ ] Swagger/OpenAPI integration (`springdoc-openapi`)
- [ ] Logging: SLF4J, Logback, API request-response logging

## 6. Performance & Scalability
- [ ] Load handling: rate limiting, throttling, circuit breaker
- [ ] Caching: response caching, data caching
- [ ] Pagination and filtering for large datasets
- [ ] Asynchronous processing: `CompletableFuture`, `@Async`, message queues
- [ ] Connection pooling (HikariCP, DB connection management)

## 7. Testing & Monitoring APIs
- [ ] Unit & Integration Testing: JUnit, Mockito, RestAssured
- [ ] Contract Testing: Pact, Spring Cloud Contract
- [ ] API Performance & Load Testing: JMeter, Gatling
- [ ] API Logging & Monitoring: ELK stack, Prometheus/Grafana, Zipkin/Jaeger

## 8. API Versioning & Backward Compatibility
- [ ] Semantic versioning best practices
- [ ] Deprecated endpoints handling
- [ ] Supporting multiple clients

## 9. Microservices & APIs
- [ ] Service communication: synchronous (REST, gRPC) vs asynchronous (Kafka, RabbitMQ)
- [ ] Service Discovery & Load Balancing: Eureka, Consul, Spring Cloud LoadBalancer
- [ ] Gateway APIs: Zuul, Spring Cloud Gateway, Kong
- [ ] Circuit breakers / resilience: Resilience4j, Hystrix

## 10. Real-World API Design Considerations
- [ ] REST vs GraphQL vs gRPC scenarios
- [ ] API rate limiting for high traffic
- [ ] Version upgrades without breaking clients
- [ ] Handling distributed transactions
- [ ] API Security compliance (OWASP Top 10, PCI-DSS for financial APIs)

## 11. Interview-Level Knowledge
- [ ] Explain REST principles with examples
- [ ] How to design scalable APIs
- [ ] How to secure APIs
- [ ] Error handling and edge cases
- [ ] API testing in CI/CD pipelines
- [ ] API performance optimization stories
- [ ] Familiarity with tools: Postman, Swagger, JMeter, Spring Boot Actuator
