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

## Spring Boot Actuator – Health Endpoint (In-Depth)

The **Health endpoint** is one of the **most important and most frequently used** actuator endpoints in real-world Spring Boot applications.

It is especially critical in **production environments**, where applications must be continuously monitored for uptime, availability, and failures.

---

### Why the Health Endpoint Matters

- Provides **basic and detailed health information** about the application
- Widely used by:
  - Infrastructure teams
  - DevOps / SRE teams
  - Load balancers
  - Kubernetes (liveness &amp; readiness probes)
- Helps determine:
  - Whether the application is running
  - Whether dependent components (DB, disk, etc.) are healthy

---

### Default Health Endpoint Behavior

**Endpoint URL**
`/actuator/health`
**Default Response**
```json
{
  "status": "UP"
}

#### Meaning 
 * UP → Application is running normally
 * DOWN → Application is not healthy or unavailable
 * By default **only minimal information is shown for security reasons.**
### Enhancing the Health Endpoint (Show Details)
 Spring Boot allows you to expose **detailed health information** using configuration.

#### YAML Configuration

```yaml
management:
  endpoint:
    health:
      show-details: "always"
```

####application.properties Equivalent
`management.endpoint.health.show-details=always`

⚠️ **Important** 
 * Note the singular keyword: `endpoint`, not `endpoints`
 * Application restart is required for changes to take effect

### Detailed Health Endpoint Response
After enabling details, the response becomes much richer.
#### Example Response Structure
```json
{
  "status": "UP",
  "components": {
    "db": {
      "status": "UP",
      "details": {
        "database": "H2",
        "validationQuery": "isValid()"
      }
    },
    "diskSpace": {
      "status": "UP",
      "details": {
        "total": 50000000000,
        "free": 32000000000,
        "threshold": 10485760,
        "path": "/project/path",
        "exists": true
      }
    },
    "ping": {
      "status": "UP"
    },
    "ssl": {
      "status": "UP"
    }
  }
}
```
### Understanding Health Status Values
Each component can have one of the following statuses:

|Status | Meaning|
|-- | --|
|UP | Component is functioning correctly|
|DOWN | Component is unavailable or failing|
|UNKNOWN | Health could not be determined|
|OUT_OF_SERVICE | Component intentionally unavailable|
|MAINTENANCE | Component under maintenance|

Actuator detects these automatically from:
   * pom.xml dependencies
   * Application configuration

###Database Health Example
  If your app uses:
   * **H2 DB** → Health shows `H2`
   * **MySQL DB ** → Health shows `MySQL`
   * **PostgreSQL DB** → Health shows `PostgreSQL`

Spring Boot knows this based on:
   * JDBC driver dependency
   * DataSource configuration

---
### Controlling Visibility of Health Details
You can control **who sees detailed health information**:
 ####Options 
```yaml
management:
  endpoint:
    health:
      show-details: never
```
* Default behavior
* Only shows `UP`/ `DOWN`

```yaml 
management:
  endpoint:
    health:
      show-details: always
```
* Shows full details (development only)

```yaml
management:
  endpoint:
    health:
      show-details: when-authorized
```
* Shows details only to authenticated users
* Recommended for production
--
### Production Best Practices
* ✅ Use `/actuator/health` for monitoring
* ✅ Keep detailed info hidden in production
* ❌ Never expose sensitive details publicly
* 🔒 Secure actuator endpoints with authentication
* ☁️ Integrate with Kubernetes / cloud monitoring

--

### Official Documentation<
* Spring Boot Health Endpoint Docs:`https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html#actuator.endpoints.health`
---
### Key Takeaways
* Health endpoint is **critical for production readiness**
* Default response is minimal for security
* Detailed component-level health is configurable
* Automatically adapts to app dependencies
* Should always be secured in real deployments

---

## Spring Boot Actuator – Info Endpoint

The **Info endpoint** is another important Actuator endpoint used to expose **application-related metadata**.

It is commonly used to share:
- Application name
- Description
- Version
- Build or Git information
- Any custom metadata useful for developers or operators

---

### Info Endpoint URL

```

/actuator/info

```

---

### Default Behavior

By default, when you access the info endpoint:

