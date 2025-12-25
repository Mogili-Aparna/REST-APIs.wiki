# Spring Boot Actuator 
- **Spring Boot Actuator** is an integral part of Spring Boot that provides **production-ready monitoring and management features**.
- It exposes a set of **built-in endpoints** that allow developers to inspect and manage a running application.
- Acts like a **dashboard for a Spring Boot application**, similar to a car dashboard showing speed, fuel, and engine health.
- Helps developers **peek inside a live application** to understand:
  - Application health
  - Runtime metrics
  - System and environment information
- Especially important in **production environments**, where continuous monitoring is critical.
- Developers are responsible for ensuring applications are healthy — Actuator helps fulfill that responsibility.
- Provides **real-time metrics** through endpoints such as:
  - `/actuator/metrics` — CPU usage, memory, database connections, etc.
- Offers insights into both:
  - **System-level metrics** (CPU, memory)
  - **Application-level metrics** (DB connections, request stats)
- Comes **ready out-of-the-box** with minimal configuration.
- Highly **customizable**:
  - Create custom actuator endpoints
  - Modify existing endpoint responses
  - Control endpoint exposure
- Supports **security controls** to restrict who can access actuator endpoints.
- Acts as a powerful tool for **backend engineers and DevOps teams** to monitor application health and behavior.


## Setting Up Spring Boot Actuator 

- **Spring Boot Actuator setup starts with adding a dependency**
  - Open `pom.xml`
  - Add the `spring-boot-starter-actuator` dependency

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
    <version>4.0.1</version>
</dependency>
```
  - ways to find it: use **start.spring.io**
    - Select:
      - Project: Maven (or Gradle)
      - Language: Java
      - Spring Boot version
      - Dependency: Actuator
  - Copy the generated dependency and paste it inside `<dependencies>` in `pom.xml`
  - Or Copy from maven repository from google

- **Reload Maven after adding the dependency**
  - Click the Maven reload icon in IntelliJ
  - Or manually reload Maven from the Maven tool window
  - This downloads and resolves all actuator-related libraries

- **Verify Actuator dependency**
  - Check `External Libraries`
  - You should see Spring Boot Actuator JARs listed there

- **Restart / rebuild the application**
  - Spring Boot will **auto-configure Actuator** after startup
  - No extra configuration is required initially

- **Actuator auto-exposes endpoints**
  - On startup logs, you’ll see:
    - `Exposing 1 endpoint beneath base path '/actuator'`
  - This happens automatically due to **Spring Boot auto-configuration**

- **Access Actuator endpoint**
  - Open browser:
    ```
    http://localhost:8080/actuator
    ```
  - Returns a JSON response listing available actuator endpoints

- **Understanding `/actuator` response**
  - `_links` is the top-level object
  - Contains URLs to available actuator endpoints:
    - `self` → base actuator endpoint
    - `health` → application health endpoint
  - Some endpoints support **path parameters** (e.g., `/actuator/health/{component}`)

- **Health endpoint**
  - `/actuator/health`
  - Provides overall application health status
  - One of the most commonly used actuator endpoints in production

- **Key takeaway**
  - Adding Actuator is as simple as:
    1. Adding the dependency
    2. Restarting the app
  - Spring Boot automatically exposes monitoring endpoints
  - No manual configuration needed for basic usage

## Exposing All Spring Boot Actuator Endpoints 

- **Default Actuator behavior**
  - By default, Spring Boot exposes **only a limited set of actuator endpoints over HTTP**
  - This happens automatically via **Spring Boot auto-configuration**
  - No custom configuration is required to see the default `/actuator` endpoint

- **Why all endpoints are NOT exposed by default**
  - Actuator has **many more endpoints** than what you initially see
  - Some endpoints expose **sensitive information** (environment details, beans, configs, etc.)
  - For **security reasons**, Spring Boot hides most endpoints by default

- **Use case for exposing all endpoints**
  - Useful during:
    - Learning
    - Development
    - Debugging
  - **Not recommended for production** unless carefully restricted

- **Property to expose all actuator endpoints**
  - In `application.properties`:
    ```properties
    management.endpoints.web.exposure.include=*
    ```

- **Equivalent configuration in `application.yml`**
```yaml
  management:
    endpoints:
      web:
        exposure:
          include: '*'
