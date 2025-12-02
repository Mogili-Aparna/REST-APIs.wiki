# Creating the First Spring Boot API 

## Creating a Controller Class
* Go to your project structure → create a new Java class named `HelloController`.
* This class will hold your REST API endpoint.

## @RestController Annotation
* Add `@RestController` at the top of the class.
* It is a specialized version of `@Controller`.
* It automatically includes:
  * @Controller
  * @ResponseBody
* Means this class:
  * Handles HTTP requests
  * Returns data directly as REST responses

## Creating a GET API Method
* Define a method returning a String:
  * Example name: `hello()`
  * Example return value: `"Hello World"`

Example (using safe-escaped block):
```java
@RestController
public class HelloController {

    @GetMapping("/hello")
    public String hello() {
        return "Hello World";
    }
}
```

## @GetMapping Annotation
* Maps HTTP GET requests to this method.
* `@GetMapping("/hello")` means:
  * When user calls `/hello`, this method executes.

## Understanding the URL
* When the app runs, the server runs on port **8080**.
* Base URL: `http://localhost:8080`
* Your endpoint: `http://localhost:8080/hello`

## Running the Spring Boot Application
* Open the main class (created automatically by Spring Initializr).
* Run it from IntelliJ.
* Console shows:  
  “Tomcat started on port 8080”

## Testing the API
* Open browser → type:
  `localhost:8080`
  * Shows white-label error (no mapping defined).
* Then:
  `localhost:8080/hello`
  * Displays Hello World (or whatever string you chose).

## Key Points
* @RestController identifies the class as a REST controller.
* @GetMapping maps HTTP GET requests to a method.
* Spring Boot auto-runs an embedded Tomcat server.
* Writing even a small method makes a fully-functional REST API.
* No XML, no heavy configuration — just annotations and code.


# How Our Spring Boot API Executed

## Keeping the Application Running
* When running the Spring Boot application from IntelliJ:
  * The app keeps running until you manually stop it.
  * To continue accessing the API in the browser, the server **must remain running**.
  * Stopping the server will terminate access to the endpoint.

## Console Output Breakdown
When the application starts, several things appear in the console:

### 1. Spring Boot Banner
* ASCII art "Spring" banner printed at the start.
* Shows Spring Boot version.

### 2. Application Starting
* Logs indicate the application is being initialized.
* Spring Boot prints multiple status messages during startup.

### 3. Environment Variables
* Spring checks and loads configuration.
* In this case:
  * No active profile set.
  * Default profile is used.
* Default properties file is:
  `src/main/resources/application.properties`
* Since we didn’t define any properties, it loads an empty/default configuration.

### 4. Tomcat Initialization
* Embedded Tomcat server is started.
* Log shows:
  * Tomcat initialized **on port 8080**
  * Servlet engine setup details
  * “Tomcat started on port 8080”  
    → This means the app is ready to receive HTTP requests.

---

## What Happens When You Call the API?

### Step-by-Step Request Flow

1. Browser sends a **GET request** to:
   `http://localhost:8080/hello`

2. Request reaches port **8080** where Tomcat is listening.

3. Spring Boot intercepts the request and routes it to the correct controller.

4. Controller:
   * Matches the URL with `@GetMapping("/hello")`
   * Executes the `hello()` method.

5. Response:
   * The returned string `"Hello World"` is packaged into an **HTTP response**.
   * Browser displays the response text.

---

## Important Concept
* Even though many internal steps occur (env load, Tomcat startup, servlet setup, controller mapping),  
  everything happens **within milliseconds**.
* For bigger apps with service & data layers:
  * Controller → Service → Repository → Database → Back to client  
  * All still happens almost instantly.