```json
{}
````

* The response is an **empty JSON object**
* This is expected behavior
* Spring Boot does **not expose any info automatically** for security and cleanliness

---

### What Is the Info Endpoint?

* Provides **miscellaneous application information**
* Information can be:

  * **Static** (defined in config files)
  * **Dynamic** (generated programmatically)
* Useful for:

  * Version tracking
  * Build metadata
  * Git commit details
  * Environment identification

---

### Adding Static Information (YAML)

* You can expose static info by adding properties to `application.yml`.

#### Example Configuration

```yaml
info:
  app:
    name: My New App
    description: App built by us
    version: 1.0.0
```
* or by application.properties:

```
info.app.name=MyNewApp
info.app.description=App built by us
info.app.version=1.0.0
```

---

### Enabling the Info Endpoint

Even after adding info properties, the endpoint will still be empty **unless explicitly enabled**.

#### Enable Info Endpoint 

```yaml
management:
  info:
    env:
      enabled: true
```

or

```
management.info.env.enabled=true
```

> This tells Spring Boot to expose `info.*` properties via the actuator.

---

### Resulting Response

After restarting the application and hitting `/actuator/info`, you will see:

```json
{
  "app": {
    "name": "My New App",
    "description": "App built by us",
    "version": "1.0.0"
  }
}
```

---
#### Different Ways of Enabling info endpoints :
* Enable all default contributors -> `management.info.defaults.enabled=true` 

the above stmt Enables:
1. info.*
1. env
1. java
1. os
1. build info, etc.

* Enable only app info -> `management.info.app.enabled=true`
 `enables only app configured using info.app.* properties`
* Enable all app env or java or os environment settings ->  `management.info.env.enabled=true`

---
## Key Points to Remember

* `/actuator/info` is **empty by default**
* You must:

  1. Add `info.*` properties
  2. Enable info exposure via `management.info.env.enabled`
* Info endpoint is ideal for:
  * Version visibility
  * Deployment verification
  * Environment awareness

---

## Best Practices

* ✅ Use for **non-sensitive metadata**
* ❌ Do NOT expose secrets or credentials
* 🔒 Secure actuator endpoints in production
* 📦 Often paired with:

  * Git info
  * Build info
  * CI/CD metadata

---

## Typical Production Use Cases

* Confirm deployed version
* Validate correct environment (dev / qa / prod)
* Debug deployment mismatches
* Support and operations visibility

---

## Spring Boot Actuator – Metrics Endpoint

The **Metrics endpoint** is one of the **most powerful features** provided by Spring Boot Actuator.  
It gives a **real-time view** into both **system-level** and **application-level** metrics, helping you understand how your application is behaving while it is running.

---

### Why Metrics Are Important

The metrics endpoint helps you monitor:

- Application performance
- JVM health and memory usage
- CPU usage (process & system)
- Disk space
- HTTP request statistics
- Database connection usage
- Thread pools and executors
- Server sessions (e.g., Tomcat)

This endpoint is heavily used in:
- Production monitoring
- Performance tuning
- Capacity planning
- Debugging runtime issues

---

### Metrics Endpoints Overview

Spring Boot exposes **two related endpoints** for metrics:

#### 1️⃣ List All Available Metrics

**Endpoint**
```

/actuator/metrics

````

**Purpose**
- Returns a list of **all metric names** available in the application
- Does NOT return metric values

