# Spring Boot Auto-Configuration 

## What is Auto-Configuration?
* Spring Boot automatically configures components, servers, and frameworks required by your application.
* You don't manually set up servers or servlets.
* Auto-configuration determines what to set up based on:
  * The Spring Boot starter dependencies you included.
  * The annotations you used.

---

# 1. Tomcat Auto-Configuration
* When you run a Spring Boot application:
  * An **embedded Tomcat server** is automatically started.
* You do not:
  * Download Tomcat  
  * Install it  
  * Configure ports  
* Spring Boot handles it all using auto-configuration.
* This is why your app instantly runs on `localhost:8080`.

---

# 2. DispatcherServlet Auto-Configuration
* Console shows:
  “Initializing Servlet 'dispatcherServlet'”
* **DispatcherServlet** is the heart of Spring MVC.
* Responsibilities:
  * Receives every incoming HTTP request
  * Routes it to the correct controller method
* Spring Boot automatically:
  * Creates the DispatcherServlet bean  
  * Registers it  
  * Maps it to `/`  
* Saves you from manual servlet configuration.

---

# 3. @RestController and Bean Creation
* Adding **@RestController** tells Spring Boot:
  * “Create a bean for this class.”
* Bean:
  * A Java object managed by the Spring container (IoC container).
* Spring auto-detects controller classes through component scanning.
* This allows the controller to receive requests without any XML/Java config.

---

# 4. @GetMapping Auto-Mapping
* When you add:
  `@GetMapping("/hello")`
* Spring Boot auto-configures:
  * URL path → Method mapping
  * HTTP GET routing
* When the URL is called, Spring executes that method automatically.

---

# 5. Default Error Mapping
* When you accessed the root URL `/`, Spring Boot returned:
  * The **WhiteLabel Error Page**
* This default error page is provided by auto-configuration.
* Spring Boot handles:
  * Error response formatting
  * Status code handling
* Custom pages can replace it later if needed.

---

# Why Auto-Configuration Matters
* Removes the need for:
  * Manual server setup  
  * Manual servlet configuration  
  * Manual controller registration  
  * Manual error handling setup  
* Makes Spring Boot “ready-to-run” with minimal code.
* Lets you focus on writing business logic instead of configuration.