```

* **Important YAML note**

  * `*` **must be wrapped in single quotes**
  * Without quotes, YAML treats `*` as an invalid syntax and causes startup errors

* **Restart required**

  * After adding the configuration, restart the application
  * Spring Boot will re-read the configuration and expose additional endpoints

* **Log output difference**

  * Before exposing all endpoints:

    ```
    Exposing 1 endpoint beneath base path '/actuator'
    ```
  * After exposing all endpoints:

    ```
    Exposing 14 endpoints beneath base path '/actuator'
    ```

* **Verify in browser**

  * Visit:

    ```
    http://localhost:8080/actuator
    ```
  * You’ll now see **many more URLs** listed under `_links`
  * Each link corresponds to a different actuator endpoint

* **What these endpoints provide**

  * Application health
  * Metrics
  * Environment details
  * Beans
  * Mappings
  * Thread dump
  * And more (depending on enabled modules)

* **Production warning ⚠️**

  * Exposing all endpoints in production is **dangerous**
  * Always:
    * Expose only required endpoints
    * Secure actuator endpoints using authentication/authorization
    * Limit network access where possible

* **Key takeaway**

  * Actuator endpoints are:
    * Hidden by default for security
    * Fully customizable via configuration
  * `management.endpoints.web.exposure.include=*` gives full visibility for learning/debugging
  * Use with caution in real-world production environments


## Spring Boot Actuator – Important & Commonly Used Endpoints

When working with **Spring Boot Actuator**, the number of available endpoints can feel overwhelming.  
In real-world applications, however, **only a subset of endpoints are used frequently**.

This section summarizes the **most important and commonly used built-in actuator endpoints**, useful for **revision, interviews, and real projects**.

---

### Key Points

- Spring Boot Actuator provides **many built-in endpoints**
- These endpoints help to:
  - Monitor application health
  - Analyze performance
  - Debug runtime behavior
- Developers can also **create custom actuator endpoints**
- Endpoint usage varies by:
  - Company
  - Architecture
  - Monitoring setup
- The endpoints below are **widely used across the industry**

---

### Commonly Used Actuator Endpoints

| Endpoint | Purpose | Why It’s Important |
|--------|--------|--------------------|
| `/actuator/health` | Shows application health status | Used by load balancers, Kubernetes, monitoring tools |
| `/actuator/info` | Displays application metadata | Shows version, build, Git commit info |
| `/actuator/metrics` | Exposes runtime metrics | Helps analyze performance & behavior |
| `/actuator/loggers` | View & change log levels | Debug production issues without restart |
| `/actuator/beans` | Lists Spring-managed beans | Useful for DI & configuration debugging |
| `/actuator/shutdown` | Gracefully shuts down app | Controlled shutdown (disabled by default) |

---

### Endpoint Details

#### 1. Health Endpoint
- **URL:** `/actuator/health`
- Shows:
  - Overall application status (`UP`, `DOWN`)
  - Database connectivity
  - Disk space
  - Custom health checks
- Commonly used by:
  - Load balancers
  - Kubernetes liveness & readiness probes

---

#### 2. Info Endpoint
- **URL:** `/actuator/info`
- Displays:
  - Application version
  - Git commit hash
  - Build metadata
- Data usually comes from:
  - `application.properties`
  - Build pipelines (CI/CD)

---

#### 3. Metrics Endpoint
- **URL:** `/actuator/metrics`
- Provides:
  - JVM memory usage
  - CPU utilization
  - Thread counts
  - Application-specific metrics
- Often integrated with:
  - Prometheus
  - Grafana
  - Cloud monitoring tools

---

#### 4. Loggers Endpoint
- **URL:** `/actuator/loggers`
- Allows:
  - Viewing current log levels
  - Changing log levels at runtime
- Extremely useful when:
  - Debugging production issues
  - Avoiding application restarts

---

#### 5. Beans Endpoint
- **URL:** `/actuator/beans`
- Shows:
  - All Spring-managed beans
  - Their dependencies
- Helpful for:
  - Debugging dependency injection
  - Understanding application context

---

#### 6. Shutdown Endpoint
- **URL:** `/actuator/shutdown`
- Allows:
  - Graceful application shutdown
- ⚠️ Disabled by default for safety
- Must be explicitly enabled
- Should always be **secured in production**

---

### Important Notes

- Endpoints are listed **roughly by popularity**
- Actual usage depends on:
  - Organization practices
  - Monitoring tools
  - Deployment environment
- Some endpoints expose **sensitive internal data**
- Always:
  - Secure actuator endpoints
  - Expose only required endpoints in production

---

### Key Takeaway

- Spring Boot Actuator provides **production-ready monitoring**
- You do **not** need to expose all endpoints
- Focus mainly on:
  - Health
  - Metrics
  - Logging
- Be cautious and selective, especially in production environments

---