**Example Response (simplified)**
```json
{
  "names": [
    "application.started.time",
    "disk.free",
    "disk.total",
    "executor.active",
    "http.server.requests",
    "jvm.buffer.count",
    "jvm.buffer.memory.used",
    "jvm.classes.loaded",
    "jvm.memory.used",
    "process.cpu.usage",
    "system.cpu.count",
    "system.cpu.usage",
    "tomcat.sessions.active.current"
  ]
}
````

This endpoint acts as a **catalog of metrics**.

---

#### 2️⃣ View a Specific Metric

**Endpoint**

```
/actuator/metrics/{metric-name}
```

* `{metric-name}` must come from `/actuator/metrics`
* Returns detailed information for that specific metric

---

### Example: Disk Free Space

**Request**

```
/actuator/metrics/disk.free
```

**Response**

```json
{
  "name": "disk.free",
  "description": "Usable space for path",
  "baseUnit": "bytes",
  "measurements": [
    {
      "statistic": "VALUE",
      "value": 3.2E10
    }
  ],
  "availableTags": [
    {
      "tag": "path",
      "values": ["/project/path"]
    }
  ]
}
```

#### Explanation

* **description** → What the metric represents
* **baseUnit** → Unit of measurement (bytes)
* **value** → Current metric value
* **tags** → Additional context (e.g., path)

---

### Commonly Used Metrics

#### Disk Metrics

* `disk.free`
* `disk.total`

#### HTTP Metrics

* `http.server.requests`

  * Tracks request count, response times, status codes

#### JVM Metrics

* `jvm.memory.used`
* `jvm.memory.max`
* `jvm.memory.committed`
* `jvm.classes.loaded`
* `jvm.classes.unloaded`
* `jvm.buffer.count`
* `jvm.buffer.memory.used`

#### CPU Metrics

* `process.cpu.usage`
* `process.cpu.time`
* `system.cpu.usage`
* `system.cpu.count`

#### Server Metrics

* `tomcat.sessions.active.current`
* `executor.active`

---

### Example: JVM Information

**Request**

```
/actuator/metrics/jvm.info
```

**Response Highlights**

* JVM vendor (e.g., Oracle)
* Runtime name
* JVM version

Useful for verifying runtime environments across servers.

---

### Example: CPU Usage

**Process CPU Usage**

```
/actuator/metrics/process.cpu.usage
```

* Shows CPU usage of the JVM process
* Example: `0.09` → ~9% CPU usage

**System CPU Usage**

```
/actuator/metrics/system.cpu.usage
```

* Shows total CPU usage of the system

---

### How Metrics Are Used in Practice

* Performance monitoring dashboards
* Alerts (CPU spikes, memory leaks)
* Autoscaling decisions
* Debugging slow APIs
* JVM tuning

Metrics are often consumed by:

* Prometheus
* Grafana
* Datadog
* New Relic
* Cloud monitoring tools

---

### Key Takeaways

* `/actuator/metrics` → Lists all available metrics
* `/actuator/metrics/{name}` → Shows metric details
* Metrics are **real-time**
* Covers JVM, CPU, disk, HTTP, database, and server stats
* Critical for production-grade monitoring

---

> Metrics endpoint gives you a **live dashboard of your application’s internals** — from JVM memory to CPU usage to HTTP traffic.

```
/actuator/metrics
/actuator/metrics/{metric-name}
```
Use it wisely, secure it in production, and integrate it with monitoring tools.

---

## Spring Boot Actuator – Loggers Endpoint

The **Loggers endpoint** is one of the most **practical and production-critical** actuator endpoints.  
It allows you to **view and change logging levels dynamically**, **without restarting** the application.

---

### Why the Loggers Endpoint Matters

In a **production-grade environment**:

- Restarting an application causes **downtime**
- Downtime can impact:
  - Users
  - Dependent services (especially in microservices)
  - Business revenue
- Logging misconfigurations (e.g. DEBUG enabled in prod) are common

The **Loggers endpoint solves this problem** by letting you adjust logging levels **at runtime**.

---

### Loggers Endpoints Overview

Actuator exposes **two logger-related endpoints**:

#### 1️⃣ View All Logger Configurations

**Endpoint**
```
/actuator/loggers

```

**Purpose**
- Shows all configured loggers
- Displays available logging levels
- Shows current effective logging levels for each package

---

#### Available Logging Levels

| Level  | Description |
|------|------------|
| `OFF`   | No logging |
| `ERROR` | Serious failures only |
| `WARN`  | Potential problems |
| `INFO`  | General application flow |
| `DEBUG` | Detailed debugging information |
| `TRACE` | Most detailed logs (method-level) |

---

#### Example Use Cases

- `INFO` → Startup logs, user actions
- `DEBUG` → Troubleshooting logic issues
- `TRACE` → Deep debugging (very verbose)
- `ERROR` → Failures only

---

### Viewing Logger Levels for a Specific Package

#### 2️⃣ View Logger Configuration by Name

**Endpoint**
```
/actuator/loggers/{logger-name}

```

#### Example
```
/actuator/loggers/com.app.ecom

```

**Response**
```json
{
  "configuredLevel": null,
  "effectiveLevel": "INFO"
}
````

#### Meaning

* `configuredLevel` → Explicitly set level (if any)
* `effectiveLevel` → Actual logging level being used

---

