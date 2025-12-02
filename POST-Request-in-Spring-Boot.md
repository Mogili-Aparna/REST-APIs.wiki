# 🚀 Creating a POST Request in Spring Boot

# 🌐 Defining a POST Endpoint

## 1. Add `@PostMapping`
* We already had:
  * `@GetMapping("/hello")`
* Now we add:
  * `@PostMapping("/hello")`
* Same URL, different HTTP method.

---

# 🧩 Creating the Method

Example method (escaped safely):

```java
@PostMapping("/hello")
public String helloPost(@RequestBody String name) {
    return "Hello " + name + "!";
}
```

### 🔍 Breakdown:
* `@PostMapping("/hello")`
  * Maps HTTP POST requests sent to `/hello`.
* Method name: `helloPost`
* Returns a `String` greeting.
* Accepts a value named **name**, which comes from the request body.

---

# 📥 Understanding @RequestBody

## What does @RequestBody do?
* Tells Spring Boot:
  “Take the data from the **POST request body** and bind it to this method parameter.”
* Example:
  If the POST request sends `"Aparna"` in its body:  
  → the `name` parameter receives `"Aparna"`  
  → response becomes: `Hello Aparna!`

---

# 📌 POST vs GET
* **GET**
  * No request body
  * Just retrieves data
* **POST**
  * Can send data (JSON, text, form data)
  * Used for creation / submitting info

---

# 🌍 Why Browser Cannot Send POST Requests
* Browsers only send GET requests through the URL bar.
* POST requests require:
  * Tools like **Postman**, **Thunder Client**, **cURL**, etc.
* So we need **Postman** to test this new POST API.

---

# ▶️ Steps So Far
1. Created a POST endpoint  
2. Accepting request body  
3. Returning a dynamic response  
4. Application is running on 1990 port  
5. Next step: test using Postman

# 📮 Executing POST Requests in Spring Boot Using Postman

## 🖥️ Why Browser Cannot Execute POST Requests
* Browsers only send **GET** requests via URL bar.
* POST requests require:
  * Request body
  * Headers
  * Content type
* Therefore, you need a tool like **Postman** to test POST endpoints.

---

# 📥 What is Postman?
* A popular API testing tool.
* Helps you:
  * Send GET / POST / PUT / DELETE requests
  * Add headers, body, authorization, params, etc.
  * Test and debug APIs easily
* Supports desktop app + web version.

---

# 🔽 Downloading Postman
Steps shown in transcript:
1. Search **Postman** in browser.
2. Open **Postman API Platform** website.
3. Go to **Product → Download Postman**.
4. Download appropriate version (Windows/Mac/Linux).
5. Portable version may launch directly without installation.
6. Optionally pin it for quick access.

---

# 🖼️ Postman Interface Overview
When Postman opens:
* Left side → **History**
  * Shows all past requests you executed.
* Right side → **Request builder**
  - Choose HTTP method (GET/POST/etc)
  - Enter URL
  - Add body, headers, params, etc.
* Bottom/right → **Response**
  - Shows response body
  - Status code (`200 OK`)
  - Time taken
  - Size

---

# 🚀 Testing the GET Request in Postman
Steps:
1. Enter URL:  
   `http://localhost:8080/hello`
2. Select **GET**
3. Click **Send**
4. Response appears:  
   `Hello World`
5. Status code: **200 OK**

This matches browser output.

---

# 🚀 Testing the POST Request in Postman

## 1. Switch to POST
* Change method from **GET → POST**

## 2. Add Request Body
Go to:
```
Body → raw → text
```

Example body:

//```text
Hello Spring Boot
//```

## 3. Send the Request
* Click **Send**
* Your Spring Boot POST endpoint returns:

`Hello Hello Spring Boot!`

(or whatever your code returns)

## 4. View Response Details
* **200 OK** → means success  
* Time → e.g., 16 milliseconds  
* Response body returned by your controller  
* History updated in left panel  

---

# 🎉 Key Takeaways
* POST requests require a tool like **Postman** because they contain body data.
* Postman allows you to:
  * Choose method (GET/POST/etc)
  * Add request body
  * Verify response + status code
* Spring Boot POST API responds correctly when request body is sent.
* `200 OK` is the default success status in both GET and POST responses.