### Changing Logging Levels Dynamically

You can **change logging levels at runtime** using a `POST` request.

### Endpoint

```
POST /actuator/loggers/{logger-name}
```

#### Request Body

```json
{
  "configuredLevel": "DEBUG"
}
```

#### Example (Postman)

* Method: `POST`
* URL:

```
/actuator/loggers/com.app.ecom
```

* Body:

```json
{
  "configuredLevel": "DEBUG"
}
```

### Response

* `204 No Content` → Update successful

---

### Verifying the Change

After updating:

```
/actuator/loggers/com.app.ecom
```

**Updated Response**

```json
{
  "configuredLevel": "DEBUG",
  "effectiveLevel": "DEBUG"
}
```

✔ Logging level updated
✔ No application restart
✔ No downtime

---

### Why This Is Extremely Useful in Production

#### Real-World Scenarios

* 🔍 Enable DEBUG temporarily to investigate an issue
* 🚫 Disable DEBUG accidentally enabled in production
* ⚡ Debug live issues without redeploying
* 🔄 Switch logging back to INFO after investigation

#### Especially Important For:

* Microservices architectures
* High-traffic applications
* Distributed systems

---

### Logs Explained (Quick Recap)

Logs show **what is happening inside your application**:

Examples:

* Application startup
* Server initialization
* Endpoint exposure
* Errors and warnings
* Business flow messages

The **logging level controls log granularity**:

* `TRACE` → Everything
* `DEBUG` → Detailed flow
* `INFO` → Normal flow
* `ERROR` → Failures only

---

### Production Best Practices

* 🔒 Secure `/actuator/loggers`
* ❌ Do NOT expose publicly
* ⚠ Avoid TRACE/DEBUG for long periods in production
* ✅ Use dynamically for temporary debugging
* 🔄 Reset logging levels after issue resolution

---

### Key Takeaways

* Loggers endpoint enables **runtime log level changes**
* Prevents downtime in production
* Essential for live debugging
* Supports fine-grained package-level control
* One of the **most valuable actuator endpoints**

---

### 

```
GET  /actuator/loggers
GET  /actuator/loggers/{package}
POST /actuator/loggers/{package}
```

Use it to **debug production issues safely and dynamically** without restarting your app.

---

## Spring Boot Actuator – Beans Endpoint

The **Beans endpoint** in Spring Boot Actuator provides **deep visibility into the internal structure** of your application by exposing **all Spring-managed beans** and their relationships.

This endpoint is extremely useful for **debugging, understanding application composition, and dependency analysis**, but it must be handled carefully due to **security concerns**.

---

### What Is the Beans Endpoint?

**Endpoint URL**
`/actuator/beans`
**Purpose**
- Displays **all Spring beans** created in the application context
- Helps understand:
  - Application structure
  - Bean scopes
  - Dependencies between components
  - Auto-configured vs custom beans

---

### Why Beans Matter in Spring Boot

In a Spring Boot application:
- Controllers, Services, Repositories → **Beans**
- Auto-configured infrastructure components → **Beans**
- Dependencies between components are managed by Spring’s IoC container

The Beans endpoint lets you **inspect all of this at runtime**.

---

### Beans Endpoint Response Overview

The response is a **large JSON object** (often hundreds of beans).

#### Top-Level Structure

```json
{
  "contexts": {
    "application": {
      "beans": {
        "orderController": { ... },
        "cartController": { ... }
      }
    }
  }
}
```
### Key Sections Explained
#### 1️⃣ Contexts
Represents application contexts
* Usually contains:application (main application context)
* Application name appears here (e.g. ecom-application)
#### 2️⃣ Beans
Each bean entry contains detailed metadata.
#### Common Bean Attributes

|Field | Description|
|-- | --|
|aliases | Alternative names for the bean|
|scope | Bean scope (singleton, prototype, etc.)|
|type | Fully qualified class name|
|resource | Path to the bean’s source|
|dependencies | Other beans this bean depends on |

--

### Understanding Bean Scopes

#### Singleton (Most Common)
* Only **one instance** per application context
* Default scope in Spring
#### Prototype 
* New instance created **every time** the bean is requested

- Other scopes may exist if custom-defined.

Example: Custom Controller Bean OrderController Bean `orderController`: 

```json {
  "aliases": [],
  "scope": "singleton",
  "type": "com.app.ecom.controller.OrderController",
  "resource": "file:/.../OrderController.class",
  "dependencies": [
    "orderService"
  ]
}
```

Meaning
Bean name: orderController
Scope: Singleton
Depends on: orderService
Source: Local classpath file
Inspecting Services and Repositories
You can search within the JSON for:Controller , Service ,Repository

Example: Repository Bean

```json 
userRepository: {
  "scope": "singleton",
  "type": "com.app.ecom.repository.UserRepository",
  "resource": "defined in @EnableJpaRepositories",
  "dependencies": [ ... ]
}
```

### Auto-Configured Beans
Many beans come from:
* org.springframework.boot.autoconfigure
* Spring Boot starters
* Actuator dependencies
These beans:Are **not explicitly written by you** 
Are injected automatically to support:
* Web server 
* Database
* Security
* Metrics
* Health checks

### Why the Beans Endpoint Is Sensitive
The endpoint reveals:
Internal application structure
package names
Class paths
Dependency graph
⚠️ **Security Risk**
Attackers can understand your architecture
Sensitive internals are exposed
Production Security Best Practices
❌ Do NOT expose all actuator endpoints publicly
Avoid:
```yaml 
management:
  endpoints:
    web:
      exposure:
        include: "*"
```

✅ Expose Only What You Need
Example: Expose only beans
```yaml 
management:
  endpoints:
    web:
      exposure:
        include: beans
```
### Secure Actuator Endpoints
* Use Spring Security
* Restrict access to internal teams
* Disable in public environments if not required
### When to Use the Beans Endpoint
✅ Debug dependency injection issues
✅ Understand auto-configuration behavior
✅ Explore Spring Boot internals
❌ Never expose publicly in production

### Key Takeaways
* Beans endpoint shows **all Spring-managed beans**
* Useful for debugging and learning
* Reveals scopes, dependencies, and source paths
* Extremely sensitive information
* Must be secured or restricted in production

TL;DR `/actuator/beans`
* Powerful for debugging
* Dangerous if exposed publicly
* Always secure in production

--

## Spring Boot Actuator – Shutdown Endpoint

The **Shutdown endpoint** is a built-in Spring Boot Actuator endpoint that allows your application to be **gracefully shut down** via an HTTP request.

This endpoint is powerful, **dangerous if misused**, and must be handled with extreme care—especially in production environments.

---

### What Is the Shutdown Endpoint?

**Endpoint URL**
```
/actuator/shutdown
````

**Purpose**
- Gracefully terminates the application
- Ensures:
  - Ongoing requests are completed
  - Resources are released properly
  - Application shuts down cleanly

---

### What Does “Graceful Shutdown” Mean?

#### ❌ Abrupt Shutdown
- Happens when you:
  - Stop the app from IDE
  - Kill the process
- Problems:
  - Active requests are terminated
  - Data inconsistency
  - Poor user experience

#### ✅ Graceful Shutdown
- Completes:
  - Active HTTP requests
  - Background tasks
  - Cleanup operations
- Then shuts down safely

The shutdown actuator endpoint **always aims for graceful shutdown**.

---

### Why Use a Shutdown Endpoint?

- Allows **external systems** to control application lifecycle
- Useful in:
  - CI/CD pipelines
  - Infrastructure orchestration
  - Maintenance windows
- No need to manually access servers or restart processes

---

### Default Behavior

- ❌ **Disabled by default**
- ❌ Not visible under `/actuator`
- ❌ Cannot be triggered accidentally

This is intentional due to **security risks**.

---

### Enabling the Shutdown Endpoint

#### YAML Configuration

```yaml
management:
  endpoint:
    shutdown:
      enabled: true
````

#### application.properties Equivalent

```properties
management.endpoint.shutdown.enabled=true
```

⚠️ **Note**

* `endpoint` is **singular**
* Restart the application for changes to take effect

---

### Accessing the Shutdown Endpoint

#### ❌ Browser (GET request)

```
GET /actuator/shutdown
```

**Result**

* Method Not Allowed
* GET is intentionally blocked

---

#### ✅ Correct Way: POST Request

Shutdown endpoint **only supports POST**.

##### Example (Postman / API Client)

```
POST /actuator/shutdown
```

* No request body required

##### Response

```json
{
  "message": "Shutting down, bye..."
}
```

* HTTP Status: **200 OK**

---

### What Happens Internally During Shutdown?

Application logs will show:

```
Commencing graceful shutdown
Waiting for active requests to complete
Graceful shutdown complete
Closing EntityManagerFactory
```

This confirms:

* Active requests finished
* Resources closed
* App terminated cleanly

---

### Explicitly Enabling Graceful Shutdown

Although Actuator shutdown is graceful by default, you can explicitly configure it.

#### YAML

```yaml
server:
  shutdown: graceful
```

#### application.properties

```properties
server.shutdown=graceful
```

This ensures **all shutdowns** (not just actuator-based) are graceful.

---

### Security Risks ⚠️

The shutdown endpoint is **extremely sensitive**.

#### Why It’s Dangerous

* Anyone with access can:

  * Shut down your production application
  * Cause downtime
  * Create outages

---

### Production Best Practices

✅ Enable shutdown **only if required**
✅ Restrict access using Spring Security
✅ Expose only to:

* Internal IPs
* Admin networks
* Trusted systems

❌ Never expose publicly
❌ Never allow unauthenticated access

---

### Recommended Exposure Configuration

Instead of exposing all endpoints:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: shutdown
```

Combine with authentication & authorization.

---

### When Should You Use It?

✔ Controlled maintenance
✔ DevOps automation
✔ Cloud orchestration
❌ Public-facing APIs
❌ Unsecured environments

---

### Key Takeaways

* Shutdown endpoint enables **graceful application termination**
* Disabled by default for security reasons
* Requires **POST request**
* Must be heavily secured in production
* Extremely useful when used responsibly

---

### TL;DR

```
POST /actuator/shutdown
```

* Powerful ✔
* Graceful ✔
* Dangerous if unsecured ❌
* Always protect in production 🔒


--
## Spring Boot Actuator – Exposing Endpoints (Best Practices)

When working with **Spring Boot Actuator**, controlling **which endpoints are exposed** is extremely important—especially in **production environments**.

While exposing all endpoints may be useful for **learning and development**, it is **not recommended for production**.

---

### Exposing All Endpoints (Development Only)

Example configuration often used during learning:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"
```
#### What This Does
Exposes **all actuator endpoints** over HTTP
Useful for:
* Learning
* Debugging
* Exploring actuator features
⚠️ **Not recommended for production**
* Actuator endpoints may expose **sensitive internal information**.
* Exposing Specific Endpoints (Recommended)
* Instead of exposing everything, expose **only what you need**.
#### Expose a Single Endpoint (e.g., `beans`)
```yaml 
management:
  endpoints:
    web:
      exposure:
        include: beans
```
After restart:
`/actuator/beans` → available
Other endpoints → not exposed
#### Expose Multiple Endpoints 
You can expose multiple endpoints using a comma-separated list.
```yaml 
management:
  endpoints:
    web:
      exposure:
        include: beans,health
```
This exposes:`/actuator/beans` and `/actuator/health` And **nothing else**.
Why You Should NOT Expose All Endpoints in Production
Actuator endpoints can reveal:
* Application internals
* Bean definitions &amp; dependencies
* Metrics (CPU, memory, DB connections)
* Environment variables
* Application structure
This information can be **dangerous if exposed publicly**.
Security Recommendations 🔒
In production:
✅ Expose **only required endpoints**
✅ Restrict access to:
Internal IPs
Admin networks
Trusted systems
✅ Secure endpoints using:
Spring Security
Authentication &amp; authorization
❌ Never expose actuator endpoints publicly
--
### Learning vs Production

|Environment | Recommendation|
|-- | --|
|Development | Expose all endpoints (*)|
|Testing | Expose selected endpoints|
|Production | Minimal endpoints + security|

### Official Spring Boot Actuator Documentation
Always refer to the official documentation for:
* Latest features
* Security updates
* Configuration changes
📘 **Actuator REST API Docs**
`https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html`

From here, you can explore:beans,env,health,metrics,loggers,shutdown and more

### Key Takeaways
Actuator endpoints are powerful but sensitive
Never expose everything in production
Expose only what your application truly needs
Always secure actuator endpoints
Use official docs as your long-term reference

### TL;DR
# Good for learning
include: "*"

# Good for production
include: health,info

**Expose less. Secure more.**